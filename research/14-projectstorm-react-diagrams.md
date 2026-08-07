# 14. ProjectStorm React Diagrams 深度调研

> 调研方式：联网核实 GitHub README、npm registry 元数据、jsDelivr 仓库文件树、GitBook 文档索引，以及约 25 个核心源码文件（raw.githubusercontent.com 直读 master 分支）。核实时间：2026 年（当前会话）。

## 1. 项目概览

- **一句话定位**：受 **Blender、Labview、Unreal Engine** 启发的流程/过程导向型 React 节点图库（README 原话 "A flow & process orientated diagramming library inspired by Blender, Labview and Unreal engine"），目标是让软件工程师在运行时重连程序、让软件更动态。
- **技术栈**：TypeScript + React（16+），样式使用 `@emotion/styled`；**渲染方式为 DOM（div）渲染节点 + SVG 渲染连线/选择框，非 Canvas**；monorepo（pnpm workspace）拆包：
  - `@projectstorm/react-diagrams`（聚合包，默认导出即带全套默认工厂的 engine 构造函数）
  - `@projectstorm/react-diagrams-core`（图模型 + 引擎 + 默认交互状态机）
  - `@projectstorm/react-diagrams-defaults`（默认 Node/Port/Link/Label 实现与样式）
  - `@projectstorm/react-diagrams-routing`（PathFinding A* 避障连线、RightAngle 正交连线、Dagre 布局）
  - `@projectstorm/react-canvas-core`（CanvasEngine、StateMachine、FactoryBank 等与图无关的通用底座）
  - `@projectstorm/geometry`（Point/Rectangle/BezierCurve 几何）
- **许可**：MIT（根目录 LICENSE 文件 + npm `license: "MIT"` 字段双重核实）。
- **社区与维护状态**：
  - npm `dist-tags.latest = 7.0.4`，发布于 **2024-02-15**（registry 的 `time.modified` 字段核实）；6.x 时代最后一次发布 6.7.4（2022-06-03）；维护者仅 dylanvorster。
  - GitBook 文档页面标注 "Last updated 5 years ago"，文档基本停留在 2019-2021 年；**项目处于低维护/基本停滞状态（未归档）**。
  - GitHub star 数：**待核实**（GitHub API 限流无法获取，需另行确认）。
- **URL 清单**：
  - 仓库：https://github.com/projectstorm/react-diagrams
  - README（master）：https://raw.githubusercontent.com/projectstorm/react-diagrams/master/README.md
  - 文档：https://projectstorm.gitbook.io/react-diagrams
  - DEMO：http://projectstorm.cloud/react-diagrams
  - NPM：https://www.npmjs.com/package/@projectstorm/react-diagrams（registry: https://registry.npmjs.org/@projectstorm/react-diagrams）

## 2. 节点流设计风格

### 2.1 节点外观

`DefaultNodeWidget`（`packages/react-diagrams-defaults/src/node/DefaultNodeWidget.tsx`，emotion styled 组件）：

- 圆角 `border-radius: 5px`，白色 11px sans-serif 文字。
- **背景色 = 节点 `color` 选项**，默认 `rgb(0,192,255)`（青色）。
- `border: solid 2px black`，**选中时边框变 `rgb(0,192,255)`**。
- 标题栏：半透明黑色 `rgba(0,0,0,0.3)` 横条，显示节点 name。
- 端口区：`linear-gradient(rgba(0,0,0,0.1), rgba(0,0,0,0.2))` 渐变背景，flex 分左右两列（左输入、右输出）。
- 节点本体 `NodeWidget`（core）是通用容器：`position: absolute`、`cursor: move`、`data-nodeid` 属性；用 **ResizeObserver 监听尺寸变化 → `node.updateDimensions()` + 逐个 `port.updateCoords()`**，保证端口坐标实时回填到模型（连线路由依赖）。

### 2.2 端口样式

`DefaultPortLabelWidget`（`packages/react-diagrams-defaults/src/port/DefaultPortLabelWidget.tsx`）：

