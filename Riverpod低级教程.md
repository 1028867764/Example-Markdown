# 第一章：Riverpod 基础

## 1.1 Riverpod 简介

**Riverpod** 是 Flutter 生态中最受欢迎的状态管理（State Management）与依赖注入框架之一，由经典状态管理库 `Provider` 的作者 Remi Rousselet 开发（Riverpod 本质上是 Provider 的字母重新排列）。

**为什么选择 Riverpod？**

对于初学者来说，理解 Riverpod 解决了哪些痛点非常重要：

* **编译时安全（Compile-safe）**：传统的 `Provider` 依赖 `BuildContext` 查找状态，如果层级不对，运行时会直接抛出 `ProviderNotFoundException` 异常；而 Riverpod 在编译阶段就能发现错误，大大减少线上崩溃。
* **不依赖 BuildContext**：你可以在没有 UI 上下文的地方（如纯 Dart 逻辑层、工具类、甚至另一个状态内部）轻松读取或修改状态。
* **声明式与响应式**：当状态发生变化时，只有**真正监听了该状态**的 Widget 会重新构建（Rebuild），性能极佳。
* **自动释放资源（AutoDispose）**：支持在页面关闭、不再有组件监听某状态时自动销毁该状态，有效避免内存泄漏。

## 1.2 Riverpod 的核心概念

在写代码前，先认识 Riverpod 中最核心的三个“角色”：

### 1.2.1 Provider（状态提供者）

   * 它是存放状态或业务逻辑的“容器”（通常定义为全局 `final` 变量）。
   * **注意：** 把 Provider 声明为全局变量并不会破坏代码规范，因为它只是一个“状态的声明/蓝图”，真正的数据存储在底层的 `ProviderScope` 中。

### 1.2.2 WidgetRef（组件引用 / 遥控器）

* Widget 想要和 Provider 交互，必须通过 `WidgetRef`（通常简写为 `ref`）。常用的三个操作：

* `ref.watch(provider)`：**监听**状态。状态一变，当前 Widget 自动刷新（最常用，写在 `build` 方法里）。
* `ref.read(provider)`：**读取**一次状态，或获取状态控制器来**修改状态**。不监听变化，适合用在按钮点击事件（`onPressed`）等回调中:
    * 读取值：`ref.read(userProvider)`；
    * 修改状态：`ref.read(counterProvider.notifier).state++` 或调用自定义方法 `ref.read(todoProvider.notifier).addTodo(...)`。
* `ref.listen(provider, (prev, next) {...})`：**侦听**状态变化以执行副作用。状态变化时只触发回调（可对比旧值 `prev` 与新值 `next`），**不会触发 Widget 重建**，适合弹 `SnackBar`、弹窗或跳转页面。

### 1.2.3 消费者

在 Riverpod 中，想要在界面里读取或监听状态的 Widget 被称为**消费者**，主要分为**无状态**和**有状态**两种写法：

**1. 无状态消费者（`ConsumerWidget`）**：

用来替代 Flutter 原生的 `StatelessWidget`。它的 `build` 方法多了一个 `WidgetRef ref` 参数，适合界面本身没有临时局部状态（比如输入框焦点、动画控制器、Tab 状态）的场景。

```dart
class GreetingText extends ConsumerWidget {
  const GreetingText({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final name = ref.watch(userNameProvider);
    return Text('你好，$name');
  }
}
```

**2. 有状态消费者（`ConsumerStatefulWidget` + `ConsumerState`）**：

用来替代 Flutter 原生的 `StatefulWidget`。它在保留 `initState`、`dispose` 和局部状态的同时，让 `State` 内部可以通过 `ref`（注意：在 `ConsumerState` 中 `ref` 是属性，不需要作为参数传给 `build`）操作 Provider。

```dart
class SearchPage extends ConsumerStatefulWidget {
  const SearchPage({super.key});

  @override
  ConsumerState<SearchPage> createState() => _SearchPageState();
}

class _SearchPageState extends ConsumerState<SearchPage> {
  // 局部状态：输入框控制器
  final TextEditingController _controller = TextEditingController();

  @override
  void initState() {
    super.initState();
    // 可以在生命周期方法中通过 ref 读取初始状态
    final initialKeyword = ref.read(searchKeywordProvider);
    _controller.text = initialKeyword;
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // 注意：ConsumerState 里直接用内置的 ref 属性，而不是 build 方法的参数
    final results = ref.watch(searchResultsProvider);

    return Column(
      children: [
        TextField(controller: _controller),
        Expanded(child: Text('结果数量：${results.length}')),
      ],
    );
  }
}
```

## 1.3 安装与配置

### 1.3.1 添加依赖

在项目根目录的终端中运行以下命令，安装适用于 Flutter 的 Riverpod 包：

```bash
flutter pub add flutter_riverpod
```

*(注：如果你打算使用 Riverpod 的代码生成注解功能，后续还可以安装 `riverpod_annotation` 和 `riverpod_generator`，入门阶段只需 `flutter_riverpod` 即可。)*

