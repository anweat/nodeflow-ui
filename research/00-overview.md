# 开源节点流项目调研总览（nodeflow-ui 参考）

> 本文档汇总 `research/` 下 14 份项目深度调研的核心结论，供 nodeflow-ui 设计参考与下一阶段 skill 制作使用。
> 每份项目文档均经联网核实（官网 / GitHub / 源码直读），未核实项已标注「待核实」。

## 1. 调研范围与方法

| 序号 | 项目                        | 文件                                  | 许可       | 定位                                                |
| ---- | --------------------------- | ------------------------------------- | ---------- | --------------------------------------------------- |
| 01   | ComfyUI                     | `01-comfyui.md`                     | GPL-3.0    | AI 图像生成工作流（LiteGraph 派生引擎 + Vue3 前端） |
| 02   | React Flow                  | `02-react-flow.md`                  | MIT        | React 节点画布组件库（xyflow）                      |
| 03   | BaklavaJS                   | `03-baklavajs.md`                   | MIT        | Vue 节点编辑器，GraphTemplate 与实例分离            |
| 04   | AntV X6                     | `04-antv-x6.md`                     | MIT        | 企业级图编辑引擎（MVC 双层架构）                    |
| 05   | LogicFlow                   | `05-logicflow.md`                   | Apache-2.0 | 业务流程图编辑框架（滴滴）                          |
| 06   | Rete.js                     | `06-retejs.md`                      | MIT*       | 强类型可视化编程框架（scopes 插件为 CC-BY-NC-SA）   |
| 07   | Node-RED                    | `07-node-red.md`                    | Apache-2.0 | 低代码事件驱动流编程                                |
| 08   | Langflow                    | `08-langflow.md`                    | MIT        | AI 工作流（基于 @xyflow/react）                     |
| 09   | Flowise                     | `09-flowise.md`                     | Apache-2.0 | LLM 应用编排（基于 React Flow v11）                 |
| 10   | Blender Geometry Nodes      | `10-blender-geometry-nodes.md`      | GPL-2.0+   | 桌面程序化建模节点系统（非 web）                    |
| 11   | Vue Flow                    | `11-vue-flow.md`                    | MIT        | Vue 节点画布组件库                                  |
| 12   | LiteGraph.js                | `12-litegraph.md`                   | MIT        | Canvas 节点渲染引擎（ComfyUI 基础）                 |
| 13   | Drawflow                    | `13-drawflow.md`                    | MIT        | 轻量 DOM 节点编辑器（最小模型参考）                 |
| 14   | ProjectStorm React Diagrams | `14-projectstorm-react-diagrams.md` | MIT        | React 图编辑内核（模型/渲染/交互三层）              |

调研方式：14 个并行子代理，每个联网核实官网文档、GitHub README 与核心源码（raw.githubusercontent.com 直读），核实时间 2026 年。总评共性：**type 注册表 + 纯 JSON 序列化 + 模型与渲染分离**是全部成熟项目的共同架构。

## 2. 横向对比表

