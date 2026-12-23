# 本项目简介

这是一个面向 Flutter 移动端的登录态管理与拦截器自动登出示例项目，重点解决「启动免接口判过期」、「到期倒计时自动登出」、「首页实时倒计时展示」和「请求 401 自动跳登录页」四件事：

- **本地 JWT 过期校验**：启动时读取本地存储的 `access_token`，直接解析 payload 里的 `exp` 判断是否过期，不额外请求校验接口（存储层可按部署环境在 `flutter_secure_storage` 与 `SharedPreferences` 等方案间替换）。
- **到期倒计时自动登出**：解析出 `exp` 对应的过期时间后，通过 `Timer` 在有效期到达时自动触发登出并清理凭证；同时预留了 `syncExpirationOnResume()`，可按需在 `main.dart` 中配合生命周期回调校准后台挂起漂移。
- **首页倒计时流展示**：通过 `StreamProvider`（`tokenRemainingSecondsProvider`）结合 `async*`、`yield` 与 `Stream.periodic` 派生每秒剩余秒数供 `HomePage` 展示，不把高频跳动的秒数塞进 `AuthNotifier` 主状态。
- **统一状态管理与防重入登出**：用 `flutter_riverpod` 的 `AsyncNotifier`（`AuthNotifier`）维护登录态、登录流程与定时器生命周期，并通过防重入锁（`_isLoggingOut`）避免倒计时到期与 `401` 拦截器同时触发时重复登出。
- **请求鉴权与兜底登出**：通过 `dio` 拦截器自动附带 `Bearer` Token，遇到 `401` 时防重入触发 `logout()` 并清空本地凭证。
- **全局跳回登录页**：结合 `GlobalKey<NavigatorState>`，在拦截器、倒计时到期或任意页面主动退出时都能清空路由栈回到 `LoginPage`。
- **清晰的目录边界与联调预留**：入口 `main.dart`、页面（如 `pages/home_page.dart`）与状态层（`providers/auth_provider.dart`）职责分离；内置 `buildMockJwt()` 生成 30 秒过期的本地测试 JWT，登录处预留了复用 `apiClientProvider` 和通过 `extra` 跳过登录页 `401` 误跳的写法（接入正式环境前需替换为后端真实签发的有效期）。

# 准备工作

假定你的 Flutter（3.50+）项目中，`lib/` 文件夹目录如下：

```text
lib/
├── main.dart
├── pages/
│   ├── home_page.dart
│   ├── login_page.dart
│   └── splash_page.dart
├── providers/
│   └── auth_provider.dart
└── services/
    └── auth_service.dart
```

**`pubspec.yaml`**

确保项目已添加如下依赖：

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.6.1
  flutter_secure_storage: ^9.2.2
  dio: ^5.7.0
```

# 各文件代码示例

## `auth_service.dart`

```dart
import 'dart:convert';
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class AuthService {
  AuthService({FlutterSecureStorage? storage})
      : _storage = storage ?? const FlutterSecureStorage();

  static const _tokenKey = 'access_token';
  static const _baseUrl = 'https://api.example.com';
  final FlutterSecureStorage _storage;

  Future<String?> readToken() => _storage.read(key: _tokenKey);
  Future<void> saveToken(String token) => _storage.write(key: _tokenKey, value: token);
  Future<void> clearToken() => _storage.delete(key: _tokenKey);

  // 本地联调辅助：生成带动态 exp 的假 JWT，默认 30 秒后过期
  String buildMockJwt({Duration ttl = const Duration(seconds: 30)}) {
    final header = base64Url
        .encode(utf8.encode(jsonEncode({'alg': 'none'})))
        .replaceAll('=', '');
    final expSeconds =
        DateTime.now().add(ttl).millisecondsSinceEpoch ~/ 1000;
    final payload = base64Url
        .encode(utf8.encode(jsonEncode({'sub': '1', 'exp': expSeconds})))
        .replaceAll('=', '');
    return '$header.$payload.';
  }

  // 解析 JWT payload 中的 exp 为本地过期时间
  DateTime? getExpirationDate(String? token) {
    if (token == null || token.isEmpty) return null;
    final parts = token.split('.');
    if (parts.length != 3) return null;
    try {
      final payload = jsonDecode(
        utf8.decode(base64Url.decode(base64Url.normalize(parts[1]))),
      ) as Map<String, dynamic>;
      final exp = payload['exp'];
      if (exp is! int) return null;
      return DateTime.fromMillisecondsSinceEpoch(exp * 1000);
    } catch (_) {
      return null;
    }
  }

  bool isExpired(String? token) {
    final expDate = getExpirationDate(token);
    if (expDate == null) return true;
    return !DateTime.now().isBefore(expDate);
  }

  Dio createApiClient(Future<void> Function() onUnauthorized) {
    final dio = Dio(BaseOptions(baseUrl: _baseUrl));
    bool loggingOut = false;

    dio.interceptors.add(
      InterceptorsWrapper(
        onRequest: (options, handler) async {
          final token = await readToken();
          if (token != null && token.isNotEmpty) {
            options.headers['Authorization'] = 'Bearer $token';
          }
          handler.next(options);
        },
        onError: (error, handler) async {
          if (error.response?.statusCode == 401 && !loggingOut) {
            loggingOut = true;
            await onUnauthorized();
            loggingOut = false;
          }
          handler.next(error);
        },
      ),
    );
    return dio;
  }
}
```

## `auth_provider.dart`

```dart
import 'dart:async';
import 'package:dio/dio.dart';
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../pages/login_page.dart';
import '../services/auth_service.dart';

