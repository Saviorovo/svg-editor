# README

## Part 1：VSCode 插件实践

> 本部分由分工 A（Explorer 文件标记）与分工 B（Outline 大纲）共同完成，两者共用一个扩展工程、一个 `src/extension.ts` 入口。下文第 1、2、4、5 节为分工 B 的分析，第 3 节由分工 A 补充。

### 1. 扩展方法：声明 → 注册 → 回调

VSCode 扩展的模型不是"在 VSCode 里跑一段程序"，而是**向宿主注册提供者，由宿主在需要时回调**：

| 环节 | 位置 | 内容 |
|---|---|---|
| 声明 | `package.json` | `main` 指向 `./out/extension.js`；`activationEvents` 声明激活时机；`engines.vscode` 限定 API 版本 |
| 注册 | `src/extension.ts` 的 `activate(context)` | `registerDocumentSymbolProvider(selector, provider)`（分工 B）与 `registerFileDecorationProvider(...)`（分工 A）；返回的 `Disposable` 全部放进 `context.subscriptions` |
| 回调 | Extension Host 进程 | 打开/编辑文档时调用 `provideDocumentSymbols`；渲染 Explorer 条目时调用 `provideFileDecoration` |

三个直接后果，决定了代码的写法：

1. **控制反转**：`SvgOutlineProvider` 从不主动执行，只实现 `DocumentSymbolProvider` 接口，何时调用、调用几次由 VSCode 决定。
2. **生命周期交给订阅**：注册返回 `Disposable`，放进 `subscriptions` 后由宿主在停用时自动注销，`deactivate()` 可以留空。
3. **刷新不用自己监听**：文档变化时宿主会重新调用 `provideDocumentSymbols`，不需要注册 `onDidChangeTextDocument`；代价是 provider 必须无状态——每次调用都用 `document.getText()` 重新解析。

激活事件声明为 `onStartupFinished`（让 Explorer 标记在打开编辑器前生效）、`onLanguage:xml`、`onLanguage:svg`、`workspaceContains:**/*.svg`。这里有一个取舍：`onLanguage:xml` 会让扩展在任意 XML 文件上被激活，而大纲只通过 `DocumentSelector` 匹配 SVG（`{ language: 'xml', scheme: 'file', pattern: '**/*.svg' }` 等三条），不会在 `.xml` 上产出符号——属于轻微过度激活，换来"单独打开一个散装 `.svg` 也能工作"。若去掉它只留 `workspaceContains`，单个外部 SVG 就打不开大纲。

### 2. 设计模式（分工 B：SVG 大纲）

#### 2.1 适配器模式：OutlineNode → DocumentSymbol

`SvgOutlineParser` 产出的是自定义的 `OutlineNode` 树（`name / tagName / id / range / selectionRange / children`），宿主需要的是 `vscode.DocumentSymbol`。`SvgOutlineProvider.toSymbol()` 做一对一转换：

```
SvgOutlineParser ──► OutlineNode[]（纯数据，不依赖 vscode）
                        │
              SvgOutlineProvider.toSymbol()   ← 适配层
                        ▼
              vscode.DocumentSymbol[]（宿主契约）
```

自建 `OutlineNode` 而不直接用 `DocumentSymbol` 有两个原因：解析器能脱离 `vscode` 模块在普通 Node 里跑（见 2.3）；"范围"只存纯数字 `OutlineRange`，位置语义可独立单测，不必拉起扩展宿主。

#### 2.2 组合模式：符号树与递归转换

大纲本身就是 Composite：`DocumentSymbol.children` 递推嵌套，叶子与容器统一处理。`toSymbol()` 对每个节点递归映射 `children`，`kind` 按有无子节点取 `SymbolKind.Namespace`（容器，如 `svg`/`g`）或 `SymbolKind.Object`（叶子，如 `rect`/`text`）。树的构建在解析器里用**显式栈**完成：`opentagstart` 建节点并挂到栈顶、压栈；`closetag` 弹栈并回填 `range` 终点。一趟事件流等价于一次深度优先遍历，节点顺序即源码顺序。

