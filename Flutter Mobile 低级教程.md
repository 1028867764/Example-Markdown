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

由于本教程重点介绍 Flutter 移动端的开发，所以下面只介绍 Android、iOS 这两个平台的项目构建方式。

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

### 1.5.3 常用构建参数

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

## 2.11 `mounted`：判断组件是否仍在树中

在 Flutter 中，异步操作（如网络请求、延迟执行、动画或定时器）完成时，页面可能已经被用户关闭或销毁了。此时如果直接调用 `setState()` 更新界面，框架会抛出 `setState() called after dispose()` 异常。`mounted` 就是用来判断当前 `State` 是否仍然挂载在 Widget 树中的安全守卫。

### 2.11.1 `mounted` 是什么

* 它是一个 `bool` 属性，属于 `State`（`BuildContext` 也有对应的 `mounted` 属性，在 Flutter 3.7+ 中跨 `async` 间隙使用 `context.mounted` 也很常见）。
* 当 `State` 被插入到 Widget 树并完成初始化后，`mounted` 为 `true`；当页面被销毁、执行 `dispose()` 之后，`mounted` 会变为 `false`，且不可逆。

### 2.11.2 为什么需要它

异步代码“发出请求”和“收到结果”之间存在时间差：

1. 用户进入页面，`initState()` 或按钮事件触发异步任务。
2. 任务还没完成，用户点击返回上一页，当前页面触发 `dispose()`，状态对象被标记为不再挂载。
3. 异步任务结束，回调继续执行。如果没有检查 `mounted`，调用 `setState()` 就会操作已销毁的 `State`。

### 2.11.3 常见写法

在异步等待之后、调用 `setState()` 或使用 `context` 之前进行检查：

```dart
Future<void> _loadData() async {
  final result = await fetchRemoteData();

  // 如果页面已经销毁，直接提前返回，不再更新状态
  if (!mounted) return;

  setState(() {
    _data = result;
  });
}

```

### 2.11.4 使用建议与注意事项

* **紧跟 `await` 之后检查**：每次跨越 `await` 后，组件状态都可能发生变化，建议在更新状态或执行导航（如 `Navigator.of(context)...`）前检查 `mounted`。
* **不要滥用它掩盖资源泄漏**：`if (!mounted) return;` 能避免对已销毁组件调用 `setState()`，但对于持续运行的 `StreamSubscription`、`Timer`、`AnimationController` 或监听器，仍应在 `dispose()` 中主动取消或移除，而不是只靠 `mounted` 兜底。
* **同步代码通常不需要**：纯同步的 `setState()` 在当前帧内执行，一般不需要额外写 `if (!mounted)`。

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

## 3.2 页面基本结构

### 3.2.1 Scaffold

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

### 3.2.2 AppBar

`AppBar` 是 Material Design 风格页面的顶部导航栏组件，常放在 `Scaffold.appBar` 中，用于展示标题、返回按钮以及操作图标。

**1. 核心属性**

- **`toolbarHeight`**：顶部工具栏的高度（`double`，默认通常为 `56.0`），可用来调高或调矮导航栏。
- **`title`**：顶部栏主标题组件，通常为 `Text`。
- **`centerTitle`**：标题是否居中（`bool`，不同平台默认值不同）。
- **`leading`**：左侧 leading 区域组件，默认在可返回页面自动显示返回箭头。
- **`actions`**：右侧操作图标列表（`List<Widget>`），如搜索、设置、更多按钮。
- **`backgroundColor` / `foregroundColor`**：背景色与前景色（文字/图标颜色）。

**2. 基础示例**

```dart
Scaffold(
  appBar: AppBar(
    toolbarHeight: 45,
    title: const Text('首页'),
    centerTitle: true,
    actions: [
      IconButton(
        icon: const Icon(Icons.search),
        onPressed: () {},
      ),
      IconButton(
        icon: const Icon(Icons.more_vert),
        onPressed: () {},
      ),
    ],
  ),
  body: const Center(child: Text('页面内容')),
)
```

**3. 常见注意点**

- **配合 `Scaffold` 使用**：`AppBar` 通常作为 `Scaffold` 的 `appBar` 参数传入，可自动处理状态栏高度与安全区域。
- **控制右侧按钮数量**：`actions` 一般放 1~3 个高频图标按钮，过多会影响可读性。
- **自定义顶部栏**：若需要高度自定义或复杂布局，可使用 `PreferredSize` 或自定义顶部组件替代。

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
        color: Colors.black.withValues( // 阴影颜色
          alpha: 0.2, // 不透明度，范围 0.0（完全透明）～ 1.0（完全不透明）
        ),
        blurRadius: 10, // 阴影模糊程度，数值越大越模糊
        spreadRadius: 2, // 阴影扩散范围，正值扩大，负值缩小
        offset: Offset(2, 4), // 阴影偏移量（水平、垂直）
      ),
    ],
  ),
)
```

## 3.4 Row 与 Column

### 3.4.1 常用属性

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

其中：

- Row 的主轴是水平方向，交叉轴是垂直方向。
- Column 的主轴是垂直方向，交叉轴是水平方向。
- 属性 `mainAxisAlignment`、`crossAxisAlignment` 只对直接子组件有效，不会自动穿透到孙组件或更深层嵌套的组件。

### 3.4.2 mainAxisAlignment 常用枚举值

| 枚举值                              | 作用             |
| -------------------------------- | -------------- |
| `MainAxisAlignment.start`        | 起始位置对齐         |
| `MainAxisAlignment.end`          | 结束位置对齐         |
| `MainAxisAlignment.center`       | 居中对齐           |
| `MainAxisAlignment.spaceBetween` | 两端对齐，子组件之间均匀分布 |
| `MainAxisAlignment.spaceAround`  | 子组件周围均匀分布空间    |
| `MainAxisAlignment.spaceEvenly`  | 所有间隔均匀分布       |

### 3.4.3 crossAxisAlignment 常用枚举值

| 枚举值                          | 作用              |
| ---------------------------- | --------------- |
| `CrossAxisAlignment.start`   | 起始位置对齐          |
| `CrossAxisAlignment.end`     | 结束位置对齐          |
| `CrossAxisAlignment.center`  | 居中对齐            |
| `CrossAxisAlignment.stretch` | 拉伸子组件，使其占满交叉轴空间 |

### 3.4.4 mainAxisSize 常用枚举值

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

### 3.4.5 枚举值简写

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

### 4.2.1 显示网络图片

```dart
Image.network(
  'https://example.com/image.jpg',
  width: 200,             // 图片宽度
  height: 150,            // 图片高度
  fit: BoxFit.cover,      // 填充方式，可能裁剪图片
)
```

常用属性：

- `width`：图片宽度。
- `height`：图片高度。
- `fit`：设置图片如何适应显示区域。
  - `BoxFit.contain`：完整显示图片，可能留白。
  - `BoxFit.cover`：填满区域，可能裁剪图片。
  - `BoxFit.fill`：拉伸图片，可能改变比例。

### 4.2.2 显示本地资源图片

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

### 4.2.3 `ClipRRect`：圆角矩形裁剪

用于将子组件裁剪为圆角矩形，常用于圆角图片和卡片容器。

**1. 核心属性**

* **`borderRadius`**：圆角大小，如 `BorderRadius.circular(8)` 或 `BorderRadius.only(...)`。
* **`child`**：被裁剪的子组件。
* **`clipBehavior`**：裁剪边缘平滑/性能策略，默认 `Clip.antiAlias`。

**2. 示例**

```dart
ClipRRect(
  borderRadius: BorderRadius.circular(8),
  child: Image.network(
    'https://example.com/sample.jpg',
    width: 120,
    height: 120,
    fit: BoxFit.cover,
  ),
)