- 端口本体是 **15×15 的方块**：`background: rgba(255,255,255,0.1)`（白色半透明），**hover 变黄绿色 `rgb(192,255,0)`**。
- 布局：输入端口方块在左 + 文本 label 在右；输出端口文本在左 + 方块在右；整行 `display:flex; align-items:center`。
- 位置语义：`DefaultPortModel` 的 `alignment` 取 `PortModelAlignment.LEFT`（in）或 `RIGHT`（out）（枚举还含 TOP/BOTTOM）；`in/out` 由 `options.in` 布尔表达。
- 包裹在 `PortWidget`（core）中：渲染 `<div class="port" data-name=...>`，`updateCoords()` 由 `engine.getPortCoords(port)` 计算（基于 DOM `getBoundingClientRect` 换算世界坐标）。
- 端口类型系统：`PortModelOptions` 支持 `maximumLinks`（`createLinkModel()` 在达到上限时返回 null 拒绝连线）；数据类型的颜色语义**没有内置**，需自定义。
- **端口可自由定位**（官方 docs/customizing/ports.md 确认）：`PortWidget` 支持 `style` 绝对定位，可放在节点任意位置（如菱形节点的四边中点），不限于左右两列；端口 widget 必须包在 `PortWidget` 内才能获得命中/连线能力。
- 官方连线语义（docs 确认）：`canLinkToPort(port)` 中 **port 参数是源端口**，由目标端口决定是否允许连接；`createLinkModel()` 由端口决定**生成什么类型的 LinkModel**（自定义连线类型的挂点）。

### 2.3 连线样式

`DefaultLinkModel.getSVGPath()`（`packages/react-diagrams-defaults/src/link/DefaultLinkModel.ts`）：

- **三次贝塞尔曲线**（`@projectstorm/geometry` 的 `BezierCurve`）：控制点偏移量 `curvyness: 50`，方向按端口 alignment（RIGHT→控制点右偏、LEFT→左偏、TOP→上偏、否则下偏）。
- 默认 `width: 3`、`color: 'gray'`、选中色 `selectedColor: 'rgb(0,192,255)'`。
- 多锚点（>2 个点）时按 `LinkWidget.generateLinePath` 逐段渲染直线段。
- 交互：**单击路径空白处添加中间锚点**（`DefaultLinkWidget.addPointToLink`，shift 键按住时不添加、锁定链接不添加、受 `maxNumberPointsPerLink`（默认 1000）限制）；`data-linkid`/`data-point` 属性挂在 SVG path 上供命中检测；未连接目标端口时渲染末端拖拽圆点。
- 增强路由（`react-diagrams-routing` 包）：`PathFindingLinkFactory`（A* 寻路避障绕节点）、`RightAngleLinkFactory`（正交连线）、`DagreEngine`（自动布局）。
- 标签：`LabelModel`/`DefaultLabelModel` 可挂在 link 上，工厂 `DefaultLabelFactory`。

### 2.4 画布交互

- 交互全部由**状态机**驱动（见第 4 节），默认组合（`DefaultDiagramState`）：
  - 空白处左键拖拽 → **平移画布**（`DragCanvasState`，改 model offset）；
  - 端口上按下 → **拖出连线**（`DragNewLinkState`，先 `createLinkModel` → `setSourcePort` → `addLink`，拖动时实时更新末端点，松开时 `canLinkToPort` 校验后 `setTargetPort`）；
  - 节点/连线端点上按下 → **拖拽移动**（`DragDiagramItemsState`，含把连线端点吸附到端口）；
  - **框选**：`SelectionBoxState` 画 SVG 选择框（`SelectionLayerModel`），按 boundingBox 完全包含判定选中（天然多选）；
  - 滚轮**缩放**（`ZoomCanvasAction`，围绕鼠标点）、可选 `PanAndZoomCanvasAction`；
  - **Delete 键删除**选中项（`DeleteItemsAction`）；触摸事件全套支持；
  - `zoomToFit` / `zoomToFitNodes` / `zoomToFitSelectedNodes` 视图适配。
- **没有**：对齐辅助线、右键菜单、shift 多选快捷键（多选靠框选）、吸附网格默认关闭（`gridSize: 0`，`getGridPosition` 有实现但默认不启用）。

## 3. 相关方向设计

| 方向 | 支持情况 | 说明 |
| --- | --- | --- |
| 子图 / 子流 / Node Group | 部分支持（Layer 层，非子图） | `CanvasModel` 有 `layers[]`，内置 `NodeLayerModel`/`LinkLayerModel`/`SelectionLayerModel`，可自定义多图层；**但无嵌套子图/子流复用能力** |
| 父子节点 / 分组 / 泳道 / 容器 | 不支持 | 无 group/泳道概念 |
| 节点折叠 / 隐藏端口 | 不支持 | 需自研（有 `isLocked` 锁、`extras` 自由扩展字段可承载） |
| 运行状态展示 | 不支持 | 纯编辑库，无执行引擎；但模型事件（`registerListener`）可自建状态染色 |
| MiniMap / 缩略图 | 不支持 | 需自研 |
| 侧边栏 / 属性面板 | 不支持 | 库不提供 UI 面板 |
| 节点库 / Palette | 不支持 | 仓库 demo `demo-drag-and-drop` 演示了自绘 tray + HTML5 drag 数据传递（`TrayItemWidget`），是官方推荐的实现方式 |

