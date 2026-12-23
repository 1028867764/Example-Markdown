# 第零章：先搞懂状态管理与 Riverpod 的世界观

刚学 Flutter 时，很多初学者会觉得“状态管理”是个听起来很玄的词。其实它解决的只有一个很现实的问题：**数据放在哪、改了之后谁该跟着变、以及页面关掉后数据会不会丢**。这一章不急着啃复杂架构，先用最直观的痛点和比喻把 Riverpod 的世界观立住。

---

## 0.1 为什么学到后面总觉得“传参传疯了”（`setState` 与层层传参的痛点）

在单页小 Demo 里，`setState` 很好用：点一下按钮，改个数字，当前页面立刻重绘。但项目一旦长出多层页面，问题就会冒出来：

*  Prop Drilling（层层传参）：最外层拿到的用户信息或主题开关，中间隔了 `壳组件 -> 列表 -> 卡片 -> 按钮`，每一层都得被迫写一遍构造函数参数，哪怕它们根本不用。
* **跨分支同步难**：顶部头像栏和底部个人中心都要显示“未读消息数”，用 `setState` 往往得把状态硬塞进共同祖先，导致整棵子树跟着刷。
* **页面销毁就丢状态**：用户切走再回来，原本写在 `State` 里的临时状态可能被重置，或者异步请求回来时页面已经不在了。

一句话总结：`setState` 擅长**管好自己这一块小地盘**；一旦变成**多人共享、跨层级联动、带生命周期的业务状态**，就需要单独的状态容器。

---

## 0.2 用生活比喻认清 3 个词：`Provider`、柜台（`ProviderScope`）、遥控器（`ref`）

别一上来就记 API 签名，先记住这三个角色：

| 概念 | 生活比喻 | 职责 |
| --- | --- | --- |
| **`Provider`** | **存货柜 / 配方卡** | 声明“这里有一份数据或服务”以及怎么算出来，本身不替你到处塞进页面。 |
| **`ProviderScope`** | **整家店的柜台总机** | 挂在 App 最外层，真正保管所有 `Provider` 的实例、缓存和销毁时机。 |
| **`ref`** | **取货单 / 遥控器** | 组件或别的 `Provider` 用来向柜台要数据、订阅变化、或者发动作指令的句柄。 |

你可以把它们连成一句话：**柜台（`ProviderScope`）摆好后，货架上的盒子（`Provider`）才有地方放；页面拿着遥控器（`ref`）去按，就能看到变化。**

---

## 0.3 装包与最小可运行示例：计数器如何脱离页面存活

### 1. 添加依赖

在 `pubspec.yaml` 中引入 `flutter_riverpod`（若项目已做组件库拆分，可按实际 UI 包导入，下面示例以标准 Material 写法演示核心结构）：

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.6.1

```

### 2. 最小可运行示例：点进详情页再回来，数字还在

下面这个例子里，计数器的状态不再写在 `CounterPage` 的 `State` 里，而是交给 `NotifierProvider` 托管。即便你跳去 `DetailPage` 再返回，数值依然保留：

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 1. 声明一个会变的计数器状态（盒子/配方）
class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0;

  void increment() => state++;
}

final counterProvider = NotifierProvider<CounterNotifier, int>(
  CounterNotifier.new,
);

void main() {
  runApp(
    // 2. 在最外层挂上柜台（ProviderScope）
    const ProviderScope(
      child: MaterialApp(home: CounterPage()),
    ),
  );
}

class CounterPage extends ConsumerWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 3. 用遥控器订阅数字变化
    final count = ref.watch(counterProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Riverpod 计数器'),
        actions: [
          TextButton(
            onPressed: () {
              Navigator.of(context).push(
                MaterialPageRoute(builder: (_) => const DetailPage()),
              );
            },
            child: const Text('去详情页'),
          ),
        ],
      ),
      body: Center(
        child: Text('当前计数：$count', style: const TextStyle(fontSize: 28)),
      ),
      floatingActionButton: FloatingActionButton(
        // 一次性动作：通过 .notifier 调方法，不订阅变化
        onPressed: () => ref.read(counterProvider.notifier).increment(),
        child: const Icon(Icons.add),
      ),
    );
  }
}

class DetailPage extends ConsumerWidget {
  const DetailPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    return Scaffold(
      appBar: AppBar(title: const Text('详情页')),
      body: Center(child: Text('共享到的计数：$count')),
    );
  }
}

```

### 3. 顺手看懂两个小细节

* **为什么 `CounterPage` 继承的是 `ConsumerWidget` 而不是 `StatelessWidget`？** 因为它需要 `build(BuildContext context, WidgetRef ref)` 里的 `ref` 来连上柜台。
* **为什么加号按钮用 `ref.read(counterProvider.notifier).increment()`？** 按钮点击只需要“发指令”，不需要让 `onPressed` 回调本身去监听状态变化。

---

**本章小结**：先搞定“不层层传参”的动机，再用 `ProviderScope`、`Provider`、`ref` 三个词建立心智模型，最后用计数器验证状态可以脱离单个页面存活；下一章正式拆最基础的只读盒子 `Provider` 与依赖组合。

# 第一章：最基础的盒子——`Provider` 与依赖注入

第零章里你已经看到了 `ProviderScope` 和 `NotifierProvider`。这一章先退一步，把最简单、最常用也最容易被忽略的盒子——**`Provider`** 讲透。它不负责存“会随按钮点击跳变的 UI 状态”，而是专门放**只读配置、工具类、数据仓库（Repository）**，以及把它们拼装起来的依赖关系。

---

## 1.1 什么是只读数据与工具箱（配置、格式化器、Repository）

在 Flutter 项目里，并不是所有东西都该做成 `State` 或 `Notifier`。像下面这些对象，更适合放进 `Provider`：

* **配置项**：接口域名、超时时间、功能开关。
* **工具箱**：日期/金额格式化器、校验器。
* **数据仓库（Repository）**：封装“从哪取数据”（本地缓存、内存列表、网络客户端），让页面不用关心底层细节。

### 核心要点

* **默认缓存、按需创建**：`Provider` 里的回调通常在第一次被读取时执行一次，之后结果会被缓存下来，避免每次 `build` 都 `new` 一堆工具对象。
* **职责清晰**：页面只管要数据或调方法，不自己拼装底层服务。

### 代码示例

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 1. 只读配置
class AppConfig {
  const AppConfig({
    required this.currencySymbol,
    required this.timeoutSeconds,
  });

  final String currencySymbol;
  final int timeoutSeconds;
}

final appConfigProvider = Provider<AppConfig>((ref) {
  return const AppConfig(currencySymbol: '¥', timeoutSeconds: 10);
});

// 2. 工具箱：金额格式化器
class PriceFormatter {
  const PriceFormatter(this.symbol);

  final String symbol;

  String format(double amount) => '$symbol${amount.toStringAsFixed(2)}';
}

// 3. 数据仓库接口（面向抽象，方便后面替换）
abstract class GoodsRepository {
  List<String> fetchHotGoods();
}