```

**3. 对比与建议**

- **与 `BoxDecoration(borderRadius: ...)`**：后者侧重背景与边框，对内部图片/子组件的裁切不如 `ClipRRect` 直接。
- **性能建议**：仅在需要圆角裁切时使用，避免无意义嵌套，长列表中注意控制层级。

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

### 4.7.1 基本用法

```dart
Column(
  children: [
    // 用户名输入框
    TextField(
      keyboardType: TextInputType.text, // 设置键盘类型
      decoration: InputDecoration(
        labelText: '用户名',  // 输入框标签
        hintText: '请输入用户名', // 提示文字
        prefixIcon: Icon(Icons.person), // 前缀图标
        border: OutlineInputBorder(), // 边框样式
      ),
      onChanged: (value) {
        print('用户名变化：$value'); // 输入内容变化时触发
      },
      onSubmitted: (value) {
        print('用户名提交：$value'); // 按下键盘提交键（回车键）时触发
      },
    ),

    SizedBox(height: 16),

    // 密码输入框
    TextField(
      obscureText: true, // 隐藏输入内容
      decoration: InputDecoration(
        labelText: '密码',
        hintText: '请输入密码',
        prefixIcon: Icon(Icons.lock),
        border: OutlineInputBorder(),
      ),
      onChanged: (value) {
        print('密码发生变化');
      },
      onSubmitted: (value) {
        print('密码已提交');
      },
    ),
  ],
)
```
- `keyboardType`：设置键盘类型，例如 `TextInputType.text` 表示普通文本键盘，`TextInputType.number` 表示数字键盘。

### 4.7.2 获取用户输入的内容

可以使用 `TextEditingController` 获取和控制输入框中的文本。

```dart
final TextEditingController controller = TextEditingController();

TextField(
  controller: controller, // 将控制器绑定到输入框
  decoration: InputDecoration(
    hintText: '请输入内容',
  ),
)

// 获取输入内容
print(controller.text);

// 一般赋值（会重置光标位置）
controller.text = '新文本';

// 需要同时控制光标/选区时（例如把光标放到末尾）
controller.value = TextEditingValue(
  text: '新文本',
  selection: TextSelection.collapsed(offset: '新文本'.length),
);

// 清空输入框
controller.clear();

@override
  void dispose() {
    controller.dispose(); // 别忘了释放控制器资源
    super.dispose();
  }
```

**注意：**

- 直接通过 `controller.text = '...'` 修改内容时，光标会被重置到开头（且选区会被清空）；如果还要保留光标或选区，改用 `controller.value = TextEditingValue(...)`。
- **`selection`** 控制的是输入框里的**光标位置或选中范围**（类型是 `TextSelection`）。
- **`TextSelection.collapsed(offset: ...)`** 表示**折叠态选区**——也就是没有选中任何文字，只放一根光标；`offset` 是从 `0` 开始算的字符偏移量。
- 传 `'新文本'.length`（这里是 `3`），就是把光标落在第 3 个字符后面，也就是**末尾**。
- 如果想**选中一段文字**而不是只放光标，通常用 `TextSelection(baseOffset: 起点, extentOffset: 终点)`（比如从 `0` 到 `2`）。

## 4.8 选项与配置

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

### 4.8.3 Switch 开关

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

### 4.8.4 Slider 滑块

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

## 4.9 ListView 列表

`ListView` 用于显示可以滚动的列表，适合展示大量数据。

### 4.9.1 直接定义子组件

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

### 4.9.2 ListView.builder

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

### 4.9.3 设置滚动方向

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

此外，还可以通过 `reverse` 属性反转排列顺序与滚动方向（默认值为 `false`）：

- 垂直列表（`Axis.vertical`）设为 `reverse: true` 时，元素从下往上排列，底部为起始位置（常见于聊天消息列表）。
- 水平列表（`Axis.horizontal`）设为 `reverse: true` 时，元素从右往左排列（在默认 `TextDirection.ltr` 下），右侧为起始位置。

```dart
ListView(
  scrollDirection: Axis.vertical,
  reverse: true, // 反转排列顺序
  children: [
    Text('第 1 项（在下方）'),
    Text('第 2 项'),
    Text('第 3 项（在上方）'),
  ],
)
```

- **提示**：`reverse: true` 同样适用于 `ListView.builder` 等构造函数；当列表内容不足一屏时，`reverse: true` 会让内容贴近起始边（垂直方向贴底、水平方向贴右），与默认行为不同。

### 4.9.4 ListView 的尺寸约束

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

### 4.9.5 滚动物理效果

`ListView` 的 `physics` 属性用于控制列表的滚动物理效果、边缘回弹/停止行为以及是否允许滚动。

**常见 `ScrollPhysics` 类型**

* **`BouncingScrollPhysics()`**：弹性回弹效果（类似 iOS 手感），拉到顶部或底部继续拖动会有回弹动画。
* **`ClampingScrollPhysics()`**：边缘停止效果（类似 Android 手感），滚动到边界时停住并显示边缘提示。
* **`AlwaysScrollableScrollPhysics()`**：即使列表内容不足以填满屏幕，也始终允许触发滚动手势（常配合下拉刷新 `RefreshIndicator` 使用）。
* **`NeverScrollableScrollPhysics()`**：禁用用户手势滚动，常用于嵌套滚动或高度随内容展开的场景（通常配合 `shrinkWrap: true`）。
* **默认行为（不设置或为 `null`）**：根据当前运行平台自动匹配默认滚动物理效果。

```dart
ListView(
  physics: const BouncingScrollPhysics(), // 弹性回弹效果
  children: const [
    ListTile(title: Text('项目 1')),
    ListTile(title: Text('项目 2')),
    ListTile(title: Text('项目 3')),
  ],
)