## 4. 数据模型与核心架构（重点）

### 4.1 三层分离架构

- **模型层**（`*Model`，纯 TS 类、不依赖 React）：`DiagramModel` / `NodeModel` / `PortModel` / `LinkModel` / `PointModel` / `LabelModel` / `LayerModel`。所有模型继承 `BaseEntity`（`id` 由 `Toolkit.UID()` 生成、`locked`、`clone()`、`registerListener()/fireEvent()` 事件机制）。
- **渲染层**（`*Widget`，React 组件）：`CanvasWidget` → `TransformLayerWidget`（应用 zoom/offset 变换）→ `SmartLayerWidget` → `NodeWidget`/`LinkWidget`/`PortWidget`/`LabelWidget` → 各 factory 生成的具体组件（如 `DefaultNodeWidget`）。
- **交互层**（`State` 状态机 + `ActionEventBus`）：见 4.4。
- **DiagramEngine 是三层之间的桥**：
  - `generateWidgetForNode(node)` / `generateWidgetForLink(link)`：经 factory 由模型生成 React 组件；
  - `getMouseElement(event)`：通过 DOM `data-*` 属性反查模型（`.port[data-name]` → `node[data-nodeid]` → `getPort`；`.point[data-id]` → link 的 PointModel；`[data-linkid]` → LinkModel；`.node[data-nodeid]` → NodeModel）；
  - `getPortCenter/getPortCoords/getNodeDimensions`：DOM 测量换算世界坐标，供连线路由与端口吸附。

### 4.2 模型字段要点（源码核实）

- **DiagramModel extends CanvasModel**：`zoom`（默认 100）、`gridSize`（默认 0）、`offsetX/offsetY`、`layers[]`（activeNodeLayer/activeLinkLayer）；`addNode/addLink/removeNode/removeLink`、`getNode(id)/getLink(id)`；`getSelectedEntities()/clearSelection()`。
- **NodeModel extends BasePositionModel**：`ports: {[name]: PortModel}` 字典（按 name 索引）；`width/height`（渲染后回填）；`setPosition` 时联动平移所有端口；`addPort/removePort/getPort/getPorts/getPortFromID`；`remove()` 时级联删除所连 links。
- **PortModel extends BasePositionModel**：`links: {[id]: LinkModel}`；`options: {name, alignment, maximumLinks, in?, label?}`；`createLinkModel()`（超限返回 null → 拒绝连线）；`canLinkToPort(port)`（默认 true，`DefaultPortModel` 实现为 `in !== in` 即输入只能连输出）；`reportPosition()` 把 link 端点同步到端口中心；`updateCoords(rect)`（渲染后回填宽高+坐标）。
- **LinkModel extends BaseModel**：`sourcePort/targetPort`、`points: PointModel[]`（默认 2 个：起点、终点）、`labels`；`setSourcePort/setTargetPort`（自动向端口注册/注销 link，并 fire `sourcePortChanged/targetPortChanged`）；`getFirstPoint/getLastPoint/getPointForPort/getPortForPoint`；`addPoint/removePoint/removeMiddlePoints`；`getSelectionEntities()` 规则（拖拽中的未连接端 point 也可选中）。
- **PointModel**：`{link, position}`，挂在 LinkModel 的 points 数组中。

### 4.3 Factory 工厂注册机制

- 继承链：`AbstractFactory(type)` → `AbstractModelFactory.generateModel(event)` → `AbstractReactFactory.generateReactWidget(event)`。
- `FactoryBank`：以 type 字符串为 key 的注册表，`registerFactory(factory)` 时**自动把 engine 注入 factory**（`setDiagramEngine`），`getFactory(type)` 找不到即抛错。
- `DiagramEngine` 持有 4 个 bank：`nodeFactories / linkFactories / portFactories / labelFactories`，另有 `layerFactories`（在 canvas-core）。
- 聚合包默认导出即一个"组装函数"（源码 `packages/react-diagrams/src/index.ts`）：`new DiagramEngine()` + 注册 `NodeLayerFactory/LinkLayerFactory/SelectionBoxLayerFactory/DefaultNodeFactory/DefaultLinkFactory/DefaultPortFactory/DefaultLabelFactory/PathFindingLinkFactory` + `pushState(new DefaultDiagramState())`。