#### 2.3 分层：纯核心 + 薄适配

`src/outline/` 三个文件是刻意分层的：

| 文件 | 依赖 | 职责 |
|---|---|---|
| `OutlineNode.ts` | 无 | 纯数据结构 |
| `SvgOutlineParser.ts` | `saxes` | 文本 → 树 + 位置；不感知 VSCode |
| `SvgOutlineProvider.ts` | `vscode` | 实现 `DocumentSymbolProvider`，把 `OutlineNode` 转成 `DocumentSymbol` |

这样 4 个验收场景的测试能在普通 Node 里 `node --test` 秒级跑完；必须依赖扩展宿主的验证只剩"编辑后宿主是否重新回调"这一条，由集成测试和手工 F5 覆盖。**这是为缩短反馈回路做的设计决策，不是代码洁癖。**

#### 2.4 与分工 A 的 Decorator / Adapter 辨析

分工 A 的文件标记（`FileDecorationProvider`）在语义上像 Decorator（保留原文件名并叠加 `[]`），在机制上是 Adapter（把 URI/`FileStat` 转成宿主可消费的 `FileDecoration`，组合由 VSCode 完成）。详见 `doc/README.md`「文件装饰与设计模式」。

### 3. Explorer 文件标记的设计与验收（分工 A）

#### 3.1 注册与调用

扩展在 `package.json` 中声明 `onStartupFinished`，让用户只浏览工作区时也能看到标记。VS Code 激活扩展后，`src/extension.ts` 的 `activate(context)` 调用 `vscode.window.registerFileDecorationProvider`，注册 `SvgFileDecorationProvider`，并将注销对象交给 `context.subscriptions` 管理。Badge 和 Outline 共用这个入口。

Explorer 渲染条目时，宿主向 `provideFileDecoration` 传入 URI 和取消令牌。Provider 先做不区分大小写的 `.svg` 后缀判断，再用 `workspace.fs.stat` 检查文件类型。请求取消、读取状态失败或条目不是文件时，返回 `undefined`。符合条件的文件返回带 `[]` 标记的 `FileDecoration`，并将 `propagate` 设为 `false`，避免标记传到父目录。VS Code 负责把装饰渲染到已有标签上，文件名和文件内容保持原样。[Badge 源码](../vscode-extension/src/badge/SvgFileDecorationProvider.ts)

#### 3.2 Decorator 与 Adapter

| 模式 | 与文件标记的关系 |
| --- | --- |
| Decorator（装饰器） | 经典装饰器实现与组件相同的接口，持有组件并在委托调用时附加行为。文件标记保留原有标签并附加显示信息，体现了装饰的目的。具体的组合由 VS Code 完成，宿主向 provider 请求装饰数据，然后渲染标签与标记。 |
| Adapter（适配器） | 经典对象适配器把目标接口上的调用转换后委托给一个接口不同的对象。在这里，`FileDecorationProvider` 是宿主定义的目标接口。`SvgFileDecorationProvider` 通过公开的文件系统 API 获取类型，把 URI 和类型检查的结果转换成宿主识别的 `FileDecoration`。 |

#### 3.3 验收与智能体协作

- 查阅 VS Code API 后，把任务初稿中的清单注册设想落实为 `activate()` 中的 API 注册。实际打开示例工作区，在打开任何 SVG 编辑器之前就能看到标记。
- 仅凭后缀判断会把 `folder.svg` 目录也标出来，因此加入文件类型检查。扩展宿主测试确认 `demo.svg` 和 `shapes.svg` 返回 `[]`，`notes.txt`、`folder.svg` 目录和缺失文件均无装饰。测试还核对了 SVG 内容在调用前后的字节，以及请求取消后的返回值。[扩展宿主测试](../vscode-extension/src/test/extensionHost.ts) · [Badge 截图](../vscode-extension/screenshots/svg-badge.png)
- 联合验收时，在同一扩展宿主中打开 `demo.svg`，两个 SVG 文件的标记仍然可见。点击 Outline 的 `rect#start`，编辑器定位到第 4 行。[同屏截图](../vscode-extension/screenshots/badge-and-outline.png) · [安装、启动和测试步骤](../vscode-extension/README.md)