class MemoryGoodsRepository implements GoodsRepository {
  @override
  List<String> fetchHotGoods() => ['无线耳机', '机械键盘', '桌面支架'];
}

final goodsRepositoryProvider = Provider<GoodsRepository>((ref) {
  return MemoryGoodsRepository();
});

```

---

## 1.2 盒子之间怎么互相借东西（`ref.watch` 组合依赖）

现实开发里，工具和仓库很少孤立存在。比如 `priceFormatterProvider` 需要读取 `appConfigProvider` 里的货币符号；`checkoutServiceProvider` 既要拿 `goodsRepositoryProvider`，又要拿 `priceFormatterProvider`。

在 Riverpod 里，一个 `Provider` 内部可以直接用 **`ref.watch(...)`** 借用另一个 `Provider`。

### 核心要点

* **声明式依赖**：你不需要手动传构造函数参数，只要在回调里 `ref.watch(其他Provider)`，依赖关系就自动建立好了。
* **自动联动**：如果上游 `Provider` 因为配置变化或测试覆盖而重建，依赖它的下游 `Provider` 也会跟着重新生成。
* **单向不绕圈**：A 借 B，B 借 C 可以；千万别让 A 借 B、B 又反过来借 A 形成循环依赖。

### 代码示例

```dart
// 借用 appConfigProvider 生成格式化器
final priceFormatterProvider = Provider<PriceFormatter>((ref) {
  final config = ref.watch(appConfigProvider);
  return PriceFormatter(config.currencySymbol);
});

class CheckoutSummary {
  const CheckoutSummary({
    required this.items,
    required this.totalText,
  });

  final List<String> items;
  final String totalText;
}

// 组合多个 Provider，产出业务视图所需的摘要对象
final checkoutSummaryProvider = Provider<CheckoutSummary>((ref) {
  final repo = ref.watch(goodsRepositoryProvider);
  final formatter = ref.watch(priceFormatterProvider);

  final items = repo.fetchHotGoods();
  final totalText = formatter.format(items.length * 99.0);

  return CheckoutSummary(items: items, totalText: totalText);
});

```

---

## 1.3 怎么替换掉真实实现（为测试和换环境留口子）

把服务放进 `Provider` 之后，最大的好处之一就是**换环境或写测试时不用改页面代码**。比如：

* **切换环境**：测试服和正式服的 `AppConfig` 不同；
* **写测试**：不想连真实接口或真实存储，就可以造一个 `FakeGoodsRepository`塞进去。

做法是在 `ProviderScope` 的 `overrides` 里覆盖目标 `Provider`。

### 核心要点

* **优先覆盖边界层**：像 `goodsRepositoryProvider`、`appConfigProvider` 这种边界盒子最适合被覆盖。
* **作用域隔离**：不同 `ProviderScope` 的 `overrides` 互不影响，测试完天然干净。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class FakeGoodsRepository implements GoodsRepository {
  @override
  List<String> fetchHotGoods() => ['测试商品 A', '测试商品 B'];
}

void main() {
  // 模拟测试/预览环境：替换配置与仓库，但不改任何页面代码
  runApp(
    ProviderScope(
      overrides: [
        appConfigProvider.overrideWithValue(
          const AppConfig(currencySymbol: '\$', timeoutSeconds: 3),
        ),
        goodsRepositoryProvider.overrideWithValue(FakeGoodsRepository()),
      ],
      child: const MaterialApp(home: CheckoutPage()),
    ),
  );
}

class CheckoutPage extends ConsumerWidget {
  const CheckoutPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final summary = ref.watch(checkoutSummaryProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('结算预览')),
      body: ListView(
        padding: const EdgeInsets.all(16),
        children: [
          ...summary.items.map((name) => ListTile(title: Text(name))),
          const Divider(),
          Text('合计：${summary.totalText}', style: const TextStyle(fontSize: 18)),
        ],
      ),
    );
  }
}

```

---

**本章小结**：`Provider` 用来装只读配置、工具类和仓库；盒子之间用 `ref.watch` 组合依赖；换环境或测页面时靠 `ProviderScope.overrides` 替换边界实现。下一章开始让状态“动”起来，学习 `Notifier`。

# 第二章：会变的普通状态——`Notifier`

第一章讲的是只读的盒子（`Provider`），适合放配置、格式化器和仓库。到了这一章，我们要处理**会随用户操作变化、但不需要等网络请求**的普通状态——比如计数器、筛选条件、购物车数量、夜间模式开关。在 Riverpod 里，这类状态最适合交给 **`Notifier` + `NotifierProvider`**。

---

## 2.1 从计数器学会“状态 + 动作”分离

新手用 `setState` 时，经常把“数据怎么变”散落在各个按钮的 `onPressed` 里：有的地方 `count++`，有的地方 `count = count + 2`，改着改着就不知道哪儿把状态搞错了。

`Notifier` 的思路是把**状态**和**修改状态的动作**收进同一个类里：

* `build()` 负责给出**初始状态**。
* 类里的业务方法（如 `increment()`、`reset()`）负责**规定怎么改状态**。
* 页面只管调用方法，不直接乱改底层数据。

### 代码示例

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0;

  void increment() => state = state + 1;

  void add(int step) => state = state + step;

  void reset() => state = 0;
}

final counterProvider = NotifierProvider<CounterNotifier, int>(
  CounterNotifier.new,
);

```

---

## 2.2 为什么改状态要整份替换，而不是偷偷改内部字段

当状态不是单个 `int`，而是一个**列表或对象**（比如购物车商品列表 `List<CartItem>`）时，千万别直接 `state.items.add(item)` 再指望界面自动刷新。

原因很直接：

1. **引用没变，监听可能漏刷**：很多状态对比或去重逻辑会看引用是否变化；原地改内部字段容易出现“数据变了但 UI 没更新”的诡异 bug。
2. **回溯与排查困难**：谁在什么时候改了哪一项，很难追踪。

更稳妥的做法是**不可变更新（整份替换）**：用展开运算符 `[...state, item]` 或 `copyWith(...)` 生成一份新状态再赋给 `state`。

### 核心要点

* **增删改查都生成新副本**：列表用 `[...]`、`.where(...)`、`.map(...)`；对象用 `copyWith`。
* **动作边界集中**：校验库存、去重合并都写在 `Notifier` 方法里，页面保持克制。

### 代码示例

```dart
class CartItem {
  const CartItem({required this.id, required this.name, required this.count});

  final String id;
  final String name;
  final int count;

  CartItem copyWith({int? count}) {
    return CartItem(
      id: id,
      name: name,
      count: count ?? this.count,
    );
  }
}

class CartNotifier extends Notifier<List<CartItem>> {
  @override
  List<CartItem> build() => const [];

  void addItem(String id, String name) {
    final index = state.indexWhere((item) => item.id == id);
    if (index == -1) {
      // 整份替换：生成新列表，不原地 state.add()
      state = [...state, CartItem(id: id, name: name, count: 1)];
      return;
    }

    state = [
      for (int i = 0; i < state.length; i++)
        if (i == index)
          state[i].copyWith(count: state[i].count + 1)
        else
          state[i],
    ];
  }