### 4.4 State 工具状态机（交互层核心）

- `StateMachine`：`pushState(state)/popState()/setState(state)`；切换时调用 `state.activated(prev)` / `state.deactivated(next)`。
- `State` 基类：`registerAction(new Action({type: InputType.MOUSE_DOWN/MOUSE_MOVE/MOUSE_UP/TOUCH_*/KEY_DOWN/KEY_UP/WHEEL, fire}))`；`childStates` + `keys` 支持**分层状态机**（按键盘按键激活子状态，如 shift）；`transitionWithEvent(state, event)` 压栈并重放事件；`eject()` 弹出自身。
- `ActionEventBus`：`CanvasWidget` 把所有鼠标/触摸/滚轮事件 + `document` 级 keydown/keyup 转成 `fireAction` 分发；**事件总线按"当前状态栈"路由**。
- `AbstractDisplacementState`：所有拖拽状态的基类——记录 `initialX/Y` 与相对坐标，`handleMove` 计算 `displacementX/Y`（屏幕位移）与 `virtualDisplacementX/Y`（除以 zoom 的世界位移），子类实现 `fireMouseMoved`；MOUSE_UP → `eject()`。
- `DefaultDiagramState`（`react-diagrams-core/src/states/DefaultDiagramState.ts`）MOUSE_DOWN 分流：无元素 → `DragCanvasState`（平移）；命中 `PortModel` → `DragNewLinkState`（起连）；其他 → `DragDiagramItemsState`（拖拽移动）。
- `DragNewLinkState` 关键流程（连线交互范本）：MOUSE_DOWN → `port.createLinkModel()`（null 则 eject）→ `link.setSelected(true)` → `link.setSourcePort(port)` → `model.addLink(link)`；MOUSE_MOVE → 更新 `link.getLastPoint().setPosition(...)`（含 zoom/offset 换算）；MOUSE_UP → 命中 PortModel 且 `canLinkToPort` 通过则 `setTargetPort`，否则（`allowLooseLinks` 默认 true）保留为悬空线。

### 4.5 serialize / deserialize 序列化机制

- 全模型自描述 JSON，`serialize()` 递归组合（`BaseEntity.serialize` → `BaseModel` → `BasePositionModel` → 各实体）：

```jsonc
// DiagramModel
{
  "id": "...", "locked": false,
  "offsetX": 0, "offsetY": 0, "zoom": 100, "gridSize": 0,
  "layers": [
    { "id": "...", "type": "diagram-links", "isSvg": true, "transformed": false,
      "models": { "<linkId>": { "id": "...", "type": "default", "selected": false,
        "source": "<nodeId>", "sourcePort": "<portId>", "target": "<nodeId>", "targetPort": "<portId>",
        "points": [ { "id": "...", "x": 0, "y": 0 } ],
        "labels": [ /* LabelModel.serialize() */ ] } } },
    { "id": "...", "type": "diagram-nodes", "isSvg": false, "transformed": true,
      "models": { "<nodeId>": { "id": "...", "type": "default", "selected": false,
        "extras": null, "x": 100, "y": 100,
        "ports": [ { "id": "...", "type": "default", "name": "in", "alignment": "left",
          "parentNode": "<nodeId>", "links": ["<linkId>"], "in": true, "label": "in" } ],
        "name": "Node A", "color": "rgb(0,192,255)",
        "portsInOrder": ["<portId>"], "portsOutOrder": [] } } }
  ]
}
```

- **反序列化**由 `CanvasModel.deserializeModel(data, engine)` 驱动：构造 `DeserializeEvent`（含 `registerModel(model)` 与 `getModel(id): Promise<Model>`），逐层 `deserialize`；**id 引用延迟解析**——`LinkModel.deserialize` 里 `event.getModel(data.sourcePort).then(port => this.setTargetPort(port))`，`registerModel` 时 resolve 对应 promise，解决"link 先于 node 反序列化"的环依赖。
- 模型实例化全靠 **`type` → factory 映射**：`engine.getFactoryForPort(port.type).generateModel({})` / `engine.getFactoryForLayer(layer.type).generateModel(...)` 等；反序列化前必须已注册对应 factory（否则 `FactoryBank.getFactory` 抛错）。
- 保存 = `JSON.stringify(model.serialize())`；加载 = `model.deserializeModel(json, engine)`（demo-serializing 示例）。

### 4.6 关键源码文件路径（master 分支）

