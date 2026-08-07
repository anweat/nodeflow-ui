# Rete.js 深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 所有信息均来自官网 retejs.org、GitHub 仓库 retejs/*、npm 包源码与类型声明（jsDelivr CDN 直读），核实时间：2026 年。核心包 rete 最新版 2.0.6（npm registry 核实），文档为 Rete.js v2（v1 文档在 rete.js.org）。

---

# 1. 项目概览

**一句话定位**：Rete.js 是一个强类型可视化编程框架（"JavaScript framework for visual programming"）——框架无关的核心（节点/连线/信号）+ 可选渲染插件（React/Vue/Angular/Svelte/Lit）+ 可选处理引擎（dataflow / control flow），既能构建节点编辑器 UI，也能脱离 UI 直接执行图（服务端处理）。

**技术栈**：
- 语言：TypeScript（全量泛型：`Schemes`/`GetSchemes` 约束节点与连线类型，插件信号在编译期做兼容性校验）
- 架构：核心包 `rete`（框架无关，零 UI 依赖）→ `rete-area-plugin`（渲染/交互抽象层，DOM 容器）→ 渲染插件 `rete-react-plugin` 等（把 area 的 `render` 信号转成组件树）；`rete-engine`（执行引擎）
- 渲染：节点/连线都是普通 DOM（React 渲染插件用 `createRoot` 挂载，节点组件用 styled-components 定义默认样式）；连线为 SVG path
- 插件间通信用「信号中间件链」（Scope/Signal），无事件总线库；无状态管理库（editor 自己持有 nodes/connections 数组）
- 构建：Rete CLI（自研，esbuild 系），每包独立仓库（monorepo 的替代方案）

**许可与社区**（核实时间 2026 年）：
- 主框架及绝大多数插件：**MIT**（npm registry 与仓库 LICENSE 均核实；© 2018-2026 Vitaliy Stoliarov，乌克兰开发者）
- ⚠️ **商业使用注意**：`rete-scopes-plugin`（嵌套节点/subgraph）与 `rete-structures` 归类为 advanced 插件，**许可为 CC-BY-NC-SA-4.0（仅限个人/非商业）**，官方明确表示暂无双许可模式，商业项目不可用（docs/licensing 核实）。**nodeflow-ui 若要实现多层嵌套，需自行实现或用其他方案**（如参考 Modules 指南的 ModuleNode 模式——该模式只依赖 MIT 包）
- GitHub：**12.1k stars**、750 forks、167 watching（GitHub 仓库页标注）；600 commits，main 分支活跃
- 生态：Rete Kit（`npx rete-kit app` 脚手架）、Rete Studio（商业产品）、官方 Examples、Discord
- v1 与 v2 不兼容（v2 重写为插件化信号架构；v1 仍是旧的 `component/worker` 模型）

**URL 清单**：
- 官网/文档：https://retejs.org/docs （v1：https://rete.js.org）
- 仓库：https://github.com/retejs/rete
- 核心包源码：https://github.com/retejs/rete/blob/main/src/
- 示例：https://retejs.org/examples ｜ Codesandbox：https://codesandbox.io/search?refinementList%5Btags%5D%5B0%5D=rete.js
- 许可说明：https://retejs.org/docs/licensing
- API 参考：https://retejs.org/docs/api/rete 等（每包一页）

---

# 2. 节点流设计风格

## 2.1 节点外观

- **默认样式来自渲染插件的 classic preset**：`Presets.classic.setup()` 提供 `Node`/`Connection`/`Socket`/`Control` 四类组件（rete-react-plugin 的 `presets/classic/components/`，均用 styled-components 定义样式，颜色等设计变量集中在 `vars` 模块；已核实组件名与 `NodeStyles` 导出）。
- **自定义节点 = 覆写渲染 preset 的 customize 入口**，而不是改数据类：
  ```ts
  render.addPreset(Presets.classic.setup({
    customize: {
      node: (data) => MyNodeComponent,   // data.payload 是节点实例
      connection: (data) => MyConnection,
      socket: (data) => MySocket,
      control: (data) => MyControl,
    }
  }))
  ```
  （`CustomizationProps` 类型已核实；返回 `null` 表示用默认组件）。
- 节点数据类是**带方法的 class 实例**（`ClassicPreset.Node` 子类），渲染组件通过 `data.payload` 拿到实例直接访问 `node.inputs/outputs/controls`、调用方法——不像 React Flow 那样把 data 当纯 JSON。
- 节点尺寸：默认由 DOM 实测（clientWidth/clientHeight），**可在节点类上直接声明 `width`/`height` 属性**（minimap、scopes、auto-arrange 等插件要求预定义尺寸）。
- 选中/拖动态由 area 的 `nodepicked`/`nodedragged` 等信号驱动，classic preset 的 Node 组件内部处理（`selected` 高亮样式）。

## 2.2 端口（Socket）

