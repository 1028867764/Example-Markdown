# 第一章 本项目简介

本项目是一个基于 Flutter 的 Web 应用，演示了完整的登录状态管理、本地 Token 持久化与过期倒计时、路由拦截，以及 Web 端首屏加载体验优化。

## 1.1 核心技术栈

* **状态管理**：`flutter_riverpod`（使用 `AsyncNotifier` 管理异步初始化、登录/登出状态与每秒倒计时）
* **路由管理**：`go_router`（结合认证状态实现 `/splash`、`/login`、`/home` 路由守卫与自动跳转）
* **本地存储**：`shared_preferences`（在本地存储模拟 JWT Token，并解析 `exp` 校验有效期；Web 端底层使用 `localStorage`，在非 HTTPS 部署环境下比依赖 Web Crypto API 的 `flutter_secure_storage` 更稳定）
* **UI 与滚动体验**：`material_ui` 与 `scroll_animator`（提供平滑滚动与键盘滚动动画），并在 `web/index.html` 中加入 `flutter-first-frame` 首屏加载遮罩

## 1.2 核心流程概览

1. **启动与初始化（`/splash`）**：读取本地 Token 并校验是否过期；有效则进入倒计时并跳转至 `/home`，无效或不存在则跳转至 `/login`。
2. **登录与守卫跳转（`/login` -> `/home`）**：输入示例密码 `123` 生成 1 分钟有效期的模拟 JWT 并保存；`routerProvider` 监听认证状态变化自动重定向至 `/home`，无需手动调用跳转。
3. **过期自动登出与手动退出**：倒计时归零或点击“退出登录”时，清理定时器与本地 Token，状态回到未登录并自动返回 `/login`。

# 第二章 准备工作

假定你的 Flutter（3.50+）项目中，`lib/` 文件夹目录如下：

```
lib/
│
├── main.dart
│
├── pages/
│   ├── home_page.dart
│   ├── login_page.dart
│   ├── splash_page.dart
│   │
│   └── routers/
│       └── app_router.dart
│
├── providers/
│   └── auth_provider.dart
│
└── services/
    └── auth_service.dart
```

确保项目已添加如下依赖：

```bash
flutter pub add material_ui
flutter pub add flutter_riverpod
flutter pub add scroll_animator
flutter pub add go_router
flutter pub add shared_preferences
```

**下一步：根据以下给出的文件名，依次复制粘贴代码**

## 2.1 main.dart

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:scroll_animator/scroll_animator.dart';
import 'pages/routers/app_router.dart';

void main() {
  runApp(
    const ProviderScope(
      child: MyApp(),
    ),
  );
}

class MyApp extends ConsumerWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final router = ref.watch(routerProvider);

    return MaterialApp.router(
      title: 'Flutter Auth Demo',

      debugShowCheckedModeBanner: false,

      // GoRouter
      routerConfig: router,

      // 平滑滚动的键盘操作
      actions: {
        ...WidgetsApp.defaultActions,
        ScrollIntent: AnimatedScrollAction(),
      },

      theme: ThemeData(
        colorSchemeSeed: Colors.white,
        useMaterial3: true,
      ),
    );
  }
}
```

## 2.2 pages/routers/app_router.dart

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:go_router/go_router.dart';
import 'package:scroll_animator/scroll_animator.dart';
import '../../providers/auth_provider.dart';
import '../home_page.dart';
import '../login_page.dart';
import '../splash_page.dart';

// 路由 Provider
final routerProvider = Provider<GoRouter>((ref) {
  // 仅在加载态、错误态、登录态发生变化时才重建 GoRouter，避免每秒倒计时触发多余重建
  final authGuardState = ref.watch(
    authProvider.select(
      (asyncState) => (
        isLoading: asyncState.isLoading,
        hasError: asyncState.hasError,
        isAuthenticated: asyncState.value?.isAuthenticated ?? false,
      ),
    ),
  );

  return GoRouter(
    initialLocation: '/splash',

    // 路由守卫
    redirect: (context, state) {
      final location = state.matchedLocation;

      // 正在初始化，停留在启动页面
      if (authGuardState.isLoading) {
        return location == '/splash' ? null : '/splash';
      }

      // 初始化发生错误，要求重新登录
      if (authGuardState.hasError) {
        return location == '/login' ? null : '/login';
      }

      // 未登录，只能访问登录页面
      if (!authGuardState.isAuthenticated) {
        return location == '/login' ? null : '/login';
      }

      // 已登录，不允许停留在登录页或启动页
      if (location == '/login' || location == '/splash') {
        return '/home';
      }

      return null;
    },

    routes: [
      GoRoute(
        path: '/splash',
        builder: (context, state) {
          return const AnimatedPrimaryScrollController(
            animationFactory: ChromiumEaseInOut(),
            child: SplashPage(),
          );
        },
      ),
      GoRoute(
        path: '/login',
        builder: (context, state) {
          return const AnimatedPrimaryScrollController(
            animationFactory: ChromiumEaseInOut(),
            child: LoginPage(),
          );
        },
      ),
      GoRoute(
        path: '/home',
        builder: (context, state) {
          return const AnimatedPrimaryScrollController(
            animationFactory: ChromiumEaseInOut(),
            child: HomePage(),
          );
        },
      ),
    ],
  );
});
```