### 1.3.2 引入头文件

在需要使用 Riverpod 的 `.dart` 文件顶部引入：

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
```

## 1.4 ProviderScope 的作用

使用 Riverpod 的**第一步**，也是必须做的一步，是在应用的根节点用 `ProviderScope` 包裹你的根组件（通常是 `MyApp`）。

**代码示例**

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  runApp(
    // 1. 必须使用 ProviderScope 包裹整个应用
    const ProviderScope(
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: HomePage(),
    );
  }
}

```

**核心作用解析**

* **状态仓库（容器）**：前面提到 `Provider` 只是状态的“声明”，而 `ProviderScope` 才是真正存储所有状态实例和数据的“大仓库”。
* **状态隔离与测试**：在编写单元测试时，每个测试用例都会创建一个独立的 `ProviderScope`，保证测试之间互不干扰，无需手动重置全局变量。
* **局部覆盖（Override）**：在特定子树下嵌套新的 `ProviderScope`，可以临时替换某个 Provider 的实现（常用于全局换肤、Mock 假数据等场景）。

## 1.5 Riverpod 的基本工作原理

Riverpod 的工作流可以概括为 **“单向数据流 + 订阅发布模式”**，下面通过一个极简的**计数器示例**（使用 `NotifierProvider` + `Notifier`）来串联整个过程：

### 1.5.1 完整可运行示例

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 1. 定义状态控制器（Notifier）：管理状态以及修改状态的方法
class CounterNotifier extends Notifier<int> {
  @override
  int build() {
    // 初始状态为 0
    return 0;
  }

  // 修改状态的方法：赋值给 state 就会通知监听者
  void increment() {
    state++;
  }
}

// 2. 定义 NotifierProvider（状态蓝图）：把 CounterNotifier 暴露给外部
final counterProvider = NotifierProvider<CounterNotifier, int>(
  CounterNotifier.new,
);

void main() {
  // 3. 启动状态仓库
  runApp(const ProviderScope(child: MaterialApp(home: CounterPage())));
}

// 4. 继承 ConsumerWidget，获取操作状态的遥控器 (ref)
class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 5. 订阅状态：使用 ref.watch 监听 counterProvider 的当前状态值（int）
    // 只要 state 发生变化，订阅该 state 的 widget 就会局部刷新 UI
    final int count = ref.watch(counterProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod 计数器')),
      body: Center(
        child: Text(
          '当前计数: $count',
          style: const TextStyle(fontSize: 28),
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          // 6. 触发状态变更：在点击回调中使用 ref.read 获取 Notifier 实例并调用方法
          // 注意：回调事件中千万不要用 ref.watch！
          ref.read(counterProvider.notifier).increment();
        },
        child: const Icon(Icons.add),
      ),
    );
  }
}

```

### 1.5.2 运行原理拆解（4 步闭环）

1. **懒加载创建（Lazy Initialization）**：
程序刚启动时，`counterProvider` 和 `CounterNotifier` 并不会立即占用内存。直到页面首次调用 `ref.watch(counterProvider)` 时，`ProviderScope` 才会实例化 `CounterNotifier`、执行它的 `build()` 拿到初始值 `0` 并缓存起来。
2. **建立依赖关系（Subscribe）**：
`CounterPage` 调用 `ref.watch` 后，Riverpod 会在底层记录下：“`CounterPage` 正在依赖 `counterProvider`”。
3. **触发状态变更（Mutate）**：
用户点击加号按钮，通过 `ref.read(counterProvider.notifier).increment()` 调用控制器方法，修改 `state`（从 `0` 变成 `1`）。
4. **精准局部刷新（Notify & Rebuild）**：
`ProviderScope` 检测到 `state` 变化，立即通知所有订阅了它的组件。`CounterPage` 收到通知后重新执行 `build` 方法，拿到最新值 `1` 并更新屏幕文字，而页面上其他未监听该状态的组件则完全不受影响。

## 1.6 本章小结

```
[State（状态、数据）]
         ▲
         │  状态更新后通知监听者重建
         ▼
[Notifier/AsyncNotifier（状态管理者）]
         ▲
         │  调用方法修改状态 / 暴露状态与管理者
         ▼
[Provider（将状态管理者与状态暴露给 UI 层）]
         ▲
         │  ⚡ UI 层通过遥控器（WidgetRef）连接 Provider
         ▼
[UI 层（消费者）]
      ├── ConsumerWidget
      ├── ConsumerStatefulWidget
      └── ConsumerState