//  还可以通过 parent 参数组合多种滚动物理效果
ListView(
  physics: const AlwaysScrollableScrollPhysics(
    parent: BouncingScrollPhysics(),
  ),
  children: const [
    ListTile(title: Text('只有一条数据时也允许下拉/回弹')),
  ],
)
```

* **组合使用**：可以通过 `parent` 参数组合多种滚动物理效果。例如，让列表在内容不满一屏时也能拖动，且到边缘时拥有弹性回弹效果。
* **性能建议**：`BouncingScrollPhysics`、`ClampingScrollPhysics`、`AlwaysScrollableScrollPhysics` 等均支持 `const` 构造，建议加上 `const` 减少重复创建对象的开销。

**注意：** `physics` 属性同样适用于 `GridView`、`SingleChildScrollView`、`CustomScrollView` 等其他可滚动组件。

## 4.10 GridView 网格

`GridView` ：用于以网格形式展示内容，例如图片列表、商品列表等，支持滚动浏览。

### 4.10.1 GridView.count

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

### 4.10.2 GridView.builder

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

### 4.10.3 GridView 的尺寸约束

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

## 4.11 SingleChildScrollView 独生滚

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

## 4.12 TabBar 标签栏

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

## 4.13 Drawer 抽屉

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

## 4.14 DropdownMenu 下拉菜单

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

## 4.15 CircularProgressIndicator 加载圈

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

## 4.16 Tooltip 悬浮气泡

`Tooltip` 显示一段简短的提示信息，长按（移动端）或鼠标悬停（桌面端）触发，移开就消失。

常用于图标按钮、功能按钮等空间有限、不方便直接显示文字的场景。

### 4.16.1 基本用法

使用 `Tooltip` 包裹需要显示提示信息的组件，通过 `message` 设置提示内容。

```dart
Tooltip(
  message: '这是一个提示信息',
  child: IconButton(
    onPressed: () {},
    icon: Icon(Icons.info),
  ),
)
```

### 4.16.2 常用属性

| 属性                     | 说明              |
| ---------------------- | --------------- |
| `message`              | 提示信息内容          |
| `child`                | 需要显示提示的子组件      |
| `height`               | 提示框高度           |
| `padding`              | 提示框内部边距         |
| `margin`               | 提示框外部边距         |
| `decoration`           | 提示框装饰，例如背景颜色、圆角 |
| `textStyle`            | 提示文字样式          |
| `preferBelow`          | 是否优先显示在组件下方     |
| `verticalOffset`       | 提示框与组件之间的垂直距离   |
| `waitDuration`         | 鼠标悬停多久后显示提示     |
| `showDuration`         | 提示信息显示多久后自动隐藏   |

### 4.16.3 自定义样式

可以通过 `decoration` 和 `textStyle` 自定义提示框的外观。

```dart
Tooltip(
  message: '删除当前项目',
  padding: EdgeInsets.symmetric(
    horizontal: 12,
    vertical: 8,
  ),
  decoration: BoxDecoration(
    color: Colors.black87,
    borderRadius: BorderRadius.circular(8),
  ),
  textStyle: TextStyle(
    color: Colors.white,
    fontSize: 13,
  ),
  child: IconButton(
    onPressed: () {},
    icon: Icon(Icons.delete),
  ),
)
```

### 4.16.4 显示位置与延迟

```dart
Tooltip(
  message: '这是一个提示信息',

  // 优先显示在组件下方
  preferBelow: true,

  // 与组件之间的垂直距离
  verticalOffset: 20,

  // 悬停 500 毫秒后显示
  waitDuration: Duration(milliseconds: 500),

  // 显示 3 秒后自动隐藏
  showDuration: Duration(seconds: 3),

  child: Icon(Icons.info),
)
```

## 4.17 Dialog 对话框

对话框常用于提示信息、确认操作等场景。

通常可以使用 `showDialog()` 显示对话框。

```dart
ElevatedButton(
  onPressed: () {
    showDialog(
      context: context,
      barrierDismissible: false, // 点击对话框外部不关闭
      builder: (context) {
        return AlertDialog(
          title: const Text('提示'),
          content: const Text('确定要删除这条数据吗？'),
          actions: [
            TextButton(
              onPressed: () {
                Navigator.pop(context); // 关闭对话框
              },
              child: const Text('取消'),
            ),
            TextButton(
              onPressed: () {
                print('确认删除');
                Navigator.pop(context);
              },
              child: const Text('确定'),
            ),
          ],
        );
      },
    );
  },
  child: const Text('显示对话框'),
)
```

注意：

- `showDialog()`：显示对话框。
- `barrierDismissible`：默认为 `true`（点击对话框外部区域可关闭）；设为 `false` 时点击外部不会自动关闭，通常需通过对话框内按钮调用 `Navigator.pop(context)` 关闭。
- `AlertDialog`：常用的提示对话框组件。
- `title`：对话框标题。
- `content`：对话框内容。
- `actions`：对话框底部的操作按钮。
- `Navigator.pop(context)`：关闭当前对话框。

## 4.18 EasyLoading 轻提示

在 Flutter 中，`flutter_easyloading` 是一个非常轻量、好用的全局弹窗与加载提示组件库。它最大的优势是不需要传 `BuildContext`，在异步请求、状态管理回调或普通工具类里也能直接调用显示加载框、进度条、成功/失败提示或 Toast。

目前 pub.dev 最新文档显示版本为 4.0.2，支持 Android、iOS、Windows、macOS、Linux 和 Web。

### 4.18.1 准备工作

添加依赖：

```bash
flutter pub add flutter_easyloading
```

导入：
```bash
import 'package:flutter_easyloading/flutter_easyloading.dart';
```

### 4.18.2 全局初始化

在 MaterialApp 中添加：
```dart
MaterialApp(
  builder: EasyLoading.init(),
  home: const HomePage(),
);
```

如果使用 GoRouter：

```dart
MaterialApp.router(
  builder: EasyLoading.init(),
  routerConfig: router,
);
```

### 4.18.3 普通 Toast

```dart
// 普通提示
EasyLoading.showToast('操作成功');

// 成功提示
EasyLoading.showSuccess('登录成功');

// 失败提示
EasyLoading.showError('登录失败');

