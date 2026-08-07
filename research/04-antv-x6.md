# AntV X6 深度调研（nodeflow-ui 设计参考）

> 调研时间：2026-03（所有数据以下方「信息来源」的 URL 核实为准）
> 调研对象：X6 3.x（npm `@antv/x6@3.1.7`，GitHub master 分支）

---

# 1. 项目概览

**一句话定位**：X6 是蚂蚁集团 AntV 团队开源的「图编辑引擎」——基于 HTML 和 SVG 的底层渲染，提供低门槛自定义能力与开箱即用的内置扩展，用于快速构建 DAG 图、ER 图、流程图、血缘图等图编辑应用。

**技术栈**（已核实）：
- 语言：TypeScript（源码全部 TS，含完整 `.d.ts` 类型声明）
- 渲染：SVG 为主（`<svg>` 画布 + `markup/attrs` 描述节点 DOM），复杂节点用 SVG `foreignObject` 内嵌 HTML / React / Vue / Angular
- 架构：MVC 双层（Model 层 `Cell/Node/Edge` 数据模型 + View 层 `CellView/NodeView/EdgeView` 渲染视图，`Graph` 为控制器/容器）
- 运行时依赖：`lodash-es`、`mousetrap`（快捷键）、`dom-align`、`utility-types`（极轻，bundle 限制 gzip ≤ 200 KB）
- 发布形态：ESM + CJS + UMD 三份产物；`engines.node >= 20`；浏览器端无框架绑定（框架绑定靠独立包 `@antv/x6-react-shape` 等）

**许可与社区**（2026-03 核实）：
- License：MIT
- GitHub：6.7k stars / 1.9k forks / 61 watching / 7,261 commits（仓库 `antvis/X6`）
- 维护状态：活跃。3.x 仍在持续发版（npm 最新 3.1.7）；文档站有 3.x 完整中文教程 + API 文档
- npm：`@antv/x6`，最新版本 3.1.7

**URL 清单**：
- 仓库：https://github.com/antvis/X6
- 官网/文档：https://x6.antv.antgroup.com
- npm：https://www.npmjs.com/package/@antv/x6
- React 节点包：https://www.npmjs.com/package/@antv/x6-react-shape

---

# 2. 节点流设计风格

## 2.1 节点外观

- **渲染方式分档**（官方推荐策略）：
  - 节点内容简单且需求固定 → 用 **SVG 节点**（`rect/circle/ellipse/polygon/polyline/path/image/html` 等内置 shape）
  - 复杂节点 → 用项目自身框架渲染（React/Vue/Angular/HTML），通过 SVG `foreignObject` 内嵌
- **`markup` + `attrs` 定制模型**（X6 最核心的样式机制，类比「markup ≈ HTML，attrs ≈ CSS」）：
  - `markup` 声明节点 DOM 树（`tagName` + `selector` 命名 + 嵌套 `children`）
  - `attrs` 按 `selector` 批量设置属性，如 `attrs: { body: { fill: '#fff', rx: 6 }, label: { text: 'hello' } }`
  - 内置特殊属性：`refWidth/refHeight`（相对宽高）、`refX/refY`（相对定位）、`ref`（引用其他 selector）——渲染时自动解析，非 SVG 原生属性
- **自定义节点复用**：`Node.define({ ... })` 定义一次，之后用 `shape` 名创建即复用；支持 `inherit` 继承已有节点
- **HTML 节点注意**：`foreignObject` 内元素 CSS 避免 `position:absolute/relative`、`transform`、`opacity`，否则出现内容不全/闪烁的兼容性问题
- **React 节点**：独立包 `@antv/x6-react-shape`，`register({ shape, width, height, component, effect })` 注册组件即用；`effect: ['data']` 声明当 data 变化时重渲染组件（X6 3.x 须配 x6-react-shape 3.x，且要求 React ≥ 18）

## 2.2 端口样式（连接桩 Port）

- **数据结构**：`ports: { groups: { [groupName]: PortGroupMetadata }, items: PortMetadata[] }`；`PortGroupMetadata` 含 `markup / attrs / zIndex / position / label`；`PortMetadata` 含 `id / group / args / markup / attrs / zIndex / label`（item 继承 group 的默认值，可覆盖）
- **默认端口形状**：半径为 10px 的圆（`portMarkup` 默认 `{ tagName: 'circle', attrs: { r: 10, fill: '#fff', stroke: '#000' } }`），端口标签默认 `text` 元素
- **位置算法**（只能配在 `groups.position`，通过注册表 `portLayoutRegistry` 查找）：
  - `absolute`：绝对定位（`{ x, y }` 支持百分比字符串或 `[0,1]` 比例）
  - `left / right / top / bottom`：矩形节点四边均匀分布（`strict` 严格等分、`dx/dy` 偏移、`angle` 旋转）
  - `line`：沿自定义线段均匀分布
  - `ellipse`：沿椭圆圆弧按步长分布（`start` 起始角、`step` 步长）
  - `ellipseSpread`：沿椭圆整周均匀分布
  - 自定义：`Graph.registerPortLayout('sin', fn)` 注册，fn 签名见第 4 节
- **连接桩标签位置算法**（`portLabelLayoutRegistry`）：`left/right/top/bottom/inside/outside/insideOriented/outsideOriented/radial/radialOriented`
- **连接桩 magnet**：端口/节点 `attrs` 中任意元素带 `magnet: true` 即成为「可拉出连线」的把手（详见 2.4）
- **动态增删**：`node.addPort / addPorts / insertPort / removePort / removePorts / getPortsByGroup / portProp(id, path, value)`，删除端口时自动清理挂在该端口上的边（`processRemovedPort`）

## 2.3 连线样式

