# Vue Flow 深度调研（nodeflow-ui 设计参考）

> 调研时间：2026-03（所有数据以文末「信息来源」URL 核实为准；官网文档版本 v1.48.2）
> 调研对象：Vue Flow 1.48.x（npm `@vue-flow/core@1.48.2`，GitHub master 分支，monorepo）
> 注意：仓库已重构为 monorepo，核心包源码路径是 `packages/core/src/...`（早期 1.x 版本曾是 `packages/vue/src/...`，现不存在）

---

# 1. 项目概览

**一句话定位**：Vue Flow 是「Vue 3 生态的 React Flow」——一个高度可定制的 Vue 3 流程图组件库，提供开箱即用的缩放平移、元素拖拽、多选、自定义节点/边，以及 MiniMap、Controls、Background 等附加组件，用于快速构建 DAG 图、工作流编辑器、数据流可视化应用。

**技术栈**（已核实）：
- 框架：Vue 3（Composition API + `<script setup>`，peerDependencies `vue ^3.3.0`；**不支持 Vue 2**）
- 语言：全 TypeScript（对外暴露完整 `.d.ts`）
- 渲染方式：**混合 DOM + SVG**——节点是 HTML `<div>`（CSS `transform: translate(x,y) scale(zoom)` 定位），边是 SVG `<path>`（每条边一个 `<svg>`），背景是 SVG pattern（`@vue-flow/background` 提供 dots / lines 两种内置图案）
- 运行时依赖：`d3-drag`、`d3-zoom`、`d3-selection`、`d3-interpolate`（缩放平移底层）、`@vueuse/core`（工具函数）
- 构建：pnpm workspace + turborepo + Vite；文档站 VitePress（vueflow.dev）
- 附加包（monorepo `packages/`）：`@vue-flow/background`、`@vue-flow/controls`、`@vue-flow/minimap`、`@vue-flow/node-resizer`、`@vue-flow/node-toolbar`、`@vue-flow/pathfinding-edge`

**许可与社区**（2026-03 核实）：
- License：MIT（Copyright © 2021-present Burak Cakmakoglu）
- GitHub `bcakmakoglu/vue-flow`：**6.8k stars** / 406 forks / 43 watching / 3,857 commits，master 分支
- 维护状态：活跃，持续发版（npm 最新 `@vue-flow/core@1.48.2`；changelog 页存在）
- 知名用户：n8n（开源工作流自动化平台）、Kestra（开源编排平台）——官网 Showcase 列出
- 社区：Discord（discord.gg/rwt6CBk4b5）、GitHub Discussions
- 定位说明：Vue Flow 是 React Flow 的 Vue 移植（README 明确致谢 Webkid/React Flow），API 与 React Flow 高度同构

**URL 清单**：
- 仓库：https://github.com/bcakmakoglu/vue-flow
- 官网/文档：https://vueflow.dev（Guide / Examples / TypeDocs）
- npm：https://www.npmjs.com/package/@vue-flow/core
- 在线沙箱：https://new.vueflow.dev/js 、https://new.vueflow.dev/ts

---

# 2. 节点流设计风格

## 2.1 节点外观

- **默认三态节点**（内置 `type: 'default' | 'input' | 'output'`，见 `theme-default.css`）：
  - 统一形态：`padding: 10px`、`border-radius: 3px`、固定宽 150px、`font-size: 12px`、居中文字、1px 实线边框
  - 语义色（CSS 变量 `--vf-node-color` / `--vf-handle` / `--vf-box-shadow`）：input 蓝 `#0041d0`、default 深灰 `#1a192b`、output 粉红 `#ff0072`
  - 交互态：`hover` 投影 `0 1px 4px 1px rgba(0,0,0,.08)`；`selected`/`:focus` 换 1px 边框 + `box-shadow: 0 0 0 0.5px` 描边
- **自定义节点**：用户自定义节点**没有任何默认样式**（需自写 CSS，官方示例 `.vue-flow__node-custom { background:#9CA8B3; ... }`）；节点根元素 class 由 `vue-flow__node` + `vue-flow__node-<type>` 组成，便于按类型写样式
- **节点 DOM 结构**（`NodeWrapper.ts` 渲染，已核实源码）：
  ```html
  <div class="vue-flow__node vue-flow__node-default [draggable|selected|selectable|parent]"
       style="transform: translate(x,y); z-index; visibility; pointer-events; ..."
       data-id="1" tabindex role aria-label>
    <CustomNodeComponent :id :type :data :selected :dragging :connectable ... />
  </div>
  ```
- **尺寸与样式可配**：节点 `width`/`height`（数字 px 或带单位字符串，也支持函数）、`class`/`style`（对象或回调 `(node) => ...`）、`hidden`、`zIndex`、`dragHandle`（CSS 选择器指定拖拽把手）
- **节点内滚动/输入控件**：`noWheelClassName`（默认 `nowheel`）让节点内滚轮滚动不触发画布缩放；`noDragClassName`（默认 `nodrag`）让节点内 input/button 不被拖拽吞掉

## 2.2 端口样式（Handle）

- **Handle 即端口**：`<Handle>` 组件是 `@vue-flow/core` 导出的 div 包装组件（`Handle.vue`），提供起连事件绑定
- **位置**：`Position.Top / Right / Bottom / Left` 四边，通过 CSS `position: absolute` 定位在节点边中点；**默认样式**（`theme-default.css`）：6×6px 圆点、`background: var(--vf-handle)`、1px 白边、`border-radius: 100%`
- **类型**：`type: 'source' | 'target'`；节点级快捷位置 `sourcePosition` / `targetPosition` 属性控制内置节点 handle 位置
- **多 Handle**：数量不限；同一节点同类型多 Handle 时**每个必须有唯一 `id`**；边通过 `sourceHandle`/`targetHandle`（id 字符串）引用；不传 id 时默认取该类型第一个 handle
- **手动微调位置**：handle 是 absolute 定位的 div，可包在 `position: relative` 容器里对齐，也可用 style（`top/bottom/left/right`）手工摆放（同一侧多个 handle 需自己错开）
- **隐藏技巧**：官方明确「不能用 v-if/v-show 移除 handle（会破坏边的计算），只能 `style="opacity: 0"`」
- **连接能力控制**：`connectable` 接受 `boolean | number（最大连接数）| 'single' | (node, connectedEdges) => boolean` 函数；`connectableStart` / `connectableEnd` 分别控制「能否从此起连 / 能否接到此」
- **连线校验**：`isValidConnection(connection, { edges, nodes, sourceNode, targetNode }) => boolean`（`ValidConnectionFunc`，可放在 Handle 或画布级）；全局 `ConnectionMode.Loose`（默认，允许 source→source 任意连接）/ `ConnectionMode.Strict`（只允许 source→target）
- **动态增删 Handle**：`updateNodeInternals(ids?)`（store action 或自定义节点 `emits('updateNodeInternals')`）强制重算 handle bounds；1.x 起挂载时自动尝试挂接，多数场景无需手动调用
- **handle bounds 数据**：`HandleElement = { id, position, type, nodeId, x, y, width, height }`，存在 `node.handleBounds.source / target` 数组里，是边端点坐标计算的依据（由 `getHandleBounds` 从 DOM getBoundingClientRect 计算）