- 端口在 Rete 里叫 **Socket**（语义是「类型标记」），渲染为**圆形小点**（react preset 的 `Socket` 组件 + `RefSocket` 提供位置上报）。
- 数据模型：`ClassicPreset.Socket(name)`（仅名字），端口类 `Port` 持有 `socket` 引用；`Input`/`Output` 继承 `Port`，各有 `socket`/`label`/`multipleConnections`/`id`（getUID 生成）/`index`（排序用）字段；`Input` 额外有 `control`（内嵌控件）与 `showControl`。
- 输入默认**单连接**（`multipleConnections` 默认 false），输出默认**多连接**（默认 true，源码已核实）。
- **Socket 类型兼容性校验是业务代码**：官方 chatbot 示例的做法是 `class TextSocket extends ClassicPreset.Socket { isCompatibleWith(socket) { return socket instanceof TextSocket } }`，再在 editor 的 `connectioncreate` 信号上用 pipe 拦截（详见 §4 校验）。核心库不内置「同类型才能连」的规则。
- 端口在节点内的布局由渲染组件决定（react preset 按 `inputs`/`outputs` 对象键顺序纵向排列）；端口 id 与键（key）分离——键是 `node.addOutput('value', ...)` 的字符串，id 是内部唯一标识。

## 2.3 连线样式

- 连线是 **SVG path**（react preset 的 `Connection` 组件）；默认起终点从 socket 的 DOM 位置计算（`socketPositionWatcher`，默认 `getDOMSocketPosition`，可传偏移量；也可继承 `BaseSocketPosition` 自己算位置——LOD 示例就是这样）。
- 路径可完全自定义：`rete-connection-path-plugin` 提供路径计算与渲染（文档 guides/connection-path），`Presets.connectionPath` 之类；默认曲线为贝塞尔风格。
- 连线端点：输出 socket 右侧为起点、输入 socket 左侧为终点（`getDOMSocketPosition` 默认行为，文档已核实）。
- 交互态有「伪连线」（pseudo-connection）：用户从 socket 拖出、跟随光标的预览线，是普通 connection 对象 + `isPseudo: true` 标记（rete-connection-plugin 文档核实）。
- 连线可选中/删除（右键菜单内置 Delete 项）；`rete-connection-reroute-plugin` 可拖拽调整连线路径（绕点）。

## 2.4 画布交互

- **平移/缩放**：area 插件内置 `Drag`/`Zoom` 处理器（`area.setDragHandler/setZoomHandler` 可整体替换或禁用），`Area.translate(x,y)`、`Area.zoom(k, ox, oy, source)`，变换存于 `area.area.transform = {x, y, k}`；translate/zoom 有前后置信号（`translate`/`translated`、`zoom`/`zoomed`）且带 **guards 可拦截**（返回 undefined 取消）。
- **节点拖拽**：area 内置 `nodedragged`/`nodetranslate`/`nodetranslated` 信号；节点平移由 `area.translate(nodeId, {x,y})` 驱动。
- **框选（多选）**：官方扩展 `AreaExtensions.selectableNodes(area, AreaExtensions.selector(), { accumulating: AreaExtensions.accumulateOnCtrl() })`（basic 指南核实）；拖拽框选 + Ctrl 累加选择。
- **右键菜单**：`rete-context-menu-plugin` + 渲染插件 `Presets.contextMenu.setup()`；支持子菜单、搜索栏、节点级菜单（Delete 内置；节点有 `clone()` 方法时出现 Clone 项）；可用 `area.emit({ type: 'contextmenu', data: { event, context } })` 程序化弹出。
- **节点层级**：`AreaExtensions.simpleNodesOrder(area)`（DOM 重排）或 `zIndexNodesOrder(area)`（z-index，对点击安全）。
- **适应视口**：`AreaExtensions.zoomAt(area, nodes)`（注意需节点可见/有预定义尺寸）。
- **自动布局**：`rete-auto-arrange-plugin`（基于 elk.js，`plugin.layout()`，web-worker 支持）。
- 无内置网格吸附/辅助对齐线（未在核实范围内，标注「待核实」）。

---

# 3. 相关方向设计

