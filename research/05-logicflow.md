# LogicFlow 深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 所有信息均来自官方文档站（site.logic-flow.cn）、GitHub 仓库 didi/LogicFlow 及核心源码（raw.githubusercontent.com 直读，逐文件核实），核实时间：2026 年（GitHub 仓库页显示 Stars 11.6k / Forks 1.4k / Watchers 105；npm 上 @logicflow/core 当前版本 2.2.5）。

---

# 1. 项目概览

**一句话定位**：LogicFlow 是滴滴开源的**流程图编辑框架**（英文定位 "A flow chart editing framework focus on business customization"），提供流程图交互、编辑所需的功能与简单灵活的节点自定义、插件扩展机制，官方宣称支持实现脑图、ER 图、UML、工作流等各种图编辑场景。

**技术栈**（已核实 @logicflow/core@2.2.5 的 package.json 依赖）：
- 语言：**TypeScript**（全量类型声明，`LogicFlow` 命名空间内定义 NodeConfig/EdgeData/Theme 等大量类型）
- 渲染：**SVG 为主**（view/shape 目录是纯 SVG 元素组件 Circle/Ellipse/Line/Path/Polygon/Polyline/Rect/Text），**HTML 节点用 SVG `<foreignObject>` 内嵌 DOM**（HtmlNode 的 `setHtml(rootEl)`）
- 视图框架：**preact ^10.17.1**（preact/compat 提供类组件 API），非 React 本体 → 框架无关
- 状态管理：**mobx ^5.15.7 + mobx-preact ^3.0.0**（Model 用 `@observable` 装饰器，View 用 `observer()` 包装自动更新）+ lodash-es + classnames
- 快捷键：**mousetrap ^1.6.5**；id 生成：uuid
- 包结构（pnpm monorepo）：`core`（画布内核）、`extension`（官方插件）、`engine`（执行引擎）、`layout`（自动布局）、`react-node-registry` / `vue-node-registry`（React/Vue 组件桥接）

**许可与社区**（核实时间 2026 年）：
- License：**Apache-2.0**（README 与 LICENSE 文件均标注）
- GitHub：**11.6k stars / 1.4k forks / 105 watchers / 110 open issues**（仓库主页标注）
- 维护状态：活跃但节奏放缓；2.x 时代仍在迭代（@logicflow/core 2.2.5），带 AI 编程支持（npm 包内附带本地文档 `node_modules/@logicflow/core/dist/docs/`）；有历史包袱（如「分组功能Bug综合分析报告.md」挂在仓库根目录、NodeResize 插件在 2.0 废弃）

**URL 清单**：
- 官网/文档：https://site.logic-flow.cn/（新站，dumi 静态站）
- 旧文档（docsify SPA）：https://docs.logic-flow.cn/ ；旧官网 http://logicflow.cn/
- 仓库：https://github.com/didi/LogicFlow
- 图表示例：https://site.logic-flow.cn/examples
- 架构文章：https://site.logic-flow.cn/article/architecture-of-logicflow
- npm：`@logicflow/core`、`@logicflow/extension`、`@logicflow/engine`、`@logicflow/layout`、`@logicflow/react-node-registry`、`@logicflow/vue-node-registry`

---

# 2. 节点流设计风格

## 2.1 节点外观

- **纯 SVG 渲染**：节点是一个 `<g>`（最外层可配 className，`getOuterGAttributes`），内部由 view/shape 的基础图形元素拼装；文本用 `<text>`（节点文本）或 `<foreignObject>`（html 节点）。坐标 `x/y` 是**节点中心点**（`getBounds(): minX = x - width/2`），与 React Flow 的左上角原点不同。
- **内置节点类型 7 种**（defaultRegister 已核实）：`rect`（矩形）、`circle`（圆）、`ellipse`（椭圆）、`polygon`（多边形）、`diamond`（菱形）、`text`（文本节点）、`html`（HTML 节点）；内置边 3 种：`line`（直线）、`polyline`（折线）、`bezier`（贝塞尔）。
- **自定义节点 = 类继承 + 注册**：View 继承内置 View 类（如 `class CustomRectNode extends RectNode {}`），Model 继承对应 Model 类（`class CustomRectModel extends RectNodeModel`），然后 `lf.register({ type: 'custom-rect', view: CustomRectNode, model: CustomRectModel })`。Model 里重写 `setAttributes()`（初始化/属性变化时设置宽高等）、`getNodeStyle()`（样式）、`getTextStyle()`（文本样式）；View 里重写 `getShape()`（返回 SVG 结构）。另有 `lf.register('type', ({RectNode, RectModel}) => ({view, model}))` 的函数式写法。
- **文本**：节点数据带 `text: { value, x, y, editable, draggable }`，双击进入编辑（TextEditTool），`lf.editText(id)` 程序化编辑；文本位置可拖（全局开关 `nodeTextDraggable`）。
- **样式分层（主题系统）**：`getNodeStyle()` 默认合并 `graphModel.theme.baseNode → 类型主题（如 rect）→ properties.style → model.style`（RectNodeModel 源码已核实），任何一层可被 `setStyle/setStyles` 动态覆盖；主题还有 `dark/colorful/retro` 等 ThemeMode。
- **选中/hover 态**：Model 有 `isSelected / isHovered / isShowAnchor`（mobx observable）；选中时渲染 OutlineOverlay 描边框（outline 主题，hover 变体），hover 时显示锚点。
- **旋转与缩放**：`rotatable` + Rotate.tsx 渲染旋转控制点（rotate 属性，SVG matrix 变换）；`resizable` + ResizeControl（resizeRules 可校验是否允许缩放）；NodeResize 插件在 2.0 已废弃（能力并入核心）。
- **HTML/React/Vue 节点**：内置 `html` 节点 = SVG rect + `<foreignObject>`，重写 `setHtml(rootEl)` 可挂任意 DOM（只在 properties 变化时重挂，`shouldUpdate()` 优化）；`@logicflow/react-node-registry` 提供 `ReactNodeModel`，把 React 组件作为 `view` 注册（`register({type, view: ReactComponent, model: ReactNodeModel}, lf)`）；vue 同理有 `@logicflow/vue-node-registry`。

