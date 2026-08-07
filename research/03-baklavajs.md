# BaklavaJS 深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 调研对象：仓库 newcat/baklavajs（master 分支），官网 baklava.tech。
> 所有信息均来自官网文档、GitHub README 与仓库源码（raw.githubusercontent.com 直读），核实时间：2026-08。

---

# 1. 项目概览

**一句话定位**：BaklavaJS 是浏览器端的图/节点编辑器，核心（`@baklavajs/core`）**框架无关**、仅用 TypeScript 编写，渲染器 `@baklavajs/renderer-vue` 基于 Vue 3 展示与编辑图；最独特的设计是 **GraphTemplate（图的保存状态）与 Graph 实例分离**——模板可被任意多次实例化，由此天然实现**可复用子流（Subgraph / GraphNode）**。

**技术栈**（核实于 README + registry.npmjs.org `baklavajs@2.8.1` + 源码）：
- 语言：**TypeScript**（全生态类型安全，npm 包直接发布 `.d.ts`）
- 核心包 `@baklavajs/core`：零 UI 依赖，纯模型层（Node / NodeInterface / Connection / Graph / Editor / GraphTemplate）
- 渲染器 `@baklavajs/renderer-vue`：**Vue 3**（devDeps `vue ^3.5.22`），DOM + **SVG** 渲染（连线是 `<path>`）
- 其它包：`@baklavajs/engine`（执行引擎）、`@baklavajs/interface-types`（接口类型系统）、`@baklavajs/themes`（预置主题，如 `syrup-dark.css`）、`baklavajs`（聚合包）；事件系统独立包 `@baklavajs/events`
- monorepo：pnpm workspace + lerna + nx；构建 tsc（esm/cjs）+ esbuild（浏览器 bundle，全局名 `BaklavaJS`）

**许可与社区**（核实时间 2026-08）：
- License：**MIT**（GitHub 页面与 npm 均标注）
- GitHub：**2.0k stars** / 149 forks / 33 watching / 823 commits；44 open issues、5 open PR
- 维护状态：仍在维护但节奏平缓——npm 最新版 **2.8.1**（发布于 2025-11，作者 newcat / Freddy Wagner）；仓库含 v1 旧版分支（`v1`），主分支即 v2
- 生态：官方 sponsors（GitHub Sponsors）；无官方 Discord 等社区（README 未列，标注「待核实」）

**URL 清单**：
- 官网/文档：https://baklava.tech/（VitePress；API 参考 https://baklava.tech/api/）
- 仓库：https://github.com/newcat/baklavajs
- 在线 Demo：https://codesandbox.io/s/baklavajs-v2-example-zpfekc

---

# 2. 节点流设计风格

## 2.1 节点外观（Vue DOM 渲染）

- **节点是 DOM 组件**（`node/Node.vue`，类 `baklava-node`）：绝对定位（`top/left` 取自 `node.position`，宽度用 CSS 变量 `--width`），圆角卡片式；`data-node-type` 属性标注类型，选中 `--selected` / 拖拽 `--dragging` 类切换样式；主题由 `@baklavajs/themes` 的 CSS 文件整体控制（换主题即换 CSS）
- **结构分两块**：`__title` 标题栏（标题文字 + 右侧竖排三点 `__menu` 按钮，点击弹出节点菜单）+ `__content` 内容区（**左列 `__outputs`、右列 `__inputs`**，默认一左一右双列布局；`twoColumn` 属性可切换为上下两行；`reverseY` 可反转输入输出顺序）
- **标题栏交互**：双击标题进入重命名态（内联 `<input>`，Enter/失焦提交）；右键标题栏或点三点菜单打开 ContextMenu（Rename / Delete；GraphNode 额外有 Edit Subgraph）
- **尺寸**：`node.width`（默认 200，min 150 / max 320，`settings.nodes.resizable=true` 时右下角显示 `__resize-handle` 可拖宽）；节点高度由内容自动撑开
- **无内置折叠功能**（BaklavaJS 未提供 collapsed 形态，标注「未提供」）
- 节点外观可通过 `<slot name="node">` / `<slot name="title">` / `<slot name="content">` 整体替换，或 `viewModel.hooks.renderNode` 钩子在渲染后操作 DOM

