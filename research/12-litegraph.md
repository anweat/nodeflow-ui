# 12. LiteGraph.js 深度调研

> 调研日期：2026-08（star/commit 数据为抓取时 shields.io 实时值）。文档所有事实均来自文末「信息来源」列出的 URL（README、LICENSE、package.json、yuidoc API 文档、guides/README.md、src/litegraph.js 开头/结尾源码、src/litegraph.d.ts、序列化示例 JSON）。因 `src/litegraph.js`（493KB / 约 1.3 万行）单次抓取被截断，中段源码细节以 API 文档 + 类型定义 + 序列化示例交叉核实，无法直接核实处已标注「待核实」。

## 1. 项目概览

- **一句话定位**：一个用原生 JavaScript 在浏览器中创建「类似 Unreal Blueprints」节点图的库，节点可编程、自带编辑器，图形可脱离编辑器独立运行（README 原话："A library in Javascript to create graphs in the browser similar to Unreal Blueprints"）。
- **技术栈**：
  - 原生 JavaScript（ES5/UMD 单文件 `build/litegraph.js`，**无任何运行时依赖**）
  - 渲染：**Canvas2D**（可缩放平移、可渲染进 WebGLTexture；`enableWebGL()` 可选 WebGL 模式）
  - 服务端：可在 NodeJS 中执行（`require("./litegraph.js").LiteGraph`，部分节点如 audio/3D 不可用）
  - TypeScript：提供 `src/litegraph.d.ts` 类型定义（`types` 字段）
- **许可与社区**（核实于 2026-08）：
  - License：**MIT**（Copyright 2013 Javi Agenjo，LICENSE 文件与 package.json `license: "MIT"` 双重确认）
  - GitHub star：约 **8.1k**（shields.io）；npm 包名 `litegraph.js`
  - 版本：npm 最新 **0.7.18**（发布于 2024-01-08），`next` 标签 1.0.0-5；首个 npm 版本 0.1.0 于 2017-12-02
  - 维护状态：**低频维护**——GitHub 最后一次提交为 2024 年 1 月（shields.io last-commit），npm 自 2024-01 后无新版本；核心维护者 jagenjo（Javi Agenjo）
  - 知名使用者：**ComfyUI**（前端以 git subtree 方式 fork 本仓库作为图形引擎）、WebGLStudio、MOI Elephant
- **URL 清单**：
  - 仓库：https://github.com/jagenjo/litegraph.js
  - npm：https://www.npmjs.com/package/litegraph.js
  - Demo 编辑器：https://tamats.com/projects/litegraph/editor（README 链接，本次未能访问，待核实）
  - 官方指南：`guides/README.md`；API 文档：`doc/classes/{LGraph,LGraphNode,LGraphCanvas,LiteGraph,ContextMenu}.html`

## 2. 节点流设计风格

### 节点外观（Canvas 绘制）

- 节点全部由 Canvas2D 绘制：`LGraphCanvas.drawNode()` → `drawNodeShape()`，无 DOM 节点。
- 布局常量（源码 LiteGraph 全局对象）：标题栏高 `NODE_TITLE_HEIGHT: 30`、每行 slot 高 `NODE_SLOT_HEIGHT: 20`、widget 行高 `NODE_WIDGET_HEIGHT: 20`、默认宽 `NODE_WIDTH: 140`、最小宽 `NODE_MIN_WIDTH: 50`、折叠宽 `NODE_COLLAPSED_WIDTH: 80`。
- 配色（默认深色主题）：节点主体 `NODE_DEFAULT_BGCOLOR: "#353535"`、边框/头部 `NODE_DEFAULT_COLOR: "#333"`、标题文字 `NODE_TITLE_COLOR: "#999"`、**选中时标题变白** `NODE_SELECTED_TITLE_COLOR: "#FFF"`；`use_gradients` 开启标题渐变、`render_title_colored` 让标题栏按节点色着色。
- 形状：`VALID_SHAPES: ["default","box","round","card"]`（`BOX_SHAPE=1/ROUND_SHAPE=2/CIRCLE_SHAPE=3/CARD_SHAPE=4`），可按类型设置 `MyNodeClass.shape`，也支持任意自定义形状值。
- 类型配色：`LGraphCanvas.node_colors` 按节点类型预设 `{ color, bgcolor, groupcolor }`；实例可覆写 `node.color / node.bgcolor / node.boxcolor`（序列化示例中出现 `"boxcolor":"#222"`）。
- 标题模式：`NORMAL_TITLE / NO_TITLE / TRANSPARENT_TITLE / AUTOHIDE_TITLE`；节点可 `resizable`（拖角缩放）、`clip_area` 裁剪内容、`horizontal` 把 slot 排到上下两侧（`features/slots` 示例）。
- 节点可自由绘制内容：`onDrawBackground(ctx, graphcanvas)`（内容区，坐标原点在标题栏下方）与 `onDrawForeground`（Live 模式下也绘制）；`onDrawBackground` 示例见 `editor/js/demos.js` 的 `TestSpecialNode`。