## 2.2 端口（连接桩 anchor）

- **端口叫 anchor（锚点），不是独立组件**：锚点是 Model 计算出的**坐标点数组**，而非 DOM 元素。定义方式：
  - `anchorsOffset: [{x, y} | [x, y]]`：相对节点中心的偏移列表（兼容历史 PointTuple 格式），生成 id 为 `${nodeId}_${index}` 的 AnchorConfig；
  - 重写 `getDefaultAnchor(): AnchorConfig[]`：完全自定义（RectNodeModel 默认返回**上/右/下/左四边中点**，id 为 `${id}_0`~`${id}_3`，源码已核实）；返回 `[]` 表示不显示锚点也不允许连接。
  - `anchors` getter 会套用节点的旋转矩阵（Matrix translate-rotate-translate）算出最终坐标。
- **渲染**：view/Anchor.tsx 按坐标画 `<g class="lf-anchor">`（两个 Circle：hover 大圈 + 常态小圈），样式来自 `getAnchorStyle()`（theme.anchor，可重写）；锚点 `edgeAddable: false` 可禁用该锚点起连。
- **交互（连线状态机）**：Anchor 组件用 `StepDrag`（onDragStart → onDragging → onDragEnd）：起连时选中节点并置顶、`autoExpand` 时鼠标靠近画布边缘自动平移画布；拖动中实时画预览线（默认直线 Line，可 `customTrajectory` 自定义曲线）；`targetNodeInfo()` 做命中检测（找到光标附近节点+最近锚点）；两侧规则校验 `isAllowConnectedAsSource / isAllowConnectedAsTarget`（sourceRules/targetRules 规则数组 + `getConnectedSourceRules/getConnectedTargetRules` 重写点），结果缓存并给目标节点设置 `ElementState.ALLOW_CONNECT / NOT_ALLOW_CONNECT`；落边时经 `graphModel.edgeGenerator` 生成边配置再 `graphModel.addEdge(...)`。
- **事件**：`anchor:dragstart / anchor:drag / anchor:dragend / anchor:drop / anchor:click / anchor:mousedown`、`connection:not-allowed`（校验失败，带 msg）。
- 边的起终点自动吸附最近锚点（`getBeginAnchor/getEndAnchor` 按两点距离最小选取），也支持 `sourceAnchorId/targetAnchorId` 精确指定。

## 2.3 连线样式

- **3 种内置边**：`line`（直线）、`polyline`（折线，拐点 `pointsList` 可拖动调整、可插入新折点）、`bezier`（贝塞尔，BezierAdjustOverlay 提供控制点调节手柄）。
- **端点**：`startPoint/endPoint` 由锚点计算；开启 `adjustEdgeStartAndEnd` 后边两端出现调整点（edgeAdjust 主题），可脱离节点拖动端点。
- **动画**：`openEdgeAnimation(edgeId)/closeEdgeAnimation(edgeId)` 或 model `isAnimation`；动画样式来自 theme.edgeAnimation（strokeDasharray 流动虚线、animationDuration 等，getEdgeAnimationStyle 可重写）。
- **箭头**：`arrowConfig: { markerStart, markerEnd }`（SVG marker，`url(#marker-end-${id})`），ArrowTheme 支持 `endArrowType: 'solid' | 'hollow' | 'diamond' | 'circle' | 'none'`。
- **边文本**：`text` + 位置按折线拐点计算（`getTextPosition()` 可重写），edgeText 主题（含背景 wrapPadding）。
- **选中/样式**：选中显示 edgeOutline 外框；`getEdgeStyle()` 合并 `theme.baseEdge → type 主题 → model.style`；自定义边同样走 `lf.register`（继承 LineEdgeModel/PolylineEdgeModel/BezierEdgeModel + 对应 View）。
- 用户手动连线默认使用 `setDefaultEdgeType(type)` 指定的类型（默认 polyline）。