- **边的构成**：`source/target`（TerminalData：`{ cell, port }` 或 `{ x, y }` 坐标点）+ `vertices`（路径点）+ `router`（路由）+ `connector`（连接器）+ `labels`（标签）+ 箭头 `sourceMarker/targetMarker`
- **路由 router**（决定经过哪些点）：`normal`（直线）、`orth`（正交/曼哈顿，每段水平或垂直）、`oneSide`、`manhattan`（曼哈顿避障）、`metro`（地铁线）、`er`（ER 图样式）
- **连接器 connector**（把点加工成 SVG pathData）：`normal`、`rounded`（倒角圆弧）、`smooth`（贝塞尔平滑）、`jumpover`（跨线跳转，画电路图用）
- **箭头 marker**：内置 `block / classic / diamond / cross / async / path / circle / circlePlus / ellipse`，默认自带 `classic` 箭头；自定义箭头只需定义「向左指向坐标原点」的 path，X6 自动计算方向
- **边默认结构**：`Shape.Edge` 含 `line`（可见 path）与 `wrap`（透明宽 path，用于响应交互命中）两个 selector
- **边动画**：支持 `cell.animate()`（Web Animations API，`KeyframeEffect`）以及 `translate(..., { transition: true })` 过渡动画；边标签 `labels` 支持多标签、按 `distance`（0~1 百分比或像素）定位、`keepGradient/ensureLegibility` 自动随路径旋转

## 2.4 画布交互

- **画布配置**：`new Graph({ container, width/height/autoResize, background, grid, panning, mousewheel })`；网格是「渲染/移动的最小单位」（默认 10px，`grid.size` 可调，支持 `dot/mesh/doubleMesh` 等类型）
- **平移缩放**：`panning: true` 按住鼠标拖动画布；`mousewheel: true` 滚轮缩放；API：`zoom(±)/zoomTo/zoomToFit({maxScale})/centerContent()/translate()`
- **框选/多选**：Selection 插件——`rubberband` 框选（`strict` 严格全包含）、`multiple` 点击多选（ctrl/meta 修饰键）、`movable` 拖动选框批量移动、`filter` 过滤可选中项、`eventTypes`（`leftMouseDown | mouseWheelDown`）+ `modifiers`（`alt/ctrl/meta/shift/space`，支持 `|` 或 `&` 组合）
- **对齐线**：Snapline 插件——`tolerance` 吸附精度（默认 10px）、`sharp` 短线模式、`resizing` 调整大小时也触发、`filter` 指定哪些节点参与、自动消失（`clean`）
- **连线交互**（X6 最巧妙的设计）：只要元素带 `magnet: true` 属性（连接桩常规做法），按下即可拉出新边；配合 `connecting` 配置做完整校验链：`allowBlank/allowLoop/allowNode/allowEdge/allowPort/allowMulti` + `validateMagnet`（按下时能否起连）+ `validateConnection`（拖动中能否吸附）+ `validateEdge`（松手后是否生效）+ `createEdge`（自定义新边样式）+ `highlighting`（`magnetAvailable/magnetAdsorbed` 高亮反馈）
- **交互开关**：`interacting` 可整体 `false`（纯预览）或逐项 `nodeMovable/magnetConnectable/edgeMovable/edgeLabelMovable/arrowheadMovable/vertexMovable/vertexAddable/vertexDeletable`（值可为 boolean 或 `(view) => boolean` 动态函数）
- **快捷键**：Keyboard 插件（底层 mousetrap），如 `graph.bindKey('ctrl+c', ...)`
- **拖拽创建节点**：Dnd 插件 `dnd.start(node, e)`；Stencil 插件提供可分组/折叠/搜索的节点库侧边栏（详见第 3 节）
- **撤销重做**：History 插件；**复制粘贴**：Clipboard 插件；**导出**：Export 插件（导出图片等）

---

# 3. 相关方向设计

| 方向 | X6 的做法 |
| --- | --- |
| **父子节点（embedding）** | 原生支持。`cell.embed(child)` / `unembed` / `getParent/getChildren/getDescendants`；移动父节点子节点跟随（`position(..., { deep: true })`）；边自动挂到「起终点共同祖先」下（`edge.updateParent()`，移动父节点时边路径跟随）。交互式组合：`embedding: { enabled: true, findParent({ node }) }` 在拖拽中动态判定父节点 |
| **组合/群组（collapse-expand）** | 无内置折叠插件，官方给「自定义 Group 节点 + 自定义事件」范式：自定义节点类里维护 `collapsed` 状态、`toggleCollapse()` 切换尺寸并更新按钮 markup，`attrs` 里给按钮配 `event: 'node:collapse'`（X6 的自定义事件机制），Graph 上 `graph.on('node:collapse', ...)` 后对 `node.getDescendants()` 逐个 `hide()/show()` |
| **容器自动扩缩** | 两种手段：① 监听 `node:change:position` 手动扩缩父节点；② 内置 `node.fit({ padding, deep })` 方法按子节点包围盒自动调整父节点尺寸位置。子节点移动范围限制：`translating.restrict` 或 `translate(..., { restrict: rect })` |
| **泳道（swimlane）** | **不支持**。无内置泳道节点/布局；需自定义宽节点 + 约束子节点 Y 范围（可用 `translating.restrict` 近似实现） |
| **节点折叠** | 见「组合/群组」——通过自定义事件 + hide/show 实现，非内置能力 |
| **运行状态展示** | 无内置执行引擎/状态机。通用做法：把状态写进 `attrs`（如 `body/fill` 按状态变色）或 `data` 字段，React 节点配 `effect: ['data']` 自动重渲染；X6 提供 `node.setData()` + `change:data` 事件支撑这种模式 |
| **MiniMap 小地图** | 内置插件（`src/plugin/minimap`，教程页「小地图」存在；用法为 `new MiniMap({ ... })` 挂到 Graph，具体配置项未逐一核实，标注「待核实」） |
| **属性面板（Sidebar）** | **不支持内置**。X6 只管画布；官方推荐外部 React/Vue 组件做属性面板，监听 `graph.on('node:selected/change:position/change:size/...')` 同步表单，改完调用 `node.prop()/attr()` 回写 |
| **节点库（palette）** | Stencil 插件：侧边栏 UI，支持分组（`groups`）、分组折叠（`collapsable/collapsed`）、搜索（`search` 回调）、自定义网格布局（`columns/rowHeight/resizeToFit` 等）、`stencil.load(nodes, groupName)` 装载；底层基于 Dnd 拖拽入画布 |