```
packages/react-diagrams-core/src/
├── DiagramEngine.ts                 # 引擎：factory banks、getMouseElement、坐标换算、zoomToFit
├── models/DiagramModel.ts           # 图模型：layers、addNode/addLink、getNode/getLink
├── entities/
│   ├── node/NodeModel.ts            # ports 字典、width/height、addPort/removePort
│   ├── node/NodeWidget.tsx          # 通用节点容器：ResizeObserver、data-nodeid、generateWidgetForNode
│   ├── port/PortModel.ts            # links 字典、alignment、createLinkModel/canLinkToPort/reportPosition
│   ├── port/PortWidget.tsx          # <div class="port" data-name>、updateCoords
│   ├── link/LinkModel.ts            # source/targetPort、points、labels、异步反序列化
│   ├── link/PointModel.ts
│   ├── link/LinkWidget.tsx          # generateLinePath、锚点添加
│   ├── link-layer/  node-layer/  label/   # LayerModel 子类与工厂
└── states/
    ├── DefaultDiagramState.ts       # 默认状态机：MOUSE_DOWN 分流（画布/端口/其他）
    ├── DragNewLinkState.ts          # 拖拽起连：createLinkModel→setSourcePort→addLink→setTargetPort
    └── DragDiagramItemsState.ts     # 拖拽移动 + 端点吸附端口

packages/react-canvas-core/src/
├── CanvasEngine.ts                  # model/eventBus/stateMachine/layerFactories、repaintCanvas、getRelativePoint
├── core/FactoryBank.ts              # type→factory 注册表
├── core/AbstractFactory.ts / AbstractModelFactory.ts / AbstractReactFactory.ts
├── core-state/State.ts / StateMachine.ts / AbstractDisplacementState.ts
├── states/DragCanvasState.ts / SelectionBoxState.ts / MoveItemsState.ts / SelectingState.ts / DefaultState.ts
├── core-models/BaseEntity.ts / BaseModel.ts / BasePositionModel.ts   # id/事件/锁/序列化基类
├── entities/canvas/CanvasModel.ts   # zoom/offset/gridSize/layers、deserializeModel（promise 引用解析）
├── entities/canvas/CanvasWidget.tsx # 渲染入口：事件→ActionEventBus、layer 渲染
└── entities/layer/LayerModel.ts / TransformLayerWidget.tsx / SmartLayerWidget.tsx

packages/react-diagrams-defaults/src/
├── node/DefaultNodeModel.ts / DefaultNodeFactory.tsx / DefaultNodeWidget.tsx
├── port/DefaultPortModel.ts / DefaultPortFactory.tsx / DefaultPortLabelWidget.tsx
├── link/DefaultLinkModel.ts / DefaultLinkFactory.tsx / DefaultLinkWidget.tsx / DefaultLinkPointWidget.tsx / DefaultLinkSegmentWidget.tsx
└── label/DefaultLabelModel.tsx / DefaultLabelFactory.tsx / DefaultLabelWidget.tsx

packages/react-diagrams-routing/src/
├── link/PathFindingLinkFactory.tsx / PathFindingLinkModel.ts / PathFindingLinkWidget.tsx  # A* 避障
├── link/RightAngleLinkFactory.tsx / RightAngleLinkModel.ts / RightAngleLinkWidget.tsx      # 正交
└── dagre/DagreEngine.ts             # dagre 自动布局
```

## 5. 可以学习复用之处

### 5.1 模型/渲染/交互三层分离架构

- **学到了**：模型是纯 TS 类 + 事件（`registerListener/fireEvent`），渲染层是 React 组件（Widget），交互层是状态机；引擎负责"模型 ↔ DOM"双向换算（`getMouseElement` 用 `data-*` 属性反查、`getPortCoords` 用 getBoundingClientRect 正算）。
- **怎么用**：nodeflow-ui 的 store/model 层保持与 React 解耦（便于测试与序列化）；DOM 元素上打 `data-nodeid/data-portname/data-linkid` 属性作为命中检测的稳定契约；渲染尺寸变化（ResizeObserver）回填到模型，保证连线路由永远基于最新几何。

### 5.2 工厂注册机制

- **学到了**：`type` 字符串是模型与工厂的公共键；`AbstractModelFactory.generateModel` 负责实例化、`AbstractReactFactory.generateReactWidget` 负责渲染，注册进 `FactoryBank` 时自动注入引擎；序列化/反序列化、命中检测、渲染全部经 factory 分发。
- **怎么用**：nodeflow-ui 定义 `type → { createModel, renderComponent }` 注册表；新增节点类型 = 新增一个注册项，零散改动；反序列化与渲染共用同一注册表，天然保证"能存就能读、能读就能画"。

