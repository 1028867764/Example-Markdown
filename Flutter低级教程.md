# 第一章 命令行

## 1.1 安装与配置

- 略，不懂的请问 AI

## 1.2 创建 Flutter 项目

### 1.2.1 方法一：使用 VS Code 创建

1. 打开 VS Code。
2. 按下 `Ctrl + Shift + P`，打开命令面板。
3. 输入并选择 `Flutter: New Project`。
4. 选择 `Application`（应用程序）。
5. 选择项目保存位置。
6. 输入项目名称，等待创建完成。

### 1.2.2 方法二：使用命令行创建

```bash
# 创建 Flutter 项目
flutter create my_app

# 进入项目目录
cd my_app

# 使用 VS Code 打开项目
code .
```

项目名称建议使用小写字母，多个单词之间使用下划线，例如 `my_app`、`student_app`。

### 1.2.3 常用创建命令

```bash
# 创建普通 Flutter 应用
flutter create my_app

# 指定项目支持的平台
flutter create --platforms=android,windows,web my_app

# 查看 Flutter 支持的平台
flutter devices
```

## 1.3 运行与调试 Flutter 项目

Flutter 支持 Android、Windows、Web 等多个平台，可以根据需要选择运行目标。

### 1.3.1 查看可用设备

```bash
# 查看当前连接的设备和可用运行目标
flutter devices
```

### 1.3.2 运行项目

```bash
# 自动选择可用设备运行
flutter run

# 指定 Android 设备运行
flutter run -d android

# 指定 Windows 桌面运行
flutter run -d windows

# 指定 Chrome 浏览器运行
flutter run -d chrome
```

也可以在 VS Code 中：

1. 打开 Flutter 项目。
2. 点击右下角的设备名称，选择运行设备。
3. 按下 `F5` 或点击 `Run > Start Debugging` 启动调试。

### 1.3.3 热重载与热重启

Flutter 提供了两种常用的开发调试方式：

- **热重载（Hot Reload）**：重新加载代码修改，通常能够保留当前应用的状态。
- **热重启（Hot Restart）**：重新启动应用，应用状态会被重置。

在 VS Code 中，保存代码通常就会触发热重载（需要启用相关设置）。

在终端运行 `flutter run` 时，可以使用以下快捷键：

| 快捷键 | 功能   |
| --- | ---- |
| `r` | 热重载  |
| `R` | 热重启  |
| `q` | 退出运行 |

### 1.3.4 调试代码

可以在 VS Code 中使用断点（Breakpoint）调试程序：

1. 点击代码行号左侧，设置断点。
2. 按下 `F5` 启动调试。
3. 当程序运行到断点时，会暂停执行。
4. 可以查看变量、调用堆栈，并逐步执行代码。

常用调试快捷键：

| 快捷键   | 功能      |
| ----- | ------- |
| `F5`  | 开始或继续调试 |
| `F9`  | 添加或取消断点 |
| `F10` | 单步跳过    |
| `F11` | 单步进入    |

## 1.4 Flutter 项目依赖管理

Flutter 使用 `pubspec.yaml` 文件管理项目的基本信息、依赖包、资源文件和字体等。

该文件位于 Flutter 项目根目录。

### 1.4.1 添加依赖包

例如，需要在项目中使用 `http` 网络请求库：

```yaml
dependencies:
  flutter:
    sdk: flutter

  # 添加 HTTP 网络请求库
  http: ^1.6.0
```

添加完成后，在终端执行：

```bash
# 安装项目依赖
flutter pub get
```

也可以直接使用命令添加依赖：

```bash
# 添加 http 依赖
flutter pub add http
```

如果需要移除依赖：

```bash
# 移除 http 依赖
flutter pub remove http
```

### 1.4.2 添加资源文件（Assets）

Flutter 不会自动加载项目中的图片、JSON、音频等资源文件，需要在 `pubspec.yaml` 中声明。

例如，项目目录中有一个 `assets/images/` 文件夹：

```yaml
flutter:
  # 声明图片资源目录
  assets:
    - assets/images/
```

声明后，就可以在代码中使用：

```dart
Image.asset('assets/images/logo.png');
```

也可以单独声明某个文件：

```yaml
flutter:
  assets:
    - assets/images/logo.png
    - assets/data/config.json
```

### 1.4.3 添加字体

例如，项目中有一个字体文件 `assets/fonts/custom.ttf`：

```yaml
flutter:
  fonts:
    - family: CustomFont
      fonts:
        - asset: assets/fonts/custom.ttf
```

使用时：

```dart
Text(
  'Hello Flutter',
  style: TextStyle(
    fontFamily: 'CustomFont',
  ),
);
```

### 1.4.4 依赖版本管理

依赖版本通常使用以下几种写法：

```yaml
dependencies:
  # 固定使用指定版本
  http: 1.6.0

  # 允许使用兼容的较新版本
  provider: ^6.1.5

  # 使用大于等于指定版本的版本
  dio: '>=5.0.0'
```

其中，`^` 表示允许更新到符合兼容性约束的较新版本，但不会自动跨越不兼容的主版本。

### 1.4.5 常用依赖管理命令

```bash
# 获取依赖
flutter pub get

# 添加依赖
flutter pub add 包名

# 移除依赖
flutter pub remove 包名

# 更新依赖
flutter pub upgrade

# 检查依赖是否存在过时版本
flutter pub outdated
```

## 1.5 Flutter 项目构建

Flutter 项目构建是指将 Flutter 源代码编译成可以在不同平台运行或发布的程序。

Flutter 支持 Android、iOS、Windows、macOS、Linux 和 Web 等平台。

### 1.5.1 构建 Android 应用

在项目根目录下执行：

```bash
// 构建 APK 安装包
flutter build apk

// 构建 APK（按 CPU 架构拆分）
flutter build apk --split-per-abi

// 构建 Android App Bundle（用于 Google Play 发布）
flutter build appbundle
```

构建完成后，文件通常位于：

```
build/app/outputs/flutter-apk/
build/app/outputs/bundle/release/
```

### 1.5.2 构建 iOS 应用

在 macOS 环境下执行：

```bash
// 构建 iOS 应用
flutter build ios

// 构建 IPA 安装包
flutter build ipa
```

构建完成后，相关文件通常位于：

```
build/ios/
build/ios/ipa/
```

注意：iOS 应用必须使用 macOS 和 Xcode 进行构建。

### 1.5.3 构建 Windows 应用

在 Windows 环境下执行：

```bash
flutter build windows
```

构建完成后，程序通常位于：

```
build/windows/x64/runner/Release/
```

该目录包含 `.exe` 可执行文件以及运行所需的动态链接库和资源文件，需要将整个目录一起分发。

### 1.5.4 构建 macOS 应用

在 macOS 环境下执行：

```bash
flutter build macos
```

构建完成后，应用通常位于：

```
build/macos/Build/Products/Release/
```

### 1.5.5 构建 Linux 应用

在 Linux 环境下执行：

```bash
flutter build linux
```

构建完成后，程序通常位于：

```
build/linux/x64/release/bundle/
```

需要将整个 `bundle` 目录一起分发。

### 1.5.6 构建 Web 应用

在项目根目录下执行：

```bash
flutter build web --wasm
```

构建完成后，生成的网页文件位于：

```
build/web/
```

该目录包含 HTML、JavaScript、资源文件等，可以部署到 Nginx 等 Web 服务器上，通过浏览器访问。

### 1.5.7 常用构建参数

Flutter 提供了一些常用的构建参数：

```bash
// 指定构建模式
flutter build apk --release
flutter build apk --debug
flutter build apk --profile

// 指定 Dart 入口文件
flutter build apk -t lib/main_dev.dart

// 指定应用版本号
flutter build apk --build-name=1.0.0 --build-number=1

// 输出详细的构建日志，方便排查错误
flutter build apk --verbose

// 清理之前的构建文件
flutter clean
```

**注意：**

- `--release`：使用 Release 模式构建，适合正式发布。
- `--debug`：使用 Debug 模式构建，适合开发和调试。
- `--profile`：使用 Profile 模式构建，主要用于性能分析。
- `-t`：指定 Dart 入口文件。
- `--build-name`：设置应用版本名称。
- `--build-number`：设置应用内部构建版本号。
- `--verbose`：输出详细的构建日志，方便排查构建过程中的错误。
- `flutter clean`：清理之前生成的构建文件，不会删除项目源代码。

`flutter build` 默认使用 Release 模式，因此正式发布时通常不需要额外指定 `--release`。

## 1.6 Flutter 项目目录结构简介

使用 `flutter create` 创建项目后，会自动生成一系列文件和文件夹。

常见项目目录结构如下：

```
my_app/
│
├── android/                # Android 平台相关配置
│
├── ios/                    # iOS 平台相关配置
│
├── web/                    # Web 平台相关文件
│
├── windows/                # Windows 桌面平台相关配置
│
├── linux/                  # Linux 桌面平台相关配置
│
├── macos/                  # macOS 桌面平台相关配置
│
├── build/                  # 项目构建生成的文件
│
├── lib/                    # Dart 源代码目录
│   └── main.dart           # 程序入口文件
│
├── test/                   # 单元测试与组件测试
│
├── assets/                 # 自己创建的资源目录
│   ├── images/             # 图片资源
│   ├── fonts/              # 字体资源
│   └── data/               # JSON 等数据文件
│
├── pubspec.yaml            # 项目配置与依赖管理文件
│
├── pubspec.lock            # 锁定依赖包的具体版本
│
├── analysis_options.yaml   # Dart 代码静态分析规则
│
└── README.md               # 项目说明文件
```

**主要文件和目录说明：**

| 文件或目录                   | 作用                            |
| ----------------------- | ----------------------------- |
| `lib/`                  | 存放 Dart 源代码，是日常开发的主要目录        |
| `lib/main.dart`         | Flutter 应用程序的默认入口文件           |
| `build/`                | 并不是项目创建时一定就存在的目录，它通常在首次构建或运行项目后生成 |
| `assets/`               | 存放图片、字体、JSON 等项目资源，需要在配置文件中声明 |
| `pubspec.yaml`          | 管理依赖、资源、字体和项目基本信息             |


`build/` 目录说明：

- 存放 Flutter 编译生成的文件，包括不同平台的构建产物和中间文件。
- 执行 `flutter run`、`flutter build apk`、`flutter build web` 等命令时，通常会生成或更新该目录。
- 不需要手动修改其中的文件。
- 通常不需要提交到 Git 版本管理中，默认会被 `.gitignore` 排除。
- 可以通过 `flutter clean` 清理构建文件，之后重新构建时会自动生成。

# 第二章 Flutter 核心概念

## 2.1 Material 和 Cupertino 组件库

Flutter 提供了两套常用的 UI 组件库：

- **Material**：遵循 Google Material Design 设计规范，提供 `MaterialApp`、`Scaffold`、`AppBar`、`ElevatedButton` 等组件。
- **Cupertino**：遵循 Apple iOS 设计规范，提供 `CupertinoApp`、`CupertinoButton`、`CupertinoNavigationBar` 等组件。

### 2.1.1 传统导入方式

在较早版本的 Flutter 中，Material 和 Cupertino 组件库直接包含在 Flutter SDK 中，可以通过以下方式导入：

```dart
import 'package:flutter/material.dart';   // Material 组件库
import 'package:flutter/cupertino.dart';   // Cupertino 组件库
```

### 2.1.2 新版本导入方式

**从 Flutter 3.50 开始**，Material 和 Cupertino 组件库逐步独立为单独的 Dart package，不再以原来的方式作为 Flutter Framework 内置组件库提供。

使用前需要安装对应的 package：

```bash
flutter pub add material_ui
flutter pub add cupertino_ui
```

然后使用新的导入方式：

```dart
import 'package:material_ui/material_ui.dart';
import 'package:cupertino_ui/cupertino_ui.dart';
```

### 2.1.3 组件库独立化的原因

Flutter 将 Material 和 Cupertino 组件库独立拆分，主要是为了让 UI 组件能够独立开发和更新，不再完全依赖 Flutter SDK 的发布周期。

这样既能加快组件更新速度（从原来的每三个月发布 --> 现在的每周发布），也能减轻 Flutter 核心框架的维护负担，并为未来支持更多设计风格（如 Windows Fluent UI）提供更大的灵活性。

### 2.1.4 本教程使用说明

本教程以 Material 组件库为主，使用 Material Design 风格构建界面。

后续示例默认使用以下导入方式：

```dart
import 'package:material_ui/material_ui.dart';
```

如果使用的是较早版本的 Flutter，或者项目仍然采用旧版内置组件库，则继续使用：

```dart
import 'package:flutter/material.dart';
```

注意：不同 Flutter 版本的组件库组织方式可能不同，实际开发时应以当前 SDK 和 package 的官方迁移文档为准。

## 2.2 Widget 基本概念

在 Flutter 中，**Widget（组件）是构建用户界面的基本单位**。

无论是文本、按钮、图片，还是布局、页面，都由 Widget 组成。

例如：

```dart
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(MyApp());
}

// 创建应用程序的根组件
class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Center(
          child: Text('Hello Flutter!'),
        ),
      ),
    );
  }
}
```

上述代码中：

- `MyApp`：自定义的根组件，继承自 `StatelessWidget`。
- `MaterialApp`：应用程序的顶层组件，提供 Material Design 风格的基础环境。
- `Scaffold`：提供页面的基本结构。
- `Center`：将子组件居中显示。
- `Text`：显示文本。

**Widget 的主要特点：**

1. Flutter 采用组合的方式构建界面，即通过多个 Widget 相互嵌套形成完整页面。
2. Widget 通常是不可变的（Immutable），创建后其属性不能直接修改。
3. 当界面需要发生变化时，通常通过创建新的 Widget 来描述更新后的界面。

## 2.3 Widget Tree（组件树）

Flutter 通过树形结构组织 Widget，这种结构称为 **Widget Tree（组件树）**。

一个 Widget 可以包含一个或多个子 Widget，从而形成父子关系。

例如：

```dart
MaterialApp(
  home: Scaffold(
    body: Center(
      child: Column(
        children: [
          Text('Hello'),
          ElevatedButton(
            onPressed: () {
              print('按钮被点击');
            },
            child: Text('点击我'),
          ),
        ],
      ),
    ),
  ),
)
```

对应的组件树：

```
MaterialApp
└── Scaffold
    └── Center
        └── Column
            ├── Text
            └── ElevatedButton
                └── Text
```

**注意：**

- 父 Widget 负责组织和管理子 Widget。
- 子 Widget 可以继续包含其他 Widget。
- 通过嵌套和组合不同的 Widget，可以构建复杂的用户界面。

## 2.4 StatelessWidget

`StatelessWidget`（无状态组件）用于创建**不需要管理内部可变状态**的 Widget。

它的特点是：

1. 创建后不会维护自身的可变状态。
2. 通常根据构造函数传入的参数构建界面。
3. 当父 Widget 传入新的参数时，可以重新构建界面。

**示例：**

- 自定义无状态组件：

```dart
import 'package:material_ui/material_ui.dart';

class MyText extends StatelessWidget {
  // 定义组件配置参数
  final String text;

  // 构造函数
  const MyText({super.key, required this.text});

  // 重写父类的 build 方法，以便 Flutter 在需要构建界面时调用
  @override
  Widget build(BuildContext context) {
    return Text(
      text,
      style: const TextStyle(fontSize: 20),
    );
  }
}
```

- 使用自定义组件：

```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: MyText(text: 'Hello Flutter!'),
        ),
      ),
    );
  }
}
```

这里的 `MyText` 不需要维护内部状态，因此使用 `StatelessWidget` 即可。

## 2.5 StatefulWidget

`StatefulWidget`（有状态组件）用于创建**需要维护内部可变状态**的 Widget。

例如：

- 计数器。
- 开关按钮。
- 输入框。
- 需要根据用户操作改变界面的组件。

与 `StatelessWidget` 不同，`StatefulWidget` 通常由两部分组成：

1. `StatefulWidget`：负责定义组件的配置参数。
2. `State`：负责管理组件的可变状态。

**示例：**

- 自定义有状态组件

```dart
import 'package:material_ui/material_ui.dart';

// StatefulWidget 部分
class Counter extends StatefulWidget {
  const Counter({super.key});

// 重写 createState 方法
  @override
  State<Counter> createState() => _CounterState();
}

// State 部分
class _CounterState extends State<Counter> {
  int count = 0; // 定义可变状态

// 重写父类的 build 方法，以便 Flutter 在需要构建或更新界面时调用
  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        Text('当前计数：$count'),

        ElevatedButton(
          onPressed: () {
            setState(() {
              count++; // 修改状态
            });
          },
          child: const Text('增加'),
        ),
      ],
    );
  }
}
```

- 使用自定义组件

```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Scaffold(
        body: Center(
          child: Counter(),
        ),
      ),
    );
  }
}
```

点击按钮后，`count` 增加，Flutter 会重新执行 `build()`，从而更新界面。

## 2.6 State（状态）

**State（状态）是指在 Widget 运行过程中可能发生变化的数据。**

例如，计数器中的数字、开关的开闭状态、用户输入的内容等。

在 Flutter 中，状态通常分为两类：

1. **局部状态（Local State）**：只在某个 Widget 内部使用，例如计数器的数字。
2. **共享状态（Shared State）**：需要在多个 Widget 之间共享，例如用户登录信息、购物车数据等。