---

# 4. 数据模型与核心架构

## 4.1 图数据模型（Node / Edge / Port）

**Cell（基类，`src/model/cell.ts`）公共字段**：`id`（`StringExt.uuid()` 自动生成）、`shape`（注册表键名，序列化/反序列化的核心）、`markup`、`attrs`、`zIndex`、`visible`、`data`（任意业务数据）、`tools`、`parent/children`（父子关系，存 ID 数组）、`view`。

**Node（`src/model/node.ts`）扩展字段**：
- `position: { x, y }`（默认 0,0）、`size: { width, height }`（默认 1,1）、`angle`（旋转角，默认 0）
- `ports: { groups, items }`（见 2.2）
- 元数据兼容写法：`graph.addNode({ x, y, width, height, label })` 会被 `preprocess` 归一化为 `position/size/attrs.label.text`

**Edge（`src/model/edge.ts`）扩展字段**：
- `source/target: TerminalData`，三种形态：`{ cell: string }`（节点 ID）、`{ cell: string, port: string }`（节点 + 连接桩）、`{ x, y }`（自由坐标点）
- `vertices: PointLike[]`（路径点）、`router: { name, args }`、`connector: { name, args }`、`labels: EdgeLabel[]`（与 `defaultLabel` 深度 merge）、`sourceMarker/targetMarker`

**Port（`src/model/port.ts`）**：`PortManager` 在构造时把 `groups` 与 `items` 合并解析（item 继承 group 的 markup/attrs/position/label/zIndex）；`getPortsLayoutByGroup(groupName, bbox)` 调用注册表里的布局函数计算每个端口相对节点的位置。

**ID 策略**：cell 用 uuid；port 默认自动生成 uuid，推荐显式给语义化 ID（如 `in-1`），因为边靠 `{ cell, port }` 引用端口。

## 4.2 Model 与 View 双层架构（MVC）

```
Graph（容器/门面，src/graph/graph.ts）
 ├── Model（图数据模型，src/model/model.ts）—— 持有全部 Cell，维护索引、zIndex、父子、批量事务
 │     └── Cell（Node/Edge 基类）
 │           └── Store（src/model/store.ts）—— 属性存储，set/setByPath/getByPath，
 │                每次变更触发 `change:*` / `change:xxx` 事件（如 change:position/change:ports）
 ├── View（渲染层，src/view/）—— CellView/NodeView/EdgeView
 │     └── 把 cell.markup 渲染成 SVG 元素树，用 selector 索引元素，attrs 变更时增量更新 DOM
 ├── Registry（src/registry/registry.ts）—— 各扩展点的注册表（见 4.4）
 └── 事件总线：Cell/Graph 继承 Basecoat（Backbone 风格 trigger/on/off/notify），
     cell 通知冒泡到 model 前缀为 cell:/node:/edge:（如 node:change:position）
```

- **分离方式**：Model 只存数据 + 发事件，不碰 DOM；View 订阅 `change:*` 增量重绘对应 SVG 元素；`graph.findViewByCell(cell)` 建立映射。改数据 = `node.prop('size', ...)` / `node.attr('rect/fill', '#ccc')`（等价 `prop('attrs/rect/fill')`），视图自动刷新。
- **批量事务**：`startBatch/stopBatch/batchUpdate` 把多次属性变更合成一次事务，避免频繁重绘（`node.translate()` 内部用 batch）。
- **事件命名**：`node:change:position`、`node:selected`、`node:added/removed`、`edge:connected`、`cell:click`、`blank:click`、`node:collapse`（自定义）等。

## 4.3 序列化格式

- **导出**：`graph.toJSON()` → `{ cells: [...] }`（按渲染顺序），node 为 `{ id, shape, position, size, attrs, zIndex }`，edge 为 `{ id, shape, source, target, attrs, zIndex }`（含 vertices/router/connector/labels 等）
- **导入**：`graph.fromJSON(cells: Node.Metadata[] | Edge.Metadata[])`，也支持 `{ nodes, edges }` 对象（按 `[...cells, ...nodes, ...edges]` 顺序渲染）；缺 zIndex 时按数组顺序赋层级
- **细节**：`cell.toJSON({ diff: true })` 会剔除与构造器 defaults 相等的字段（存储更精简）；`attrs` 只保留与默认值不同的部分；反序列化靠 `shape` 字段查注册表构造实例（`Node.create()` → `Node.registry.get(shape)`）
- **复制**：`cell.clone({ keepId, deep })`——deep 克隆时保持边与节点、父子关系的新 ID 映射（`Cell.cloneCells`）

## 4.4 关键源码文件路径（GitHub master / 3.x）

> 注意：3.x 起仓库重构为**单包结构**（顶层 `src/`）；任务描述里的 `packages/x6/src/...` 是 2.x 时代的路径，2.x 对应 npm 旧版本。