## 2.3 pages/home_page.dart

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import '../providers/auth_provider.dart';

class HomePage extends ConsumerWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 监听认证状态
    final authAsync = ref.watch(authProvider);

    // 获取认证状态对象
    final authState = authAsync.value;

    // 获取 Token 剩余有效时间
    final remaining = authState?.remainingTime ?? Duration.zero;

    // 转换为分:秒
    final minutes = remaining.inMinutes;
    final seconds = remaining.inSeconds % 60;

    final countdown =
        '${minutes.toString().padLeft(2, '0')}:'
        '${seconds.toString().padLeft(2, '0')}';

    return Scaffold(
      appBar: AppBar(
        title: const Text('主页'),
        actions: [
          TextButton.icon(
            onPressed: () {
              ref.read(authProvider.notifier).logout();
            },
            icon: const Icon(Icons.logout),
            label: const Text('退出登录'),
          ),
        ],
      ),
      body: ListView.builder(
        physics: const AlwaysScrollableScrollPhysics(
          parent: BouncingScrollPhysics(),
        ),
        primary: true,
        padding: const EdgeInsets.all(16),
        itemCount: 30,
        itemBuilder: (context, index) {
          if (index == 0) {
            return Padding(
              padding: const EdgeInsets.only(bottom: 24),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Text(
                    '欢迎回来！',
                    style: TextStyle(fontSize: 28, fontWeight: FontWeight.bold),
                  ),
                  const SizedBox(height: 16),
                  const Text('Access Token 剩余有效时间：'),
                  const SizedBox(height: 8),
                  SelectableText(
                    countdown,
                    style: const TextStyle(
                      fontSize: 32,
                      fontWeight: FontWeight.bold,
                      color: Colors.blue,
                    ),
                  ),
                  const SizedBox(height: 12),
                  SelectableText(
                    'Access Token：${authState?.token ?? ""}',
                    style: const TextStyle(fontSize: 12),
                  ),
                  const Divider(height: 32),
                ],
              ),
            );
          }

          return Card(
            child: ListTile(
              leading: CircleAvatar(child: Text('$index')),
              title: Text('列表项目 $index'),
              subtitle: const Text('用于测试平滑滚动'),
            ),
          );
        },
      ),
    );
  }
}
```

## 2.4 pages/login_page..dart

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/auth_provider.dart';

class LoginPage extends ConsumerStatefulWidget {
  const LoginPage({super.key});

  @override
  ConsumerState<LoginPage> createState() => _LoginPageState();
}

class _LoginPageState extends ConsumerState<LoginPage> {
  final _passwordController = TextEditingController();
  final FocusNode focusNode = FocusNode();

  String? _errorMessage;
  bool _isLoading = false;

  // 登录
  Future<void> _login() async {
    if (_isLoading) return;

    setState(() {
      _isLoading = true;
      _errorMessage = null;
    });

    try {
      final success = await ref
          .read(authProvider.notifier)
          .login(_passwordController.text);

      if (!mounted) return;

      if (!success) {
        setState(() {
          _errorMessage = '密码错误，请重新输入';
        });
      }

      // 登录成功后不需要手动跳转
      // GoRouter 会自动检测认证状态并进入主页
    } catch (e) {
      if (!mounted) return;

      setState(() {
        _errorMessage = '登录失败，请稍后重试';
      });
    } finally {
      setState(() {
        _isLoading = false;
      });
      await Future.delayed(Duration(milliseconds: 300));
      if (mounted) {
        focusNode.requestFocus(); // 如果跳转失败，延迟 0.3 秒获取焦点并弹出键盘
      }
    }
  }

  @override
  void initState() {
    super.initState();
    if (mounted) {
      focusNode.requestFocus(); // 获取焦点并弹出键盘
    }
  }

  @override
  void dispose() {
    _passwordController.dispose();
    focusNode.dispose(); // 释放聚焦节点
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('用户登录')),
      body: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 360),
          child: Padding(
            padding: const EdgeInsets.all(24),
            child: ListView(
              primary: true,
              shrinkWrap: true,
              children: [
                const Icon(Icons.account_circle, size: 80),

                const SizedBox(height: 24),

                const Text(
                  '欢迎登录',
                  textAlign: TextAlign.center,
                  style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
                ),

                const SizedBox(height: 32),

                // 密码输入框
                TextField(
                  focusNode: focusNode, // 绑定聚焦节点
                  controller: _passwordController,
                  obscureText: true,
                  decoration: const InputDecoration(
                    labelText: '密码',
                    border: OutlineInputBorder(),
                  ),
                  onSubmitted: (_) => _login(),
                ),

                const SizedBox(height: 16),

                // 错误提示
                if (_errorMessage != null)
                  Text(
                    _errorMessage!,
                    style: const TextStyle(color: Colors.red),
                  ),

                const SizedBox(height: 16),

                // 登录按钮
                ElevatedButton(
                  onPressed: _isLoading ? null : _login,
                  child: _isLoading
                      ? const SizedBox(
                          width: 20,
                          height: 20,
                          child: CircularProgressIndicator(strokeWidth: 2),
                        )
                      : const Text('登录'),
                ),

                const SizedBox(height: 16),

                const Text('示例密码：123', textAlign: TextAlign.center),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

## 2.5 pages/splash_page.dart

```dart
import 'package:material_ui/material_ui.dart';