对于简单的局部状态，可以直接使用 `StatefulWidget` 和 `setState()` 管理。

例如：

```dart
class MySwitch extends StatefulWidget {
  const MySwitch({super.key});

  @override
  State<MySwitch> createState() => _MySwitchState();
}

class _MySwitchState extends State<MySwitch> {
  bool isOpen = false; // 保存开关状态

  @override
  Widget build(BuildContext context) {
    return Switch(
      value: isOpen, // 根据状态决定开关位置
      onChanged: (value) {
        setState(() {
          isOpen = value; // 更新状态
        });
      },
    );
  }
}
```

当用户切换开关时，`isOpen` 会发生变化，界面也会随之更新。

## 2.7 BuildContext

每个 Widget 都有自己的 `BuildContext`，可以通过它访问组件树中的相关信息。

**示例：**

```dart
import 'package:material_ui/material_ui.dart';

class MyPage extends StatelessWidget {
  const MyPage({super.key});

  @override
  Widget build(BuildContext context) {
    // 获取当前屏幕尺寸
    final size = MediaQuery.of(context).size;

    // 获取当前主题
    final theme = Theme.of(context);

    return Scaffold(
      body: Center(
        child: Text(
          '屏幕宽度：${size.width}',
          style: theme.textTheme.titleLarge,
        ),
      ),
    );
  }
}
```

## 2.8 生命周期（State Lifecycle）

在 Flutter 中，**生命周期主要指 State 对象从创建、初始化、更新到销毁所经历的一系列阶段**。

State 的生命周期主要涉及以下三个方法：

| 方法            | 作用                   |
| ------------- | -------------------- |
| `initState()` | State 初始化时调用，只调用一次   |
| `build()`     | 构建界面，在需要更新界面时可能调用多次  |
| `dispose()`   | State 永久销毁时调用，用于释放资源 |

**生命周期示意：**

```
State 对象创建
      │
      ▼
  initState()
      │
      ▼
    build()
      │
      ▼
  界面运行期间
      │
      ├── setState() → build()
      │
      └── 其他更新 → build()
      │
      ▼
   dispose()
      │
      ▼
  State 对象销毁
```

**示例：**

```dart
class MyPage extends StatefulWidget {
  const MyPage({super.key});

  @override
  State<MyPage> createState() => _MyPageState();
}

class _MyPageState extends State<MyPage> {

  @override
  void initState() {
    super.initState();

    // 初始化操作，例如启动定时器、监听器等
    print('State 初始化');
  }

  @override
  Widget build(BuildContext context) {
    print('构建界面');

    return const Scaffold(
      body: Center(
        child: Text('Hello Flutter!'),
      ),
    );
  }

  @override
  void dispose() {
    // 释放资源，例如取消监听器、定时器等
    print('State 销毁');

    super.dispose();
  }
}
```

**初学阶段重点掌握：**

- `initState()`：适合执行一次性的初始化操作。
- `build()`：负责构建界面，不应该在这里执行重复的初始化操作。
- `dispose()`：适合释放资源，避免内存泄漏。

## 2.9 setState() 状态更新机制

`setState()` 是 Flutter 中用于通知框架状态发生变化的方法。

当调用 `setState()` 时，Flutter 会将当前 State 标记为需要重新构建，随后重新执行对应的 `build()` 方法。

**示例：**

```dart
class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int count = 0;    // 创建和保存局部状态

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('当前计数：$count'),

        ElevatedButton(
          onPressed: () {
            setState(() {
              count++; // 修改局部状态
            });
          },
          child: const Text('增加'),
        ),
      ],
    );
  }
}
```

**执行过程：**

```
用户点击按钮
     │
     ▼
调用 setState()
     │
     ▼
修改 count 的值
     │
     ▼
Flutter 标记当前 State 需要更新
     │
     ▼
重新执行 build()
     │
     ▼
界面显示最新的 count
```

**注意事项：**

1. 修改状态时，需要通过 `setState()` 通知 Flutter 更新界面。
2. 不要在 `setState()` 中执行耗时操作或异步操作。
3. 不要在 `build()` 方法中反复调用 `setState()`，否则可能造成重复构建甚至无限循环。
4. 如果 Widget 已经销毁，不应该再调用 `setState()`。

## 2.10 Key 的作用

`Key` 用于帮助 Flutter 在 Widget Tree 更新时识别 Widget 的身份，从而判断新旧 Widget 是否对应同一个组件。

默认情况下，Flutter 主要根据 Widget 的类型和其在父级中的位置进行匹配。

当列表中的 Widget 发生插入、删除或顺序变化时，如果没有正确设置 Key，可能导致状态与对应的列表项错位。

**常见 Key 类型：**

| Key 类型      | 作用                                   |
| ----------- | ------------------------------------ |
| `ValueKey`  | 根据指定的值区分 Widget                      |
| `ObjectKey` | 根据对象身份区分 Widget                      |
| `UniqueKey` | 每次创建都会生成一个唯一的 Key                    |
| `GlobalKey` | 在整个应用范围内唯一，可以访问对应 Widget 的 State 等信息 |

**示例：ValueKey**

```dart
class UserItem extends StatefulWidget {
  final String name;

  const UserItem({
    super.key,  // 将 key 参数传递给父类构造函数
    required this.name,
  });

  @override
  State<UserItem> createState() => _UserItemState();
}

class _UserItemState extends State<UserItem> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: Text(widget.name),
      subtitle: Text('点击次数：$count'),
      trailing: IconButton(
        icon: const Icon(Icons.add),
        onPressed: () {
          setState(() {
            count++;
          });
        },
      ),
    );
  }
}

// 使用 ValueKey 区分列表中的不同项目
Column(
  children: [
    UserItem(key: const ValueKey('user1'), name: 'Tom'),
    UserItem(key: const ValueKey('user2'), name: 'Jack'),
    UserItem(key: const ValueKey('user3'), name: 'Lucy'),
  ],
)
```

这里通过 `ValueKey` 为每个列表项提供唯一标识，帮助 Flutter 在组件树更新时正确匹配对应的 Widget 和 State。

**注意：**

- `ValueKey` 是日常开发中比较常用的 Key。
- 对于动态列表，通常建议使用具有稳定唯一值的 Key，例如数据库记录 ID。
- `GlobalKey` 功能更强，但不应随意使用，因为它具有额外的管理开销。

# 第三章 Flutter 布局系统

Flutter 通过各种布局组件来控制界面中元素的位置、大小、间距和排列方式。

Flutter 的布局系统主要由以下几类组件组成：

- **基础布局组件**：Container、Row、Column、Stack 等。
- **空间与约束组件**：Expanded、Spacer、Padding、SizedBox、ConstrainedBox 等。
- **尺寸与屏幕信息组件**：LayoutBuilder、MediaQuery 等。
- **响应式布局**：根据屏幕尺寸动态调整界面布局。

## 3.1 布局基本原理

Flutter 的布局遵循一个重要原则：

**父组件向子组件传递约束，子组件根据约束确定自己的大小，父组件再决定子组件的位置。**

简单来说：

1. 父组件告诉子组件：你能使用多大的空间。
2. 子组件根据约束确定自己的宽度和高度。
3. 父组件决定子组件在界面中的位置。

例如：

```dart
Container(
  width: 200,
  height: 100,
  color: Colors.blue,
  child: Text('Hello Flutter'),
)
```

这里 Container 指定了自身的宽度为 200、高度为 100。

需要注意：子组件的尺寸不一定完全由自身决定，还会受到父组件传递的约束影响。

## 3.2 Scaffold

`Scaffold` 是 Flutter 提供的页面基本结构组件，通常用于构建一个完整的页面。

它提供了常见的页面区域，例如：

- `appBar`：顶部应用栏。
- `body`：页面主体内容。
- `drawer`：左侧抽屉菜单。
- `endDrawer`：右侧抽屉菜单。
- `bottomNavigationBar`：底部导航栏。
- `floatingActionButton`：悬浮操作按钮。
- `bottomSheet`：底部面板。

示例：

```dart
Scaffold(
  appBar: AppBar(
    title: Text('首页'),
  ),

  body: Center(
    child: Text('Hello Flutter'),
  ),

  // 底部导航栏
  bottomNavigationBar: BottomNavigationBar(
    items: [
      BottomNavigationBarItem(
        icon: Icon(Icons.home),
        label: '首页',
      ),
      BottomNavigationBarItem(
        icon: Icon(Icons.person),
        label: '我的',
      ),
    ],
  ),

  // 悬浮按钮
  floatingActionButton: FloatingActionButton(
    onPressed: () {},
    child: Icon(Icons.add),
  ),
)
```

**注意：** Scaffold 负责提供页面结构，本身并不负责具体的内容布局。

## 3.3 Container

### 3.3.1 基础用法

`Container` 是一个常用的基础布局组件，可以同时设置尺寸、背景颜色、内外边距、边框、圆角和对齐方式等。

常用属性：

| 属性            | 作用            |
| ------------- | ------------- |
| `width`       | 宽度            |
| `height`      | 高度            |
| `color`       | 背景颜色          |
| `padding`     | 内边距           |
| `margin`      | 外边距           |
| `alignment`   | 子组件对齐方式       |
| `decoration`  | 装饰，例如背景、边框、圆角 |
| `constraints` | 尺寸约束          |
| `child`       | 子组件           |

示例：

```dart
Container(
  // 宽高
  width: 200,
  height: 100,

  // 内边距
  padding: EdgeInsets.all(10),

  // 外边距
  margin: EdgeInsets.all(20),

  // 装饰
  decoration: BoxDecoration(
    // 背景颜色
    color: Colors.blue,
    // 圆角
    borderRadius: BorderRadius.circular(10),
    // 边框
    border: Border.all(
      color: Colors.black,
      width: 2,
    ),
  ),

  // 子组件
  child: Text(
    'Hello Flutter',
    style: TextStyle(color: Colors.white),
  ),
)
```

注意：`color` 和 `decoration` 不能同时设置背景颜色。如果需要设置背景颜色、边框和圆角，应当使用 `decoration`。

### 3.3.2 布局属性的常见写法

```dart
// <---------- EdgeInsets：设置内边距和外边距 ---------->
// 四周设置相同边距
EdgeInsets.all(10); 
// 分别设置水平和垂直边距
EdgeInsets.symmetric(horizontal: 10, vertical: 20); 
// 指定方向设置边距
EdgeInsets.only(left: 10, top: 20, right: 10, bottom: 20); 
// 按左、上、右、下的顺序设置边距
EdgeInsets.fromLTRB(10, 20, 10, 20); 


// <---------- BorderRadius：设置圆角 ---------->
// 四个角设置相同圆角
BorderRadius.circular(10); 
// 分别设置四个角的圆角
BorderRadius.only(
  topLeft: Radius.circular(10),
  topRight: Radius.circular(10),
  bottomLeft: Radius.circular(10),
  bottomRight: Radius.circular(10),
); 


// <---------- Border：设置边框 ---------->
// 四周设置相同边框
Border.all(color: Colors.black, width: 2);
// 分别设置不同方向的边框
Border(
  top: BorderSide(color: Colors.red, width: 2),
  bottom: BorderSide(color: Colors.blue, width: 1),
  left: BorderSide.none,
  right: BorderSide.none,
); 
```

### 3.3.3 设置阴影

可以通过 `decoration` 中的 `BoxDecoration` 设置阴影，使用 `boxShadow` 属性。

```dart
Container(
  width: 200,
  height: 100,
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(10), // 圆角
    boxShadow: [
      BoxShadow(
        color: Colors.black.withOpacity(0.2), // 阴影颜色
        blurRadius: 10, // 阴影模糊程度，数值越大越模糊
        spreadRadius: 2, // 阴影扩散范围，正值扩大，负值缩小
        offset: Offset(2, 4), // 阴影偏移量（水平、垂直）
      ),
    ],
  ),
)
```

## 3.4 Row 与 Column

`Row` 和 `Column` 用于排列多个子组件。

- `Row`：水平方向排列。
- `Column`：垂直方向排列。

常用属性：

| 属性                   | 作用          |
| -------------------- | ----------- |
| `children`           | 子组件列表       |
| `mainAxisAlignment`  | 主轴方向上的对齐方式  |
| `crossAxisAlignment` | 交叉轴方向上的对齐方式 |
| `mainAxisSize`       | 主轴占用空间的大小   |
| `spacing`            | 子组件之间的间距    |

其中：

- Row 的主轴是水平方向，交叉轴是垂直方向。
- Column 的主轴是垂直方向，交叉轴是水平方向。

### 3.4.1 mainAxisAlignment 常用枚举值

| 枚举值                              | 作用             |
| -------------------------------- | -------------- |
| `MainAxisAlignment.start`        | 起始位置对齐         |
| `MainAxisAlignment.end`          | 结束位置对齐         |
| `MainAxisAlignment.center`       | 居中对齐           |
| `MainAxisAlignment.spaceBetween` | 两端对齐，子组件之间均匀分布 |
| `MainAxisAlignment.spaceAround`  | 子组件周围均匀分布空间    |
| `MainAxisAlignment.spaceEvenly`  | 所有间隔均匀分布       |

### 3.4.2 crossAxisAlignment 常用枚举值

| 枚举值                          | 作用              |
| ---------------------------- | --------------- |
| `CrossAxisAlignment.start`   | 起始位置对齐          |
| `CrossAxisAlignment.end`     | 结束位置对齐          |
| `CrossAxisAlignment.center`  | 居中对齐            |
| `CrossAxisAlignment.stretch` | 拉伸子组件，使其占满交叉轴空间 |

### 3.4.3 mainAxisSize 常用枚举值

`mainAxisSize` 用于设置 Row 或 Column 在主轴方向上占用空间的大小。

| 枚举值 | 作用 |
| --- | --- |
| `MainAxisSize.max` | 尽可能占满主轴方向上的可用空间（默认值）。 |
| `MainAxisSize.min` | 尽可能缩小主轴方向上的占用空间，以适应子组件的大小。 |

示例：

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceEvenly,
  crossAxisAlignment: CrossAxisAlignment.center,
  mainAxisSize: MainAxisSize.min,
  children: [
    Icon(Icons.home),
    Icon(Icons.search),
    Icon(Icons.person),
  ],
)
```

### 3.4.4 枚举值简写

从 Dart 3.10 开始，Dart 引入了枚举值简写（Dot Shorthands）语法。

当枚举类型已经能够从上下文中推断出来时，可以省略枚举类型名称，直接使用 `.` 加枚举值。

例如：

```dart
// 完整写法
mainAxisAlignment: MainAxisAlignment.center,

// 简写
mainAxisAlignment: .center,
```

两种写法效果相同。

这种简写方式同样适用于其他能够推断枚举类型的属性，例如：

```dart
crossAxisAlignment: .start,
mainAxisAlignment: .spaceBetween,
mainAxisSize: .min,
```

对于初学者，建议先熟悉完整写法，再逐渐使用简写。

## 3.5 Stack 与 Positioned

`Stack` 用于将多个子组件堆叠在一起，后面的子组件覆盖前面的子组件。

`Positioned` 通常作为 Stack 的子组件，用于指定子组件相对于 Stack 边缘的位置。

常用属性：

| 组件         | 属性          | 作用        |
| ---------- | ----------- | --------- |
| Stack      | `children`  | 子组件列表     |
| Stack      | `alignment` | 子组件默认对齐方式 |
| Positioned | `top`       | 距离顶部的距离   |
| Positioned | `bottom`    | 距离底部的距离   |
| Positioned | `left`      | 距离左侧的距离   |
| Positioned | `right`     | 距离右侧的距离   |
| Positioned | `width`     | 宽度        |
| Positioned | `height`    | 高度        |

示例：

```dart
Stack(
  children: [
    // 底层容器
    Container(
      width: 300,
      height: 200,
      color: Colors.blue,
    ),

    // 右上角文字
    Positioned(
      top: 10,
      right: 10,
      child: Text(
        '推荐',
        style: TextStyle(color: Colors.white),
      ),
    ),
  ],
)
```

注意：`Positioned` 必须放在 `Stack` 中使用。

## 3.6 Expanded 与 Spacer

`Expanded` 和 `Spacer` 都用于 Row、Column 等 Flex 布局中分配剩余空间。

### 3.6.1 Expanded

`Expanded` 用于让子组件占据主轴方向上的剩余空间。

常用属性：

- `child`：子组件。
- `flex`：分配空间时使用的比例，默认值为 1。

示例：

```dart
Row(
  children: [
    Expanded(
      flex: 1,
      child: Container(
        height: 100,
        color: Colors.red,
      ),
    ),

    Expanded(
      flex: 2,
      child: Container(
        height: 100,
        color: Colors.blue,
      ),
    ),
  ],
)
```

两个组件按照 1:2 的比例分配可用宽度。

### 3.6.2 Spacer

`Spacer` 用于在 Row、Column 等 Flex 布局中创建弹性空白区域，自动占据剩余空间，从而控制其他子组件之间的距离。

常用属性：

- `flex`：控制空白区域占据剩余空间的比例，默认值为 1。

示例：

```dart
Row(
  children: [
    Text('左侧'),

    // 占据中间剩余空间
    Spacer(),

    Text('右侧'),
  ],
)
```

也可以通过 `flex` 控制多个 Spacer 的空间分配比例：

```dart
Row(
  children: [
    Text('A'),

    Spacer(flex: 1),

    Text('B'),

    Spacer(flex: 2),

    Text('C'),
  ],
)
```

两个 Spacer 按照 1:2 的比例分配剩余空间。

**与 SizedBox 的区别：**

- `SizedBox`：创建固定尺寸的空白区域。
- `Spacer`：创建弹性空白区域，根据剩余空间自动调整大小。

**注意：** Spacer 只能用于 Row、Column 等 Flex 布局中。

## 3.7 SizedBox 与 Padding

### 3.7.1 SizedBox

`SizedBox` 用于指定固定宽度和高度，也可以用于创建空白间距。

常用属性：

- `width`：宽度。
- `height`：高度。
- `child`：子组件。

示例：

```dart
Column(
  children: [
    Text('上面的文字'),

    // 创建 20 像素的垂直间距
    SizedBox(height: 20),

    Text('下面的文字'),
  ],
)
```

也可以指定组件尺寸：

```dart
SizedBox(
  width: 200,
  height: 100,
  child: ElevatedButton(
    onPressed: () {},
    child: Text('按钮'),
  ),
)
```

### 3.7.2 Padding

`Padding` 用于给子组件添加内边距。

常用属性：

- `padding`：设置内边距。
- `child`：子组件。

示例：

```dart
Padding(
  // 四周添加 20 像素内边距
  padding: EdgeInsets.all(20),

  child: Text('Hello Flutter'),
)
```

常见的 EdgeInsets 写法（同 `Container` ）：

```dart
EdgeInsets.all(10) // 四周相同
EdgeInsets.symmetric(horizontal: 10, vertical: 20) // 水平和垂直分别设置
EdgeInsets.only(left: 10, top: 20) // 指定方向设置
EdgeInsets.fromLTRB(10, 20, 30, 40) // 分别设置左、上、右、下
```

## 3.8 Align 与 Center

### 3.8.1 Align

`Align` 用于控制子组件在父组件中的对齐位置。

常用属性：

- `alignment`：对齐方式。
- `child`：子组件。

常见 Alignment 枚举值：

| 枚举值                      | 作用   |
| ------------------------ | ---- |
| `Alignment.topLeft`      | 左上角  |
| `Alignment.topCenter`    | 顶部居中 |
| `Alignment.topRight`     | 右上角  |
| `Alignment.centerLeft`   | 左侧居中 |
| `Alignment.center`       | 正中央  |
| `Alignment.centerRight`  | 右侧居中 |
| `Alignment.bottomLeft`   | 左下角  |
| `Alignment.bottomCenter` | 底部居中 |
| `Alignment.bottomRight`  | 右下角  |

示例：

```dart
Container(
  width: 200,
  height: 200,
  color: Colors.grey,

  child: Align(
    alignment: Alignment.bottomRight,
    child: Text('右下角'),
  ),
)
```

### 3.8.2 Center

`Center` 用于让子组件在父组件中居中显示。

示例：

```dart
Center(
  child: Text('居中显示'),
)