## 2.3 连线样式

- **内置四种边类型**（`type` 字段）：`default`（**贝塞尔曲线**，默认）、`step`（直角台阶）、`smoothstep`（圆角台阶，`pathOptions: { offset, borderRadius }`）、`straight`（直线）
- **端点锚定**：边从 handle 中心出发，handle 的 `position` 决定边的弯向（如 source 在 Bottom 则贝塞尔先向下弯）
- **路径生成纯函数**（`components/Edges/utils/`）：`bezier.ts`、`simple-bezier.ts`、`smoothstep.ts`、`straight.ts`，输出 SVG path 字符串；贝塞尔支持 `pathOptions.curvature` 调弯曲度（`BezierPathOptions`）
- **动画**：`animated: true` 边启用流动虚线动画（`vue-flow__edge-path` 的 stroke-dasharray 动画，class `animated`）
- **箭头**：`markerStart` / `markerEnd`，类型 `MarkerType.Arrow | ArrowClosed` 或自定义字符串/对象（`EdgeMarker { type, color, width, height, markerUnits, orient, strokeWidth }`）；SVG `<marker>` 定义在 `EdgeRenderer/MarkerDefinitions.vue` + `MarkerSymbols.vue`
- **标签**：`label`（字符串或 VNode/组件），`EdgeText.vue` 渲染（默认 10px、白底 `edge-textbg`），`EdgeLabelOptions` 配 `labelStyle / labelShowBg / labelBgStyle / labelBgPadding / labelBgBorderRadius`
- **点击命中区**：`interactionWidth`（默认 2px，`BaseEdge` 在可见 path 上叠一条透明宽 path 做命中检测）；`style`/`class` 支持对象或回调
- **可更新边**：`updatable: boolean | 'source' | 'target'`（或全局 `edgesUpdatable`），拖动边端点重新连接（`EdgeAnchor.ts`）；全局 `elevateEdgesOnSelect` 选中时抬高层级
- **连接线（起连时的临时线）**：`ConnectionLine` 组件，默认走贝塞尔样式，可用 `connectionLineStyle` / `connectionLineOptions` 或自定义组件替换（官方 Custom Connection Line 示例）

## 2.4 画布交互

- **缩放平移**：d3-zoom 驱动，`zoomOnScroll / zoomOnPinch / zoomOnDoubleClick / panOnScroll / panOnDrag / panActivationKeyCode / zoomActivationKeyCode` 等开关与修饰键配置；`preventScrolling` 防页面滚动；`fitViewOnInit` 初始自适应；Controls 组件提供 +/−/fit 按钮
- **拖拽**：节点默认可拖（`nodesDraggable` 全局 / `draggable` 节点级）；`snapToGrid` + `snapGrid: [x, y]` 网格吸附；`nodeDragThreshold` 拖拽触发阈值；`selectNodesOnDrag` 拖拽中选中；`dragHandle` 限定拖拽把手；`extent`（`CoordinateExtent` / `'parent'` / `CoordinateExtentRange`）限制移动范围（clamp 实现）；`expandParent` 拖子节点时自动扩父节点
- **框选/多选**：框选矩形（`vue-flow__selection` 虚线框）、点击多选（`selectionKeyCode` / `multiSelectionKeyCode` 默认 Shift / Meta）、`elementsSelectable`、`elevateNodesOnSelect` 选中置顶（zIndex +1000）
- **自动平移**：`autoPanOnConnect` / `autoPanOnNodeDrag`，连线或拖拽靠近画布边缘时自动滚动（`utils/autopan.ts`）
- **辅助线/对齐线**：**无内置**。官方示例「Helper Lines」（vueflow.dev/examples/helper-lines.html）演示如何手写（监听 node drag + 坐标比对），需要自实现
- **快捷键**：内置 A11y 键盘导航——`enter/space` 选中节点、方向键移动选中节点（shift 加速）、`delete` 删除、`escape` 取消；可配 `deleteKeyCode`（删除键）、`disableKeyboardA11y` 关闭；`useKeyPress` composable 可自定义按键监听
- **右键/事件**：节点/边/画布全套事件（click / dblclick / contextmenu / mouseenter / mouseleave / mousemove / drag / dragstart / dragstop），组件上用 kebab-case（`@node-click`），composable 上用 `onNodeClick` 等
- **连线交互**：从 handle 拖出临时连接线 → 悬停目标 handle 高亮（`connectionindicator` class）→ 校验通过生成边；`connectOnClick`（点击 handle 起连）、`autoConnect` 自动补边
- **无障碍**：A11y 组件（`A11yDescriptions`）提供 aria-live 提示与键盘完整导航

---

# 3. 相关方向设计