## 2.4 画布交互

- **拖拽节点**：Dnd behavior + StepDrag；节点 `draggable` 属性，移动前过 `moveRules`（节点级 `addNodeMoveRules` + 图级 `nodeMoveRules`）校验 `isAllowMoveNode(deltaX, deltaY)`，可返回 `{x, y}` 分别禁止轴向。
- **缩放/平移**：TransformModel 统一管理 `SCALE_X/SCALE_Y/TRANSLATE_X/TRANSLATE_Y`；`translate()/translateCenter()/fitView(offset)/focusOn(id|coordinate)/resetTranslate()/setZoomMaxSize()`；`autoExpand` 时鼠标拖到画布边缘画布自动平移扩展。
- **框选**：MultipleSelectTool（tool/），拖出矩形选区；`getAreaElement(leftTop, rightBottom, wholeEdge, wholeNode)` 取区域内元素；选区相关事件 `selection:contextmenu` 等；SelectionSelect 插件可自定义框选行为。
- **对齐线（snapline）**：**内置**（SnaplineModel + SnaplineOverlay），默认开启（`options.snapline !== false`），`snaplineEpsilon` 控制吸附阈值，theme.snapline 控制样式；拖拽/创建节点时显示对齐参考线。
- **网格**：Grid overlay 背景网格（theme.grid 配置），非强制吸附网格（无内置 snapToGrid）。
- **右键菜单**：Menu 插件（见 §3），默认提供「删除 / 编辑文本 / 复制」。
- **快捷键**（keyboard/shortcut.ts 已核实，mousetrap）：`ctrl/cmd + c` 复制、`ctrl/cmd + v` 粘贴（平移 40px 错位粘贴）、`ctrl/cmd + z` 撤销、`ctrl/cmd + y` 重做、`backspace` 删除；文本编辑态（`graph.textEditElement`）自动让位；`keyboard.on(keys, fn)` 可注册自定义快捷键，`initDefaultShortcut` 先注册、插件后注册可覆盖。
- **堆叠/置顶**：`overlapMode`（DEFAULT / EDGE_TOP / INCREASE / STATIC 四种堆叠模式）+ 节点 `autoToFront`（选中自动置顶）+ `toFront(id)` / `setElementZIndex(id, n | 'top' | 'bottom')`。
- **双击/编辑**：双击节点文本进入编辑（TextEditTool）；节点可 `virtual`（虚拟节点，用于拖拽预览 fakeNode，不落图）。
- **事件总线**：`lf.on/off/once/emit`，事件名如 `node:click / node:contextmenu / node:properties-change / node:mouseenter / edge:click / blank:click / blank:contextmenu / selection:contextmenu / editConfig:changed`（Menu 插件源码中已核实多个事件名）。

---

# 3. 相关方向设计

| 方向 | LogicFlow 支持情况 | 说明（已核实） |
|---|---|---|
| 子流/子流程 | **不支持（原生）** | 核心 API 中无子流节点（无 parentId 概念）；BPMN 扩展（extension/bpmn-elements）覆盖 BPMN 规范元素（含子流程类元素，细节待核实）；业务上一般用分组节点 + 自定义实现 |
| 泳道 | **支持（插件）** | extension `pool` 插件（泳道/泳池，Pool），官方教程 tutorial/extension/pool |
| 分组 | **支持（插件）** | extension `dynamic-group`（新版动态分组 DynamicGroup，子节点移入移出自动调整组大小）+ `materials/group`（旧版 Group，2.0 标 deprecated）；注意仓库根目录有「分组功能Bug综合分析报告.md」，说明该功能历史坑多 |
| 节点折叠 | **不支持（内置）** | 无折叠 API；Model 有 `visible` 属性，折叠需用户自行控制子元素 visible 与显隐 |
| 运行状态 | **支持（独立引擎包）** | `@logicflow/engine` v0.1.2：浏览器/Node 均可执行的流程引擎（依赖 `@nyariv/sandboxjs` 沙箱执行脚本，browser 字段做了平台切换）；运行高亮可用 `setElementState(state, additionStateData)` + 自定义状态样式 |
| MiniMap | **支持（插件）** | extension `components/mini-map`（MiniMap），官方教程 tutorial/extension/mini-map |
| 属性面板 | **不支持（内置）** | 官方模式：监听 `node:click` / `node:properties-change` 事件，自己渲染面板；`lf.setProperties/getProperties` 改数据驱动重渲染 |
| 节点库（拖入） | **支持（插件）** | extension `components/dnd-panel`：`DndPanel` 类（pluginName='dndPanel'），`lf.setPatternItems(shapeList)` 配置 `ShapeItem {type, text, icon, label, className, disabled, properties, callback}`，按下时 `lf.dnd.startDrag({type, properties, text})` 拖拽创建（fakeNode 预览 + 对齐线） |
| 其他官方插件 | 支持 | `SelectionSelect`（框选）、`Snapshot`（截图/导出）、`Control`（缩放控制条）、`Highlight`（高亮）、`Label`、`flow-path`（流程路径）、`proximity-connect`（就近连线）、`curved-edge`（曲线边）、`insert-node-in-polyline`（折线中点插入节点）、`TurboAdapter`/`BpmnAdapter`（数据格式转换）、`auto-layout`（@logicflow/layout）、mindmap（脑图示例） |