- `src/index.ts` — 对外出口
- `src/graph/graph.ts` — Graph 主类；`src/graph/options.ts / panning.ts / mousewheel.ts / transform.ts / grid.ts / background.ts / coord.ts / size.ts / virtual-render.ts`（虚拟渲染，性能）
- `src/model/cell.ts` — Cell 基类（prop/attr/toJSON/clone/父子/batch/animate）
- `src/model/node.ts` — Node（position/size/angle/ports、`Node.define`、`Node.registry`）
- `src/model/edge.ts` — Edge（terminal/router/connector/labels/vertices、`Edge.define`）
- `src/model/port.ts` — PortManager（分组合并、布局调用）
- `src/model/model.ts` / `src/model/store.ts` / `src/model/animation.ts`
- `src/view/` — CellView / NodeView / EdgeView / markup 解析
- `src/registry/registry.ts` — `Registry.create()` 通用注册表实现
- `src/registry/` — 各扩展点注册表与预设：`port-layout`、`port-label-layout`、`router`、`connector`、`node-anchor`、`edge-anchor`、`connection-point`、`attr`、`highlighter`、`filter`、`node-tool`、`edge-tool`
- `src/plugin/` — 11 个内置插件：`clipboard / dnd / export / history / keyboard / minimap / scroller / selection / snapline / stencil / transform`
- `src/shape/` — 内置 shape（rect/circle/edge 等）；`src/geometry/` — 几何库（Point/Rectangle/Polyline）；`src/renderer/` — 渲染器

## 4.5 插件体系与注册机制

**注册表通用实现**（`src/registry/registry.ts`）：`Registry.create({ type, process, onConflict })`，提供 `register(name, entity, force) / get(name) / exist(name) / unregister(name)`；`process` 回调可在注册时做加工（如 node 的 process 把配置转成构造器）。

**各扩展点注册方式**（全部走同一套 registry）：
- `Node.define(config)` / `Edge.define(config)`：定义并注册节点/边（`config.shape` 为注册名，支持 `inherit` 继承，`overwrite` 覆盖）
- `Graph.registerNode(name, def)`、`Graph.registerEdge(...)`、`Graph.registerPortLayout(name, fn)`、`Graph.registerRouter(...)`、`Graph.registerConnector(...)`、`Graph.registerHighlighter(...)`、`Graph.registerAttr(...)` 等
- 插件：`graph.use(new Snapline({ enabled: true }))` —— 3.x 插件直接 `import { Graph, Snapline, Selection, Dnd, Stencil, Transform, MiniMap, History, Clipboard, Scroller, Keyboard, Export } from '@antv/x6'`
- **DAG 插件状态**：3.x 无内置 DAG 插件；2.x 时代的独立包 `@antv/x6-plugin-dag` 在 npm 已 404（2026-03 核实），DAG 布局通常由外部布局库（如 `@antv/layout` 的 dagre，**待核实**）配合 X6 渲染完成

**端口布局函数签名**（自定义扩展点范式，`src/registry/port-layout`）：

```ts
type PortLayoutDefinition<T> = (
  portsPositionArgs: T[],      // items 中每个端口的 args
  elemBBox: Rectangle,         // 节点包围盒
  groupPositionArgs: T,        // groups.position.args 默认参数
) => Array<{ position: PointLike; angle?: number }>  // 相对节点的位置
```

---

# 5. 可以学习复用之处（对 nodeflow-ui 的启发）

**① 节点渲染与样式**
- 学到：`markup`（DOM 结构）+ `attrs`（按 selector 的样式表）+ 特殊属性（`refWidth/refHeight/refX/refY`）把「节点 = 数据 + 模板 + 样式」彻底解耦；复杂节点用框架组件渲染（React 包 `register({ shape, component, effect })`）。
- 怎么用：nodeflow-ui 节点定义也应分「结构（template）+ 样式（style）+ 数据（data）」三层；内置常用 selector 约定（body/label/icon/ports-container），样式变更走 selector 级 diff 而不是整节点重绘；业务组件节点用 `effect` 声明式订阅数据字段。

**② 端口与连线**
- 学到：端口「分组 + 继承」模型（`groups` 定义默认样式/位置算法，`items` 只写差异）；位置算法注册表化（`absolute/left/right/top/bottom/ellipse/...` 都是可替换函数）；`magnet` 标记可连线元素；端口删除时自动清理关联边。
- 怎么用：nodeflow-ui 的 handle 系统直接采用 `groups + items + 位置算法注册表`；连线校验分三阶段（起连 `validateMagnet` / 拖动吸附 `validateConnection` / 落定生效 `validateEdge`），每阶段可配高亮反馈。

**③ 画布交互与体验**
- 学到：网格即最小移动单位（吸附 = 位置取整到 grid）；Snapline 的 `tolerance + filter + sharp` 设计；Selection 的 `modifiers`（`alt|ctrl&shift` 组合语法）与 `eventTypes` 分离，解决框选和画布平移冲突；`interacting` 布尔/函数二态开关。
- 怎么用：交互能力全部做成插件（`graph.use()`），默认关闭按需开启；对齐线、框选、缩放平移的触发条件用「修饰键 + 事件类型」声明式配置，避免硬编码。

**④ 图模型与序列化**
- 学到：Cell 基类统一 Node/Edge；`Store` 属性存储 + `change:*` 事件是数据驱动的根基；`toJSON({ diff })` 只存与默认值的差异；反序列化靠 `shape` → 注册表构造器映射（多态反序列化）。
- 怎么用：nodeflow-ui 的保存格式 = `{ cells: [{ id, type, x, y, width, height, data, ports }] }`，`type` 即注册表键；加载时 `createCellFromType(type, json)`；编辑操作（拖拽、resize、连线）全部通过改数据 + 发事件驱动视图，天然支持撤销重做。

**⑤ 性能优化**
- 学到：batch 批量事务（多次 set 合并一次重绘）、`change:*` 增量更新而不是整图重绘、边 `wrap` 透明宽 path 做命中检测（比精确计算便宜）、`virtual-render.ts` 虚拟渲染（3.x 大图优化）、Selection 拖拽大图时 `movingRouterFallback` 临时降级 manhattan → orth 路由。
- 怎么用：nodeflow-ui 在拖拽/连线的 mousemove 高频路径上只更新受影响元素；批量移动用事务；节点命中检测用「外包矩形 + 透明宽描边」而非逐像素。

