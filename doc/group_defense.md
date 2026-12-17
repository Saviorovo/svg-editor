# README

## Part 1：VSCode 插件实践

> （待补充：VSCode 插件中使用的设计模式与扩展方法）

### 设计模式与扩展机制

<!-- TODO -->

### 与智能体协作的经验

<!-- TODO -->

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