class SplashPage extends StatelessWidget {
  const SplashPage({super.key});

  @override
  Widget build(BuildContext context) {
    return const Scaffold(
      body: Center(
        child: CircularProgressIndicator(),
      ),
    );
  }
}
```

## 2.6 services/auth_service.dart

```dart
import 'dart:convert';
import 'package:shared_preferences/shared_preferences.dart';

class AuthService {
  // Token 在本地保存时使用的键名
  static const _tokenKey = 'access_token';

  // 模拟登录接口
  Future<String?> login(String password) async {
    // 模拟服务器验证密码
    if (password != '123') {
      return null;
    }

    // 当前时间 + 1 分钟
    final expiresAt = DateTime.now().toUtc().add(const Duration(minutes: 1));

    // 转换为 Unix 时间戳（秒）
    final exp = expiresAt.millisecondsSinceEpoch ~/ 1000;

    // JWT Header
    final header = {'alg': 'none', 'typ': 'JWT'};

    // JWT Payload
    final payload = {'exp': exp};

    // Base64URL 编码
    final encodedHeader = base64Url
        .encode(utf8.encode(jsonEncode(header)))
        .replaceAll('=', '');

    final encodedPayload = base64Url
        .encode(utf8.encode(jsonEncode(payload)))
        .replaceAll('=', '');

    // 模拟 JWT
    // 注意：这里没有真实签名，仅用于教学
    final token = '$encodedHeader.$encodedPayload.demo';

    // 保存 Token
    await saveToken(token);

    return token;
  }

  Future<void> saveToken(String token) async {
    try {
      final prefs = await SharedPreferences.getInstance();
      await prefs.setString(_tokenKey, token);
    } catch (_) {}
  }

  Future<String?> getToken() async {
    try {
      final prefs = await SharedPreferences.getInstance();
      return prefs.getString(_tokenKey);
    } catch (_) {
      return null;
    }
  }

  Future<void> deleteToken() async {
    try {
      final prefs = await SharedPreferences.getInstance();
      await prefs.remove(_tokenKey);
    } catch (_) {}
  }

  // 解析 Token，获取过期时间
  DateTime? getExpiration(String token) {
    try {
      final parts = token.split('.');

      if (parts.length != 3) {
        return null;
      }

      // 解码 Payload
      final payload = utf8.decode(
        base64Url.decode(base64Url.normalize(parts[1])),
      );

      final data = jsonDecode(payload) as Map<String, dynamic>;

      // 获取 exp
      final exp = data['exp'];

      if (exp is! num) {
        return null;
      }

      // 转换为 DateTime
      return DateTime.fromMillisecondsSinceEpoch(
        exp.toInt() * 1000,
        isUtc: true,
      );
    } catch (_) {
      return null;
    }
  }

  // 判断 Token 是否有效
  bool isTokenValid(String token) {
    final expiration = getExpiration(token);

    if (expiration == null) {
      return false;
    }

    return DateTime.now().toUtc().isBefore(expiration);
  }
}
```

## 2.7 providers/auth_provider.dart

```dart
import 'dart:async';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../services/auth_service.dart';

// 认证状态
enum AuthStatus {
  authenticated,
  unauthenticated,
}

// 认证状态对象
class AuthState {
  final AuthStatus status;
  final String? token;
  final Duration remainingTime;

  const AuthState({
    required this.status,
    this.token,
    this.remainingTime = Duration.zero,
  });

  // 是否已登录
  bool get isAuthenticated => status == AuthStatus.authenticated;
}