// 信息提示
EasyLoading.showInfo('有新消息');

```

默认 Toast 显示在屏幕中央，默认显示时间为 2 秒。

也可以指定显示时间：

```dart
EasyLoading.showToast(
  '操作成功',
  duration: const Duration(milliseconds: 3000), // 本次显示 3 秒
);
```

### 4.18.4 Loading 加载提示

```dart
// 显示加载动画
EasyLoading.show(status: '加载中...');

// 关闭加载动画
EasyLoading.dismiss();
```

结合网络请求：
```dart
try {
  await EasyLoading.show(status: '正在登录...');

  await api.login();

  await EasyLoading.showSuccess('登录成功');
} catch (e) {
  await EasyLoading.showError('登录失败');
}
```

### 4.18.5 进度提示

支持显示百分比进度：
```dart
EasyLoading.showProgress(
  0.5,
  status: '下载中 50%',
);
```

进度值范围是 0.0 ~ 1.0。

### 4.18.6 全局样式配置

可以在应用启动时统一配置：

```dart
void main() {
  EasyLoading.instance
    // 样式
    ..loadingStyle = EasyLoadingStyle.dark
    // 加载动画
    ..indicatorType = EasyLoadingIndicatorType.fadingCircle
    // 遮罩类型
    ..maskType = EasyLoadingMaskType.none
    // Toast 默认位置
    ..toastPosition = EasyLoadingToastPosition.center
    // 默认显示时间
    ..displayDuration = const Duration(seconds: 2)
    // 动画时间
    ..animationDuration = const Duration(milliseconds: 200)
    // 字体大小
    ..fontSize = 15
    // 圆角
    ..radius = 5
    // 加载动画大小
    ..indicatorSize = 40;

  runApp(...);
}
```

## 4.19 本章小结

本章介绍了 Flutter 开发中常用的 UI 组件：

- 基础显示组件：`Text`、`SelectableText`、`SelectionArea`、`Image`、`ClipRRect`、`Icon`、`Card`、`Table`、`ListTile`。
- 交互组件：`Button`、`TextField`、`Checkbox`、`Radio`、`Switch`、`Slider`。
- 滚动组件：`ListView`、`GridView`、`SingleChildScrollView`、`TabBarView`。
- 导航组件：`TabBar`、`Drawer`、`DropdownMenu`。
- 提示组件：`CircularProgressIndicator`、`Tooltip`、`AlertDialog`、`EasyLoading`（第三方组件）。

# 第五章 用户交互与事件处理

## 5.1 点击事件

Flutter 使用 `onPressed`、`onTap` 等回调函数处理用户的点击操作。

不同组件使用的点击事件属性有所不同。

### 5.1.1 ElevatedButton 点击事件

```dart
ElevatedButton(
  onPressed: () {
    print('按钮被点击了');
  },
  child: Text('点击我'),
)
```

### 5.1.2 IconButton 点击事件

```dart
IconButton(
  icon: Icon(Icons.favorite),
  onPressed: () {
    print('收藏按钮被点击了');
  },
)
```

### 5.1.3 点击事件与状态更新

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

## 5.2 GestureDetector 手势识别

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

## 5.3 InkWell 水波纹效果

`InkWell` 是一个支持 Material 水波纹点击效果的组件，常用于按钮、列表项和卡片等交互场景。

### 5.3.1 基本用法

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

### 5.3.2 自定义水波纹样式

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

## 5.4 滚动控制（ScrollController）

`ScrollController` 用于控制可滚动组件，例如 `ListView`、`GridView` 和 `SingleChildScrollView`。

常见用途包括：

- 获取当前滚动位置。
- 获取最大滚动范围。
- 滚动到指定位置。
- 返回列表顶部。

### 5.4.1 基本用法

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

### 5.4.2 获取滚动位置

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



### 5.4.3 滚动到指定位置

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

### 5.4.4 返回顶部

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

## 5.5 焦点管理（FocusNode）

`FocusNode` 用于管理组件的焦点状态，常用于文本输入框。

例如，可以通过代码让输入框获得焦点、失去焦点，或者在用户点击页面其他位置时关闭键盘。

### 5.5.1 基本用法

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

注意：`FocusNode` 需要由 `State` 持有，并在 `dispose()` 中释放，不要在 `build()` 中反复创建。

### 5.5.2 点击空白处关闭键盘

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

## 5.6 表单与输入验证

Flutter 提供了 `Form` 和 `TextFormField` 组件，可以方便地创建表单并验证用户输入。

### 5.6.1 基本用法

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

### 5.6.2 编写输入验证规则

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

### 5.6.3 执行输入验证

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

### 5.6.4 TextField 和 TextFormField

`TextFormField` 同样可以通过 `controller` 属性绑定 `TextEditingController`，用法和 `TextField` 一样，记得在 `dispose()` 中释放：

```dart
class _DemoState extends State<Demo> {
  final TextEditingController _controller = TextEditingController(text: '初始值');

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextFormField(
          controller: _controller,
          validator: (value) => (value == null || value.isEmpty) ? '不能为空' : null,
        ),
        ElevatedButton(
          onPressed: () => print('当前内容: ${_controller.text}'),
          child: const Text('读取内容'),
        ),
      ],
    );
  }
}
```

- `TextField` 适合普通文本输入。
- `TextFormField` 是基于 `TextField` 封装的表单输入组件，支持 `validator` 等表单验证功能。
- `Form` 通常与 `TextFormField` 配合使用。
- `TextEditingController` 用于读取、修改和监听 `TextField` 或 `TextFormField` 中的文本内容。使用后需要在 `dispose()` 中释放资源。

# 第六章 UI 进阶

## 6.1 Theme 主题配置

`ThemeData` 用于统一配置 Flutter 应用的主题样式，例如主题颜色、字体、按钮样式等。通过主题配置，可以让整个应用保持统一的视觉风格。

在 `MaterialApp` 中通过 `theme` 属性设置全局主题。

```dart
MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.white, // 根据种子颜色生成配色方案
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

## 6.2 ExpansionTile 手风琴

手风琴是一种可以展开和折叠内容的 UI 组件，常用于展示常见问题、设置选项和分类信息。

Flutter Material 组件库提供了 `ExpansionTile`，可以方便地实现手风琴效果。

### 6.2.1 基本用法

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

### 6.2.2 多个手风琴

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

### 6.2.3 常用属性

- `title`：手风琴标题。
- `children`：展开后显示的子组件。
- `initiallyExpanded`：是否默认展开。
- `onExpansionChanged`：监听展开和折叠状态变化，回调参数为 `bool`。
- `controller`：控制手风琴的展开和折叠。

