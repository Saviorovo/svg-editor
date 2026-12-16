# README

## Part 1：VSCode 插件实践

人员 A 负责 SVG 文件标记。打开示例工作区后，Explorer 中的 SVG 文件右侧显示方括号标记 `[]`，文件名和文件内容保持原样。Badge 与人员 B 的 Outline 共用扩展入口。

### 设计模式与扩展机制

**注册与调用。** `package.json` 声明 `onStartupFinished`，使扩展能在打开 SVG 编辑器之前提供标记。VS Code 调用 `activate(context)`，扩展用 `registerFileDecorationProvider` 注册 Badge，并在同一个入口注册 Outline。两个注册返回的注销对象都放入 `context.subscriptions`，由宿主管理其生命周期。

**职责划分。** Explorer 渲染条目时，VS Code 将 URI 和取消令牌传给 `provideFileDecoration`。插件先检查 URI 是否以 `.svg` 结尾，再用 `workspace.fs.stat` 确认条目是文件，满足条件时返回 `FileDecoration('[]', 'SVG file')`。VS Code 把装饰数据附加到现有条目上并负责渲染。装饰只作用于当前文件，父目录不会继承。

**Decorator（装饰器）。** 经典装饰器与被包装组件实现同一接口，装饰器持有组件并在委托调用时附加行为。这里同样在保留原有文件标签的基础上增加显示信息。具体组合由宿主完成，宿主持有 provider 并请求装饰数据，再把标签和 Badge 一起渲染。

**Adapter（适配器）。** `FileDecorationProvider` 是 VS Code 要求的目标接口。`SvgFileDecorationProvider` 接收宿主的 URI，把后缀和文件类型检查的结果转换为宿主能消费的 `FileDecoration`。经典对象适配器通常还会持有一个接口不同的既有对象并转发调用。本实现直接调用 VS Code 的文件系统 API，在 provider 内完成判断和转换。

### 与智能体协作的经验

- 核对注册方式时，对照 VS Code 的 API，把任务初稿里的 `contributes` 注册设想落实为 `activate()` 中的 API 注册，并检查了打开 SVG 前就能看到标记的场景。
- 审查文件筛选逻辑时，看出只判断后缀会把 `folder.svg` 目录一起标记。因此补上文件类型判断，使用两个 SVG、一个文本文件和一个同后缀目录做对照，并用扩展宿主测试核对文件内容前后的字节。
- 联合验收时，在同一个开发宿主先检查 Explorer，再打开 `demo.svg`，点击 Outline 的 `rect#start`，确认定位到源码第 4 行。[Badge 截图](../vscode-extension/screenshots/svg-badge.png) · [同屏截图](../vscode-extension/screenshots/badge-and-outline.png) · [启动与测试步骤](../vscode-extension/README.md)


---

## Part 2：SVG 编辑器插件式重构

### 1. 设计决策：为什么做插件式重构

Phase 1 的 CLI 编辑器功能完整，但所有图形类型写死在 `ShapeFactory` 的 switch 里，所有命令写死在 `Editor.dispatch` 的 switch 里。每增加一种图形或一条命令，都要改内核代码。

Phase 2 的目标是把"哪些功能可用"这个决定从内核中剥离出来，让内核只定义接口和调用契约，具体实现以插件形式注册接入。核心原则是 OCP（开闭原则）：对扩展开放，对修改封闭。

### 2. 模块划分

重构后项目分为三层：

```
内核 (src/)
├── core/          扩展点接口 + PluginRegistry
├── app/           Editor + REPL（消费 registry）
├── model/         Shape 层次结构 + SvgDocument
├── command/       Command 模式（undo/redo）
├── parser/        命令行解析
├── io/            SVG 读写
└── builtin/       6 种内置图形的 ShapeProvider

装配层 (src/)
├── assembly.ts           创建默认 registry + 注册内置图形
├── loader/PluginLoader.ts 配置驱动的插件加载器
├── index-with-plugins.ts  方式 A 入口（代码装配）
└── index-config.ts        方式 B 入口（配置装配）

插件 (plugins/)
├── plugin-shape-box/      box 图形 + 属性处理 + 树标签
├── plugin-command-stats/  stats 命令
├── plugin-command-dir/    dir 命令 + 适配器
└── plugin-tree-star/      modified-star 树标签
```

关键约束：内核只依赖 `core/` 中的接口，不 import 任何 `plugins/` 下的实现。插件可以依赖内核公开的接口和领域抽象，不依赖内核内部实现。

### 3. 依赖关系

```
            ┌─────────────────────────────────┐
            │          装配层                   │
            │  entry points / loader / assembly │
            └──────┬──────────────┬────────────┘
                   │              │
         ┌─────────▼──────┐  ┌───▼───────────┐
         │   内核 (src/)   │  │ 插件 (plugins/)│
         │                 │  │               │
         │  app ──► core ◄─┼──┤ 实现接口       │
         │  command ──► model │               │
         │  io ──► model   │  └───────────────┘
         └─────────────────┘
```