## 2.2 端口（NodeInterface 的 port）

- **端口即接口上的一个布尔开关**：`NodeInterface.port`（默认 `true`）决定是否渲染端口圆点（`__port`）；`setPort(false)` 的接口（如 `SelectInterface`）不显示端口、只显示控件
- 端口行由 `node/NodeInterface.vue` 渲染：`__port` 圆点 + 接口控件/名称；类 `--input`/`--output`/`--connected`（`connectionCount > 0` 时为已连接态，可做颜色区分）
- **类型着色靠插件 + CSS**：`@baklavajs/interface-types` 的 `BaklavaInterfaceTypes` 订阅 `viewPlugin.hooks.renderInterface`，给端口元素写 `data-interface-type` 属性，由主题 CSS 按类型着色——类型与颜色解耦，nodeflow-ui 可照搬
- 拖线时源端口高亮（`--selected`）；悬停端口可显示 tooltip（`settings.displayValueOnHover`，值超 100 字符截断）
- `hidden` 属性隐藏接口（`setHidden(true)`，如 GraphOutputNode 的 output、`_calculationResults`）；连接后输入接口的控件自动隐藏（`showComponent` 逻辑：组件在输入已连接或 `port=false` 时不显示），即"连了线就不再显示输入控件"

## 2.3 连线样式（SVG 贝塞尔）

- **连线是 SVG `<path>`**（`connection/ConnectionView.vue`，类 `baklava-connection`）：默认贝塞尔 `M x1 y1 C x1+dx y1, x2-dx y2, x2 y2`，其中 `dx = 0.3 * |x1-x2|`（水平对称贝塞尔）；`settings.useStraightConnections=true` 可切直线
- 坐标经 `(x + graph.panning.x) * graph.scaling` 变换（图模型持有 panning/scaling 视图状态）
- 拖线中的临时连线（TemporaryConnection）有状态样式：`--temporary` / `--allowed`（可连，绿色）/ `--forbidden`（不可连，红色）
- 命中检测用 SVG 自身事件（DOM 渲染的优势，无需自算命中）

## 2.4 画布交互

- **平移/缩放**：`editor/panZoom.ts` 管理 `graph.panning`/`graph.scaling`；拖拽空白平移、滚轮缩放（`panZoom.minScale=0.05`、`maxScale=10`）；视图状态随图保存（`viewModel` 通过 `graph.hooks.save/load` 注入 `panning`/`scaling` 字段）
- **框选/多选**：`selectionBox.ts` 拖矩形框选（`.selection-box`）；节点点击选中，Ctrl/Shift 多选/反选（`selectedNodes` 数组存在 Graph 上）；多选后拖任一节点整组移动（`startDrag` 对每个选中节点起 drag）
- **右键菜单**：`contextmenu/ContextMenu.vue`，支持普通项/分割线/子菜单三类（`ContextMenuItem`）；`settings.contextMenu.additionalItems` 可追加自定义项
- **命令系统**：所有操作抽象为命令（`commandHandler.registerCommand` / `executeCommand`），快捷键走 `commandHandler.handleKeyDown`；内置撤销/重做（history）、剪贴板（clipboard，含复制/粘贴节点）
- **背景网格**：`editor/Background.vue`，`gridSize=100`、`gridDivision=5` 细分网格、`subGridVisibleThreshold=0.6`（缩放到阈值以下显示细网格）
- 编辑器组件 `Editor.vue` 提供 9 个插槽（background/toolbar/palette/connection/temporaryConnection/node/sidebar/minimap/contextMenu）可逐层替换

---

# 3. 相关方向设计