### 端口样式（slot）

- 端口称为 **slot**，输入/输出分别在节点左右两侧垂直排列，每个 slot 前绘制一个小圆点/形状。
- 形状：`drawSlotGraphic(ctx, pos, shape, horizontal)`，支持 `BOX_SHAPE / CIRCLE_SHAPE / ARROW_SHAPE / GRID_SHAPE`（圆点默认）。
- 颜色语义：slot 有 `color_on`（已连接）/ `color_off`（未连接）两态色；连线颜色按数据类型映射 `LGraphCanvas.link_type_colors`（`"number"→某色` 等），即**类型→颜色**的全局映射表；事件型 slot（type=-1）用事件色 `EVENT_LINK_COLOR: "#A86"`。
- 方向与标签：`dir` 支持 UP/RIGHT/DOWN/LEFT；`label` 可覆盖 `name` 显示；`locked / nameLocked` 控制可否被用户改名/移除。
- 动态端口：`addInput/removeInput` 运行时增删；`onGetInputs()/onGetOutputs()` 返回 `[["name","type"],...]` 供编辑器动态生成可选端口。

### 连线样式

- 默认**贝塞尔曲线**：`renderLink(a, b, link, skipBorder, flow, color, startDir, endDir, numSublines)`，`start_dir/end_dir` 控制两端切线方向。
- 可选渲染模式 `LINK_RENDER_MODES: ["Straight","Linear","Spline"]`（`STRAIGHT_LINK/LINEAR_LINK/SPLINE_LINK`），画布字段 `links_render_mode` 与开关 `render_curved_connections`。
- 视觉细节：`render_connections_shadows`（阴影描边）、`render_connections_border`、`render_connection_arrows`（箭头）、`render_connections_shadows`；`num_sublines` 可用多条子线表示 vec3/rgb 数据。
- 颜色：普通连线 `LINK_COLOR: "#9A9"`（灰绿）、事件连线 `EVENT_LINK_COLOR: "#A86"`（橙棕）、**正在拖拽的连线 `CONNECTING_LINK_COLOR: "#AFA"`**（亮绿）；`highlighted_links` 高亮集合。
- 数据流动画：事件触发时连线流动画（`renderLink` 的 `flow` 参数 + `triggerSlot/clearTriggeredSlot` 控制）；悬停连线显示 tooltip（数据预览，输出对象可定义 `toToolTip()` 定制文案）。

### 画布交互

- 节点拖拽：`allow_dragnodes`，按住 Shift 拖拽可同时移动多选节点；`alt_drag_do_clone_nodes` 开启 Alt+拖拽克隆。
- 缩放平移：滚轮缩放（`DragAndScale` 类、`setZoom`、`max_zoom`）；**按住 Space 拖动平移画布**（guides 快捷键表）；`allow_dragcanvas` 直接拖空白平移。
- 框选与多选：`dragging_rectangle` 拖出选择框、`multi_select` 开关、Ctrl/Shift+点击加选、`selectNodes/selectNode/deselectNode`、`selected_nodes: Record<id, node>`。
- 右键菜单：`ContextMenu` 类（DOM 菜单），画布/节点/分组分别由 `getCanvasMenuOptions() / getNodeMenuOptions() / getGroupMenuOptions()` 生成，可通过 `getMenuOptions()/getExtraMenuOptions()` 定制；菜单项支持子菜单、回调、禁用态。
- 快捷键：Ctrl+A 全选、Ctrl+C/V 复制粘贴（Ctrl+Shift+V 保留「未选中节点输出 → 粘贴节点输入」的连接）、Delete 删除选中、Space 平移。
- 其他：节点层级 `bringToFront/sendToBack`；连线可重连 `allow_reconnect_links`；`middle_click_slot_add_default_node` 中键点 slot 直接创建默认节点；把连线拖到空白处弹出节点菜单 `release_link_on_empty_shows_menu`；双击节点打开属性面板。