| 方向 | Rete.js 支持情况 | 说明（已核实） |
|---|---|---|
| 模块/子图节点 | **两种官方方案** | ①**Modules 指南（MIT，推荐）**：用 `InputNode`/`OutputNode`/`ModuleNode` 三件套——ModuleNode 是普通节点，通过 `module.getPorts()` 动态同步输入/输出端口，`data()` 里调用 `module.exec(inputs)` 执行嵌套图；每次 exec 新建独立 `NodeEditor` + `DataflowEngine` 避免冲突（guides/modules 全文核实）。②**Scopes 插件（subgraph）**：节点加 `parent` 字段实现多层嵌套、父节点自动扩尺寸、长按拖到另一节点设为父子关系——但 **CC-BY-NC-SA-4.0 非商业许可**。官方文档中**没有名为 `NestedNode` 的类**（v1 的 rete-module-plugin 用 `component.module` 的 input/module/output 三种 nodeType 机制，v2 用 ModuleNode 模式）——「NestedNode」是社区叫法，标注「待核实：非官方术语」 |
| 数据流与控制流分离 | **核心设计** | `rete-engine` 提供两套互斥引擎：`DataflowEngine`（拉模型，`fetch` 递归取上游）与 `ControlFlowEngine`（推模型，`execute(input, forward)` 沿连线转发）；`HybridEngine` 可混合两者（文档 guides/processing/hybrid）。**节点类同时可带 `data()`（数据流）与 `execute()`（控制流）方法**，UI 与引擎解耦 |
| 运行状态 | **无内置可视化** | 引擎执行结果（缓存、Cancelled）不进 UI 状态；节点是否在运行没有官方指示器，需用户自实现（如监听引擎执行事件画高亮）。「运行中」状态样式未在官方文档见到，标注「待核实」 |
| MiniMap | **支持** | `rete-minimap-plugin`（v2.0.3）+ 渲染插件 `Presets.minimap.setup({ size: 200 })`；要求节点预定义 `width`/`height`；自动插入编辑器容器（absolute 定位，容器需 `position: relative`） |
| 属性面板 | **无内置** | 官方无属性面板插件；属性编辑靠节点内嵌控件（`ClassicPreset.InputControl('text'|'number', {readonly, initial, change})`）或用户自建侧边面板订阅 `nodepicked` 信号；Rete Studio（商业）有此功能 |
| 节点库（侧边栏拖入） | **支持（Dock 插件）** | `rete-dock-plugin`：`dock.add(() => new NodeA())` 注册工厂，`DockPresets.classic.setup({ area, size, scale })` 渲染预览，拖拽预览到画布创建节点（guides/dock-menu 核实）；另一种常见入口是右键菜单创建 |

**结论**：Rete.js 是「核心（数据+信号）+ 插件（渲染/交互/处理）」三段式——模块嵌套是文档级模式而非内置 API，MiniMap/节点库/右键菜单/自动布局都有现成插件，属性面板与运行状态可视化留白。

---

# 4. 数据模型与核心架构

## 4.1 NodeEditor 核心（rete 包，源码 src/editor.ts 已核实）

```ts
type NodeId = string; type ConnectionId = string;          // src/types.ts
type NodeBase = { id: NodeId };
type ConnectionBase = { id: ConnectionId, source: NodeId, target: NodeId };
type GetSchemes<N, C> = { Node: N, Connection: C };        // Schemes 泛型入口

class NodeEditor<Scheme extends BaseSchemes> extends Scope<Root<Scheme>> {
  private nodes: Scheme['Node'][] = [];
  private connections: Scheme['Connection'][] = [];
  getNode(id); getNodes(); getConnection(id); getConnections();
  async addNode(data)        // 先 emit {type:'nodecreate'} 再 push，再 emit {type:'nodecreated'}；被 pipe 拦截则返回 false
  async addConnection(data)  // 同上，connectioncreate/connectioncreated
  async removeNode(id)       // noderemove/noderemoved
  async removeConnection(id) // connectionremove/connectionremoved
  async clear()              // clear/clearcancelled/cleared
}
```

**ClassicPreset 数据结构**（src/presets/classic.ts，全部字段已核实）：
- `Socket(name)`：类型标记，无逻辑
- `Port(socket, label?, multipleConnections?)`：`id`（getUID）、`index?`（排序）
- `Input` 继承 Port：`control: Control | null`、`showControl = true`、`addControl/removeControl`；默认单连接
- `Output` 继承 Port：默认多连接（`multipleConnections !== false`）
- `Control`：`id`、`index?`；`InputControl(type: 'text'|'number', {readonly?, initial?, change?})`，`setValue()` 触发 `change` 回调
- `Node<Inputs, Outputs, Controls>`：`label`、`id`、`inputs/outputs/controls` 三个对象（键为端口名）、`selected?`；`addInput/addOutput/addControl/remove*/has*` 系列方法（重复添加抛错）
- `Connection<Source, Target>`：`source/sourceOutput/target/targetInput/id`；**构造时校验两端端口存在**（`source.outputs[sourceOutput]` 不存在则抛错）

## 4.2 插件化架构（重点：渲染如何注入）

**信号中间件链**（src/scope.ts 全文核实）：
- `Scope<Produces, Parents>` 是插件基类：`use(childScope)` 把子插件挂到父的信号链（父 `emit` 时逐个转发给子），`addPipe(fn)` 添加中间件（可改数据或 `return undefined` 终止），`parentScope(NodeEditor)` 取父实例（带类型守卫）。
- 插件链是「父→子」树：`editor.use(area)`、`area.use(render)`、`area.use(connection)`、`editor.use(engine)`。信号按连接顺序传播（readonly 插件需注意顺序）。
- 类型安全：`NestedScope`/`CanAssignSignal` 在**编译期**校验子插件需要的信号与父插件产生的是否兼容（`parentScope.use(childScope)` 不匹配直接报 TS 错误）。