**结论**：LogicFlow 是「内核（SVG 画布 + Model/View + 事件）+ 官方插件集市」路线，常见产品功能大多有官方插件；插件通过统一协议挂载（§5）。

---

# 4. 数据模型与核心架构

## 4.1 序列化数据结构（LogicFlow.tsx 命名空间类型，已核实）

```ts
// 节点（x/y 是节点中心坐标）
interface NodeConfig<P> {
  id?: string; type: string; x: number; y: number;
  text?: TextConfig | string;          // { value, x, y, editable?, draggable? }
  zIndex?: number; properties?: P;     // 业务数据（width/height/radius/style/textStyle 等约定俗成字段）
  virtual?: boolean;                   // 虚拟节点（拖拽预览）
  rotate?: number; rotatable?: boolean; resizable?: boolean;
  [key: string]: any;
}
interface NodeData extends NodeConfig { id: string; text?: TextConfig; }

// 边
interface EdgeConfig<P> {
  id?: string; type?: string;          // line | polyline | bezier | 自定义
  sourceNodeId: string; sourceAnchorId?: string;
  targetNodeId: string; targetAnchorId?: string;
  startPoint?: Point; endPoint?: Point;   // 锚点落点（吸附最近锚点后回填）
  text?: TextConfig | string; pointsList?: Point[];  // 折线拐点
  zIndex?: number; properties?: P;
}
interface EdgeData extends EdgeConfig { id: string; type: string; startPoint: Point; endPoint: Point; }

interface GraphData { nodes: NodeData[]; edges: EdgeData[] }   // 图的完整 JSON
```

**序列化要点**：`getData()` 只输出 `id/type/x/y/text/properties`（+rotate/zIndex），**运行态字段（isSelected/isHovered/isDragging/anchors 计算值等）不进入 JSON**；保存用 `lf.getGraphRawData()`（原始格式）或 `lf.getGraphData()`（受 adapterOut 影响）；加载用 `lf.render(data)` / `lf.renderRawData()`；`adapterIn/adapterOut` 是数据格式转换钩子（BPMN/Turbo 转换即基于此）。

## 4.2 模型与渲染分离（核心架构，源码已核实）

- **三层模型**：`LogicFlow`（实例门面，全部 API）→ `GraphModel`（图模型：`nodesMap/edgesMap`、addNode/addEdge/deleteNode、getNodeIncomingEdge/OutgoingNode、theme、eventCenter、transformModel、editConfigModel、idGenerator、edgeGenerator）→ `BaseNodeModel/BaseEdgeModel`（元素模型）。另有 `TransformModel`（视口变换）、`SnaplineModel`（对齐线）、`EditConfigModel`（编辑开关：isSilentMode、adjustEdgeStartAndEnd、nodeTextDraggable 等）。
- **Model 生命周期钩子**（全部 `@overridable`）：构造函数先 `initNodeData(data)` 再 `setAttributes()`；`properties` 变化时 `setAttributes()` 再次触发；`getData()/getHistoryData()` 输出可序列化数据。Model 字段用 mobx `@observable`，写操作包 `@action`。
- **View 层**：每个元素一个 preact 类组件实例（view/node/BaseNode.tsx、view/edge/BaseEdge.tsx），用 `observer()` 包装后对 Model 的 observable 字段做细粒度响应；`getShape()` 返回 SVG JSX。**注册表分离**：`lf.viewMap`（type→View 组件）与 `graphModel.modelMap`（type→Model 类）各自维护，`register/batchRegister` 同时写入两边，加载数据时按 `type` 查表实例化。
- **渲染骨架**：view/Graph.tsx 组织三层 overlay —— CanvasOverlay（SVG 主层：节点/边/锚点）、Grid/SnaplineOverlay/OutlineOverlay（辅助层）、domOverlay（DOM 层：菜单、编辑框、dnd 面板等）；`getPointByClient()` 做 client 坐标 ↔ 画布坐标换算（返回 `{domOverlayPosition, canvasOverlayPosition}`）。
- **执行引擎**：`@logicflow/engine` 独立包（不依赖 core），浏览器端可执行流程图逻辑（sandboxjs 沙箱），与画布解耦（API 细节待核实）。

## 4.3 关键源码文件路径（全部已核实存在）