```

# 第二章：Notifier 同步状态管理

## 2.1 Notifier 简介

在 Riverpod 2.0 及以上版本中，`Notifier` 是官方最推荐用于管理**同步可变状态**的核心类（用来替代旧版本的 `StateNotifier`）。

简单来说，你可以把 `Notifier` 理解为一个**自带数据存储（`state`）和业务逻辑方法的“状态管家”**：
* **数据集中管理**：把需要共享的数据放进 `Notifier` 里，而不是散落在各个页面中。
* **UI 与逻辑分离**：页面（Widget）只负责展示数据和触发事件，具体的加减乘除、列表增删等逻辑全部封装在 `Notifier` 内部。
* **自动通知刷新**：当内部数据发生变化时，所有监听它的页面会自动重新渲染。

## 2.2 创建 Notifier

创建一个 `Notifier` 需要继承 `Notifier<T>`，其中泛型 `<T>` 是你要管理的数据类型（可以是 `int`、`String`、`List`，也可以是自定义的 Model 类）。

下面以最经典的“计数器”为例：

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 1. 继承 Notifier<int>，表示这个管家管理的是一个整数（int）类型的状态
class CounterNotifier extends Notifier<int> {
  
  // 2. 必须重写 build() 方法，用来返回状态的“初始值”
  @override
  int build() {
    return 0; // 计数器默认从 0 开始
  }
}

```

## 2.3 build() 方法

`build()` 方法是 `Notifier` 中**唯一必须实现**的方法，它的核心作用是**初始化状态**。

* **执行时机**：只有当某个页面第一次读取或监听 `counterProvider` 时，`build()` 才会执行（懒加载机制）。
* **注意事项**：不要在 `build()` 里写修改状态（比如 `state = 1`）的逻辑，它应该保持纯粹，只负责计算并返回一个初始值。
* **自带 `ref` 属性**：在 `Notifier` 内部，你可以直接使用 `this.ref`（通常简写为 `ref`）去读取其他 Provider 的值。

```dart
class GreetingNotifier extends Notifier<String> {
  @override
  String build() {
    // 可以在 build 中通过 ref 读取其他 Provider 的初始配置
    // final userName = ref.watch(userNameProvider);
    return '你好，Riverpod！'; 
  }
}

```

## 2.4 state 状态的读取与修改

在 `Notifier` 类的内部，Riverpod 已经为你内置了一个名为 `state` 的属性：

- **读取状态**：直接访问 `state` 变量即可拿到当前最新的值。
- **修改状态**：直接给 `state` 赋值（`state = 新值`）。

>**新手避坑指南（不可变性原则）**：
>Riverpod 判断状态是否改变，是通过对比**旧 `state` 和新 `state` 的内存地址/值是否相等**。
>* 如果是 `int`、`String` 等基础类型，直接 `state = state + 1` 等操作即可。
>* 如果是 `List` 或自定义对象，**千万不要**直接修改原数据（如 `state.add('新数据')` 或 `state.name = '张三'`），这样引用没变，UI 不会刷新；应该创建新对象重新赋值给 `state`。
>   * **列表示例**：`state = [...state, '新数据'];`
>   * **对象示例（使用 `copyWith`）**：只更新需要修改的字段，其余字段原封不动拷贝到新对象中：

 ```dart
 class Profile {
   final String name;
   final int coins;

   const Profile({required this.name, required this.coins});

   // 返回一个基于当前属性的新 Profile 实例
   Profile copyWith({String? name, int? coins}) {
     return Profile(
       name: name ?? this.name,
       coins: coins ?? this.coins,
     );
   }
 }

 class ProfileNotifier extends Notifier<Profile> {
   @override
   Profile build() => const Profile(name: '小明', coins: 10);

   void addCoins(int amount) {
     // 生成新的 Profile 对象并赋值给 state，name 保持不变，coins 增加
     state = state.copyWith(coins: state.coins + amount);
  }
 }

 // 定义全局 Provider
 final profileNotifierProvider = NotifierProvider<ProfileNotifier, Profile>(ProfileNotifier.new);
```

## 2.5 在 Notifier 中定义修改状态的方法

为了让外部页面能够安全地修改数据，我们通常在 `Notifier` 内部封装好公开的方法。

```dart
class CounterNotifier extends Notifier<int> {
  @override
  int build() {
    return 0;
  }

  // 方法1：数字加 1
  void increment() {
    state = state + 1; // 修改 state 会自动通知监听者刷新 UI
  }

  // 方法2：数字减 1
  void decrement() {
    if (state > 0) {
      state--;
    }
  }

  // 方法3：重置为 0
  void reset() {
    state = 0;
  }
}

```

## 2.6 NotifierProvider 的定义

写好了 `Notifier` 类之后，UI 还无法直接访问它。我们需要定义一个全局的 `NotifierProvider`，把它暴露给整个 App 的 Widget 树。

```dart
// 定义一个全局 Provider
// 泛型说明：
// 第一个泛型 CounterNotifier：我们刚才创建的 Notifier 类
// 第二个泛型 int：该 Notifier 管理的状态数据类型
final counterProvider = NotifierProvider<CounterNotifier, int>(() {
  return CounterNotifier();
});

// 也可以简写成构造函数的 tear-off 形式（推荐，更简洁）：
final counterProvider = NotifierProvider<CounterNotifier, int>(CounterNotifier.new);

```

## 2.7 在 Widget 中使用 ref.watch