**⑥ 扩展机制（插件化架构）**
- 学到：一套 `Registry.create()` 通用注册表支撑所有扩展点（节点、边、端口布局、路由、连接器、锚点、高亮器、属性、工具）；插件通过 `graph.use()` 挂载并复用 Graph 门面 API。
- 怎么用：nodeflow-ui 定义统一的 `Registry<T>`（register/get/exist/unregister + process 钩子），节点类型、handle 位置算法、连线路由、校验器全部注册表化；画布能力（框选/对齐线/小地图）做成可插拔模块。

**⑦ 状态与执行反馈**
- 学到：运行状态不内置，但 `data + change:data + effect` 提供了标准挂载点；官方折叠示例演示了「自定义事件（`node:collapse`）+ Graph 级监听」的扩展模式。
- 怎么用：nodeflow-ui 把执行状态（running/success/failed）放进节点 `data.status`，渲染层订阅该字段切换样式/图标；自定义业务事件统一走 `graph.on('node:<custom>')`。

---

# 6. node 实现思路模板（TypeScript 签名级骨架）

> 以下骨架直接参考 X6 真实 API（`Node.define`、`PortGroupMetadata`、`magnet`、`Graph.registerPortLayout`、`toJSON/fromJSON`、registry 等），可在 nodeflow-ui 中照着实现。

## 6.1 子模块①：Node 定义（自定义节点类 + register 注册 + port 分组定义）

```ts
// ---------- 注册表（参考 X6 src/registry/registry.ts 的 Registry.create） ----------
class Registry<Entity> {
  private data: Record<string, Entity> = {}
  register(name: string, entity: Entity, force = false): Entity {
    if (this.data[name] && !force) throw new Error(`${name} already registered`)
    const processed = this.options.process ? this.options.process(name, entity) : entity
    this.data[name] = processed
    return processed
  }
  get(name: string): Entity | null { return this.data[name] ?? null }
  exist(name: string): boolean { return this.data[name] != null }
  unregister(name: string): Entity | null { const e = this.data[name]; delete this.data[name]; return e }
  constructor(private options: { type: string; process?: (name: string, e: Entity) => Entity }) {}
}

// ---------- Node 定义（参考 X6 Node.define / Node.config） ----------
export interface NodeConfig {
  shape: string                    // 注册名，序列化 type
  markup?: MarkupNode[]            // 结构模板：[{ tagName: 'rect', selector: 'body' }, { tagName: 'text', selector: 'label' }]
  attrs?: Record<string, AttrValue>// 默认样式：{ body: { fill: '#fff', stroke: '#333' }, label: { text: '' } }
  ports?: PortGroups               // 默认端口分组（见 6.2）
  inherit?: string                 // 继承已有节点类型
  propHooks?: Array<(meta: NodeMetadata) => NodeMetadata> // 元数据归一化钩子
}

export class Node {
  readonly id: string
  position: { x: number; y: number }
  size: { width: number; height: number }
  data: any
  attrs: Record<string, AttrValue>
  ports: PortGroups

  static registry = new Registry<NodeClass>({
    type: 'node',
    process: (shape, config) => defineNode(config), // 配置 -> 构造器
  })
  static define(config: NodeConfig): NodeClass {
    const Ctor = class extends Node {}          // 动态子类
    Ctor.config = { ...config, shape: config.shape }
    Node.registry.register(config.shape, Ctor, config.overwrite)
    return Ctor
  }
  static create(meta: NodeMetadata): Node {     // shape -> 构造器 的多态工厂
    const Ctor = Node.registry.get(meta.shape ?? 'rect')
    return new Ctor(meta)
  }
}

// ---------- 使用 ----------
const StartNode = Node.define({
  shape: 'start',
  markup: [ /* rect body / text label / 端口容器 */ ],
  attrs: { body: { fill: '#4caf50', rx: 8 }, label: { text: 'Start' } },
  ports: {
    groups: {
      out: { position: { name: 'bottom', args: {} }, attrs: { circle: { magnet: true, r: 5 } } },
    },
    items: [{ id: 'out-1', group: 'out' }],
  },
})
graph.addNode({ shape: 'start', x: 0, y: 0, data: { runId: 1 } })  // 按 shape 创建
```

**实现要点**：
- `shape`（或 `type`）是注册表键，也是序列化字段，全局唯一；重复注册抛错，`overwrite` 可覆盖
- 节点类静态持有 `config`（markup/attrs/ports 默认值），实例构造时与传入 metadata 深度 merge
- `propHooks` 做元数据归一化：如把 `{ x, y, width, height, label }` 拆成 `{ position, size, attrs.label.text }`

## 6.2 子模块②：端口 / Handle（数据结构、位置算法、magnet）

