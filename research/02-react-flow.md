# React Flow（xyflow）深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 所有信息均来自官网 reactflow.dev、GitHub 仓库 xyflow/xyflow 及核心源码（raw.githubusercontent.com 直读），核实时间：2026 年（官网 changelog 显示当前版本 12.11.2，发布于 2026-07-06；文档页标注 Last updated 2026-08-05）。

---

# 1. 项目概览

**一句话定位**：React Flow 是一个开箱即用、可无限定制的 React 组件库，用于构建节点式编辑器（node-based UI）与交互式图表/流程图，官网自称 "A customizable React component for building node-based editors and interactive diagrams"。

**技术栈**：
- 框架：React（v18/19 兼容）+ TypeScript（全量类型，`Node`/`Edge` 均泛型化）
- 渲染方式：**节点用 DOM 渲染**（div + `transform: translate()` 定位），**边/连线用 SVG 渲染**（`<svg>` 内的 `<path>`），连线预览层（connection line）也是 SVG；节点内嵌的小部件（Handle）是 HTML div
- 状态管理：**zustand**（内部 `createWithEqualityFn` 创建 store）；用户侧可用本地 state、zustand、Redux 等任意方案
- 交互底层：**d3-drag**（节点拖拽）、**d3-zoom**（画布缩放平移）、d3-selection / d3-interpolate / d3-transition（见 packages/system/package.json 的 dependencies，已核实）
- 辅助库：classcat（类名拼接）、clsx 风格；打包 rollup；monorepo（pnpm workspace）

**许可与社区**（核实时间 2026 年）：
- License：**MIT**（README 与官网均标注）
- GitHub Stars：**37.9K**（官网首页标注，2026 年核实）；npm 周下载 **12.57M**（官网首页标注）
- 维护状态：非常活跃，由柏林团队 xyflow（webkid GmbH 旗下）维护，同时维护 Svelte Flow；版本节奏快（v12.11.x 每月更新）；有商业订阅 React Flow Pro（非必需，仅赞助性质，核心库保持 MIT 开源）
- 包名演进：v12 起包名为 `@xyflow/react`；旧 v11 包名 `reactflow`（v11 分支仍存在）；另有共享核心库 `@xyflow/system`（框架无关，同时支撑 Svelte Flow）

**URL 清单**：
- 官网：https://reactflow.dev/
- 仓库：https://github.com/xyflow/xyflow
- 文档（Learn）：https://reactflow.dev/learn
- API 参考：https://reactflow.dev/api-reference
- 示例：https://reactflow.dev/examples
- UI 组件库（xyflow 官方出的可复用组件）：https://reactflow.dev/ui
- 团队站点：https://xyflow.com ｜ Svelte Flow：https://svelteflow.dev
- Playground：https://play.reactflow.dev

---

# 2. 节点流设计风格

## 2.1 节点外观

- **自定义节点是普通 React 组件**：React Flow 用 `NodeWrapper` 把自定义组件包进一个交互容器 div（class `react-flow__node react-flow__node-{type}`），自动注入 `NodeProps`（`id`/`data`/`type`/`selected`/`dragging`/`draggable`/`selectable`/`deletable`/`isConnectable`/`positionAbsoluteX`/`positionAbsoluteY`/`sourcePosition`/`targetPosition`/`zIndex`/`parentId`/`width`/`height` 等），并提供选中、拖拽、连线能力（源码 packages/react/src/components/NodeWrapper/index.tsx，已核实）。
- **内置节点类型**：`input`、`default`、`output`、`group` 四种（`builtinNodeTypes`，见 NodeWrapper/utils.ts；`group` 无 Handle，专用于分组）。默认样式类为 `react-flow__node-default` / `-input` / `-output`（圆角白底、细边框、轻微阴影，定义在 `@xyflow/react/dist/style.css`）。官方建议**业务项目一律用自定义节点**，内置节点只用于快速原型。
- **自定义方式**：`nodeTypes={{ myType: MyNode }}` 注册（必须在组件外定义或 React.memo，避免每次渲染新建引用导致全量重渲染）；节点定义里写 `type: 'myType'` 即可。节点容器样式通过节点对象的 `style`/`className` 传，或全局 CSS 覆盖。
- **交互态类名**：容器 div 上有 `selected`、`selectable`、`draggable`、`dragging`、`parent` 等条件类；选中态也有 CSS 变量 `--xy-node-selected` 之类（官方主题化文档）。hover 态直接用 CSS `:hover`。
- **尺寸测量**：每个节点注册 ResizeObserver，尺寸写入 `node.measured`（宽度/高度），未测量前容器 `visibility: hidden` 防止闪烁。

## 2.2 端口（Handle）