// 等价于：
Align(
    alignment: Alignment.center,
    child: Text('居中显示'),
)

```


## 3.9 ConstrainedBox

`ConstrainedBox` 用于给子组件添加尺寸约束，例如最小宽度、最大宽度、最小高度和最大高度。

常用属性：

- `constraints`：尺寸约束。
- `child`：子组件。

常用约束属性：

| 属性          | 作用   |
| ----------- | ---- |
| `minWidth`  | 最小宽度 |
| `maxWidth`  | 最大宽度 |
| `minHeight` | 最小高度 |
| `maxHeight` | 最大高度 |

示例：

```dart
ConstrainedBox(
  constraints: BoxConstraints(
    minWidth: 100,
    maxWidth: 300,
    minHeight: 50,
    maxHeight: 150,
  ),

  child: Container(
    color: Colors.blue,
    child: Text('Hello Flutter'),
  ),
)
```

这里子组件的宽度不能小于 100，也不能大于 300；高度不能小于 50，也不能大于 150。

注意：实际尺寸还会受到父组件传递的约束影响。

## 3.10 IntrinsicWidth 与 IntrinsicHeight

原理：自动取子组件中的最大宽（高）度，让 `Column`（`Row`）中的不同宽（高）度的子组件统一宽（高）度

### 3.10.1 IntrinsicWidth

让子组件按照其固有宽度进行布局。

例如，在 Column 中，多个子组件默认可能具有不同宽度，使用 IntrinsicWidth 可以让它们按照相同的固有宽度布局。

```dart
IntrinsicWidth(
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.stretch,
    children: [
      ElevatedButton(
        onPressed: () {},
        child: Text('确定'),
      ),

      ElevatedButton(
        onPressed: () {},
        child: Text('这是一个较长的按钮'),
      ),
    ],
  ),
)
```

### 3.10.2 IntrinsicHeight

让子组件按照其固有高度进行布局。

例如，让 Row 中的多个子组件具有相同的高度。

```dart
IntrinsicHeight(
  child: Row(
    children: [
      Container(
        width: 100, // 红色 Container 会被拉伸到 150 的高度
        color: Colors.red,
      ),

      Container(
        width: 100,
        height: 150,
        color: Colors.blue,
      ),
    ],
  ),
)
```

注意：这两个组件可能增加布局计算开销，不建议在复杂或大量重复的布局中频繁使用。

## 3.11 Wrap

`Wrap` 与 Row、Column 类似，也可以排列多个子组件。

不同之处在于：

**当当前方向的空间不足时，Wrap 会自动换行或换列。**

常用属性：

- `children`：子组件列表。
- `direction`：排列方向，默认为水平方向（从左到右）。
- `spacing`：主轴方向上的间距。
- `runSpacing`：不同排列行（或列）之间的间距。
- `alignment`：主轴对齐方式。
- `crossAxisAlignment`：交叉轴对齐方式。

示例：

```dart
Wrap(
  spacing: 10,
  runSpacing: 10,

  children: [
    Chip(label: Text('Flutter')),
    Chip(label: Text('Dart')),
    Chip(label: Text('Python')),
    Chip(label: Text('Django')),
    Chip(label: Text('JavaScript')),
  ],
)
```

当一行无法容纳更多组件时，会自动换到下一行。

如果想改为垂直方向，可以设置：
```dart
Wrap(
  direction: Axis.vertical,
  children: [
    // ...
  ],
)
```

## 3.12 LayoutBuilder

`LayoutBuilder` 可以获取父组件传递给它的布局约束，并根据可用空间动态调整子组件布局。

常用属性：

- `builder`：根据布局约束构建子组件。

示例：

```dart
LayoutBuilder(
  builder: (context, constraints) {

    // 获取父组件允许的最大宽度
    double width = constraints.maxWidth;

    if (width < 600) {
      // 空间较小时，垂直排列
      return Column(
        children: [
          Text('标题'),
          Text('内容'),
        ],
      );
    }

    // 空间较大时，水平排列
    return Row(
      children: [
        Text('标题'),
        Text('内容'),
      ],
    );
  },
)
```

`LayoutBuilder` 适合根据某个组件实际获得的可用空间调整布局。

## 3.13 MediaQuery

`MediaQuery` 用于获取当前设备或窗口的屏幕信息，例如屏幕宽度、高度、设备像素比和安全区域等。

常用属性：

| 属性                 | 作用               |
| ------------------ | ---------------- |
| `size.width`       | 屏幕宽度             |
| `size.height`      | 屏幕高度             |
| `devicePixelRatio` | 设备像素比            |
| `padding`          | 安全区域内边距          |
| `viewInsets`       | 被系统界面遮挡的区域，例如软键盘 |

示例：

```dart
Widget build(BuildContext context) {

  // 获取屏幕尺寸
  double screenWidth = MediaQuery.sizeOf(context).width;
  double screenHeight = MediaQuery.sizeOf(context).height;

  return Container(
    width: screenWidth * 0.8,
    height: screenHeight * 0.2,
    color: Colors.blue,
  );
}
```

这里：

- `MediaQuery.sizeOf(context)`：获取当前视图的尺寸。
- `width * 0.8`：宽度设置为屏幕宽度的 80%。
- `height * 0.2`：高度设置为屏幕高度的 20%。

注意：MediaQuery 获取的是当前视图的整体信息，而 LayoutBuilder 获取的是父组件传递的局部布局约束。

## 3.14 响应式布局

响应式布局（Responsive Layout）是指根据屏幕尺寸、可用空间等因素，自动调整界面布局，使界面能够适应不同尺寸的设备。

例如：

- 手机：采用单列布局。
- 平板：采用双列布局。
- 电脑：采用多列布局。

Flutter 没有强制要求使用某一种响应式布局方案，通常可以结合 `LayoutBuilder` 和 `MediaQuery` 实现。

**示例：根据屏幕宽度调整布局**

```dart
LayoutBuilder(
  builder: (context, constraints) {

    // 根据可用宽度决定每行显示多少列
    int columns;

    if (constraints.maxWidth < 600) {
      columns = 1; // 手机
    } else if (constraints.maxWidth < 1000) {
      columns = 2; // 平板
    } else {
      columns = 3; // 电脑
    }

    return GridView.count(
      crossAxisCount: columns,

      children: List.generate(6, (index) {
        return Card(
          child: Center(
            child: Text('项目 $index'),
          ),
        );
      }),
    );
  },
)
```

这里使用 `GridView.count` 创建网格布局，通过 `crossAxisCount` 控制每行显示的列数。

**常见响应式布局工具：**

| 组件              | 主要用途         |
| --------------- | ------------ |
| `MediaQuery`    | 获取屏幕尺寸等设备信息  |
| `LayoutBuilder` | 根据局部可用空间调整布局 |
| `Expanded`      | 按比例分配剩余空间    |
| `Spacer`        | 按比例分配剩余空间     |
| `Wrap`          | 空间不足时自动换行    |

# 第四章 Flutter 常用组件

Flutter 提供了大量内置组件（Widget），用于构建应用程序的界面。本章介绍一些常用组件，包括文本、图片、按钮、输入框、列表、网格、导航和消息提示等。

## 4.1 Text 文本组件

### 4.1.1 Text

`Text` 用于显示文本内容。

```dart
Text(
  'Hello Flutter',
  style: TextStyle(
    fontSize: 20,             // 字体大小
    color: Colors.blue,       // 字体颜色
    fontWeight: FontWeight.bold, // 字体粗细
  ),
  textAlign: TextAlign.center, // 文本对齐方式
  maxLines: 2,                 // 最多显示两行
  overflow: TextOverflow.ellipsis, // 超出部分显示省略号
)
```

常用属性：

- `style`：设置文本样式。
- `textAlign`：设置文本对齐方式。
- `maxLines`：限制最大显示行数。
- `overflow`：设置文本溢出时的显示方式。

### 4.1.2 SelectableText

默认情况下，`Text` 显示的文字不能直接通过长按进行选择和复制。

如果希望文字可以被用户选中和复制，可以使用 `SelectableText` 组件。

```dart
SelectableText(
  'Hello Flutter',
  style: TextStyle(
    fontSize: 20,
    color: Colors.blue,
  ),
)
```

**注意：**

- `SelectableText` 的基本用法与 `Text` 类似。
- 用户可以通过长按选择文字，并使用系统提供的复制功能。
- 如果希望一整段文字中的多个 `Text` 组件都可以被选择和复制，也可以使用 `SelectionArea` 包裹它们。

### 4.1.3 SelectionArea

`SelectionArea` 用于让其内部的多个文本组件支持文字选择和复制。

与 `SelectableText` 不同，`SelectionArea` 不需要逐个修改 `Text` 组件，只需要在外层包裹即可。

```dart
SelectionArea(
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: [
      Text('第一段文本'),
      Text('第二段文本'),
      Text('第三段文本'),
    ],
  ),
)
```

**注意：**

- `SelectionArea` 内部的文本组件可以通过鼠标拖动或长按进行选择。
- 选中的文本可以使用系统提供的复制功能。
- 适合用于文章详情、阅读页面等包含大量文本的场景。
- `SelectionArea` 通常与 `Column`、`ListView` 等布局组件配合使用。

## 4.2 Image 图片组件

`Image` 用于显示图片，支持网络图片、本地资源图片等。

**1. 显示网络图片**

```dart
Image.network(
  'https://example.com/image.jpg',
  width: 200,             // 图片宽度
  height: 150,            // 图片高度
  fit: BoxFit.cover,      // 填充方式，可能裁剪图片
)
```

**2. 显示本地资源图片**

首先，在项目根目录创建 `images` 文件夹，将图片放入其中。

然后在 `pubspec.yaml` 中声明资源：

```yaml
flutter:
  assets:
    - images/
```

最后使用：

```dart
Image.asset(
  'images/photo.png',
  width: 200,
  height: 150,
  fit: BoxFit.contain, // 完整显示图片，不裁剪
)
```

常用属性：

- `width`：图片宽度。
- `height`：图片高度。
- `fit`：设置图片如何适应显示区域。
  - `BoxFit.contain`：完整显示图片，可能留白。
  - `BoxFit.cover`：填满区域，可能裁剪图片。
  - `BoxFit.fill`：拉伸图片，可能改变比例。

## 4.3 Icon 图标组件

`Icon` 用于显示图标，Flutter 内置了大量 Material Design 图标。

```dart
Icon(
  Icons.favorite,       // 使用内置图标
  size: 40,             // 图标大小
  color: Colors.red,    // 图标颜色
)
```

常用图标：

```dart
Icons.home          // 首页
Icons.search        // 搜索
Icons.settings      // 设置
Icons.person        // 用户
Icons.favorite      // 收藏
Icons.delete        // 删除
Icons.add           // 添加
Icons.menu          // 菜单
```

## 4.4 Card 卡片

`Card` 用于将相关内容组织在一个卡片区域中，通常带有圆角和阴影。

```dart
Card(
  elevation: 4, // 阴影大小
  margin: EdgeInsets.all(10), // 外边距
  child: Padding(
    padding: EdgeInsets.all(16), // 内边距
    child: Column(
      crossAxisAlignment: CrossAxisAlignment.start,
      children: [
        Text(
          'Flutter',
          style: TextStyle(
            fontSize: 20,
            fontWeight: FontWeight.bold,
          ),
        ),
        SizedBox(height: 10),
        Text('一个用于构建跨平台应用的 UI 框架'),
      ],
    ),
  ),
)
```

常用属性：

- `child`：卡片内部的子组件。
- `elevation`：设置阴影大小。
- `margin`：设置外边距。
- `color`：设置卡片背景颜色。
- `shape`：设置卡片形状。

## 4.5 Table 表格

`Table` 用于以行和列的形式展示数据，适合显示具有明确对应关系的信息。

```dart
Table(
  border: TableBorder.all(),    // 设置表格边框
  children: [
    TableRow(   // 设置表格的行
      children: [
        Center(child: Text('姓名')),
        Center(child: Text('年龄')),
        Center(child: Text('城市')),
      ],
    ),
    TableRow(
      children: [
        Center(child: Text('张三')),
        Center(child: Text('35')),
        Center(child: Text('广州')),
      ],
    ),
    TableRow(
      children: [
        Center(child: Text('李四')),
        Center(child: Text('30')),
        Center(child: Text('深圳')),
      ],
    ),
  ],
)
```

**注意：**

- 每个 `TableRow` 中的 `children` 代表该行的单元格。
- 同一个表格中的每一行通常需要具有相同数量的单元格。
- `Table` 不支持直接滚动，如果表格内容较多，可以使用 `SingleChildScrollView` 包裹表格，实现滚动效果。

## 4.6 Button 按钮组件

Flutter 提供了多种按钮组件。

### 4.6.1 ElevatedButton

带有背景色和立体效果的按钮，常用于主要操作。

```dart
ElevatedButton(
  onPressed: () {
    print('按钮被点击');
  },
  child: Text('提交'),
)
```

### 4.6.2 TextButton

文字按钮，通常没有明显的背景色。

```dart
TextButton(
  onPressed: () {
    print('文字按钮被点击');
  },
  child: Text('取消'),
)
```

### 4.6.3 OutlinedButton

带有边框的按钮。

```dart
OutlinedButton(
  onPressed: () {
    print('边框按钮被点击');
  },
  child: Text('返回'),
)
```

### 4.6.4 IconButton

图标按钮，通常用于工具栏等位置。

```dart
IconButton(
  onPressed: () {
    print('搜索');
  },
  icon: Icon(Icons.search),
  iconSize: 30,
  color: Colors.blue,
)
```

### 4.6.5 注意


- `onPressed`：设置按钮点击时执行的函数。
- 将 `onPressed` 设置为 `null`，可以禁用按钮。

## 4.7 TextField 输入框

`TextField` 用于接收用户输入的文本。

```dart
TextField(
  decoration: InputDecoration(
    labelText: '用户名',          // 输入框标签
    hintText: '请输入用户名',     // 提示文字
    prefixIcon: Icon(Icons.person), // 前缀图标
    border: OutlineInputBorder(), // 边框样式
  ),
)
```

**获取用户输入的内容**

可以使用 `TextEditingController` 获取和控制输入框中的文本。

```dart
final TextEditingController controller = TextEditingController();

// 获取输入内容
print(controller.text);

// 清空输入框
controller.clear();

// 将控制器绑定到输入框
TextField(
  controller: controller,
  decoration: InputDecoration(
    hintText: '请输入内容',
  ),
)
```

注意：

- `controller`：用于获取、设置和清空输入内容。
- `obscureText: true`：隐藏输入内容，常用于密码输入框。
- `keyboardType`：设置键盘类型，例如数字键盘。

```dart
TextField(
  obscureText: true, // 隐藏输入内容
  decoration: InputDecoration(
    labelText: '密码',
  ),
)
```

## 4.8 Checkbox 和 Radio

### 4.8.1 Checkbox 复选框

`Checkbox` 用于实现多选功能，可以同时选中多个选项。

```dart
bool isChecked = false;