  void removeItem(String id) {
    state = state.where((item) => item.id != id).toList();
  }
}

final cartProvider = NotifierProvider<CartNotifier, List<CartItem>>(
  CartNotifier.new,
);

```

---

## 2.3 `ref.watch`、`ref.read`、`ref.listen`：什么时候用哪一个

这是零基础阶段最容易混的三个方法，先记一张对照表：

| 方法 | 作用 | 常见位置 | 会不会让 `build` 重建 |
| --- | --- | --- | --- |
| **`ref.watch`** | 订阅状态，变化时自动刷新 | `build()`、其他 `Provider` 内部 | **会** |
| **`ref.read`** | 一次性读取当前值或拿 `.notifier` 调方法 | 按钮点击、提交表单、回调里 | **不会** |
| **`ref.listen`** | 监听变化并执行一次性副作用 | `build()` 内（跳页、弹窗、`SnackBar`） | **不会** |

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class CartDemoPage extends ConsumerWidget {
  const CartDemoPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 1. 订阅变化：购物车数量变了就重绘当前页面
    final items = ref.watch(cartProvider);
    final totalCount = items.fold<int>(0, (sum, item) => sum + item.count);

    // 2. 一次性副作用：仅在总数从 0 变成 >0 时弹一次提示，不写在 build 返回值里
    ref.listen<List<CartItem>>(cartProvider, (previous, next) {
      final prevCount =
          previous?.fold<int>(0, (sum, item) => sum + item.count) ?? 0;
      final nextCount = next.fold<int>(0, (sum, item) => sum + item.count);
      if (prevCount == 0 && nextCount > 0) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('已加入第一件商品')),
        );
      }
    });

    return Scaffold(
      appBar: AppBar(title: Text('购物车（$totalCount）')),
      body: ListView(
        children: [
          for (final item in items)
            ListTile(
              title: Text(item.name),
              trailing: Text('x${item.count}'),
              onTap: () => ref.read(cartProvider.notifier).removeItem(item.id),
            ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        // 3. 一次性动作：只发指令，不订阅变化
        onPressed: () =>
            ref.read(cartProvider.notifier).addItem('p1', '无线耳机'),
        child: const Icon(Icons.add_shopping_cart),
      ),
    );
  }
}

```

---

**本章小结**：`Notifier` 把“状态 + 动作”收进同一处；改列表或对象时坚持整份替换避免漏刷；页面里按分工选 `watch`（渲染）、`read`（动作）、`listen`（一次性副作用）。下一章看页面层如何更细粒度地接上 Riverpod。

# 第三章：页面怎么接上 Riverpod

前两章我们把“只读盒子（`Provider`）”和“会变的普通状态（`Notifier`）”搭好了；到了第三章，重点看**页面这一层怎么接上它们**。对初学者来说，最容易踩的坑有两个：一是把所有页面都写成同一种写法，二是把重绘范围或一次性动作放错位置，导致页面卡顿、重复跳转甚至报错。

---

## 3.1 `ConsumerWidget`：最常用的只读/交互页面

如果你的页面主要是**看状态、点按钮调动作**，而且自己不需要维护输入框控制器、动画控制器或生命周期标志位，优先用 **`ConsumerWidget`**。

### 核心要点

* **签名变化**：把 `StatelessWidget` 换成 `ConsumerWidget`，`build` 方法会多出一个 `WidgetRef ref` 参数。
* **职责轻巧**：页面只负责订阅显示和触发动作，业务规则依然留在 `Notifier` 或 `Provider` 里。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final greetingProvider = Provider<String>((ref) => '欢迎回到 Riverpod 课堂');

class GreetingPage extends ConsumerWidget {
  const GreetingPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final greeting = ref.watch(greetingProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('3.1 ConsumerWidget')),
      body: Center(
        child: Text(greeting, style: const TextStyle(fontSize: 22)),
      ),
    );
  }
}

```

---

## 3.2 `ConsumerStatefulWidget`：什么时候需要带本地控制器或守卫

当页面**必须拥有自己的本地状态或生命周期清理**时，就选 **`ConsumerStatefulWidget` + `ConsumerState`**。常见场景包括：

* **`TextEditingController` / `ScrollController`**：需要在 `dispose()` 里释放；
* **一次性守卫标志**：比如防止重复提交、防止首帧重复跳转的布尔开关；
* **帧级或组件级生命周期钩子**：需要在特定时机做一次本地检查。

### 核心要点

* **不用再写 `widget.xxx` 拿 `ref`**：`ConsumerState` 自带 `ref` 属性，在 `build()` 和实例方法里都能直接用。
* **本地状态 vs 全局状态**：输入框里的临时打字内容可以放本地 `State`；跨页面共享的列表、登录态、主题则放 Riverpod。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final noteListProvider = NotifierProvider<NoteListNotifier, List<String>>(
  NoteListNotifier.new,
);

class NoteListNotifier extends Notifier<List<String>> {
  @override
  List<String> build() => const [];

  void addNote(String text) {
    state = [...state, text];
  }
}

class NoteEditorPage extends ConsumerStatefulWidget {
  const NoteEditorPage({super.key});

  @override
  ConsumerState<NoteEditorPage> createState() => _NoteEditorPageState();
}

class _NoteEditorPageState extends ConsumerState<NoteEditorPage> {
  final _controller = TextEditingController();
  bool _submitting = false;

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  void _handleSubmit() {
    final text = _controller.text.trim();
    if (text.isEmpty || _submitting) return;

    setState(() => _submitting = true);
    ref.read(noteListProvider.notifier).addNote(text);
    _controller.clear();
    setState(() => _submitting = false);
  }

  @override
  Widget build(BuildContext context) {
    final notes = ref.watch(noteListProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('3.2 便签输入')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: Row(
              children: [
                Expanded(
                  child: TextField(
                    controller: _controller,
                    decoration: const InputDecoration(hintText: '输入一条便签'),
                  ),
                ),
                const SizedBox(width: 8),
                FilledButton(
                  onPressed: _submitting ? null : _handleSubmit,
                  child: const Text('保存'),
                ),
              ],
            ),
          ),
          Expanded(
            child: ListView.builder(
              itemCount: notes.length,
              itemBuilder: (_, i) => ListTile(title: Text(notes[i])),
            ),
          ),
        ],
      ),
    );
  }
}

```

---

## 3.3 `Consumer` 局部包裹：只让一小块文字重绘，别拖累整页

如果一个页面里既有很重的列表/图片/表单，又有一角需要频繁跳动（比如角标数字、实时状态提示），在整页 `build()` 一上来就 `ref.watch(...)` 会让整页跟着重建。

这时可以用 **`Consumer` 组件**把订阅范围缩到最小：只包住真正依赖那个 Provider 的一小块子树。

### 核心要点