### 4. 关键设计决策与取舍（分工 B）

| 决策 | 选择 | 放弃的方案与原因 |
|---|---|---|
| 解析方式 | `saxes` 流式事件 + 栈建树 | DOM 无位置 API；Phase 1 的 `SvgReader` 目标是"可无损存回"，会过滤未知元素、自动补 id、不记位置（详见 `vscode-extension/README.md` 复用性评估） |
| 定位精度 | 同时给 `range`（整元素）与 `selectionRange`（仅标签名） | 只给 `range` 时点击节点会跳到 `<` 处；VSCode 按 `selectionRange` 定位，必须精确到标签名 `[start, end)` |
| 缓存 | 不缓存，每次按当前文本全量重解析 | SVG 通常 KB 级，线性扫描成本可忽略；缓存要处理文档版本、失效、部分编辑，复杂度不划算 |
| 容错 | 三道防线：`saxes` 的 `error` 事件置标志、`try/catch` 兜底、解析结束栈非空视为失败 → 任一命中返回 `[]` | 让异常抛给宿主会在扩展宿主产生报错；返回空大纲属于优雅降级 |
| 列偏移 | 实测确定：`opentagstart` 时 `column` 停在标签名后一位，取 `[column-1-name.length, column-1)` | 直觉写法 `column - name.length` 整体偏一位；读文档猜不出来，只能实测 |
| 命名 | 有 id → `标签名#id`，无 id → 标签名；`detail` 置空 | `detail` 若再填 id 会重复显示（`rect#start  id: start`） |
| 激活 | 同时用 `onLanguage:*` 与 `workspaceContains` | 纯 `workspaceContains` 覆盖不了"单文件打开"场景 |

除 4 个单测场景外，另写一次性校验脚本对 `examples/demo.svg` 全部 8 个节点逐一取 `selectionRange` 切片与标签名比对（8/8 一致），并实测 LF / CRLF / BOM / 命名空间前缀（`s:rect`）四种输入定位均精确。

### 5. 与智能体协作的经验（分工 B）

我与 Agent 的协作主要在三个方面：判断哪些活交给它、怎么验证它给的东西是对的、它偏离时怎么拉回来。下面按实际发生过的几件事说。

**大纲的列偏移公式**
确定做 Outline 后，需要解决的是点击节点能否精确跳到源码。这依赖 saxes 在 `opentagstart` 事件里给的行列号，Agent 起初给的换算是 `column - tagName.length`。
我没有直接采用，而是让它先不写实现，写一个临时脚本把 `opentagstart`、`opentag`、`closetag` 三个事件的 line、column、position 都打印出来，对着真实文本看。结果发现：`opentagstart` 时 column 停在标签名后一位，正确公式是 `[column - 1 - name.length, column - 1)`；按直觉写的公式会整体偏一个字符。
发现后，我要求把边界情况一起测掉：CRLF 换行、带 BOM 的文件、带命名空间前缀的标签（`s:rect`），这三种都准确。最后又让它写校验脚本，把 `demo.svg` 解析出的 8 个节点逐个拿 selectionRange 切源码、和标签名比对，8/8 一致才继续。

**测试失败时先判断是谁错了**
有一次 `npm test` 挂了，我第一反应是解析器写错了，准备让它改实现。它先停下来算坐标：`rect` 占第 5 到第 8 列，endChar 应该是 9，而测试里写的是 10——是期望值手算错了，代码没错。
我让它只改期望、不动实现，并约定一条：测试挂了先确认期望值对不对，别为了过测试去改代码。


**让它自查文档、配置和实现是否一致**
功能做完、截图也拍了之后，我回头看改动，觉得有几处对不上，就让它逐项核对，核对出三处：

- 解析器顶部注释还写着改之前的旧公式，和实际代码不符——改注释；
- `package.json` 里有一个 `svgOutline.enabled` 配置项，代码里从来没读过，是死配置——删掉；
- 扩展 README 写着“VSCode 内置 XML 语言服务会提供大纲”，这是错的，内置 XML 只提供着色和折叠——更正为只有装了第三方 XML 扩展才会合并大纲。