Checkbox(
  value: isChecked, // 当前是否选中
  onChanged: (value) {
    setState(() {
      isChecked = value!; // 更新选中状态
    });
  },
)
```

注意：

- `value`：控制复选框是否选中。
- `onChanged`：用户改变选中状态时调用。
- `setState()`：更新状态并触发界面重新构建。

### 4.8.2 Radio 单选框

`Radio` 用于实现单选功能，多个选项中只能选择一个。

```dart
int selectedValue = 1;

// 第一个选项
Radio<int>(
  value: 1, // 当前选项的值
  groupValue: selectedValue, // 当前选中的值
  onChanged: (value) {
    setState(() {
      selectedValue = value!;
    });
  },
)

// 第二个选项
Radio<int>(
  value: 2,
  groupValue: selectedValue,
  onChanged: (value) {
    setState(() {
      selectedValue = value!;
    });
  },
)
```

注意：

- `value`：当前单选框代表的值。
- `groupValue`：当前选中的值。
- 当 `value` 与 `groupValue` 相同时，单选框显示为选中状态。

## 4.9 Switch 开关

`Switch` 用于实现开关功能，通常表示某个功能的开启或关闭。

```dart
bool isEnabled = false;

Switch(
  value: isEnabled, // 当前开关状态
  onChanged: (value) {
    setState(() {
      isEnabled = value; // 更新开关状态
    });
  },
)
```

常用属性：

- `value`：当前开关状态。
- `onChanged`：开关状态改变时调用。

## 4.10 Slider 滑块

`Slider` 用于通过拖动滑块选择一个数值，常用于音量、亮度等设置。

```dart
double volume = 50;

Slider(
  value: volume,
  min: 0,   // 最小值
  max: 100, // 最大值
  divisions: 100, // 将滑块分成100个刻度
  label: volume.round().toString(), // 显示当前数值
  onChanged: (value) {
    setState(() {
      volume = value;
    });
  },
)
```

常用属性：

- `value`：当前数值。
- `min`：最小值。
- `max`：最大值。
- `divisions`：将滑块划分为多少个间隔。
- `onChanged`：数值改变时调用。

## 4.11 ListView 列表

`ListView` 用于显示可以滚动的列表，适合展示大量数据。

### 4.11.1 直接定义子组件

```dart
ListView(
  children: [
    ListTile(
      leading: Icon(Icons.home), // 左侧图标
      title: Text('首页'),
      subtitle: Text('首页介绍'),
      trailing: Icon(Icons.arrow_forward), // 右侧图标
    ),
    ListTile(
      leading: Icon(Icons.settings),
      title: Text('设置'),
    ),
    ListTile(
      leading: Icon(Icons.person),
      title: Text('个人中心'),
    ),
  ],
)
```

`ListTile` 是常用的列表项组件，可以方便地组织标题、副标题和左右图标。

### 4.11.2 ListView.builder

当列表数据较多时，推荐使用 `ListView.builder`。

```dart
List<String> names = ['Tom', 'Jack', 'Lucy'];

ListView.builder(
  itemCount: names.length, // 列表项数量
  itemBuilder: (context, index) {
    return ListTile(
      title: Text(names[index]),
    );
  },
)
```

注意：

- `itemCount`：列表项数量。
- `itemBuilder`：负责根据索引创建列表项。
- `index`：当前列表项的索引，从 0 开始。

### 4.11.3 设置滚动方向

`ListView` 默认采用垂直滚动方向，可以通过 `scrollDirection` 属性修改滚动方向。

- `Axis.vertical`：垂直滚动（默认值）。
- `Axis.horizontal`：水平滚动。

```dart
ListView(
  scrollDirection: Axis.horizontal, // 设置为水平滚动
  children: [
    Container(width: 100, color: Colors.red),
    Container(width: 100, color: Colors.blue),
    Container(width: 100, color: Colors.green),
    Container(width: 100, color: Colors.orange),
  ],
)
```

也可以在 `ListView.builder` 中使用：

```dart
ListView.builder(
  scrollDirection: Axis.horizontal,
  itemCount: names.length,
  itemBuilder: (context, index) {
    return Container(
      width: 100,
      alignment: Alignment.center,
      child: Text(names[index]),
    );
  },
)
```

**注意：** 水平滚动时，通常需要明确指定列表的宽度约束；垂直滚动时，通常需要明确指定列表的高度约束。实际开发中，列表的交叉方向尺寸通常由父组件提供。

### 4.11.4 ListView 的尺寸约束

`ListView` 必须受到有限的尺寸约束，否则可能出现布局错误。

- 垂直滚动时，需要明确高度约束。
- 水平滚动时，需要明确宽度约束。

例如，下面的写法可能出现布局错误：

```dart
Column(
  children: [
    Text('用户列表'),

    ListView(
      children: [
        ListTile(title: Text('Tom')),
        ListTile(title: Text('Jack')),
      ],
    ),
  ],
)
```

因为 `Column` 默认不会为子组件分配有限的高度，而垂直滚动的 `ListView` 需要明确的高度约束。

同理，`Row` 默认不会为子组件分配有限的宽度，而水平滚动的 `ListView` 需要明确的宽度约束。

所以，当将 `ListView` 放进 `Column` 或 `Row` 中时，可以使用 `Expanded` 让 `ListView` 占据剩余空间：

```dart
Column(
  children: [
    Text('用户列表'),

    Expanded(
      child: ListView(
        children: [
          ListTile(title: Text('Tom')),
          ListTile(title: Text('Jack')),
        ],
      ),
    ),
  ],
)
```

也可以使用 `SizedBox` 指定固定高度（宽度）：

```dart
SizedBox(
  height: 200,
  child: ListView(
    children: [
      ListTile(title: Text('Tom')),
      ListTile(title: Text('Jack')),
    ],
  ),
)
```

**注意：**

- `Expanded` 适合让列表占据父组件剩余的可用空间。
- `SizedBox` 适合为列表指定固定尺寸。
- 如果 `ListView` 直接作为 `Scaffold.body` 的子组件，通常不需要额外设置高度，因为 `Scaffold` 会提供有限的页面尺寸约束。

## 4.12 GridView 网格

`GridView` ：用于以网格形式展示内容，例如图片列表、商品列表等，支持滚动浏览。

### 4.12.1 GridView.count

可以直接指定网格的列数。

```dart
GridView.count(
  crossAxisCount: 2, // 每行显示2列
  mainAxisSpacing: 10, // 主轴方向间距
  crossAxisSpacing: 10, // 交叉轴方向间距
  padding: EdgeInsets.all(10),
  children: [
    Container(color: Colors.red),
    Container(color: Colors.blue),
    Container(color: Colors.green),
    Container(color: Colors.orange),
  ],
)
```

### 4.12.2 GridView.builder

适合根据数据动态生成网格。

```dart
GridView.builder(
  itemCount: 20, // 网格项数量
  gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 3, // 每行3列
    crossAxisSpacing: 10, // 列间距
    mainAxisSpacing: 10, // 行间距
  ),
  itemBuilder: (context, index) {
    return Container(
      color: Colors.blue,
      alignment: Alignment.center,
      child: Text('项目 $index'),
    );
  },
)
```

### 4.12.3 GridView 的尺寸约束

当将 `GridView` 放进 `Column` 或 `Row` 中时，同样需要注意尺寸约束问题。

可以使用 `Expanded` 让 `GridView` 占据父组件剩余的可用空间，也可以使用 `SizedBox` 指定固定尺寸。

例如：

```dart
Column(
  children: [
    Text('商品列表'),

    Expanded(
      child: GridView.count(
        crossAxisCount: 2,
        children: [
          Container(color: Colors.red),
          Container(color: Colors.blue),
          Container(color: Colors.green),
          Container(color: Colors.orange),
        ],
      ),
    ),
  ],
)
```

## 4.13 SingleChildScrollView 独生滚

`SingleChildScrollView` 用于让一个子组件获得滚动能力，适合内容较少但可能超出屏幕的页面。

```dart
SingleChildScrollView(
  child: Column(
    children: [
      Container(height: 200, color: Colors.red),
      Container(height: 200, color: Colors.blue),
      Container(height: 200, color: Colors.green),
      Container(height: 200, color: Colors.orange),
    ],
  ),
)
```

**常用属性：**

- `child`：需要滚动的子组件。
- `scrollDirection`：滚动方向，默认为垂直方向。
  - `Axis.vertical`：垂直滚动。
  - `Axis.horizontal`：水平滚动。
- `reverse`：是否反向滚动。

**注意：**
- 当将 `SingleChildScrollView` 放进 `Column` 或 `Row` 中时，可以使用 `Expanded` 让其占据剩余空间，也可以使用 `SizedBox` 指定固定尺寸，以免出现布局错误。
- `SingleChildScrollView` 适合内容数量较少的情况。如果需要展示大量列表数据，推荐使用 `ListView.builder`，因为它可以按需创建列表项，减少不必要的资源消耗。

## 4.14 TabBar 标签栏

`TabBar` 用于创建标签栏，通常与 `TabBarView` 配合使用，实现不同页面之间的切换。

```dart
DefaultTabController(
  length: 3, // 标签数量
  child: Scaffold(
    appBar: AppBar(
      title: Text('标签栏示例'),
      bottom: TabBar(
        tabs: [
          Tab(text: '首页'),
          Tab(text: '发现'),
          Tab(text: '我的'),
        ],
      ),
    ),
    body: TabBarView(
      children: [
        Center(child: Text('首页内容')),
        Center(child: Text('发现内容')),
        Center(child: Text('我的内容')),
      ],
    ),
  ),
)
```

注意：

- `DefaultTabController`：管理标签栏的切换状态。
- `length`：标签数量，必须与 `tabs` 和 `TabBarView` 中的子组件数量一致。
- `tabs`：定义标签内容。
- `TabBarView`：显示与当前标签对应的页面。

## 4.15 Drawer 抽屉

`Drawer` 用于创建侧边抽屉菜单，通常从屏幕左侧滑出。

```dart
Scaffold(
  appBar: AppBar(
    title: Text('抽屉示例'),
  ),
  drawer: Drawer(
    child: ListView(
      padding: EdgeInsets.zero,
      children: [
        DrawerHeader(
          decoration: BoxDecoration(
            color: Colors.blue,
          ),
          child: Text(
            '菜单',
            style: TextStyle(color: Colors.white),
          ),
        ),
        ListTile(
          leading: Icon(Icons.home),
          title: Text('首页'),
          onTap: () {
            print('点击首页');
            Navigator.pop(context); // 关闭抽屉
          },
        ),
        ListTile(
          leading: Icon(Icons.settings),
          title: Text('设置'),
          onTap: () {
            print('点击设置');
            Navigator.pop(context);
          },
        ),
      ],
    ),
  ),
  body: Center(child: Text('页面内容')),
)
```

常用属性：

- `drawer`：设置左侧抽屉。
- `endDrawer`：设置右侧抽屉。
- `DrawerHeader`：抽屉顶部的头部区域。

注意：

`Scaffold` 会自动为设置了 `drawer` 的页面提供打开抽屉的菜单按钮（通常显示在 AppBar 左侧）。

## 4.16 DropdownMenu 下拉菜单

`DropdownMenu` 用于创建下拉选择菜单，让用户从多个选项中选择一个。

```dart
String selectedValue = '苹果';

DropdownMenu<String>(
  initialSelection: '苹果', // 初始选中的值
  dropdownMenuEntries: [
    DropdownMenuEntry(
      value: '苹果',
      label: '苹果',
    ),
    DropdownMenuEntry(
      value: '香蕉',
      label: '香蕉',
    ),
    DropdownMenuEntry(
      value: '橙子',
      label: '橙子',
    ),
  ],
  onSelected: (value) {
    setState(() {
      selectedValue = value!;
    });
  },
)
```

注意：

- `initialSelection`：设置初始选中的值。
- `dropdownMenuEntries`：定义下拉菜单中的选项。
- `DropdownMenuEntry`：定义一个菜单选项。
- `value`：菜单选项对应的值。
- `label`：菜单选项显示的文字。
- `onSelected`：选项改变时调用，返回当前选中的值。

如果选项很多，可以使用 `menuHeight` 限制菜单高度，避免菜单占据过多屏幕空间。

```dart
String selectedValue = '苹果';

DropdownMenu<String>(
  initialSelection: '苹果',

  menuHeight: 200, // 下拉菜单最大高度，超出后可以滚动

  dropdownMenuEntries: [
    DropdownMenuEntry(value: '苹果', label: '苹果'),
    DropdownMenuEntry(value: '香蕉', label: '香蕉'),
    DropdownMenuEntry(value: '橙子', label: '橙子'),
    DropdownMenuEntry(value: '西瓜', label: '西瓜'),
    DropdownMenuEntry(value: '葡萄', label: '葡萄'),
    DropdownMenuEntry(value: '草莓', label: '草莓'),
    DropdownMenuEntry(value: '芒果', label: '芒果'),
    DropdownMenuEntry(value: '菠萝', label: '菠萝'),
    DropdownMenuEntry(value: '桃子', label: '桃子'),
    DropdownMenuEntry(value: '梨子', label: '梨子'),
  ],

  onSelected: (value) {
    setState(() {
      selectedValue = value!;
    });
  },
)
```

## 4.17 CircularProgressIndicator 加载圈

`CircularProgressIndicator` 用于显示圆形加载进度，常用于网络请求、数据加载等场景。

**1. 不确定进度**

不知道具体需要加载多久时，显示循环动画。

```dart
CircularProgressIndicator(
  color: Colors.black, // 进度条颜色
  strokeWidth: 5, // 圆环宽度
)
```

**2. 确定进度**

知道具体加载进度时，可以通过 `value` 设置进度，取值范围为 `0.0` 到 `1.0`。

```dart
CircularProgressIndicator(
  value: 0.6, // 表示完成60%
  strokeWidth: 5, 
  color: Colors.blue,
)
```

常用属性：

- `value`：当前进度，范围为 0.0～1.0；设置为 `null` 时表示不确定进度。
- `strokeWidth`：圆环宽度。
- `color`：进度条颜色。
- `backgroundColor`：背景圆环颜色。

## 4.18 Dialog 对话框

`Dialog` 用于显示对话框，常用于提示信息、确认操作等场景。

通常可以使用 `showDialog()` 显示对话框。

```dart
ElevatedButton(
  onPressed: () {
    showDialog(
      context: context,
      builder: (context) {
        return AlertDialog(
          title: Text('提示'),
          content: Text('确定要删除这条数据吗？'),
          actions: [
            TextButton(
              onPressed: () {
                Navigator.pop(context); // 关闭对话框
              },
              child: Text('取消'),
            ),
            TextButton(
              onPressed: () {
                print('确认删除');
                Navigator.pop(context);
              },
              child: Text('确定'),
            ),
          ],
        );
      },
    );
  },
  child: Text('显示对话框'),
)
```

注意：

- `showDialog()`：显示对话框。
- `AlertDialog`：常用的提示对话框组件。
- `title`：对话框标题。
- `content`：对话框内容。
- `actions`：对话框底部的操作按钮。
- `Navigator.pop(context)`：关闭当前对话框。

## 4.19 ToastBird 消息提示

Flutter 内置的 `SnackBar` 主要显示在屏幕底部，如果希望实现类似原生 Toast 的提示效果，例如黑色半透明背景、白色文字、屏幕居中、自动消失以及淡入动画，可以使用 Flutter 自带的 `OverlayEntry` 自定义实现。

### 4.19.1 创建自定义组件

在 `lib/` 文件夹下新建一个名为 `widgets` 的文件夹，然后在该文件夹中创建 `toast_bird.dart` 文件：

```text
lib/
├── main.dart
└── widgets/
    └── toast_bird.dart
```

将以下代码复制到 `toast_bird.dart`：

```dart
import 'dart:async';
import 'package:material_ui/material_ui.dart';

class ToastBird {
  static OverlayEntry? _entry;
  static Timer? _timer;

  // 显示 Toast
  static void show(BuildContext context, String message) {
    // 取消之前的定时器
    _timer?.cancel();

    // 移除之前的 Toast
    _entry?.remove();
    _entry = null;

    // 创建动画控制状态的 GlobalKey
    final animationKey = GlobalKey<_ToastAnimationState>();

    // 创建 OverlayEntry
    late final OverlayEntry entry;

    entry = OverlayEntry(
      builder: (_) => _ToastAnimation(
        key: animationKey,
        message: message,
        onDismiss: () {
          // 只移除当前 Toast，避免误删后来显示的 Toast
          if (identical(_entry, entry)) {
            entry.remove();
            _entry = null;
            _timer?.cancel();
            _timer = null;
          }
        },
      ),
    );

    // 保存并插入 OverlayEntry
    _entry = entry;
    Overlay.of(context).insert(entry);

    // 2 秒后播放退出动画
    _timer = Timer(const Duration(seconds: 2), () {
      if (identical(_entry, entry)) {
        animationKey.currentState?.hide();
      }
    });
  }
}

// Toast 动画组件
class _ToastAnimation extends StatefulWidget {
  const _ToastAnimation({
    super.key,
    required this.message,
    required this.onDismiss,
  });