## 3. 相关方向设计

- **子图（graph 嵌套）**：✅ 核心特性。`graph/subgraph` 节点类型内嵌一个完整 `LGraph`（序列化时 `node.subgraph` 字段递归嵌套，见 `editor/examples/subgraph.json`）；子图边界用 `graph/input`、`graph/output` 节点（`properties.name/type` 声明端口）；`LGraphCanvas.openSubgraph(graph)/closeSubgraph()` 实现进入/返回子图编辑（画布有子图导航栈）。
- **分组**：`LGraphGroup`（标题 + bounding 矩形 + 颜色），`drawGroups()` 绘制、`getGroupOnPos()` 命中、右键 `onGroupAdd` 创建；序列化 `groups: [{title, bounding:[x,y,w,h], color}]`。
- **节点折叠**：`node.collapse()`、`flags.collapsed`（序列化在 `flags` 中）、`render_collapsed_slots` 控制折叠时是否显示端口；折叠宽度 `NODE_COLLAPSED_WIDTH: 80`；右键菜单 `onMenuNodeCollapse`。
- **运行状态（executing 高亮）**：✅ 有完整的触发反馈机制——`node_box_coloured_when_on`：节点被触发时左上角小圆点亮起；`node_box_coloured_by_mode`：按节点 mode 着色（`NODE_MODES: ["Always","On Event","Never","On Trigger"]`，对应 `ALWAYS/ON_EVENT/NEVER/ON_TRIGGER` 及颜色数组）；`triggerSlot()/clearTriggeredSlot()` 驱动**连线流动画**；`graph.status`（`STATUS_RUNNING/STATUS_STOPPED`）、`execution_time`；`render_execution_order` 可在画布上绘制执行顺序编号。注：没有「执行中/成功/失败」三态着色体系，反馈以触发动画为主（ComfyUI 在此基础上扩展了执行状态渲染）。
- **MiniMap**：部分支持。`LiteGraph.Editor` 提供 `miniwindow` 选项：右下角小窗口以 `scale=0.25` 渲染整图、不可交互，并通过 `onRenderBackground` 画出主画布视口矩形框（`src/litegraph-editor.js` 已核实）。`LGraphCanvas` 是否内置绘制小地图的方法（如 drawMiniMap）**未能直接核实**（源码中段被截断、API 文档无此方法）——ComfyUI 前端（fork 自本仓库）有小地图，但原版待核实。
- **属性面板**：双击节点触发 `onShowNodePanel`；属性编辑 `showEditPropertyValue(node, property, options)`、右键菜单 `onShowMenuNodeProperties / onShowPropertyEditor`；`properties` 对象中任意值可编辑（示例含字符串/数字/布尔/数组/对象），变更回调 `onPropertyChanged`。
- **节点库（搜索面板）**：✅ `showSearchBox()` 弹出搜索框，按 `"category/name"` 分类树展示所有注册类型（`LiteGraph.getNodeTypesCategories()/getNodeTypesInCategory()`）；`searchbox_extras` 可注入自定义条目；`slot_types_default_in/out` 可按 slot 类型推荐默认节点（配合 `middle_click_slot_add_default_node` 与拖线弹出菜单）。

## 4. 数据模型与核心架构

### 三层核心类（全部定义在 `src/litegraph.js` 单文件内）

| 类 | 职责 | 源码位置（yuidoc 行号） |
| --- | --- | --- |
| `LGraph` | 图容器：nodes/links/groups 存储、id 分配、执行调度 | `:438`（serialize `:1582`、configure `:1619`、runStep `:634`、updateExecutionOrder `:716`） |
| `LGraphNode` | 节点基类：slots/properties/widgets、连接、序列化、onExecute | `:1830`（addInput `:2590`、addOutput `:2511`、addWidget `:2753`、connect `:2899`、serialize `:1949`） |
| `LGraphCanvas` | 渲染 + 交互（drawNode `:5807`、renderLink `:6398`、processMouseDown `:4501` 等） | `:4164` |