**area plugin = 渲染/交互抽象层**（rete-area-plugin@2.3.2 类型已核实）：
- `AreaPlugin<Schemes, AreaExtra>`：持有 `container`、`nodeViews: Map<NodeId, NodeView>`、`connectionViews`、`area: Area`（`transform: {x,y,k}`）。
- **渲染机制**：编辑器增删节点时 area 监听 editor 的 `nodecreated/noderemoved` 信号，创建/销毁 view，并 **emit `render` 信号**：
  ```ts
  { type: 'render', data: { element: HTMLElement, type: 'node'|'connection'|..., payload: 节点/连线实例 } }
  ```
  渲染插件（ReactPlugin 等）`addPipe` 监听 `render` 信号，把 React 根挂到 `element` 上；`rendered` 信号反向通知完成。`area.update(type, id)` 重新触发 render（**动态改端口后必须调用**，Modules 指南明确要求）。
- BaseArea 信号全集：`nodepicked/nodedragged/nodetranslate/nodetranslated/contextmenu/pointerdown/pointermove/pointerup/noderesize/noderesized/render/rendered/unmount/reordered`。
- 插件通过 `addPreset()` 注册行为预设（渲染 preset 决定每种元素渲染成什么组件；交互 preset 决定连线手势）。

**渲染插件注入示例**（basic 指南 + 类型核实）：
```ts
const area = new AreaPlugin<Schemes, AreaExtra>(container);       // AreaExtra = ReactArea2D<Schemes>（含 socket/control 渲染信号）
const render = new ReactPlugin<Schemes, AreaExtra>({ createRoot }); // React 18/19 需传 createRoot
render.addPreset(Presets.classic.setup());
render.addPreset(Presets.contextMenu.setup());
editor.use(area); area.use(render); area.use(connection);
```

## 4.3 序列化（toJSON/fromJSON）

- **v2 官方不内置 import/export**（guides/import-export 明说：类实例/方法/循环引用难序列化，导入顺序依赖图结构），只给「参考实现」：
  - 导出：遍历 `editor.getNodes()`，手动把 `id/label/inputs/outputs/controls` 摊成 JSON（端口静态时**只存节点类型名 + 业务数据**，靠类型重建端口——3D Configurator/Modules 示例的做法）。
  - 导入：按 JSON 构造节点类实例（`new ClassicPreset.Node(label)` 后覆写 `node.id`），再 `await editor.addNode(node)`。
  - **导入顺序**：嵌套场景必须先父后子（文档给了递归 `importForParent` 示例）。
- v1 的 `Node` 有 `toJSON()/fromJSON()`（v1 类型文件核实），v2 移除了。
- 需要把「type 字符串 ↔ 构造器」映射表放在用户层（官方无注册表 API）。

## 4.4 执行/数据流模型（rete-engine@2.1.1，源码已核实）

**DataflowEngine**（拉模型）：
- 节点需实现 `data(inputs: Record<portKey, any[]>): Record<portKey, any>`（async 支持）。
- `fetch(nodeId)`：递归取上游——`fetchInputs` 找所有 `target===nodeId` 的 connection，`Promise.all` 并行 `fetch(source)`，把 `sourceData[sourceOutput]` **追加进 `inputs[targetInput]` 数组**（多连接=数组多元素）；然后调 `data()`，校验返回键覆盖全部输出端口。
- 缓存：结果按节点缓存，`reset(nodeId)` 沿连线递归清下游缓存（`source===nodeId` 且输出键匹配），`reset()` 全清；执行中 `reset` 抛 `Cancelled`。
- 注意：**没有 getData/setData 这类 API**（v1/v2 均无，已核实 v1 types 与 v2 源码）——任务背景中提到的 getData/setData 是其他库（如 LiteGraph）的概念，Rete 官方数据流 API 是 `data()` + `fetch()/fetchInputs()/reset()`，特此标注。

**ControlFlowEngine**（推模型）：
- 节点实现 `execute(input: string | undefined, forward: (output: string) => void)`。
- `engine.execute(nodeId, input?)` → 调 `execute` → 用户调 `forward('exec')` → 引擎找 `source===nodeId && sourceOutput==='exec'` 的 connections，逐个 `execute(target, targetInput)` 递归。控制权完全由节点决定（可分支、可延时、可不转发）。
- 同一图可配 `configure` 指定哪些端口参与数据流/控制流，或 HybridEngine 混合。

**关键源码文件路径**（均 raw.githubusercontent.com/retejs/rete/main/src/ 核实）：
- `src/index.ts`（导出入口）、`src/editor.ts`（NodeEditor + Root 信号类型）、`src/scope.ts`（Scope/Signal/Pipe/NestedScope）、`src/types.ts`（NodeId/NodeBase/ConnectionBase/GetSchemes）、`src/utils.ts`（getUID）、`src/presets/classic.ts`（ClassicPreset 全部类）
- 插件仓库（每包独立）：`github.com/retejs/area-plugin`、`retejs/engine`、`retejs/react-plugin`、`retejs/connection-plugin`、`retejs/context-menu-plugin`、`retejs/minimap-plugin`、`retejs/auto-arrange-plugin`、`retejs/dock-plugin`、`retejs/scopes-plugin`（非商业）、`retejs/module-plugin`（v1）

---

# 5. 可以学习复用之处