- **Handle 是 `<div>`**，类名 `react-flow__handle react-flow__handle-{position}`（position 为 left/top/right/bottom），带 `data-handleid`/`data-nodeid`/`data-handlepos` 属性；默认样式为小圆点（官方 CSS 中约 6px 半径的实心圆，可被 CSS 完全覆盖）。
- **位置**：`<Handle type="source" position={Position.Right} />`；`Position` 枚举 `Left/Top/Right/Bottom`，默认居中于对应边。同一边放多个 Handle 需用 inline style 微调，或用 `id` 区分。
- **类型**：`type="source" | "target"`（`HandleType`）；默认 `ConnectionMode.Strict` 只允许 source→target，`ConnectionMode.Loose` 允许任意方向（文档"Typeless handles"）。
- **多 Handle**：同一节点多个同类型 Handle 必须给唯一 `id`；Edge 上用 `sourceHandle`/`targetHandle` 指定挂接点。
- **连接反馈**：连线进行中，悬停目标 Handle 会获得 `connecting`/`valid`（连接合法时）类名；还有一个 `connectionindicator` 类用于提示可连性（源码 Handle/index.tsx 的 classCat 拼接，已核实）。
- **自定义 Handle**：用任意组件包在 `<Handle>` 里，隐藏默认样式（`background:none;border:none`），子元素 `pointer-events:none`。
- **隐藏**：必须用 `visibility:hidden` 或 `opacity:0`，禁用 `display:none`——因为 React Flow 需要测量 Handle 尺寸来计算边的挂接点（`getHandleBounds`）。
- **动态增删 Handle**：程序化改变 Handle 数量/位置后，需调用 `useUpdateNodeInternals()` 通知重新测量。

## 2.3 连线样式

- **SVG path 渲染**，内置 5 种边类型（`ConnectionLineType` 枚举，已核实源码）：`default`（贝塞尔 Bezier）、`straight`（直线）、`step`（直角折线）、`smoothstep`（圆角折线）、`simplebezier`（简易贝塞尔）。
- **路径计算是纯函数工具**：`getBezierPath` / `getSmoothStepPath` / `getStraightPath` / `getSimpleBezierPath`（均从 `@xyflow/react` 导出），输入 sourceX/Y、targetX/Y、两端 Position，输出 `[path, labelX, labelY]`；可调 `curvature`、`offset`、`borderRadius` 等参数。
- **动画**：Edge 对象设 `animated: true`，CSS（`.react-flow__edge.animated path`）用 stroke-dasharray 做流动虚线动画（官方示例 "Animating Edges" 与样式文件，已核实）。
- **箭头**：`markerEnd`/`markerStart` 支持 `MarkerType.Arrow`（开口箭头）/`MarkerType.ArrowClosed`（实心箭头）或自定义 marker；默认箭头色 `defaultMarkerColor = '#b1b1b7'`。
- **可点击性**：`BaseEdge` 会渲染一条**加宽的不可见路径**（`interactionWidth`，默认约 20px），让细线也容易点选。
- **标签**：Edge 可带 `label`（SVG 内 `EdgeText`），或自定义边组件 + `EdgeLabelRenderer` 把 DOM 元素渲染到连线位置（用于按钮等交互元素）。
- **连线过程中的预览线**：`connectionLineType`（默认 Bezier）+ `connectionLineStyle`，可整体替换为自定义 `connectionLineComponent`（示例 "Custom Connection Line"）。
- **自定义边**：与自定义节点同理，`edgeTypes` 注册；自定义边组件收到 `sourceX/sourceY/targetX/targetY/sourcePosition/targetPosition/id/markerEnd` 等 `EdgeProps`，内部可复用 `BaseEdge`/`BezierEdge` 等。

## 2.4 画布交互

- **拖拽节点**：d3-drag 实现（packages/system 依赖 d3-drag，已核实）；节点内元素加 `nodrag` 类可豁免拖拽（如表单输入、滑块）；可用 `dragHandle` 属性指定只有特定子元素可拖。拖动中的节点即使滚出视口也保持渲染。
- **缩放/平移**：d3-zoom 实现；默认滚轮缩放（`zoomOnScroll`）、触控板捏合（`zoomOnPinch`）、双击缩放（`zoomOnDoubleClick`）、拖空白平移（`panOnDrag`）；`minZoom` 默认 0.5 / `maxZoom` 默认 2；`panActivationKeyCode = 'Space'`（按住空格拖拽平移）；Mac 上 `zoomActivationKeyCode`/`multiSelectionKeyCode` 默认 `Meta`，其他平台 `Control`。
- **框选（多选）**：按住 `Shift`（`selectionKeyCode`）拖拽画框选；`selectionMode: Partial | Full`（部分相交/完全包含才算选中）；也可 `selectionOnDrag` 直接拖拽框选。
- **多选**：`multiSelectionKeyCode`（Ctrl/Cmd）+ 点击逐个加选。
- **删除**：`deleteKeyCode` 默认 `Backspace`；删除节点会级联删除其连接边（`getElementsToRemove` 逻辑），可用 `onBeforeDelete` 拦截校验。
- **辅助线（对齐参考线）**：**核心库不内置**，官方提供 "Helper Lines" 示例（自定义 hook 实现节点间对齐吸附线），属于用户侧实现。
- **吸附网格**：`snapToGrid` + `snapGrid`（默认 `[15, 15]`）拖动时吸附。
- **快捷键/键盘**：内置了删除键、方向键移动选中节点（Shift 加速 4 倍）、Escape 取消选中、空格平移；无内置全选/复制粘贴（官方 "Copy and Paste"、"Undo and Redo" 示例均为用户自实现）。全选快捷键行为未在本次核实的源码中确认，标注「待核实」。
- **无障碍**：节点 `role="group"` + `aria-roledescription="node"`、方向键可聚焦移动（`nodesFocusable`）、ARIA live 消息（`ariaLabelConfig`）。