  final String message;
  final VoidCallback onDismiss;

  @override
  State<_ToastAnimation> createState() => _ToastAnimationState();
}

class _ToastAnimationState extends State<_ToastAnimation> {
  bool _visible = false;
  bool _isHiding = false;

  @override
  void initState() {
    super.initState();

    // 等待第一帧渲染完成后启动进入动画
    WidgetsBinding.instance.addPostFrameCallback((_) {
      if (mounted) {
        setState(() => _visible = true);
      }
    });
  }

  // 隐藏 Toast
  void hide() {
    if (_isHiding || !mounted) return;

    _isHiding = true;
    setState(() => _visible = false);

    // 等待退出动画播放完成后移除组件
    Future.delayed(const Duration(milliseconds: 250), () {
      if (mounted) {
        widget.onDismiss();
      }
    });
  }

  @override
  Widget build(BuildContext context) {
    return IgnorePointer(
      child: Center(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 16),
          child: AnimatedSlide(
            // 从下方轻微向上移动
            offset: _visible ? Offset.zero : const Offset(0, 0.3),
            duration: const Duration(milliseconds: 250),
            curve: Curves.easeOut,
            child: AnimatedOpacity(
              // 透明度从 0 逐渐变为 1
              opacity: _visible ? 1 : 0,
              duration: const Duration(milliseconds: 250),
              child: Material(
                color: Colors.transparent,
                child: Container(
                  constraints: const BoxConstraints(maxWidth: 300),
                  padding: const EdgeInsets.symmetric(
                    horizontal: 16,
                    vertical: 8,
                  ),
                  decoration: BoxDecoration(
                    color: Colors.black87,
                    borderRadius: BorderRadius.circular(4),
                  ),
                  child: Text(
                    widget.message,
                    softWrap: true,
                    textAlign: TextAlign.center,
                    style: const TextStyle(
                      color: Colors.white,
                      fontSize: 14,
                    ),
                  ),
                ),
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

**主要实现原理：**

- `OverlayEntry`：在当前页面上方插入一个独立的提示组件。
- `Center`：让提示组件显示在屏幕中央。
- `AnimatedSlide`：实现从下往上的移动动画。
- `AnimatedOpacity`：实现逐渐显现和消失的透明度动画。
- `Timer`：控制提示显示时间，默认 2 秒。
- `BoxConstraints`：限制最大宽度为 300，避免长文本占据过宽的区域。
- `GlobalKey`：获取动画组件的状态，以便在指定时间后调用 `hide()`。

### 4.19.2 调用组件

首先，在需要使用 ToastBird 的 Dart 文件中导入组件：

```dart
import 'widgets/toast_bird.dart';
```

然后，在按钮的点击事件中调用：

```dart
ElevatedButton(
  onPressed: () {
    ToastBird.show(context, '操作成功！');
  },
  child: const Text('显示 Toast'),
)
```

也可以显示较长的提示文字：

```dart
ToastBird.show(
  context,
  '这是一段比较长的提示文字，当文字超过最大宽度时，会自动换行显示。',
);
```

### 4.19.3 自定义显示时间

如果希望调整 Toast 的显示时间，可以修改 `ToastBird.show()` 中的定时器：

```dart
_timer = Timer(const Duration(seconds: 2), () {
  if (identical(_entry, entry)) {
    animationKey.currentState?.hide();
  }
});
```

例如，将 `seconds: 2` 修改为 `seconds: 3`，即可让提示多显示 1 秒。

动画持续时间则由 `AnimatedSlide` 和 `AnimatedOpacity` 的 `duration` 控制。

### 4.19.4 注意事项

1. `ToastBird.show()` 需要传入有效的 `BuildContext`，通常在页面按钮点击事件中调用。
2. 连续调用 `ToastBird.show()` 时，会先移除之前的提示，再显示新的提示。
3. 该组件使用 Flutter 自带的 Widget 实现，不需要安装第三方插件，可以用于 Android、iOS、Windows、macOS 和 Web。
4. 该组件属于应用内部的自定义提示，不是调用 Android 或 iOS 系统原生 Toast。

## 4.20 本章小结

本章介绍了 Flutter 开发中常用的 UI 组件：

- 基础显示组件：`Text`、`SelectableText`、`SelectionArea`、`Image`、`Icon`、`Card`、`Table`、`ListTile`。
- 交互组件：`Button`、`TextField`、`Checkbox`、`Radio`、`Switch`、`Slider`。
- 滚动组件：`ListView`、`GridView`、`SingleChildScrollView`、`TabBarView`。
- 导航组件：`TabBar`、`Drawer`、`DropdownMenu`。
- 提示组件：`CircularProgressIndicator`、`showDialog()`、`ToastBird.show()`（自定义组件）。

# 第五章 UI 进阶

## 5.1 Theme 主题配置

`ThemeData` 用于统一配置 Flutter 应用的主题样式，例如主题颜色、字体、按钮样式等。通过主题配置，可以让整个应用保持统一的视觉风格。

在 `MaterialApp` 中通过 `theme` 属性设置全局主题。

```dart
MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.blue, // 根据种子颜色生成配色方案
    ),
    useMaterial3: true, // 使用 Material 3 设计规范
  ),
  home: MyHomePage(),
)
```

常用配置：

- `colorScheme`：配置应用的颜色方案。
- `useMaterial3`：是否使用 Material 3 设计规范。
- `textTheme`：配置全局文字样式。
- `appBarTheme`：配置 AppBar 的默认样式。
- `elevatedButtonTheme`：配置 ElevatedButton 的默认样式。

## 5.2 ExpansionTile 手风琴

手风琴是一种可以展开和折叠内容的 UI 组件，常用于展示常见问题、设置选项和分类信息。

Flutter Material 组件库提供了 `ExpansionTile`，可以方便地实现手风琴效果。

### 5.2.1 基本用法

```dart
ExpansionTile(
  title: Text('什么是 Flutter？'), // 标题
  subtitle: Text('Flutter 简介'), // 副标题

  children: [
    Padding(
      padding: EdgeInsets.all(16),
      child: Text('Flutter 是 Google 推出的跨平台 UI 框架。'),
    ),
  ],
)
```

点击标题区域即可展开或折叠下方内容。

### 5.2.2 多个手风琴

可以在 `ListView` 中放置多个 `ExpansionTile`，实现多个手风琴列表。

```dart
ListView(
  children: [
    ExpansionTile(
      title: Text('第一章'),
      children: [
        ListTile(title: Text('1.1 Flutter 简介')),
        ListTile(title: Text('1.2 开发环境配置')),
      ],
    ),

    ExpansionTile(
      title: Text('第二章'),
      children: [
        ListTile(title: Text('2.1 Dart 基础')),
        ListTile(title: Text('2.2 Dart 语法')),
      ],
    ),
  ],
)
```

### 5.2.3 常用属性

- `title`：手风琴标题。
- `children`：展开后显示的子组件。
- `initiallyExpanded`：是否默认展开。
- `onExpansionChanged`：监听展开和折叠状态变化，回调参数为 `bool`。
- `controller`：控制手风琴的展开和折叠。

### 5.2.4 监听与控制展开状态

**监听展开状态**

可以通过 `onExpansionChanged` 监听手风琴的展开和折叠状态。

```dart
ExpansionTile(
  title: Text('Flutter 简介'),

  onExpansionChanged: (expanded) {
    print(expanded ? '已展开' : '已折叠');
  },

  children: [
    ListTile(title: Text('Flutter 是跨平台 UI 框架')),
  ],
)
```

**通过 Controller 控制展开和折叠**

可以使用 `ExpansibleController` 在代码中控制手风琴的展开和折叠。

```dart
final controller = ExpansibleController();

// 展开
controller.expand();

// 折叠
controller.collapse();

// 在 ExpansionTile 中使用
ExpansionTile(
  controller: controller,
  title: Text('Flutter 简介'),
  children: [
    ListTile(title: Text('Flutter 是跨平台 UI 框架')),
  ],
)
```

注意：实际开发中，应当在组件的 State 中管理 Controller，并在 `dispose()` 中调用 `controller.dispose()` 释放资源。

## 5.3 Sliver 滚动布局

`Sliver` 是 Flutter 中用于构建复杂滚动布局的一组组件，可以让不同类型的内容组合在同一个滚动区域中。

例如，可以实现顶部图片随滚动收缩、标题栏固定，以及列表和网格混合滚动等效果。

普通的 `ListView`、`GridView` 适合简单的滚动列表，而 Sliver 更适合复杂的滚动页面。

### 5.3.1 CustomScrollView

`CustomScrollView` 是 Sliver 布局的核心组件，用于组合多个 Sliver 子组件。

```dart
CustomScrollView(
  slivers: [
    // Sliver 子组件
  ],
)
```

常见 Sliver 组件：

- `SliverAppBar`：可以随页面滚动展开和收缩的顶部应用栏。
- `SliverList`：滚动列表。
- `SliverGrid`：滚动网格。
- `SliverToBoxAdapter`：将普通 Widget 放入 Sliver 滚动布局中。

### 5.3.2 SliverAppBar 和 SliverList

`SliverAppBar` 可以实现随着页面滚动而收缩的顶部应用栏。

```dart
CustomScrollView(
  slivers: [
    SliverAppBar(
      title: Text('Sliver 示例'),
      expandedHeight: 200, // 展开时的高度
      pinned: true, // 收缩后仍固定在顶部

      flexibleSpace: FlexibleSpaceBar(
        background: Image.network(
          'https://example.com/image.jpg',
          fit: BoxFit.cover,
        ),
      ),
    ),

    SliverList(
      delegate: SliverChildBuilderDelegate(
        (context, index) {
          return ListTile(
            title: Text('列表项目 $index'),
          );
        },
        childCount: 30, // 列表项目数量
      ),
    ),
  ],
)
```

常用属性：

- `expandedHeight`：顶部栏展开时的高度。
- `pinned`：收缩后是否固定在顶部。
- `floating`：向下滚动页面时，顶部栏是否可以快速重新显示。
- `snap`：配合 `floating` 使用，使顶部栏快速吸附展开。

### 5.3.3 SliverGrid

`SliverGrid` 用于在 Sliver 滚动布局中显示网格内容。

```dart
CustomScrollView(
  slivers: [
    SliverGrid(
      gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount: 2, // 每行显示两列
        crossAxisSpacing: 10, // 列间距
        mainAxisSpacing: 10, // 行间距
        childAspectRatio: 1, // 子组件宽高比
      ),

      delegate: SliverChildBuilderDelegate(
        (context, index) {
          return Container(
            color: Colors.blue,
            alignment: Alignment.center,
            child: Text(
              '项目 $index',
              style: TextStyle(color: Colors.white),
            ),
          );
        },
        childCount: 20, // 网格项目数量
      ),
    ),
  ],
)
```

### 5.3.4 SliverToBoxAdapter

如果想在 `CustomScrollView` 中放入普通的 Flutter 组件，可以使用 `SliverToBoxAdapter` 进行包装。

```dart
CustomScrollView(
  slivers: [
    SliverToBoxAdapter(
      child: Container(
        height: 150,
        color: Colors.orange,
        alignment: Alignment.center,
        child: Text('普通 Widget'),
      ),
    ),

    SliverList(
      delegate: SliverChildBuilderDelegate(
        (context, index) {
          return ListTile(
            title: Text('列表项目 $index'),
          );
        },
        childCount: 20,
      ),
    ),
  ],
)
```

**注意：**

`CustomScrollView` 的 `slivers` 属性只能放置 Sliver 组件，不能直接放入普通 Widget。如果需要放入普通 Widget，可以使用 `SliverToBoxAdapter` 进行包装。

## 5.4 实用的 Flutter UI 组件库集合

- [pub.dev](https://pub.dev/)
- [ForUI](https://forui.dev/docs)
- [shadcn](https://sunarya-thito.github.io/shadcn_flutter/)
- [FluentUI](https://bdlukaa.github.io/fluent_ui/)
- [TDesign](https://tdesign.tencent.com/flutter/getting-started)
- [Yaru](https://ubuntu.github.io/yaru.dart/)
- [Cupertino](https://docs.flutter.dev/ui/widgets/cupertino)
- [Material](https://docs.flutter.dev/ui/widgets/material)
- [Bruno](https://bruno.ke.com/page/guide/bruno)
- [MacOS](https://macosui.github.io/macos_ui/)
- [flutterbricks](https://www.flutterbricks.com/preview)
- [GluestackUI](https://flutter.gluestack.io/docs/overview/introduction)

# 第六章 页面导航与路由

## 6.1 Navigator 基本概念

Flutter 使用 `Navigator` 管理应用中的页面导航。

`Navigator` 通过**堆栈（Stack）** 的方式管理页面：

- 新页面进入时，会被压入堆栈顶部。
- 返回上一页时，会将当前页面从堆栈顶部移除。
- 堆栈中的页面按照后进先出（LIFO）的顺序进行管理。

例如，从首页进入详情页，再进入设置页，页面堆栈如下：

```
首页
首页 → 详情页
首页 → 详情页 → 设置页
```

当用户从设置页返回时，设置页会被移除，重新显示详情页。

通常使用以下两个方法进行页面导航：

- `Navigator.push()`：打开新页面。
- `Navigator.pop()`：关闭当前页面，返回上一页。

## 6.2 页面跳转（push）

使用 `Navigator.push()` 可以打开一个新页面。

基本语法：

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => const SecondPage(),
  ),
);
```

其中：

- `context`：当前页面的上下文。
- `MaterialPageRoute`：创建一个 Material 风格的页面路由。
- `builder`：用于构建需要打开的页面。

示例：

```dart
// 首页
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('首页')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // 跳转到第二个页面
            Navigator.push(
              context,
              MaterialPageRoute(
                builder: (context) => const SecondPage(),
              ),
            );
          },
          child: const Text('打开第二个页面'),
        ),
      ),
    );
  }
}

// 第二个页面
class SecondPage extends StatelessWidget {
  const SecondPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('第二个页面')),
      body: const Center(
        child: Text('这是第二个页面'),
      ),
    );
  }
}
```

## 6.3 页面返回（pop）

使用 `Navigator.pop()` 可以关闭当前页面，返回上一个页面。

基本语法：

```dart
Navigator.pop(context);
```

例如，在第二个页面中添加一个返回按钮：

```dart
ElevatedButton(
  onPressed: () {
    // 关闭当前页面，返回上一页
    Navigator.pop(context);
  },
  child: const Text('返回'),
)
```

注意：

- 如果使用 `MaterialApp`，页面顶部的 `AppBar` 通常会自动显示返回按钮。
- 点击系统返回键，也可以关闭当前页面。
- 只有当导航堆栈中存在上一个页面时，才能正常返回。

## 6.4 iOS 风格的页面跳转效果

默认情况下，`MaterialPageRoute` 会根据平台采用不同的页面转场动画。

如果希望页面统一采用 iOS 风格的左右滑动效果，可以使用 `cupertino_ui` 组件库提供的 `CupertinoPageRoute`。

### 6.4.1 导入组件库

```bash
flutter pub add cupertino_ui
```

导入：

```dart
import 'package:cupertino_ui/cupertino_ui.dart';
```

### 6.4.2 使用 CupertinoPageRoute

将原来的 `MaterialPageRoute` 替换为 `CupertinoPageRoute`：

```dart
Navigator.push(
  context,
  CupertinoPageRoute(
    builder: (context) => const SecondPage(),
  ),
);
```

页面返回仍然使用原来的 `Navigator.pop()`：

```dart
Navigator.pop(context);
```

### 6.4.3 页面转场效果

使用 `CupertinoPageRoute` 时：

- **push：** 新页面从屏幕右侧向左滑入。
- **pop：** 当前页面向屏幕右侧滑出，返回上一页面。

这种转场效果模拟了 iOS 原生应用的页面导航体验，即使在 Windows 和 Web 平台上，也可以体验类似的左右滑动效果。

## 6.5 页面间传递参数

页面之间可以通过构造函数传递参数。

例如，从首页跳转到详情页时，将商品名称和价格传递给详情页。

### 6.5.1 构造函数传递参数（StatelessWidget）

```dart
// 首页
class HomePage extends StatelessWidget {
  const HomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('首页')),
      body: Center(
        child: ElevatedButton(
          onPressed: () {
            // 跳转时通过构造函数传递参数
            Navigator.push(
              context,
              CupertinoPageRoute(
                builder: (context) => const DetailPage(
                  name: '苹果',
                  price: 5.5,
                ),
              ),
            );
          },
          child: const Text('查看商品详情'),
        ),
      ),
    );
  }
}

// 详情页
class DetailPage extends StatelessWidget {
  final String name;
  final double price;

  // 接收首页传递的参数
  const DetailPage({
    super.key,
    required this.name,
    required this.price,
  });

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('商品详情')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('商品名称：$name'),
            Text('商品价格：$price 元'),
          ],
        ),
      ),
    );
  }
}
```

### 6.5.2 构造函数传递参数（StatefulWidget）

对于 `StatefulWidget`，构造函数接收的参数需要定义在 `StatefulWidget` 部分。

在对应的 `State` 类中，需要通过 `widget.` 前缀访问这些参数。

```dart
// 详情页
class DetailPage extends StatefulWidget {
  final String name;
  final double price;

  // 接收首页传递的参数
  const DetailPage({
    super.key,
    required this.name,
    required this.price,
  });