| 方向 | Vue Flow 的做法 |
| --- | --- |
| **子流 / 子图** | 无独立 SubFlow 概念，官方用**嵌套节点**实现（Nested Nodes 示例明确说 "nested nodes (or even nested flows)"）：父节点渲染子节点（子节点 position 相对父节点），`computedPosition` 递归叠加（`getXYZPos`）；官网展示页称 "supports creating nested nodes and nested graphs out-of-the-box" |
| **父子节点（parentNode）** | 原生支持。子节点加 `parentNode: <父id>`；父节点自动得 `isParent` 标志；移动父节点子节点跟随（`NodeWrapper` watch `parentNode.computedPosition` 重算子节点 `computedPosition`）；`removeNodes(ids, removeConnectedEdges=true, removeChildren=false)` 可递归删子节点；`isParentSelected` 递归判断父选中态 |
| **分组 / 容器自动扩缩** | 容器扩缩两招：① `extent: 'parent'` 把子节点限制在父节点内（含 padding 的 `CoordinateExtentRange`）；② `expandParent: true` 拖拽子节点到边界时自动扩展父节点尺寸（`NodeResizer` 组件可交互调整节点大小） |
| **节点折叠** | **无内置折叠组件/API**。生态通用做法（与 React Flow 一致）：`hidden: true` 隐藏子节点 + 自定义节点按钮切换（折叠不内置，需自实现；官方示例列表无 collapse 示例，已核实） |
| **运行状态展示** | **无内置执行引擎/状态机**。官方范式：状态放 `data`（`updateNodeData` / `useNodesData` 响应式订阅），渲染层按 `data.status` 切换样式；Math Operation 示例演示数据流写法 |
| **MiniMap** | 独立包 `@vue-flow/minimap`（v1.5.4），右下角小地图；`MiniMapNode` 组件可完全自定义节点缩略样式 |
| **属性面板** | **不支持内置**。Vue Flow 只管画布；官方做法是外部组件 + `useVueFlow` 的 `onNodeClick`/`onNodeDragStop`/`updateNodeData` 同步（Sidebar/Toolbar 模式在官方文档多处出现） |
| **节点库（palette）** | **无内置 palette 组件**（不像 X6 Stencil）。官方 Drag & Drop 示例演示标准做法：HTML5 drag 把节点元数据拖到画布，`screenToFlowCoordinate` 换算坐标，`addNodes` 入图 |
| **其他方向** | 撤销重做：**无内置**（靠 `v-model:nodes/edges` + changes 流自行实现）；多画布实例：`useVueFlow({ id })` 隔离 store（Multiple Flows 示例）；Pinia 集成：官方示例（pinia.html） |

---

# 4. 数据模型与核心架构

## 4.1 图数据模型（Node / Edge / Handle）

**Node**（`types/node.ts`，泛型 `Node<Data, CustomEvents, Type>`）核心字段：
- `id: string`（必填唯一）、`position: { x, y }`（必填，相对父节点）、`type?: Type`（默认 `'default'`，即注册表键）
- `data?: Data`（任意业务数据，传给自定义组件）、`label?`（废弃中，官方推荐 `data.label`）
- `targetPosition/sourcePosition?: Position`（内置节点 handle 位置）
- 交互开关：`draggable / selectable / connectable / focusable / deletable`、`dragHandle?: string`
- 布局：`width/height`（数字|字符串|函数）、`class/style`（对象|回调）、`extent`（`CoordinateExtent | CoordinateExtentRange | 'parent'`）、`expandParent`、`parentNode`（父节点 id，todo 改名 parentId）、`hidden`、`zIndex`、`ariaLabel`、`domAttributes`

**GraphNode**（内部运行时形态，`NodeWrapper`/store 维护）：
- 额外字段：`computedPosition: XYZPosition`（x/y/z，z=zIndex+选中抬升，递归叠加父节点）、`handleBounds: { source: HandleElement[] | null, target: ... }`、`dimensions: { width, height }`（DOM 实测尺寸）、`isParent: boolean`、`selected / dragging / resizing: boolean`

**Edge**（`types/edge.ts`，泛型 `Edge<Data, CustomEvents, Type>`）核心字段：
- `id`（必填唯一）、`source` / `target`（节点 id）、`sourceHandle? / targetHandle?: string | null`（handle id，默认第一个）
- `type?: Type`（默认 `'default'`=贝塞尔；`smoothstep`/`straight`/`step` 内置；可自定义）
- 样式：`animated`、`markerStart / markerEnd`（`MarkerType.Arrow | ArrowClosed | 自定义`）、`label`、`style/class`、`interactionWidth`（命中区宽度，默认 2）
- 交互：`updatable: boolean | 'source' | 'target'`、`selectable / focusable / deletable`、`zIndex`、`data`、`domAttributes`
- GraphEdge 额外：`sourceNode / targetNode`（引用）、`selected`、`sourceX/sourceY/targetX/targetY`（`EdgePositions`，路径计算输入）

**Handle**（`types/handle.ts`）：
- `HandleElement = { id?, position, type: 'source'|'target', nodeId, x, y, width, height }`（DOM 实测位置，边端点的数据源）
- `Connection = { source, target, sourceHandle, targetHandle }`（onConnect / addEdges 的入参形态）
- `HandleConnectable = boolean | number | 'single' | (node, connectedEdges) => boolean`
- `ValidConnectionFunc = (connection, { edges, nodes, sourceNode, targetNode }) => boolean`

**ID 策略**：id 由用户提供（无内置 uuid 生成器）；边 id 工具 `getEdgeId({ source, sourceHandle, target, targetHandle })` 生成 `vueflow__edge-...`；`connectionExists` 防重复边

## 4.2 模型与渲染分离（store + 响应式）

Vue Flow 是**「单一响应式 store + provide/inject」**架构（自研，类 zustand，非 Pinia）：
- `store/state.ts`：状态（`nodes: GraphNode[]`、`edges: GraphEdge[]`、`viewport: { x, y, zoom }`、`d3Zoom`、`d3Selection`、`vueFlowRef`、`dimensions`、`nodeLookup/edgeLookup`（id→元素 Map）、`connectionLookup`（handle→connections Map）、`defaultViewport`、`minZoom/maxZoom`、`snapToGrid/snapGrid`、`onlyRenderVisibleElements`、`nodesDraggable/nodesConnectable/elementsSelectable`、`multiSelectionActive`、`connectionStartHandle/connectionEndHandle/connectionStatus`、`fitViewOnInit`、`applyDefault` 等）
- `store/actions.ts`：`setNodes/setEdges/setElements`、`addNodes/addEdges`、`removeNodes(ids, removeConnectedEdges, removeChildren)/removeEdges`、`updateNode/updateNodeData`、`updateEdge/updateEdgeData`、`findNode/findEdge`、`applyNodeChanges/applyEdgeChanges`、`updateNodePositions/updateNodeDimensions`、`startConnection/updateConnection/endConnection`、`getIntersectingNodes/isNodeIntersecting`、`getIncomers/getOutgoers/getConnectedEdges`、`getHandleConnections`、`setViewport/fitView/zoomIn/zoomOut/zoomTo/panBy/project/screenToFlowCoordinate/flowToScreenCoordinate`、`toObject/fromObject`、`setState/$reset/$destroy` 等
- `store/hooks.ts`：事件钩子系统（`onConnect`、`onNodeClick`、`onNodesChange` 等），组件 emit 与 composable `onXxx` 共用一套 hook
- `store/getters.ts`：`getNodes/getEdges/getViewport/getTransform/...`
- **注入机制**（`useVueFlow.ts` 源码已核实）：首次调用创建 `VueFlowStore` 并 `provide` 进组件树（相当于自动的 `<VueFlowProvider>`）；子组件 `useVueFlow()` 无参即取上下文 store；`Storage.getInstance()`（`utils/storage.ts`）按 id 注册多实例；`useVueFlow({ id })` 强制指定实例；store 销毁由 effectScope dispose 触发
- **渲染订阅**：节点/边对象本身是响应式的，`NodeWrapper`/`EdgeWrapper` 直接渲染 `node`/`edge` 字段；`updateNodeDimensions` 用 ResizeObserver 观察节点 DOM，把实测尺寸/zoom（`DOMMatrixReadOnly` 读 transform）写回 `dimensions` + `handleBounds`，再触发 `nodesChange` 重算边路径
- **changes 流**（React Flow 风格）：`NodeChange/EdgeChange`（`add/remove/position/dimensions/selection`），拖拽/选择等交互不直接改数组，而是发 change 经 `applyNodeChanges/applyEdgeChanges` 应用，方便外部受控（`v-model:nodes` / Controlled Flow）