* **缩小订阅半径**：把 `ref.watch` 放进 `Consumer` 的 `builder` 里，外部组件不会因为这块数字变化而重绘。
* **配合 `child` 参数**：如果 `Consumer` 内部还有一块不会变的静态子树，可以传进 `child`，进一步减少重建开销。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final badgeCountProvider = NotifierProvider<BadgeNotifier, int>(
  BadgeNotifier.new,
);

class BadgeNotifier extends Notifier<int> {
  @override
  int build() => 0;

  void increment() => state = state + 1;
}

class HeavyDashboardPage extends StatelessWidget {
  const HeavyDashboardPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('仪表盘'),
        actions: [
          // 只有右上角徽标订阅 badgeCountProvider，整页不会跟着刷
          Consumer(
            builder: (context, ref, child) {
              final count = ref.watch(badgeCountProvider);
              return Padding(
                padding: const EdgeInsets.only(right: 16),
                child: Center(child: Text('未读：$count')),
              );
            },
          ),
        ],
      ),
      body: Column(
        children: [
          const Expanded(
            child: Center(child: Text('这里放很重的内容区（不随徽标重绘）')),
          ),
          Consumer(
            builder: (context, ref, child) {
              return Padding(
                padding: const EdgeInsets.all(16),
                child: FilledButton(
                  onPressed: () =>
                      ref.read(badgeCountProvider.notifier).increment(),
                  child: child,
                ),
              );
            },
            child: const Text('模拟收到一条新消息'),
          ),
        ],
      ),
    );
  }
}

```

---

## 3.4 弹窗、提示条与跳页：为什么不能写在 `build` 里

Flutter 的 `build()` 随时可能被调用（屏幕旋转、父级重建、动画帧刷新、局部状态变化）。如果你在 `build()` 的返回值或分支里直接写 `Navigator.push(...)`、`showDialog(...)` 或 `showSnackBar(...)`，就会遇到：

1. **重复触发**：同一条提示弹好几次，或者刚跳走又被塞回新页面。
2. **时机不对**：在构建中途改路由栈或弹窗，容易触发框架断言或状态错乱。

正确的做法是把这类“只该发生一次的动作”交给 **`ref.listen`**——它只在监听到的状态发生变化时触发回调，不参与 `build()` 的 UI 拼装。

### 核心要点

* **区分两类订阅**：画界面用 `ref.watch`；弹提示、开弹窗、跳页面用 `ref.listen`。
* **注意首帧与防重**：如果页面打开前状态就已经满足条件，通常还要配合防重标志或路由守卫，避免重复跳转。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final checkoutStatusProvider = NotifierProvider<CheckoutStatusNotifier, String>(
  CheckoutStatusNotifier.new,
);

class CheckoutStatusNotifier extends Notifier<String> {
  @override
  String build() => 'idle';

  void paySuccess() => state = 'paid';
  void payFailed(String msg) => state = 'error:$msg';
}

class PayPage extends ConsumerWidget {
  const PayPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 正确：用 ref.listen 处理一次性 SnackBar / 弹窗 / 跳页
    ref.listen<String>(checkoutStatusProvider, (previous, next) {
      if (previous == next) return;

      if (next == 'paid') {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('支付成功')),
        );
      } else if (next.startsWith('error:')) {
        final message = next.replaceFirst('error:', '');
        showDialog<void>(
          context: context,
          builder: (_) => AlertDialog(
            title: const Text('支付失败'),
            content: Text(message),
          ),
        );
      }
    });

    final status = ref.watch(checkoutStatusProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('3.4 一次性副作用')),
      body: Center(
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('当前状态：$status'),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: () =>
                  ref.read(checkoutStatusProvider.notifier).paySuccess(),
              child: const Text('模拟支付成功'),
            ),
            const SizedBox(height: 8),
            OutlinedButton(
              onPressed: () =>
                  ref.read(checkoutStatusProvider.notifier).payFailed('余额不足'),
              child: const Text('模拟支付失败'),
            ),
          ],
        ),
      ),
    );
  }
}

```

> 如果进入页面前状态就已经算完了，`ref.listen` 可能不会再次触发；完整“监听 + 首帧兜底”写法见文末 **实战收尾：启动页（`SplashPage`）双保险跳页拆解**。

---

**本章小结**：纯展示/交互选 `ConsumerWidget`，要管控制器或本地守卫选 `ConsumerStatefulWidget`，想压低重绘范围用 `Consumer` 局部包裹，而弹窗、提示条和跳页一律交给 `ref.listen`。下一章开始处理真正的网络与存盘等待——`FutureProvider` 与 `AsyncNotifier`。

# 第四章：等网络和存盘——`FutureProvider` 与 `AsyncNotifier`

前三章我们把同步状态和页面订阅理顺了；但真实 App 里，更多时候是**等**——等接口返回、等本地文件读完、等表单提交成功。如果继续手写 `isLoading`、`errorMessage`、`data` 三套变量，很快就会出现“加载圈停不下来”或“报错了却还显示旧数据”的 Bug。Riverpod 用 **`AsyncValue`** 统一表达异步结果，并用 **`FutureProvider`** 和 **`AsyncNotifier`** 覆盖“只读一次”与“既读又改”两种场景。

---

## 4.1 异步状态的三副面孔：加载中、成功、失败（`AsyncValue`）

无论是 `FutureProvider` 还是 `AsyncNotifier`，页面拿到的都不是裸数据，而是一个 **`AsyncValue<T>`** 容器，天然对应三种状态：

* **加载中（`loading`）**：请求还没回来，适合显示骨架屏或转圈。
* **成功（`data`）**：拿到业务数据 `T`，正常渲染界面。
* **失败（`error`）**：网络断开、解析报错或业务抛异常，附带 `error` 和 `stackTrace`，适合给重试按钮和提示。

### 核心要点

* **优先用 `.when(...)` 穷举三态**：强迫自己把加载、错误、正常都画出来，不漏中间态。
* **局部兜底可用 `.valueOrNull` / `.hasValue`**：比如刷新时想保留旧数据做顶部进度条，而不是整页闪白。
* **读值与简写分工**：
* `valueOrNull`：最安全的可空取值，没值或出错时返回 `null`，适合做展示兜底。
* `hasValue` + `requireValue`：必须先确认 `hasValue` 为真（或明确已有数据）再调 `requireValue`，否则加载中或报错会直接抛异常。
* `whenData(...)`：只关心成功值时的简写，常和 `ref.listen` 搭配处理数据到达后的动作（注意它不会替你处理 `error` 分支）。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

Widget buildProfileView(AsyncValue<String> profileAsync) {
  return profileAsync.when(
    loading: () => const Center(child: CircularProgressIndicator()),
    error: (err, stack) => Center(child: Text('加载失败：$err')),
    data: (nickname) => Center(child: Text('你好，$nickname')),
  );
}

// 补充：安全兜底与首帧已有缓存时的取值写法
String? readNicknameSafely(AsyncValue<String> profileAsync) {
  if (profileAsync.hasValue) {
    return profileAsync.requireValue;
  }
  return profileAsync.valueOrNull;
}