  @override
  State<DetailPage> createState() => _DetailPageState();
}

class _DetailPageState extends State<DetailPage> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('商品详情')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            // 通过 'widget.' 前缀访问 StatefulWidget 中定义的参数
            Text('商品名称：${widget.name}'),
            Text('商品价格：${widget.price} 元'),
          ],
        ),
      ),
    );
  }
}
```

**注意：**

- `StatefulWidget` 中定义的参数，通过 `widget.参数名` 在对应的 `State` 类中访问。
- `State` 类自身定义的属性，则可以直接通过属性名访问，无需添加 `widget.` 前缀。
- `widget` 代表当前 `State` 对应的 `StatefulWidget` 实例。

### 6.5.3 页面返回时传递数据

除了跳转时传递参数，也可以在返回上一页时传递数据。

`Navigator.pop()` 的第二个参数可以用于返回数据。

例如：

```dart
// 首页
ElevatedButton(
  onPressed: () async {
    // 跳转到选择页面，并等待返回结果
    final result = await Navigator.push<String>(
      context,
      CupertinoPageRoute(
        builder: (context) => const SelectPage(),
      ),
    );

    // 接收返回的数据
    print('选择结果：$result');
  },
  child: const Text('选择内容'),
)

// 选择页面
ElevatedButton(
  onPressed: () {
    // 返回上一页，并传递数据
    Navigator.pop(context, '苹果');
  },
  child: const Text('选择苹果'),
)
```

注意：

- `Navigator.push<String>()` 中的 `String` 表示预期接收的返回数据类型。
- `await` 用于等待页面返回。
- `Navigator.pop(context, '苹果')` 用于关闭当前页面，并将字符串 `'苹果'` 返回给上一页。
- 如果用户直接返回而没有传递数据，接收到的结果可能是 `null`。实际开发中需要根据情况处理。

# 第七章 用户交互与事件处理

## 7.1 点击事件

Flutter 使用 `onPressed`、`onTap` 等回调函数处理用户的点击操作。

不同组件使用的点击事件属性有所不同。

### 7.1.1 ElevatedButton 点击事件

```dart
ElevatedButton(
  onPressed: () {
    print('按钮被点击了');
  },
  child: Text('点击我'),
)
```

### 7.1.2 IconButton 点击事件

```dart
IconButton(
  icon: Icon(Icons.favorite),
  onPressed: () {
    print('收藏按钮被点击了');
  },
)
```

### 7.1.3 点击事件与状态更新

在 `StatefulWidget` 中，可以通过 `setState()` 更新界面。

```dart
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int count = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('当前计数：$count'),

        ElevatedButton(
          onPressed: () {
            setState(() {
              count++; // 修改状态并刷新界面
            });
          },
          child: Text('增加'),
        ),
      ],
    );
  }
}
```

注意：

- `onPressed: null` 表示按钮不可点击。
- `onPressed: () {}` 表示按钮可以点击，但点击后不执行任何操作。
- `setState()` 用于通知 Flutter 重新构建界面。

## 7.2 GestureDetector 手势识别

`GestureDetector` 是一个手势识别组件，可以识别点击、双击、长按、拖动等操作。

它本身不会显示任何内容，通常通过 `child` 包裹其他组件。

```dart
GestureDetector(
  onTap: () {
    print('单击');
  },
  onDoubleTap: () {
    print('双击');
  },
  onLongPress: () {
    print('长按');
  },
  child: Container(
    width: 150,
    height: 100,
    color: Colors.blue,
    alignment: Alignment.center,
    child: Text(
      '点击或长按',
      style: TextStyle(color: Colors.white),
    ),
  ),
)
```

## 7.3 InkWell 水波纹效果

`InkWell` 是一个支持 Material 水波纹点击效果的组件，常用于按钮、列表项和卡片等交互场景。

### 7.3.1 基本用法

```dart
Material(
  color: Colors.transparent, // 设置透明背景
  child: InkWell(
    onTap: () {
      print('单击');
    },
    onDoubleTap: () {
      print('双击');
    },
    onLongPress: () {
      print('长按');
    },
    child: Container(
      padding: EdgeInsets.all(20),
      child: Text('点击查看水波纹效果'),
    ),
  ),
)
```

**注意：** `InkWell` 通常需要放在 `Material` 组件内部，才能正常显示水波纹效果。

### 7.3.2 自定义水波纹样式

```dart
Material(
  color: Colors.transparent,
  child: Ink(
    decoration: BoxDecoration(
      color: Colors.white, // 背景颜色
      borderRadius: BorderRadius.circular(12),
    ),
    child: InkWell(
      onTap: () {
        print('点击了');
      },
      splashColor: Colors.blue.withAlpha(50), // 水波纹颜色
      highlightColor: Colors.blue.withAlpha(20), // 按压高亮颜色
      borderRadius: BorderRadius.circular(12), // 水波纹圆角
      child: Container(
        padding: EdgeInsets.all(20),
        child: Text('点击我'),
      ),
    ),
  ),
)
```

**解释：** 如果使用 `Container` 设置背景颜色，水波纹可能被背景遮挡。可以使用 `Material` 配合 `Ink` 设置背景。

## 7.4 滚动控制（ScrollController）

`ScrollController` 用于控制可滚动组件，例如 `ListView`、`GridView` 和 `SingleChildScrollView`。

常见用途包括：

- 获取当前滚动位置。
- 获取最大滚动范围。
- 滚动到指定位置。
- 返回列表顶部。

### 7.4.1 基本用法

```dart
class ScrollPage extends StatefulWidget {
  const ScrollPage({super.key});

  @override
  State<ScrollPage> createState() => _ScrollPageState();
}

class _ScrollPageState extends State<ScrollPage> {
  final ScrollController controller = ScrollController();

  @override
  void dispose() {
    controller.dispose(); // 释放控制器资源
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      controller: controller, // 绑定滚动控制器
      itemCount: 50,
      itemBuilder: (context, index) {
        return ListTile(
          title: Text('项目 $index'),
        );
      },
    );
  }
}
```

### 7.4.2 获取滚动位置

```dart
@override
void initState() {
  super.initState();
  controller.addListener(() {
    print('当前滚动位置：${controller.offset}');
    print('最大滚动范围：${controller.position.maxScrollExtent}');
  });
}
```

- `offset`：当前滚动偏移量。
- `position.maxScrollExtent`：最大滚动范围。

注意：上述监听代码通常放在 `initState()` 中进行注册，不要直接放在 `build()` 中重复注册。



### 7.4.3 滚动到指定位置

```dart
// 平滑滚动到距离顶部 500 像素的位置
controller.animateTo(
  500,
  duration: Duration(milliseconds: 500),
  curve: Curves.easeInOut,
);

// 立即跳转到距离顶部 500 像素的位置
controller.jumpTo(500);
```

### 7.4.4 返回顶部

```dart
ElevatedButton(
  onPressed: () {
    controller.animateTo(
      0,
      duration: Duration(milliseconds: 500),
      curve: Curves.easeInOut,
    );
  },
  child: Text('返回顶部'),
)
```

## 7.5 焦点管理（FocusNode）

`FocusNode` 用于管理组件的焦点状态，常用于文本输入框。

例如，可以通过代码让输入框获得焦点、失去焦点，或者在用户点击页面其他位置时关闭键盘。

### 7.5.1 基本用法

```dart
class FocusPage extends StatefulWidget {
  const FocusPage({super.key});

  @override
  State<FocusPage> createState() => _FocusPageState();
}

class _FocusPageState extends State<FocusPage> {
  final FocusNode focusNode = FocusNode();

  @override
  void dispose() {
    focusNode.dispose(); // 释放聚焦节点
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextField(
          focusNode: focusNode, // 绑定聚焦节点
          decoration: InputDecoration(
            labelText: '请输入内容',
          ),
        ),

        ElevatedButton(
          onPressed: () {
            focusNode.requestFocus(); // 获取焦点并弹出键盘
          },
          child: Text('获取焦点'),
        ),

        ElevatedButton(
          onPressed: () {
            focusNode.unfocus(); // 取消焦点并关闭键盘
          },
          child: Text('取消焦点'),
        ),
      ],
    );
  }
}
```

### 7.5.2 点击空白处关闭键盘

可以使用 `GestureDetector` 包裹页面，在点击空白处时取消当前焦点。

```dart
GestureDetector(
  onTap: () {
    FocusScope.of(context).unfocus(); // 取消当前焦点
  },
  child: Scaffold(
    body: Padding(
      padding: EdgeInsets.all(20),
      child: TextField(
        decoration: InputDecoration(
          labelText: '请输入内容',
        ),
      ),
    ),
  ),
)
```

注意：`FocusNode` 需要由 `State` 持有，并在 `dispose()` 中释放，不要在 `build()` 中反复创建。

## 7.6 表单与输入验证

Flutter 提供了 `Form` 和 `TextFormField` 组件，可以方便地创建表单并验证用户输入。

### 7.6.1 基本用法

```dart
class FormPage extends StatefulWidget {
  const FormPage({super.key});

  @override
  State<FormPage> createState() => _FormPageState();
}

class _FormPageState extends State<FormPage> {
  final GlobalKey<FormState> formKey = GlobalKey<FormState>();

  @override
  Widget build(BuildContext context) {
    return Form(
      key: formKey, // 绑定表单控制键
      child: Column(
        children: [
          TextFormField(
            decoration: InputDecoration(
              labelText: '用户名',
              border: OutlineInputBorder(),
            ),
            validator: (value) {
              if (value == null || value.isEmpty) {
                return '请输入用户名';
              }
              return null; // 返回 null 表示验证通过
            },
          ),

          SizedBox(height: 16),

          ElevatedButton(
            onPressed: () {
              if (formKey.currentState!.validate()) { // 执行验证
                print('表单验证通过');
              }
            },
            child: Text('提交'),
          ),
        ],
      ),
    );
  }
}
```

### 7.6.2 编写输入验证规则

`validator` 用于编写输入验证规则，根据用户输入的内容返回验证结果。

```dart
TextFormField(
  decoration: InputDecoration(
    labelText: '邮箱',
  ),
  validator: (value) {
    if (value == null || value.isEmpty) {
      return '请输入邮箱'; // 验证失败，显示错误提示
    }

    if (!value.contains('@')) {
      return '邮箱格式不正确'; // 验证失败，显示错误提示
    }

    return null; // 返回 null 表示验证通过
  },
)
```

**补充说明：**

- 返回字符串：表示验证失败，字符串内容会显示在输入框下方。
- 返回 `null`：表示验证通过。
- 可以根据需要编写多个验证条件，按照顺序依次检查。
- 如果有多个输入框，每个 `TextFormField` 都可以设置自己的 `validator`。

### 7.6.3 执行输入验证

通过 `formKey.currentState!.validate()` 可以触发表单验证。

```dart
ElevatedButton(
  onPressed: () {
    if (formKey.currentState!.validate()) {
      print('表单验证通过');
    } else {
      print('表单验证失败');
    }
  },
  child: Text('提交'),
)
```

**补充说明：**

- `formKey.currentState`：获取当前表单的状态对象。
- `validate()` 会一次性验证表单中的所有输入字段。
- 返回 `true`：所有字段验证通过。
- 返回 `false`：至少有一个字段验证失败，同时显示对应的错误提示。

### 7.6.4 表单输入内容

**获取文本**

可以通过 `TextEditingController` 获取文本输入框中的内容。

```dart
class FormPage extends StatefulWidget {
  const FormPage({super.key});

  @override
  State<FormPage> createState() => _FormPageState();
}

class _FormPageState extends State<FormPage> {
  final TextEditingController usernameController = TextEditingController();

  @override
  void dispose() {
    usernameController.dispose(); // 释放控制器资源
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextField(
          controller: usernameController,
          decoration: InputDecoration(
            labelText: '用户名',
          ),
        ),

        ElevatedButton(
          onPressed: () {
            print(usernameController.text); // 获取输入内容
          },
          child: Text('获取用户名'),
        ),
      ],
    );
  }
}
```

**监听文本变化**

`addListener()` 可以监听输入框内容的变化。当用户输入、删除或修改文本时，监听函数都会自动执行。

通常在 `initState()` 中注册监听。

例如：

```dart
@override
void initState() {
  super.initState();

  // 监听文本变化
  usernameController.addListener(() {
    print(usernameController.text);
  });
}
```

**TextEditingController 常用属性与方法**

| 属性或方法               | 说明           |
| ------------------- | ------------ |
| `.text`             | 获取或设置文本内容    |
| `.clear()`          | 清空文本内容       |
| `.addListener()`    | 添加文本变化监听，通常放在 `initState()` 中进行注册     |

注意：

- `TextField` 适合普通文本输入。
- `TextFormField` 是基于 `TextField` 封装的表单输入组件，支持 `validator` 等表单验证功能。
- `Form` 通常与 `TextFormField` 配合使用。
- `TextEditingController` 用于读取、修改和监听 `TextField` 或 `TextFormField` 中的文本内容。使用后需要在 `dispose()` 中释放资源。

# 第八章 状态管理

## 8.1 状态管理基本概念

状态（State）是指应用程序在运行过程中可能发生变化的数据。

例如：

- 计数器的当前数值。
- 用户是否登录。
- 当前选中的菜单或选项。
- 从服务器获取的数据。

当状态发生变化时，通常需要更新界面，让用户看到最新的数据。这就是状态管理需要解决的问题。

Flutter 中的状态主要分为两种：

**1. 局部状态（Local State）**

状态只在某个 Widget 内部使用，不需要与其他 Widget 共享。

例如，一个计数器的数值、一个开关的开闭状态等。

通常使用 `StatefulWidget` 和 `setState()` 管理局部状态。

**2. 共享状态（Shared State）**

状态需要在多个 Widget 之间共享。

例如，用户登录信息、购物车商品数量等。

当多个页面或组件都需要访问和修改同一份数据时，可以使用专门的状态管理方案，例如 Provider、Riverpod、Bloc 等。

对于初学者来说，先掌握 `setState()` 就可以满足很多简单的开发需求。

## 8.2 setState()

`setState()` 是 Flutter 提供的状态更新方法，用于通知 Flutter：当前 Widget 的状态发生了变化，需要重新构建界面。

它通常与 `StatefulWidget` 配合使用。

### 8.2.1 基本用法

```dart
class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  int count = 0; // 定义状态变量

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('计数器'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              '当前数值：$count',
              style: TextStyle(fontSize: 24),
            ),

            ElevatedButton(
              onPressed: () {
                setState(() {
                  count++; // 修改状态
                });
              },
              child: Text('增加'),
            ),
          ],
        ),
      ),
    );
  }
}
```

在上面的代码中：

1. `count` 是一个状态变量，用于保存当前计数。
2. 点击按钮时，调用 `setState()` 修改 `count` 的值。
3. `setState()` 通知 Flutter 重新调用当前 State 对象的 `build()` 方法。
4. `build()` 根据最新的 `count` 值重新构建界面。

### 8.2.2 注意事项

- 修改状态变量后，如果希望界面更新，需要调用 `setState()`。
- `setState()` 应当在 `State` 类内部调用，不能直接在普通的 `StatelessWidget` 中使用。
- 不要在 `setState()` 中执行耗时操作，例如网络请求。应当先完成操作，再通过 `setState()` 更新状态。
- 不要在 `build()` 方法中调用 `setState()`，否则可能导致界面反复重建。通常应当在按钮点击等事件回调中调用 `setState()`。

例如，下面的写法是错误的：

```dart
// 错误示例
@override
Widget build(BuildContext context) {
  setState(() {
    count++; // 错误：build() 执行时又触发界面重建
  });

  return Text('$count');
}
```

## 8.3 Riverpod
略，详见 👉 [Riverpod菜鸟教程（2026年4月重置版）](https://blog.csdn.net/2403_88863963/article/details/159876334?spm=1001.2014.3001.5501)

# 第九章 网络请求与数据处理

## 9.1 Dio 网络请求

`Dio` 是 Flutter 中常用的第三方网络请求库，用于向服务器发送 HTTP 请求，获取或提交数据。

相比 Dart 内置的 `HttpClient`，Dio 提供了更加简洁的 API，并支持请求拦截、文件上传、下载和超时设置等功能。

### 9.1.1 明文传输限制

Android 应用需要声明网络访问权限，才能正常发送网络请求（Windows 应用不需要额外声明）。

打开项目中的 `android/app/src/main/AndroidManifest.xml`，在 `<manifest>` 标签内部、`<application>` 标签外部添加：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

注意：

- `INTERNET` 是普通权限，不需要在运行时向用户申请。
- 如果使用 HTTPS，通常不需要额外配置。
- 如果使用 HTTP，Android 可能会限制明文网络流量，需要根据情况配置允许明文流量。

### 9.1.2 安装 Dio

在项目终端中执行：

```bash
flutter pub add dio
```

然后在 Dart 文件中导入：

```dart
import 'package:dio/dio.dart';
```

### 9.1.3 创建 Dio 实例

可以创建一个 Dio 实例，用于统一管理网络请求配置。

```dart
import 'package:dio/dio.dart';

// 创建 Dio 实例
final dio = Dio(
  BaseOptions(
    baseUrl: 'https://example.com/api', // API 基础地址
    connectTimeout: Duration(seconds: 10), // 连接超时时间
    receiveTimeout: Duration(seconds: 10), // 接收数据超时时间
    sendTimeout: Duration(seconds: 10), // 发送数据超时时间
    headers: {
      'Content-Type': 'application/json',
    },
  ),
);
```

### 9.1.4 GET 请求

`GET` 请求通常用于从服务器获取数据。

```dart
// 发送 GET 请求
final response = await dio.get('/users');