```
packages/core/src/LogicFlow.tsx                 # 主类：register/addNode/addEdge/getGraphData/render/on/use
packages/core/src/options.ts                    # 初始化配置（plugins/disabledPlugins/snapline 等）
packages/core/src/constant/                     # EventType/ElementState/ModelType/OverlapMode/TextMode
packages/core/src/event/eventEmitter.ts         # 事件总线
packages/core/src/history/                      # undo/redo（getHistoryData 快照）
packages/core/src/keyboard/shortcut.ts          # 默认快捷键（复制/粘贴/撤销/重做/删除）
packages/core/src/tool/                         # MultipleSelectTool（框选）/ TextEditTool（文本编辑）
packages/core/src/model/GraphModel.ts           # 图模型（约 70KB，最大文件）
packages/core/src/model/TransformModel.ts       # 缩放平移
packages/core/src/model/SnaplineModel.ts        # 对齐线
packages/core/src/model/EditConfigModel.ts      # 编辑配置
packages/core/src/model/node/BaseNodeModel.ts   # 节点模型基类（anchors/规则/样式钩子）
packages/core/src/model/node/RectNodeModel.ts   # + Circle/Ellipse/Polygon/Diamond/Text/Html 各模型
packages/core/src/model/edge/BaseEdgeModel.ts   # 边模型基类（起终点/文本/动画/箭头）
packages/core/src/model/edge/PolylineEdgeModel.ts  # + Line/Bezier 各模型
packages/core/src/view/Graph.tsx                # 渲染骨架
packages/core/src/view/Anchor.tsx               # 连接桩（连线状态机）
packages/core/src/view/Control.tsx              # 缩放控制
packages/core/src/view/Rotate.tsx               # 旋转控制点
packages/core/src/view/node/BaseNode.tsx        # + RectNode/CircleNode/HtmlNode 等视图
packages/core/src/view/edge/BaseEdge.tsx        # + LineEdge/PolylineEdge/BezierEdge
packages/core/src/view/shape/                   # 纯 SVG 基础图形（Rect/Circle/Polygon/Text...）
packages/core/src/view/overlay/                 # CanvasOverlay/Grid/SnaplineOverlay/OutlineOverlay/BezierAdjustOverlay
packages/core/src/view/behavior/                # Dnd（拖拽行为）、snapline
packages/extension/src/                         # 插件（pool/dynamic-group/menu/dnd-panel/mini-map/selection-select/snapshot/...）
packages/engine/                                # 执行引擎
packages/react-node-registry/  packages/vue-node-registry/   # 框架适配
```

---

# 5. 可以学习复用之处

- **节点渲染与样式（多框架适配）**：学到了「内核只用最小渲染层（preact）+ 提供 registry 桥接 React/Vue，让核心保持框架无关」。怎么用：nodeflow-ui 把渲染内核与框架适配层分开，自定义节点渲染统一走「注册表 + 组件」接口；样式用「全局主题 → 类型主题 → 实例 style → properties.style」四层合并链 + `getXxxStyle()` 可重写钩子，避免样式散落。
- **端口与连线**：学到了「锚点是模型计算的坐标列表而非组件」——锚点不占 DOM，命中检测、吸附、边端点统一用同一份坐标数据。怎么用：nodeflow-ui 的 Handle 定义为「节点模型上的 anchor 描述（相对偏移 + id）」，渲染、连线命中、序列化三处共用。
- **画布交互（菜单系统）**：学到了「菜单等浮层作为插件，监听事件总线（node:contextmenu 等）渲染，含视口边界翻转逻辑」；快捷键用注册表 + 先内置后插件可覆盖的顺序。怎么用：nodeflow-ui 把右键菜单、快捷键、对齐线做成可插拔模块而非画进核心。
- **图模型与序列化**：学到了「模型实例（含运行态）与序列化数据分离：getData() 只导出业务字段 + type 字符串，加载时按 type 查 modelMap 还原类」；adapterIn/adapterOut 做格式转换层。怎么用：nodeflow-ui 的文档格式只存 `{nodes, edges}` + type 字符串，组件/模型经注册表还原，转换层独立。
- **性能优化**：学到了「mobx 细粒度响应（每个元素一个 observable Model）+ HtmlNode 只在 properties 变化时才重挂 DOM（shouldUpdate）+ virtual 假节点做拖拽预览」。怎么用：nodeflow-ui 让节点组件订阅自己的数据切片，坐标/属性变化分流更新；预览节点不进入正式数据。
- **扩展机制**：学到了「插件协议 = `pluginName` 静态属性 + `install/render/destroy` 方法，`lf.use()` 全局注册 / `plugins` 选项实例注册，`disabledPlugins` 可禁用」；元素扩展 = `register({type, view, model})` 双注册表。怎么用：nodeflow-ui 的插件系统定义统一生命周期，节点/边/端口一律 type 注册。

---

# 6. node 实现思路模板（TypeScript 骨架，参照 LogicFlow 真实 API）

> 以下为 nodeflow-ui 的 6 子模块实现骨架，所有 API 名称（NodeConfig/NodeData/AnchorConfig/register/getData/getGraphRawData/render/DndPanel/dnd.startDrag 等）均来自 LogicFlow 源码核实。