final rootNavigatorKey = GlobalKey<NavigatorState>();

final authServiceProvider = Provider<AuthService>((ref) => AuthService());

final authProvider = AsyncNotifierProvider<AuthNotifier, bool>(AuthNotifier.new);

final apiClientProvider = Provider<Dio>((ref) {
  final service = ref.watch(authServiceProvider);
  return service.createApiClient(() async {
    await ref.read(authProvider.notifier).logout();
  });
});

// 派生剩余有效期秒数流：仅用于首页展示倒计时，不污染 AuthNotifier 主状态
final tokenRemainingSecondsProvider = StreamProvider<int>((ref) async* {
  final authState = ref.watch(authProvider);
  if (authState.value != true) {
    yield 0;
    return;
  }

  final service = ref.read(authServiceProvider);
  final token = await service.readToken();
  final expDate = service.getExpirationDate(token);
  if (expDate == null) {
    yield 0;
    return;
  }

  int calcRemaining() {
    final seconds = expDate.difference(DateTime.now()).inSeconds;
    return seconds > 0 ? seconds : 0;
  }

  yield calcRemaining();

  await for (final _ in Stream.periodic(const Duration(seconds: 1))) {
    final remaining = calcRemaining();
    yield remaining;
    if (remaining <= 0) break;
  }
});

class AuthNotifier extends AsyncNotifier<bool> {
  AuthService get _service => ref.read(authServiceProvider);
  Timer? _logoutTimer;
  bool _isLoggingOut = false;

  @override
  Future<bool> build() async {
    ref.onDispose(_cancelTimer);

    final token = await _service.readToken();
    if (_service.isExpired(token)) {
      await _service.clearToken();
      return false;
    }
    // 启动校验通过后，按剩余有效期调度自动登出倒计时
    _scheduleLogout(token);
    return true;
  }

  void _cancelTimer() {
    _logoutTimer?.cancel();
    _logoutTimer = null;
  }

  void _scheduleLogout(String? token) {
    _cancelTimer();
    final expDate = _service.getExpirationDate(token);
    if (expDate == null) return;

    final remaining = expDate.difference(DateTime.now());
    if (remaining <= Duration.zero) {
      unawaited(logout());
      return;
    }

    _logoutTimer = Timer(remaining, () {
      unawaited(logout());
    });
  }

  /// App 回到前台时调用，防止后台挂起导致倒计时漂移
  Future<void> syncExpirationOnResume() async {
    if (state.value != true) return;
    final token = await _service.readToken();
    if (_service.isExpired(token)) {
      await logout();
    } else {
      _scheduleLogout(token);
    }
  }

  Future<void> login({required String account, required String password}) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      await Future<void>.delayed(const Duration(milliseconds: 600));
      if (account.trim().isEmpty || password.isEmpty) {
        throw Exception('账号或密码不能为空');
      }
      // 替换为真实登录接口返回的 JWT access_token
      // 接入后端时，直接复用 apiClientProvider 发登录请求，并通过 extra 跳过 401 自动登出：
      // final dio = ref.read(apiClientProvider);
      // final res = await dio.post(
      //   '/auth/login',
      //   data: {'account': account.trim(), 'password': password},
      //   options: Options(extra: {'skipAuthLogout': true}), // 账号密码错误返回 401 时不触发跳登录页
      // );
      // final token = res.data['access_token'] as String; // 按后端实际字段调整，如 res.data['data']['token']
      // await _service.saveToken(token);
      // _scheduleLogout(token);

      // 下面两行是本地联调用的 30 秒过期假 JWT，方便直接测倒计时自动登出；接好真实接口后删掉它们
      final mockJwt = _service.buildMockJwt(ttl: const Duration(seconds: 30));
      await _service.saveToken(mockJwt);
      _scheduleLogout(mockJwt);
      return true;
    });
  }

  Future<void> logout() async {
    // 防止倒计时到期与拦截器 401 同时触发时重复登出/重复跳转
    if (_isLoggingOut) return;
    _isLoggingOut = true;
    _cancelTimer();
    try {
      await _service.clearToken();
      state = const AsyncData(false);
      rootNavigatorKey.currentState?.pushAndRemoveUntil(
        MaterialPageRoute(builder: (_) => const LoginPage()),
        (route) => false,
      );
    } finally {
      _isLoggingOut = false;
    }
  }
}
```

## `splash_page.dart`

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/auth_provider.dart';
import 'home_page.dart';
import 'login_page.dart';

class SplashPage extends ConsumerStatefulWidget {
  const SplashPage({super.key});

  @override
  ConsumerState<SplashPage> createState() => _SplashPageState();
}

class _SplashPageState extends ConsumerState<SplashPage> {
  bool _navigated = false;

  void _go(bool authed) {
    if (_navigated || !mounted) return;
    _navigated = true;
    Navigator.of(context).pushReplacement(
      MaterialPageRoute(builder: (_) => authed ? const HomePage() : const LoginPage()),
    );
  }

  @override
  Widget build(BuildContext context) {
    ref.listen<AsyncValue<bool>>(authProvider, (_, next) {
      next.whenData(_go);
    });

    final current = ref.watch(authProvider);
    if (current.hasValue) {
      WidgetsBinding.instance.addPostFrameCallback((_) => _go(current.requireValue));
    }

    return const Scaffold(
      body: Center(child: CircularProgressIndicator()),
    );
  }
}
```