// 获取响应数据
print(response.data);
```

也可以通过 `queryParameters` 传递查询参数：

```dart
final response = await dio.get(
  '/users',
  queryParameters: {
    'page': 1,
    'limit': 10,
  },
);

print(response.data);
```

对应的请求地址类似于：

```
https://example.com/api/users?page=1&limit=10
```

### 9.1.5 POST 请求

`POST` 请求通常用于向服务器提交数据，例如用户注册、登录和创建记录。

```dart
final response = await dio.post(
  '/users',
  data: {
    'username': 'Tom',
    'password': '123456',
  },
);

// 获取服务器返回的数据
print(response.data);
```

### 9.1.6 PUT 和 DELETE 请求

`PUT` 请求通常用于更新服务器上的数据。

```dart
await dio.put(
  '/users/1',
  data: {
    'username': 'Jerry',
  },
);
```

`DELETE` 请求通常用于删除服务器上的数据。

```dart
await dio.delete('/users/1');
```

### 9.1.7 获取响应信息

Dio 请求成功后会返回一个 `Response` 对象。

常用属性如下：

| 属性                        | 说明        |
| ------------------------- | --------- |
| `response.data`           | 服务器返回的数据  |
| `response.statusCode`     | HTTP 状态码  |
| `response.headers`        | 响应头       |
| `response.requestOptions` | 本次请求的配置信息 |

例如：

```dart
final response = await dio.get('/users');

print(response.data);       // 响应数据
print(response.statusCode); // 状态码
print(response.headers);    // 响应头
```

## 9.2 JSON 数据解析

JSON（JavaScript Object Notation）是一种轻量级的数据交换格式，常用于 Flutter 与服务器之间的数据传输。

服务器通常会通过 JSON 返回数据，Flutter 则需要将 JSON 数据解析成 Dart 可以使用的数据结构。

### 9.2.1 JSON 与 Dart 数据类型

JSON 中的常见数据类型与 Dart 中的数据类型基本对应：

| JSON 类型 | Dart 类型        |
| ------- | -------------- |
| 字符串     | `String`       |
| 数字      | `int`、`double` |
| 布尔值     | `bool`         |
| 数组      | `List`         |
| 对象      | `Map`          |
| null    | `null`         |

例如，服务器返回以下 JSON 数据：

```json
{
  "id": 1,
  "username": "Tom",
  "age": 20,
  "is_active": true,
  "hobbies": ["reading", "music"]
}
```

### 9.2.2 JSON 字符串解析

Dart 提供了 `dart:convert` 库，可以使用 `jsonDecode()` 将 JSON 字符串转换为 Dart 数据。

```dart
import 'dart:convert';

void main() {
  // JSON 字符串
  String jsonString = '''
  {
    "id": 1,
    "username": "Tom",
    "age": 20
  }
  ''';

  // 将 JSON 字符串转换为 Map
  Map<String, dynamic> data = jsonDecode(jsonString);

  print(data['id']);       // 1
  print(data['username']); // Tom
  print(data['age']);      // 20
}
```

其中：

- `jsonDecode()`：将 JSON 字符串转换为 Dart 数据。
- `Map<String, dynamic>`：表示键为字符串、值可以是任意类型的 Map。

### 9.2.3 JSON 数组解析

如果服务器返回的是 JSON 数组，可以将其解析为 `List`。

```dart
import 'dart:convert';

void main() {
  String jsonString = '''
  [
    {"id": 1, "username": "Tom"},
    {"id": 2, "username": "Jerry"}
  ]
  ''';

  // 将 JSON 数组解析为 List
  List<dynamic> data = jsonDecode(jsonString);

  // 遍历数组
  for (var item in data) {
    print(item['username']);
  }
}
```

### 9.2.4 将 Dart 数据转换为 JSON

可以使用 `jsonEncode()` 将 Dart 数据转换为 JSON 字符串。

```dart
import 'dart:convert';

void main() {
  Map<String, dynamic> data = {
    'id': 1,
    'username': 'Tom',
    'age': 20,
  };

  // 将 Map 转换为 JSON 字符串
  String jsonString = jsonEncode(data);

  print(jsonString);
}
```

常见方法：

| 方法             | 说明                  |
| -------------- | ------------------- |
| `jsonDecode()` | JSON 字符串转换为 Dart 数据 |
| `jsonEncode()` | Dart 数据转换为 JSON 字符串 |

注意：Dio 默认可以自动处理 JSON 响应和请求数据，通常不需要手动调用 `jsonDecode()` 或 `jsonEncode()`。

## 9.3 数据模型与序列化

在实际开发中，直接使用 `Map<String, dynamic>` 操作数据不够方便，也容易出现类型错误。

因此，通常会创建 Dart 类作为数据模型，将服务器返回的 JSON 数据转换为对应的对象。

### 9.3.1 创建数据模型

例如，服务器返回以下用户数据：

```json
{
  "id": 1,
  "username": "Tom",
  "age": 20
}
```

可以创建一个 `User` 类：

```dart
class User {
  final int id;
  final String username;
  final int age;

  const User({
    required this.id,
    required this.username,
    required this.age,
  });

  // 命名构造函数：将 JSON 数据转换为 User 对象
  User.fromJson(Map<String, dynamic> json)
    : id = json['id'] ?? 0,
      username = json['username'] ?? '',
      age = json['age'] ?? 0;


  // 将 User 对象转换为 JSON 数据
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'username': username,
      'age': age,
    };
  }
}
```

### 9.3.2 反序列化

反序列化是指将 JSON 数据转换为 Dart 对象。

```dart
// 假设这是服务器返回的数据
Map<String, dynamic> json = {
  'id': 1,
  'username': 'Tom',
  'age': 20,
};

// 将 JSON 数据转换为 User 对象
User user = User.fromJson(json);

print(user.username); // Tom
print(user.age);      // 20
```

### 9.3.3 序列化

序列化是指将 Dart 对象转换为 JSON 数据。

```dart
User user = User(
  id: 1,
  username: 'Tom',
  age: 20,
);

// 将 User 对象转换为 Map
Map<String, dynamic> json = user.toJson();

print(json);
```

序列化后的数据可以交给 Dio 发送给服务器：

```dart
await dio.post(
  '/users',
  data: user.toJson(),
);
```

## 9.4 网络异常处理

网络请求可能受到网络连接、服务器状态、请求参数等因素影响，因此需要使用异常处理机制，避免请求失败导致程序出现未处理的错误。

Dio 使用 `DioException` 表示网络请求过程中发生的异常。

### 9.4.1 try-catch-finally 捕获异常

可以使用 `try-catch-finally` 捕获网络请求异常。

```dart
try {
  final response = await dio.get('/users');

  print(response.data);
} catch (e) {
  print('请求失败：$e');
} finally {
  // 无论请求成功还是失败，都会执行
  print('请求结束');
}
```

### 9.4.2 DioException 异常处理

可以通过 `DioException` 获取更具体的异常信息。

```dart
try {
  final response = await dio.get('/users');

  print(response.data);
} on DioException catch (e) {
  // 根据异常类型进行判断
  switch (e.type) {
    case DioExceptionType.connectionTimeout:
      print('连接超时');

    case DioExceptionType.sendTimeout:
      print('发送请求超时');

    case DioExceptionType.receiveTimeout:
      print('接收数据超时');

    case DioExceptionType.connectionError:
      print('网络连接失败');

    case DioExceptionType.badResponse:
      print('服务器返回错误状态码：${e.response?.statusCode}');

    default:
      print('其他网络异常：${e.message}');
  }
} catch (e) {
  // 捕获其他类型的异常
  print('发生未知错误：$e');
}
```

### 9.4.3 常见 HTTP 状态码

HTTP 状态码用于表示服务器处理请求的结果。

常见状态码如下：

| 状态码 | 含义         |
| --- | ---------- |
| 200 | 请求成功       |
| 201 | 创建成功       |
| 400 | 请求参数错误     |
| 401 | 未认证或身份认证失败 |
| 403 | 没有访问权限     |
| 404 | 请求的资源不存在   |
| 500 | 服务器内部错误    |
| 502 | 网关错误       |
| 503 | 服务器暂时不可用   |

注意：HTTP 状态码与 Dio 异常类型不是同一个概念。例如，服务器返回 404 时，Dio 默认会将其作为 `DioExceptionType.badResponse` 异常处理。

## 9.5 请求中间件与统一封装

在实际项目中，通常会有大量网络请求。如果每次请求都单独配置请求头、处理异常和添加身份认证信息，会产生很多重复代码。

因此，可以通过 Dio 的中间件和统一封装来集中管理网络请求。

### 9.5.1 请求中间件

请求中间件可以在请求发送之前执行一些操作，例如添加请求头、身份认证信息和日志。

```dart
// 添加请求中间件
dio.interceptors.add(
  InterceptorsWrapper(
    onRequest: (options, handler) {
      // 在请求发送之前执行
      print('请求地址：${options.uri}');

      // 放行请求
      handler.next(options);
    },
    onResponse: (response, handler) {
      // 在收到服务器响应之后执行
      print('请求成功：${response.statusCode}');

      handler.next(response);
    },
    onError: (error, handler) {
      // 在请求发生异常时执行
      print('请求失败：${error.message}');

      handler.next(error);
    },
  ),
);
```

三个主要回调：

| 回调           | 执行时机     |
| ------------ | -------- |
| `onRequest`  | 发送请求之前   |
| `onResponse` | 收到成功响应之后 |
| `onError`    | 请求发生异常时  |

其中，`handler.next()` 用于将当前请求、响应或异常放行，继续传递给后续处理流程。

### 9.5.2 统一封装网络请求

可以将常用的 GET、POST 请求封装到一个类中，避免在每个页面重复编写请求代码。

例如，创建 `api_service.dart`：

```dart
import 'package:dio/dio.dart';

class ApiService {
  // 创建 Dio 实例
  static final Dio dio = Dio(
    BaseOptions(
      baseUrl: 'https://example.com/api',
      connectTimeout: Duration(seconds: 10),
      receiveTimeout: Duration(seconds: 10),
    ),
  );

  // GET 请求
  static Future<Response> get(
    String path, {
    Map<String, dynamic>? params,
  }) async {
    final response = await dio.get(
      path,
      queryParameters: params,
    );

    return response;
  }

  // POST 请求
  static Future<Response> post(
    String path, {
    dynamic data,
  }) async {
    final response = await dio.post(
      path,
      data: data,
    );

    return response;
  }
}
```

使用封装后的请求方法：

```dart
// GET 请求
final resp = await ApiService.get(
  '/users',
  params: {'page': 1},
);

print(resp.data);
print(resp.statusCode);

// POST 请求
final result = await ApiService.post(
  '/users',
  data: {
    'username': 'Tom',
    'age': 20,
  },
);

print(result.data);
```

这样，页面只需要调用统一封装的方法，不必直接操作 Dio 实例。

## 9.6 JWT 身份认证

JWT（JSON Web Token）是一种常见的身份认证方式，常用于 Flutter 客户端与 Django REST Framework 等后端 API 之间的身份认证。

其基本工作流程如下：

1. 用户输入账号和密码，向服务器发送登录请求。
2. 服务器验证账号和密码。
3. 验证成功后，服务器返回 JWT Token。
4. Flutter 保存 Token。
5. 后续请求在请求头中携带 Token。
6. 服务器验证 Token，确认用户身份。

### 9.6.1 获取 JWT Token

例如，向服务器发送登录请求：

```dart
final response = await dio.post(
  '/login/',
  data: {
    'username': 'Tom',
    'password': '123456',
  },
);

// 获取服务器返回的 Token
String accessToken = response.data['access_token'];

print(accessToken);
```

这里假设服务器返回的数据格式如下：

```json
{
  "access_token": "your_access_token"
}
```

### 9.6.2 保存 JWT Token

可以使用第三方插件 `flutter_secure_storage` 安全地保存 Token。

安装：

```bash
flutter pub add flutter_secure_storage
```

使用：

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

// 创建安全存储实例
final storage = FlutterSecureStorage();

// 保存 Token
await storage.write(
  key: 'access_token',
  value: accessToken,
);

// 读取 Token
String? token = await storage.read(
  key: 'access_token',
);

// 删除 Token，通常用于退出登录
await storage.delete(
  key: 'access_token',
);
```

相比普通的本地键值存储，安全存储插件利用 Android 和 iOS 提供的安全存储机制保存敏感数据。

### 9.6.3 请求头携带 Token

服务器通常要求客户端在 HTTP 请求头中携带 Token。

常见格式如下：

```
Authorization: Bearer your_access_token
```

**方式一：单次请求添加 Token**

可以在发送请求时，通过 `Options` 设置请求头：

```dart
final response = await dio.get(
  '/users',
  options: Options(
    headers: {
      'Authorization': 'Bearer $token',
    },
  ),
);
```

**方式二：创建 Dio 实例时统一配置**

也可以在创建 Dio 实例时，通过 `BaseOptions` 统一配置请求头，这样使用该实例发送的请求都会自动携带 Token。

```dart
final dio = Dio(
  BaseOptions(
    baseUrl: 'https://example.com/api',
    headers: {
      'Authorization': 'Bearer $token',
    },
  ),
);
```

### 9.6.4 使用中间件自动添加 Token

如果每次请求都手动添加 Token，会产生重复代码。

可以通过请求中间件自动读取 Token 并添加到请求头中。

```dart
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

final dio = Dio(
  BaseOptions(
    baseUrl: 'https://example.com/api',
  ),
);

final storage = FlutterSecureStorage();

// 添加请求中间件
dio.interceptors.add(
  InterceptorsWrapper(
    onRequest: (options, handler) async {
      // 读取本地保存的 Token
      final token = await storage.read(key: 'access_token');

      // 如果 Token 存在，则添加到请求头
      if (token != null && token.isNotEmpty) {
        options.headers['Authorization'] = 'Bearer $token';
      }

      handler.next(options);
    },
  ),
);
```

这样，使用该 Dio 实例发送请求时，就会自动携带 Token。

注意：Access Token 通常具有有效期。过期后，服务器可能返回 401 状态码。实际项目可以根据后端提供的认证机制实现 Token 刷新或重新登录。

## 9.7 文件上传与下载

Dio 支持文件上传和下载，常用于用户头像上传、图片提交、文件下载等功能。

### 9.7.1 文件上传

Dio 可以通过 `FormData` 和 `MultipartFile` 上传文件。

首先导入相关库：

```dart
import 'package:dio/dio.dart';
import 'dart:io';
```

例如，将本地图片上传到服务器：

```dart
// 假设这是需要上传的图片路径
String filePath = '/storage/emulated/0/Pictures/avatar.jpg';

// 创建 FormData
FormData formData = FormData.fromMap({
  'avatar': await MultipartFile.fromFile(
    filePath,
    filename: 'avatar.jpg',
  ),
});

// 发送 POST 请求
final response = await dio.post(
  '/upload/',
  data: formData,
);

print(response.data);
```

其中：

- `FormData`：用于构建表单数据。
- `MultipartFile.fromFile()`：将本地文件转换为可上传的文件对象。
- `filename`：指定上传文件的名称。

如果服务器要求同时提交其他字段，也可以放入 `FormData`：

```dart
FormData formData = FormData.fromMap({
  'username': 'Tom',
  'avatar': await MultipartFile.fromFile(filePath),
});
```

注意：实际项目中，文件路径通常由图片选择器、文件选择器等插件提供，不应直接假设固定的本地路径。

### 9.7.2 文件下载

可以使用 Dio 的 `download()` 方法下载文件。

```dart
// 文件下载地址
String url = 'https://example.com/files/demo.pdf';

// 本地保存路径
String savePath = '/storage/emulated/0/Download/demo.pdf';

// 下载文件
await dio.download(
  url,
  savePath,
);

print('下载完成');
```

### 9.7.3 下载进度监听

可以通过 `onReceiveProgress` 监听文件下载进度。

```dart
await dio.download(
  'https://example.com/files/demo.pdf',
  '/storage/emulated/0/Download/demo.pdf',

  // 下载进度回调
  onReceiveProgress: (received, total) {
    if (total > 0) {
      // 计算下载百分比
      double progress = received / total * 100;

      print('下载进度：${progress.toStringAsFixed(1)}%');
    }
  },
);
```

其中：

- `received`：已经接收的数据大小。
- `total`：文件总大小。
- `progress`：当前下载进度百分比。

可以将计算得到的进度绑定到 `LinearProgressIndicator` 等组件，实现可视化的下载进度条。

注意：Android 和 iOS 对文件存储位置及访问权限有不同要求，实际项目应根据平台选择合适的文件保存目录。

# 第十章 平台功能与插件

Flutter 除了提供丰富的 UI 组件和布局组件，还可以通过调用系统 API 或使用第三方插件，访问设备的本地存储、相机、相册、文件系统、剪贴板、通知等功能。

本章主要介绍 Flutter 开发中常见的平台功能，以及如何使用 `pub.dev` 上的第三方插件。

## 10.1 SharedPreferences 本地存储

`SharedPreferences` 是一种轻量级本地存储方案，用于在设备上保存少量简单的数据，例如用户设置、主题模式、登录状态等。

它支持保存以下数据类型：