| 维度         | ComfyUI                           | React Flow               | Vue Flow                    | X6                         | LogicFlow                    | Rete.js                | Node-RED                  | Langflow                       | Flowise                     | Blender GN              | LiteGraph                | Drawflow                | BaklavaJS                  | ProjectStorm             |
| ------------ | --------------------------------- | ------------------------ | --------------------------- | -------------------------- | ---------------------------- | ---------------------- | ------------------------- | ------------------------------ | --------------------------- | ----------------------- | ------------------------ | ----------------------- | -------------------------- | ------------------------ |
| 渲染技术     | Canvas+DOM                        | DOM+SVG                  | DOM+SVG                     | SVG(+foreignObject HTML)   | SVG                          | DOM+SVG                | SVG                       | DOM+SVG                        | DOM+SVG                     | 原生 OpenGL             | Canvas                   | DOM+SVG                 | DOM+SVG                    | DOM+SVG                  |
| 框架绑定     | Vue 3                             | React                    | Vue 3                       | 框架无关                   | 框架无关(preact)             | 框架无关               | 原生 jQuery               | React                          | React                       | 原生 C++                | 原生 JS                  | 原生 JS                 | 核心无关+Vue 渲染          | React                    |
| 节点模型     | widget 型                         | handle 型                | handle 型                   | port 型(groups)            | port 型(锚点)                | port 型(class)         | port 型(定义驱动)         | handle 型(schema 驱动)         | handle 型(单组件分发)       | port 型(socket)         | widget 型                | handle 型(HTML 模板)    | port 型(NodeInterface)     | port 型(模型类)          |
| 端口类型系统 | 有，类型→颜色双态                | 无内置，用户校验         | 无内置，用户校验            | 无内置（groups 样式/位置） | 无内置（锚点规则校验）       | Socket 类型+pipe 拦截  | 无类型                    | 有，数据类型→颜色表           | 无类型（sourceHandle 语义） | 强类型枚举+颜色表       | 有，类型→颜色表         | 无                      | 有（interface-types 插件） | 无（canLinkToPort 钩子） |
| 动态端口     | ✓ onGetInputs/Outputs            | 需 updateNodeInternals   | 需 updateNodeInternals      | ✓ addPort/removePort      | ✓ 重写 getDefaultAnchor     | ✓ addInput            | 输出数走 defaults 配置    | ✓ dynamic 字段                | ✓ outputAnchors 驱动       | ✓ 动态声明节点         | ✓ onGetInputs/Outputs   | ✓ addNodeInput/Output  | ✓ defineDynamicNode       | ✓ addPort               |
| 连线路由     | 贝塞尔(可切直线)                  | 5 种内置纯函数           | 4 种内置                    | router+connector 双层      | line/polyline/bezier         | 贝塞尔+可自定义        | 正交折线                  | 贝塞尔                         | 贝塞尔+渐变描边             | 贝塞尔(字段虚线)        | 贝塞尔(3 种)             | 贝塞尔(可拖拐点)        | 贝塞尔(可切直线)           | 贝塞尔+A*避障/正交       |
| 子流/分组    | Subgraph 一等公民+Group           | parentId 嵌套+group 节点 | parentNode 嵌套             | embedding 父子+fit 扩缩    | 泳道/动态分组插件            | ModuleNode+scopes 嵌套 | Subflow 一等公民          | 无独立子流                     | Execute Flow+Iteration 容器 | Node Group 一等公民     | graph/subgraph 内嵌      | 不支持（多模块画布）    | GraphTemplate↔实例        | 不支持（仅 Layer）       |
| 运行状态     | 完整闭环：高亮+进度条+错误+bypass | 无内置                   | 无内置                      | 无内置(change:data)        | engine 包+setElementState    | 无内置(引擎解耦)       | status 三字段 5 色+可路由 | buildStatus 徽标+流式输出      | 状态徽章+SSE+回放           | 实时求值+Timings+错误红 | 触发流动画+着色          | 不支持                  | 引擎事件(无高亮组件)       | 不支持                   |
| 序列化       | 双格式 UI/API+版本迁移            | {nodes,edges,viewport}   | {nodes,edges,position,zoom} | {cells} diff 模式          | {nodes,edges} 白名单+adapter | 用户自建(type 注册表)  | 平铺数组+wires 二维       | ReactFlowJson+node schema 快照 | toObject 清理后存储         | DNA(.blend)+JSON 转译   | nodes/links 数组+version | 深拷贝嵌套 JSON(无版本) | {graph, graphTemplates}    | 递归自描述 JSON+延迟解析 |
| 扩展机制     | registerExtension 钩子            | nodeTypes/edgeTypes      | slot 解析链                 | Registry.create+graph.use  | register 双注册表+插件       | Scope/Signal 中间件链  | npm 包声明+registerType   | Python 组件+图标注册链         | 单文件 nodeClass 自动注册   | NOD_REGISTER_NODE       | registerNodeType         | registerNode 模板       | registerNodeType+钩子代理  | FactoryBank 四类工厂     |
| 运行状态     | 完整闭环：高亮+进度条+错误+bypass | —                       | —                          | —                         | engine 包                    | —                     | status 三字段             | buildStatus 徽标               | 状态徽章+SSE                | 实时求值+Timings        | 触发流动画               | —                      | 引擎事件                   | —                       |

*注：Rete.js 主包 MIT；`rete-scopes-plugin`（嵌套/subgraph）与 `rete-structures` 为 CC-BY-NC-SA-4.0 非商业许可，商业使用需自行实现嵌套或走官方 Modules 指南（纯 MIT）模式。ComfyUI 为 GPL-3.0、Blender 为 GPL-2.0+，可参考设计不可直接复制代码。*