## ① Node 定义（继承 Model 自定义 + 注册）

```ts
// 数据层：纯 JSON（可序列化），x/y 为节点中心坐标
export interface NodeConfig<P = Record<string, unknown>> {
  id?: string; type: string; x: number; y: number;
  text?: { value: string; x: number; y: number; editable?: boolean; draggable?: boolean } | string;
  properties?: P; zIndex?: number; rotate?: number;
  [key: string]: unknown;
}

// 模型层：继承 BaseNodeModel（参照 RectNodeModel 的写法）
class UserTaskNodeModel extends RectNodeModel {
  // 钩子①：初始化/属性变化时设置形状
  setAttributes() {
    super.setAttributes();
    const { width = 200, height = 80, radius = 4 } = this.properties;
    this.width = width; this.height = height; this.radius = radius;
  }
  // 钩子②：样式（主题链：baseNode → rect → properties.style → this.style）
  getNodeStyle() {
    const style = super.getNodeStyle();
    return { ...style, stroke: '#1677ff', ...(this.properties.style || {}) };
  }
  // 钩子③：默认锚点（见②）
  getDefaultAnchor() { /* ... */ }
  // 钩子④：自定义序列化字段
  getData(): NodeData { return { ...super.getData(), properties: { ...this.properties, version: 1 } }; }
}

// 视图层：继承 RectNode（preact 类组件），getShape() 返回 SVG
class UserTaskNode extends RectNode {
  getShape() { /* 可完全自定义 <g> 内结构 */ }
}

// 注册（type → view + model 双注册表）
lf.register({ type: 'user-task', view: UserTaskNode, model: UserTaskNodeModel });
// 加载数据时 graphModel 按 node.type 查 modelMap 实例化对应 Model（type→模型映射）
```

## ② 端口 / Handle（anchor 锚点定义）

```ts
// 锚点是「模型上的相对偏移数组」，不是 DOM 组件 —— 渲染/命中/序列化共用
export type AnchorConfig = { id: string; x: number; y: number; edgeAddable?: boolean } & Record<string, unknown>;

class UserTaskNodeModel extends RectNodeModel {
  // 方式 A：相对中心偏移（自动生成 ${id}_${index}）
  anchorsOffset = [
    [0, -40], [100, 0], [0, 40], [-100, 0],   // 上/右/下/左（PointTuple 历史格式兼容）
  ];
  // 方式 B：重写 getDefaultAnchor 完全自定义（RectNodeModel 默认返回四边中点）
  getDefaultAnchor(): AnchorConfig[] {
    const { x, y, width, height } = this;
    return [
      { id: `${this.id}_0`, x, y: y - height / 2 },   // 上
      { id: `${this.id}_1`, x: x + width / 2, y },   // 右
      // ...
    ];
  }
  // 锚点样式钩子
  getAnchorStyle() { return { ...super.getAnchorStyle(), r: 6, fill: '#fff' }; }
  // 连线校验钩子（source 侧），target 侧对称：isAllowConnectedAsTarget
  isAllowConnectedAsSource(target, sourceAnchor, targetAnchor) {
    const base = super.isAllowConnectedAsSource(target, sourceAnchor, targetAnchor);
    if (!base.isAllPass) return base;
    return { isAllPass: this.type !== target.type, msg: '不允许同类节点相连' }; // 自定义规则
  }
}
// 实现要点：锚点坐标 = 节点中心 + 偏移（再套旋转矩阵）；边端点自动吸附最近锚点（getBeginAnchor 最近距离）；
// 连线时悬停命中 → 两侧规则校验 → 目标节点置 ALLOW_CONNECT / NOT_ALLOW_CONNECT 状态。
```

## ③ 数据流（节点间数据传递）

```ts
// LogicFlow 核心不内置数据流；两种官方思路：
// A. 图查询 API（UI 层自算）：incoming/outgoing 是 Model 上的 computed 属性
const incoming = nodeModel.incoming;   // { nodes, edges } 进入当前节点的元素
const outgoing = nodeModel.outgoing;   // { nodes, edges } 离开当前节点的元素
lf.getNodeIncomingNode(id); lf.getNodeOutgoingNode(id);   // 图级查询
lf.on('node:properties-change', ({ id, properties, preProperties }) => { /* 订阅数据变化，触发下游重算 */ });

// B. 执行引擎（@logicflow/engine，浏览器端可跑，沙箱执行脚本）
// 流程数据 → 引擎执行 → 节点状态驱动 UI（ElementState / setElementState(id, state, additionStateData) 高亮运行节点）

// nodeflow-ui 建议：图结构存 store + 事件订阅驱动；执行器做成可选模块（参照 @logicflow/engine 与 UI 解耦）
```

## ④ 渲染（SVG/HTML 双入口 + 状态态）