辅助类：`LLink`（连线）、`LGraphGroup`（分组）、`ContextMenu`（右键菜单）、`DragAndScale`（缩放平移）、`LiteGraph.Editor`（编辑器外壳）、`LiteGraph`（全局注册表/常量）。

### slot 数据结构（`src/litegraph.d.ts` 的 INodeSlot）

```ts
interface INodeSlot {
  name: string;            // 显示名
  type: string | -1;       // 数据类型字符串；-1 = 事件/动作（EVENT/ACTION）
  label?: string;          // 可覆盖显示名
  dir?: UP|RIGHT|DOWN|LEFT;
  color_on?: string;       // 已连接时的端口颜色
  color_off?: string;      // 未连接时的端口颜色
  shape?: SlotShape;       // BOX/CIRCLE/ARROW/GRID 或自定义
  locked?: boolean; nameLocked?: boolean;
}
interface INodeInputSlot extends INodeSlot { link: LLink["id"] | null }   // 输入：至多一根连线
interface INodeOutputSlot extends INodeSlot { links: LLink["id"][] | null } // 输出：可多根连线
```

节点以 `node.inputs: INodeInputSlot[]`、`node.outputs: INodeOutputSlot[]` 保存（注册顺序即渲染顺序）。

### link 数据结构

- 运行期：`LLink` 对象（字段含 `origin_id、origin_slot、target_id、target_slot、type、data`），按 id 存于 `graph.links: Record<number, LLink>`；**数据随 link 流动**：`setOutputData(slot, data)` 写入 link.data，下游 `getInputData(slot)` 读取。
- 序列化：`links` 为数组，每项 `[id, origin_node_id, origin_slot, target_node_id, target_slot, type]`（`subgraph.json` 实测：`[1,3,1,2,1,0]` 表示 id=1、节点3输出槽1 → 节点2输入槽1、type 0；type 为字符串如 `"number"` 或事件 `-1`）。注意：ComfyUI fork 中顺序为 `[origin_id, origin_slot, target_id, target_slot, link_id, type]`（历史会话核实），两版字段顺序不同。

### widget 数据结构（IWidget）

```ts
interface IWidget {
  name: string | null; value: any; options?: any;
  type?: "number"|"slider"|"combo"|"text"|"toggle"|"button";
  property?: string;        // 绑定 node.properties 的键名
  callback?(value, graphCanvas, node, pos, event): void;
  draw?(ctx, node, width, posY, height): void;   // 自定义绘制
  mouse?(event, pos, node): boolean;             // 自定义交互
  computeSize?(width): [number, number];
}
```

- 由 `node.addWidget(type, name, value, callback, options)` 创建，渲染与事件统一由 `LGraphCanvas.drawNodeWidgets() / processNodeWidgets()` 处理。
- 默认**不序列化** widget 值；节点设 `serialize_widgets = true` 后序列化输出 `widgets_values`；`options.property` 让 widget 直接读写 `node.properties`。

### 序列化格式

```jsonc
// graph.serialize() 输出（subgraph.json 实测）
{
  "last_node_id": 6, "last_link_id": 5,        // id 计数器（自增，跨删除不复用）
  "nodes": [{
    "id": 3, "type": "basic/time",             // type 是注册键
    "pos": [312,145], "size": [140,46],        // size 也可能是 {"0":140,"1":46}
    "flags": {}, "mode": 0,                    // mode: ALWAYS=0/ON_EVENT=1/NEVER=2/ON_TRIGGER=3
    "inputs": [{"name":"value","type":0,"link":2,"label":"5.000"}],
    "outputs": [{"name":"in ms","type":"number","links":null}],
    "properties": {},
    "boxcolor": "#222", "shape": 2,            // 可选：实例覆写色、形状
    "subgraph": { ... },                        // 仅 graph/subgraph 节点：递归嵌套完整图
    "widgets_values": [...]                     // 仅 serialize_widgets=true 时
  }],
  "links": [[1,3,1,2,1,0], ...],               // [id, origin, origin_slot, target, target_slot, type]
  "groups": [{"title":"Group","bounding":[418,298,609,255],"color":"#3f789e"}],
  "config": {}, "version": 0.4
}
```