```ts
// ---------- 端口数据结构（参考 X6 PortGroupMetadata / PortMetadata） ----------
export interface PortGroupMetadata {
  markup?: MarkupNode[]                    // 端口 DOM（默认 circle r=10）
  attrs?: Record<string, AttrValue>        // 端口样式；magnet 在这里开
  zIndex?: number | 'auto'
  position?: string | { name: string; args?: Record<string, unknown> } // 布局算法名+参数
  label?: { markup?: MarkupNode[]; position?: { name: string; args?: any } }
}
export interface PortMetadata {
  id?: string
  group?: string                           // 继承 group 的默认值
  args?: Record<string, unknown>           // 覆盖 group 布局参数
  markup?: MarkupNode[]
  attrs?: Record<string, AttrValue>
  zIndex?: number | 'auto'
  label?: PortGroupMetadata['label']
}

// ---------- 位置算法注册表（参考 Graph.registerPortLayout） ----------
type PortLayoutFn = (
  portsPositionArgs: Record<string, unknown>[], // 每个端口的 args
  elemBBox: { x: number; y: number; width: number; height: number }, // 节点包围盒
  groupPositionArgs: Record<string, unknown>,   // group 默认参数
) => Array<{ position: { x: number; y: number }; angle?: number }>  // 相对节点坐标

const portLayoutRegistry = new Registry<PortLayoutFn>({ type: 'port-layout' })

// 内置：left/right/top/bottom（矩形四边均匀分布，严格等分 + dx/dy 偏移）
portLayoutRegistry.register('top', (args, bbox, groupArgs) => {
  const n = args.length
  return args.map((a, i) => {
    const x = n === 1 ? bbox.width / 2 : ((i + 0.5) / n) * bbox.width
    return { position: { x: x + (a.dx ?? 0), y: (a.dy ?? 0) }, angle: a.angle ?? 0 }
  })
})
// absolute（x/y 支持 '60%' 或 0~1 比例）、ellipse/ellipseSpread 同理注册

// ---------- 端口管理（参考 Node.addPort / getPortsLayoutByGroup） ----------
class PortManager {
  constructor(private groups: Record<string, PortGroupMetadata>, private items: PortMetadata[]) {}
  getPorts(): PortMetadata[] { /* items 与 group 合并：继承 markup/attrs/position/label/zIndex */ }
  getPortsByGroup(name: string): PortMetadata[]
  layout(groupName: string | undefined, bbox: Rect): Map<string, { position: Point; angle: number }> {
    const ports = this.getPortsByGroup(groupName)
    const group = groupName ? this.groups[groupName] : null
    const name = group?.position && typeof group.position === 'object' ? group.position.name : 'left'
    const fn = portLayoutRegistry.get(name) ?? portLayoutRegistry.get('left')!
    const result = fn(ports.map(p => p.args ?? {}), bbox, (group?.position as any)?.args ?? {})
    return new Map(ports.map((p, i) => [p.id!, result[i]]))
  }
}
```

**实现要点**：
- **magnet 即 Handle**：端口的 `attrs.circle.magnet = true` 标记「可拉线把手」；点击带 magnet 的元素按下鼠标即起连（对应 X6 `validateMagnet`）
- 端口 ID 建议语义化（`in-1/out-2`），边用 `{ cell, port }` 引用；删除端口时级联删除关联边
- 位置算法是纯函数（输入 args + bbox，输出相对坐标），可注册可替换——这是 handle 布局可扩展的关键

## 6.3 子模块③：数据流（节点间数据传递）

```ts
// 参考 X6：无内置执行引擎，数据走 node.data + 事件 + effect 订阅
export interface NodeData {            // 业务数据挂载点
  [key: string]: unknown
  status?: 'idle' | 'running' | 'success' | 'failed'
}

class Node {
  getData<T = any>(): T { return this.data }
  setData(data: Partial<NodeData>, options?: { silent?: boolean }): this {
    const prev = this.data
    this.data = { ...this.data, ...data }
    if (!options?.silent) this.emit('change:data', { current: this.data, previous: prev, node: this })
    return this
  }
  // 节点间传值：上游输出 -> 下游输入，通过边的 { source: {cell, port}, target: {cell, port} } 拓扑
}

// ---------- 执行/求值流程（参考 DAG 编排的通用做法 + X6 事件） ----------
class FlowEngine {
  constructor(private graph: FlowGraph) {}
  async run(startIds?: string[]) {
    const nodes = this.graph.getNodes()
    const edges = this.graph.getEdges()
    // 1. 拓扑排序（按边 source->target）
    const order = topoSort(nodes, edges)
    // 2. 逐节点执行：收集入边 source 端口值 -> 调用 node.execute(inputs) -> 写 outputs 到出边
    for (const node of order) {
      node.setData({ status: 'running' })                    // 状态反馈（渲染层订阅变色）
      const inputs = edges
        .filter(e => e.target.cell === node.id)
        .map(e => ({ port: e.target.port, value: getPortValue(e.source) }))
      const outputs = await node.execute(inputs)             // 节点类实现 execute()
      setPortValues(node, outputs)                           // 写 outputs，下游可取
      node.setData({ status: 'success' })
    }
  }
}
```

**实现要点**：
- 端口定义 `direction: 'in' | 'out'`（放在 `attrs` 外的元数据，如 `port.meta = { direction }`），执行引擎按 in/out 收集数据
- 数据传递通道：边两端的 `{ cell, port }` 就是「数据管道」的定位符；引擎只认 cell.id + port.id
- 状态反馈：`setData({ status })` → `change:data` 事件 → 渲染层切换填充色/图标/动画（参考 X6 React 节点 `effect: ['data']`）

## 6.4 子模块④：渲染（render 入口、SVG/HTML 模板、selected/hover 态）

```ts
// ---------- markup 结构 -> SVG DOM（参考 X6 CellView + selector 索引） ----------
export interface MarkupNode {
  tagName: string                 // 'rect' | 'text' | 'circle' | 'g' | 'foreignObject' ...
  selector?: string               // 命名，attrs 按此寻址
  children?: MarkupNode[]
  attrs?: Record<string, string>  // 静态属性
}

class NodeView {                  // 每节点一个 View，订阅模型 change 增量更新
  readonly container: SVGGElement
  private selectorMap = new Map<string, SVGElement>()

  constructor(private node: Node, private svgRoot: SVGSVGElement) {
    this.container = this.renderMarkup(node.getMarkup())
    this.updateAttrs(node.attrs)                 // 初次全量
    node.on('change:attrs', () => this.updateAttrs(node.attrs))  // 之后增量
    node.on('change:position', () => this.updatePosition())
    node.on('change:size', () => this.updateSize())
    node.on('change:data', () => this.updateByEffect())          // effect 订阅字段
  }

  private renderMarkup(markup: MarkupNode[]): SVGGElement { /* 递归 createElementNS 建树 */ }

  updateAttrs(attrs: Record<string, AttrValue>) {
    for (const [selector, kv] of Object.entries(attrs)) {
      const el = this.selectorMap.get(selector)
      for (const [k, v] of Object.entries(kv)) el?.setAttribute(k, v)  // 含特殊属性解析
    }
  }
  // 特殊属性解析：refWidth/refHeight -> 节点宽高比例；refX/refY -> 相对定位（参考 X6 attrs 注册表）

  setSelected(selected: boolean) {   // selected 态：加 class 或改 attrs（如 stroke 高亮）
    this.container.classList.toggle('x6-node-selected', selected)
  }
  setHovered(hovered: boolean) {     // hover 态：同理由 graph 事件驱动
    this.container.classList.toggle('x6-node-hover', hovered)
  }
}

// HTML 节点：SVG 里嵌 <foreignObject>，内部挂 React/Vue 组件
// 参考 @antv/x6-react-shape：register({ shape, component, effect })
function renderHTMLNode(container: SVGGElement, component: FC<{ data: any }>, getData: () => any) {
  const fo = document.createElementNS(SVG_NS, 'foreignObject')
  fo.setAttribute('width', '100%'); fo.setAttribute('height', '100%')
  const div = document.createElement('div')
  const root = createRoot(div)                 // react-dom/client
  fo.appendChild(div); container.appendChild(fo)
  return { update: () => root.render(createElement(component, { data: getData() })) }
}
```