---

# 3. 相关方向设计

| 方向 | React Flow 支持情况 | 说明（已核实） |
|---|---|---|
| 子流/子图 | **支持** | 文档 "Sub Flows"：用 `parentId`（v11.11 前叫 `parentNode`，v12 已重命名）把节点放进另一个节点，子节点坐标相对父节点（`{0,0}` 即父左上角），拖动父节点子节点跟随移动 |
| 父子节点 | **支持** | `parentId` + `extent: 'parent'`（子节点不能拖出父边界）+ `expandParent: true`（子节点拖到父边缘时父自动扩大，源码 `handleExpandParent`，已核实）；要求**父节点必须排在子节点之前**出现在 nodes 数组中；子节点 zIndex 自动高于父节点 |
| 分组 | **支持** | 内置 `group` 类型节点（无 Handle，仅容器）；官方示例 "Selection Grouping"（把选中节点包进组）；UI 组件库有 Labeled Group 模板 |
| 节点折叠 | **不支持（内置）** | 官方 "Expand and Collapse" 示例是用户自己用 `hidden` 属性切换子树显隐实现（性能文档也推荐用 hidden 折叠大子树） |
| 运行状态 | **无执行引擎** | React Flow 只负责 UI 与拓扑，不执行节点逻辑；官方 "Computing Flows" 教程教用户用 `useNodesData`/`useNodeConnections` 自己实现数据流；UI 模板库有 Status Indicator 组件（状态圆点）可参考 |
| MiniMap | **支持** | 内置 `<MiniMap />` 组件（packages/react/src/additional-components/MiniMap），SVG 缩略图，可自定义节点渲染（`MiniMapNodeProps`）、点击跳转定位 |
| 属性面板 | **不支持（内置）** | 无内置属性面板；官方做法是用 `<Panel position="right">` 挂自己的面板组件（UI 模板 "AI Workflow Editor" 里有现成参考） |
| 节点库（侧边栏拖入） | **不支持（内置）** | 官方 "Drag and Drop" 示例：自己实现侧边栏 + `onDragOver`/`onDrop` + `screenToFlowPosition()` 换算坐标插入节点 |

**结论**：React Flow 是「画布内核 + 无限扩展」路线——子流/父子/分组/MiniMap 是内核能力，折叠、运行状态、属性面板、节点库全部留给用户层（官方以示例/教程/UI 模板提供参考实现）。

---

# 4. 数据模型与核心架构

## 4.1 Node 数据结构（packages/system/src/types/nodes.ts + packages/react/src/types/nodes.ts，已核实）

```ts
type Node<Data, Type> = {
  id: string;                          // 唯一 id
  position: { x: number; y: number };  // 节点坐标（相对父节点则为相对坐标）
  data: Data;                          // 任意业务数据，自定义节点唯一必填业务字段
  type?: string;                       // nodeTypes 注册的 key，缺省 'default'
  // 内置节点用：连出/连入端位置
  sourcePosition?: Position;
  targetPosition?: Position;
  hidden?: boolean;                    // 折叠/显隐（性能优化手段）
  selected?: boolean;                  // 选中态（受控字段）
  dragging?: boolean;                  // 拖动态
  draggable?: boolean;                 // 可否拖动（默认继承 nodesDraggable）
  selectable?: boolean;
  connectable?: boolean;
  deletable?: boolean;
  dragHandle?: string;                 // 只有带该 class 的子元素可拖动
  width?: number; height?: number;     // 显式尺寸（一般由 measured 自动填）
  initialWidth?: number; initialHeight?: number; // 初始尺寸（无 DOM 时用）
  parentId?: string;                   // 父节点 id（子流）
  zIndex?: number;
  extent?: 'parent' | [[x1,y1],[x2,y2]] | null;  // 移动边界
  expandParent?: boolean;              // 拖到父边缘自动扩父
  origin?: [number, number];           // 坐标原点（默认 [0,0] 左上）
  ariaLabel?: string;
  measured?: { width?: number; height?: number }; // ResizeObserver 实测尺寸
  style?: CSSProperties;               // react 包扩展：容器样式
  className?: string;                  // react 包扩展
};
```