### 6.2.4 监听与控制展开状态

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

## 6.3 Sliver 滚动布局

`Sliver` 是 Flutter 中用于构建复杂滚动布局的一组组件，可以让不同类型的内容组合在同一个滚动区域中。

例如，可以实现顶部图片随滚动收缩、标题栏固定，以及列表和网格混合滚动等效果。

普通的 `ListView`、`GridView` 适合简单的滚动列表，而 Sliver 更适合复杂的滚动页面。

### 6.3.1 CustomScrollView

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

### 6.3.2 SliverAppBar 和 SliverList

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

### 6.3.3 SliverGrid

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

### 6.3.4 SliverToBoxAdapter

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

## 6.4 实用的 Flutter UI 组件库集合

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

# 第七章 页面导航与路由

## 7.1 匿名路由与页面跳转

### 7.1.1 路由栈管理（Stack Management）

把 `Navigator` 想象成一副**扑克牌**（后进先出，LIFO），每次跳转就像往牌堆顶放牌，返回就像抽走最上面那张牌：

| 动作 | 常见 API | 扑克牌比喻 | 典型场景 |
| :--- | :--- | :--- | :--- |
| 入栈 | `push` | 往牌堆顶放一张新牌，原页面留在下面 | 普通跳转、带返回值等待 |
| 出栈 | `pop` | 拿走最上面那张牌，回到上一张 | 返回上一页、回传结果 |
| 清空 / 裁剪栈 | `pushAndRemoveUntil` | 按条件 `(route) => bool` 决定留下或清掉旧牌 | 退出登录清全栈、启动分流清过渡页 |

举个连续跳转的例子，栈的变化过程是这样的：

```text
首页
首页 → 详情页
首页 → 详情页 → 设置页
```

通常使用以下方法进行页面导航：

- `Navigator.push()`：打开新页面，将新页面压入堆栈顶部，保留上一页。
- `Navigator.pop()`：关闭当前页面，返回上一页，并可附带返回数据。
- `Navigator.pushAndRemoveUntil()`：推入新页面的同时，按条件清理旧路由（如 `(route) => false` 清空整个堆栈）。

当用户从“设置页”返回时，最顶层的“设置页”被移除，页面重新回到“详情页”。路由栈管理真正要管住的不仅是 API 名字，而是**返回键语义**：用户按返回时，应该回到**上一个合理状态**，而不是回到 Loading 页、已登出页或刚提交完的表单页。

### 7.1.2 页面跳转（push）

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

### 7.1.3 页面返回（pop）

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

### 7.1.4 清空栈并跳转（pushAndRemoveUntil）

当你需要**跳到新页面的同时，把之前的历史路由按条件清理掉**时，可以使用 `Navigator.pushAndRemoveUntil()`。它最常用于**退出登录**、**完成多步向导后重置流程**，以及前面提到的**启动页分流后清掉过渡页**。

基本语法：

```dart
Navigator.pushAndRemoveUntil(
  context,
  MaterialPageRoute(builder: (context) => const LoginPage()),
  (route) => false, // 返回 false 表示移除之前的所有路由
);
```

其中：

- `context`：当前页面的上下文。
- `route`：要推入堆栈顶部的新路由（如 `MaterialPageRoute` 或 `CupertinoPageRoute`）。
- `predicate`：`(Route<dynamic> route) => bool` 判断条件。返回 `true` 的旧路由保留，返回 `false` 的旧路由移除；写 `(route) => false` 就是清空整个旧堆栈。

示例（完成流程并回到首页）：

```dart
// 引导页 / 多步提交完成页中的按钮
ElevatedButton(
  onPressed: () {
    // 清空之前所有页面，只保留首页，避免点返回回到已完成或引导流程
    Navigator.pushAndRemoveUntil(
      context,
      MaterialPageRoute(builder: (context) => const HomePage()),
      (route) => false,
    );
  },
  child: const Text('返回首页'),
)
```

栈的变化过程可以这样理解：

```text
引导页 → 填写资料页 → 确认页
清空旧栈后 → 首页
```

注意：

- 如果你的应用存在嵌套 `Navigator`（例如底部 Tab 内各自包了独立导航栈），直接用默认 `context` 可能只清掉当前 Tab 的子栈，需要配合 `Navigator.of(context, rootNavigator: true)` 或 `navigatorKey` 在根栈上操作。
- 路由被清空只代表页面栈干净了，别忘了同时清理临时表单草稿或状态管理里不再需要的流程状态。

## 7.2 iOS 风格的页面跳转效果

默认情况下，`MaterialPageRoute` 会根据平台采用不同的页面转场动画。

如果希望页面统一采用 iOS 风格的左右滑动效果，可以使用 `cupertino_ui` 组件库提供的 `CupertinoPageRoute`。

### 7.2.1 导入组件库

```bash
flutter pub add cupertino_ui
```

导入：

```dart
import 'package:cupertino_ui/cupertino_ui.dart';
```

### 7.2.2 使用 CupertinoPageRoute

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

### 7.2.3 页面转场效果

使用 `CupertinoPageRoute` 时：

- **push：** 新页面从屏幕右侧向左滑入。
- **pop：** 当前页面向屏幕右侧滑出，返回上一页面。

这种转场效果模拟了 iOS 原生应用的页面导航体验，即使在 Windows 和 Web 平台上，也可以体验类似的左右滑动效果。

## 7.3 页面间传递参数

页面之间可以通过构造函数传递参数。

例如，从首页跳转到详情页时，将商品名称和价格传递给详情页。

### 7.3.1 构造函数传递参数（StatelessWidget）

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

### 7.3.2 构造函数传递参数（StatefulWidget）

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

### 7.3.3 页面返回时传递数据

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

## 7.4 命名路由、全局导航键与启动分流

### 7.4.1 routes、initialRoute 与 navigatorKey 基础配置

在前面的小节里，每次跳转都要手写 `MaterialPageRoute` 或 `CupertinoPageRoute`，页面一多就会散落在各个按钮里。

**命名路由**的做法是：先在 `MaterialApp` 上用字符串路径统一登记页面，再用 `initialRoute` 指定启动时的第一张页面；同时挂上 `navigatorKey`，让**没有 `BuildContext` 的地方**（如网络拦截器收到 `401` 自动登出）也能安全执行命名路由跳转。