要在页面中使用 Riverpod，需要将普通的 `StatelessWidget` 替换为 **`ConsumerWidget`**，它的 `build` 方法会多出一个 `WidgetRef ref` 参数。

**`ref.watch(provider)` 的作用**：获取状态的值，并且**持续监听**它的变化。一旦 `state` 发生改变，当前 Widget 的 `build` 方法就会自动重新执行，刷新界面。

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 继承 ConsumerWidget
class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 使用 ref.watch 监听状态。
    // 注意：这里拿到的是具体的 int 值（比如 0），而不是 CounterNotifier 实例
    final count = ref.watch(counterProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod 计数器')),
      body: Center(
        // 当 count 变化时，这里会自动重建并显示最新数字
        child: Text(
          '当前计数：$count',
          style: const TextStyle(fontSize: 32),
        ),
      ),
    );
  }
}

```

## 2.8 使用 ref.read 调用 Notifier 的方法

在按钮的 `onPressed` 等点击事件中，我们只需要触发修改逻辑，不需要监听 UI 刷新，这时应该使用 **`ref.read`**。

* **获取 Notifier 实例**：通过访问 `counterProvider.notifier`，可以拿到 `CounterNotifier` 对象本身，从而调用里面的 `increment()` 等方法。
* **黄金法则**：**在 `build` 方法里用 `ref.watch`，在点击事件/回调函数里用 `ref.read`。**

```dart
class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod 计数器')),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text('当前计数：$count', style: const TextStyle(fontSize: 32)),
            const SizedBox(height: 20),
            Row(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                ElevatedButton(
                  onPressed: () {
                    // 注意加上 .notifier 才能调用我们自己写的方法
                    ref.read(counterProvider.notifier).decrement();
                  },
                  child: const Text('- 1'),
                ),
                const SizedBox(width: 16),
                ElevatedButton(
                  onPressed: () {
                    // 调用 increment() 方法，state 改变后会触发上方 ref.watch 刷新 UI
                    ref.read(counterProvider.notifier).increment();
                  },
                  child: const Text('+ 1'),
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

```

## 2.9 使用 ref.listen 监听状态变化

有时候，状态改变时我们不想刷新页面组件，而是想执行一些**一次性动作（副作用）**，比如：弹出 `SnackBar` 提示、弹出 `Dialog` 对话框、或者跳转页面。

这时不能在 `build` 里直接写弹窗逻辑，而应该使用 `ref.listen`。

```dart
class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);

    // 使用 ref.listen 监听状态变化（写在 build 方法顶部即可，Riverpod 会自动管理生命周期）
    // previous: 变化前的旧值（可能为 null）
    // next: 变化后的新值
    ref.listen<int>(counterProvider, (previous, next) {
      if (next == 10) {
        // 当计数达到 10 时，弹出底部提示条
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('太棒了，计数已经达到 10 了！')),
        );
      }
    });

    return Scaffold(
      appBar: AppBar(title: const Text('Riverpod 计数器')),
      body: Center(
        child: Text('当前计数：$count', style: const TextStyle(fontSize: 32)),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => ref.read(counterProvider.notifier).increment(),
        child: const Icon(Icons.add),
      ),
    );
  }
}

```

## 2.10 本章小结

**`watch`、`read`、`listen` 怎么选？**

* **`ref.watch`**：用在 `build` 里，**“值变了，我要刷新界面”**。
* **`ref.read`**：用在按钮点击里，**“我只想调用一下方法，或者看一眼当前值”**。
* **`ref.listen`**：用在 `build` 里，**“值变了，我要弹窗/跳转页面”**。

# 第三章：AsyncNotifier 异步状态管理

## 3.1 AsyncNotifier 简介

在现代 App 开发中，大部分状态都来源于网络请求或本地数据库，这些操作都是**异步**的。`AsyncNotifier` 是 Riverpod（2.0 及以上版本推荐）专门用来管理**异步状态**的核心类。

你可以把它理解为之前学的 `Notifier` 的“异步增强版”：
* `Notifier` 管理的是同步数据（例如：`int`、`String`）。
* `AsyncNotifier` 管理的是被 `AsyncValue` 包裹的异步数据（例如：`AsyncValue<List<String>>`），它会自动帮你处理“加载中”、“加载成功”和“加载失败”这三种状态，省去了手动定义 `isLoading` 布尔值的麻烦。

## 3.2 创建 AsyncNotifier

创建一个 `AsyncNotifier` 需要继承 `AsyncNotifier<T>`，其中 `T` 是你最终想要获取的数据类型（**注意**：不需要写 `Future<T>`，直接写具体类型即可）。

```dart
import 'dart:async';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 假设我们要异步获取一个字符串列表（例如：待办事项列表）
// 泛型参数填 List<String>，而不是 Future<List<String>>
class TodoListNotifier extends AsyncNotifier<List<String>> {
  @override
  FutureOr<List<String>> build() async {
    // 在这里编写初始化异步数据的逻辑
    return await _fetchTodos();
  }