**内部形态 InternalNode**（用户节点经 `adoptUserNodes` 包装，源码 packages/system/src/utils/store.ts，已核实）：
```ts
type InternalNode = Omit<Node, 'measured'> & {
  measured: { width?: number; height?: number };
  internals: {
    positionAbsolute: XYPosition;   // 绝对坐标（含父节点偏移后的最终渲染位置）
    z: number;                      // 计算后的层级
    userNode: Node;                 // 指向用户原始对象（引用优化，避免每次重建）
    handleBounds?: { source: Handle[] | null; target: Handle[] | null }; // 测量的 Handle 位置
    bounds?: NodeBounds;
  };
};
```

## 4.2 Edge 数据结构（packages/system/src/types/edges.ts，已核实）

```ts
type Edge = {
  id: string;
  type?: string;                    // edgeTypes 注册的 key，缺省 'default'(Bezier)
  source: string;                   // 源节点 id
  target: string;                   // 目标节点 id
  sourceHandle?: string | null;     // 多 Handle 时指定起点 Handle id
  targetHandle?: string | null;
  animated?: boolean;               // 虚线流动动画
  hidden?: boolean;
  deletable?: boolean; selectable?: boolean;
  data?: EdgeData;                  // 业务数据
  selected?: boolean;
  markerStart?: EdgeMarkerType; markerEnd?: EdgeMarkerType;  // 箭头
  zIndex?: number;
  interactionWidth?: number;        // 隐形加宽点击路径
  label?: string;                   // react 包扩展（EdgeText 用）
};
```

## 4.3 模型与渲染分离

- **用户侧状态**：`nodes`/`edges` 是纯 JSON 数据数组。两种模式（文档 "Uncontrolled Flow" + 源码 initialState.ts）：
  - 受控：`<ReactFlow nodes={nodes} edges={edges} onNodesChange={...} onEdgesChange={...} onConnect={...} />`，配合 `useNodesState(initial)` / `useEdgesState(initial)`（内部就是 `useState` + `applyNodeChanges`，源码 useNodesEdgesState.ts 已核实）；
  - 非受控：`defaultNodes`/`defaultEdges`，库内部自管，用 `useReactFlow().setNodes()` 等修改。
- **内部 store（zustand）**：`createWithEqualityFn<ReactFlowState>`（packages/react/src/store/index.ts，已核实）。关键状态：`nodes`（用户数组副本）、`nodeLookup: Map<id, InternalNode>`、`parentLookup: Map<parentId, Map<id, InternalNode>>`、`edges`、`edgeLookup`、`connectionLookup`（nodeId→连接索引，供 `useNodeConnections`）、`transform: [x, y, zoom]`、`connection`（连线进行中状态机）。
- **变更流（change 模型）**：所有交互不直接改节点对象，而是产生 `NodeChange`/`EdgeChange`（`position`/`dimensions`/`select`/`remove`/`add`/`replace` 联合类型，packages/system/src/types/changes.ts）→ `triggerNodeChanges` → 内部 `applyNodeChanges(changes, nodes)` 出新数组 + 回调 `onNodesChange` 让用户同步自己的 state（源码 store/index.ts 已核实）。这是 React Flow 实现受控/非受控双模式的关键设计。
- **渲染订阅**：`NodeRenderer` 只订阅可见 nodeId 列表；每个 `NodeWrapper` 用 zustand selector 订阅自己节点的引用，拖动时只有被拖节点重渲染（NodeRenderer/index.tsx 注释明说该设计动机，已核实）。
- **Hook 层**：`useStore(selector)`（zustand 选择器）、`useNodes()`/`useEdges()`/`useNodesData(id)`/`useNodeConnections()`/`useHandleConnections()`/`useInternalNode(id)`、`useReactFlow()`（实例方法）、`useViewport()`、`useKeyPress()`、`useOnSelectionChange()` 等（全部在 packages/react/src/hooks/，已核实 index.ts 导出清单）。

## 4.4 序列化格式

- `useReactFlow().toObject()` 返回（源码 useReactFlow.ts，已核实）：
```ts
{ nodes: Node[], edges: Edge[], viewport: { x: number; y: number; zoom: number } }
```
即「节点 + 边 + 视口」三件套，直接 `JSON.stringify` 可持久化；加载时 `setNodes(json.nodes)` + `setEdges(json.edges)` + `setViewport(json.viewport)`。类型为 `ReactFlowJsonObject`。官方 "Save and Restore" 示例即此模式。

## 4.5 执行引擎

**无**。React Flow 不执行节点逻辑、不传递数据、不做拓扑排序——数据在节点间如何流动完全由用户层决定（官方 Computing Flows 教程用 `useNodesData` 订阅上游节点 data 实现响应式计算）。

## 4.6 关键源码文件路径（monorepo，main 分支，已逐一核实存在）