## 3. 设计风格横向对比（流派归纳）

### 3.1 节点外观

- **极简卡片流**（React/Vue Flow、Langflow、Flowise、BaklavaJS）：浅色/主题色圆角卡片，白底细边框，标题栏 + 字段区 + 端口列；组件完全自定义，框架只提供定位与状态容器。
- **几何色块流**（LogicFlow、Node-RED、X6）：紧凑几何形状（rect/circle/diamond），Node-RED 为 100×30 小矩形 + 23 色柔和色板 + 白色 2:3 图标 + 简短标签（标签/图标支持静态值或函数动态求值）。
- **深色工业流**（ComfyUI、LiteGraph、Blender GN）：深色 Canvas/原生 UI，标题栏 + widget 参数列 + 类型色小圆点端口；Blender 标题栏绿色（Group 内节点）、紧凑圆角矩形、宽度可调、折叠为圆点。
- **工程风格流**（ProjectStorm）：青色节点 + 2px 黑边框 + 半透明标题栏 + 渐变端口区。

### 3.2 端口设计

- **类型色系统**（ComfyUI/LiteGraph/Langflow/Blender）：端口颜色 = 数据类型映射（如 Langflow Message 靛蓝/JSON 红/Table 粉；Blender Geometry 海绿/Float 浅灰/Vector 蓝紫）；LiteGraph 有 color_on/color_off 双态；Blender 还以形状区分字段（菱形）与单值（竖矩形），字段连线虚线。
- **类型与颜色解耦**（BaklavaJS）：`data-interface-type` 属性 + CSS 着色，类型表与色表分离（可主题化/色盲友好）。
- **端口即组件**（React/Vue Flow handle、X6 port 分组）：Handle 组件自由定位；X6 端口 groups+items 继承 + 位置算法注册表（absolute/left/right/ellipse 等 8 种）。
- **端口即模型坐标**（LogicFlow 锚点）：anchor 是 Model 计算的坐标点数组，渲染/命中/序列化共用一份数据。
- **端口即节点**（Node-RED Subflow）：子流程的输入/输出/status 端口在子流程内部是灰色方块节点，可正常连线。

### 3.3 连线设计

- **贝塞尔主流**：绝大多数项目默认贝塞尔；差异化细节：Langflow 预览线/边颜色跟随起始端口类型色；Flowise 渐变描边（sourceColor→targetColor）+ 分支标签；Blender 按类型着色 + 无效连线实心红线即时反馈。
- **正交折线**（Node-RED、LogicFlow 默认 polyline）：业务流程图风格，LogicFlow 折点可拖；Node-RED 用 3px 主线 + 20px 隐形加宽命中路径（低成本高收益的点选技巧）。
- **路由可插拔**（X6 router+connector 双层、ProjectStorm A* 避障/RightAngle、React Flow 5 种内置路径纯函数）。

### 3.4 画布交互

- **基础三件套**：拖拽节点、滚轮缩放 + 拖拽平移、框选（lasso）——全部项目具备。
- **增量重绘**：LiteGraph 双层 Canvas + 可见性裁剪 + 脏标记重绘；Node-RED dirty 标记。
- **状态机驱动**（ProjectStorm）：一次拖拽 = 一个 State（进入记录初始值、移动更新、结束 eject），交互范式可整体替换。
- **对齐辅助**：X6 snapline、LogicFlow 内置对齐线、Node-RED 网格吸附（默认关）、React Flow 需插件。
- **右键菜单**：ComfyUI、LiteGraph、LogicFlow（可插拔 Menu 插件）、Node-RED（workspace 级）、React Flow 需插件。

## 4. 借鉴矩阵（哪个项目在哪个方向上最强）