| 方向 | BaklavaJS 设计（已核实） |
|---|---|
| **子流 / 子图（重点）** | **GraphTemplate 是子流的实现载体**：模板 = 图的"保存状态"（nodes + connections），可实例化出任意多个 Graph。①创建：选中节点 → 工具栏 "Create Subgraph" → `GraphTemplate.fromGraph(graph, editor)` 存入 `editor.graphTemplates`，并自动生成 GraphNode 类型（`createGraphNodeType(template)`，type = `"__baklava_GraphNode-" + template.id`，注册 category "Subgraphs"，palette 出现条目）。②实例化：GraphNode `onPlaced()` 时 `template.createGraph()` 得到内部 `subgraph: Graph`，每个实例独立；`createGraph` 把所有 id 重新 uuid，并在每个接口上记 `templateId`（指向模板原接口 id）。③输入输出：子图边界用特殊节点 `GraphInputNode`（`__baklava_SubgraphInputNode`，inputs.name + outputs.placeholder）与 `GraphOutputNode`（透传 calculate），GraphNode 根据子图 inputs/outputs 动态增删自身接口（`updateInterfaces`）。④编辑：palette/节点菜单 "Edit Subgraph" → `switchGraph(template)` 切换为 Subgraph Mode（显示基于模板的临时图），保存/返回时模板更新 → 所有 GraphNode 订阅 `template.events.updated` 重建实例（`initialize()` 销毁旧 subgraph 重建）。⑤递归防护：子图嵌套若导致无限递归（A 内含 A）则不显示在 palette。⑥**Proxy 透传**：GraphNode 的接口用 `new Proxy` 把 `type`/`allowMultipleConnections` 等属性透传到子图内实际相连的接口（`PROXY_INTERFACE_SKIP_PROPERTIES` 排除 id/value 等）。⑦执行：GraphNode.calculate 内 `engine.runGraph(subgraph, ...)` 递归执行，隐藏输出 `_calculationResults` 暴露子图内部结果 |
| 父子节点 / 分组 / 泳道 | **无分组/泳道功能**（标注「未提供」）；"父节点"仅指 GraphNode 与其内部 subgraph 实例的关系 |
| 节点折叠 | **未提供**（BaklavaJS 没有折叠形态） |
| 运行状态 | 引擎事件化：`engine.events.beforeNodeCalculation/afterNodeCalculation/afterRun`（含 inputValues/outputValues/node）；计算结果默认不写回图，需手动 `applyResult(result, editor)`（须先 `engine.pause()` 防死循环）把值写入输出接口展示；**无内置"执行中高亮/进度条"组件**，需自行订阅事件渲染（标注「未内置」） |
| MiniMap | **内置**：`components/Minimap.vue`，`settings.enableMinimap=true` 开启（默认 false）；实现细节本次未逐行核实，标注「待核实」 |
| 侧边栏 | **内置 Sidebar.vue**：`settings.sidebar.{enabled,width,resizable}`；接口用 `.use(displayInSidebar, true)` 中间件标记 `intf.displayInSidebar`；打开方式：`OPEN_SIDEBAR` 命令，或接口自定义组件 `emit("openSidebar")`；打开时设置 `graph.sidebar = { nodeId, optionName, visible }`；用于放"节点里放不下"的大控件（代码编辑器、图表） |
| 节点库面板 | **内置 NodePalette.vue**：`settings.palette.enabled`（默认 true）；按 `registerNodeType(type, { category })` 的 category 分组（默认 "default"，子图归 "Subgraphs"）；"Create Subgraph" 自动向 palette 注册子图条目；palette 内子图条目菜单可 "Edit Subgraph" |

**结论**：BaklavaJS 的招牌是「模板 = 状态」的子流模型——不复制节点、只复制状态引用模板，模板更新自动同步所有实例；执行引擎与渲染完全解耦（core 不依赖 Vue）。

---

# 4. 数据模型与核心架构

## 4.1 核心类与字段（packages/core/src，已逐文件核实）