```tsx
// SVG 入口：View 类组件返回 SVG JSX
class UserTaskNode extends RectNode {
  getShape() {
    const { model } = this.props;                       // preact props 注入 model/graphModel
    const { x, y, width, height } = model;
    const style = model.getNodeStyle();
    return (
      <g>
        <rect x={x - width/2} y={y - height/2} width={width} height={height} rx={style.radius} {...style} />
        <text x={x} y={y} textAnchor="middle">{model.text.value}</text>
      </g>
    );
  }
}
// HTML 入口：HtmlNode.setHtml(rootEl)（foreignObject 内挂任意 DOM；只在 properties 变化时重挂）
class UserHtmlNode extends HtmlNode {
  setHtml(rootEl: SVGForeignObjectElement) { /* rootEl.appendChild(...) 或挂 React/Vue 组件 */ }
}
// 状态态：Model 提供 isSelected/isHovered/isShowAnchor（mobx observable），View 按状态追加渲染
// - selected → OutlineOverlay 描边（theme.outline）；hover → hover 变体样式 + 显示锚点
// - 坐标变化（x/y）只重算 transform/位置，properties 变化才重挂内容 —— 分开订阅
```

## ⑤ 交互（拖拽创建、连线起连/吸附/校验）

```ts
// 5a. 节点库拖入（DndPanel 插件模式）
const dndPanel = new DndPanel({ lf });
lf.setPatternItems([
  { type: 'user-task', label: '任务', icon: '/icons/task.svg', properties: { width: 200 } },
  { type: 'user-task', label: '禁用项', disabled: true, callback: (lf) => lf.alert?.('不可用') },
]);
// DndPanel onpointerdown → lf.dnd.startDrag({ type, properties, text })：
// 内部 createFakeNode(virtual 节点) 跟随鼠标预览 + 对齐线 snapline，落点 addNode

// 5b. 连线状态机（参照 view/Anchor.tsx 的 StepDrag）
// onDragStart: 记录起始锚点 (startX, startY)，选中节点并置顶
// onDragging:  画布坐标换算（getPointByClient → canvasOverlayPosition）；实时画预览线；
//              targetNodeInfo({x, y}, graphModel) 命中检测（就近节点+最近锚点）；
//              缓存校验结果 isAllowConnectedAsSource / isAllowConnectedAsTarget（Map 缓存 key: `${sourceId}_${targetId}_${anchorIds}`）
// onDragEnd:   校验通过 → graphModel.addEdge({ sourceNodeId, sourceAnchorId, startPoint,
//              targetNodeId, targetAnchorId, endPoint, type: 默认边类型 })；
//              失败 → 触发 connection:not-allowed（带 msg），目标节点恢复 DEFAULT 状态
// 吸附校验钩子：getConnectedSourceRules() / getConnectedTargetRules() 返回 { validate(node,target,srcA,tgtA), message }[]
```

## ⑥ 序列化（保存/加载 + type→模型映射）

```ts
// 保存：模型 getData() 剔除运行态（isSelected/isHovered/anchors 计算值不入 JSON）
const graphData: GraphData = lf.getGraphRawData();      // { nodes: NodeData[], edges: EdgeData[] }
// 或带格式转换：lf.getGraphData()（经 adapterOut）；BPMN/Turbo 互转 = 实现 adapterIn/adapterOut

// 加载：
lf.render({ nodes, edges });    // 或 renderRawData；内部：按 type 查 modelMap 实例化 Model → 建 View
// type→模型映射失败时：GraphModel 抛「不存在 xx 类型节点」警告（可预注册兜底类型）

// nodeflow-ui 要点（对齐 LogicFlow 设计）：
// 1) 文档只存 type 字符串 + 业务 properties，组件/模型由注册表还原；
// 2) 序列化白名单：id/type/x/y/text/properties/rotate/zIndex（节点）、
//    id/type/sourceNodeId/sourceAnchorId/targetNodeId/targetAnchorId/startPoint/endPoint/pointsList/text（边）；
// 3) undo/redo 基于 getHistoryData() 快照（history 模块），可重写以排除无关属性；
// 4) 坐标换算只经 TransformModel（SCALE_X/TRANSLATE_X...）与 getPointByClient。
```

---

# 信息来源（全部已联网核实）

**官方文档 / 官网**
- https://site.logic-flow.cn/ —— 新文档站（dumi）；https://docs.logic-flow.cn/ 旧文档（docsify SPA，未能直接抓取正文，仅确认站点存在）
- https://site.logic-flow.cn/tutorial/get-started —— 快速上手（SPA，正文经仓库文档源交叉核实）
- http://logicflow.cn/ —— 旧官网（GitHub About 区标注）