void listenProfileReady(
  WidgetRef ref,
  ProviderListenable<AsyncValue<String>> provider,
  void Function(String nickname) onReady,
) {
  ref.listen<AsyncValue<String>>(provider, (_, next) {
    next.whenData(onReady);
  });
}

```

---

## 4.2 读一次接口或本地文件：`FutureProvider` 上手

当你只需要**异步取一份数据**（例如读本地设置文件、拉公告列表），而且页面上没有复杂的“提交/修改/重试动作编排”时，**`FutureProvider`** 是最省事的选择。

### 核心要点

* **适合只读异步源**：写好 `Future<T>` 回调即可，Riverpod 自动缓存结果并管理 `AsyncValue<T>`。
* **刷新靠 `ref.invalidate(...)`**：想重新拉一遍时，让对应的 Provider 失效并重新执行即可。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 模拟读一次本地配置文件或接口
Future<String> loadAppNotice() async {
  await Future<void>.delayed(const Duration(milliseconds: 800));
  return '今晚 22:00 进行系统维护';
}

final noticeProvider = FutureProvider<String>((ref) {
  return loadAppNotice();
});

class NoticePage extends ConsumerWidget {
  const NoticePage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final noticeAsync = ref.watch(noticeProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('4.2 FutureProvider'),
        actions: [
          IconButton(
            icon: const Icon(Icons.refresh),
            // 让 Provider 失效，触发重新请求
            onPressed: () => ref.invalidate(noticeProvider),
          ),
        ],
      ),
      body: noticeAsync.when(
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (err, _) => Center(child: Text('读取失败：$err')),
        data: (text) => Center(child: Text(text, style: const TextStyle(fontSize: 18))),
      ),
    );
  }
}

```

---

## 4.3 既要读又要改（如提交表单、重新加载）：`AsyncNotifier`

一旦业务变成**先异步加载一份数据，再允许用户修改/提交/重新拉取**（比如个人资料页、待办清单、表单保存），`FutureProvider` 就不够用了，需要 **`AsyncNotifier` + `AsyncNotifierProvider`**：

* `build()` 负责**初始异步读取**。
* 类里的异步方法（如 `updateNickname`、`reload`）负责**修改状态并回写**。

### 核心要点

* **状态与动作同源**：提交中、提交失败、最新数据都收口在同一个 `AsyncValue<UserProfile>` 里。
* **刷新可复用 `build()`**：重新加载时可以直接调 `state = const AsyncLoading(); state = await AsyncValue.guard(build);`，或用 `ref.invalidateSelf()`。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class ProfileRepository {
  Future<String> fetchNickname() async {
    await Future<void>.delayed(const Duration(milliseconds: 600));
    return '林小满';
  }

  Future<String> saveNickname(String nextName) async {
    await Future<void>.delayed(const Duration(milliseconds: 600));
    if (nextName.trim().isEmpty) {
      throw ArgumentError('昵称不能为空');
    }
    return nextName.trim();
  }
}

final profileRepoProvider = Provider<ProfileRepository>((ref) {
  return ProfileRepository();
});

class ProfileNotifier extends AsyncNotifier<String> {
  @override
  Future<String> build() async {
    final repo = ref.read(profileRepoProvider);
    return repo.fetchNickname();
  }

  Future<void> updateNickname(String nextName) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() async {
      final repo = ref.read(profileRepoProvider);
      return repo.saveNickname(nextName);
    });
  }

  Future<void> reload() async {
    ref.invalidateSelf();
    await future;
  }
}

final profileProvider = AsyncNotifierProvider<ProfileNotifier, String>(
  ProfileNotifier.new,
);

```

---

## 4.4 `AsyncValue.guard`：少写一半 `try / catch` 的写法

在异步动作里，如果每次都手写 `try { ... } catch (e, st) { state = AsyncError(e, st); }`，既啰嗦又容易漏传 `stackTrace`。**`AsyncValue.guard`** 会替你执行传入的异步函数：成功就包成 `AsyncData(value)`，抛错就包成 `AsyncError(error, stackTrace)`。

### 核心要点

* **只包“可能出错的取值/提交过程”**：在外面先决定是否切 `AsyncLoading()`（比如想保留旧数据时，也可以先 `const AsyncLoading<String>().copyWithPrevious(state)`）。
* **拿到结果后再赋给 `state`**：注意 `AsyncValue.guard` 返回的是 `Future<AsyncValue<T>>`，别忘了 `await`。

### 代码示例

```dart
Future<void> submitWithGuard(
  ProfileNotifier notifier,
  Future<String> Function() action,
) async {
  // 保留上一份有效数据，同时标记正在刷新（避免整页闪白）
  final previous = notifier.state;
  notifier.state = const AsyncLoading<String>().copyWithPrevious(previous);

  final result = await AsyncValue.guard<String>(action);
  notifier.state = result;
}

```

---

## 4.5 异步完成后，页面还在不在（`mounted` / `context.mounted`）

`await` 跨过网络等待后，用户可能已经点了返回键关掉页面。此时如果还直接用 `context` 弹 `SnackBar`、跳路由，或者在 `State` 里乱改本地控制器，就可能撞上已销毁组件的问题。

### 核心要点

* **`context.mounted`**：适合在 `ConsumerWidget` 或事件回调里，跨 `await` 后、使用 `BuildContext`（如 `ScaffoldMessenger`、`Navigator`）前做检查。
* **`mounted`（`State` 属性）**：适合在 `StatefulWidget` / `ConsumerStatefulWidget` 的 `State` 方法里检查当前 State 是否仍挂载在树上。
* **把核心状态放 Provider**：即便页面关了，Provider 里的 `AsyncValue` 依然会安全更新，不会丢数据。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class ProfileEditPage extends ConsumerStatefulWidget {
  const ProfileEditPage({super.key});

  @override
  ConsumerState<ProfileEditPage> createState() => _ProfileEditPageState();
}

class _ProfileEditPageState extends ConsumerState<ProfileEditPage> {
  final _controller = TextEditingController(text: '林小满');

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  Future<void> _onSave() async {
    final notifier = ref.read(profileProvider.notifier);
    await notifier.updateNickname(_controller.text);

    // 1. State 自身是否还在树中
    if (!mounted) return;

    // 2. BuildContext 是否仍有效，再弹提示条
    if (!context.mounted) return;

    final latest = ref.read(profileProvider);
    final message = latest.hasError
        ? '保存失败：${latest.error}'
        : '已保存为：${latest.requireValue}';

    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(content: Text(message)),
    );
  }

  @override
  Widget build(BuildContext context) {
    final profileAsync = ref.watch(profileProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('4.5 挂载安全检查')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            TextField(controller: _controller),
            const SizedBox(height: 16),
            FilledButton(
              onPressed: profileAsync.isLoading ? null : _onSave,
              child: Text(profileAsync.isLoading ? '保存中...' : '保存昵称'),
            ),
          ],
        ),
      ),
    );
  }
}

```

---