| 维度 | 学到了什么 | 怎么用到 nodeflow-ui |
|---|---|---|
| **插件化架构** | ①「数据（editor）→ 抽象层（area）→ 渲染（react plugin）」三层信号链；②所有扩展点都是**信号中间件**（`addPipe`），增删插件=增删 pipe，不侵入核心；③编辑器增删节点走「`xxxcreate`（可拦截）→ 落地 → `xxxcreated`（通知）」双阶段，校验/撤销/同步全部挂在 create 前 | 把 nodeflow-ui 的「图存储」「画布」「渲染」「交互」拆成四个可插拔层；所有业务校验（连线合法性、删除确认）做成 create 前的拦截器而非散落的 if |
| **强类型 socket** | ①`GetSchemes<Node, Connection>` 让连线两端的节点/端口在**编译期**被约束；②socket 兼容性 = 数据类上的 `isCompatibleWith()` 方法 + `connectioncreate` pipe 拦截（运行时校验）——「类型系统 + 运行时拦截」双保险 | 定义 `NodeSpec`/`PortSpec` 泛型；端口兼容判定做成可注册的谓词（`isCompatibleWith`），UI 提示「不兼容」与引擎拒绝共用同一套校验函数 |
| **模块嵌套** | ModuleNode 模式：模块=普通节点 + 动态端口同步 + 独立 editor/engine 执行嵌套图；子图执行天然隔离（无共享状态、可并发） | 节点注册表支持「模块类型」：点击模块节点打开子画布（复用同一编辑器组件，换数据源）；执行时子图新建执行上下文，输入注入 Input 节点、输出从 Output 节点取回 |
| **数据流** | ①拉模型 `fetch`：按需递归取上游、结果缓存、`reset` 沿连线传播失效——避免每次全图重算；②多连接输入收敛为数组；③数据流（data 方法）与控制流（execute/forward）在节点类上共存，引擎任选 | nodeflow-ui 的执行引擎做成「依赖图 + 缓存 + 失效传播」；节点执行函数签名对齐 `data(inputs: Record<string, any[]>)`，让 UI 预览与真实执行共用 |
| **扩展机制** | ①`addPreset`：插件内部再分层，官方与自定义实现可互换（连线手势有 ClassicFlow/BidirectFlow 两个 preset）；②`AreaExtensions`：官方把常用功能做成独立函数（zoomAt/selectableNodes/simpleNodesOrder），不塞进核心类 | 所有「官方默认行为」（连线性状、多选手势、层级排序）都做成可替换 preset/extension，文档即插即用清单 |

---

# 6. node 实现思路模板（TypeScript 骨架，参照 Rete.js 真实 API）

> 以下为 nodeflow-ui 的 6 子模块实现骨架，API 名称对齐 Rete.js v2（NodeEditor/Scope/Signal/ClassicPreset/DataflowEngine/AreaPlugin 等均为真实名称）。核心思想：**数据模型与渲染彻底分离，节点=类实例（数据+方法），渲染=信号驱动的组件注册**。

## ① Node 定义（class 继承 + addInput/addOutput/addControl）

```ts
// 参照 ClassicPreset.Node：节点是 class 实例，端口/控件是对象属性
export class Socket { constructor(public name: string) {} }   // 类型标记

export class BaseNode<
  I extends Record<string, Socket> = {},
  O extends Record<string, Socket> = {},
  C extends Record<string, Control> = {},
> {
  id = getUID();                       // crypto.getRandomValues 8 字节 hex
  label: string;
  inputs: Partial<Record<keyof I, Input>> = {};
  outputs: Partial<Record<keyof O, Output>> = {};
  controls: C = {} as C;
  selected?: boolean;
  constructor(label: string) { this.label = label; }
  addInput<K extends keyof I>(key: K, input: Input) { /* 重复抛错，defineProperty 枚举 */ }
  addOutput<K extends keyof O>(key: K, output: Output) { /* 同 addInput */ }
  addControl<K extends keyof C>(key: K, control: C[K]) { /* 同 addInput */ }
  removeInput/removeOutput/removeControl(key) { delete this.inputs[key] }
  hasInput/hasOutput/hasControl(key) { /* hasOwnProperty */ }
}
// 业务节点 = 继承 + 方法（数据流 data / 控制流 execute 二选一或都有）：
class AddNode extends BaseNode<{ left: Socket; right: Socket }, { value: Socket }, {}> {
  constructor(socket: Socket) {
    super('Add');
    this.addInput('left', new Input(socket, 'Left'));
    this.addInput('right', new Input(socket, 'Right'));
    this.addOutput('value', new Output(socket, 'Number'));
  }
  async data(inputs: { left?: number[]; right?: number[] }) {
    return { value: (inputs.left?.[0] ?? 0) + (inputs.right?.[0] ?? 0) };
  }
}
// 类型化 schemes（参照 GetSchemes）：
type Schemes = { Node: AddNode | NumberNode; Connection: Connection<NumberNode, AddNode> };
```

## ② 端口 / Handle（Socket 类型 + 兼容性校验）