// 认证状态 Provider
final authProvider = AsyncNotifierProvider<AuthNotifier, AuthState>(
  AuthNotifier.new,
);

class AuthNotifier extends AsyncNotifier<AuthState> {
  late AuthService _authService;

  // 倒计时定时器
  Timer? _countdownTimer;

  @override
  Future<AuthState> build() async {
    _authService = AuthService();

    // Provider 销毁时，取消定时器
    ref.onDispose(() {
      _countdownTimer?.cancel();
    });

    // 读取本地 Token
    final token = await _authService.getToken();

    // 没有 Token
    if (token == null) {
      return const AuthState(
        status: AuthStatus.unauthenticated,
      );
    }

    // Token 已过期或格式错误
    final expiration = _authService.getExpiration(token);
    final isTokenValid = _authService.isTokenValid(token);

    if (expiration == null || !isTokenValid) {
      await _authService.deleteToken();

      return const AuthState(
        status: AuthStatus.unauthenticated,
      );
    }

    // 计算剩余有效时间
    final remaining = expiration.difference(
      DateTime.now().toUtc(),
    );

    // 等 build() 返回初始状态后再启动倒计时，避免初始化阶段状态提前变更
    Future.microtask(() {
      _startCountdown(token);
    });

    return AuthState(
      status: AuthStatus.authenticated,
      token: token,
      remainingTime: remaining,
    );
  }

  // 登录
  Future<bool> login(String password) async {
    try {
      // 模拟登录
      await Future.delayed(const Duration(milliseconds: 1000));
      final token = await _authService.login(password);

      // 密码错误
      if (token == null) {
        return false;
      }

      // 获取 Token 过期时间
      final expiration = _authService.getExpiration(token);
      final isTokenValid = _authService.isTokenValid(token);

      if (expiration == null || !isTokenValid) {
        await _authService.deleteToken();
        return false;
      }

      // 计算剩余有效时间
      final remaining = expiration.difference(
        DateTime.now().toUtc(),
      );

      // 更新认证状态
      state = AsyncData(
        AuthState(
          status: AuthStatus.authenticated,
          token: token,
          remainingTime: remaining,
        ),
      );

      // 开始倒计时
      _startCountdown(token);

      return true;
    } catch (e, st) {
      state = AsyncError(e, st);
      rethrow;
    }
  }

  // 退出登录
  Future<void> logout() async {
    // 取消倒计时
    _countdownTimer?.cancel();

    // 删除本地 Token
    await _authService.deleteToken();

    // 更新认证状态
    state = const AsyncData(
      AuthState(
        status: AuthStatus.unauthenticated,
      ),
    );
  }

  // 开始倒计时
  void _startCountdown(String token) {
    _countdownTimer?.cancel();

    final expiration = _authService.getExpiration(token);

    if (expiration == null) {
      logout();
      return;
    }

    void updateRemainingTime() {
      final remaining = expiration.difference(
        DateTime.now().toUtc(),
      );

      // Token 已过期
      if (remaining <= Duration.zero) {
        _countdownTimer?.cancel();
        logout();
        return;
      }

      // 更新 Riverpod 状态
      state = AsyncData(
        AuthState(
          status: AuthStatus.authenticated,
          token: token,
          remainingTime: remaining,
        ),
      );
    }

    // 立即更新一次
    updateRemainingTime();

    // 每秒更新一次
    _countdownTimer = Timer.periodic(
      const Duration(seconds: 1),
      (_) => updateRemainingTime(),
    );
  }
}
```

# 第三章 优化处理

## 3.1 首屏加载解决方案

首先，打开 `web/index.html`，在 `<head>` 中添加 CSS 样式：

```html
<style>
  /* 加载界面 */
  #loading {
    position: fixed;
    inset: 0;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: white;
    z-index: 9999;
  }

  /* 圆形加载圈 */
  .loader {
    width: 200px;
    height: 200px;
    border: 20px solid #eeeeee;
    border-top-color: #2196f3;
    border-radius: 50%;
    animation: spin 1s linear infinite;
  }

  /* 旋转动画 */
  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }

  /* 加载提示文字 */
  .loading-text {
    margin-top: 15px;
    color: #666666;
    font-size: 60px;
  }
</style>
```

然后，在 `<body>` 中添加加载界面和事件监听：

```html
<!-- Flutter 启动前显示的加载界面 -->
<div id="loading">
  <div class="loader"></div>
  <div class="loading-text">正在加载中，请稍后...</div>
</div>

<script>
  // Flutter 首帧渲染完成后，延迟 500 毫秒隐藏
  window.addEventListener('flutter-first-frame', function () {
    setTimeout(function () {
      document.getElementById('loading').style.display = 'none';
    }, 500);
  });
</script>

<script src="flutter_bootstrap.js" async></script>
```