**本章小结**：`AsyncValue` 用加载/成功/失败三态收口异步结果；只读一次选 `FutureProvider`，既读又改选 `AsyncNotifier`；`AsyncValue.guard` 省去重复 `try/catch`；跨 `await` 后用 `mounted` / `context.mounted` 守住 UI 副作用。下一章看持续冒出来的事件——`StreamProvider`。

# 第五章：持续冒出来的事件——`StreamProvider`

第四章解决的是“等一下、拿一次结果”的异步场景（`FutureProvider` / `AsyncNotifier`）。但真实 App 里还有很多数据是**陆陆续续冒出来的**——不是只回一次，而是会连续吐出很多个值，甚至中途可能报错或结束。在 Riverpod 里，这类持续变化的事件流最适合交给 **`StreamProvider`**。

---

## 5.1 什么时候该用 Stream（倒计时、时钟、消息推送、下载进度）

你可以用一句很朴素的话区分 `Future` 和 `Stream`：**`Future` 是一锤子买卖，`Stream` 是水管持续出水。**

常见适合用 `StreamProvider` 的场景：

* **倒计时 / 时钟**：每秒吐出一个剩余秒数或当前时间。
* **消息推送 / 聊天室**：长连接或事件流不断推来新消息。
* **下载 / 上传进度**：从 `0%` 一路走到 `100%` 的阶段汇报。
* **传感器 / 定位变化**：坐标或电量随时间变动。

### 核心要点

* **别把高频跳动的数字塞进主状态**：比如每秒减 1 的倒计时，放进 `StreamProvider` 单独订阅，比塞进全局业务 `Notifier` 更干净。
* **对外依然是 `AsyncValue<T>`**：页面用 `ref.watch(streamProvider)` 拿到的同样是“加载中 / 有数据 / 出错”三态，心智模型不用重学。

### 代码示例

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 模拟下载进度流：每隔 300ms 吐出一次百分比（0 -> 100）
Stream<int> downloadProgressStream() async* {
  for (int progress = 0; progress <= 100; progress += 25) {
    yield progress;
    if (progress < 100) {
      await Future<void>.delayed(const Duration(milliseconds: 300));
    }
  }
}

final downloadProgressProvider = StreamProvider<int>((ref) {
  return downloadProgressStream();
});

```

---

## 5.2 用 `StreamProvider` 接住实时数据流

在页面里消费 `StreamProvider` 和消费 `FutureProvider` 几乎一样：用 `ref.watch(...)` 订阅，再用 `.when(...)` 处理加载、最新值和报错。

### 核心要点

* **首帧建议先 `yield` 初始值**：如果用 `async*` 生成器写倒计时，先 `yield` 起始秒数，再进入 `Stream.periodic`，页面不会干等一秒才看到数字。
* **结合 `take` 控制长度**：如果只需要有限次心跳或固定步数的倒计时，可以用 `.take(n)` 明确截断流长度。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 10 秒倒计时流：先立刻吐出 10，再每秒递减直到 0
final countdownProvider = StreamProvider<int>((ref) async* {
  const totalSeconds = 10;
  yield totalSeconds;

  await for (final tick in Stream.periodic(
    const Duration(seconds: 1),
    (i) => i + 1,
  ).take(totalSeconds)) {
    final remaining = totalSeconds - tick;
    yield remaining < 0 ? 0 : remaining;
  }
});

class CountdownPage extends ConsumerWidget {
  const CountdownPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final countdownAsync = ref.watch(countdownProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('5.2 StreamProvider 倒计时')),
      body: Center(
        child: countdownAsync.when(
          loading: () => const Text('准备开始...', style: TextStyle(fontSize: 24)),
          error: (err, _) => Text('倒计时出错：$err'),
          data: (seconds) => Text(
            seconds > 0 ? '剩余 $seconds 秒' : '时间到！',
            style: const TextStyle(fontSize: 32, fontWeight: FontWeight.bold),
          ),
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => ref.invalidate(countdownProvider),
        child: const Icon(Icons.replay),
      ),
    );
  }
}

```

---

## 5.3 流结束、报错与页面离开时的自动清理

写流最怕两件事：一是流里抛异常把整个监听搞崩，二是用户已经退出页面，底层订阅或控制器还在后台空转。

### 核心要点

* **流报错不会直接杀死 `Provider` 壳**：`StreamProvider` 会把流里的错误转成 `AsyncValue.error`，页面依然能显示错误态并点 `ref.invalidate(...)` 重试。
* **外部控制器要主动 `ref.onDispose`**：如果是你自己创建的 `StreamController` 或外部订阅，务必在 `ref.onDispose` 里关闭/取消，防止泄漏。
* **配合 `autoDispose` 更省内存**：只给当前页面看的实时流，通常加上 `.autoDispose`，离开页面后自动断开。

### 代码示例

```dart
import 'dart:async';
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

final liveLogProvider = StreamProvider.autoDispose<String>((ref) {
  final controller = StreamController<String>();

  // 页面离开或 Provider 销毁时，自动关闭 StreamController
  ref.onDispose(() {
    controller.close();
  });

  var count = 0;
  final timer = Timer.periodic(const Duration(seconds: 1), (t) {
    if (controller.isClosed) return;
    count++;

    if (count == 4) {
      // 模拟流中途报错：UI 会进入 error 分支，不会崩溃
      controller.addError(StateError('连接意外中断'));
      return;
    }

    controller.add('收到第 $count 条事件');
    if (count >= 6) {
      t.cancel();
      controller.close(); // 正常结束流
    }
  });

  ref.onDispose(timer.cancel);

  return controller.stream;
});

class LiveLogPage extends ConsumerWidget {
  const LiveLogPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final logAsync = ref.watch(liveLogProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('5.3 流生命周期与清理'),
        actions: [
          IconButton(
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(liveLogProvider),
          ),
        ],
      ),
      body: Center(
        child: logAsync.when(
          loading: () => const CircularProgressIndicator(),
          error: (err, _) => Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text('流异常：$err'),
              const SizedBox(height: 12),
              FilledButton(
                onPressed: () => ref.invalidate(liveLogProvider),
                child: const Text('重新连接'),
              ),
            ],
          ),
          data: (msg) => Text(msg, style: const TextStyle(fontSize: 20)),
        ),
      ),
    );
  }
}

```

---

**本章小结**：`StreamProvider` 用来接住倒计时、时钟、推送和进度这类持续事件；UI 依然按 `AsyncValue` 三态渲染；流中途报错可靠 `ref.invalidate` 重试，外部控制器与定时器则交给 `ref.onDispose` 回收。下一章进入带参数的 Provider 与生命周期细节（`family`、`autoDispose`、`ref.onDispose`）。

# 第六章：带参数的 Provider 与生命周期细节

前五章我们把“不带参数的盒子”都用顺手了：只读 `Provider`、同步 `Notifier`、异步 `FutureProvider` / `AsyncNotifier`、流式 `StreamProvider`。但真实 App 里很快会遇到两个更细的问题：**同一套逻辑要按不同参数查多份**（比如商品详情按 `id` 查、订单按 `orderId` 查），以及**数据什么时候该留着、什么时候该关掉页面就清掉**。