- 反序列化：`LGraph.configure(json)` / `LGraphNode.configure()`；节点按 `type` 查 `LiteGraph.registered_node_types` 创建实例（找不到时报错并跳过），子图递归 configure；`graph.load(url)` 加载外部 JSON。`LiteGraph.use_uuids` 可切换为 UUID id（默认整数自增）。

### 执行模型

- 入口 `graph.runStep()`：按执行顺序依次调用每个节点的 `onExecute()`；`graph.start(interval)/stop()` 驱动循环（interval=0 时按帧率）。
- **拓扑执行**：`updateExecutionOrder()/computeExecutionOrder()` 根据图形态计算层级——无输入节点为 level 0，向后逐级递增（`getAncestors()` 递归求前驱）；顺序缓存于 `_nodes_executable`，仅在图结构变化时重算。
- 数据流：`onExecute` 内 `this.getInputData(slot, force_update?)` 从上游 link.data 取值（force_update 可强制上游先执行），`this.setOutputData(slot, data)` 写入输出 link；`getInputOrProperty(name)` 支持「输入缺省时回退 properties」。
- 事件流：`ACTION(-1)` 输入 / `EVENT(-1)` 输出；`triggerSlot(slot, param)/trigger(event, param)` 派发，下游实现 `onAction(action, data)` 接收；`use_deferred_actions` 把动作延迟到执行流程中处理；`node.mode` 控制节点参与方式（NEVER 不执行、ON_EVENT 仅事件触发）。
- 节点注册：`LiteGraph.registerNodeType("category/name", Ctor)`（分类由 type 中 `/` 前段自动推导，`category`、`title` 缺省取类名；注册时把 `LGraphNode.prototype` 方法复制到子类原型；`shape` 用 defineProperty 做字符串→枚举映射；触发 `onNodeTypeRegistered/onNodeTypeReplaced` 钩子）。

### 关键源码文件路径

- `src/litegraph.js`（核心引擎，单文件约 493KB；LGraph/LGraphNode/LGraphCanvas/LLink/LGraphGroup/ContextMenu/DragAndScale 全在此）
- `src/litegraph.d.ts`（TypeScript 类型定义）
- `src/litegraph.test.js`（jest 测试：注册/反注册、shape 映射、slot 类型注册等）
- `src/litegraph-editor.js`（LiteGraph.Editor 编辑器外壳）
- `src/nodes/*.js`（内置节点库：`base.js`、`interface.js`、`math.js`、`logic.js`、`events.js`、`audio.js`、`graphics.js`、`input.js`、`network.js`、`strings.js`、`geometry.js`、`midi.js` 等）
- `css/litegraph.css`（画布/菜单/编辑器样式）、`build/litegraph.js`（打包产物）
- `guides/README.md`（官方指南）、`doc/`（yuidoc API 文档）、`editor/examples/*.json`（序列化实例）

## 5. 可以学习复用之处