  // 模拟网络请求获取数据
  Future<List<String>> _fetchTodos() async {
    await Future.delayed(const Duration(seconds: 2)); // 模拟 2 秒网络延迟
    return ['学习 Flutter', '掌握 Riverpod'];
  }
}

```

## 3.3 异步 build() 方法

`build()` 方法是 `AsyncNotifier` 的核心生命周期方法，它的作用是**初始化状态**。

* **触发时机**：当 Provider 第一次被 UI 监听（`ref.watch`）或读取（`ref.read`）时自动执行。
* **返回值类型**：`FutureOr<T>`，这意味着你可以在里面使用 `async/await` 返回一个 `Future<T>`，也可以在有缓存时直接同步返回一个 `T`。
* **自动状态管理**：在 `build()` 执行期间，Riverpod 会自动将状态设为“加载中”；返回结果后自动变为“成功”；如果里面抛出异常，则自动变为“失败”。

## 3.4 AsyncNotifierProvider 的定义

定义好 `AsyncNotifier` 类后，我们需要通过 `AsyncNotifierProvider` 将它暴露给 UI 层使用。

```dart
// 语法：AsyncNotifierProvider<Notifier类, 最终数据类型>(构造函数)
final todoListProvider = AsyncNotifierProvider<TodoListNotifier, List<String>>(
  TodoListNotifier.new, // 等同于 () => TodoListNotifier()
);

```

## 3.5 AsyncValue 的基本概念

当你通过 `ref.watch(todoListProvider)` 监听一个异步 Provider 时，你拿到的并不是直接的 `List<String>`，而是一个 `AsyncValue<List<String>>` 对象。

`AsyncValue` 是 Riverpod 用来安全封装异步操作结果的容器。它强迫开发者在写 UI 时考虑加载中和出错的情况，从而避免空指针异常（Null Pointer Exception）或页面白屏。

## 3.6 AsyncValue 的三种状态

`AsyncValue` 本质上是一个密封类（Sealed Class），它在任意时刻必然处于以下三种状态之一：

### 3.6.1 AsyncLoading

表示异步操作正在进行中（例如正在请求网络）。此时通常还没有拿到最新数据，UI 上一般显示转圈动画（`CircularProgressIndicator`）或骨架屏。

### 3.6.2 AsyncData

表示异步操作已成功完成，并且携带了有效的数据（通过 `.value` 属性可以拿到具体数据）。此时 UI 正常渲染数据列表或页面内容。

### 3.6.3 AsyncError

表示异步操作执行失败（例如断网、服务器 500 报错）。它携带了具体的错误信息（`error`）和堆栈跟踪（`stackTrace`），UI 上通常展示错误提示和“重试”按钮。

## 3.7 使用 when() 处理异步状态

在 UI 组件中，最优雅、最推荐处理 `AsyncValue` 的方式是使用 `.when()` 方法。它强制要求你处理完三种状态，防止遗漏：

```dart
import 'package:material_ui/material_ui.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class TodoPage extends ConsumerWidget {
  const TodoPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 监听异步状态，返回值为 AsyncValue<List<String>>
    final asyncTodos = ref.watch(todoListProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('待办事项')),
      body: asyncTodos.when(
        // 1. 加载成功时的 UI
        data: (todos) {
          return ListView.builder(
            itemCount: todos.length,
            itemBuilder: (context, index) => ListTile(title: Text(todos[index])),
          );
        },
        // 2. 加载失败时的 UI
        error: (err, stack) => Center(
          child: Text('加载失败：$err'),
        ),
        // 3. 加载中时的 UI
        loading: () => const Center(
          child: CircularProgressIndicator(),
        ),
      ),
    );
  }
}

```

## 3.8 使用 isLoading、hasError、value 等属性

除了 `when()`，`AsyncValue` 还内置了一些便捷的布尔属性和取值属性，适合在局部组件或逻辑判断中使用：

* `asyncValue.isLoading`：是否正在加载中（返回 `bool`）。
* `asyncValue.hasError`：是否发生了错误（返回 `bool`）。
* `asyncValue.hasValue`：是否已经包含有效数据（返回 `bool`）。
* `asyncValue.value`：安全获取数据。如果有数据则返回 `T`，如果还在加载或出错则 **返回 `null`**（不会崩溃）。
* `asyncValue.requireValue`：强制获取数据。如果有数据则返回 `T`，如果没有数据则**直接抛出异常**（仅在你 100% 确定此时一定有数据时使用）。

```dart
// 示例：在按钮中判断是否正在加载，防止重复点击
ElevatedButton(
  onPressed: asyncTodos.isLoading ? null : () => doSomething(),
  child: Text(asyncTodos.isLoading ? '加载中...' : '刷新数据'),
)

```

## 3.9 手动修改 AsyncValue 状态

在 `AsyncNotifier` 内部，自带了一个名为 `state` 的属性（类型为 `AsyncValue<T>`）。你可以通过给 `state` 重新赋值来手动控制当前状态，触发 UI 刷新：

```dart
// 1. 手动设为加载中
state = const AsyncLoading();
// 或者使用工厂构造（效果完全相同）：
state = const AsyncValue.loading();