这三处都不影响功能，但都是 review 时容易被问到的点。我的判断是：这类“声明、文档与实际行为对不上”的问题，让 Agent 逐项扫比我自己回忆更不容易漏；最后改不改、怎么改由我确认。

**环境问题：它给分析，我来复现**
现象只有我这边能看到，Agent 只能基于现象做推断。所以实际运行测试、截图、确认恢复由我完成，它负责解释原因、想办法减少手工步骤。

**总结**

- 凡是凭经验给的结论，都要求给证据：打印输出、测试结果、源码行；
- 第三方库的行为，先写小脚本实测，再写实现；
- 测试挂了先查期望，再查代码；
- 它跑命令前后我都会看 `git status`——有一次在根目录跑 `npm install`，把被 git 跟踪的 `node_modules` 改出 238 处改动，最后让它 `git checkout -- node_modules` 还原，并给 `.gitignore` 补上 `out/`；
- 提交、推送、发 PR 这类动作由我确认后再做，不让它自己决定。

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

插件仓库：`https://github.com/SchwarzDY/dsh-standup`（已含预编译 `lib/` 产物，可通过 DSH 插件页或 `dsh plugin --profile web add github:SchwarzDY/dsh-standup` 直接安装，兼容 DSH `0.2.x` 与 `0.3.0-rc.3`）。

### 需求说明

#### 1. 选题与目标

隔天回到项目、切换仓库或接手队友进度时，工作上下文分散在 Git 提交、未提交改动、代码 `TODO`/`FIXME` 与历史对话中。`dsh-standup`（每日开工简报插件）在一屏内回答**“上次做到哪了、还有什么未解阻塞、现在先接什么”**，重点面向接续工作，而非堆砌日志。

#### 2. 核心功能与设计约束

| 维度 | 实现要点 |
| --- | --- |
| **双入口触发** | 斜杠命令 `/standup`（`@deepseek-ai/dsh-commands`，直接运行、不污染模型上下文、不自动弹窗打扰）+ Agent 工具 `generate_standup`（`@deepseek-ai/dsh-tools`，自然语言触发并渲染富文本，兼容 Web / Desktop / Headless） |
| **多源采集与多粒度** | 基于 `agent.session.header.cwd` 并行采集 Git 提交、未提交文件、`TODO`/`FIXME`（含行号）及 `ctx.get('sessionQuery')` 历史会话；默认回溯 3 天生成**开工简报**，`--days 1` 为**开发日报**，`--days 7` 为**开发周报**（支持 1~30 天） |
| **模型摘要与审慎降级** | 有提交且 Agent 已选定模型时，经 `ctx.llm.stream()` 生成中文摘要；非 Git 目录、0 提交空仓库、无会话或模型超时/报错时自动降级为本地证据简报，不编造进展 |
| **阻塞新鲜度与可追溯** | 区分 `[仍需处理]`（现存 `FIXME`）、`[待确认]`（近期工具失败）与 `[可能已过期]`（超 24 小时或后续提交已改相关文件）；每条结论附 Commit、文件路径/行号或会话序号（`sessionId#seq`） |
| **导出能力** | `--copy` 复制剪贴板（Windows 走 UTF-8 PowerShell `Set-Clipboard` 防中文乱码）；`--save [path]` 导出 `.md` 文件（默认 `standup-YYYY-MM-DD.md`） |

#### 3. 架构与分工

基于 DSH 官方 **Cordis** 插件架构（`package.json` `dsh.bundle.patch` → `cordis.patch.yml` → ESM `apply(ctx)`），按数据流 `C → D → E` 拆分为三个低耦合模块：

- **人员 C（`src/collector/`）**：Git 只读采集与 `sessionQuery` 会话事件投影
- **人员 D（`src/generator/`）**：提交分类、阻塞新鲜度判定、`TODO` 计划提取与模型流摘要/降级
- **人员 E（`src/presentation/`、`docs/`、`test/`）**：`/standup` 命令与 `generate_standup` 工具注册、会话工作区解析、排版与导出、集成测试与开源发布