- `int`：整数
- `double`：浮点数
- `bool`：布尔值
- `String`：字符串
- `List<String>`：字符串列表

### 10.1.1 安装插件

在终端中执行：

```bash
flutter pub add shared_preferences
```

导入插件：

```dart
import 'package:shared_preferences/shared_preferences.dart';
```

### 10.1.2 保存数据

```dart
// 获取 SharedPreferences 实例
final prefs = await SharedPreferences.getInstance();

// 保存不同类型的数据
await prefs.setString('username', 'Tom');
await prefs.setInt('age', 18);
await prefs.setBool('isLogin', true);
await prefs.setDouble('height', 1.75);
await prefs.setStringList('hobbies', ['reading', 'music']);
```

### 10.1.3 读取数据

```dart
final prefs = await SharedPreferences.getInstance();

// 读取数据，不存在时返回默认值
String username = prefs.getString('username') ?? '';
int age = prefs.getInt('age') ?? 0;
bool isLogin = prefs.getBool('isLogin') ?? false;
double height = prefs.getDouble('height') ?? 0.0;
List<String> hobbies = prefs.getStringList('hobbies') ?? [];
```

### 10.1.4 删除数据

```dart
final prefs = await SharedPreferences.getInstance();

// 删除指定的数据
await prefs.remove('username');

// 清空所有数据
await prefs.clear();
```

注意：

- SharedPreferences 适合保存少量简单数据，不适合保存大量数据或复杂对象。
- 如果需要保存对象，可以先将对象转换为 JSON 字符串，再保存。
- SharedPreferences 不适合保存密码、密钥等敏感信息。
- 读取和写入操作通常需要使用 `async` 和 `await`。

## 10.2 pub.dev 插件生态

`pub.dev` 是 Dart 和 Flutter 官方的包管理平台，开发者可以在上面查找、使用和发布第三方插件及软件包。

Flutter 本身提供了大量基础功能，但某些功能需要借助第三方插件实现，例如访问相机、选择文件、获取设备信息等。

### 10.2.1 查找插件

可以访问以下网站查找插件：

[https://pub.dev](https://pub.dev?utm_source=chatgpt.com)

搜索插件时，可以重点关注以下信息：

- **Popularity**：插件的受欢迎程度。
- **Pub Points**：插件的代码质量评分。
- **Likes**：插件获得的点赞数量。
- **Platforms**：插件支持的平台，例如 Android、iOS、Web、Windows 等。
- **Documentation**：插件的使用文档和示例。

### 10.2.2 安装插件

例如，安装获取设备信息的插件：

```bash
flutter pub add device_info_plus
```

Flutter 会自动将依赖添加到 `pubspec.yaml` 文件中。

也可以手动添加依赖：

```yaml
dependencies:
  flutter:
    sdk: flutter

  device_info_plus: ^12.0.0
```

添加依赖后，执行：

```bash
flutter pub get
```

### 10.2.3 使用插件

安装插件后，通过 `import` 导入对应的库，然后按照插件文档调用相关 API。

例如：

```dart
import 'package:device_info_plus/device_info_plus.dart';

Future<void> getDeviceInfo() async {
  final deviceInfo = DeviceInfoPlugin();

  // 获取 Android 设备信息
  final info = await deviceInfo.androidInfo;

  print(info.model); // 设备型号
  print(info.version.release); // Android 系统版本
}
```

注意：

- 不同插件的 API 和使用方式可能不同，应以插件官方文档为准。
- 安装插件前，应确认其支持目标平台。
- 某些插件需要额外配置 Android、iOS 等平台的原生项目。

## 10.3 权限管理

在访问相机、相册、麦克风、定位等设备功能时，通常需要先获得用户授权。

不同平台的权限管理方式有所不同，Android 和 iOS 通常需要在运行时向用户申请权限。

Flutter 可以使用第三方插件 `permission_handler` 管理设备权限。

### 10.3.1 安装插件

```bash
flutter pub add permission_handler
```

导入插件：

```dart
import 'package:permission_handler/permission_handler.dart';
```

### 10.3.2 检查和申请权限

```dart
Future<void> requestCameraPermission() async {
  // 检查相机权限状态
  var status = await Permission.camera.status;

  // 如果尚未获得权限，则申请权限
  if (!status.isGranted) {
    status = await Permission.camera.request();
  }

  if (status.isGranted) {
    print('已获得相机权限');
  } else if (status.isPermanentlyDenied) {
    print('权限已被永久拒绝');

    // 引导用户前往系统设置页面
    await openAppSettings();
  } else {
    print('未获得相机权限');
  }
}
```

### 10.3.3 常见权限

`permission_handler` 提供了多种常见权限：

```dart
Permission.camera;       // 相机
Permission.microphone;   // 麦克风
Permission.photos;       // 相册
Permission.location;     // 定位
Permission.contacts;     // 联系人
Permission.notification; // 通知
```

注意：

- 不同平台支持的权限类型可能不同。
- 除了 Dart 代码，还可能需要在 Android 的 `AndroidManifest.xml` 或 iOS 的 `Info.plist` 中配置相应权限。
- 应当只申请应用实际需要的权限，并向用户说明用途。
- 用户拒绝权限后，不应强制要求用户授权。

官方文档：[permission_handler](https://pub.dev/packages/permission_handler?utm_source=chatgpt.com)

## 10.4 相机与相册

Flutter 可以使用第三方插件 `image_picker` 调用系统相机拍照，或者从系统相册中选择图片。

### 10.4.1 安装插件

```bash
flutter pub add image_picker
```

导入插件：

```bash
import 'package:image_picker/image_picker.dart';
```

### 10.4.2 从相册选择图片

```dart
Future<void> pickImage() async {
  final picker = ImagePicker();

  // 打开系统相册
  final XFile? image = await picker.pickImage(
    source: ImageSource.gallery,
  );

  if (image != null) {
    print(image.path); // 图片文件路径
  }
}
```

### 10.4.3 调用相机拍照

```dart
Future<void> takePhoto() async {
  final picker = ImagePicker();

  // 打开系统相机
  final XFile? image = await picker.pickImage(
    source: ImageSource.camera,
  );

  if (image != null) {
    print(image.path); // 拍摄照片的路径
  }
}
```

### 10.4.4 平台配置说明

- **Android：** 无需额外配置权限，插件可以直接调用系统相机和相册。
- **iOS：** 需要在 `ios/Runner/Info.plist` 中声明相机和照片库访问用途说明。
- **Windows：** 支持通过系统文件选择器选择图片，但默认不支持直接调用相机拍照。
- **Web：** 支持通过浏览器选择图片，也可以根据浏览器支持情况调用摄像头。

注意：使用相机拍摄的图片通常保存在应用缓存目录中，如果需要永久保存，应自行将图片移动到合适的存储位置。

官方文档：[image_picker](https://pub.dev/packages/image_picker?utm_source=chatgpt.com)

## 10.5 文件选择

如果需要让用户从设备中选择 PDF、Word、TXT 等文件，可以使用第三方插件 `file_picker`。

### 10.5.1 安装插件

```bash
flutter pub add file_picker
```

导入插件：

```dart
import 'package:file_picker/file_picker.dart';
```

### 10.5.2 选择单个文件

```dart
Future<void> pickFile() async {
  // 打开系统文件选择器
  final result = await FilePicker.platform.pickFiles();

  if (result != null) {
    final file = result.files.first;

    print(file.name); // 文件名称
    print(file.path); // 文件路径（部分平台可能为空）
    print(file.size); // 文件大小，单位为字节
  }
}
```

### 10.5.3 限制文件类型

可以通过 `FileType.custom` 和 `allowedExtensions` 限制用户选择的文件类型。

```dart
Future<void> pickPdf() async {
  final result = await FilePicker.platform.pickFiles(
    type: FileType.custom,
    allowedExtensions: ['pdf'], // 只允许选择 PDF 文件
  );

  if (result != null) {
    print(result.files.first.name);
  }
}
```

### 10.5.4 选择多个文件

```dart
Future<void> pickMultipleFiles() async {
  final result = await FilePicker.platform.pickFiles(
    allowMultiple: true, // 允许选择多个文件
  );

  if (result != null) {
    for (final file in result.files) {
      print(file.name);
    }
  }
}
```

注意：

- 用户取消选择时，`pickFiles()` 返回 `null`。
- `file.path` 在不同平台上的表现可能不同。
- 如果需要读取文件内容，可以使用 `withData: true` 获取文件的字节数据，或者根据实际情况使用文件路径读取。

官方文档：[file_picker](https://pub.dev/packages/file_picker?utm_source=chatgpt.com)

## 10.6 剪贴板

Flutter 的 `Clipboard` 类可以直接访问系统剪贴板，不需要安装第三方插件。

常见用途包括复制文本和读取剪贴板中的文本。

### 10.6.1 复制文本

```dart
import 'package:flutter/services.dart';

Future<void> copyText() async {
  // 将文本复制到系统剪贴板
  await Clipboard.setData(
    const ClipboardData(text: 'Hello Flutter'),
  );
}
```

### 10.6.2 读取文本

```dart
import 'package:flutter/services.dart';

Future<void> readText() async {
  // 读取系统剪贴板中的文本
  final data = await Clipboard.getData('text/plain');

  print(data?.text);
}
```

### 10.6.3 完整示例

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter/services.dart';

class ClipboardPage extends StatelessWidget {
  const ClipboardPage({super.key});

  Future<void> copyText(BuildContext context) async {
    await Clipboard.setData(
      const ClipboardData(text: 'Hello Flutter'),
    );

    // 提示用户复制成功
    ScaffoldMessenger.of(context).showSnackBar(
      const SnackBar(content: Text('复制成功')),
    );
  }

  @override
  Widget build(BuildContext context) {
    return ElevatedButton(
      onPressed: () => copyText(context),
      child: const Text('复制文本'),
    );
  }
}
```

注意：

- `Clipboard.setData()` 用于写入剪贴板。
- `Clipboard.getData()` 用于读取剪贴板。
- 剪贴板属于系统资源，不同平台对读取操作可能存在不同的限制。

# 第十一章 Flutter Web 开发

Flutter 不仅可以开发 Android、iOS 和桌面应用，也可以将项目编译为 Web 应用，直接通过浏览器访问。

与移动端相比，Web 开发需要额外关注浏览器窗口尺寸、鼠标交互、网页路由、网页元信息、跨域请求以及服务器部署等问题。

## 11.1 平台判断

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

## 11.2 获取屏幕尺寸

Flutter 可以通过 `MediaQuery` 获取浏览器窗口或设备屏幕的尺寸。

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

## 11.3 响应式布局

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

## 11.4 MouseRegion 鼠标交互

在 Web 和桌面应用中，可以使用 `MouseRegion` 监听鼠标进入和离开组件的事件。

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

## 11.5 go_router 路由管理

Flutter 原生的 `Navigator` 可以实现页面跳转，但在 Web 开发中，通常还需要考虑 URL 地址、浏览器前进后退、页面刷新以及直接访问指定页面等问题。

推荐使用第三方插件 `go_router` 管理路由。

### 11.5.1 安装插件

```bash
flutter pub add go_router
```

### 11.5.2 配置路由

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

### 11.5.3 在 MaterialApp 中使用

配置好路由后，需要使用 `MaterialApp.router` 替代普通的 `MaterialApp`。

```dart
MaterialApp.router(
  routerConfig: router,
  title: 'Flutter Web',
)
```

### 11.5.4 常用路由操作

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

## 11.6 修改网页标题和图标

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

## 11.7 Flutter Web 项目构建

Flutter Web 项目开发完成后，需要将 Dart 代码编译成浏览器能够运行的静态文件。

### 11.7.1 开发调试

使用 Chrome 运行 Web 项目(推荐)：

```bash
flutter run -d chrome
```

也可以使用 WebAssembly 进行开发调试：

```bash
flutter run -d chrome --wasm
```

### 11.7.2 Release 构建

普通 JavaScript 构建：

```bash
flutter build web --release
```

WebAssembly 构建（推荐）：

```bash
flutter build web --wasm --release --verbose
```

其中：

- `--release` 表示使用发布模式进行构建，也是默认构建模式。
- `--wasm` 表示启用 WebAssembly 编译，同时生成 JavaScript 回退版本。

使用 `--wasm` 构建后，Flutter 会在浏览器启动时自动检测 WebAssembly 支持情况，优先使用 WebAssembly，不支持时自动回退到 JavaScript。

构建完成后，生成的文件默认位于：

```
build/web/
```

部署时需要将整个目录中的内容上传到 Web 服务器。

注意：

- 使用 `--wasm` 时，需要检查项目依赖是否兼容 WebAssembly。
- 不同浏览器对 WebAssembly 的支持情况有所差异。

## 11.8 Nginx 部署 Flutter Web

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

    # 处理 Web 路由，避免刷新页面时出现 404
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 静态资源不存在时返回 404
    location ~* \.(js|mjs|wasm|json|png|jpg|jpeg|gif|svg|ico|css|woff2?)$ {
        try_files $uri =404;
    }
}
```

配置完成后，重载 Nginx，即可通过浏览器访问部署好的 Flutter Web 项目。

## 11.9 CORS 跨域问题

CORS（Cross-Origin Resource Sharing，跨域资源共享）是浏览器的一种跨域访问机制。

由于 Flutter Web 运行在浏览器中，因此网络请求会受到浏览器同源策略的限制。

例如，当前端部署在 `https://www.example.com`，而后端部署在 `https://api.example.com` 时，由于主机名不同，属于不同源，浏览器可能会阻止跨域请求。

### 11.9.1 使用 Nginx 反向代理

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

注意：

- `root` 指向 Flutter Web 构建文件所在目录。
- `proxy_pass` 末尾的 `/` 会影响转发路径。例如，请求 `/api/users/` 会被转发为 `/users/`。
- 如果前端和后端使用不同的域名或端口，则可能需要通过 Django 的 `django-cors-headers` 配置跨域访问。

## 11.10 首屏加载解决方案

Flutter Web 首次打开时，需要下载并加载 Flutter 引擎、Dart 编译产物以及相关资源，可能需要等待一段时间。

为了避免用户看到空白页面，可以在 Flutter 应用启动之前，先显示一个加载提示，例如“正在加载中，请稍后”以及圆形加载圈。

可以通过修改 `web/index.html` 实现。

### 11.10.1 添加加载界面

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

<!-- Flutter 首帧渲染完成后隐藏加载界面 -->
<script>
  window.addEventListener('flutter-first-frame', function () {
    document.getElementById('loading').style.display = 'none';
  });
</script>

<!-- 使用 Flutter 默认启动脚本 -->
<script src="flutter_bootstrap.js" async></script>
```

### 11.10.2 工作原理

1. 浏览器打开网页时，首先显示 HTML 中的加载界面。
2. Flutter 默认启动脚本开始加载 Flutter 引擎和应用资源。
3. Flutter 完成初始化并绘制第一帧后，触发 `flutter-first-frame` 事件。
4. 浏览器监听到该事件，自动隐藏加载界面，显示 Flutter 应用。

注意：

- 不需要自行创建或修改 `flutter_bootstrap.js`，保留 Flutter 项目默认生成的启动脚本即可。
- `flutter-first-frame` 表示 Flutter 已经完成首帧渲染，并不代表页面中的网络请求、图片等资源全部加载完成。
- 这是浏览器 HTML 层面的加载界面，而不是 Flutter 的 `CircularProgressIndicator`，主要用于改善 Web 应用首次启动时的视觉体验。

## 11.11 鼠标滚轮平滑滚动

在开发 Flutter Desktop、Flutter Web 时，你是否遇到过，使用鼠标滚轮浏览页面时，可能会出现滚动不够连贯，像一格一格跳动，有时还一抖一抖的情况？

**造成这种情况的原因：**

Flutter 默认的滚动机制主要负责响应滚动输入并更新页面位置，而桌面端鼠标滚轮通常以离散的滚动事件传递滚动量。Flutter 对这些滚动事件的处理方式与普通 HTML 网页的原生滚动机制有所不同，因此在某些设备和浏览器环境下，可能出现滚动不够连贯的情况。

**别急，以下是解决方法：**

可以使用第三方插件 `scroll_animator` 改善滚动体验。它能够为鼠标滚轮、触控板和键盘等滚动操作添加平滑动画。

### 11.11.1 安装依赖

在项目终端中执行：

```bash
flutter pub add scroll_animator
```

然后在需要使用的 Dart 文件中导入：

```dart
import 'package:scroll_animator/scroll_animator.dart';
```

### 11.11.2 配置滚动动画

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

### 11.11.3 在 go_router 中使用平滑滚动

如果项目使用 `go_router` 管理路由，可以在每个需要平滑滚动的路由页面外层分别包裹 `AnimatedPrimaryScrollController`。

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

其中：

- `AnimatedPrimaryScrollController`：为子组件提供动画滚动控制器，并自动管理其生命周期。
- `animationFactory`：用于指定滚动动画效果。例如，`ChromiumEaseInOut` 可以实现类似 Chromium 浏览器的缓动滚动效果。
- 每个路由页面分别使用 `AnimatedPrimaryScrollController` 包裹。
- `primary: true`：让可滚动组件使用外层提供的滚动控制器。支持该属性的组件包括：
  - `ListView`
  - `GridView`
  - `SingleChildScrollView`
  - `CustomScrollView`
- 页面仍然可以使用 `StatelessWidget`，不需要自行创建和释放控制器。