// 2. 手动设为成功并传入新数据
state = AsyncData(['新数据1', '新数据2']);
// 或者：
state = AsyncValue.data(['新数据1', '新数据2']);

// 3. 手动设为失败并传入错误和堆栈信息
state = AsyncError('网络连接超时', StackTrace.current);
// 或者：
state = AsyncValue.error('网络连接超时', StackTrace.current);

```

## 3.10 在 AsyncNotifier 中定义异步方法

实际业务中，我们不仅需要初始化加载数据，还需要执行“添加数据”、“删除数据”等后续异步操作。这些方法直接写在 `AsyncNotifier` 类内部即可。

```dart
class TodoListNotifier extends AsyncNotifier<List<String>> {
  @override
  FutureOr<List<String>> build() async {
    return ['学习 Flutter', '掌握 Riverpod'];
  }

  // 定义一个异步方法：添加待办事项
  Future<void> addTodo(String newTodo) async {
    // 1. 先将状态设为加载中，让 UI 显示转圈
    state = const AsyncValue.loading();

    // 2. 模拟向服务器发送 POST 请求
    await Future.delayed(const Duration(seconds: 1));

    // 3. 获取当前旧数据（如果为 null 则默认为空列表）
    final previousTodos = state.value ?? [];

    // 4. 更新为包含新数据的 AsyncData 状态（触发 UI 刷新）
    state = AsyncValue.data([...previousTodos, newTodo]);
  }
}

```

在 UI 中调用该方法：`ref.read(todoListProvider.notifier).addTodo('写代码');`

## 3.11 同步方法与异步方法的区别

在 `AsyncNotifier` 中，你可以同时定义同步方法和异步方法，它们的核心区别在于**是否需要等待外部耗时操作**：

| 维度 | 同步方法 | 异步方法 |
| --- | --- | --- |
| **常见场景** | 本地内存数据过滤、排序、清空列表等瞬间完成的操作。 | 网络请求（增删改查）、读写本地数据库、文件 IO。 |
| **方法签名** | `void clearLocalTodos()`（无 `async`） | `Future<void> fetchRemoteTodos() async` |
| **状态变化** | 通常直接赋值 `state = AsyncData([])`，不经过 `AsyncLoading`。 | 通常先设为 `AsyncLoading()`，等待结果后再设为 `AsyncData` 或 `AsyncError`。 |

## 3.12 异步请求中的异常处理

在执行后续的异步方法（如 `addTodo`）时，如果网络请求报错，必须捕获异常并将状态更新为 `AsyncError`，否则报错会导致程序未捕获异常崩溃，或者页面永远卡在转圈状态。

Riverpod 提供了一个极其好用的语法糖：**`AsyncValue.guard()`**。它相当于一个自动化的 `try-catch`，会自动帮你捕获错误并封装成 `AsyncError`，成功则封装成 `AsyncData`。

```dart
class TodoListNotifier extends AsyncNotifier<List<String>> {
  @override
  FutureOr<List<String>> build() async {
    return ['学习 Flutter'];
  }

  Future<void> addTodoSafely(String newTodo) async {
    // 1. 先读取当前已有的数据（如果在加载或出错状态，可能为 null，所以用 ?? 兜底）
    final currentList = state.value ?? [];

    // 2. 开始请求，切换为加载中状态
    state = const AsyncValue.loading();

    // 3. 使用 AsyncValue.guard 自动捕获异常
    // 如果代码块顺利执行，state 自动变成 AsyncData(返回值)
    // 如果代码块抛出异常，state 自动变成 AsyncError(异常对象, 堆栈信息)
    state = await AsyncValue.guard(() async {
      await Future.delayed(const Duration(seconds: 1));

      // 模拟随机网络报错
      if (newTodo.isEmpty) {
        throw Exception('待办内容不能为空！');
      }

      return [...currentList, newTodo];
    });
  }
}