```
packages/react/src/
  container/ReactFlow/index.tsx        # <ReactFlow /> 主组件：全部 props 默认值（deleteKeyCode='Backspace' 等）
  container/GraphView/index.tsx        # 渲染骨架：FlowRenderer > Viewport > EdgeRenderer/NodeRenderer/ConnectionLine
  container/NodeRenderer/index.tsx     # 只订阅可见 nodeId，渲染 NodeWrapper 列表
  container/EdgeRenderer/index.tsx     # 边渲染（SVG）
  components/NodeWrapper/index.tsx     # 节点容器：class/transform/选择/键盘/拖拽/注入 NodeProps
  components/Handle/index.tsx          # <Handle />：pointerdown 起连、class 状态机、onConnect 落边
  components/Edges/BezierEdge.tsx 等   # Bezier/Straight/Step/SmoothStep/SimpleBezier/BaseEdge/EdgeText
  hooks/useReactFlow.ts                # ReactFlowInstance：getNodes/toObject/updateNodeData/fitView...
  hooks/useNodesEdgesState.ts          # useNodesState/useEdgesState
  hooks/useVisibleNodeIds.ts           # onlyRenderVisibleElements 视口裁剪选择器
  hooks/useStore.ts / useNodes.ts / useNodesData.ts / useNodeConnections.ts ...
  store/index.ts                       # zustand store：setNodes/updateNodeInternals/triggerNodeChanges
  store/initialState.ts                # 初始状态 + fitView 首帧计算
  types/nodes.ts / types/edges.ts / types/general.ts / types/instance.ts / types/changes.ts
  utils/changes.ts                     # applyNodeChanges/applyEdgeChanges
  utils/edges.ts                       # addEdge/reconnectEdge
  additional-components/               # MiniMap/Controls/Background/Panel/NodeToolbar/NodeResizer
packages/system/src/                   # 框架无关核心（Svelte Flow 共用）
  types/nodes.ts / edges.ts / handles.ts / general.ts / utils.ts / changes.ts
  utils/store.ts                       # adoptUserNodes/updateNodeInternals/handleExpandParent/updateConnectionLookup
  utils/graph.ts                       # getNodesInside(视口裁剪)/getOutgoers/fitViewport/getElementsToRemove
  utils/dom.ts                         # getDimensions/getHandleBounds（Handle 测量）
  xyhandle/                            # 连线交互核心 XYHandle（pointer 追踪/吸附/校验/onConnect）
  xydrag/                              # 节点拖拽（d3-drag 封装）
  panzoom/                             # 缩放平移（d3-zoom 封装）
```

---

# 5. 可以学习复用之处

## 5.1 节点渲染与样式
- **学到了**：节点 = 用户组件 + 库提供的透明容器（容器管定位/选中/拖拽，组件只管内容）；容器类名按状态拼接（`selected`/`dragging`/`draggable`…）；尺寸用 ResizeObserver 测量并回写数据模型。
- **怎么用**：nodeflow-ui 采用「NodeWrapper 容器 + 用户注册组件」双层结构；给容器预留 `--xy-*` CSS 变量做主题；自定义节点一律要求用户 memo 化并在模块顶层注册 `nodeTypes`。

## 5.2 端口与连线
- **学到了**：Handle 是带 `data-handleid/nodeid/handlepos` 的普通 div，位置由 CSS 类 `react-flow__handle-{position}` 决定；连线合法性状态（`connecting`/`valid`）以类名暴露给 CSS；边的挂接靠 `sourceHandle`/`targetHandle` id 精确匹配；连线路径计算抽成纯函数（getBezierPath 等）。
- **怎么用**：端口组件独立于节点组件渲染（可嵌套在自定义节点内），交互事件从节点冒泡链路中隔离出来；路径几何计算放 framework-free 的 utils 模块，便于测试与复用；用隐形加宽 path 提升点击命中率。

## 5.3 画布交互
- **学到了**：拖拽/缩放交给成熟库（d3-drag/d3-zoom）而不是手写 pointer 事件；所有修饰键（框选 Shift、多选 Ctrl/Cmd、平移 Space）做成可配置 keyCode props；交互产生的是「变更描述」而非直接改状态。
- **怎么用**：nodeflow-ui 可直接借鉴 keyCode 配置体系与「change 事件流」设计；实现拖拽创建节点（onDrop + `screenToFlowPosition()`）与连线吸附（`connectionRadius` 默认 20、`reconnectRadius` 默认 10）。

## 5.4 图模型与序列化
- **学到了**：用户数据（Node/Edge 纯 JSON）与内部渲染数据（InternalNode + Map 索引 + positionAbsolute 缓存）分离，用户对象引用被保留（`internals.userNode`）以跳过无谓重建；序列化格式固定为 `{nodes, edges, viewport}`，加载是逆操作。
- **怎么用**：nodeflow-ui 定义 `FlowDocument = { nodes, edges, viewport }` 作为保存/导入/版本迁移的单一格式；内部维护 `Map<id, InternalNode>` + `parentLookup` + `connectionLookup` 三个索引替代数组遍历。