- **AbstractNode / Node**（`node.ts`）：`type`（唯一标识，用于序列化与注册表）、`id`（uuid）、`inputs`/`outputs: Record<string, NodeInterface>`（**键名是 handle**）、`title`（可改名，beforeTitleChanged 可阻止）、`calculate?(inputs, context: CalculationContext)`（`context = { globalValues, engine }`，可返回 Promise）、`graph`（所在图）、`position`/`width`/`twoColumn`/`disablePointerEvents`/`reverseY`（视图属性，由 renderer-vue 通过 hooks 注入状态）；protected `addInput/addOutput/removeInput/removeOutput`；`onPlaced()`/`onDestroy()` 生命周期；`load(state)`/`save(): INodeState`（hooks `beforeLoad`/`afterSave` 可扩展）；事件 `update`（接口值变化）、`loaded` 等
- **NodeInterface**（`nodeInterface.ts`）：`id`（uuid）、`templateId?`（由 GraphTemplate 实例化时写入）、`name`（显示名）、`isInput?`（自动设置）、`nodeId`、`port`（是否显示端口）、`hidden`、`component`（自定义 Vue 组件，`setComponent(markRaw(...))`）、`value`（`beforeSetValue` 可阻止）、`connectionCount`（Connection 增减时维护）、`type?`/`allowMultipleConnections?`（interface-types 插件附加）；方法 `setPort/setHidden/setComponent/use(middleware, ...args)`（链式）；状态 `{ id, templateId?, value }`
- **Connection**（`connection.ts`）：`{ id, from: NodeInterface, to: NodeInterface }`；构造时两端 `connectionCount++`，`destruct()` 递减并置 `destructed`；`DummyConnection` 仅计算用（checkConnection 返回，不改状态）
- **Graph**（`graph.ts`）：`id`、`editor`、`template?`（该图由哪个模板实例化）、`nodes[]`、`connections[]`、`selectedNodes`（渲染层维护）、`panning/scaling`（渲染层维护）、`sidebar`（渲染层维护）；方法 `addNode`（beforeAddNode 可阻止；addNode 后从数组取 Vue 响应式版本）、`removeNode`（连带删连接）、`addConnection(from, to)`（内部先 `checkConnection`）、`checkConnection`（规则：非空、非同节点、自动纠正反向、必须 output→input、防重复连接、`events.checkConnection` 可阻止、`hooks.checkConnection`（ParallelHook）可返回 `connectionsInDanger`）、`findNodeById`/`findNodeInterface`、`save()`/`load(state)`（load 按 `editor.nodeTypes` 注册表实例化节点，未注册类型产生 warning）；`nodeEvents`/`connectionEvents` 是 `createProxy` 事件代理（批量订阅子对象事件）
- **Editor**（`editor.ts`）：`graph`（根图）、`graphs: Set<Graph>`（含所有子图实例）、`graphTemplates[]`、`nodeTypes: Map<type, { type, category, title }>`；`registerNodeType(type, { title?, category? })`（构造器实例化读取 type/title）；`addGraphTemplate/removeGraphTemplate`（自动注册/注销 GraphNode 类型，删除模板时移除图中全部该类型节点）；`save(): IEditorState` / `load(state): string[]`（返回 warnings）
- **GraphTemplate**（`graphTemplate.ts`）：字段 = `IGraphState` + `name`；`static fromGraph(graph, editor)`；`createGraph(graph?)` 克隆出新实例（id 重映射 + `templateId` 记录 + `graph.template = this`）；`inputs`/`outputs` getter 从模板内的 GraphInputNode/GraphOutputNode 状态派生
- **GraphNode**（`graphNode.ts`，`createGraphNodeType` 返回的动态类）：见 §3；`IGraphNodeState = INodeState & { graphState: IGraphState }`（子图状态嵌套序列化）

## 4.2 序列化格式（保存的是"模板 + 根图"，纯 JSON 对象）

```
IEditorState {                        // editor.save() 的返回值
  graph: IGraphState,                 // 根图
  graphTemplates: IGraphTemplateState[]  // 所有子图模板（含 name）
}
IGraphState     { id, nodes: INodeState[], connections: IConnectionState[], inputs, outputs }
INodeState      { type, title, id, inputs: Record<handle, INodeInterfaceState>, outputs: {...} }
INodeInterfaceState { id, templateId?, value }
IConnectionState   { id, from: 接口id, to: 接口id }   // 按接口 id 引用，不存坐标
IGraphNodeState    { ...INodeState, graphState: IGraphState }  // 子图节点内嵌子图状态
```