### 5.3 状态机驱动交互

- **学到了**：一次拖拽 = 一个 State（进入记录初始值、移动计算位移、结束 eject）；`AbstractDisplacementState` 统一处理 displacement 与 virtualDisplacement（zoom 归一）；`DefaultDiagramState` 用一次 MOUSE_DOWN 分流决定进入哪个子状态；子状态可用按键（keys）分层激活。
- **怎么用**：nodeflow-ui 的每个交互模式（拖节点、拖连线、框选、平移、缩放）独立成状态对象，事件总线路由到当前状态；交互可整体替换（换状态机 = 换交互范式），利于做"编辑模式/只读模式/演示模式"切换。

### 5.4 图模型与序列化

- **学到了**：全模型递归 `serialize()` 产出自描述 JSON；`id` 引用（link→port/node）用 `registerModel + getModel(): Promise` **延迟解析**解决反序列化顺序问题；`extras` 字段承载业务自由数据。
- **怎么用**：nodeflow-ui 序列化格式保持"type 驱动 + 引用用 id + 业务数据放 extras/自定义字段"；反序列化先建空模型再异步接引用（或两次遍历：先实例化全部实体、再连接引用），避免手写顺序依赖。

### 5.5 扩展机制

- **学到了**：一切皆可替换——自定义 NodeModel/PortModel/LinkModel + 对应 Factory 注册即可；连路由都能换（PathFinding/RightAngle）；LabelModel 可挂 link；演示 demo（custom-node1、custom-link1/2、drag-and-drop、dynamic-ports）就是官方扩展教程。
- **怎么用**：nodeflow-ui 提供"三件套"扩展点（模型类 + 工厂 + 组件），文档化 `createLinkModel/canLinkToPort` 等钩子；连线类型也走 factory 注册（贝塞尔/正交/避障可并存）。

### 5.6 性能优化

- **学到了**：`PeformanceWidget`（对比模型 serialize 结果，未变化则跳过子树重渲染）；拖画布期间 `layer.allowRepaint(false)` 只动 transform；`repaintCanvas` 支持 debounce（`repaintDebounceMs`）。
- **怎么用**：nodeflow-ui 大图场景：节点内容 memo + 只重渲染受影响子树；拖拽平移期间用 CSS transform 而非重排布局。

## 6. node 实现思路模板

以下骨架引用 react-diagrams 真实 API 名称，可直接照着写。

### 6.1 Node 定义（继承 NodeModel + NodeFactory 注册）

```ts
// 模型：继承 NodeModel（core），options 可自由扩展
import { NodeModel, DiagramEngine, DefaultPortModel } from '@projectstorm/react-diagrams-core';
import { AbstractReactFactory, BasePositionModelOptions } from '@projectstorm/react-canvas-core';

export interface MyNodeOptions extends BasePositionModelOptions {
  name?: string;
  color?: string;   // 节点背景色（DefaultNodeWidget 读取）
}

export class MyNodeModel extends NodeModel {
  constructor(options: MyNodeOptions = {}) {
    super({ type: 'my-node', name: 'Untitled', color: 'rgb(0,192,255)', ...options });
    // 端口在构造时定义（或由 deserialize 重建）
    this.addPort(new DefaultPortModel({ in: true,  name: 'input',  label: '输入' }));
    this.addPort(new DefaultPortModel({ in: false, name: 'output', label: '输出' }));
  }
  // 业务字段：放 options.extras 或自定义字段（记得实现 serialize/deserialize）
}

// 工厂：type 字符串必须与模型 serialize 中的 type 一致
export class MyNodeFactory extends AbstractReactFactory<MyNodeModel, DiagramEngine> {
  constructor() { super('my-node'); }
  generateModel(): MyNodeModel { return new MyNodeModel(); }
  generateReactWidget(event: { model: MyNodeModel }): JSX.Element {
    return <MyNodeWidget node={event.model} engine={this.engine} />;
  }
}

// 注册（组装函数，参考聚合包默认导出）
const engine = new DiagramEngine();
engine.getNodeFactories().registerFactory(new MyNodeFactory());
// 需要默认工厂时：registerFactory(new DefaultNodeFactory()) 等
engine.getStateMachine().pushState(new DefaultDiagramState());
```

### 6.2 端口 / Handle