## 5.5 性能优化
- **学到了**：① 视口裁剪：`onlyRenderVisibleElements` 开启后，用 `getNodesInside(nodeLookup, viewportRect, transform)` 只渲染视口内节点（transform 反算 + 矩形相交检测，源码 graph.ts 已核实）；② 渲染器只订阅 nodeId 列表、每个节点组件单独订阅自己的对象引用，拖动时其他节点不重渲染；③ 组件/函数/对象全部 memo/useCallback/useMemo；④ 用 hidden 属性折叠大子树而非卸载；⑤ 减少节点样式的阴影/渐变/动画复杂度。
- **怎么用**：nodeflow-ui 默认开启「仅渲染可见区域」，并把「节点 id 列表」与「节点对象」分成两个 store 字段，保证缩放平移时只更新 transform 而节点组件不重渲染。

## 5.6 扩展机制
- **学到了**：类型注册表模式——`nodeTypes: Record<string, ComponentType<NodeProps>>`、`edgeTypes` 同理；`isValidConnection`（全局或 Handle 级）做连线校验；`defaultEdgeOptions` 给新边统一默认样式；`connectionLineComponent` 可整体替换连线预览。
- **怎么用**：nodeflow-ui 把「注册表」作为一等公民：节点/边/端口全部按 type 注册，序列化时 type 字符串进 JSON、加载时按注册表还原组件（运行时若缺失某 type，提供兜底「未知节点」组件而非崩溃，React Flow 用 onError('003') 处理）。

---

# 6. node 实现思路模板（TypeScript 骨架，参照 React Flow 真实 API）

> 以下为 nodeflow-ui 的 6 子模块实现骨架。类型签名对齐 `@xyflow/react` 的公开 API（Node/Edge/Handle/NodeProps/Connection/addEdge/applyNodeChanges/toObject 等均为真实名称）。

## ① Node 定义（类型注册 + data schema）

```ts
// types/node.ts —— 数据模型（纯 JSON，可序列化）
export type XYPosition = { x: number; y: number };

export interface Node<Data extends Record<string, unknown> = Record<string, unknown>, Type extends string = string> {
  id: string;
  type: Type;                                   // 注册表 key
  position: XYPosition;                         // 相对父节点的坐标
  data: Data;                                   // 业务数据 schema（按节点类型泛型约束）
  parentId?: string;                            // 子流
  extent?: 'parent' | [[number, number], [number, number]] | null;
  selected?: boolean;
  hidden?: boolean;
  measured?: { width?: number; height?: number }; // 渲染后回填
  // ... 其余可选：draggable/selectable/deletable/zIndex/origin/expandParent
}

// 类型注册表：type -> 组件 + data schema（schema 用于节点库生成表单）
export interface NodeDefinition<D = Record<string, unknown>> {
  component: React.ComponentType<NodeProps<D>>; // 渲染入口
  schema?: { [key: string]: FieldSpec };         // data 字段描述（label/type/default）
  defaultSize?: { width: number; height: number };
}
export const nodeRegistry = new Map<string, NodeDefinition>();
export function registerNode<D>(type: string, def: NodeDefinition<D>) { nodeRegistry.set(type, def as NodeDefinition); }
// 渲染时按 node.type 查表；查不到则渲染 UnknownNode 兜底（参考 React Flow onError('003') 行为）
```

## ② 端口 / Handle

```tsx
// components/Handle.tsx —— 参照 @xyflow/react 的 HandleProps
export type HandleType = 'source' | 'target';
export enum Position { Left = 'left', Top = 'top', Right = 'right', Bottom = 'bottom' }

export interface HandleProps {
  type?: HandleType;                    // 默认 'source'
  position?: Position;                  // 默认 Top；决定默认挂接方向
  id?: string | null;                   // 同类型多端口时必须唯一
  isConnectable?: boolean;
  isValidConnection?: (conn: Connection) => boolean; // 端口级校验
  onConnect?: (conn: Connection) => void;
  style?: React.CSSProperties;
  children?: React.ReactNode;           // 自定义端口外观
}

export function Handle({ type = 'source', position = Position.Top, id, ... }: HandleProps) {
  const nodeId = useNodeId();                       // 从 NodeContext 取当前节点 id
  const { startConnection } = useConnectionManager();
  return (
    <div
      className={`nf-handle nf-handle-${position} ${type} nodrag`}
      data-handleid={id ?? null}
      data-nodeid={nodeId}
      data-handlepos={position}
      onPointerDown={(e) => startConnection({ e, nodeId, handleId: id ?? null, type })}
    >
      {children}
    </div>
  );
}
// 要点：Handle 由节点内测量（getBoundingClientRect + ResizeObserver）写入 node.measured.handles，
// 边的起终点坐标 = 该 Handle 的绝对坐标（父节点偏移后），参照 React Flow getHandleBounds。
// Edge 通过 sourceHandle / targetHandle 与 Handle id 精确匹配（多端口场景）。
```

## ③ 数据流（节点间数据传递）