```ts
// 端口类（参照 ClassicPreset.Port/Input/Output）
export class Port<S extends Socket> {
  id = getUID();
  index?: number;                       // 排序
  constructor(public socket: S, public label?: string, public multipleConnections?: boolean) {}
}
export class Input<S extends Socket> extends Port<S> {
  control: Control | null = null;
  showControl = true;
  constructor(socket: S, label?: string, multipleConnections = false) { super(socket, label, multipleConnections); }
}
export class Output<S extends Socket> extends Port<S> {
  constructor(socket: S, label?: string, multipleConnections = true) { super(socket, label, multipleConnections); }
}

// 强类型 socket 校验（参照 validation 指南）：
// ①数据类声明兼容规则：
class TextSocket extends Socket {
  isCompatibleWith(socket: Socket) { return socket instanceof TextSocket; }
}
// ②编辑器信号层拦截（参照 editor.addPipe + connectioncreate）：
editor.addPipe((context) => {
  if (context.type === 'connectioncreate') {
    const { source, sourceOutput, target, targetInput } = context.data;
    const srcSocket = editor.getNode(source)!.outputs[sourceOutput]!.socket;
    const tgtSocket = editor.getNode(target)!.inputs[targetInput]!.socket;
    if (!srcSocket.isCompatibleWith(tgtSocket)) return;   // 返回 undefined = 阻止该连接
  }
  return context;
});
// ③编译期强类型：Schemes 泛型 + Connection 构造时校验端口存在（参照 ClassicPreset.Connection）
```

## ③ 数据流（沿 connection 传递）

```ts
// 参照 DataflowEngine：拉模型 + 缓存 + 失效传播
export class DataflowEngine {
  private cache = new Map<string, Promise<Record<string, unknown>>>();
  constructor(private editor: NodeEditor<Schemes>) {}

  async fetch(nodeId: string): Promise<Record<string, unknown>> {
    if (this.cache.has(nodeId)) return this.cache.get(nodeId)!;
    const promise = (async () => {
      const node = this.editor.getNode(nodeId)!;
      const inputs = await this.fetchInputs(nodeId);          // 递归取上游
      const result = await node.data(inputs);
      // 校验 result 键覆盖 node 的所有输出端口（参照 Dataflow.fetch 的校验）
      return result;
    })();
    this.cache.set(nodeId, promise);
    return promise;
  }

  async fetchInputs(nodeId: string): Promise<Record<string, any[]>> {
    const inputs: Record<string, any[]> = {};
    const cons = this.editor.getConnections()
      .filter(c => c.target === nodeId);                       // 入边
    await Promise.all(cons.map(async (c) => {
      const sourceData = await this.fetch(c.source);           // 递归（并行）
      (inputs[c.targetInput] ??= []).push(sourceData[c.sourceOutput]);  // 多连接=数组
    }));
    return inputs;
  }

  reset(nodeId?: string) {                                      // 失效传播
    if (!nodeId) return this.cache.clear();
    this.cache.delete(nodeId);
    this.editor.getConnections()
      .filter(c => c.source === nodeId)
      .forEach(c => this.reset(c.target));                      // 沿连线递归下游
  }
}
// 控制流（参照 ControlFlowEngine.execute）：节点调 forward(output) → 引擎沿连线递归 execute(target, targetInput)
```

## ④ 渲染（自定义组件入口）

```ts
// 参照 react-plugin 的渲染注入：监听 area 的 render 信号，在 element 上挂组件
// ① 渲染信号（参照 RenderSignal）：
type RenderSignal = {
  type: 'render';
  data: { element: HTMLElement; type: 'node' | 'connection' | 'socket' | 'control'; payload: unknown };
};
// ② 渲染插件（参照 ReactPlugin.addPreset / addPipe）：
class ReactRenderPlugin {
  presets: RenderPreset[] = [];
  constructor(private createRoot: (el: HTMLElement) => Root) {}
  addPreset(p: RenderPreset) { this.presets.push(p); }
  addPipe(context: unknown) {                       // 挂到 area 的信号链
    if (context.type === 'render') this.mount(context.data);
    if (context.type === 'unmount') this.unmount(context.data.element);
    return context;
  }
  private mount({ element, type, payload }: RenderSignal['data']) {
    const preset = this.presets.find(p => p.types.includes(type));
    const Component = preset?.resolve(payload) ?? DefaultNode;  // 自定义入口
    this.createRoot(element).render(<Component payload={payload} />);
  }
}
// ③ 自定义节点组件入口（参照 Presets.classic.setup({ customize })）：
//    registerNodeType('add', (payload) => AddNodeView) —— 组件从 payload 读节点实例
```

## ⑤ 交互（area 拖拽连线）