```ts
// 内置 DefaultPortModel：in 布尔决定方向与 alignment（LEFT/RIGHT）
const inPort = new DefaultPortModel({ in: true, name: 'in', label: '输入',
  maximumLinks: 1 });            // 可选：限制连接数（超限 createLinkModel 返回 null）
const outPort = new DefaultPortModel({ in: false, name: 'out', label: '输出' });

node.addPort(inPort);            // 按 name 索引；DefaultNodeModel 另维护 portsIn/portsOut 顺序
node.removePort(port);           // 自动断开所连 links（link.clearPort）

// 连线校验钩子：默认输入只能连输出（in !== in）
// 自定义类型校验：重写 canLinkToPort(port) { return this.options.type === 'x'; }
// 自定义连线类型：重写 createLinkModel() { return new MyLinkModel(); }

// 动态端口（demo-dynamic-ports 做法）：
node.addPort(new DefaultPortModel({ in: true, name: `in-${n}`, label: `输入 ${n}` }));
```

### 6.3 数据流（节点间数据传递）

react-diagrams **不含执行引擎**（纯编辑库），nodeflow-ui 需自建：

```ts
// 1) 读图：遍历连边
const model = engine.getModel();
for (const link of model.getLinks()) {
  const src = link.getSourcePort();   // PortModel | null
  const dst = link.getTargetPort();
  // 2) 拓扑排序（按 link 方向）后逐节点求值：
  //    node.getInPorts() 收集上游值 → 节点执行 → 结果写 node.getOutPorts()
}
// 3) 类型/值校验：可在 PortModel 子类加 dataType 字段 + canLinkToPort 里做类型匹配
// 4) 结果展示：节点模型上加 runState（'idle'|'running'|'success'|'error'）字段，
//    渲染组件读它染色；模型变更后 engine.repaintCanvas()
```

### 6.4 渲染

```ts
// 通用容器用 core 的 NodeWidget（absolute 定位 + data-nodeid + ResizeObserver 回填尺寸），
// 具体外观由 factory 生成的自定义组件负责：

export interface MyNodeWidgetProps { node: MyNodeModel; engine: DiagramEngine; }
export const MyNodeWidget: React.FC<MyNodeWidgetProps> = ({ node, engine }) => (
  <div style={{ background: node.getOptions().color,
               border: `2px solid ${node.isSelected() ? 'rgb(0,192,255)' : '#000'}` }}>
    <div className="title">{node.getOptions().name}</div>
    <div className="ports">
      <div className="ports-in">{node.getInPorts().map(p =>
        <PortWidget key={p.getID()} engine={engine} port={p}>
          <div className="port-dot" />   {/* 端口命中区域 */}
        </PortWidget>)}</div>
      <div className="ports-out">{/* 同左，渲染 out 端口 */}</div>
    </div>
  </div>
);
// 选中态：node.registerListener({ selectionChanged: () => forceUpdate() })（NodeWidget 已内置）
```

### 6.5 交互（状态机：拖拽创建、连线起连/校验）

```ts
// 连线起连（直接复用 DragNewLinkState，挂到 DefaultDiagramState 的端口分支）：
// MOUSE_DOWN(端口) → port.createLinkModel() → link.setSourcePort(port)
//                  → model.addLink(link) → port.reportPosition()
// MOUSE_MOVE → link.getLastPoint().setPosition(世界坐标) → engine.repaintCanvas()
// MOUSE_UP   → 命中端口 && port.canLinkToPort(target) ? link.setTargetPort(target)
//            : (allowLooseLinks ? 保留悬空线 : link.remove())

// 自定义拖拽状态模板：
export class MyDragState extends AbstractDisplacementState<DiagramEngine> {
  constructor() {
    super({ name: 'my-drag' });
    this.registerAction(new Action({
      type: InputType.MOUSE_DOWN,
      fire: (e: ActionEvent<React.MouseEvent>) => {
        this.target = this.engine.getMouseElement(e.event); // 模型命中
        this.start = this.target.getPosition();
      }
    }));
    // MOUSE_MOVE 由 AbstractDisplacementState 自动转发到 fireMouseMoved
  }
  fireMouseMoved(event: AbstractDisplacementStateEvent) {
    this.target.setPosition(this.start.x + event.virtualDisplacementX,
                            this.start.y + event.virtualDisplacementY); // 世界位移
    this.engine.repaintCanvas();
  }
}
// 挂载：engine.getStateMachine().pushState(new MyDragState());
// 或自定义 DefaultDiagramState 子类在 MOUSE_DOWN 里 transitionWithEvent 分流
```

### 6.6 序列化