**GitHub / 源码（raw.githubusercontent.com/didi/LogicFlow/master/...，均返回 200 已核实）**
- README.md —— 定位、Apache-2.0、安装方式、快速上手代码（rect/circle 节点 + polyline 边 + `new LogicFlow({container, width, height})` + `lf.render(data)`）、AI 编程支持说明
- 仓库主页 github.com/didi/LogicFlow —— Stars 11.6k / Forks 1.4k / Watchers 105 / Issues 110、目录结构、许可证
- packages/core/package.json —— 版本 2.2.5、Apache-2.0、依赖（preact/mobx/mobx-preact/mousetrap/lodash-es/classnames/uuid）
- packages/core/src/LogicFlow.tsx —— 主类（register 两种方式/batchRegister/defaultRegister 内置 7 节点 3 边、addNode/addEdge/getNodeModelById/on/undo 等 API、adapterIn/adapterOut、插件安装机制、NodeConfig/NodeData/EdgeConfig/EdgeData/GraphData/Theme/MenuConfig/RegisterConfig 全部类型）
- packages/core/lib/LogicFlow.d.ts（jsdelivr @logicflow/core@2.2.5）—— 完整 API 签名（getGraphRawData/getGraphData/renderRawData/fitView/focusOn/setTheme/on/off/once/emit/static use 等）
- packages/core/src/model/node/BaseNodeModel.ts —— 节点模型基类（observable 字段、initNodeData/setAttributes/getData 生命周期、anchorsOffset/getAnchorsByOffset/getDefaultAnchor/anchors 旋转、isAllowConnectedAsSource/Target、moveRules、getNodeStyle/getTextStyle/getAnchorStyle 等钩子）
- packages/core/src/model/node/RectNodeModel.ts —— 默认锚点（四边中点 `${id}_0~3`）、setAttributes 读 properties、样式合并顺序
- packages/core/src/model/edge/BaseEdgeModel.ts —— 边模型（startPoint/endPoint、getBeginAnchor/getEndAnchor 最近锚点吸附、isAnimation、arrowConfig marker、getEdgeStyle/getEdgeAnimationStyle/getArrowStyle、setAnchors/initPoints、getData）
- packages/core/src/view/Anchor.tsx —— 连接桩渲染与连线状态机（StepDrag、targetNodeInfo、规则校验缓存、ALLOW_CONNECT/NOT_ALLOW_CONNECT、edgeGenerator、autoExpand 边缘平移、customTrajectory、锚点事件）
- packages/core/src/view/node/HtmlNode.tsx —— HTML 节点（foreignObject + setHtml(rootEl) + shouldUpdate 优化）
- packages/core/src/keyboard/shortcut.ts —— 默认快捷键（ctrl/cmd+c/v/z/y、backspace）
- packages/core/src/model/GraphModel.ts、TransformModel.ts、SnaplineModel.ts、EditConfigModel.ts（目录树已核实，GraphModel 为图模型枢纽）
- packages/core/src/model、view 目录树 —— 全部模型/视图文件清单（node/edge/shape/overlay/behavior/event/history/keyboard/tool/algorithm 等）
- packages/extension/src/index.ts —— 插件导出清单（bpmn*/turbo-adapter/pool/dynamic-group/insert-node-in-polyline/tools(label,snapshot,flow-path,auto-layout,proximity-connect)/components(control,menu,context-menu,dnd-panel,mini-map,selection-select,highlight)/materials(curved-edge,node-selection)/NodeResize(deprecated)/rect-label-node）
- packages/extension/src/components/menu/index.ts —— Menu 插件（pluginName='menu'、nodeMenu/edgeMenu/graphMenu/selectionMenu、默认菜单、菜单优先级 model.menu > type 菜单 > 默认、边界翻转定位）
- packages/extension/src/components/dnd-panel/index.ts —— DndPanel 插件（pluginName='dndPanel'、ShapeItem、setPatternItems、lf.dnd.startDrag）
- packages/extension/src 目录树 —— NodeResize/bpmn-adapter/bpmn-elements/bpmn-elements-adapter/dynamic-group/insert-node-in-polyline/mindmap/pool/turbo-adapter 等
- packages/engine/package.json + README.md —— @logicflow/engine v0.1.2（sandboxjs 沙箱、browser/node 双平台）
- packages/react-node-registry/README.md —— React 组件桥接（ReactNodeModel、register({type, view, model}, lf)）
- packages 目录树 —— core/engine/extension/layout/react-node-registry/vue-node-registry
- sites/docs（文档站源码，dumi）目录树及 tutorial 目录 —— tutorial/basic/{node,edge,instance}、tutorial/extension/{dynamic-group,label,layout,menu,mini-map,pool,proximity-connect,selection-select,snapshot}
- sites/docs/src/tutorial/basic/node/custom/customRect.ts —— 官方自定义节点示例（继承 RectNode/RectNodeModel + setAttributes/getTextStyle/getNodeStyle + register 注册）

**标注「待核实」事项**
- BPMN 子流程等 bpmn-elements 具体元素清单（目录已确认，逐个元素未读源码）
- @logicflow/vue-node-registry 用法细节（包存在已确认，源码未逐一读）
- @logicflow/engine 执行 API 细节（仅核实 package.json 与 README）
- star 数为 GitHub 主页标注（2026 年核实），未用 GitHub API 二次核对（匿名 API 限流 403）