## `login_page.dart`

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/auth_provider.dart';
import 'home_page.dart';

class LoginPage extends ConsumerStatefulWidget {
  const LoginPage({super.key});

  @override
  ConsumerState<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends ConsumerState<LoginPage> {
  final _account = TextEditingController();
  final _password = TextEditingController();

  @override
  void dispose() {
    _account.dispose();
    _password.dispose();
    super.dispose();
  }

  Future<void> _submit() async {
    await ref.read(authProvider.notifier).login(
          account: _account.text,
          password: _password.text,
        );
    if (!mounted) return;
    final auth = ref.read(authProvider);
    if (auth.hasError) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('登录失败：${auth.error}')),
      );
      return;
    }
    if (auth.value == true) {
      Navigator.of(context).pushAndRemoveUntil(
        MaterialPageRoute(builder: (_) => const HomePage()),
        (route) => false,
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    final loading = ref.watch(authProvider).isLoading;

    return Scaffold(
      appBar: AppBar(title: const Text('登录')),
      body: Padding(
        padding: const EdgeInsets.all(20),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            TextField(
              controller: _account,
              decoration: const InputDecoration(labelText: '账号', border: OutlineInputBorder()),
            ),
            const SizedBox(height: 12),
            TextField(
              controller: _password,
              obscureText: true,
              decoration: const InputDecoration(labelText: '密码', border: OutlineInputBorder()),
            ),
            const SizedBox(height: 20),
            SizedBox(
              width: double.infinity,
              height: 48,
              child: FilledButton(
                onPressed: loading ? null : _submit,
                child: loading ? const CircularProgressIndicator() : const Text('登录'),
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

## `home_page.dart`

```dart
import 'package:dio/dio.dart';
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../providers/auth_provider.dart';

class HomePage extends ConsumerWidget {
  const HomePage({super.key});

  Future<void> _test(BuildContext context, WidgetRef ref) async {
    try {
      await ref.read(apiClientProvider).get('/profile');
      if (context.mounted) {
        ScaffoldMessenger.of(context)
            .showSnackBar(const SnackBar(content: Text('请求成功')));
      }
    } on DioException catch (e) {
      if (e.response?.statusCode == 401) return;
      if (context.mounted) {
        ScaffoldMessenger.of(context)
            .showSnackBar(SnackBar(content: Text('请求失败：${e.message}')));
      }
    }
  }

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final remainingAsync = ref.watch(tokenRemainingSecondsProvider);
    final remainingText = remainingAsync.when(
      data: (seconds) => '登录倒计时：${seconds}s',
      loading: () => '登录倒计时：计算中...',
      error: (_, __) => '登录倒计时：--s',
    );

    return Scaffold(
      appBar: AppBar(
        title: const Text('首页'),
        actions: [
          IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () => ref.read(authProvider.notifier).logout(),
          ),
        ],
      ),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text(remainingText, style: Theme.of(context).textTheme.titleMedium),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: () => _test(context, ref),
              child: const Text('测试请求（401 自动登出）'),
            ),
          ],
        ),
      ),
    );
  }
}
```

## `main.dart`

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'pages/splash_page.dart';
import 'providers/auth_provider.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const ProviderScope(child: MyApp()));
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      navigatorKey: rootNavigatorKey,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.white),
      ),
      home: const SplashPage(),
    );
  }
}
```

# 项目构建

## Android 构建

```bash
flutter build apk --split-per-abi --release --verbose
```

* 产物目录：`build/app/outputs/flutter-apk/`
* 常见文件名：`app-armeabi-v7a-release.apk`、`app-arm64-v8a-release.apk`、`app-x86_64-release.apk`

## iOS 构建

```bash
# 仅打包（不签名，适合本地验证编译是否通过）
flutter build ios --release --no-codesign --verbose

# 正式发布包（需在 Xcode 配置好 Signing & Capabilities 与证书）
flutter build ipa --release --verbose
```

* `--no-codesign` 产物目录：`build/ios/iphoneos/Runner.app`
* `build ipa` 产物目录：`build/ios/ipa/`（里面是 `.ipa` 文件，同时 `build/ios/archive/` 下会有对应的 `.xcarchive`）