- 加载管线：`editor.load(state)` → hooks.load → 重建 templates → `graph.load`（逐节点 `new nodeTypes.get(type).type()` 实例化 → `node.load(n)` → 按接口 id 重建 Connection）→ 返回 warnings 数组（未注册类型等）
- 扩展点：`editor.nodeHooks.afterSave/beforeLoad`、`graphTemplateHooks`、`graph.hooks.save/load`（renderer 用它们注入 position/width/panning/scaling 等视图字段）

## 4.3 执行引擎（packages/engine/src）

- core 只定义 `IEngine { runGraph(graph, inputs, calculationData): Promise<CalculationResult>; getInputValues(graph) }`，`CalculationResult = Map<nodeId, Map<outputKey, value>>`——**引擎完全可替换**
- **DependencyEngine**（`dependencyEngine.ts`，官方推荐"类 v1 行为"）：`sortTopologically`（Kahn 算法，`topologicalSorting.ts`，含 `CycleError`/`containsCycle`）得到 `calculationOrder` → 逐节点：取输入值 → `events.beforeNodeCalculation` → `node.calculate(inputs, { globalValues, engine })`（支持 async）→ `afterNodeCalculation` → 结果沿 `connectionsFromNode` 传播：`hooks.transferData.execute(value, connection)`（interface-types 的自动类型转换挂在此处）→ 写入目标接口（`allowMultipleConnections` 时聚合成数组）；未连接输入取接口当前值（**执行前快照** `snapshotAllGraphs` 防异步竞态，子图也递归快照）
- 使用方式：`engine.start()`（自动模式：图变化即重算，`hooks.gatherCalculationData` 提供全局数据）/ `engine.runOnce(data)`（手动模式）；`applyResult(result, editor)` 把结果写回接口用于展示（先 `engine.pause()`）
- 另有 **ForwardEngine**（`forwardEngine.ts`，数据流/流式执行，本次未逐行核实，标注「待核实」）

## 4.4 接口类型系统（packages/interface-types/src/index.ts，已核实）

- `NodeInterfaceType<T> { name, addConversion(to, fn) }`；`setType(intf, type)` 把类型名写到 `intf.type`
- `BaklavaInterfaceTypes(editor, { viewPlugin, engine })`：订阅 `graphEvents.checkConnection`（类型不兼容 prevent 连线）、`engine.hooks.transferData`（运行时自动转换值）、`renderInterface`（写 `data-interface-type` 供 CSS 着色）
- `allowMultipleConnections(intf)` 中间件：输入可接收多条连线，引擎侧聚合为数组

## 4.5 事件系统（packages/events，独立包）

`BaklavaEvent`（普通事件）、`PreventableBaklavaEvent`（可阻止）、`SequentialHook`/`ParallelHook`（可修改数据/返回聚合结果的钩子，save/load/checkConnection 全靠它们）、`createProxy`（事件代理，Graph/Editor 批量转发子对象事件）；订阅用 token（`subscribe(token, cb)`/`unsubscribe(token)`）——nodeflow-ui 可直接借鉴这套"事件 + 钩子 + 代理"模型。

## 4.6 关键源码文件路径（master 分支）