```dart
final rootNavigatorKey = GlobalKey<NavigatorState>();

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      navigatorKey: rootNavigatorKey,
      initialRoute: '/splash',
      routes: {
        '/splash': (context) => const SplashPage(),
        '/login': (context) => const LoginPage(),
        '/home': (context) => const HomePage(),
      },
      onUnknownRoute: (settings) {
        return MaterialPageRoute(
          builder: (_) => const LoginPage(),
          settings: settings,
        );
      },
    );
  }
}
```

常见调用方式：

* `Navigator.pushNamed(context, '/home');`：按路由名压入新页面。
* `rootNavigatorKey.currentState?.pushNamedAndRemoveUntil('/home', (route) => false);`：跳到命名路由的同时清空旧栈（适合启动分流、登录成功、主动退出与 401 强制回退）。
* 返回上一页依旧使用 `Navigator.pop(context);`。

补充建议：

* 静态 `routes` 表适合结构固定的页面；如果详情页需要强类型参数，建议用 `onGenerateRoute` 统一解析 `RouteSettings.arguments`，或者在业务规模扩大后切换到声明式路由。
* 在移动端 App 中，`access_token` 优先用 `flutter_secure_storage` 保存；若后续涉及 Web 端部署遇到安全存储兼容性问题，可按目标平台单独替换为 `SharedPreferences` 等方案。

### 7.4.2 启动分流（根据 access_token 跳转）

冷启动时如果直接写死 `initialRoute: '/home'`，未登录用户会先闪一下首页再被踢走；如果异步读取 `access_token` 完成后用 `pushNamed`，启动过渡页又会残留在栈里。更稳妥的做法是：**先进 `/splash` 做校验，校验完成后用 `rootNavigatorKey.currentState?.pushNamedAndRemoveUntil` 把启动页清掉**。

```dart
class SplashPage extends StatefulWidget {
  const SplashPage({super.key});

  @override
  State<SplashPage> createState() => _SplashPageState();
}

class _SplashPageState extends State<SplashPage> {
  bool _navigated = false;
  bool _isChecking = false;

  @override
  void initState() {
    super.initState();
    // 等首帧绘制完成后再执行启动校验，避免在 initState 阶段过早触发路由跳转
    WidgetsBinding.instance.addPostFrameCallback((_) {
      _bootstrap();
    });
  }

  Future<void> _bootstrap() async {
    if (_navigated || _isChecking) return;
    _isChecking = true;

    try {
      final hasValidToken = await _checkAccessToken().timeout(
        const Duration(seconds: 6),
        onTimeout: () => false,
      );
      if (!mounted || _navigated) return;

      _navigated = true;
      final targetRoute = hasValidToken ? '/home' : '/login';

      rootNavigatorKey.currentState?.pushNamedAndRemoveUntil(
        targetRoute,
        (route) => false,
      );
    } finally {
      _isChecking = false;
    }
  }

  Future<bool> _checkAccessToken() async {
    // 1. 从 flutter_secure_storage 读取 access_token
    // 2. 为空直接返回 false；非空则请求校验接口（如 /auth/me），401 清理本地 token 并返回 false
    await Future<void>.delayed(const Duration(milliseconds: 300));
    return false;
  }

  @override
  Widget build(BuildContext context) {
    return const Scaffold(
      body: Center(child: CircularProgressIndicator()),
    );
  }
}
```

栈的变化过程：

```text
启动：/splash
校验通过：清空旧栈 → /home
校验失败：清空旧栈 → /login
拦截器 401：清空 token → rootNavigatorKey 清空旧栈 → /login
```

### 7.4.3 常见坑与联调清单

- **别在 `initState()` 里直接 `await` 跳转**：`initState` 不是 `async` 函数，配合 `addPostFrameCallback` 触发异步校验，既能保证 `Navigator` 已挂载，也方便在 `await` 后做 `mounted` 检查。
- **必须绑定 `navigatorKey`**：`MaterialApp` 必须传入 `navigatorKey: rootNavigatorKey`，否则 `currentState` 为 `null` 时会静默跳过跳转。
- **双保险防重复跳转**：启动分流用 `_navigated` + `_isChecking` 防重入；拦截器收到 `401` 时加 `isHandlingUnauthorized` 锁，避免多个并发请求同时触发 `logout()` 和重复 `pushNamedAndRemoveUntil`。
- **超时与弱网兜底**：`_checkAccessToken()` 必须带超时或异常分支，防止卡死在加载圈；如果业务上“断网但本地有未过期 token”允许离线进首页，则需把“网络超时”和“服务端明确返回 401”拆开处理。
- **统一收口到全局导航键**：无论是主动退出、登录成功，还是拦截器 `401` 被动踢出，都统一走 `AuthNotifier.logout()` 清理凭证并经由 `rootNavigatorKey.currentState?.pushNamedAndRemoveUntil` 跳转，避免多个页面各自维护一套路由调用。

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
// ❌ 错误示例
@override
Widget build(BuildContext context) {
  setState(() {
    count++; // 错误：build() 执行时又触发界面重建
  });

  return Text('$count');
}
```

## 8.3 Riverpod
略，详见 

👉 [Riverpod 并不难（2027年1月）](https://blog.csdn.net/2403_88863963/article/details/172934048?spm=1001.2014.3001.5501)

👉 [Riverpod 低级教程（2027年1月重制版）](https://blog.csdn.net/2403_88863963/article/details/172441144?spm=1001.2014.3001.5501)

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

## 9.5 请求拦截器与统一封装

在实际项目中，通常会有大量网络请求。如果每次请求都单独配置请求头、处理异常和添加身份认证信息，会产生很多重复代码。

因此，可以通过 Dio 的拦截器和统一封装来集中管理网络请求。

### 9.5.1 请求拦截器

请求拦截器可以在请求发送之前执行一些操作，例如添加请求头、身份认证信息和日志。

```dart
// 添加请求拦截器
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

相比普通的本地键值存储，安全存储插件利用 Android、iOS、Windows 和 macOS 提供的安全存储机制保存敏感数据。

**注意：** `flutter_secure_storage` 不仅支持 Android、iOS、Windows、macOS 和 Linux，也支持 Web，但 Web 端的安全性与移动端和桌面端有所不同，目前仍属于实验性支持。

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

### 9.6.4 使用拦截器自动添加 Token

如果每次请求都手动添加 Token，会产生重复代码。

可以通过请求拦截器自动读取 Token 并添加到请求头中。