**实现要点**：
- 「模型驱动渲染」：视图只订阅 `change:*` 事件做增量更新，绝不主动改模型；高频操作（拖拽）走 batch 合并事件
- selected/hover 态 = 状态 class + CSS 或 attrs 覆盖，由 Graph 统一广播（`cell:selected`、`node:mouseenter/leave`），视图不自行监听鼠标
- 特殊属性（refWidth 等）在 attrs 应用阶段解析，实现「相对尺寸/相对定位」的布局能力

## 6.5 子模块⑤：交互（拖拽创建、连线起连/吸附/校验）

```ts
// ---------- 连线交互（参考 X6 connecting + magnet） ----------
interface ConnectingOptions {
  allowBlank?: boolean | ((args: any) => boolean)      // 是否可连到空白
  allowLoop?: boolean                                  // 是否允许自环
  allowNode?: boolean
  allowPort?: boolean
  allowMulti?: boolean | 'withPort'                    // 同源同目标多边；'withPort' 同端口仅一条
  validateMagnet?: (args: { e: MouseEvent; magnet: Element; port?: PortMetadata }) => boolean
  validateConnection?: (args: { sourceView: NodeView; targetView: NodeView; sourcePort?: string; targetPort?: string }) => boolean
  validateEdge?: (args: { edge: Edge }) => boolean
  createEdge?: (args: { sourceCell: Cell }) => Edge    // 自定义新边样式
}

class ConnectInteraction {
  constructor(private graph: FlowGraph, private opts: ConnectingOptions) {}

  onMagnetMouseDown(e: MouseEvent, magnet: Element, node: Node, portId?: string) {
    if (!this.opts.validateMagnet?.({ e, magnet, portId }) ?? true) return
    const edge = this.opts.createEdge?.({ sourceCell: node }) ?? graph.createEdge({ shape: 'edge' })
    // 起连：edge.source = { cell: node.id, port: portId }，target 跟随鼠标临时点
    this.dragging = { edge, source: { cell: node.id, port: portId } }
    window.addEventListener('mousemove', this.onMove)
    window.addEventListener('mouseup', this.onUp)
  }

  onMove(e: MouseEvent) {
    const target = this.hitTest(e)                    // 命中检测：节点外包矩形 + 端口圆形
    const ok = target && (this.opts.validateConnection?.({ ...this.dragging, ...target }) ?? true)
    this.highlight(target, ok)                        // magnetAvailable/magnetAdsorbed 高亮
    this.dragging.edge.setTarget(ok ? { cell: target.node.id, port: target.portId } : this.toLocalPoint(e))
  }

  onUp() {
    const edge = this.dragging.edge
    const valid = this.opts.validateEdge?.({ edge }) ?? true
    if (valid) this.graph.addEdge(edge)
    else edge.remove()
    this.clearHighlight()
  }
}

// ---------- 拖拽创建节点（参考 Dnd 插件：源节点 -> 拖拽节点 -> 放置节点） ----------
class Dnd {
  start(sourceMeta: NodeMetadata, e: MouseEvent) {
    const dragNode = this.getDragNode(sourceMeta)      // 默认克隆，克隆时重置 id
    dragNode.setData({ ...dragNode.getData(), draggable: true })  // 半透明跟随鼠标
    document.body.appendChild(dragNode.view.container)
    // mousemove: 跟随鼠标并做网格吸附（position 取整到 grid.size）
    // mouseup: validateNode 通过后 graph.addNode(this.getDropNode(dragNode))
  }
}
```

**实现要点**：
- 起连 = magnet 元素 mousedown（`validateMagnet` 把关）；拖动 = 临时边 target 跟随（`validateConnection` 把关吸附）；落定 = `validateEdge` 决定生死；三阶段校验 + 对应高亮反馈是 X6 交互质量的精髓
- 命中检测顺序：先节点（bbox），命中节点再查端口（圆形区域 + `magnet: true`）
- 拖拽创建三节点流水线（源→拖拽→放置）支持 `getDragNode/getDropNode` 定制，且克隆默认重置 ID 避免冲突
- 网格吸附 = `Math.round(x / gridSize) * gridSize`，与「网格即最小移动单位」一致

## 6.6 子模块⑥：序列化（toJSON/fromJSON、type→构造器映射）