```ts
// 保存：JSON.stringify(model.serialize())
const json = JSON.stringify(engine.getModel().serialize());

// 加载：反序列化前必须注册全部用到的 factory（type→构造器映射），
// 否则 FactoryBank.getFactory(type) 抛 "Cannot find factory with type [...]"
const model = new DiagramModel();
model.deserializeModel(JSON.parse(json), engine);
engine.setModel(model);

// 自定义模型字段的序列化：重写 serialize()/deserialize()
serialize() {
  return { ...super.serialize(), myField: this.options.myField };
}
deserialize(event: DeserializeEvent<this>) {
  super.deserialize(event);
  this.options.myField = event.data.myField;
}
// 注意：link 的 source/target 引用是 id 字符串，反序列化时用
// event.getModel(data.sourcePort).then(port => link.setSourcePort(port)) 延迟解析
```

## 信息来源

以下 URL 均为本次调研实际核实（web_fetch 成功读取；标注"待核实"的除外）：

- 仓库 README（master 分支）：https://raw.githubusercontent.com/projectstorm/react-diagrams/master/README.md
- npm registry 元数据（版本时间线 / MIT / 依赖结构 / 7.0.4 @ 2024-02-15）：https://registry.npmjs.org/@projectstorm/react-diagrams
- GitBook 文档首页与 llms.txt 索引：https://projectstorm.gitbook.io/react-diagrams 、https://projectstorm.gitbook.io/react-diagrams/llms.txt
- 官方文档正文（仓库内，raw 核实）：
  - docs/customizing/nodes.md（自定义节点三件套：DiamondNodeModel/Widget/Factory 完整示例）
  - docs/customizing/ports.md（自定义端口 widget、alignment、canLinkToPort/createLinkModel 语义）
- 仓库文件树（jsDelivr，master）：https://data.jsdelivr.com/v1/packages/gh/projectstorm/react-diagrams@master?structure=flat
- 核心源码（raw.githubusercontent.com，master 分支）：
  - packages/react-diagrams-core/src/DiagramEngine.ts
  - packages/react-diagrams-core/src/models/DiagramModel.ts
  - packages/react-diagrams-core/src/entities/node/NodeModel.ts
  - packages/react-diagrams-core/src/entities/port/PortModel.ts
  - packages/react-diagrams-core/src/entities/link/LinkModel.ts
  - packages/react-diagrams-core/src/entities/node/NodeWidget.tsx
  - packages/react-diagrams-core/src/entities/port/PortWidget.tsx
  - packages/react-diagrams-core/src/states/DefaultDiagramState.ts
  - packages/react-diagrams-core/src/states/DragNewLinkState.ts
  - packages/react-diagrams-core/src/states/DragDiagramItemsState.ts
  - packages/react-diagrams-core/src/index.ts
  - packages/react-diagrams/src/index.ts
  - packages/react-canvas-core/src/CanvasEngine.ts
  - packages/react-canvas-core/src/core/FactoryBank.ts
  - packages/react-canvas-core/src/core/AbstractFactory.ts
  - packages/react-canvas-core/src/core/AbstractModelFactory.ts
  - packages/react-canvas-core/src/core/AbstractReactFactory.tsx
  - packages/react-canvas-core/src/core-state/State.ts
  - packages/react-canvas-core/src/core-state/StateMachine.ts
  - packages/react-canvas-core/src/core-state/AbstractDisplacementState.ts
  - packages/react-canvas-core/src/states/DragCanvasState.ts
  - packages/react-canvas-core/src/states/SelectionBoxState.ts
  - packages/react-canvas-core/src/core-models/BaseEntity.ts
  - packages/react-canvas-core/src/core-models/BaseModel.ts
  - packages/react-canvas-core/src/core-models/BasePositionModel.ts
  - packages/react-canvas-core/src/entities/canvas/CanvasModel.ts
  - packages/react-canvas-core/src/entities/canvas/CanvasWidget.tsx
  - packages/react-canvas-core/src/entities/layer/LayerModel.ts
  - packages/react-diagrams-defaults/src/node/DefaultNodeModel.ts
  - packages/react-diagrams-defaults/src/node/DefaultNodeWidget.tsx
  - packages/react-diagrams-defaults/src/node/DefaultNodeFactory.tsx
  - packages/react-diagrams-defaults/src/port/DefaultPortModel.ts
  - packages/react-diagrams-defaults/src/port/DefaultPortLabelWidget.tsx
  - packages/react-diagrams-defaults/src/link/DefaultLinkModel.ts
  - packages/react-diagrams-defaults/src/link/DefaultLinkWidget.tsx
- GitHub API（star 数，本次因 rate limit 未取到，标注待核实）：https://api.github.com/repos/projectstorm/react-diagrams