```dart
import 'package:dio/dio.dart';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

final dio = Dio(
  BaseOptions(
    baseUrl: 'https://example.com/api',
  ),
);

final storage = FlutterSecureStorage();

// 添加请求拦截器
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

## 9.7 文件上传

### 9.7.1 FormData 和 MultipartFile

Dio 可以通过 `FormData.fromMap({})` 和 `MultipartFile.fromFile()` 上传文件。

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

- `FormData.fromMap({})`：用于构建表单数据。
- `MultipartFile.fromFile()`：将本地文件转换为可上传的文件对象。
- `filePath`：本地文件的路径。
- `filename`：指定上传文件的名称。

如果服务器要求同时提交其他字段，也可以放入 `FormData`：

```dart
FormData formData = FormData.fromMap({
  'username': 'Tom',
  'avatar': await MultipartFile.fromFile(filePath),
});
```

注意：实际项目中，文件路径通常由图片选择器、文件选择器等插件提供，不应直接假设固定的本地路径。

### 9.7.2 上传进度监听

在上传大文件或多张图片时，可以通过 `dio.post()` 的 `onSendProgress` 回调获取已发送字节数（`sent`）和总字节数（`total`），用于更新进度条或禁用重复点击。传入回调后，Dio 会在发送请求体的过程中**自动调用**它，不需要手动循环触发。

```dart
double progress = 0.0;
int _lastUiUpdateMs = 0;

final response = await dio.post(
  '/upload/',
  data: formData,
  onSendProgress: (int sent, int total) {
    if (total <= 0) return;
    final next = sent / total;
    final now = DateTime.now().millisecondsSinceEpoch;
    // 变化 >= 1%、距上次刷新 >= 120ms 或刚好发完时再刷新，避免高频重绘
    if ((next - progress).abs() >= 0.01 ||
        now - _lastUiUpdateMs >= 120 ||
        sent == total) {
      progress = next;
      _lastUiUpdateMs = now;
      print('上传进度：${(progress * 100).toStringAsFixed(1)}%');
      // setState(() {});
    }
  },
);

// 请求体发完且服务端返回后，统一收口到 100%，避免停在 98% 或因 total <= 0 漏刷
progress = 1.0;
```

说明：

* `sent`：当前已经发送的字节数。
* `total`：本次请求体总字节数；部分网络环境或分块编码下可能为 `-1` 或 `0`，更新 UI 前最好先判断 `total > 0`。
* **触发频率与结束收口**：`onSendProgress` 属于按网络缓冲区批次自动回调，不是“每 1 个字节都触发”，极快网络或小文件甚至可能只跳几次或直接接近完成；因此建议做简单节流（如用 `.abs()` 算变化幅度，兼容重试/回退），并在 `await dio.post(...)` 正常结束后手动把 `progress` 设为 `1.0`（下一轮上传前再重置为 `0.0`）。
* **结合页面状态更新**：在 `StatefulWidget` 里把 `progress` 存为状态字段，在 `setState` 中更新即可；如果使用 Riverpod 等状态管理，也可把进度暴露给页面监听。
* 可以将计算得到的进度绑定到 `LinearProgressIndicator` 等组件，实现可视化的上传进度条。

### 9.7.3 取消上传（`CancelToken`）

如果用户在上传中途返回上一页或点击“取消”，可以传入 `CancelToken` 中止请求：

```dart
final cancelToken = CancelToken();

try {
  final response = await dio.post(
    '/upload/',
    data: formData,
    cancelToken: cancelToken,
    onSendProgress: (sent, total) {
      if (total > 0) {
        print('进度：${(sent / total * 100).toStringAsFixed(0)}%');
      }
    },
  );
  print(response.data);
} on DioException catch (e) {
  if (CancelToken.isCancel(e)) {
    print('已取消上传');
  } else {
    rethrow;
  }
}

// 需要中止时调用：
// cancelToken.cancel('用户主动取消');
```

**实战小贴士**

* **多图一次性上传**：把 `MultipartFile.fromFile` 放进 `List` 再塞进 `FormData` 即可，依然共用同一个 `onSendProgress`（注意和后端确认字段名是 `files` 还是 `files[]`）。
* **超时与鉴权联动**：文件上传耗时通常比普通 JSON 接口长，可单独调大 `sendTimeout`；若接口返回 `401`，仍由全局拦截器统一清理 `access_token` 并跳转登录页，避免在 `catch` 里重复弹错误提示。

# 第十章 平台功能与插件

Flutter 除了提供丰富的 UI 组件和布局组件，还可以通过调用系统 API 或使用第三方插件，访问设备的本地存储、相机、相册、文件系统、剪贴板、通知等功能。

本章主要介绍 Flutter 开发中常见的平台功能，以及如何使用 `pub.dev` 上的第三方插件。

## 10.1 pub.dev 插件生态

`pub.dev` 是 Dart 和 Flutter 官方的包管理平台，开发者可以在上面查找、使用和发布第三方插件及软件包。

Flutter 本身提供了大量基础功能，但某些功能需要借助第三方插件实现，例如访问相机、选择文件、获取设备信息等。

### 10.1.1 查找插件

可以访问以下网站查找插件：

[https://pub.dev](https://pub.dev?utm_source=chatgpt.com)

搜索插件时，可以重点关注以下信息：

- **Popularity**：插件的受欢迎程度。
- **Pub Points**：插件的代码质量评分。
- **Likes**：插件获得的点赞数量。
- **Platforms**：插件支持的平台，例如 Android、iOS、Web、Windows 等。
- **Documentation**：插件的使用文档和示例。

### 10.1.2 安装插件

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

### 10.1.3 使用插件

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

## 10.2 SharedPreferences 本地存储

`SharedPreferences` 是一种轻量级本地存储方案，用于在设备上保存少量简单的数据，例如用户设置、主题模式、登录状态等。

它支持保存以下数据类型：

- `int`：整数
- `double`：浮点数
- `bool`：布尔值
- `String`：字符串
- `List<String>`：字符串列表

### 10.2.1 安装插件

在终端中执行：

```bash
flutter pub add shared_preferences
```

导入插件：

```dart
import 'package:shared_preferences/shared_preferences.dart';
```

### 10.2.2 保存数据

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

### 10.2.3 读取数据

```dart
final prefs = await SharedPreferences.getInstance();

// 读取数据，不存在时返回默认值
String username = prefs.getString('username') ?? '';
int age = prefs.getInt('age') ?? 0;
bool isLogin = prefs.getBool('isLogin') ?? false;
double height = prefs.getDouble('height') ?? 0.0;
List<String> hobbies = prefs.getStringList('hobbies') ?? [];
```

### 10.2.4 删除数据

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

## 10.3 Clipboard 剪贴板

Flutter 的 `Clipboard` 类可以直接访问系统剪贴板，不需要安装第三方插件。

常见用途包括复制文本和读取剪贴板中的文本。

- `Clipboard.setData()` 用于写入剪贴板。
- `Clipboard.getData()` 用于读取剪贴板。
- 剪贴板属于系统资源，不同平台对读取操作可能存在不同的限制。

### 10.3.1 复制文本

```dart
import 'package:flutter/services.dart';