## 4.3 序列化格式

- **导出** `toObject(): FlowExportObject`（`actions.ts` 源码已核实）：
  ```json
  {
    "nodes":  [ { "id": "1", "position": {"x":0,"y":0}, "type": "default", "data": {...}, ... } ],
    "edges":  [ { "id": "e1-2", "source": "1", "target": "2", "sourceHandle": null, "targetHandle": null, ... } ],
    "position": [x, y],
    "zoom": 1,
    "viewport": { "x": 0, "y": 0, "zoom": 1 }
  }
  ```
  （导出时剔除内部字段 `computedPosition/handleBounds/selected/dimensions/isParent/resizing/dragging/events/sourceNode/targetNode`，并对结果 JSON.stringify/parse 一次以剥离响应式代理，可直接存 localStorage/后端）
- **导入** `fromObject(obj): Promise<boolean>`：`setNodes` + `setEdges` + 恢复 viewport（等待 viewport 初始化后 `setViewport`）
- **无版本迁移机制**（未内置 schemaVersion，需自建）
- **反序列化与 type 映射**：`type` 字符串即注册表键——渲染时按「slot `#node-<type>` → `nodeTypes` 对象（需 `markRaw`）→ 全局注册组件 → 默认节点」顺序解析（`NodeWrapper.ts` 已核实）；边同理（`EdgeWrapper`）。**加载前必须完成组件注册**

## 4.4 关键源码文件路径（仓库 `bcakmakoglu/vue-flow`，master）

> 核心包在 `packages/core`（旧文档写 `packages/vue` 已过时）

- `packages/core/src/container/VueFlow/VueFlow.vue` — 主组件（props/emits/slots，`useVueFlow(props)` 初始化 store）
- `packages/core/src/container/Viewport/Viewport.vue`、`Transform.vue` — 画布变换层（`translate(x,y) scale(zoom)`）
- `packages/core/src/container/NodeRenderer/NodeRenderer.vue` — 节点容器（ResizeObserver 批量 `updateNodeDimensions`）
- `packages/core/src/container/EdgeRenderer/EdgeRenderer.vue`、`MarkerDefinitions.vue`、`MarkerSymbols.vue` — 边容器（每条边一个 `<svg>`）
- `packages/core/src/components/Nodes/NodeWrapper.ts` — **节点渲染核心**（type 解析、computedPosition、drag、A11y、class/style）
- `packages/core/src/components/Nodes/DefaultNode.ts`、`InputNode.ts`、`OutputNode.ts` — 内置节点
- `packages/core/src/components/Handle/Handle.vue` — **Handle 组件**（起连事件、connectable 计算、动态 handleBounds）
- `packages/core/src/components/Edges/EdgeWrapper.ts`、`BaseEdge.vue`、`BezierEdge.ts`、`SimpleBezierEdge.ts`、`StepEdge.ts`、`SmoothStepEdge.ts`、`StraightEdge.ts`、`EdgeText.vue`、`EdgeLabelRenderer.vue`、`EdgeAnchor.ts`
- `packages/core/src/components/Edges/utils/bezier.ts`、`simple-bezier.ts`、`smoothstep.ts`、`straight.ts`、`general.ts` — **边路径生成纯函数**
- `packages/core/src/components/ConnectionLine`、`NodesSelection`、`UserSelection`、`Panel`、`A11y`
- `packages/core/src/composables/useVueFlow.ts`、`useNode.ts`、`useEdge.ts`、`useHandle.ts`、`useHandleConnections.ts`、`useNodeConnections.ts`、`useNodesData.ts`、`useEdgesData.ts`、`useDrag.ts`、`useKeyPress.ts`、`useViewportHelper.ts`、`useZoomPanHelper.ts`、`useUpdateNodePositions.ts`
- `packages/core/src/store/state.ts`、`actions.ts`、`getters.ts`、`hooks.ts`、`index.ts`
- `packages/core/src/types/node.ts`、`edge.ts`、`handle.ts`、`connection.ts`、`flow.ts`、`store.ts`、`changes.ts`、`components.ts`、`hooks.ts`
- `packages/core/src/utils/graph.ts`（parseNode/parseEdge/getRectOfNodes/getNodesInside/getIncomers/getOutgoers/getTransformForBounds）、`edge.ts`（getHandlePosition/isEdgeVisible/getEdgeZIndex）、`handle.ts`（getHandleBounds）、`node.ts`、`changes.ts`、`store.ts`（lookup）、`drag.ts`、`autopan.ts`、`a11y.ts`、`storage.ts`
- `packages/core/src/style.css`、`theme-default.css` — 基础样式与默认主题
- `packages/core/src/index.ts` — 对外出口

## 4.5 执行引擎 / 数据流模型