箭头表示依赖方向。核心要点：
- 插件和内核都依赖 `core/` 中的接口（依赖倒置）
- 插件不依赖其他插件
- 内核不知道插件的存在

### 4. 四个扩展点与设计模式

四个扩展点虽然都通过 `PluginRegistry` 注册，但背后的设计模式不同：

#### 4.1 ShapeProvider — 工厂注册（策略模式）

```
registry.getShape("rect")  →  RectProvider.create(id)
registry.getShape("box")   →  BoxShapeProvider.create(id)
```

按 type 键查找唯一的 provider，一个类型只能注册一个实现。`ShapeFactory` 委托给 registry 查找，不再维护 switch。

效果：新增图形类型只需注册一个 ShapeProvider，内核零改动。

#### 4.2 CommandPlugin — 命令注册（策略模式）

```
registry.getCommand("stats")  →  StatsCommand.execute(args, ctx)
registry.getCommand("dir")    →  DirCommand.execute(args, ctx)
```

同样按名称查找唯一实现。`Editor.dispatch` 的 default 分支查 registry，找不到才报未知命令。

效果：新增命令只需注册一个 CommandPlugin，内核零改动。

#### 4.3 TreeDecorator — 装饰器模式（链式叠加）

```
for (const d of decorators) {
  const s = d.decorate(shape, doc);  // 每个都执行
  if (s) suffixes.push(s);           // 非空结果拼接到行尾
}
```

所有注册的 decorator 都会被调用，各自的输出叠加到树节点行尾。decorator 之间互不感知。

效果：新增标签只需注册一个 TreeDecorator，渲染器和内核都不改。`modified-star` 标 `*`，`box-type-label` 标 `(box)`，两者并存且独立。

#### 4.4 AttributeHandler — 责任链模式（首个命中）

```
for (const handler of registry.attributes) {
  if (handler.handles(doc, shapeId, attr)) {
    // 首个命中的处理器执行，然后 return
    const cmd = new AttributeSetCommand(doc, handler, shapeId, attr, value);
    return history.execute(cmd);
  }
}
// 没有处理器命中 → 回退到 Phase 1 原有白名单逻辑
```

按注册顺序遍历，第一个声称能处理的 handler 负责执行，后续不再检查。如果没有任何 handler 命中，回退到内置属性逻辑。

效果：`set n1 fill red` 在 box 上会被 BoxFillHandler 拦截并转发到内部 rect；在普通 rect 上无 handler 命中，走原有逻辑。内核的 `set` 实现不需要为 box 加任何特殊分支。

#### 4.5 模式对比总结

| 扩展点 | 模式 | 查找方式 | 多实现关系 |
|--------|------|----------|-----------|
| ShapeProvider | 策略/工厂注册 | 按 key 唯一 | 互斥（一个 type 一个 provider） |
| CommandPlugin | 策略/工厂注册 | 按 key 唯一 | 互斥（一个 name 一个 command） |
| TreeDecorator | 装饰器 | 遍历全部 | 叠加（多个 decorator 并存拼接） |
| AttributeHandler | 责任链 | 遍历找首个命中 | 竞争（首个匹配者独占处理） |

前两个是"类别注册"，后两个是"行为扩展"。

### 5. 其他关键设计模式

#### 5.1 适配器模式（dir 命令）

`DirCommand` 通过 `DirectoryAdapter` 接口访问文件系统，不直接依赖 `fs`。`NodeDirectoryAdapter` 将 `fs.readdirSync` 适配为该接口。测试时传入 mock adapter，无需真实文件系统。

```
DirCommand ──► DirectoryAdapter (接口)
                    ▲
                    │ implements
              NodeDirectoryAdapter ──► fs (Node.js)
```

#### 5.2 命令模式（undo/redo）

延续 Phase 1 的设计。每条编辑操作封装为 `Command` 对象，`CommandHistory` 管理 undo/redo 栈。Phase 2 新增 `AttributeSetCommand` 包装 handler 调用，确保属性处理器的修改也是一个 undo 单元。

#### 5.3 组合模式（Shape/Group）

延续 Phase 1。`box` 作为 `Group` 的子类，通过 `canUngroup() → false` 保护结构完整性，防止用户拆散其内部的 rect + text 子部件。

### 6. 两种装配方式的统一

文档要求 A/B 两种方式必须经过同一注册与校验路径。实现方式是提取公共函数 `activatePlugin()`：

```
activatePlugin(registry, plugin, { modulePath, options, log })
  1. 快照 registry 当前状态
  2. 调用 plugin.activate({ registry, options })
  3. activate 抛错 → 回滚已注册项
  4. 校验 contributes manifest 与实际注册是否一致 → 不一致则回滚
```

方式 A（代码装配）和方式 B（配置装配）都调用这个函数。差异只在"谁决定装哪些插件"：A 是代码里的 import 列表，B 是 JSON 配置文件。注册、校验、回滚完全共用。

### 7. 效果分析