Future<void> copyText() async {
  // 将文本复制到系统剪贴板
  await Clipboard.setData(
    const ClipboardData(text: 'Hello Flutter'),
  );
}
```

### 10.3.2 读取文本

```dart
import 'package:flutter/services.dart';

Future<void> readText() async {
  // 读取系统剪贴板中的文本
  final data = await Clipboard.getData('text/plain');

  print(data?.text);
}
```

## 10.4 权限管理

在访问相机、相册、麦克风、定位等设备功能时，通常需要先获得用户授权。

不同平台的权限管理方式有所不同，Android 和 iOS 通常需要在运行时向用户申请权限。

Flutter 可以使用第三方插件 `permission_handler` 管理设备权限。

### 10.4.1 安装插件

```bash
flutter pub add permission_handler
```

导入插件：

```dart
import 'package:permission_handler/permission_handler.dart';
```

### 10.4.2 检查和申请权限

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

### 10.4.3 常见权限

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

## 10.5 相机与相册

Flutter 可以使用第三方插件 `image_picker` 调用系统相机拍照，或者从系统相册中选择图片。

### 10.5.1 安装插件

```bash
flutter pub add image_picker
```

导入插件：

```dart
import 'package:image_picker/image_picker.dart';
```

### 10.5.2 多图选择与合并暂存（相册多选 + 相机追加）

相机原生通常一次只拍一张，因此需要“一次性上传多张（可能来自相机或相册）”时，常见交互是**先挑好一个 `List<XFile>` 预览列表，再点“开始上传”**：

```dart
class MultiImagePickerHelper {
  MultiImagePickerHelper(this._picker);

  final ImagePicker _picker;

  /// 从相册一次选多张
  Future<List<XFile>> pickFromGallery({int limit = 9}) async {
    return _picker.pickMultiImage(
      limit: limit,
      imageQuality: 85,
    );
  }

  /// 拍一张照片，用于追加到待上传队列
  Future<XFile?> pickFromCamera() async {
    return _picker.pickImage(
      source: ImageSource.camera,
      imageQuality: 85,
    );
  }
}

// 调用示例：

// 1. 先实例化 ImagePicker（页面或 State 中建议复用同一个实例）
final picker = ImagePicker();

// 2. 再传入 MultiImagePickerHelper
final pickerHelper = MultiImagePickerHelper(picker);
```

### 10.5.3 结合 Dio 一次性上传多张

选图与上传拆开后，直接复用第 9 章的 `Dio` 鉴权客户端（含 `access_token` 注入与 `401` 自动登出）：

```dart
import 'package:dio/dio.dart';

class ImageUploadService {
  ImageUploadService(this._dio);

  final Dio _dio;

  Future<Response<dynamic>> uploadImages({
    required List<XFile> files,
    String fieldName = 'files', // 视后端字段名而定，也可能是 'files[]'
    Map<String, dynamic>? extraFields,
    void Function(int sent, int total)? onProgress,
  }) async {
    if (files.isEmpty) {
      throw ArgumentError('请至少选择一张图片');
    }

    final multipartFiles = await Future.wait(
      files.map(
        (file) => MultipartFile.fromFile(
          file.path,
          filename: file.name,
        ),
      ),
    );

    final formData = FormData.fromMap({
      ...?extraFields,
      fieldName: multipartFiles,
    });

    return _dio.post(
      '/upload/images',
      data: formData,
      onSendProgress: onProgress,
    );
  }
}
```

### 10.5.4 后端接收要点（以 DRF 后端中转 COS 为例）

前端用 `FormData` 打包成 `multipart/form-data` 发上来后，服务端不能按单张图直接取键：

- **`getlist` 取全量文件**：`request.FILES` 是多值字典，直接按下标/键取值常只拿到最后一张；DRF 侧通常用 `request.FILES.getlist('files')`（或对齐 `files[]`）取出整批文件列表。
- **`for ... in` 逐个校验与转存**：遍历列表时依次做大小/类型校验、生成防冲突 Key，再把文件流转存到 COS 并收集 URL 返回给 Flutter。

```python
class MultiImageUploadView(APIView):
    def post(self, request):
        files = request.FILES.getlist('files')  # 对应前端 FormData 字段名
        urls = []

        for f in files:
            # 校验大小/类型、生成唯一 Key（略）
            url = upload_to_cos(f)  # 内部调用 COS SDK 转存（略）
            urls.append(url)

        return Response({'urls': urls})
```

* **代价提示**：走后端中转会占服务器带宽与超时预算；图片多、体积大时，更常见的是改用前端直传 COS，只把 URL 列表提交给 DRF 入库。中小体量、需要后端强鉴权/打水印/审图时，DRF `getlist` + `for ... in` 转存完全够用。

### 10.5.5 平台配置说明与实战避坑

* **Android：** 现代 Photo Picker 多数场景无需额外配置存储权限；若涉及旧版路径或指定目录需留意权限配置。
* **iOS：** 需要在 `ios/Runner/Info.plist` 中声明相机和照片库访问用途说明。
* **Windows：** 支持通过系统文件选择器选择图片，但默认不支持直接调用相机拍照。
* **Web：** 支持通过浏览器选择图片，也可以根据浏览器支持情况调用摄像头。
* **缓存目录：** 使用相机拍摄的图片通常保存在应用缓存目录中，如需永久保存应自行移动到合适位置。
* **字段名对齐：** 确认后端接收的是 `files`、`files[]` 还是分多次单图接口。
* **内存与超时：** 多图原图直接进 `FormData` 容易 OOM 或超时，建议设 `imageQuality` / `maxWidth` / `maxHeight` 压缩并调大 `sendTimeout`。
* **部分失败处理：** 整批上传只要一张失败就会整单报错；若允许“部分成功”，可改成分批并发（如每次 3 张）。
* **401 联动：** 多图上传触发 `401` 时，确保全局拦截器清 token 并跳登录页后，页面 `catch` 不要再弹重复的“上传失败”提示。

官方文档：[image_picker](https://pub.dev/packages/image_picker?utm_source=chatgpt.com)

# 第十一章 Flutter Desktop & Web 开发

[Flutter Desktop & Web 低级教程（2027年1月重制版）](https://blog.csdn.net/2403_88863963/article/details/172097814?spm=1001.2014.3001.5501)