```ts
// ---------- 导出（参考 graph.toJSON() / cell.toJSON({ diff })） ----------
interface SerializedCell {
  id: string
  type: string                        // 即 X6 的 shape，注册表键
  // node:
  position?: { x: number; y: number }
  size?: { width: number; height: number }
  angle?: number
  // edge:
  source?: TerminalData               // { cell, port } | { x, y }
  target?: TerminalData
  vertices?: PointLike[]
  router?: { name: string; args?: any }
  connector?: { name: string; args?: any }
  // common:
  attrs?: Record<string, AttrValue>   // 只存与默认值的差异
  ports?: { groups?: PortGroups; items: PortMetadata[] }
  data?: any
  zIndex?: number
}

class Graph {
  toJSON(options?: { diff?: boolean }): { cells: SerializedCell[] } {
    return { cells: this.getCells().map(c => c.toJSON(options)) }
  }

  fromJSON(data: SerializedCell[] | { nodes?: SerializedCell[]; edges?: SerializedCell[] }): this {
    const cells = Array.isArray(data) ? data : [...(data.cells ?? []), ...(data.nodes ?? []), ...(data.edges ?? [])]
    const byId = new Map<string, SerializedCell>()
    // 1. 先建 Cell（Node.create/Edge.create 内部查注册表：type -> 构造器）
    const instances = cells.map(raw => {
      byId.set(raw.id, raw)
      return raw.source || raw.target
        ? Edge.create({ ...raw, shape: raw.type })   // 有 terminal 即边
        : Node.create({ ...raw, shape: raw.type })
    })
    // 2. 边引用节点用 ID（{ cell: 'node1' }），加载后由模型索引解析成实例引用
    // 3. 按数组顺序赋 zIndex（未提供时）
    // 4. 恢复父子关系（parent/children 字段）
    this.model.resetCells(instances)
    return this
  }

  cellToJSON(cell: Cell, diff = false): SerializedCell {
    const props = { ...cell.getProps() }
    if (diff) {                       // 剔除与类型默认值相等的字段，精简存储
      for (const k of Object.keys(props)) if (equals(props[k], Node.registry.get(props.type).defaults[k])) delete props[k]
    }
    return props
  }
}
```

**实现要点**：
- **type（shape）→ 构造器映射是反序列化的核心**：`Node.registry.get(type)` 查不到就报错（参考 `onNotFound` 的拼写建议提示），所以注册必须发生在 fromJSON 之前
- 边与节点的区分：有 `source/target` 字段即边（或显式 `type` 前缀）；X6 中 `Edge.create` 默认 shape `'edge'`，`Node.create` 默认 `'rect'`
- 端口引用（`{ cell, port }`）序列化时保留 ID 字符串，加载后再解析，保证引用一致性
- `diff` 模式输出最小 JSON（与默认值相同的不存），版本迁移时给 `type` 加版本后缀或 `schemaVersion` 字段（X6 未内置迁移机制，nodeflow-ui 需自建，**待核实/自研**）

---

# 信息来源（全部已核实）

**官方文档（x6.antv.antgroup.com，3.x）**
- https://x6.antv.antgroup.com/tutorial/about （简介）
- https://x6.antv.antgroup.com/tutorial/basic/graph （画布：网格/背景/平移/缩放/插件）
- https://x6.antv.antgroup.com/tutorial/basic/node （节点：markup/attrs/内置节点/prop）
- https://x6.antv.antgroup.com/tutorial/basic/edge （边：router/connector/marker/labels）
- https://x6.antv.antgroup.com/tutorial/basic/port （连接桩：groups/items/位置算法/标签位置）
- https://x6.antv.antgroup.com/tutorial/basic/interacting （交互：allowXXX/validateXXX/magnet/embedding/highlighting/interacting）
- https://x6.antv.antgroup.com/tutorial/basic/serialization （序列化：toJSON/fromJSON）
- https://x6.antv.antgroup.com/tutorial/intermediate/group （群组：embedding/restrict/自动扩缩/折叠示例）
- https://x6.antv.antgroup.com/tutorial/intermediate/react （React 节点：register/effect/Portal）
- https://x6.antv.antgroup.com/tutorial/plugins/transform （Transform 插件）
- https://x6.antv.antgroup.com/tutorial/plugins/dnd （Dnd 插件：start/getDragNode/getDropNode/validateNode）
- https://x6.antv.antgroup.com/tutorial/plugins/snapline （Snapline 插件：tolerance/sharp/filter）
- https://x6.antv.antgroup.com/tutorial/plugins/selection （Selection 插件：rubberband/strict/modifiers/事件）
- https://x6.antv.antgroup.com/tutorial/plugins/stencil （Stencil 插件：groups/搜索/布局/load）
- https://x6.antv.antgroup.com/api/model/node （Node API：size/position/ports 全部方法签名）
- https://x6.antv.antgroup.com/api/registry/port-layout （端口布局注册：Definition 签名/内置算法/registerPortLayout 示例）

**GitHub 仓库与源码（github.com/antvis/X6，master）**
- https://github.com/antvis/X6 （README：定位/特性/快速上手/MIT/6.7k stars）
- https://github.com/antvis/X6/tree/master/src （3.x 单包目录结构：graph/model/plugin/registry/renderer/view/shape/geometry）
- https://github.com/antvis/X6/tree/master/src/plugin （11 个内置插件目录）
- https://github.com/antvis/X6/tree/master/src/graph （graph.ts/virtual-render.ts 等）
- https://raw.githubusercontent.com/antvis/X6/master/src/registry/registry.ts （Registry.create 实现）
- https://raw.githubusercontent.com/antvis/X6/master/src/model/cell.ts （Cell：Store/prop/attr/toJSON/clone/batch/父子）
- https://raw.githubusercontent.com/antvis/X6/master/src/model/node.ts （Node：define/registry/create/ports/PortManager）
- https://raw.githubusercontent.com/antvis/X6/master/src/model/edge.ts （Edge：define/registry/terminal/router/connector）
- https://raw.githubusercontent.com/antvis/X6/master/src/model/port.ts （PortManager：分组合并/布局调用）

**npm（registry.npmjs.org）**
- https://registry.npmjs.org/@antv/x6/latest （@antv/x6@3.1.7：MIT/依赖/ESM/构建脚本/体积限制）
- https://registry.npmjs.org/@antv/x6-plugin-dag/latest （404，2.x 时代 DAG 插件包已不可用）

**待核实项**：MiniMap 插件具体配置项；`@antv/layout`（dagre）与 X6 的 DAG 布局集成方式；序列化版本迁移机制（X6 未内置）。