- core：`packages/core/src/`：`node.ts`、`nodeInterface.ts`、`connection.ts`、`graph.ts`、`editor.ts`、`graphTemplate.ts`、`graphNode.ts`、`graphInterface.ts`（GraphInput/OutputNode）、`defineNode.ts`、`dynamicNode.ts`（defineDynamicNode）、`engine.ts`（IEngine）、`eventDataTypes.ts`
- engine：`packages/engine/src/`：`dependencyEngine.ts`、`forwardEngine.ts`、`baseEngine.ts`、`topologicalSorting.ts`、`applyResult.ts`、`executionFlow.ts`
- renderer-vue：`packages/renderer-vue/src/`：`viewModel.ts`（useBaklava）、`settings.ts`、`editor/Editor.vue`、`editor/panZoom.ts`、`editor/selectionBox.ts`、`editor/temporaryConnection.ts`、`node/Node.vue`、`node/NodeInterface.vue`、`node/viewNode.ts`、`connection/ConnectionView.vue`、`connection/portCoordinates.ts`、`sidebar/Sidebar.vue`、`sidebar/index.ts`（displayInSidebar）、`nodepalette/NodePalette.vue`、`components/Minimap.vue`、`toolbar/Toolbar.vue`、`commands/`、`history/`、`clipboard.ts`、`nodeinterfaces/`（Number/Integer/Select/Slider/Checkbox/Text/TextInput/TextareaInput/Button）
- interface-types：`packages/interface-types/src/index.ts`

---

# 5. 可以学习复用之处

**模板/实例分离（最大亮点）**
- 学到什么：子流 = 图的保存状态（GraphTemplate），实例 = 用该状态克隆出的 Graph；接口记 `templateId` 反查模板；模板 `updated` 事件驱动所有实例重建接口
- 怎么用：nodeflow-ui 的"子流程/自定义节点"直接采用「GraphTemplate + Graph 实例 + 动态 GraphNode 类」三件套；模板更新 → 实例重建接口的联动机制值得照抄

**接口定义**
- 学到什么：接口是"值 + 控件 + 端口开关"三合一对象（`value`/`component`/`port`），链式 `setPort/setHidden/setComponent/use(middleware)` 组合出各种形态；预定义接口（Number/Select/Slider…）都是同一基类的子类
- 怎么用：nodeflow-ui 的 Handle/Input 统一为一种"端口接口"抽象，控件、端口显隐、连值注入都挂在同一个对象上；用 middleware（`use()`）模式扩展接口能力（如 displayInSidebar、setType、allowMultipleConnections）

**引擎解耦**
- 学到什么：core 只留 `IEngine` 接口（runGraph/getInputValues），Dependency/Forward 两种引擎按需选装；执行前快照输入值防 async 竞态；`transferData` 钩子做连线上的类型转换
- 怎么用：nodeflow-ui 的执行器做成可替换引擎接口；计算前快照所有输入；类型转换挂"值传递钩子"而不是写死在连线逻辑里

**序列化**
- 学到什么：保存 = 纯 JSON 状态对象（编辑器级：根图 + 模板数组）；连线只存接口 id；加载按 type 注册表反序列化并返回 warnings；所有扩展点（afterSave/beforeLoad）是钩子而不是继承
- 怎么用：nodeflow-ui 的保存格式按「图状态 + 模板库」两层组织；id 引用式连线；hook 注入视图字段（position/width）保持模型纯净

**扩展机制**
- 学到什么：整个系统由「事件 + 钩子 + 代理」驱动：`PreventableBaklavaEvent`（阻止操作）、`SequentialHook`（改数据）、`ParallelHook`（收集意见，checkConnection 用它做类型校验）、`createProxy`（批量转发）；命令系统（registerCommand + 快捷键）、9 个可覆盖插槽、renderNode/renderInterface 渲染钩子
- 怎么用：nodeflow-ui 的插件体系按"谁都能订阅/阻止/改写"设计；交互操作全部走命令以便撤销重做；连线校验用 ParallelHook 让多个插件各自表态

---

# 6. node 实现思路模板（BaklavaJS 风格骨架）

以下签名/名称均为 BaklavaJS 真实 API（`@baklavajs/core` / `@baklavajs/renderer-vue` / `@baklavajs/engine` / `@baklavajs/interface-types`）。

## ① Node 定义（`defineNode` 声明式，或继承 `Node` 类）