- **Canvas 渲染性能**：学到「双层画布 + 视口裁剪 + 按需重绘」——背景层（网格 + 连线）与前景层（节点）分离（`drawBackCanvas/drawFrontCanvas`）、`computeVisibleNodes()` 只渲染可见节点、`visible_links` 预筛连线、`setDirty(fg,bg)` 脏标记 + `startRendering/stopRendering` 控制渲染循环、demo 中高 DPI 适配（`updateEditorHiPPICanvas`）。怎么用：nodeflow-ui 若走 Canvas 路线，直接采用「bg/fg 双层 canvas + 可见性裁剪 + 脏区」三板斧；若走 DOM/SVG 路线，把「只渲染视口内元素」的思想用于虚拟化列表。
- **紧凑 widget**：学到「widget 是节点模型的一部分，由画布统一 Canvas 绘制」——`addWidget(type,name,value,callback,options)` 一行创建，内置 number/slider/combo/text/toggle/button 六种，支持 `draw()/mouse()/computeSize()` 自定义与 `options.property` 双向绑定。怎么用：nodeflow-ui 可提供同款声明式 widget API（尤其在 AI 工作流场景，参数即 widget），DOM 版可把 widget 渲染为节点内的内联表单，保持「节点自带参数 UI」的交互密度。
- **端口/连线**：学到「端口是 slot 数据（name/type/link 引用），连线是 id 引用、数据随 link 走」——输入槽单连接（`link`）、输出槽多连接（`links[]`）、类型→颜色全局映射 `link_type_colors`、事件端口独立配色与流动画、`dir` 支持上下左右。怎么用：nodeflow-ui 的 port 模型直接采用 `link: id|null / links: id[]` 双字段设计；类型系统用「类型字符串 + 颜色映射表 + -1 事件类型」三件套。
- **图模型与序列化**：学到「整数自增 id + nodes/links 平铺 + 可读 JSON + type 驱动的 configure」——`last_node_id/last_link_id` 计数器、`serialize()` 输出 `{last_node_id, last_link_id, nodes, links, groups, config, version}`、`configure()` 按 type 查注册表重建（子图递归）。怎么用：nodeflow-ui 保存格式可沿用此结构（多数现代节点编辑器都兼容此风格），注意保留 `version` 字段做迁移、size 字段统一为数组（LiteGraph 自身历史上有 `{"0":140,"1":46}` 与 `[140,46]` 两种形态，是兼容负担，新项目一开始就用数组）。
- **扩展机制**：学到「注册表 + 原型方法复制 + 钩子回调」三合一——`registerNodeType` 自动补 category/title/shape、把基类方法复制到子类（无需继承）、`wrapFunctionAsNode` 函数即节点、`buildNodeClassFromObject` 对象即节点、`onNodeTypeRegistered` 钩子；UI 侧 `getNodeMenuOptions()` 让每个节点自定义右键菜单、`onDrawBackground/onDrawForeground` 自定义节点内容。怎么用：nodeflow-ui 定义节点时坚持「构造器声明 inputs/outputs/properties/widgets + 可选生命周期钩子」的约定式 API，扩展面板/菜单用可覆写函数而非全局开关。

## 6. node 实现思路模板

以下骨架全部引用 LiteGraph 真实 API 名称与签名（`src/litegraph.js` / `litegraph.d.ts` / guides）。

### ① Node 定义（类 + registerNodeType）

```js
// 节点构造器：声明端口、属性、widget（注册时 LGraphNode.prototype 方法会被复制到本类）
function MyAddNode() {
  this.addInput("A", "number");
  this.addInput("B", "number");
  this.addOutput("A+B", "number");
  this.properties = { precision: 1 };
  this.addWidget("number", "Precision", 1, (v) => { this.properties.precision = v; }, { min: 0, max: 6 });
  this.size = this.computeSize();      // 按 slots/widgets 自动计算尺寸
}
MyAddNode.title = "Sum";               // 画布标题（缺省取类名）
MyAddNode.category = "math";           // 注册时按 type 前缀自动推导，可覆写
MyAddNode.shape = LiteGraph.ROUND_SHAPE;   // 可选：default/box/round/card/circle
MyAddNode.title_color = "#345";        // 可选：标题栏颜色

// 生命周期钩子（可选）：onAdded/onRemoved/onStart/onStop/onPropertyChanged/onSerialize/onConnectionsChange/onDrawBackground/onDrawForeground/onMouseDown...

// 注册：type = "分类/名称"，注册表 LiteGraph.registered_node_types[type] = 构造器
LiteGraph.registerNodeType("math/sum", MyAddNode);
// 创建实例：LiteGraph.createNode("math/sum")  → new registered_node_types["math/sum"]()
// 便捷注册：LiteGraph.wrapFunctionAsNode("math/sum", fn, ["Number","Number"], "Number");
//           LiteGraph.buildNodeClassFromObject(name, { inputs, outputs, properties, onExecute });
```

### ② 端口 / Handle（addInput / addOutput、slot 结构、类型匹配）