**无内置执行引擎**（已核实：无 scheduler/executor 相关源码或文档）。官方数据流范式（Math Operation 示例，vueflow.dev/examples/math.html）：
- 自定义节点内用 `useHandleConnections({ type: 'target' })` 拿入边连接 → `useNodesData(connections.map(c => c.source))` 响应式取上游节点 `data` → 本地计算 → `updateNodeData(nodeId, { result })` 写回；下游节点同样订阅
- 即「**响应式订阅式数据流**」：数据在 `node.data` 中流转，连接关系（connectionLookup）驱动订阅，无显式拓扑排序/调度；执行顺序依赖 Vue 响应式依赖收集

---

# 5. 可以学习复用之处（对 nodeflow-ui 的启发）

**① 节点渲染与样式**
- 学到：节点 = 数据对象（Node）+ 包装器（NodeWrapper，管拖拽/选中/层级/坐标）+ 用户组件（NodeProps 注入）三层；用户组件零默认样式，全权自定义；class 约定 `vue-flow__node-<type>` 让样式按类型收敛；`width/height/style/class` 支持回调函数（`(node) => ...`）实现数据驱动样式。
- 怎么用：nodeflow-ui 定义 `NodeWrapper`（坐标/zIndex/事件/拖拽/选中态）与用户节点组件解耦；每类节点一个 class 前缀；`style` 接受函数便于状态着色（如运行态）。

**② 端口与连线**
- 学到：Handle 是「普通 div + 约定 data 属性 + 事件」而不是特殊渲染层；`connectable` 支持 boolean/number/'single'/函数四态；`connectableStart/connectableEnd` 区分起连与落点；隐藏 handle 用 opacity 而非卸载（保证 handleBounds 计算稳定）；`HandleElement`（DOM 实测 bounds）是边端点计算的唯一数据源；`updateNodeInternals` 处理动态端口。
- 怎么用：nodeflow-ui 端口也用「组件内嵌 + bounds 采集」模式，端口 ID 显式化（多端口必须唯一 id）；连接数限制、起连/落点开关直接照搬四态设计；动态增删端口后触发重算。

**③ 画布交互与体验**
- 学到：交互全部可配（`zoomOnScroll/panOnDrag/panActivationKeyCode/...` 布尔+修饰键）；`nodrag`/`nowheel` class 白名单解决节点内控件与画布手势冲突；`nodeDragThreshold` 防误拖；`extent` clamp 移动范围；`expandParent` 自动扩容器；A11y 键盘导航（方向键移动/delete 删除）成本低收益高。
- 怎么用：nodeflow-ui 把交互开关做成 props/options 平铺（继承这套命名：`zoomOnScroll`、`panOnScroll`…）；内置 `nodrag`/`nowheel` 约定；拖拽范围 clamp + 网格吸附（`snapPosition`）直接复用思路。

**④ 图模型与序列化**
- 学到：Node/Edge 纯 JSON 友好数据结构 + `type` 即注册表键；`GraphNode` 运行时字段（computedPosition/handleBounds/dimensions）与用户字段分离（`toObject` 剔除内部字段）；序列化 = `{ nodes, edges, position, zoom, viewport }` 极简结构；`getIncomers/getOutgoers/getConnectedEdges` 纯函数图算法。
- 怎么用：nodeflow-ui 序列化格式直接照抄 `{ nodes, edges, viewport }`；模型分「用户层（可序列化）与运行时层（computedPosition 等，序列化剔除）」两层；图查询做成纯函数工具。

**⑤ 性能优化**
- 学到：`onlyRenderVisibleElements` 视口裁剪（`getNodesInside`/`isEdgeVisible` 包围盒判定）；`v-memo` 按节点 id 记忆渲染；`nodeLookup/edgeLookup/connectionLookup` Map 化查找；ResizeObserver 批量尺寸更新（拖拽/连线高频路径只更新受影响元素）；`markRaw` 避免组件/事件对象被代理；`getEdgeZIndex` 避免整图重排。
- 怎么用：nodeflow-ui 建 `nodeLookup/edgeLookup`；大图开启视口裁剪；节点尺寸变更统一走 ResizeObserver 批处理再重算相连边；注册组件一律 `markRaw`。

**⑥ 扩展机制（自定义节点/边注册）**
- 学到：三种注册途径一条解析链——**slot（`#node-<type>`）→ `nodeTypes` 对象（markRaw）→ 全局组件 → default 兜底**；边同理；`nodeTypes/edgeTypes` 即「type→组件」注册表，天然支持反序列化；附加组件按包拆分（core + background/controls/minimap/node-resizer/node-toolbar）按需引入。
- 怎么用：nodeflow-ui 采用同一解析链（slot 优先、注册表次之、默认兜底）；`type` 未知时不报错而是渲染默认节点（容错加载）；画布能力组件（小地图/背景/控制条）独立成包。

**⑦ 状态与执行反馈**
- 学到：无内置引擎但提供「数据流三件套」`useHandleConnections + useNodeConnections + useNodesData`，节点间数据传递无需自建事件总线；`updateNodeData` 响应式写回；状态样式走 `data.status` + 节点 class/style 回调。
- 怎么用：nodeflow-ui 引擎输出直接写 `node.data`，渲染层用 `useNodesData` 订阅上游，天然响应式；执行状态（running/success/failed）进 `data.status` 由样式回调着色。

---

# 6. node 实现思路模板（TypeScript 签名级骨架）

> 以下骨架直接参考 Vue Flow 真实 API（`Node`、`Handle`、`useVueFlow`、`useHandleConnections`、`useNodesData`、`nodeTypes`、`toObject/fromObject`、`updateNodeInternals` 等），可在 nodeflow-ui 中照着实现。

## 6.1 子模块①：Node 定义（类型注册 + data schema）