```ts
import { defineNode, NodeInterface, NumberInterface, SelectInterface } from "baklavajs";

// 推荐：defineNode（类似 Vue defineComponent），type 唯一、inputs/outputs 值都是工厂函数
export const MathNode = defineNode({
    type: "MathNode",                                   // 序列化与注册表键，必须全局唯一
    title: "Math",                                      // 可选，默认取 type
    inputs: {
        number1: () => new NumberInterface("Number", 1),
        number2: () => new NumberInterface("Number", 10),
        operation: () => new SelectInterface("Operation", "Add", ["Add", "Subtract"]).setPort(false),
    },
    outputs: {
        output: () => new NodeInterface("Output", 0),
    },
    // 生命周期可选：onCreate / onPlaced / onDestroy（同 Vue 语义）
    calculate({ number1, number2, operation }, { globalValues, engine }) {
        return { output: operation === "Add" ? number1 + number2 : number1 - number2 };
    },
});
// 注册：editor.registerNodeType(MathNode, { category: "Math" })

// 动态接口场景：继承 AbstractNode + 构造函数里 this.initializeIo()，用 protected addInput/addOutput 增删
```

## ② 端口 / Handle（NodeInterface 体系）

```ts
import { NodeInterface, NodeInterfaceType, setType, allowMultipleConnections } from "baklavajs";

// 端口 = 接口属性：port 决定是否显示圆点；hidden 隐藏整行；component 替换控件
new NodeInterface("Output", 0)
    .setPort(true)                          // 显示端口
    .setComponent(markRaw(MyWidget))        // 自定义控件组件（Vue 组件需 markRaw）
    .setHidden(false)
    .use(setType, new NodeInterfaceType("number"))       // 中间件：设类型（接口 .type 字符串）
    .use(allowMultipleConnections)          // 中间件：允许多条连线（引擎聚合为数组）
    .use(displayInSidebar, true);           // 中间件：此接口显示在侧边栏

// 输入端口在"已连接"时控件自动隐藏（渲染层 showComponent 逻辑），端口本身始终可连
// 连接数：intf.connectionCount（渲染层据此加 --connected 类）
```

## ③ 数据流（calculate + Engine）

```ts
import { Editor } from "@baklavajs/core";
import { DependencyEngine, applyResult } from "@baklavajs/engine";
import { BaklavaInterfaceTypes } from "@baklavajs/interface-types";

const editor = new Editor();
const engine = new DependencyEngine(editor);

// 类型系统挂到 engine.transferData 钩子 → 连线时自动类型转换
new BaklavaInterfaceTypes(editor, { engine, viewPlugin });

engine.start();                                   // 自动模式：图一变就重算
// 或 engine.runOnce({ offset: 5 });              // 手动模式，参数即 globalValues
// 全局数据：engine.hooks.gatherCalculationData.subscribe(token, () => ({ offset: 5 }));

engine.events.afterRun.subscribe(token, (result) => {   // result: Map<nodeId, Map<outputKey, value>>
    engine.pause();                               // 必须暂停，否则 applyResult 写回值触发重算死循环
    applyResult(result, editor);                  // 把输出值写回输出接口（用于界面展示）
    engine.resume();
});
// 节点内：calculate(inputs, { globalValues, engine }) → 返回 { outputKey: value }
// 子图节点：engine.runGraph(subgraph, inputs, data) 递归执行
```

## ④ 渲染（Vue 组件渲染入口）

```vue
<template>
    <BaklavaEditor :view-model="baklava" />
</template>
<script setup lang="ts">
import { BaklavaEditor, useBaklava } from "@baklavajs/renderer-vue";
import "@baklavajs/themes/dist/syrup-dark.css";

const baklava = useBaklava();                      // 内含 editor/displayedGraph/settings/命令/历史
baklava.editor.registerNodeType(MathNode);
baklava.settings.nodes.resizable = true;           // 设置项见 settings.ts（IViewSettings）
</script>

<!-- 结构（Editor.vue，均可插槽覆盖）：
  Background → Toolbar → NodePalette → svg.connections-container（Connection + TemporaryConnection）
  → .node-container（Node，transition-group）→ Sidebar → Minimap → ContextMenu → .selection-box -->
```

## ⑤ 交互（连线起连 / 校验 / 断线）