```js
// 声明式：addInput(name, type, extra_info?) / addOutput(name, type, extra_info?)
this.addInput("image", "IMAGE");                 // type: 字符串数据类型 或 0/""（通用）
this.addInput("trigger", LiteGraph.ACTION);      // 事件输入（ACTION = -1）
this.addOutput("event", LiteGraph.EVENT);        // 事件输出（EVENT = -1）
this.addOutput("out", "number", { label: "结果", color_on: "#0F0", color_off: "#333",
                                 dir: LiteGraph.RIGHT, shape: LiteGraph.ARROW_SHAPE });

// 内部数据结构（node.inputs / node.outputs 数组元素）：
//   { name, type, link: linkId|null }                  // 输入：单连接
//   { name, type, links: linkId[]|null }               // 输出：多连接
//   + 可选 { label, dir, color_on, color_off, shape, locked }

// 运行时操作
findInputSlot(name)/findOutputSlot(name) → index(-1 未找到)
addInputs([[name,type,extra],...]) / removeInput(slot) / removeOutput(slot)
getInputInfo(slot)/getOutputInfo(slot) → { link(s), name, type }
isInputConnected(slot)/isOutputConnected(slot)/getOutputNodes(slot)
getSlotInPosition(x, y) → { input|output: slotObj, slot: idx, link_pos: [x,y] }   // 命中检测

// 类型匹配：LiteGraph 默认不做强制校验（任何 slot 可互连）；
// 节点自行通过 onConnectInput(input_slot, node, output_slot) 返回 false 拒绝连接，
// 并在 onConnectionsChange(type, slot, connected, link_info, input_info) 中感知连线变化。
```

### ③ 数据流（onExecute、输入获取）

```js
MyAddNode.prototype.onExecute = function () {
  const a = this.getInputData(0);           // 从输入 link.data 取值；未连接返回 undefined
  const b = this.getInputOrProperty("B");   // 输入缺省时回退到 this.properties.B
  this.setOutputData(0, a + b);             // 写入输出 link.data，供下游 getInputData 读取
};

// 图级执行：graph.runStep(1) 按拓扑顺序调用各节点 onExecute（无输入节点 level 0 起）
// graph.start(interval)/graph.stop() 循环执行；graph.updateExecutionOrder() 图变化时重算

// 事件流：输出端 this.triggerSlot(0, param) / this.trigger("event_name", param)
//         输入端 MyNode.prototype.onAction = function(action, data) { ... }
// 其他：getInputNode(slot) 取上游节点；getOutputData(slot) 读上次输出；getInputDataByName(name)
```

### ④ 渲染（Canvas drawNode 入口、选中态）

```js
// 引擎入口：LGraphCanvas.draw() → drawFrontCanvas() → drawNode(node, ctx)
//   → drawNodeShape(node, ctx, size, fgColor, bgColor, selected, mouseOver)
// 选中态由 LGraphCanvas.selected_nodes 记录，绘制时标题变白、外框高亮；
// 悬停态 node.mouseOver 由 processMouseMove 设置。

// 节点自定义内容（坐标原点 = 标题栏下方的内容区左上角）
MyAddNode.prototype.onDrawBackground = function (ctx, graphcanvas) {
  if (this.flags.collapsed) return;
  ctx.fillStyle = "#555";
  ctx.fillRect(0, 0, this.size[0], 20);      // 在节点体内画自定义图形
};
// 自定义 widget 绘制：widget.draw(ctx, node, width, posY, height)
// 颜色：this.color / this.bgcolor / this.boxcolor；分类预设 LGraphCanvas.node_colors[type]
```

### ⑤ 交互（连线起连 / 吸附 / 校验）

```js
// 连线起连（引擎内部）：processMouseDown 命中输出 slot → 记录
//   graphcanvas.connecting_node / connecting_slot，以 CONNECTING_LINK_COLOR("#AFA") 绘制临时贝塞尔；
// processMouseUp 时用 node.getSlotInPosition(x,y) 吸附目标输入 slot，调用
//   node.connect(output_slot, target_node, target_input_slot)   // 返回 LLink 或 null
// 校验钩子：target.onConnectInput(...) 返回 false 则取消；改连 allow_reconnect_links；
// 拖到空白 release_link_on_empty_shows_menu 弹节点菜单创建新节点接上。
// 输入侧默认单连接：已有 link 时新连线会替换旧连接（disconnectInput 先断）。

// 节点自定义交互（pos 为节点坐标系）
MyAddNode.prototype.onMouseDown = function (event, pos, graphcanvas) {
  if (pos[1] < 20) return false;            // 标题栏区域交给画布
  this.myState = !this.myState;
  return true;                              // 返回 true 表示事件已被节点消费
};  // 另有 onMouseMove/onMouseUp/onMouseEnter/onMouseLeave/onKey/onDblClick
```

### ⑥ 序列化（serialize / configure、type→构造器映射）