| 设计方向                      | 首选参考                                                          | 次选参考                                                                                     |
| ----------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 节点渲染架构（容器/组件分离） | React Flow（NodeWrapper 管定位选中、用户组件管长相）              | Vue Flow（Wrapper 同构，style 支持回调函数）                                                 |
| 端口类型色系统                | Blender GN（类型表与颜色表分离）                                  | Langflow（单查色函数三处共用）、LiteGraph/ComfyUI（双态色）                                  |
| 端口数据模型                  | LogicFlow（锚点=模型坐标一份数据三处用）                          | X6（groups 继承 + 位置算法注册表）                                                           |
| 连线交互与校验                | X6（validateMagnet/Connection/Edge 三阶段）                       | Node-RED（隐形命中路径）、Langflow（语义端口 id）                                            |
| 画布交互架构                  | ProjectStorm（状态机）                                            | LogicFlow/X6（插件化交互模块）                                                               |
| 子流/嵌套                     | Blender（Node Group 接口 + Panels 面板 + Tab 进出 + breadcrumbs） | BaklavaJS（GraphTemplate↔实例分离）、Node-RED（subflow 端口即节点）、ComfyUI（widget 提升） |
| 运行状态反馈                  | ComfyUI（执行闭环：高亮+进度条+错误+bypass）                      | Node-RED（status 三字段可路由）、Flowise（SSE+回放）                                         |
| 序列化                        | ComfyUI（双格式+版本迁移）                                        | Node-RED（wires 二维数组平铺）、ProjectStorm（id 引用延迟解析）                              |
| 扩展机制                      | Rete.js（Scope/Signal 中间件链）                                  | Flowise（单文件 nodeClass 自动注册）、Node-RED（npm 包协议）                                 |
| 性能（大画布）                | LiteGraph（双层 Canvas+裁剪+脏标记）                              | React Flow（视口裁剪+订阅级重渲染）                                                          |
| 字段/端口共行                 | Blender GN（字段菱形+虚线+隐式广播）                              | Langflow（多类型灰点+tooltip）                                                               |
| 动态端口                      | ComfyUI（onGetInputs/Outputs）                                    | Langflow（dynamic 字段+模板变量）、BaklavaJS（defineDynamicNode）                            |

## 5. 可学习点主题汇总

### 5.1 架构层面

1. **type 注册表是万物基础**：所有成熟项目都是「type 字符串 ↔ 构造器/定义 ↔ 渲染组件」三合一注册（React Flow nodeTypes、X6 Registry、LogicFlow register、Node-RED registerType、ProjectStorm FactoryBank、LiteGraph registerNodeType）。注册表保证"能存就能读、能读就能画"。
2. **模型与渲染分离**：ProjectStorm 三层（模型纯 TS 类 / Widget 渲染 / State 交互）+ DiagramEngine 桥接；X6 MVC 双层（Cell Model + CellView）；数据与 DOM 解耦是序列化与测试的前提。
3. **纯 JSON 序列化**：全部项目均为 JSON；差异在结构（平铺数组 vs 嵌套 layers）与版本（ComfyUI v0.4→v1 迁移、Drawflow 无版本号的教训）。
4. **schema 快照随节点存储**（Langflow/Flowise）：节点实例保存自己的 schema 版本，升级时 diff 提示——解决版本兼容的实用方案。
5. **双格式序列化**（ComfyUI）：UI format（完整可编辑）与 API format（执行语义精简）分离，各取所需。

### 5.2 节点与端口

6. **端口类型→颜色单一查色函数**（Langflow）：端口、预览线、选中态三处共用同一查色表。
7. **端口 id 语义化**（Langflow）：Handle id 是 JSON 对象（自解释、可迁移）；Flowise 用 sourceHandle 承载分支语义。
8. **widget↔端口互转**（ComfyUI）：widget 拖线自动转 input 槽位——输入形态灵活性的典范。
9. **紧凑 widget 声明**（LiteGraph）：一行式 addWidget + options.property 绑定；Node-RED 表单靠 id 约定自动绑定 defaults。
10. **字段与端口共行**（Blender）：字段（菱形、虚线、可隐式输入）与单值（矩形、实线）在同一行区分，语义清晰。

### 5.3 交互与体验

11. **隐形加宽命中路径**（Node-RED）：20px 透明路径包裹细线，点选体验大幅提升、成本极低。
12. **三阶段连线校验**（X6）：validateMagnet → validateConnection → validateEdge，起连点、连线过程、落点分层拦截。
13. **连线状态机**（LogicFlow/ProjectStorm）：起连 → 拖动 → 悬停吸附 → 校验 → 落线/取消，各阶段可插拔。
14. **运行状态一等公民**（Node-RED）：status({fill,shape,text}) 三字段 5 色语义，且状态消息本身可被流捕获路由——状态不只是 UI 装饰。
15. **bypass 用重连非改图**（ComfyUI）：禁用节点通过旁路连线实现，不破坏原图结构。
16. **执行反馈闭环**（ComfyUI）：WebSocket 事件 → store → 节点高亮/进度条/错误框，事件驱动状态更新。