```ts
// 起连（temporaryConnection.ts 的真实流程）：
//   pointerdown 端口 → 若该输入已有连线先 graph.removeConnection(旧线) 再起连
//   → temporaryConnection = { from: intf, status: NONE, mx, my }
//   → 鼠标移动：坐标换算图坐标 (offsetX / scaling - panning.x)
//   → hover 目标接口：graph.checkConnection(from, to)
//        ⇒ ALLOWED / FORBIDDEN（渲染层红绿提示）；connectionsInDanger 标 c.isInDanger
//   → pointerup：graph.addConnection(from, to)

// 校验规则集中在 Graph.checkConnection（可被插件阻止）：
const result = graph.checkConnection(fromIntf, toIntf);
//   - 同节点相连 / 非 output→input / 重复连接 ⇒ 不允许
//   - editor.graphEvents.checkConnection.subscribe(token, (data, prevent) => prevent())  // 插件阻止
//   - graph.hooks.checkConnection（ParallelHook）返回 { connectionAllowed, connectionsInDanger }  // 类型校验
// 断线：graph.removeConnection(conn)；删节点连带删连接；移除接口连带删连接
// 其它：节点拖拽（startDrag 多选联动）、框选、右键菜单、命令快捷键
```

## ⑥ 序列化（模板保存 / 加载）

```ts
// 保存：editor.save() → 纯对象（可直接 JSON.stringify 落盘）
const state = editor.save();   // { graph: IGraphState, graphTemplates: IGraphTemplateState[] }

// 自定义数据：钩子注入（视图字段 position/width 就是官方这么干的）
editor.nodeHooks.afterSave.subscribe(token, (state, node) => {
    state.position = node.position;   // 任意附加字段
    return state;
});

// 加载：editor.load(state) → warnings: string[]（空数组 = 成功）
const warnings = editor.load(savedState);
warnings.forEach((w) => console.warn(w));   // 例："Node type X is not registered"

// 子流保存：GraphNode 状态内嵌 graphState；模板本身存于 graphTemplates[]
// 类型注册表映射：editor.nodeTypes: Map<type, { type: 构造器, category, title }>
//   load 时按 state.nodes[].type 查表 → new 构造器 → node.load(n) → 按接口 id 重建 Connection
```

---

## 信息来源（全部已核实）

- 官网首页 / Getting Started / Core Concepts：https://baklava.tech/、https://baklava.tech/getting-started.html、https://baklava.tech/core-concepts.html
- 文档-节点：https://baklava.tech/nodes/nodes.html、https://baklava.tech/nodes/pre-defined-interfaces.html
- 文档-编辑器：https://baklava.tech/editor/subgraphs.html、https://baklava.tech/editor/saving-loading.html
- 文档-视觉编辑器：https://baklava.tech/visual-editor/setup.html、https://baklava.tech/visual-editor/sidebar.html、https://baklava.tech/visual-editor/commands.html
- 文档-执行：https://baklava.tech/execution/setup.html
- GitHub 仓库与包结构：https://github.com/newcat/baklavajs、https://github.com/newcat/baklavajs/tree/master/packages、https://github.com/newcat/baklavajs/tree/master/packages/core/src、https://github.com/newcat/baklavajs/tree/master/packages/renderer-vue/src
- 核心源码（raw.githubusercontent.com/newcat/baklavajs/master/...）：`packages/core/src/{node,nodeInterface,connection,graph,editor,graphTemplate,graphNode,graphInterface,dynamicNode,engine}.ts`、`packages/engine/src/{dependencyEngine,topologicalSorting}.ts`、`packages/interface-types/src/index.ts`、`packages/renderer-vue/src/{viewModel,settings}.ts`、`packages/renderer-vue/src/editor/{Editor.vue,temporaryConnection.ts}`、`packages/renderer-vue/src/node/{Node.vue,NodeInterface.vue,viewNode.ts}`、`packages/renderer-vue/src/connection/ConnectionView.vue`、`packages/renderer-vue/src/sidebar/index.ts`
- npm 元数据（版本/依赖/license）：https://registry.npmjs.org/baklavajs/latest（2.8.1，发布 2025-11）