```js
// 节点序列化（LGraphNode.prototype.serialize，可被 onSerialize 钩子补充数据）
// 输出：{ id, type, pos, size, flags, mode, inputs, outputs, properties,
//        widgets_values?, color/bgcolor/boxcolor?, shape?, subgraph? }
// 注意：type 是反序列化的钥匙；inputs/outputs 只存 {name,type,link(s)} 不存数据。

// 图序列化（LGraph.prototype.serialize）
// 输出：{ last_node_id, last_link_id, nodes, links, groups, config, version }
// links 每项：[link_id, origin_id, origin_slot, target_id, target_slot, type]

// 反序列化（LGraph.prototype.configure(obj)）
// 1. 遍历 obj.nodes，按 type 查 LiteGraph.registered_node_types 取构造器 new 实例
// 2. 调用 node.configure(node_json) 恢复 pos/size/flags/mode/properties/inputs/outputs/widgets_values
// 3. 遍历 obj.links 重建 LLink 并写回 slot 的 link/links 字段
// 4. 递归处理 subgraph 字段（graph/subgraph 节点）
// 5. 恢复 groups、config、last_node_id/last_link_id 计数器

// 自定义序列化：节点实现 onSerialize(o) 向 o 写额外字段；onConfigure(o) 读取。
// 文件加载：graph.load(url)；编辑器：JSON.stringify(graph.serialize()) 保存。
```

## 信息来源

以下 URL 均在本次调研中实际抓取核实（核实时间 2026-08）：

- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/README.md （定位、特性、示例代码、使用项目）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/LICENSE （MIT，Copyright 2013 Javi Agenjo）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/package.json （版本 0.7.14→master、main/types、license、依赖）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/guides/README.md （官方指南：节点、slots、widgets、执行流、事件、快捷键）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/src/litegraph.js （493KB 源码，抓取到开头 32KB + 结尾 32KB：LiteGraph 常量与注册 API、ContextMenu 等；中段截断）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/src/litegraph.d.ts （类型定义：INodeSlot/INodeInputSlot/INodeOutputSlot/IWidget/LGraph/LGraphCanvas/LiteGraph 声明，中段 20KB 截断）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/src/litegraph.test.js （注册/反注册/shape/slot 类型注册测试）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/src/litegraph-editor.js （LiteGraph.Editor：Play/Step/Live 按钮、miniwindow 小地图窗口、multiview、文件拖放）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/editor/examples/subgraph.json 、.../features.json （序列化格式实测：nodes/links/groups/subgraph 嵌套、link 数组顺序）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/editor/js/demos.js 、.../editor/js/code.js （widgets 示例、自定义渲染节点、复制粘贴、graph.serialize/configure 用法）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/doc/classes/LGraph.html 、LGraphNode.html 、LGraphCanvas.html 、LiteGraph.html （yuidoc API 文档：全部方法签名 + 源码行号）
- https://raw.githubusercontent.com/jagenjo/litegraph.js/master/doc/classes/LGraphNode.html （addInput/addOutput/addWidget/serialize/configure/connect 等签名）
- https://data.jsdelivr.com/v1/packages/gh/jagenjo/litegraph.js@master （仓库完整文件树：src/nodes 清单、build/、doc/、editor/）
- https://registry.npmjs.org/litegraph.js （npm 版本时间线：0.7.18 为最新、发布于 2024-01-08、MIT、maintainers）
- https://img.shields.io/github/stars/jagenjo/litegraph.js.json （star ≈ 8.1k）
- https://img.shields.io/github/last-commit/jagenjo/litegraph.js.json （最后提交 2024-01）
- https://github.com/jagenjo/litegraph.js （仓库主页，README 引用；页面抓取多次超时，star 数据以上方 shields.io 为准）

**未能核实/待核实项**：① LGraphCanvas 内置 minimap（drawMiniMap）方法是否存在——源码中段截断无法直接验证，doc/API 无此方法，仅有 `LiteGraph.Editor` 的 miniwindow 小窗口（已核实）；② demo 站 https://tamats.com/projects/litegraph/editor 与 https://litegraph.js.org 本次无法访问；③ 连线类型匹配的精确判定源码（默认不强制校验的结论来自 guides 的 onConnectInput 语义，行为细节待核实）；④ LGraphNode 构造函数字段逐行细节与 addInput 源码实现（以 d.ts + 序列化示例交叉确认，未逐字核对源码中段）。