```ts
// React Flow 无执行引擎；官方模式 = 图结构存 store + 订阅驱动计算。
// 参照其 useNodesData / useNodeConnections 思路：

// store/nodes.ts —— zustand store（React Flow 内部同样用 zustand）
interface FlowState {
  nodes: Node[]; edges: Edge[];
  nodeLookup: Map<string, InternalNode>;   // 渲染索引（含 positionAbsolute/measured）
  edgeLookup: Map<string, Edge>;
  connectionLookup: Map<string, Connection[]>; // nodeId-type-handleId -> 连接，供端口订阅
  addEdge: (conn: Connection) => void;
  updateNodeData: (id: string, patch: Partial<Data>) => void;
}
export const useFlowStore = create<FlowState>()((set, get) => ({ /* ... */ }));

// 节点组件内订阅上游数据（参照 useNodesData）：
export function useNodesData<T = unknown>(nodeId: string): { data: T } | undefined {
  return useFlowStore((s) => s.nodeLookup.get(nodeId)?.data as T);
}
// 连边建立（onConnect）时：addEdge(conn) 并触发该 target 节点的重算
// 节点执行：registerNode 的 def.execute?.(data, inputs) 由用户层实现，UI 只负责调度（可选）
```

## ④ 渲染（自定义节点组件入口）

```tsx
// 参照 NodeProps（React Flow 注入的 props 清单）：
export interface NodeProps<D = Record<string, unknown>> {
  id: string;
  data: D;
  type: string;
  selected: boolean;
  dragging: boolean;
  isConnectable: boolean;
  positionAbsoluteX: number;  // 含父偏移的最终坐标（由容器计算后注入）
  positionAbsoluteY: number;
  // ...
}

// 容器组件（参照 NodeWrapper）：定位 + 状态类 + 注入 props
export function NodeShell({ node, children }: { node: InternalNode; children: (p: NodeProps) => ReactNode }) {
  const { x, y } = node.internals.positionAbsolute;
  return (
    <div
      className={cx('nf-node', `nf-node-${node.type}`, { selected: node.selected, dragging: node.dragging })}
      style={{ transform: `translate(${x}px, ${y}px)`, zIndex: node.internals.z, width: node.measured?.width, height: node.measured?.height }}
      data-id={node.id}
    >
      {children({ id: node.id, data: node.data, type: node.type, selected: !!node.selected, /* ... */ })}
    </div>
  );
}
// selected 态：容器 class（CSS .nf-node.selected 描边/阴影）；hover 态直接用 CSS :hover。
// 节点组件由用户写：function MyNode({ data, selected }: NodeProps<MyData>) { return <div>...</div> }
// 官方实践：React.memo 包裹；表单类子元素加 nodrag class 防误拖。
```

## ⑤ 交互

```ts
// 5a. 拖拽创建（节点库 -> 画布）：参照官方 Drag & Drop 示例
// onDragOver: e.preventDefault(); e.dataTransfer.dropEffect = 'move'
// onDrop:
const dropNode = (e: React.DragEvent) => {
  const type = e.dataTransfer.getData('application/nf-node-type');
  const position = screenToFlowPosition({ x: e.clientX, y: e.clientY }); // 屏幕坐标 -> 画布坐标
  addNodes([{ id: genId(), type, position, data: createDefaultData(type) }]);
};

// 5b. 连线（起连 -> 吸附 -> 校验 -> 落边）：参照 XYHandle 状态机
type Connection = { source: string; sourceHandle: string | null; target: string; targetHandle: string | null };
// 起连：Handle onPointerDown -> 记录 from（nodeId/handleId/type/位置），进入 connecting 状态
// 吸附：pointermove 时遍历可见节点 handleBounds，距离 < connectionRadius(20) 判定悬停目标，
//       Strict 模式下校验 from.type !== to.type（source->target）
// 校验：isValidConnection?.(conn)（全局/Handle 级），合法则目标 Handle 加 valid 类
// 落边：pointerup -> 构造 Connection -> addEdge(conn)（参照 addEdge 工具：id = `${source}-${sourceHandle}-${target}-${targetHandle}`）
// 画布上实时画预览线：getBezierPath(sourceX, sourceY, ..., targetX, targetY) 生成 path
```

## ⑥ 序列化（JSON 保存/加载 + type->组件映射）

```ts
// 保存：参照 toObject() 的输出形状
export interface FlowDocument {
  nodes: Node[];
  edges: Edge[];
  viewport: { x: number; y: number; zoom: number };
}
export function serializeFlow(): FlowDocument {
  const { nodes, edges, viewport } = useFlowStore.getState();
  return { nodes: structuredClone(nodes), edges: structuredClone(edges), viewport };
}
// 注意：序列化前剔除运行时字段（measured/internals/selected/dragging），只保留用户数据
// （React Flow toObject 返回用户节点副本，含 measured，但推荐业务层自行清洗）

// 加载：
export async function deserializeFlow(doc: FlowDocument) {
  validateDocument(doc);                       // 版本号 + schema 校验
  const nodes = doc.nodes.map((n) => ({
    ...n,
    type: nodeRegistry.has(n.type) ? n.type : 'unknown', // type->组件映射失败时兜底
    data: applySchemaDefaults(n.type, n.data), // data 按 schema 补默认值（迁移/兼容）
  }));
  setNodes(nodes); setEdges(doc.edges); setViewport(doc.viewport);
}

// 核心原则（全部来自 React Flow 真实设计）：
// 1) 文档只存 type 字符串，组件在加载时经注册表还原 —— 组件与数据解耦，可跨环境迁移
// 2) 交互修改一律走 change 流（position/dimensions/select/remove），便于 undo/redo 与同步
// 3) 用户 state（nodes/edges 数组）与内部索引（nodeLookup/edgeLookup/connectionLookup）分离
// 4) 坐标换算只有两个函数：flowToScreenPosition / screenToFlowPosition（基于 viewport x/y/zoom）
```