---

### 演示

演示在 Windows 本机 DSH 桌面端加载 `github:SchwarzDY/dsh-standup` 完成；演示仓库包含近 4 天的 6 条提交（覆盖 5 类变更）、2 个未提交文件、1 条 `FIXME`、2 条 `TODO` 与一轮真实对话。

1. **命令自动补全与参数提示**：输入 `/standup` 时自动展示全部参数（`--days N`、`--copy`、`--save [path]`、`--demo`）。

   ![/standup 命令参数提示](./dsh-standup/01-command-hint.png)

2. **`/standup` 实机一键生成开工简报**：直接执行不污染对话历史，输出模型摘要、5 大分类完成事项、进行中改动与真实会话线索、带行号下一步及完整原始出处。

   ![/standup 实机输出上半部分](./dsh-standup/02-standup-top.png)

   ![/standup 实机输出下半部分](./dsh-standup/03-standup-bottom.png)

3. **自然语言触发 `generate_standup` 富文本日报**：直接向 Agent 提问，自动按 `days: 1` 生成今日“开发日报”并以富文本 Markdown 展示。

   ![自然语言调用 generate_standup 生成日报](./dsh-standup/04-nl-daily.png)

4. **过期阻塞识别（`/standup --demo stale`）**：检测到历史报错文件已被后续提交修改时，审慎标为 `[可能已过期]` 并提示复验，与 `[仍需处理]` 明确区分。

   ![过期阻塞识别演示](./dsh-standup/05-demo-stale.png)

**验证结果**：`npm run check`（类型检查 + 编译 + 单元/集成测试）**23/23 全部通过**，并在真实 `@deepseek-ai/dsh@0.3.0-rc.3` 运行时与本机桌面端完成端到端实机验证。

---

### 与智能体协作的经验

1. **先核对真实宿主源码，避免架构幻觉**
   任务说明沿用了类似 VS Code 扩展的 `contributes` / `activate` 描述，若直接交给 AI 生成将无法被 DSH 加载。拉取 `dsh-find-plugin`、`dsh-mnemon` 与官方包核对后，及时纠正为 DSH 真实的 Cordis 架构（`dsh.bundle.patch`、`cordis.patch.yml`、`apply(ctx)`）。

2. **用锁定版本的 `.d.ts` 约束跨服务接口，不靠 AI 猜测字段**
   - **工作区与会话**：初版猜测工作区在 `agent.cwd`、采集层返回空会话；对照 `@deepseek-ai/dsh-agent`、`dsh-session`、`dsh-session-query` 声明后，改用 `agent.session.header.cwd`，按 `header.cwd` 筛选非 `subagent` 会话并通过 `callId` 关联失败工具调用。
   - **模型流终止状态**：初版把模型调用当成一次性返回字符串；对照 `@deepseek-ai/dsh-llm` 后改为读取 `agent.model.current()` 并消费 `ctx.llm.stream()`，仅在 `finish.reason.kind === 'stop'` 且文本非空时采纳摘要，并放宽至 `1024` token / `15s` 超时以兼容推理模型。

3. **靠真实环境与边界用例抓出 Mock 测不出的坑**
   - **依赖与直装**：DSH prerelease 版本在 semver 下不跨小版本匹配，需显式覆盖 `0.2.x` 与 `0.3.x`；同时将 `lib/` 随仓库提交，解决 `dsh plugin add github:...` 缺少编译产物的问题。
   - **平台与边界**：Windows 下 `clip.exe` 会把 UTF-8 中文变成乱码，改为 PowerShell `Set-Clipboard` 显式指定 UTF-8；修复 0 commit 空仓库因 `git log` 报错跳过 `git status`/`TODO` 采集以及中文文件名被八进制转义的问题。
   - **真实生命周期**：在真实 Cordis + `CommandRuntime` 中做卸载测试时，补齐 `ctx.effect()` 清理绑定，确保插件停用或热重载时不残留旧命令。

完整 5 条核查记录见插件仓库 `docs/ai-review-log.md`。