---

## 6.1 按 ID 查详情：`family` 怎么传参

如果你有一个“按商品 ID 查详情”的接口，千万别手写 `goods1Provider`、`goods2Provider`、`goods3Provider`。Riverpod 的 **`.family`** 修饰符可以把 Provider 变成一个“按参数取盒子”的工厂：同一个 `id` 会命中同一份缓存，不同 `id` 互不干扰。

### 核心要点

* **参数尽量简单且可比较**：优先用 `String`、`int`、`Uri` 或重写了 `==` / `hashCode` 的不可变值对象；别把每次都会新建的闭包或随机对象当参数，否则缓存会失效。
* **支持多种 Provider**：`FutureProvider.family`、`Provider.family`、`AsyncNotifierProvider.family` 都能用。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class GoodsDetail {
  const GoodsDetail({
    required this.id,
    required this.title,
    required this.priceText,
  });

  final String id;
  final String title;
  final String priceText;
}

// 模拟按 ID 查询商品详情
Future<GoodsDetail> fetchGoodsDetail(String id) async {
  await Future<void>.delayed(const Duration(milliseconds: 500));
  return GoodsDetail(
    id: id,
    title: '商品 #$id',
    priceText: '¥199.00',
  );
}

// 用 .family 声明“按 id 查详情”的 Provider
final goodsDetailProvider = FutureProvider.autoDispose.family<GoodsDetail, String>(
  (ref, id) async {
    return fetchGoodsDetail(id);
  },
);

class GoodsDetailPage extends ConsumerWidget {
  const GoodsDetailPage({super.key, required this.goodsId});

  final String goodsId;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final detailAsync = ref.watch(goodsDetailProvider(goodsId));

    return Scaffold(
      appBar: AppBar(title: Text('商品详情：$goodsId')),
      body: detailAsync.when(
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (err, _) => Center(child: Text('加载失败：$err')),
        data: (detail) => Center(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(detail.title, style: const TextStyle(fontSize: 24)),
              const SizedBox(height: 8),
              Text(detail.priceText, style: const TextStyle(fontSize: 18)),
            ],
          ),
        ),
      ),
    );
  }
}

```

---

## 6.2 页面关了就释放内存：`autoDispose` 与缓存保留

默认情况下，Provider 一旦被创建就会一直留在 `ProviderScope` 里；如果是全局登录态或主题设置这没问题，但如果是**某张详情页、搜索结果、临时草稿**，用户退回列表后还一直占着内存，就有点浪费。

* **`.autoDispose`**：当没有任何页面或别的 Provider 再 `watch` 它时，Riverpod 会自动销毁它并释放资源。
* **短时保活（`keepAlive`）**：有时你希望“刚退回列表再点进来时别立刻转圈”，可以在 `ref` 上调用 `ref.keepAlive()`，或者配合 `Timer` 延迟释放，实现**有条件的缓存保留**。

### 核心要点

* **页面级临时数据优先 `autoDispose`**：防止内存越用越大，也避免切回页面时读到过期的旧缓存。
* **谨慎用 `keepAlive`**：只有在确实能明显改善体验、且不会引发陈旧数据问题时才保留。

### 代码示例

```dart
import 'dart:async';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 1. 离开页面就自动销毁
final tempSearchProvider = FutureProvider.autoDispose.family<List<String>, String>(
  (ref, keyword) async {
    await Future<void>.delayed(const Duration(milliseconds: 300));
    return ['结果: $keyword 1', '结果: $keyword 2'];
  },
);

// 2. 无人监听后保留 30 秒缓存，期间切回可直接复用
final cachedArticleProvider = FutureProvider.autoDispose.family<String, String>(
  (ref, articleId) async {
    final link = ref.keepAlive();
    Timer? timer;

    ref.onCancel(() {
      // 最后一个监听者离开时，开始倒计时准备释放
      timer = Timer(const Duration(seconds: 30), link.close);
    });

    ref.onResume(() {
      // 倒计时内又有人监听了，取消释放
      timer?.cancel();
    });

    ref.onDispose(() {
      timer?.cancel();
    });

    await Future<void>.delayed(const Duration(milliseconds: 400));
    return '文章 $articleId 的正文内容';
  },
);

```

---

## 6.3 定时器、订阅与外部客户端：用 `ref.onDispose` 收尾

只要 Provider 里创建了**需要手动关闭的资源**——比如 `Timer`、`StreamSubscription`、WebSocket 连接、网络客户端——就必须用 **`ref.onDispose`** 把清理动作挂上去。否则 Provider 销毁或重建时，后台任务还会继续跑，轻则打日志报错，重则内存泄漏或触发已失效回调。

### 核心要点

* **创建资源时顺手注册清理**：不要等出 Bug 才补 `onDispose`。
* **幂等回收**：清理函数里先判空或判已关闭，重复触发也不会抛异常。

### 代码示例

```dart
import 'dart:async';
import 'package:flutter_riverpod/flutter_riverpod.dart';

class FakeSocketClient {
  bool _closed = false;

  void send(String msg) {
    if (_closed) return;
  }

  void close() {
    _closed = true;
  }
}

final socketClientProvider = Provider.autoDispose<FakeSocketClient>((ref) {
  final client = FakeSocketClient();

  final heartbeat = Timer.periodic(const Duration(seconds: 5), (_) {
    client.send('ping');
  });

  // Provider 销毁或重建时，按顺序回收定时器与连接
  ref.onDispose(() {
    heartbeat.cancel();
    client.close();
  });

  return client;
});