```ts
// 参照 AreaPlugin + ConnectionPlugin（ClassicFlow）：
// ① 区域变换：transform = {x, y, k}；平移/缩放走 signal（translate/translated、zoom/zoomed，guards 可拦截）
// ② 节点拖拽：节点 view 上 pointerdown → area 记录，pointermove 更新节点位置 → area.translate(nodeId, {x,y})
// ③ 连线手势（参照 ClassicFlow）：
//    - socket pointerdown → 创建 pseudo-connection（connection 对象 + isPseudo:true），起点=输出 socket 位置
//    - pointermove → 更新伪连线终点=光标；实时校验目标 socket（isCompatibleWith）
//    - pointerup → 落在合法输入 socket 上 → editor.addConnection(new Connection(...))；
//                 已连接的输入被点击 → 先 removeConnection 再起新连线
// ④ 右键菜单（参照 contextmenu 信号）：area.emit({ type:'contextmenu', data:{ event, context:'root'|node|connection } })
// ⑤ 扩展点（参照 AreaExtensions）：zoomAt(area, nodes)、selectableNodes(area, selector(), {accumulating: accumulateOnCtrl()})、
//    simpleNodesOrder/zIndexNodesOrder —— 全部做成独立函数，不写死在 area 类里
```

## ⑥ 序列化（toJSON/fromJSON、type→构造器映射）

```ts
// 参照 guides/import-export 的官方推荐模式（v2 无内置序列化）：
// ① 注册表：type 字符串 → 构造器（官方无此 API，用户层自建）
const registry = new Map<string, () => BaseNode>();   // register('add', () => new AddNode(socket))

// ② 导出（端口静态时只存类型 + 业务数据）：
export function exportGraph(editor: NodeEditor<Schemes>): GraphDocument {
  return {
    version: 1,
    nodes: editor.getNodes().map(n => ({
      id: n.id, type: n.constructor.name,             // type 进 JSON
      position: area.nodeViews.get(n.id)!.position,   // 位置从 area 取
      data: extractBusinessData(n),                   // 业务字段摊平
    })),
    connections: editor.getConnections().map(c => ({
      id: c.id, source: c.source, sourceOutput: c.sourceOutput,
      target: c.target, targetInput: c.targetInput,
    })),
  };
}

// ③ 导入（先父后子 + type→构造器还原）：
export async function importGraph(doc: GraphDocument, editor: NodeEditor<Schemes>) {
  const byParent = groupByParent(doc.nodes);           // 嵌套图必须先父后子（官方 importForParent 示例）
  for (const node of doc.nodes) {                      // 拓扑序
    const instance = registry.get(node.type)();        // 构造器还原 → 端口自动重建
    instance.id = node.id;
    applyBusinessData(instance, node.data);
    await editor.addNode(instance);
  }
  for (const c of doc.connections) {
    await editor.addConnection(new Connection(
      editor.getNode(c.source)!, c.sourceOutput, editor.getNode(c.target)!, c.targetInput));
  }
  await AreaExtensions.zoomAt(area, editor.getNodes()); // 还原后适应视口
}
// 核心原则（全部来自 Rete 真实设计）：
// 1) 节点是类实例（含方法），JSON 只存 type + 数据，实例化时重建端口 —— 组件/行为与数据解耦
// 2) 动态端口（如模块节点）改完必须 area.update('node', id) 触发重渲染
// 3) 所有写操作（增删节点/连线）都经 editor 的信号链，序列化/撤销/校验可挂管道实现
// 4) 导入顺序敏感：父节点先于子节点
```

---

# 信息来源（全部已联网核实）

**官网 / 文档（retejs.org）**
- https://retejs.org/docs —— 首页（定位、v2、MIT、© 2018-2026 Vitaliy Stoliarov、生态包清单）
- https://retejs.org/docs/concepts/plugin-system —— Scope/Signal 机制、use/addPipe/parentScope、信号修改与阻止、编译期类型校验
- https://retejs.org/docs/concepts/presets —— 数据结构/渲染/交互三类 preset 架构
- https://retejs.org/docs/guides/basic —— 编辑器组装（editor.use(area)/area.use(render)/area.use(connection)）、ReactArea2D、area.translate、AreaExtensions（zoomAt/selectableNodes/simpleNodesOrder/zIndexNodesOrder）
- https://retejs.org/docs/guides/processing/dataflow —— DataflowEngine.fetch/fetchInputs/reset、data(inputs) 方法、缓存
- https://retejs.org/docs/guides/processing/control-flow —— ControlFlowEngine.execute、execute(input, forward)
- https://retejs.org/docs/guides/modules —— ModuleNode/InputNode/OutputNode 模式、getPorts/exec、injectInputs/retrieveOutputs、独立 editor 实例
- https://retejs.org/docs/guides/scopes —— rete-scopes-plugin 嵌套（parent 字段、先父后子、update/padding/exclude/size、多层嵌套）
- https://retejs.org/docs/guides/import-export —— 无内置序列化、手动导出/导入模式、导入顺序
- https://retejs.org/docs/guides/validation —— addPipe 拦截 nodecreate/connectioncreate、Socket.isCompatibleWith
- https://retejs.org/docs/guides/connections —— pseudo-connection、ClassicFlow/BidirectFlow、connectionpick/connectiondrop、makeConnection/getSourceTarget、socketPositionWatcher/getDOMSocketPosition/BaseSocketPosition
- https://retejs.org/docs/guides/context-menu —— ContextMenuPlugin、子菜单、Delete/Clone 内置项、area.emit contextmenu
- https://retejs.org/docs/guides/minimap —— rete-minimap-plugin + Presets.minimap.setup、节点预定义尺寸
- https://retejs.org/docs/guides/dock-menu —— DockPlugin 节点库（dock.add(factory)、DockPresets.classic.setup）
- https://retejs.org/docs/licensing —— MIT 主包；rete-scopes-plugin 与 rete-structures 为 CC-BY-NC-SA-4.0（非商业）