### 5.4 子流与分组

17. **端口即节点**（Node-RED/Blender）：子流边界用特殊节点（in/out/status 灰色方块、Group Input/Output 普通节点）表达，与内部节点统一建模。
18. **模板与实例分离**（BaklavaJS）：GraphTemplate 保存图状态，创建 Graph 实例；模板更新自动重建实例——比"复制节点"更优雅的子流复用。
19. **实例引用定义**（Node-RED/ComfyUI）：子流实例 type = `subflow:<定义id>`，属性覆盖（env）只存差异，不重复存全部。
20. **Group 接口面板**（Blender）：bNodeTreeInterface 与 socket 双向同步，接口编辑在侧边栏完成；Tab 进出组 + breadcrumbs 层级导航。

### 5.5 性能与工程

21. **Canvas 渲染三板斧**（LiteGraph）：双层 Canvas（静态层/交互层）+ 可见性裁剪 + 脏标记重绘。
22. **视口裁剪 + 订阅级重渲染**（React Flow）：只渲染可见节点、变化只通知订阅者。
23. **batch 事务更新**（X6）：批量操作合并为一次渲染（graph.batchUpdate）。
24. **插件化交互**（LogicFlow/X6/ProjectStorm）：菜单、快捷键、对齐线、框选都是可插拔模块，按需加载。
25. **npm 包发现协议**（Node-RED）：package.json 声明节点 + 类型注册表 + 在线安装，节点生态的扩展范式。

## 6. 综合 node 实现思路模板

综合 14 个项目的共性（四层模型：Node / Port / Edge / Graph）+ 各项目亮点，给出 nodeflow-ui 可直接落地的统一伪代码/TS 骨架。

### 6.1 核心数据模型

```ts
// ── 四层模型：Node / Port / Edge / Graph（参考 Node-RED wires、ComfyUI links、React Flow nodes/edges）
interface Graph {
  id: string;
  version: number;                        // 序列化版本，迁移入口（ComfyUI v0.4→v1 教训）
  nodes: Map<string, Node>;
  edges: Map<string, Edge>;
  viewport?: { x: number; y: number; zoom: number };  // React/Vue Flow 惯例
}

interface Node {
  id: string;
  type: string;                           // 注册表 key（Node-RED registerType / X6 shape）
  position: { x: number; y: number };
  data: Record<string, unknown>;          // 业务字段（React Flow 惯例）
  // 端口：按需声明，或由 type 定义推导（ComfyUI 动态 onGetInputs 思路）
  inputs?: Port[];                        // 可选：端口声明（或存于 type 定义）
  outputs?: Port[];
  meta?: {                                // 视图状态（序列化可带可不带）
    width?: number; height?: number;
    collapsed?: boolean;                  // Blender 折叠为圆点
    selected?: boolean;                   // 保存前清理（Flowise 教训）
  };
}

interface Port {
  id: string;                             // 语义化 id（Langflow：JSON 对象自解释）
  name: string;
  type: PortType | PortType[];            // 类型系统：单类型 / 多类型 / '*' 通配（ComfyUI）
  direction: 'in' | 'out';
  color?: string;                         // 由类型查色表推导，不直接存（Blender 类型表与色表分离）
  hidden?: boolean;                       // SOCK_HIDDEN 未使用端口隐藏（Blender Ctrl-H）
  dynamic?: boolean;                      // 动态端口标记
}

interface Edge {
  id: string;
  source: string; sourcePort: string;
  target: string; targetPort: string;
  data?: { label?: string };              // 分支标签（Flowise EdgeLabelRenderer）
  status?: 'active' | 'error';            // 运行状态
}
```

### 6.2 节点注册表（type → 定义三合一）