```

---

**本章小结**：`.family` 解决“同一套逻辑按参数复用”；`.autoDispose` 管住页面离开后的内存回收，`ref.keepAlive()` 配合 `onCancel` / `onResume` 可做限时缓存；凡是定时器、订阅或连接，都用 `ref.onDispose` 收尾。下一章进入最后一章：跨层通信、并发防重入与 Widget 测试。

# 第七章：跨层通信与写测试

前面六章把容器、只读盒子、同步状态、异步状态、流、参数化与生命周期都走通了。到了最后一章，我们看两个“真正上工程时最容易卡壳”的地方：**不在页面里的代码（比如网络拦截器、定时工具、后台回调）怎么改状态**，以及**怎么用 `ProviderScope.overrides` 写一条不连真网、不碰真存储的 Widget 测试**。

---

## 7.1 非 UI 层（如请求拦截器、工具类）怎么触发状态变化

新手在页面里习惯了 `ref.read(authProvider.notifier).logout()`，但一到网络拦截器或纯 Dart 工具类里就懵了——这里没有 `BuildContext`，也没有 `WidgetRef`。

最稳妥的做法是**反向注入回调（或由组合层 Provider 桥接）**，而不是让底层工具类反过来死死 `import` 某个页面或全局容器：

* **底层只认“事件钩子”**：比如 `ApiClient` 只需要一个 `onUnauthorized` 回调，不知道 Riverpod 的存在。
* **组合层做接线**：在 `Provider` 里把 `authProvider.notifier` 的方法接进回调，触发时用 `read` 而不是 `watch`。

### 核心要点

* **避免循环依赖**：`apiClientProvider` 调 `authProvider.notifier.logout()` 是动作触发；别在 `authProvider.build()` 里反过来 `watch(apiClientProvider)` 绕成死循环。
* **优先传动作而不是传整个容器**：只暴露最小能力（如 `onSessionExpired`），边界更清楚，也更好测。

### 代码示例

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

class SessionNotifier extends Notifier<bool> {
  @override
  bool build() => true;

  void expireSession() {
    state = false;
  }

  void restoreSession() {
    state = true;
  }
}

final sessionProvider = NotifierProvider<SessionNotifier, bool>(
  SessionNotifier.new,
);

// 非 UI 层：只认回调，不依赖 WidgetRef / BuildContext
class ApiClient {
  ApiClient({required this.onUnauthorized});

  final Future<void> Function() onUnauthorized;

  Future<void> handleResponseCode(int statusCode) async {
    if (statusCode == 401) {
      await onUnauthorized();
    }
  }
}

// 组合层：在 Provider 里把拦截器/客户端与 Notifier 接起来
final apiClientProvider = Provider<ApiClient>((ref) {
  return ApiClient(
    onUnauthorized: () async {
      ref.read(sessionProvider.notifier).expireSession();
    },
  );
});

```

---

## 7.2 并发撞车怎么防：最简单的开关锁思路

真实 App 里经常发生“同一时间两件事一起打过来”：比如请求刚收到 `401`，与此同时倒计时也刚好归零，两边都想触发退出登录。如果没有拦住，就会重复清缓存、重复弹框、重复跳页。

对零基础来说，最直观也最不容易写错的就是**布尔开关锁（防重入标记）**：

1. 进来先看锁是不是开着：开着就直接 `return`。
2. 没开就立刻把锁打开。
3. **一定放进 `try / finally` 里解锁**：哪怕中间抛异常，锁也会复位，不会把整个功能锁死。

### 核心要点

* **锁 + 幂等判断双保险**：除了布尔锁，还可以顺手检查“是不是已经处于目标状态”（例如已经未登录就别再清一次）。
* **清理动作尽量可重入**：重复调用 `cancel()`、清空空列表不应报错。

### 代码示例

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

class LogoutCoordinator extends Notifier<bool> {
  bool _isRunning = false;

  @override
  bool build() => true; // true = 已登录，false = 已退出

  Future<void> logoutSafely({
    required Future<void> Function() clearStorage,
  }) async {
    if (_isRunning) return;
    if (state == false) return; // 幂等：已经退出就不再重复处理

    _isRunning = true;
    try {
      await clearStorage();
      state = false;
    } finally {
      // 无论成功还是抛错，都必须释放锁
      _isRunning = false;
    }
  }
}

final logoutCoordinatorProvider =
    NotifierProvider<LogoutCoordinator, bool>(LogoutCoordinator.new);

```

---

## 7.3 用 `ProviderScope.overrides` 写第一条 Widget 测试

Riverpod 把依赖挂在容器里，到了写测试时回报率最高：你不需要改业务页面，也不用起假服务器，只要在测试里的 **`ProviderScope(overrides: [...])`** 把真实仓库/客户端替换成可控的假实现（Fake），就能验证 UI 渲染和交互。

### 核心要点

* **每个用例独立建 `ProviderScope`**：测试之间不共享全局状态，天然隔离。
* **优先替换外部边界**：比如 `sessionProvider` 的初始值、仓库接口或客户端，让页面逻辑原封不动地跑一遍。

### 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';

class SessionBanner extends ConsumerWidget {
  const SessionBanner({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final isLoggedIn = ref.watch(sessionProvider);
    return Scaffold(
      body: Center(
        child: Text(isLoggedIn ? '已登录' : '请重新登录'),
      ),
    );
  }
}

class FakeExpiredSessionNotifier extends SessionNotifier {
  @override
  bool build() => false;
}

void main() {
  testWidgets('会话失效时页面显示请重新登录', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [
          sessionProvider.overrideWith(FakeExpiredSessionNotifier.new),
        ],
        child: const MaterialApp(home: SessionBanner()),
      ),
    );

    expect(find.text('请重新登录'), findsOneWidget);
    expect(find.text('已登录'), findsNothing);
  });
}

```

---

# 实战收尾：启动页（`SplashPage`）双保险跳页拆解

学完前七章，你可以用启动页（`SplashPage`）做一次综合对照：它同时用到了 `ConsumerStatefulWidget`、`ref.listen`、`ref.watch`、`AsyncValue` 和帧后回调。

## 核心要点

* **双保险防漏跳**：异步刚完成靠 `ref.listen` 触发；进页前已有缓存（如测试覆盖或极快返回）靠 `hasValue` + `addPostFrameCallback` 兜底。
* **防重入与挂载检查**：`_navigated` 挡住两次同时触发，`mounted` 挡住页面已销毁后的 `Navigator` 调用。
* **补齐失败出口**：`whenData` 不会处理 `AsyncError`，真实项目里最好顺手跳登录页或给重试按钮，避免一直卡在转圈页。

## 代码示例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

// 假设 authProvider 的状态是 AsyncValue<bool>（true = 已登录，false = 未登录）
final authProvider = FutureProvider<bool>((ref) async {
  await Future<void>.delayed(const Duration(milliseconds: 300));
  return false;
});

class SplashPage extends ConsumerStatefulWidget {
  const SplashPage({
    super.key,
    required this.onGoHome,
    required this.onGoLogin,
  });

  final VoidCallback onGoHome;
  final VoidCallback onGoLogin;

  @override
  ConsumerState<SplashPage> createState() => _SplashPageState();
}

class _SplashPageState extends ConsumerState<SplashPage> {
  bool _navigated = false;

  void _go(bool authed) {
    if (_navigated || !mounted) return;
    _navigated = true;
    if (authed) {
      widget.onGoHome();
    } else {
      widget.onGoLogin();
    }
  }

  @override
  Widget build(BuildContext context) {
    ref.listen<AsyncValue<bool>>(authProvider, (_, next) {
      next.when(
        data: _go,
        // 兜底：鉴权出错时别死等转圈，按未登录处理
        error: (_, __) => _go(false),
        loading: () {},
      );
    });

    final current = ref.watch(authProvider);

    // 首帧已有缓存时的兜底（先判 hasValue 再 requireValue）
    if (current.hasValue && !_navigated) {
      final authed = current.requireValue;
      WidgetsBinding.instance.addPostFrameCallback((_) => _go(authed));
    }

    // 极端情况：首帧就已经是 error，也给一个安全出口
    if (current.hasError && !current.hasValue && !_navigated) {
      WidgetsBinding.instance.addPostFrameCallback((_) => _go(false));
    }

    return const Scaffold(
      body: Center(child: CircularProgressIndicator()),
    );
  }
}
```