```

**小白提示**：
- `build()` 方法内部自带异常捕获机制，不需要套用 `AsyncValue.guard`；但在你自己写的其他异步方法（如上方的 `addTodoSafely`）中，强烈建议配合 `AsyncValue.guard` 使用。
- **关于 `state.value`**：`state` 是 `AsyncValue<T>`，不能直接写 `state.value = ...` 来修改状态（必须给 `state` 整体赋值）；但读取当前已有数据时，常用 `state.value`（类型为 `T?`，可能为 `null`）。另外，如果先执行了 `state = const AsyncValue.loading()`，此时 `state.value` 可能会变成 `null`，所以建议在设为 `loading()` **之前**先用 `final currentList = state.value ?? [];` 把旧数据存下来，避免拼装新列表时丢失原有数据。

## 3.13 本章小结

本章围绕 `AsyncNotifier` 与 `AsyncValue` 梳理了异步状态的初始化、展示、修改与异常兜底。下面把本章出现的状态构造、便捷方法与常用“语法糖”汇总如下（便于小白快速对照查阅）：

| 名称 / 写法 | 定位与作用 | 典型代码示例 |
| :--- | :--- | :--- |
| `AsyncValue.guard(() async { ... })` | **语法糖（自动 `try-catch`）**：在自定义异步方法中自动捕获异常，成功转 `AsyncData(值)`，报错转 `AsyncError(错误, 堆栈)`。 | `state = await AsyncValue.guard(() async { return await api.fetchData(); });` |
| `asyncValue.when(data: ..., error: ..., loading: ...)` | **语法糖（三态分发）**：把成功、失败、加载中三种状态写在一个表达式里，强制处理全部分支，避免手写多层 `if/else` 漏判。 | `asyncTodos.when(data: (d) => ..., error: (e, s) => ..., loading: () => ...);` |
| `AsyncLoading()` / `AsyncData(...)` / `AsyncError(...)` | **三种具体状态构造**：直接实例化对应的状态子类，用于手动给 `state` 赋值切换状态（与 `AsyncValue.loading()` / `.data()` / `.error()` 效果一致）。 | `state = const AsyncLoading();`<br>`state = AsyncData(['新数据']);`<br>`state = AsyncError(err, stack);` |
| `AsyncValue.loading()` / `.data(...)` / `.error(...)` | **工厂构造方法**：`AsyncValue` 提供的命名工厂构造，语义清晰，适合在 `AsyncNotifier` 内部手动更新 `state`。 | `state = const AsyncValue.loading();`<br>`state = AsyncValue.data(['新项目']);` |
| `asyncValue.value ?? 默认值` / `requireValue` | **便捷取值**：`value` 在无数据时返回 `null`，配合 `??` 方便做空值兜底；确认一定有数据时可用 `requireValue` 直接取非空值。 | `final currentList = state.value ?? [];` |
| `isLoading` / `hasError` / `hasValue` | **状态属性糖**：快速判断加载中、出错、是否有值，或“已有旧数据时正在重新请求。 | `ElevatedButton(onPressed: asyncTodos.isLoading ? null : ..., child: ...)` |

# 第四章：Notifier 与 AsyncNotifier 的进阶用法

在掌握了基础的状态定义后，本章将带你深入 Riverpod 最核心的交互机制。`ref` 是 Riverpod 的灵魂，通过它，各个 Provider 和 UI 组件才能实现高效、解耦的通信与生命周期管理。

## 4.1 ref.watch 监听其他 Provider

在一个 `Notifier` 或 `AsyncNotifier` 内部，我们也可以通过 `ref.watch` 依赖其他 Provider。**当被依赖的 Provider 发生变化时，当前 Notifier 会自动重新执行 `build` 方法计算新状态。**

> **注意**：在 Notifier 内部使用 `ref.watch` 时，请务必写在 `build()` 方法中，不要写在自定义的操作方法里。

```dart
// 1. 搜索关键词 Provider
final searchKeywordProvider = StateProvider<String>((ref) => '');

// 2. 商品列表 AsyncNotifier（依赖搜索关键词）
@riverpod // 或手动继承 AsyncNotifier
class ProductList extends AsyncNotifier<List<String>> {
  @override
  Future<List<String>> build() async {
    // 监听搜索关键词！只要关键词一变，build() 就会自动重新执行，重新发起请求
    final keyword = ref.watch(searchKeywordProvider);
    
    return await api.searchProducts(keyword);
  }
}

```

## 4.2 ref.read 读取其他 Provider

如果在 Notifier 的**某个具体方法**中（如提交表单、保存数据），需要获取另一个 Provider 的当前值，或者调用另一个 Notifier 的方法，应该使用 `ref.read`。

```dart
class CartNotifier extends Notifier<List<String>> {
  @override
  List<String> build() => [];

  Future<void> checkout() async {
    // 结账瞬间，读取当前登录的用户信息（不需要监听用户变化）
    final user = ref.read(userProvider);
    if (user == null) return;

    await api.submitOrder(userId: user.id, items: state);
    
    // 结账成功后，清空当前购物车状态
    state = [];
  }
}

```

## 4.3 select 局部监听

如果一个状态对象包含多个字段（例如 `User` 包含 `name` 和 `age`），而某个文本组件只关心 `name`。默认使用 `ref.watch(userProvider)` 时，哪怕只有 `age` 变了，这个组件也会跟着无效重绘。

使用 `.select()` 可以实现**精准局部监听**，只有目标字段真正变化时才刷新 UI。

### 4.3.1 触发重建机制

在 `ref.watch(provider.select((state) => 返回值))` 中，Riverpod 只关心**箭头函数 `=>` 后面返回出来的这个值**。

当源状态变化时，Riverpod 会重新运行 `=>` 后的表达式拿到 **“新返回值”**，并用 `==` 和上一次保存的 **“旧返回值”** 对比：

* **新返回值 == 旧返回值**：说明你关心的这部分没变，**不触发**当前组件/Provider 重建。
* **新返回值 != 旧返回值**：说明你关心的这部分变了，更新缓存的旧值并**触发**重建。

```dart
// 箭头函数 => 后面返回什么，Riverpod 就拿什么和上一次的返回值做 == 对比
ref.watch(userProvider.select((user) => user.name));
//                                      ^^^^^^^^^ 只看这里的返回值是否变化

