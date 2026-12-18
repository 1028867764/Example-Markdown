# 第一章 Flutter Desktop & Web 简介

[Flutter Mobile 低级教程(2027年1月重制版)](https://blog.csdn.net/2403_88863963/article/details/171877875?spm=1001.2014.3001.5501)

Flutter 不仅可以开发 Android、iOS 和桌面应用，也可以将项目编译为 Web 应用，直接通过浏览器访问。

与移动端相比，Desktop 开发需要额外关注窗口尺寸调整、键盘与鼠标交互、窗口管理、系统托盘、文件系统访问以及不同操作系统之间的兼容性等问题。

而 Web 开发则需要额外关注网页路由、网页元信息、跨域请求以及服务器部署等问题。

# 第二章 Flutter Desktop

## 2.1 平台判断

可以通过 `kIsWeb` 判断当前程序是否运行在 Web 平台。

```dart
import 'package:flutter/foundation.dart';

if (kIsWeb) {
  print('当前运行在 Web 平台');
} else {
  print('当前不是 Web 平台');
}
```

如果需要进一步区分 Android、iOS、Windows、macOS 和 Linux，可以使用 `defaultTargetPlatform`。

```dart
import 'package:flutter/foundation.dart';

// 判断是否为 Web 平台
if (kIsWeb) {
  print('当前运行在 Web 平台');
} else {
  // 判断当前运行平台
  switch (defaultTargetPlatform) {
    case TargetPlatform.android:
      print('Android');
    case TargetPlatform.iOS:
      print('iOS');
    case TargetPlatform.windows:
      print('Windows');
    case TargetPlatform.macOS:
      print('macOS');
    case TargetPlatform.linux:
      print('Linux');
    case TargetPlatform.fuchsia:
      print('Fuchsia');
  }
}
```

注意：`defaultTargetPlatform` 表示当前 Flutter 应用所针对的平台，不应将它直接当作浏览器类型或操作系统的完整检测工具。

## 2.2 获取屏幕尺寸

Flutter 可以通过 `MediaQuery` 获取设备屏幕或浏览器窗口的尺寸。

```dart
@override
Widget build(BuildContext context) {
  // 获取屏幕宽度和高度
  double screenWidth = MediaQuery.sizeOf(context).width;
  double screenHeight = MediaQuery.sizeOf(context).height;

  return Scaffold(
    body: Center(
      child: Text('宽度：$screenWidth，高度：$screenHeight'),
    ),
  );
}
```

注意：

- `MediaQuery.sizeOf(context)` 获取当前 Flutter 视图的逻辑尺寸。
- Flutter 使用逻辑像素（Logical Pixels），而不是物理像素。
- 浏览器窗口大小发生变化时，相关尺寸会随之更新。

## 2.3 响应式布局

响应式布局是指根据屏幕或窗口的尺寸，动态调整组件的排列方式和显示内容。

通常可以结合 `LayoutBuilder` 实现。

```dart
LayoutBuilder(
  builder: (context, constraints) {
    // 根据可用宽度判断布局类型
    if (constraints.maxWidth < 600) {
      // 窄屏：纵向排列
      return Column(
        children: [
          Container(height: 100, color: Colors.red),
          Container(height: 100, color: Colors.blue),
        ],
      );
    } else {
      // 宽屏：横向排列
      return Row(
        children: [
          Expanded(
            child: Container(height: 200, color: Colors.red),
          ),
          Expanded(
            child: Container(height: 200, color: Colors.blue),
          ),
        ],
      );
    }
  },
)
```

常见的布局方式：

- 手机或窄屏：使用 `Column`，纵向排列内容。
- 平板或中等屏幕：适当增加内容区域。
- 桌面或宽屏：使用 `Row`、`GridView` 等组件充分利用空间。

`600` 只是示例断点，实际开发时应根据页面内容确定合适的尺寸。

## 2.4 MouseRegion 鼠标交互

在桌面应用和 Web 中，可以使用 `MouseRegion` 监听鼠标进入和离开组件的事件。

常见回调：

- `onEnter`：鼠标进入组件区域时触发。
- `onExit`：鼠标离开组件区域时触发。
- `onHover`：鼠标在组件区域内移动时触发。

```dart
MouseRegion(
  cursor: SystemMouseCursors.click, // 鼠标悬停时显示手形光标
  onEnter: (_) {
    print('鼠标进入');
  },
  onExit: (_) {
    print('鼠标离开');
  },
  child: Container(
    width: 200,
    height: 100,
    color: Colors.blue,
    child: Center(
      child: Text('将鼠标移动到这里'),
    ),
  ),
)
```

注意：`MouseRegion` 主要用于鼠标交互，不会自动实现点击功能。需要处理点击事件时，可以配合 `GestureDetector` 或 `InkWell` 使用。

## 2.5 Flutter Desktop 项目构建

Flutter Desktop 项目开发完成后，需要将 Dart 代码编译为对应操作系统可以运行的桌面应用程序。

Flutter 支持 Windows、macOS 和 Linux 三种桌面平台。不同平台需要在对应的操作系统环境中进行构建。

### 2.5.1 启用桌面平台支持

首次开发桌面应用时，可以通过以下命令启用对应平台：

```bash
flutter config --enable-windows-desktop
flutter config --enable-macos-desktop
flutter config --enable-linux-desktop
```

### 2.5.2 构建 Windows 应用

在项目根目录执行：

```bash
flutter build windows
```

构建完成后，生成的文件位于：

```
build/windows/x64/runner/Release/
```

其中：

- `.exe`：Windows 应用程序的主执行文件。
- `.dll`：应用程序运行所需的动态链接库。
- `data/`：应用程序运行所需的数据文件。

**注意：** 发布 Windows 应用时，需要将整个 `Release` 文件夹一起分发，不能只复制 `.exe` 文件。

### 2.5.3 构建 macOS 应用

在 macOS 系统中执行：

```bash
flutter build macos
```

构建完成后，生成的应用位于：

```
build/macos/Build/Products/Release/
```

其中 `.app` 文件就是 macOS 应用程序。

### 2.5.4 构建 Linux 应用

在 Linux 系统中执行：

```bash
flutter build linux
```

构建完成后，生成的文件位于：

```
build/linux/x64/release/bundle/
```

该目录包含应用程序及其运行所需的动态库和资源文件，需要整体分发。

### 2.5.5 Release 与 Debug 模式

Flutter 默认使用 Release 模式进行构建，也可以通过以下参数指定构建模式：

| 参数          | 说明               |
| ----------- | ---------------- |
| `--debug`   | 调试模式，方便开发和排查问题   |
| `--profile` | 性能分析模式，用于性能测试    |
| `--release` | 发布模式，经过优化，适合正式分发 |

例如：

```bash
flutter build windows --release --verbose
```

## 2.6 鼠标滚轮平滑滚动

在开发 Flutter Desktop、Flutter Web 时，你是否遇到过，使用鼠标滚轮浏览页面时，可能会出现滚动不够连贯，像一格一格跳动，有时还一抖一抖的情况？

**造成这种情况的原因：**

Flutter 默认的滚动机制主要负责响应滚动输入并更新页面位置，而桌面端鼠标滚轮通常以离散的滚动事件传递滚动量。Flutter 对这些滚动事件的处理方式与普通 HTML 网页的原生滚动机制有所不同，因此在某些设备和浏览器环境下，可能出现滚动不够连贯的情况。

**别急，以下是解决方法：**

可以使用第三方插件 `scroll_animator` 改善滚动体验。它能够为鼠标滚轮、触控板和键盘等滚动操作添加平滑动画。

### 2.6.1 安装依赖

在项目终端中执行：

```bash
flutter pub add scroll_animator
```

然后在需要使用的 Dart 文件中导入：

```dart
import 'package:scroll_animator/scroll_animator.dart';
```

### 2.6.2 配置滚动动画

在 `MaterialApp` 或 `MaterialApp.router` 中配置 `AnimatedScrollAction`，用于处理通过 `ScrollIntent` 触发的动画滚动操作。

例如：

```dart
MaterialApp(
  actions: {
    ...WidgetsApp.defaultActions,
    ScrollIntent: AnimatedScrollAction(),
  },
  home: const HomePage(),
);
```

或者是：

```dart
MaterialApp.router(
  routerConfig: router,
  actions: {
    ...WidgetsApp.defaultActions,
    ScrollIntent: AnimatedScrollAction(),
  },
);
```

其中：

- `AnimatedScrollAction`：为通过 `ScrollIntent` 触发的滚动操作添加动画处理。
- `WidgetsApp.defaultActions`：保留 Flutter 默认的操作配置，避免覆盖原有行为。

### 2.6.3 Flutter Desktop 平滑滚动

使用 `AnimatedPrimaryScrollController` 包裹需要平滑滚动的页面。

```dart
import 'package:material_ui/material_ui.dart';
import 'package:scroll_animator/scroll_animator.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      actions: {
        ...WidgetsApp.defaultActions,
        ScrollIntent: AnimatedScrollAction(),
      },
      home: const HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return AnimatedPrimaryScrollController(
      animationFactory: const ChromiumEaseInOut(),
      child: Scaffold(
        appBar: AppBar(title: const Text('首页')),
        body: ListView.builder(
          primary: true, // 使用外层提供的动画滚动控制器
          itemCount: 100,
          itemBuilder: (context, index) {
            return ListTile(
              title: Text('列表项目 ${index + 1}'),
            );
          },
        ),
      ),
    );
  }
}
```

**主要参数说明**

- `AnimatedPrimaryScrollController`：为子组件提供动画滚动控制器，并自动管理控制器的生命周期。
- `animationFactory`：指定滚动动画效果。`ChromiumEaseInOut` 可以实现类似 Chromium 浏览器的缓动滚动效果。
- `AnimatedScrollAction`：替换默认的滚动操作，使鼠标滚轮滚动能够使用动画效果。
- `primary: true`：让可滚动组件使用外层提供的滚动控制器。
- 支持 `primary` 属性的常见滚动组件包括：
  - `ListView`
  - `GridView`
  - `SingleChildScrollView`
  - `CustomScrollView`

**注意事项：**

1. `AnimatedPrimaryScrollController` 应当包裹需要平滑滚动的页面。
2. 如果页面中有多个独立的滚动区域，需要根据实际情况分别管理滚动控制器。

### 2.6.4 在 go_router 中使用平滑滚动

如果 Flutter Web 项目使用 `go_router` 管理路由，可以在每个需要平滑滚动的路由页面外层分别包裹 `AnimatedPrimaryScrollController`。

例如：

```dart
import 'package:material_ui/material_ui.dart';
import 'package:go_router/go_router.dart';
import 'package:scroll_animator/scroll_animator.dart';

// 配置路由
final GoRouter router = GoRouter(
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) {
        return AnimatedPrimaryScrollController(
          animationFactory: const ChromiumEaseInOut(),
          child: const HomePage(),
        );
      },
    ),
    GoRoute(
      path: '/article',
      builder: (context, state) {
        return AnimatedPrimaryScrollController(
          animationFactory: const ChromiumEaseInOut(),
          child: const ArticlePage(),
        );
      },
    ),
  ],
);

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: router,
      actions: {
        ...WidgetsApp.defaultActions,
        ScrollIntent: AnimatedScrollAction(),
      },
    );
  }
}

// 首页
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('首页')),
      body: ListView.builder(
        primary: true, // 使用外层提供的动画滚动控制器
        itemCount: 100,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text('首页第 ${index + 1} 项'),
            onTap: () => context.push('/article'),
          );
        },
      ),
    );
  }
}

// 文章页
class ArticlePage extends StatelessWidget {
  const ArticlePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('文章页')),
      body: ListView.builder(
        primary: true, // 使用外层提供的动画滚动控制器
        itemCount: 100,
        itemBuilder: (context, index) {
          return ListTile(
            title: Text('文章内容 ${index + 1}'),
          );
        },
      ),
    );
  }
}
```

# 第三章 Flutter Web

## 3.1 go_router 路由管理

Flutter 原生的 `Navigator` 可以实现页面跳转，但在 Web 开发中，通常还需要考虑 URL 地址、浏览器前进后退、页面刷新以及直接访问指定页面等问题。

推荐使用第三方插件 `go_router` 管理路由。

### 3.1.1 安装插件

```bash
flutter pub add go_router
```

### 3.1.2 配置路由

可以在项目中创建 `router.dart`，统一管理页面路由。

```dart
import 'package:material_ui/material_ui.dart';
import 'package:go_router/go_router.dart';

// 路由配置
final GoRouter router = GoRouter(
  initialLocation: '/', // 默认首页
  routes: [
    GoRoute(
      path: '/',
      pageBuilder: (context, state) => NoTransitionPage(
        child: const HomePage(),
      ),
    ),
    GoRoute(
      path: '/about',
      pageBuilder: (context, state) => NoTransitionPage(
        child: const AboutPage(),
      ),
    ),
  ],
);

// 首页
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            context.go('/about'); // 跳转到关于页面
          },
          child: const Text('关于我们'),
        ),
      ),
    );
  }
}

// 关于页面
class AboutPage extends StatelessWidget {
  const AboutPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            context.pop(); // 返回上一页面
          },
          child: const Text('返回'),
        ),
      ),
    );
  }
}
```

### 3.1.3 在 MaterialApp 中使用

配置好路由后，需要使用 `MaterialApp.router` 替代普通的 `MaterialApp`。

```dart
MaterialApp.router(
  routerConfig: router,
  title: 'Flutter Web',
)
```

### 3.1.4 常用路由操作

```dart
// 根据路径跳转
context.go('/about');

// 根据路由名称跳转
context.goNamed('about');

// 返回上一页面
context.pop();
```

注意：

- `context.go()` 会导航到指定地址，并根据路由配置更新当前页面栈。
- `context.pop()` 用于弹出当前路由，返回上一页面。
- 如果需要保留当前页面并将新页面压入导航栈，可以使用 `context.push()`。
- `go_router` 支持路径参数、查询参数、嵌套路由和重定向等功能。

使用 `go_router` 后，Web 页面可以拥有独立的 URL，例如 `/about`，用户可以直接访问该地址，也可以通过浏览器的前进和后退按钮进行导航。

### 3.1.5 路由守卫

在实际应用中，某些页面可能需要登录后才能访问，或者需要根据用户的状态自动跳转到指定页面。`go_router` 提供了 `redirect` 回调，可用于实现基础的路由守卫。

**基本用法**

在 `GoRouter` 中配置 `redirect: (context, state)`：

* `state.matchedLocation`：获取当前正在访问/匹配到的路由路径（例如 `'/login'`、`'/'`），用于判断用户当前所处或即将前往的页面。
* 返回 `null`：允许正常跳转到目标页面（放行）。
* 返回目标路径（例如 `'/login'`）：将当前导航重定向到该路径。

```dart
import 'package:material_ui/material_ui.dart';
import 'package:go_router/go_router.dart';

// 示例登录状态（实际项目中通常由状态管理提供）
bool isLoggedIn = false;

final GoRouter router = GoRouter(
  initialLocation: '/',
  redirect: (context, state) {
    final bool loggingIn = state.matchedLocation == '/login';

    // 未登录且不在登录页，跳转到登录页
    if (!isLoggedIn && !loggingIn) {
      return '/login';
    }

    // 已登录但当前在登录页，跳转到首页
    if (isLoggedIn && loggingIn) {
      return '/';
    }

    // 放行
    return null;
  },
  routes: [
    GoRoute(
      path: '/',
      pageBuilder: (context, state) => NoTransitionPage(
        child: const HomePage(),
      ),
    ),
    GoRoute(
      path: '/login',
      pageBuilder: (context, state) => NoTransitionPage(
        child: const LoginPage(),
      ),
    ),
    GoRoute(
      path: '/about',
      pageBuilder: (context, state) => NoTransitionPage(
        child: const AboutPage(),
      ),
    ),
  ],
);

class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            context.go('/about');
          },
          child: const Text('前往关于页面'),
        ),
      ),
    );
  }
}

class LoginPage extends StatelessWidget {
  const LoginPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            isLoggedIn = true;
            context.go('/');
          },
          child: const Text('模拟登录'),
        ),
      ),
    );
  }
}

class AboutPage extends StatelessWidget {
  const AboutPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            context.pop();
          },
          child: const Text('返回'),
        ),
      ),
    );
  }
}

```

**注意事项**

* **避免重定向死循环**：当未登录时，必须先判断 `state.matchedLocation != '/login'` 再返回 `'/login'`；如果已经在 `'/login'` 还继续返回 `'/login'`，会导致重复重定向。
* **Web 刷新与直接访问 URL**：在 Flutter Web 中，用户刷新页面或直接在地址栏输入受保护路径时，`redirect` 会参与路由解析，有助于防止未登录状态直接进入受限页面。
* **结合状态管理**：当登录状态存储在状态管理方案中，且需要在状态变化时自动触发守卫判断时，通常会结合状态监听机制（例如 `refreshListenable` 或在状态层驱动路由）来实现动态响应。

## 3.2 修改网页标题和图标

Flutter Web 项目的网页标题和浏览器标签页图标，主要通过 `web/index.html` 配置。

打开项目中的：

```
web/index.html
```

找到相关配置并修改：

```html
<head>
  <!-- 网页标题 -->
  <title>我的网站</title>

  <!-- 浏览器标签页图标 -->
  <link rel="icon" type="image/png" href="favicon.png">
</head>
```

其中：

- `<title>` 用于设置浏览器标签页显示的标题。
- `favicon.png` 用于设置浏览器标签页显示的网站图标。

可以将自己的图标文件放入 `web/` 目录，并修改对应的文件名和路径。

注意：这里修改的是网页本身的 HTML 配置，与 Flutter 中 `MaterialApp` 的 `title` 属性不是同一个概念。

## 3.3 Flutter Web 项目构建

Flutter Web 项目开发完成后，需要将 Dart 代码编译成浏览器能够运行的静态文件。

### 3.3.1 开发调试

使用 Chrome 运行 Web 项目：

```bash
flutter run -d chrome
```

### 3.3.2 Release 构建

**1. 普通 JavaScript 构建：**

```bash
flutter build web --release --verbose
```

其中：

* `--release` 表示使用发布模式进行构建，也是默认构建模式。
* `--verbose` 表示显示详细的构建日志，方便排查构建过程中的问题。

**2. WebAssembly（Wasm）构建：**

```bash
flutter build web --wasm --release --verbose
```

其中：

* `--wasm` 表示启用 WebAssembly 编译（通过 `dart2wasm` 生成 Wasm 产物，同时仍会保留 JavaScript 回退产物，在不支持 WasmGC 的浏览器上自动回退到 JS 版本）。

**注意：**

* 启用 `--wasm` 前，项目代码与三方插件需兼容 Wasm（避免使用已淘汰的 `dart:html`、`package:js` 等旧互操作方式，推荐迁移至 `package:web` 与 `dart:js_interop`）。
* 若需在生产环境开启多线程渲染相关能力，部署服务器通常需要配置 `Cross-Origin-Embedder-Policy`（COEP）与 `Cross-Origin-Opener-Policy`（COOP）响应头。

**3. 构建完成后，生成的文件默认位于：**

```
build/web/
```

部署时需要将整个目录中的内容上传到 Web 服务器。

## 3.4 Nginx 部署 Flutter Web

Flutter Web 构建后得到的是静态文件，不需要在服务器上安装 Flutter SDK，也不需要运行 Dart 服务。

只需要使用 Nginx 等 Web 服务器提供静态文件即可。

假设将构建文件上传到服务器：

```
D:\Web\flutter_web\
```

Nginx 可以配置为：

```nginx
server {
    listen 80;
    server_name example.com;

    # Flutter Web 构建文件所在目录
    root D:/Web/flutter_web;
    index index.html;

    # 静态资源不存在时返回 404
    location ~* \.(js|mjs|wasm)$ {
        try_files $uri =404;
        # 禁用强缓存，每次请求都向服务器校验是否更新
        add_header Cache-Control "no-cache, must-revalidate" always;
    }

    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache, must-revalidate" always;
    }
}
```

配置完成后，重载 Nginx，即可通过浏览器访问部署好的 Flutter Web 项目。

## 3.5 CORS 跨域问题

CORS（Cross-Origin Resource Sharing，跨域资源共享）是浏览器的一种跨域访问机制。

由于 Flutter Web 运行在浏览器中，因此网络请求会受到浏览器同源策略的限制。

例如，当前端部署在 `https://www.example.com`，而后端部署在 `https://api.example.com` 时，由于主机名不同，属于不同源，浏览器可能会阻止跨域请求。

### 3.5.1 使用 Nginx 反向代理

如果 Flutter Web 和 Django REST Framework 部署在同一台服务器上，可以通过 Nginx 反向代理，让前端和后端共用同一个域名，从而避免浏览器跨域问题。

首先，需要了解两者的工作方式：

- **Flutter Web**：项目构建后会生成 HTML、JavaScript、图片等静态文件，这些文件由 Nginx 提供给浏览器，最终由用户的浏览器运行 Flutter 应用。
- **Django REST Framework**：继续运行在服务器上，负责处理 API 请求并返回 JSON 数据。

Nginx 同时负责提供 Flutter Web 静态文件和转发 Django API 请求。

例如：

```text
https://www.example.com/       Flutter Web
https://www.example.com/api/   Django REST Framework
```

用户访问网站时，Nginx 会根据请求路径决定如何处理：

- 访问 `/`：读取 Flutter Web 静态文件并返回给浏览器。
- 访问 `/api/`：将请求转发给 Django 后端，获取处理结果后再返回给浏览器。

Nginx 配置示例：

```nginx
server {
    listen 443 ssl;
    server_name www.example.com;

    # Flutter Web 静态文件
    root D:/Web/flutter_web;
    index index.html;

    location ~* \.(js|mjs|wasm)$ {
        try_files $uri =404;
        add_header Cache-Control "no-cache, must-revalidate" always;
    }

    # Django API 反向代理
    location /api/ {
        proxy_pass http://127.0.0.1:8000/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # Flutter Web 路由
    location / {
        try_files $uri $uri/ /index.html;
        add_header Cache-Control "no-cache, must-revalidate" always;
    }
}
```

Flutter 使用 Dio 请求 API 时，可以直接使用相对路径：

```dart
final dio = Dio(
  BaseOptions(
    baseUrl: '/api/',
  ),
);
```

例如，执行 `dio.get('users/')`，浏览器实际请求的是：

```text
https://www.example.com/api/users/
```

Nginx 收到请求后，将其转发给 Django：

```text
http://127.0.0.1:8000/users/
```

Django 处理请求并返回 JSON 数据，Nginx 再将结果返回给浏览器。

这样，浏览器访问前端和 API 时使用的是相同的协议、域名和端口，因此不需要额外配置 CORS。

## 3.6 首屏加载解决方案

Flutter Web 首次打开时，需要下载并加载 Flutter 引擎、Dart 编译产物以及相关资源，可能需要等待一段时间。

为了避免用户看到空白页面，可以在 Flutter 应用启动之前，先显示一个加载提示，例如“正在加载中，请稍后”以及圆形加载圈。

可以通过修改 `web/index.html` 实现。

### 3.6.1 添加加载界面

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

### 3.6.2 工作原理

1. 浏览器打开网页时，首先显示 HTML 中的加载界面。
2. Flutter 默认启动脚本开始加载 Flutter 引擎和应用资源。
3. Flutter 完成初始化并绘制第一帧后，触发 `flutter-first-frame` 事件。
4. 浏览器监听到该事件，延迟 500 毫秒自动隐藏加载界面，显示 Flutter 应用。

注意：

- 不需要自行创建或修改 `flutter_bootstrap.js`，保留 Flutter 项目默认生成的启动脚本即可。
- `flutter-first-frame` 表示 Flutter 已经完成首帧渲染，并不代表页面中的网络请求、图片等资源全部加载完成。
- 这是浏览器 HTML 层面的加载界面，而不是 Flutter 的 `CircularProgressIndicator`，主要用于改善 Web 应用首次启动时的视觉体验。