```ts
// 注册表：type 字符串 ↔ 定义（schema/默认值）↔ 渲染组件（React Flow nodeTypes / X6 Registry / Node-RED registerType）
interface NodeDefinition {
  type: string;
  title: string;
  category: string;                        // palette 分类（Node-RED category / Flowise category）
  color: string;                           // 节点背景色（Node-RED 柔和色板）
  icon?: string;                           // 图标名或函数（Node-RED 三类图标来源）
  inputs: PortDef[];                       // 端口定义
  outputs: PortDef[];
  defaults: Record<string, { value: unknown; validate?: (v: unknown) => boolean }>;  // Node-RED defaults 校验
  advanced?: string[];                     // 高级字段隐藏列表（Langflow isCanvasVisible）
  create(data: Record<string, unknown>): NodeInstance;   // 反序列化构造
  render(props: NodeProps): ReactNode;     // 渲染组件（可选，走全局组件时省略）
}

interface NodeRegistry {
  register(def: NodeDefinition): void;
  get(type: string): NodeDefinition | undefined;
  has(type: string): boolean;
  // 未知类型：渲染为虚线占位节点（Node-RED unknown 节点、Flowise 兼容）
}

// 注册表保证"能存就能读、能读就能画"（ProjectStorm FactoryBank 哲学）
```

### 6.3 端口类型与颜色系统（Blender + Langflow 融合）

```ts
// 类型表与颜色表分离（Blender std_node_socket_colors 思路，可主题化/色盲友好）
const PORT_TYPE_COLORS: Record<PortType, string> = {
  string: '#4a90d9', number: '#9e9e9e', boolean: '#b39ddb',
  image: '#26a69a', object: '#ef5350', json: '#e53935',
  // ... 按 nodeflow-ui 数据类型扩展
};

// 单一查色函数：端口、预览线、选中态三处共用（Langflow 思路）
function portColor(type: PortType | PortType[]): string {
  if (Array.isArray(type)) return type.length === 1 ? PORT_TYPE_COLORS[type[0]] : MULTI_TYPE_GRAY;
  if (type === '*') return WILDCARD_GRAY;
  return PORT_TYPE_COLORS[type] ?? UNKNOWN_GRAY;
}

// 连线校验：类型兼容 + 防自连 + 防重复 + 分支规则（X6 三阶段：validateMagnet/Connection/Edge）
function canConnect(src: Port, dst: Port, graph: Graph): boolean {
  if (src.nodeId === dst.nodeId) return false;               // 防自连（可配）
  if (src.direction === dst.direction) return false;         // 单向流
  if (!typesCompatible(src.type, dst.type)) return false;    // 类型兼容（* 通配 / 数组任一匹配）
  if (findEdge(graph, src, dst)) return false;               // 防重复（Node-RED 同端口单连）
  return true;
}
```

### 6.4 数据流与执行状态（ComfyUI 闭环 + Node-RED status）

```ts
// 数据流：执行事件 → store → 节点渲染（ComfyUI executionStore 思路）
interface ExecutionStore {
  running: Set<string>;        // 执行中节点
  progress: Map<string, number>;  // 0-100 进度条
  errors: Map<string, string>; // 错误信息（红框 + 面板）
  bypass: Set<string>;         // 禁用节点（品红，ComfyUI）
  // 事件：executing/executed/execution_error/progress → 更新 store → 订阅者重渲染
  subscribe(nodeId: string, cb: (s: NodeStatus) => void): () => void;
}

// 节点运行状态上报（Node-RED status 三字段，状态本身可路由）
interface NodeStatus {
  fill: 'red' | 'green' | 'yellow' | 'blue' | 'grey';
  shape: 'dot' | 'ring';
  text: string;                // < 20 字符
}
// 渲染：节点下方圆点/圆环 + 文本（Node-RED .red-ui-flow-node-status-dot-{color}）
// 旁路：bypass 用重连而非删边改图（ComfyUI）
```

### 6.5 渲染层（容器/组件分离，React Flow NodeWrapper 思路）

```tsx
// 容器（框架内置）：定位、选中、拖拽、状态类 —— 用户组件只管长相
function NodeWrapper({ node, def, status }: { node: Node; def: NodeDefinition; status: NodeStatus }) {
  return (
    <div
      className={cls('nf-node', { selected: node.meta?.selected, collapsed: node.meta?.collapsed })}
      style={{ transform: `translate(${node.position.x}px, ${node.position.y}px)` }}
      data-nodeid={node.id}                    // ProjectStorm data-* 命中契约
    >
      <def.render node={node} status={status} />   // 用户组件（默认走 GenericNode 通用渲染）
    </div>
  );
}

// 通用节点渲染（Langflow GenericNode / Flowise 单组件分发思路）：
// schema 驱动：标题/图标/描述/字段区/端口区，不再为每类节点写组件
function GenericNode({ node, def }: { node: Node; def: NodeDefinition }) {
  return (
    <div className="nf-card" style={{ background: def.color }}>
      <header>{def.icon && <Icon name={def.icon} />}{def.title}</header>
      <section className="nf-fields">
        {def.inputs.filter(p => !p.hidden).map(p => <PortRow key={p.id} port={p} />)}
      </section>
      <footer>{/* 输出区 / 状态徽章 */}</footer>
    </div>
  );
}
```