| 指标 | Phase 1 | Phase 2 |
|------|---------|---------|
| 新增图形类型 | 改 ShapeFactory switch + 读入器 | 写一个 ShapeProvider，注册即可 |
| 新增命令 | 改 Editor.dispatch switch | 写一个 CommandPlugin，注册即可 |
| 新增树标签 | 改 Editor 渲染逻辑 | 写一个 TreeDecorator，注册即可 |
| 新增属性语义 | 改 Editor.handleSet | 写一个 AttributeHandler，注册即可 |
| 内核改动量 | 每次扩展都要改 | 零改动 |
| 禁用插件 | 不可能 | 框架正常启动，回退到内置行为 |

### 与智能体协作的经验

#### 两种装配方式
最初 Agent 的实现为：
```
项目有三个入口文件，对应不同装配策略：
- src/index.ts — 纯内核，只有 6 种内置图形，不加载任何插件
- src/index-with-plugins.ts — 方式 A（代码装配），直接 import 四个插件并调用 `activate`
- src/index-config.ts — 方式 B（配置装配），读取 `--config` 指定的[plugins.config.json，由 PluginLoader 动态加载
```
我向 Agent 提问，因为感觉纯内核在这里并没有被依赖，因此不需要这个路径。从文档要求来看，也只需要两种装配方式（代码装配和配置装配）；而禁用所有插件时的基线应该体现在未加载任何配置的配置装配中（或者删掉所有代码配置项的代码装配中），而不是这个单独的入口文件。

下面验证两条路径是否经过同一注册与校验路径。自行查验发现似乎并不符合，只发现到了最后调用插件的 `activate` 方法进行激活。因此再次向模型提问。

模型指出：
**不符合。** 目前两条路径差异很大：
**方式 B**（`index-config.ts` → `PluginLoader.loadPlugins()`）走了完整流程：
1. 激活前快照 registry 状态
2. 调用 `plugin.activate(ctx)`
3. activate 抛错 → 回滚已注册项
4. 激活后校验 `contributes` manifest 与实际注册是否一致 → 不一致则回滚
5. 重复注册 → registry 抛异常 → 被 catch 住并回滚

**方式 A**（`index-with-plugins.ts`）直接裸调用：
```ts
const ctx = { registry };
boxPlugin.activate(ctx);    // 无快照、无回滚、无 manifest 校验
statsPlugin.activate(ctx);
dirPlugin.activate(ctx);
starPlugin.activate(ctx);
```
没有快照、没有回滚、没有 manifest 校验。如果某个插件 activate 半途抛错，已经注册的部分会残留在 registry 里。两种方式走的是完全不同的代码路径。

因此我要求对其进行修改，将激活单个插件的逻辑提取为一个公共函数。

#### 框架和插件逻辑校验
在阅读文档后我理解本次所要求的程序结构为：
- 一个重构过的框架
- 若干插件
	- 图形类型
		- 将现有的图形重构
		- 添加 `box` 类型
	- 命令
		- `stats`
		- `dir`
	- 结构树每行行尾的标签
		- `modified-star`
		- `(box)`
	- 某个属性在某个图形上的语义

注意到前两个是**类别注册**（注册一个新的同类事物），后两个更像是**行为扩展**（在已有流程上挂钩子）；而文档中只要求每个都是一个接口、内核只依赖接口、插件实现接口并注册。虽然四个插件都满足“扩展点”的定义，但是类别并不一致。

让 agent 自查这一点，检查结果如下：
- **ShapeProvider** — 按 type 键查找唯一 provider（第 189 行通过 `factory.createFromArgs(type, id, params)` → `registry.getShape(type)`）。符合工厂注册/策略模式。
- **CommandPlugin** — 按命令名查找唯一 plugin（第 87 行 `registry.getCommand(cmd)`）。同上，符合。
- **TreeDecorator** — 第 387 行取出所有 decorator，第 427-429 行遍历每个，把非空返回值拼接到行尾。**这是对的**，多个 decorator 叠加工作，符合装饰器链式叠加。
- **AttributeHandler** — 第 255-259 行遍历 `registry.attributes`，找到第一个 `handles()` 返回 true 的就执行，然后 return。**这是责任链模式**，第一个命中的处理，后续的不再检查。符合。

所以四个扩展点的调用模式和前面分析的设计模式是对应的：

| 扩展点              | 预期模式         | 实际实现                          | 符合  |
| ---------------- | ------------ | ----------------------------- | --- |
| ShapeProvider    | 按 key 查找唯一实现 | `Map.get(type)`               | 是   |
| CommandPlugin    | 按 key 查找唯一实现 | `Map.get(name)`               | 是   |
| TreeDecorator    | 多个装饰器链式叠加    | 遍历全部，拼接结果                     | 是   |
| AttributeHandler | 责任链，首个命中者处理  | 遍历找到第一个 handles=true 就 return | 是   |
---

## Part 3：DSH 插件

> （待补充：DSH 插件的需求说明和演示）

### 需求说明

<!-- TODO -->

### 演示

<!-- TODO -->

### 与智能体协作的经验

<!-- TODO -->