```ts
// ---------- 节点数据模型（参考 @vue-flow/core types/node.ts 的 Node<Data, CustomEvents, Type>） ----------
export interface Node<Data = Record<string, unknown>, Type extends string = string> {
  id: string
  position: { x: number; y: number }          // 必填；相对父节点坐标
  type?: Type                                  // 注册表键，默认 'default'
  data?: Data                                  // 业务数据 schema（下方 NodeData 约定）
  draggable?: boolean
  selectable?: boolean
  connectable?: boolean | number | 'single' | ((node: GraphNode, connectedEdges: GraphEdge[]) => boolean)
  parentNode?: string                          // 父子嵌套
  extent?: 'parent' | [[number, number], [number, number]] | { range: 'parent' | Extent; padding: number | number[] }
  expandParent?: boolean
  width?: number | string
  height?: number | string
  hidden?: boolean
  zIndex?: number
  class?: string | ((node: GraphNode) => string)
  style?: Record<string, unknown> | ((node: GraphNode) => Record<string, unknown>)
}

// nodeflow-ui 业务约定：node.data 统一 schema（可扩展）
export interface NodeData {
  label?: string
  status?: 'idle' | 'running' | 'success' | 'failed'   // 运行状态（渲染层订阅着色）
  inputs?: PortSchema[]        // 端口定义（若走数据驱动端口）
  outputs?: PortSchema[]
  [key: string]: unknown       // 自定义字段
}

// ---------- 节点类型注册表（参考 Vue Flow 的 nodeTypes 对象 + slot 解析链） ----------
export type NodeTypes = Record<string, Component>

// 解析链（参考 NodeWrapper.ts 的 nodeCmp 计算）：
// 1. slot `#node-${type}` 优先
// 2. nodeTypes[type]（组件需 markRaw，防止被响应式代理）
// 3. 全局注册的组件（app.component(name)）
// 4. 兜底 default 节点（未知 type 不报错，渲染默认样式）
function resolveNodeComponent(type: string, slots: Slots, nodeTypes: NodeTypes): Component {
  const slot = slots[`node-${type}`]
  if (slot) return slot
  const fromTypes = nodeTypes[type]
  if (fromTypes) return fromTypes
  const globalCmp = getCurrentInstance()?.appContext.components[type]
  if (globalCmp) return resolveComponent(type)
  return nodeTypes.default
}

// 用法：注册（三选一）
// <VueFlow :nodes="nodes" :node-types="markRaw({ custom: CustomNode })" />
// <template #node-custom="props"><CustomNode v-bind="props" /></template>
// app.component('custom', CustomNode)
```

**实现要点**：`type` 是注册表键 = 序列化字段，注册必须发生在加载（fromObject）之前；组件一律 `markRaw`；运行时字段（computedPosition/handleBounds/dimensions/selected）与用户字段分开存储，序列化时剔除。

## 6.2 子模块②：端口 / Handle

```ts
// ---------- 端口数据（参考 HandleElement / HandleProps） ----------
export type HandleType = 'source' | 'target'
export enum Position { Top = 'top', Right = 'right', Bottom = 'bottom', Left = 'left' }

export interface HandleElement extends XYPosition, Dimensions {
  id?: string | null
  position: Position
  type: HandleType
  nodeId: string
}

export interface HandleProps {
  id?: string                       // 同类型多端口必须唯一；边用 id 引用
  type?: HandleType                 // 默认 'source'
  position?: Position               // 默认 Top
  isValidConnection?: ValidConnectionFunc   // 端口级校验
  connectable?: boolean | number | 'single' | ((node: GraphNode, connectedEdges: GraphEdge[]) => boolean)
  connectableStart?: boolean        // 能否从此起连
  connectableEnd?: boolean          // 能否接到此
}

// ---------- Handle 组件骨架（参考 components/Handle/Handle.vue） ----------
// <div class="vue-flow__handle vue-flow__handle-top source nodrag"
//      :data-nodeid="nodeId" :data-handleid="id" :data-handlepos="position"
//      :class="{ connectable, connecting, connectionindicator }"
//      @pointerdown="onPointerDown" @click="onClick">
//   <slot />
// </div>
function useHandle(props: HandleProps) {
  const nodeId = useNodeId()                       // 注入当前节点 id
  const { nodesConnectable, connectionStartHandle } = useVueFlow()
  const { connectedEdges } = useNode()             // 当前节点相连边（连接数校验用）

  const isConnectable = computed(() => {
    if (props.connectable === 'single') return connectedEdges.value.length === 0
    if (typeof props.connectable === 'number') return connectedEdges.value.length < props.connectable
    if (typeof props.connectable === 'function') return props.connectable(node, connectedEdges.value)
    return props.connectable ?? nodesConnectable.value
  })

  // 起连：pointerdown 时记录 { nodeId, handleId, type, position } 到全局连线状态，
  // 由 store 的 startConnection/updateConnection/endConnection 状态机驱动连接线绘制
  return { isConnectable, handlePointerDown, handleClick }
}

// ---------- 动态增删端口 ----------
// 端口 bounds 采集：节点渲染完成后，用 getBoundingClientRect() 相对节点定位，
// 写入 node.handleBounds.source/target（HandleElement[]），边端点据此计算；
// 动态增删端口后调用 store.updateNodeInternals([nodeId]) 强制重算。
// 注意：隐藏端口用 opacity:0，不能 v-if 卸载（会破坏边的计算）。
```

**实现要点**：端口是节点 DOM 里的普通元素 + `data-*` 属性（`data-handleid/data-nodeid/data-handlepos`），bounds 由 DOM 实测而非布局计算；`connectable` 四态（bool/number/'single'/函数）是端口能力控制的关键；「隐藏而非卸载」保证端点坐标稳定。

## 6.3 子模块③：数据流（节点间数据传递）

```ts
// ---------- 参考 Vue Flow 官方 Math Operation 示例的三件套范式 ----------
// 自定义节点组件内：
const { id: nodeId } = useNode()

// 1. 订阅入边连接（本节点作为 target 的所有连接；type 必填）
const targetConnections = useHandleConnections({ type: 'target' })

// 2. 响应式取上游节点数据（连接 → source 节点 id → data）
const sourceData = useNodesData(
  () => targetConnections.value.map((c) => c.source),
  (node): node is MyNode => node.type === 'my-node',   // guard 收窄类型
)

// 3. 计算并写回本节点 data（下游节点同样订阅本节点）
const { updateNodeData } = useVueFlow()
watch(sourceData, (list) => {
  const result = compute(list.filter(Boolean).map((d) => d.data))
  updateNodeData(nodeId, { result })     // 响应式合并写回 node.data
})

// 连接查询辅助（参考 store actions）：
// getHandleConnections({ nodeId, type, id? }) —— 某端口的所有连接
// getIncomers(nodeId) / getOutgoers(nodeId) / getConnectedEdges(ids) —— 图遍历纯函数