### 6.6 交互层（连线状态机 + 可插拔交互，LogicFlow/ProjectStorm 思路）

```ts
// 连线交互状态机：起连 → 拖动 → 悬停吸附 → 校验 → 落线/取消
interface LinkDragState {
  source: Port;
  previewPath: string;            // 预览线（Langflow：颜色=起始端口类型色）
  hoverTarget?: Port;             // 悬停吸附（connectionRadius=20-30）
  onMove(e: MouseEvent): void;    // 更新预览线
  onUp(e: MouseEvent): void;      // 校验 canConnect → addEdge / 取消
  onCancel(): void;               // Esc 取消
}

// 画布交互模块化（LogicFlow 插件协议 / X6 插件）：
interface InteractionPlugin {
  name: string;                    // 'selection' | 'snapline' | 'menu' | 'dnd' | 'minimap'
  install(ctx: CanvasContext): void;
  render?(): ReactNode;            // 如 minimap、右键菜单
}
```

### 6.7 序列化（双格式 + 版本迁移，ComfyUI 思路）

```ts
// UI format：完整可编辑（含 meta/viewport/分组/子流定义）
interface WorkflowJSON {
  version: 1;                      // 迁移入口：migrate[v0→v1]（ComfyUI workflowSchema.ts）
  nodes: NodeJSON[];               // {id,type,position,data,meta}
  edges: EdgeJSON[];               // {id,source,sourcePort,target,targetPort}
  viewport?: { x: number; y: number; zoom: number };
  subgraphs?: Record<string, SubgraphJSON>;   // 子流定义（ComfyUI definitions.subgraphs）
  groups?: GroupJSON[];            // 视觉分组
}
// 反序列化：先建节点（type→定义→构造）再建连线（第二遍，引用全部就绪）
// 未知 type → 占位节点 + 错误提示（Node-RED unknown / Flowise 兼容）
// 保存前清理：selected/status/运行时数据（Flowise 教训）
// 剪贴板：导出选中子集 + 自动附带依赖（config 节点 / 子流定义，Node-RED createExportableNodeSet）
```

### 6.8 子流实现（BaklavaJS 模板/实例 + Node-RED 端口即节点）

```ts
// 定义与实例分离：subflow 定义保存为模板，实例引用定义 id（Node-RED subflow:<id>）
interface SubflowDef {
  id: string;
  graph: WorkflowJSON;             // 内部图（含 in/out 端口节点，Node-RED/Blender 思路）
  interface: { inputs: PortDef[]; outputs: PortDef[]; };  // 对外接口（Blender bNodeTreeInterface）
}
// 实例节点：type = 'subflow:' + defId，env 属性覆盖只存差异（Node-RED）
// 模板更新 → 实例自动重建（BaklavaJS GraphTemplate 联动）
// 层级导航：点击进入子流 + breadcrumbs（Blender Tab 进出组）
// 递归防护：子流不能包含自身（直接或间接，Node-RED/Blender 共识）
```

## 7. 对 nodeflow-ui 的总体建议（要点）

1. **架构**：四层模型（Node/Port/Edge/Graph）+ type 注册表 + 模型渲染分离，这是 14 个项目验证过的共识路径。
2. **差异化方向**（多数 web 项目薄弱处，可重点投入）：类型色系统与字段概念（Blender）、执行状态闭环（ComfyUI）、子流模板化复用（BaklavaJS/Blender）、端口语义化（Langflow）、隐形命中路径等交互细节（Node-RED）。
3. **许可红线**：ComfyUI（GPL-3.0）、Blender（GPL-2.0+）、Rete scopes 插件（CC-BY-NC-SA）只可参考设计思路，不可复制代码；MIT/Apache 项目（React Flow、X6、LogicFlow、Node-RED、Langflow、Flowise、LiteGraph、Drawflow、BaklavaJS、ProjectStorm、Vue Flow）可深度借鉴。