```

> **新手避坑提示**：箭头函数 `=>` 后面返回的值尽量是基础类型、布尔值、枚举或不可变对象（如 Dart 3 Record）；如果每次返回一个新创建的 `List`、`Map` 或未重写 `==` 的自定义对象，即使内容一样，`==` 也可能判为 `false`，导致每次都触发刷新。

### 4.3.2 示例代码

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 1. 定义不可变状态模型（提供 copyWith 方便更新单个字段）
class User {
  final String name;
  final int age;

  const User({required this.name, required this.age});

  User copyWith({String? name, int? age}) {
    return User(
      name: name ?? this.name,
      age: age ?? this.age,
    );
  }
}

// 2. 定义 Notifier 管理 User 状态
class UserNotifier extends Notifier<User> {
  @override
  User build() {
    return const User(name: '张三', age: 20);
  }

  void updateName(String newName) {
    state = state.copyWith(name: newName);
  }

  void growUp() {
    state = state.copyWith(age: state.age + 1);
  }
}

final userProvider = NotifierProvider<UserNotifier, User>(UserNotifier.new);

// 3. 只监听 name 的组件
class UserNameWidget extends ConsumerWidget {
  const UserNameWidget({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 只有当 user.name 发生变化时，当前 Widget 才会重建！
    // 只改 age 时，这里不会触发重绘
    final userName = ref.watch(userProvider.select((user) => user.name));

    return Text('用户名：$userName');
  }
}

// 4. 演示页面：分别修改 age 和 name，观察 UserNameWidget 是否重建
class UserProfileDemo extends ConsumerWidget {
  const UserProfileDemo({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final age = ref.watch(userProvider.select((user) => user.age));
    final notifier = ref.read(userProvider.notifier);

    return Scaffold(
      appBar: AppBar(title: const Text('select 局部监听示例')),
      body: Column(
        mainAxisAlignment: MainAxisAlignment.center,
        children: [
          const UserNameWidget(),
          Text('年龄：$age'),
          const SizedBox(height: 16),
          ElevatedButton(
            onPressed: notifier.growUp,
            child: const Text('年龄 +1（仅刷新年龄，UserNameWidget 不重建）'),
          ),
          const SizedBox(height: 8),
          ElevatedButton(
            onPressed: () => notifier.updateName('李四'),
            child: const Text('修改姓名为“李四”（UserNameWidget 重建）'),
          ),
        ],
      ),
    );
  }
}
```

## 4.4 进阶技巧：用 Record + `.select()` 同时监听多个字段

### 4.4.1 什么是 Record？

Record 是 Dart 3 引入的轻量语法，你可以把它理解为 **“不用专门建 `class`，就能用 `(...)` 临时打包多个值的轻量盒子”**（类似 Python 元组，但还支持给字段起名字）。

以前如果一个函数想同时返回“姓名”和“年龄”，往往要先定义一个类，或者拼成 `Map` / `List`（类型容易丢）。现在可以直接写成 Record：

```dart
// 1. 位置字段 Record：按顺序打包，通过 $1、$2 取值
(String, int) personPositional = ('张三', 20);
print(personPositional.$1); // 输出：张三
print(personPositional.$2); // 输出：20

// 2. 具名字段 Record：带字段名，可读性更高（多字段时推荐）
({String name, int age}) personNamed = (name: '张三', age: 20);
print(personNamed.name); // 输出：张三
print(personNamed.age);  // 输出：20

```

> **新手小贴士**：Record 默认按内部各字段的值做相等性判断（`==`）——只要每个字段都相等，两个 Record 就相等，因此很适合配合 `.select()` 判断状态是否真的变了。

### 4.4.2 结合 `.select()` 同时监听多个字段

当状态对象字段很多，而你只想关心其中 **2～3 个关键字段**（比如登录状态、是否加载中、是否出错），又不想为此专门写一个新类时，可以在 `.select()` 里直接返回一个具名 Record：

```dart
final routerProvider = Provider<GoRouter>((ref) {
  // 用具名 Record 打包关心其中的 3 个字段
  // 只有这 3 个字段中至少有一个变化时，authGuardState 才会变，GoRouter 才会重建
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
    // 这里可以根据 authGuardState.isLoading / authGuardState.isAuthenticated 处理跳转拦截
    ...
  );
});

```

> **避坑提示**：虽然 Record 自己支持按字段值比较，但如果里面放入未重写 `==` 的可变对象（如 `List`、`Map`），仍可能导致比较结果不符合预期。建议只放基础类型、布尔值、枚举或不可变对象。