---

# 信息来源（全部已联网核实）

**官网 / 文档（reactflow.dev）**
- https://reactflow.dev/ —— 首页（定位、37.9K stars、12.57M 周下载、MIT、`npm install @xyflow/react`、版本 12.11.2/2026-07-06）
- https://reactflow.dev/learn/customization/custom-nodes —— 自定义节点（nodeTypes 注册、NodeProps、memo 建议）
- https://reactflow.dev/learn/customization/handles —— Handle（type/position/id、多 Handle、动态 Handle + useUpdateNodeInternals、visibility:hidden、connecting/valid 类）
- https://reactflow.dev/learn/layouting/sub-flows —— 子流（parentId、extent:'parent'、父节点顺序、边渲染层级）
- https://reactflow.dev/learn/advanced-use/performance —— 性能（memo、useStore 选择器、hidden 折叠、样式简化）
- https://reactflow.dev/learn/advanced-use/state-management —— zustand 集成（内部用 zustand、updateNodeColor 模式、nodrag 类）

**GitHub / 源码（raw.githubusercontent.com/xyflow/xyflow/main/...，均返回 200 已核实）**
- https://raw.githubusercontent.com/xyflow/xyflow/main/README.md —— monorepo 说明（@xyflow/react、reactflow v11、@xyflow/svelte、@xyflow/system）、MIT、快速上手代码
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/index.ts —— 公开 API 全量导出清单（ReactFlow/Handle/useNodesState/useReactFlow/addEdge/applyNodeChanges/getBezierPath…）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/container/ReactFlow/index.tsx —— 主组件全部 props 与默认值（deleteKeyCode='Backspace'、selectionKeyCode='Shift'、panActivationKeyCode='Space'、multiSelectionKeyCode 平台判断、minZoom 0.5/maxZoom 2、onlyRenderVisibleElements…）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/container/GraphView/index.tsx —— 渲染骨架（EdgeRenderer/NodeRenderer/ConnectionLine/Viewport）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/container/NodeRenderer/index.tsx —— 节点列表渲染与订阅优化设计说明
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/components/NodeWrapper/index.tsx —— 节点容器（类名、transform、键盘、NodeProps 注入、builtinNodeTypes）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/components/Handle/index.tsx —— Handle 组件源码（class 状态机、XYHandle.onPointerDown、addEdge 落边）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/components/Edges/BezierEdge.tsx —— 内置边（getBezierPath + BaseEdge）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/hooks/useReactFlow.ts —— ReactFlowInstance（toObject 返回 {nodes, edges, viewport}、getNodes、updateNodeData、deleteElements…）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/hooks/useNodesEdgesState.ts —— useNodesState/useEdgesState 实现
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/hooks/useVisibleNodeIds.ts —— 视口裁剪选择器（getNodesInside）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/store/index.ts —— zustand store（setNodes/adoptUserNodes/triggerNodeChanges/updateNodeInternals）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/store/initialState.ts —— 初始状态（connectionRadius:20、snapGrid:[15,15]、ConnectionMode.Strict、defaultEdgeOptions 等）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/react/src/types/nodes.ts —— react 包 Node 类型（style/className/BuiltInNode）
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/types/nodes.ts —— NodeBase/InternalNodeBase/NodeProps/NodeOrigin 全字段
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/types/edges.ts —— EdgeBase 全字段、ConnectionLineType、MarkerType
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/types/handles.ts —— Handle 类型与 HandleProps
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/types/general.ts —— Connection/ConnectionMode/Viewport/PanOnScrollMode/OnConnect/IsValidConnection/ConnectionState
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/types/utils.ts —— Position 枚举/XYPosition/CoordinateExtent
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/utils/store.ts —— adoptUserNodes/updateNodeInternals/handleExpandParent/updateConnectionLookup/calculateChildXYZ
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/src/utils/graph.ts —— getNodesInside（视口裁剪算法）/getOutgoers/getIncomers/fitViewport/getElementsToRemove/calculateNodePosition
- https://raw.githubusercontent.com/xyflow/xyflow/main/packages/system/package.json —— 依赖（d3-drag/d3-zoom/d3-selection/d3-interpolate，MIT，@xyflow/system v0.0.79）

**标注「待核实」事项**
- 全选快捷键（如 Ctrl+A）是否为库内置（官方 Copy & Paste 示例为用户实现，本次未在源码中确认内置全选）
- GitHub star 数（37.9K）为官网首页标注值，未用 GitHub API 二次核对（API 匿名限流）