// 若需要引擎式调度（nodeflow-ui 可选扩展）：
export interface FlowEngine {
  run(startIds?: string[]): Promise<void>
  // 1. 从 edges 建邻接表，拓扑排序（Kahn 算法）
  // 2. 逐节点：收集入边 source 端口值 → node.execute(inputs) → 写 outputs
  // 3. 每步 updateNodeData(nodeId, { status: 'running'|'success'|'failed' }) 驱动 UI
}
```

**实现要点**：Vue Flow 无内置引擎，数据流 = 「connectionLookup（handle→边索引）+ 响应式订阅」；`useHandleConnections` 返回 `HandleConnection[]`（含 source/sourceHandle/target/targetHandle），`useNodesData` 按 id 响应式取 data；执行状态走 `data.status` 由渲染层着色。nodeflow-ui 若需确定性执行顺序（如 DAG 引擎），在此范式之上加拓扑排序层即可。

## 6.4 子模块④：渲染（自定义节点组件入口、selected/hover 态）

```ts
// ---------- 节点组件 Props（参考 NodeProps） ----------
export interface NodeProps<Data = Record<string, unknown>> {
  id: string
  type: string
  data: Data                                    // 业务数据（响应式）
  selected: boolean                             // 选中态（Wrapper 注入）
  dragging: boolean                             // 拖拽态
  resizing: boolean
  connectable: boolean | number | 'single' | ((node: GraphNode, connectedEdges: GraphEdge[]) => boolean)
  position: { x: number; y: number }
  dimensions: { width: number; height: number }
  parentNodeId?: string
  zIndex: number
  targetPosition?: Position
  sourcePosition?: Position
  dragHandle?: string
  events: Record<string, (event: unknown) => void>
}

// ---------- 自定义节点组件（nodeflow-ui 模板） ----------
<script setup lang="ts">
import { Handle, Position, type NodeProps } from 'nodeflow-ui'
const props = defineProps<NodeProps<MyData>>()
</script>

<template>
  <div class="my-node" :class="{ selected: props.selected, hover: hovered }">
    <Handle type="target" :position="Position.Left" />
    <div class="my-node__body">
      <span>{{ props.data.label }}</span>
      <span v-if="props.data.status === 'running'" class="spin" />
    </div>
    <Handle type="source" :position="Position.Right" />
  </div>
</template>

// ---------- 节点渲染包装器（参考 NodeWrapper.ts，每节点一个） ----------
function NodeWrapper({ node }: { node: GraphNode }) {
  // 输出：
  // <div class="vue-flow__node vue-flow__node-${type} [dragging|selected|selectable|parent]"
  //      :style="{ transform: `translate(${x}px,${y}px)`, zIndex, visibility, ...node.style }"
  //      data-id role aria-label
  //      @mousedown @click @dblclick @contextmenu @mouseenter @mouseleave>
  //   <resolveNodeComponent(node.type) v-bind="nodeProps" />
  // </div>
  // 关键逻辑：
  // 1. computedPosition：自身 position + 父节点 computedPosition 递归叠加（getXYZPos）
  // 2. selected/hover 态：由 store 统一广播（nodeClick/selection change），视图加 class，不自行监听鼠标
  // 3. 节点尺寸：ResizeObserver 上报 → 更新 dimensions + handleBounds
  // 4. dragHandle：节点内选择器命中才可拖；nodrag class 元素不触发拖拽
}
```

**实现要点**：Wrapper 管「坐标/层级/事件/选中态/拖拽」，用户组件管「长相/业务」，两者 Props 契约即 `NodeProps`；selected/hover 用 class + CSS（`box-shadow`/边框）表达；`markRaw` 包组件防代理开销；节点隐藏用 `hidden` 字段（返回 null 不渲染）但保留数据。

## 6.5 子模块⑤：交互（拖拽创建、连线起连/吸附/校验）

```ts
// ---------- 连线状态机（参考 store actions 的 startConnection/updateConnection/endConnection） ----------
interface ConnectionState {
  startHandle: ConnectingHandle | null   // { nodeId, type, id, position }
  endHandle: ConnectingHandle | null
  position: XYPosition                   // 连接线终点（跟随鼠标）
  status: 'valid' | 'invalid' | null
}

// 起连：Handle pointerdown → startConnection(startHandle, mousePos)
// 拖动：updateConnection(mousePos, hitResult, status) —— 命中检测 + 校验
//   命中检测（参考 useHandle.ts 的 getIsValid）：从鼠标坐标 elementFromPoint 逐级向上找
//   [data-nodeid][data-handleid][data-handlepos] 元素 → 得到目标 ConnectingHandle；
//   校验链：全局 isValidConnection（含 ConnectionMode Loose/Strict）→ handle.isValidConnection
// 落定：mouseup → endConnection()；
//   有效：addEdges([{ source, target, sourceHandle, targetHandle }])（connectionExists 防重）
//   无效：丢弃；画布级校验可用 onConnect 回调 + 手动 addEdges 做二次把关
// 辅助：getIntersectingNodes(nodeOrRect) —— 拖拽到父节点判定（参考 store 实现）

// ---------- 拖拽创建节点（参考官方 Drag & Drop 示例） ----------
// palette 侧栏节点：HTML5 draggable，dragstart 时把节点元数据放入 dataTransfer
// 画布 onDrop：const pos = screenToFlowCoordinate({ x: e.clientX, y: e.clientY })
//   （内部 = pointToRendererPoint：x = (clientX - viewport.x) / zoom，含 snapToGrid 吸附）
//   addNodes([{ ...meta, id: genId(), position: pos }])

// ---------- 节点拖拽（参考 useDrag + useUpdateNodePositions） ----------
// pointerdown（非 nodrag 元素）→ 记录起点 → pointermove：
//   next = (client - start) / zoom + node.position；snapToGrid 取整；extent clamp；expandParent 扩容器
//   updateNodePositions(dragItems) → 发 position change → node.position 更新 → Wrapper 重算 computedPosition
// 批量移动：把框选节点一起作为 dragItems（父节点移动时子节点跟随由 computedPosition 递归保证）
```

**实现要点**：连线三阶段（起连 mousedown / 拖动校验吸附 / 落定生成）与 X6 同构但实现更轻——命中检测靠 DOM `data-*` 属性向上查找而非几何计算；校验函数统一签名 `(connection, ctx) => boolean`；坐标换算统一走 `screenToFlowCoordinate`/`flowToScreenCoordinate`（除以 zoom、减 viewport 偏移）；网格吸附 = `Math.round(x / grid) * grid`。

## 6.6 子模块⑥：序列化（JSON 保存/加载、type→组件映射）

```ts
// ---------- 导出（参考 toObject()） ----------
export interface FlowExportObject {
  nodes: Node[]                // 剔除运行时字段（computedPosition/handleBounds/dimensions/selected/dragging/resizing/isParent/events）
  edges: Edge[]                // 剔除 selected/sourceNode/targetNode/events
  position: [number, number]   // viewport.x, viewport.y
  zoom: number
  viewport?: { x: number; y: number; zoom: number }
}