**GitHub / 源码**
- https://github.com/retejs/rete —— 仓库页（12.1k stars、750 forks、167 watching、MIT、Topics、600 commits）
- https://raw.githubusercontent.com/retejs/rete/main/src/index.ts —— 导出清单（editor/ClassicPreset/scope/types/utils）
- https://raw.githubusercontent.com/retejs/rete/main/src/editor.ts —— NodeEditor 全部方法与 Root 信号类型
- https://raw.githubusercontent.com/retejs/rete/main/src/scope.ts —— Scope/Signal/Pipe/NestedScope/useHelper 完整实现
- https://raw.githubusercontent.com/retejs/rete/main/src/types.ts —— NodeId/ConnectionBase/GetSchemes/BaseSchemes
- https://raw.githubusercontent.com/retejs/rete/main/src/utils.ts —— getUID（crypto.randomBytes/getRandomValues）
- https://raw.githubusercontent.com/retejs/rete/main/src/presets/classic.ts —— Socket/Port/Input/Output/Control/InputControl/Node/Connection 完整实现

**npm 包类型与源码（cdn.jsdelivr.net，均返回 200）**
- https://registry.npmjs.org/rete/latest —— rete@2.0.6、MIT、依赖仅 @babel/runtime
- https://cdn.jsdelivr.net/npm/rete@2.0.6/_types/editor.d.ts ｜ _types/presets/classic.d.ts ｜ _types/scope.d.ts ｜ rete.esm.js —— 核心 API 签名与实现
- https://registry.npmjs.org/rete-area-plugin/latest —— rete-area-plugin@2.3.2
- https://cdn.jsdelivr.net/npm/rete-area-plugin@2.3.2/_types/index.d.ts ｜ base.d.ts ｜ area.d.ts ｜ types.d.ts —— AreaPlugin/BaseArea 信号全集/Area/Transform/RenderSignal
- https://registry.npmjs.org/rete-engine/latest —— rete-engine@2.1.1
- https://cdn.jsdelivr.net/npm/rete-engine@2.1.1/_types/dataflow-engine.d.ts ｜ control-flow-engine.d.ts ｜ dataflow.d.ts ｜ rete-engine.esm.js —— Dataflow/ControlFlow/DataflowEngine 完整实现（fetchInputs 递归、reset 传播、Cache、Cancelled）
- https://registry.npmjs.org/rete-react-plugin/latest —— rete-react-plugin@2.1.2（peerDeps: react 16.8-19、styled-components、rete-render-utils）
- https://cdn.jsdelivr.net/npm/rete-react-plugin@2.1.2/_types/index.d.ts ｜ presets/classic/index.d.ts ｜ presets/classic/types.d.ts ｜ renderer.d.ts ｜ utils.d.ts —— ReactPlugin/ClassicScheme/ReactArea2D/RenderEmit/useRete/Renderer
- https://registry.npmjs.org/rete-connection-plugin/latest —— rete-connection-plugin@2.0.5
- https://cdn.jsdelivr.net/npm/rete-connection-plugin@2.0.5/_types/index.d.ts ｜ presets/classic.d.ts —— ConnectionPlugin/ClassicFlow/伪连线
- https://registry.npmjs.org/rete-auto-arrange-plugin/latest —— rete-auto-arrange-plugin@2.0.2（elkjs/web-worker）
- https://cdn.jsdelivr.net/npm/rete-auto-arrange-plugin@2.0.2/_types/index.d.ts —— AutoArrangePlugin.layout
- https://registry.npmjs.org/rete-minimap-plugin/latest —— rete-minimap-plugin@2.0.3
- https://registry.npmjs.org/rete-module-plugin/latest + https://cdn.jsdelivr.net/npm/rete-module-plugin@0.4.2/src/index.js + utils.js —— v1 模块机制（component.module：input/module/output）
- https://cdn.jsdelivr.net/npm/rete@1.4.4/types/node.d.ts ｜ types/engine/index.d.ts ｜ types/core/data.d.ts —— v1 Node（toJSON/fromJSON、data 属性）、Engine.process、NodeData/Data 结构（确认 v1/v2 均无 getData/setData API）

**标注「待核实」事项**
- 「NestedNode」并非 Rete.js 官方类名（v2 文档/源码中未出现；官方为 ModuleNode 模式与 scopes-plugin 的 nested/subgraph 概念），本调研按官方术语写作
- 「getData/setData」不是 Rete.js 官方 API（官方为 data()/fetch/fetchInputs/reset；v1 为 worker/process），已按真实 API 改写
- 网格吸附、辅助对齐线是否内置未在本次核实范围内
- 节点「运行中」状态指示无官方实现（引擎执行与 UI 解耦，需自实现）