function toObject(store): FlowExportObject {
  const nodes = store.nodes.map(stripRuntimeFields)   // 保留 id/position/type/data/parentNode/extent/zIndex/...
  const edges = store.edges.map(stripRuntimeFields)   // 保留 id/source/target/sourceHandle/targetHandle/type/animated/label/data
  return JSON.parse(JSON.stringify({ nodes, edges, position: [viewport.x, viewport.y], zoom: viewport.zoom, viewport }))
  // stringify/parse 一次：剥离 Vue 响应式代理，保证可存 localStorage
}

// ---------- 加载（参考 fromObject()） ----------
async function fromObject(obj: FlowExportObject): Promise<boolean> {
  setNodes(obj.nodes)                              // 校验+规整：parseNode（补默认字段）
  setEdges(obj.edges)                              // parseEdge：source/target 必须存在于节点
  await viewportInitialized                        // 等画布就绪
  setViewport(obj.viewport ?? { x: obj.position[0], y: obj.position[1], zoom: obj.zoom })
  return true
}

// ---------- type → 组件映射（加载前提） ----------
// type 字符串即注册表键；加载前必须完成注册（slot / nodeTypes / 全局组件三选一），
// 未注册的 type 渲染为 default 兜底（容错，不崩溃）。
// 建议：nodeflow-ui 维护一份「内置类型注册表」模块（nodeTypes 常量 + registerNodeType(type, component)），
// 业务类型由各页面在加载前调用；如需版本迁移，在导出对象里加 schemaVersion 字段（Vue Flow 未内置，自研）。
```

**实现要点**：序列化只存「用户字段 + 拓扑字段」（type 是核心，其余 position/data/parentNode/extent 为必备）；运行时派生字段（坐标计算、bounds、选中态）一律剔除；边引用节点/端口用 id 字符串，加载后由 lookup 解析；JSON 净化（stringify/parse）解决响应式代理泄漏问题；加载流程 = 注册组件 → setNodes/setEdges → 恢复 viewport。

---

# 信息来源（全部已核实）

**官方文档（vueflow.dev，v1.48.2）**
- https://vueflow.dev/ （首页：定位/特性/MIT/6.8k stars/Showcase n8n、Kestra）
- https://vueflow.dev/guide/ （Introduction：Background/MiniMap/Controls/NodeToolbar/NodeResizer 特性清单）
- https://vueflow.dev/guide/getting-started.html （安装/快速上手/v-model）
- https://vueflow.dev/guide/node.html （节点：内置三类型、自定义节点、NodeProps 表、nodeTypes/slot 解析链、nodrag/nowheel）
- https://vueflow.dev/guide/edge.html （边：四种内置类型、自定义边、EdgeProps 表、edgeTypes/slot 解析链、事件）
- https://vueflow.dev/guide/handle.html （Handle：位置/多 handle id/connectable 四态/隐藏技巧/ConnectionMode/updateNodeInternals）
- https://vueflow.dev/guide/composables.html （useVueFlow/useHandleConnections/useNodeConnections/useNodesData/useNodeId/useHandle）
- https://vueflow.dev/examples/ （示例索引：DnD/Save&Restore/Helper Lines/Nested Nodes/Connection Validation/Math Operation/Stress Test 等）
- https://vueflow.dev/examples/nodes/nesting.html （嵌套节点：parentNode/extent/expandParent）
- https://vueflow.dev/examples/math.html （数据流三件套示例）

**GitHub 仓库与源码（github.com/bcakmakoglu/vue-flow，master）**
- https://github.com/bcakmakoglu/vue-flow （README/6.8k stars/406 forks/3,857 commits/MIT/包结构）
- https://github.com/bcakmakoglu/vue-flow/tree/master/packages/core/src （核心包目录：components/composables/container/context/store/types/utils）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/types/node.ts （Node/GraphNode/NodeProps/CoordinateExtent）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/types/edge.ts （Edge/EdgeProps/MarkerType/EdgeUpdatable/路径 options）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/types/handle.ts （HandleElement/HandleProps/HandleConnectable/ValidConnectionFunc）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/container/VueFlow/VueFlow.vue （主组件 props/emits/slots/模板结构）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/container/Viewport/Transform.vue （`translate(x,y) scale(zoom)` 变换层）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/container/NodeRenderer/NodeRenderer.vue （ResizeObserver 尺寸跟踪）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/container/EdgeRenderer/EdgeRenderer.vue （每条边一个 `<svg>` + MarkerDefinitions）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/components/Nodes/NodeWrapper.ts （节点渲染核心：type 解析/computedPosition/A11y/拖拽）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/components/Handle/Handle.vue （Handle 实现：起连/connectable/动态 bounds）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/composables/useVueFlow.ts （store 创建/注入/Storage 机制）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/composables/useNodesData.ts （数据订阅 composable）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/store/actions.ts （全部 actions：addNodes/removeNodes/toObject/fromObject/连线状态机等）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/utils/graph.ts （parseNode/parseEdge/图算法/坐标换算/getTransformForBounds）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/utils/edge.ts （getHandlePosition/isEdgeVisible/getEdgeZIndex）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/core/src/theme-default.css （默认主题：三色节点/6px handle/选中样式）
- https://github.com/bcakmakoglu/vue-flow/tree/master/packages/core/src/components/Edges/utils （边路径生成：bezier/simple-bezier/smoothstep/straight）

**npm（registry.npmjs.org）**
- https://registry.npmjs.org/@vue-flow/core/latest （@vue-flow/core@1.48.2：MIT/依赖 d3-* + @vueuse/core/peer vue ^3.3.0）
- https://raw.githubusercontent.com/bcakmakoglu/vue-flow/master/packages/minimap/package.json （@vue-flow/minimap@1.5.4 包名/peer 依赖）

**待核实项**：贝塞尔 curvature 默认数值（源码 `components/Edges/utils/bezier.ts` 未逐行核实，仅确认参数存在）；MiniMap 内部绘制细节（仅核实包名与自定义入口 MiniMapNode）；`docs/` 目录内是否有折叠（collapse）教程页（示例列表已核实无 collapse 示例）。
