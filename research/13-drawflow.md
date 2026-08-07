# 13. Drawflow 深度调研

> 调研日期：2026-08（star/fork/commit 数为抓取 GitHub 页面时的实时值）。文档事实来自文末「信息来源」列出的 URL：GitHub 仓库页与 README、package.json、npm registry、commits atom feed、`src/drawflow.js`（首尾段源码，中段 48KB 因抓取工具限制未直接读取，涉及 addNode/createNode/addNodeImport/updateConnectionNodes/drawLine 等方法的实现细节，已用 @types/drawflow 类型定义、README、CSS 及已读源码片段交叉核实，无法核实处标注「待核实」）、`src/drawflow.css`、`docs/` 示例文件、DefinitelyTyped 的 `@types/drawflow`。

## 1. 项目概览

- **一句话定位**：一个用原生 JavaScript 实现的「极简流程库」（README 原话 "Simple flow library"），四行代码即可在任意 HTML 容器中创建一个可拖拽、可连线的数据流编辑器，自带节点/连线/模块/序列化/事件，**不含执行引擎**（纯编辑器）。
- **技术栈**：
  - 原生 JavaScript（ES6 class，单文件 `src/drawflow.js` 约 81KB / 2000+ 行，**零运行时依赖**，package.json 中 dependencies 为空）
  - 渲染：**DOM**（节点为 HTML 元素，`transform: translate+scale` 实现平移缩放）+ **SVG**（连线为 `<path>` 贝塞尔曲线）
  - 可选集成：Vue 2/3 组件节点（构造器第二参 `render`，见 README "Vue Support component nodes && Nuxt"）；LitElement 自定义元素示例（`docs/drawflow-element.*`）
  - 构建：webpack 4 + gulp（`main: dist/drawflow.min.js`，UMD 产物）；TypeScript 需外部包 `@types/drawflow`（官方未内置类型）
- **许可与社区**（核实于 2026-08）：
  - License：**MIT**（README、LICENSE 文件、package.json `"license": "MIT"` 三重确认）
  - GitHub：**6.1k stars** / 882 forks / 79 watchers / 231 commits（仓库页实时值）；作者 jerosoler（Jero Soler）
  - npm：包名 `drawflow`，最新 **0.0.60**（registry 确认，发布于 2024-09-03）
  - 维护状态：**低维护/停滞**——最后一次 commit 为 2024-09-03（"Update verion 0.0.60"，atom feed 核实），此后约两年无提交；Issues 246 / PR 26 积压
  - 移动端支持是卖点（README Features 列出 Mobile support）
- **URL 清单**：
  - 仓库：https://github.com/jerosoler/Drawflow
  - Live Demo：https://jerosoler.github.io/Drawflow/
  - 主题生成器：https://jerosoler.github.io/drawflow-theme-generator/
  - npm：https://www.npmjs.com/package/drawflow（CDN：jsdelivr / unpkg `drawflow@0.0.60/dist/drawflow.min.js`）
  - 官方文档站 `docs.drawflow.js.org`：多次尝试均 **TLS 握手失败/超时，不可达（待核实）**——实际上该项目的「官方文档」就是仓库 README 本身

## 2. 节点流设计风格

### 节点外观（DOM 渲染）

- 节点是普通 HTML 元素：`.drawflow-node`（绝对定位，默认宽 160px、最小高 40px、圆角 4px、边框 2px solid black、内边距 15px），`id="node-<id>"`；CSS 默认主题极简（背景 cyan、选中变红、悬停 `cursor: move`），实际使用几乎都要靠 `docs/beautiful.css` 或主题生成器定制外观。
- 节点内部结构（源码 `addNodeInput/addNodeOutput` 与 CSS 核实）：`.drawflow_content_node`（内容区，宽度 100%）+ `.inputs` 列 + `.outputs` 列，两列宽 0px（圆点溢出到节点两侧外）。
- **自定义模板是核心机制**：`addNode(..., html)` 的 `html` 参数直接作为节点内容 HTML 注入；`registerNode(name, html)` 注册可复用模板后按名字引用；Vue 模式可传组件。**`df-*` 属性约定**：节点 HTML 内任何 `<input df-name>`、`<textarea>`、`<select>`、`contenteditable` 元素，其 `df-xxx` 属性名即 node.data 的键，自动双向同步（容器级 `input` 事件委托 → `updateNodeValue`）。
- 无标题栏/图标/折叠形态这些内置概念——标题就是模板里的任意 HTML，一切靠模板自绘。

### 端口样式（input/output 小圆点）

- 端口是 `.input` / `.output` 两个 `<div>` 列表：默认 20×20px 白色圆点、2px 黑边框、`cursor: crosshair`；`.input` 背景黄色、`left: -27px`（溢出节点左侧），`.output` `right: -3px`（溢出右侧），`margin-bottom: 5px` 垂直排布。
- 端口**没有类型系统**：数据模型里只有 `input_1`/`output_1` 这类序号键名（class 也按此命名 `input_1`、`output_1`），无类型字段、无类型颜色语义、无类型校验（详见第 4 节）。
- 端口数量即 `addNode` 的 `inputs`/`outputs` 参数；运行时可用 `addNodeInput(id)`/`addNodeOutput(id)`/`removeNodeInput(id, class)`/`removeNodeOutput(id, class)` 动态增删（删除端口会自动清理相关连线并重排其余端口序号，源码 `removeNodeInput/removeNodeOutput` 已核实）。

### 连线样式（SVG 曲线）

- 连线是 **SVG 贝塞尔曲线**：`.connection`（绝对定位 div，`aspect-ratio: 1/1`、`pointer-events: none`）内嵌 `<svg>` + `<path class="main-path">`（`fill: none; stroke-width: 5px; stroke: steelblue`，悬停变 `#1266ab`、选中变 `#43b993`，`pointer-events: all` 可点击）。
- 曲率由 `curvature`（默认 0.5）控制；线宽 `line_path`（默认 5）；reroute 模式下还有 `<circle class="point">` 可拖拽拐点（详见交互节）。
- 连线 DOM 类名直接编码了连接信息（源码 `removeConnection`/`click` 的 classList 解析已核实）：`connection node_in_node-<inputId> node_out_node-<outputId> <output_class> <input_class>`，例如 `node_in_node-17 node_out_node-16 output_1 input_1`；SVG 路径的具体贝塞尔公式在源码中段 `drawLine` 内，「待核实」。
- 连线没有方向箭头、没有动画、没有数据流动画（纯静态曲线）。

### 画布交互

- **节点拖拽**：鼠标按下节点 → `drag` 标记 → mousemove 改 `top/left` 并同步写回数据模型 `pos_x/pos_y` → 实时重画连线（`updateConnectionNodes`）；`draggable_inputs`（默认 true）控制是否可按住 input 圆点拖动节点，`dragEnd` 时若位移非零触发 `nodeMoved`。
- **缩放平移**：滚轮缩放（`zoom_enter`，README 写 Ctrl+滚轮；`zoom_max 1.6 / zoom_min 0.5 / zoom_value 0.1`）；**点击画布空白拖动平移**（`editor_selected` → `precanvas.style.transform = translate(x,y) scale(zoom)`，触发 `translate` 事件）；`editor_mode = 'edit' | 'fixed' | 'view'` 三种模式（fixed 只允许平移画布、节点不可动；view 只读）。移动端：touch 事件 + Pointer Events 双指 pinch 缩放（`pointerdown_handler` 等已核实）。
- **框选/多选**：❌ **不支持**——无框选、无多选（一次只能选中一个节点，选中加 `.selected` class）；也无对齐辅助线、无复制粘贴、无快捷键面板（仅 `key` 处理器监听 del/Delete 删除）。
- **连线起连**：按住输出圆点拖出（`connection` 标记 + `drawConnection` 实时画一条临时线，触发 `connectionStart`），松手落在 `.input` 上即成连接（`connectionCreated`），落在空白则取消（`connectionCancel`）；`force_first_input` 选项允许落在节点本体上时自动连第一个输入。连线点选后右键或点删除按钮 `removeConnection()`；`removeSingleConnection()` 编程式断线。
- **删除**：选中元素后按 Del 键，或点浮出的 `.drawflow-delete` 圆形删除钮（选中节点/连线时出现）。
- **Reroute 拐点**：`reroute = true` 时双击连线添加可拖拽的 `.point` 拐点（`addReroute/removeReroute/rerouteMoved` 事件，拐点坐标存进 `connections[].points` 数组，源码 `drag_point` 分支已核实）；`reroute_fix_curvature` 可修正拐点曲率。
- 右键菜单：内置极简（删除选项，`contextmenu` 事件可接管自定义）；双击 `dblclick` 用于添加 reroute 点。

## 3. 相关方向设计

- **子图 / 子流**：不支持图内嵌套子图；替代方案是 **Modules 模块机制**——`addModule(name)` / `changeModule(name)` / `removeModule(name)` 在同一编辑器实例内维护多个独立画布（默认模块 `Home`），每个模块是 `drawflow.drawflow.<name>.data` 的独立节点集合，切换时整画布重渲染（`changeModule` 清空 DOM 后 `import()` 重建，源码已核实）。模块与节点一一映射（`getModuleFromNodeId`），连线不能跨模块。
- **分组 / 泳道 / 容器**：❌ 不支持。
- **节点折叠 / 未使用端口隐藏**：❌ 不支持。
- **运行状态展示**：❌ 不支持——Drawflow 是纯编辑器，无执行引擎、无运行态概念（执行状态需自己用 `class` 参数或模板内 DOM 实现）。
- **MiniMap / 缩略图**：❌ 不支持。
- **属性面板**：无内置侧边属性面板；数据编辑走两条路：①节点模板内嵌 `df-*` 表单控件直接在节点上编辑（双向同步 node.data）；②编程式 `updateNodeDataFromId(id, data)` 更新。`nodeDataChanged` 事件在 df-* 控件变化时触发（README 事件表）。
- **节点库 / Palette**：无内置面板与搜索；`registerNode(name, html|component, props, options)` 注册可复用模板（存于 `this.noderegister`，构造器已核实），配合 `getNodesFromName(name)` 按类型查询，节点分类/搜索需自行实现 UI。

## 4. 数据模型与核心架构

### 图数据结构（Drawflow 单类直存，无独立 Node/Edge 类）

整个图就是一个嵌套 JSON，构造器初始化 `this.drawflow = { "drawflow": { "Home": { "data": {} } } }`，运行时直接读写它（源码多处直接 `this.drawflow.drawflow[this.module].data[id]` 赋值，已核实）：

```jsonc
{
  "drawflow": {
    "Home": {                    // 模块名（默认 Home，可 addModule 扩展）
      "data": {
        "16": {                  // 节点 id（自增数字；useuuid=true 时为 uuid 字符串）
          "id": 16,
          "name": "facebook",    // 节点名（addNode 第一个参数，非唯一）
          "data": { "name": "" },// 用户数据（df-* 控件同步目标）
          "class": "facebook",   // 附加到节点的 class（可多个，空格分隔）
          "html": "<div>...</div>", // 节点模板 HTML（或注册名）
          "inputs": {            // 输入端口：序号键名 → 连接列表
            "input_1": { "connections": [ { "node": "16", "input": "output_1" } ] }
          },
          "outputs": {           // 输出端口
            "output_1": { "connections": [ { "node": "17", "output": "input_1" } ] }
          },
          "pos_x": 226,          // 画布坐标（拖拽时实时写回）
          "pos_y": 138
        }
      }
    }
  }
}
```

- **节点字段**（README export 示例 + @types/drawflow `DrawflowNode` 双重核实）：`id / name / data / class / html / inputs / outputs / pos_x / pos_y`，另 `typenode`（boolean，Vue 组件节点标记）在类型定义中。**注意：Drawflow 没有 `drawflow.nodes` 顶层数组，也没有 `typemap` 字段**——任务描述中的这两个概念在本项目中不存在；端口没有任何类型信息（无 type 字段、无类型校验、无类型→颜色映射）。
- **连接是双向冗余存储**：同一连接同时写进输出端的 `outputs[output_N].connections`（记录 `{node, output}` = 目标节点 id + 目标端口名）和输入端的 `inputs[input_N].connections`（记录 `{node, input}` = 源节点 id + 源端口名）；`output`/`input` 字段指向**对方端口名**，语义随所在侧变化（这一点极易混淆）。reroute 时每项附加 `points: [{pos_x,pos_y}, ...]`（源码 `drag_point` 分支已核实）。
- **ID 策略**：默认自增数字（`nodeId` 从 1 起，`load()` 时扫描所有模块取 max+1）；`useuuid = true` 时新节点用 `getUuid()` 生成 v4 字符串；`addNode` 返回 id（number 或 string）。

### DOM 与数据绑定

- **数据是唯一真相源**：节点 DOM 的 `top/left`、位置、端口数量全部由 `drawflow` 对象驱动重建；反过来拖拽/连线/df-* 输入事件又即时写回该对象（`position()` 里 `pos_x/pos_y` 写回、`removeConnection()` 里 splice 双向数组、`updateNodeValue` 里同步 data）。数据 → DOM 是「整图重建」模式：`load()` 遍历 `data` 逐节点 `addNodeImport` 建 DOM、再统一 `updateConnectionNodes` 画线；`changeModule`/`import` 都是清空 `precanvas.innerHTML` 后重建。
- 没有模型/视图分层，没有响应式状态管理；事件订阅用最简发布订阅（`events` 对象 + `on/removeListener/dispatch`）。

### 序列化（export / import）

- `export()`：`JSON.parse(JSON.stringify(this.drawflow))` 深拷贝返回，并 `dispatch('export', data)`；`import(data, notifi=true)`：`clear()` 后整树替换 → `load()` 重建 DOM 与连线 → `dispatch('import')`。**保存格式即内部运行时格式**，无版本号字段、无迁移机制（破坏性变更需自行处理，待核实是否有版本演进历史）。
- `clear()` 重置为 `{drawflow: {Home: {data: {}}}}` 并清空 DOM；`clearModuleSelected()` 只清当前模块。

### 事件系统（`editor.on(event, cb)`，README 事件表 + 源码 dispatch 核实）

- 节点：`nodeCreated(id)`、`nodeRemoved(id)`、`nodeSelected(id)`、`nodeUnselected(true)`、`nodeMoved(id)`、`nodeDataChanged(id)`（df-* 变化）
- 连线：`connectionStart({output_id, output_class})`、`connectionCreated({output_id, input_id, output_class, input_class})`、`connectionRemoved(同)`、`connectionSelected(同)`、`connectionUnselected(true)`、`connectionCancel(true)`、`addReroute(id)`、`removeReroute(id)`、`rerouteMoved(id)`
- 模块：`moduleCreated(name)`、`moduleChanged(name)`、`moduleRemoved(name)`
- 输入/画布：`click`、`clickEnd`、`contextmenu`、`mouseMove({x,y})`、`mouseUp`（README 列有，@types 未收录）、`keydown`、`zoom(level)`、`translate({x,y})`、`import`、`export(data)`

### 关键源码文件路径（仓库内）

| 路径 | 内容 |
| --- | --- |
| `src/drawflow.js` | **全部核心逻辑单文件**（Drawflow 类：构造/start/事件委托/拖拽/连线/增删节点/模块/序列化/事件） |
| `src/drawflow.css` | 默认主题样式（上文所有类名） |
| `dist/drawflow.min.js` + `dist/drawflow.min.css` | 发布产物（npm main） |
| `docs/index.html` | LIVE DEMO 示例（含 facebook/slack/telegram 等演示节点） |
| `docs/drawflow-element.html` + `.js` | LitElement 自定义元素封装示例（含 `addNode`/`addConnection` 真实调用） |
| `docs/beautiful.css` | 美化主题示例（好看样式参考） |
| `webpack.config.js` / `gulpfile.js` / `package.json` | 构建与发布配置 |

### 执行引擎 / 数据流模型

**无执行引擎**：Drawflow 只管理图的结构与几何，不运行节点、不传递数据、无调度。数据流由使用者自己实现——典型做法是遍历 `node.inputs[..].connections` 找上游输出，按需求值（README 与源码均无执行相关 API，这是与 LiteGraph/ComfyUI 的本质区别）。

## 5. 可以学习复用之处

- **最小数据模型**：学到「一个嵌套 JSON 走天下」——`{drawflow: {模块: {data: {id: node}}}}`，node 只含 `id/name/data/class/html/inputs/outputs/pos_x/pos_y` 九个字段，端口无类型、无对象化，导出格式即内存格式。怎么用：nodeflow-ui 若做轻量原型，可以照此把图模型压成纯 JSON（不建 Node/Edge 类体系），用 `{node, input/output}` 双向冗余 connections 存边，省掉图论中间层，等需要类型系统/自动布局时再升级。
- **DOM 渲染 + df-\* 数据绑定**：学到「节点模板就是 HTML 字符串 + 约定属性同步」——`df-name` 属性让任意 input/textarea/select/contenteditable 自动绑定 `node.data`，零代码生成表单。怎么用：nodeflow-ui 的节点配置 UI 可以沿用 `df-*` 约定（属性名 → data 键），用容器级 `input` 事件委托实现双向绑定，模板渲染入口保持纯字符串注入，方便服务端生成或从注册表取模板。
- **事件驱动**：学到极简事件总线（`on/removeListener/dispatch` + 事件名常量表），所有操作（创建/删除/选中/连线/模块/导入导出）都发事件。怎么用：nodeflow-ui 把「操作 → 事件」做成唯一对外接口，业务逻辑（如自动执行、持久化、撤销栈）全部挂事件而非改库内部；事件负载用 `{output_id, input_id, output_class, input_class}` 这种扁平描述连接的四元组，简单够用。
- **序列化即运行时结构**：学到「export = 深拷贝内部对象、import = 整树替换 + 全量重建 DOM」。怎么用：nodeflow-ui 保存/加载直接序列化内部状态，不做 DTO 转换；`load()` 采用「全量重建」而非 diff 更新，图规模小（几十节点）时实现成本最低；若担心未来迁移，可在导出 JSON 里预留 `version` 字段（Drawflow 没做，是教训）。
- **连线 DOM 类名编码连接信息**：学到「把连接信息编码进 DOM class，事件处理时用 classList 解析，避免额外查找表」——`node_in_node-X node_out_node-Y output_N input_N`。怎么用：nodeflow-ui 若走 DOM 方案，可同样用 class 携带 `(输出节点, 输出端口, 输入节点, 输入端口)` 四元组，点选/删除连线时直接读 classList 反解，省一次数据查询。
- **多画布（Modules）**：学到模块化切换画布作为子流替代：`addModule/changeModule` 每个模块独立 `data`，切换即重建。怎么用：nodeflow-ui 早期可先做「多页面/多子图」切换式模块，再演进到真正的嵌套子图。
- **编辑器模式三态**：`edit/fixed/view` 一个开关控制可否编辑，成本极低收益高。怎么用：nodeflow-ui 内置展示（view）/锁定（fixed）/编辑（edit）三态，用于只读分享与演示。
- **代价与教训（避坑）**：无类型校验导致连错端口只能在运行时暴露；双向冗余 connections 在 removeNodeInput 等场景需要大量「重排端口号 + 更新对端」的胶水代码（源码可见其繁琐）；全量重建在几百节点时开始卡顿。nodeflow-ui 应至少在输入侧加「每输入单连接」约束，并考虑用单侧索引（如 LiteGraph 的 links 表）替代双向冗余。

## 6. node 实现思路模板（参照 Drawflow 真实 API）

以下骨架引用 Drawflow 真实 API 名称（`addNode`、`registerNode`、`df-*`、`connections`、`export/import`、事件名），并给出 nodeflow-ui 的改进点。

### ① Node 定义（addNode 数据结构）

```js
// Drawflow 风格：node 是纯 JSON，无类实例；字段与 @types/drawflow 的 DrawflowNode 一致
const node = {
  id: 1,                       // 自增数字；useuuid=true 时 getUuid() 生成字符串
  name: 'github',              // 节点类型名（addNode 第 1 参）
  data: { name: '' },          // 用户数据对象（df-* 控件读写目标）
  class: 'github',             // 附加 CSS class（可多个，空格分隔）
  html: '<div><input df-name></div>', // 节点模板 HTML（或 registerNode 的注册名）
  inputs:  {},                 // { input_1: { connections: [{node, input, points?}] } }
  outputs: {},                 // { output_1: { connections: [{node, output, points?}] } }
  pos_x: 150, pos_y: 300,      // 画布坐标（拖拽实时写回）
  // typenode: false           // Vue 组件节点标记（可选）
};

// addNode 签名（README 与 d.ts 核实）：
// addNode(name, inputs, outputs, posx, posy, className, data, html, typenode=false) => id
function addNode(name, inputs, outputs, posx, posy, className, data, html, typenode) {
  const id = this.useuuid ? this.getUuid() : this.nodeId++;
  const newNode = { id, name, data, class: className, html, typenode: false, typenode };
  newNode.inputs  = Object.fromEntries(Array.from({length: inputs},  (_, i) => [`input_${i+1}`,  { connections: [] }]));
  newNode.outputs = Object.fromEntries(Array.from({length: outputs}, (_, i) => [`output_${i+1}`, { connections: [] }]));
  newNode.pos_x = posx; newNode.pos_y = posy;
  this.drawflow.drawflow[this.module].data[id] = newNode;
  this.createNode(newNode);           // 渲染 DOM（见 ④）
  this.updateConnectionNodes('node-' + id);
  this.dispatch('nodeCreated', id);   // 事件通知（见事件表）
  return id;
}
// 改进点（nodeflow-ui）：加 node.type 语义类型；端口对象化并带 type 字段做类型校验；
// data 收敛为 properties 数组（含 label/type/默认值），UI 按 schema 生成表单，替代裸 df-* 字符串约定。
```

### ② 端口 / Handle（inputs/outputs 定义）

```js
// Drawflow：端口是 inputs/outputs 里的序号键，无独立类型
// 键名规则：input_<N> / output_<N>（N 从 1 起）；运行时增删：
addNodeInput(id)      // data[id].inputs["input_"+(numInputs+1)] = { connections: [] }，并补 DOM
addNodeOutput(id)
removeNodeInput(id, input_class)    // 例：removeNodeInput(5, 'input_2')；自动清理对端连接并重排其余端口序号
removeNodeOutput(id, output_class)

// nodeflow-ui 建议的增强端口结构（在 Drawflow 序号键基础上加类型）：
const port = {
  key: 'input_1',          // 稳定键（Drawflow 用序号，删除会重排——改为 uuid 键可避免）
  name: '文本',            // 显示名
  type: 'string',          // 类型 → 连接校验 + 颜色语义（Drawflow 完全没有，是最大短板）
  multiple: false,         // 输入默认单连；输出允许多连（Drawflow 两者都允许多连，输入多连易混乱）
  dataType: 'text',        // UI 控件类型（text/number/select/...），驱动属性面板生成
};
// 校验规则（Drawflow 无，需自建）：type 兼容表 + 禁止自连 + 禁止跨模块
```

### ③ 数据流（手动取值）

```js
// Drawflow 无执行引擎——数据流是使用者的责任，参考做法：
function getNodeInput(nodeId, inputKey = 'input_1') {
  const node = graph.drawflow[module].data[nodeId];
  const conns = node.inputs[inputKey].connections;
  if (!conns.length) return undefined;
  const { node: srcId, input: srcPort } = conns[0];   // 注意：这里的 input 字段指向源端口的输出键
  const src = graph.drawflow[module].data[srcId];
  return computeNode(src);                            // 递归/拓扑序求值上游
}

// 执行流程（nodeflow-ui 建议）：拓扑排序（Kahn 算法，检测环）→ 按序调用
// node.compute(inputs) => outputs；类型不匹配时抛错并高亮端口。
// Drawflow 事件可作执行触发钩子：on('connectionCreated', () => scheduleRun())
```

### ④ 渲染（自定义模板渲染入口）

```js
// Drawflow 的 DOM 结构（源码 + CSS 核实）：
// container(.parent-drawflow)
//   └─ div.drawflow                       ← precanvas，transform: translate(x,y) scale(zoom)
//        └─ div#node-<id>.drawflow-node   ← position:absolute; left/top 由 pos_x/pos_y 换算
//             ├─ div.drawflow_content_node  ← html 模板注入点（innerHTML）
//             ├─ div.inputs > div.input.input_<N>   ← 输出圆点（可拖起连）
//             └─ div.outputs > div.output.output_<N> ← 输入圆点（落线目标）
//        └─ svg > g.connection.node_in_node-<id>.node_out_node-<id>.<out>.<in>
//             ├─ path.main-path           ← 贝塞尔曲线（stroke-width: line_path）
//             └─ circle.point             ← reroute 拐点（可选）

// 渲染入口（对应 Drawflow 内部 createNode / addNodeImport，中段源码未直接读取，按 DOM 结构与 load() 推断）：
function createNode(node, precanvas) {
  const el = document.createElement('div');
  el.id = 'node-' + node.id;
  el.className = 'drawflow-node ' + node.class;
  el.style.left = node.pos_x + 'px'; el.style.top = node.pos_y + 'px';
  el.innerHTML = `
    <div class="drawflow_content_node">${resolveTemplate(node)}</div>
    <div class="inputs">${renderPorts(node.inputs, 'input')}</div>
    <div class="outputs">${renderPorts(node.outputs, 'output')}</div>`;
  precanvas.appendChild(el);
  bindDataAttrs(el, node.data);   // 扫描 df-* 属性建立双向绑定（容器 input 事件委托）
}
function resolveTemplate(node) {
  // 优先 this.noderegister[node.html]（registerNode 注册的模板），否则把 html 当字符串直接注入
  return this.noderegister[node.html] || node.html;
}
// 改进点：模板渲染改为「渲染函数/组件」而非字符串（支持 Vue/React 或 lit），
// 但保留 Drawflow 的 df-* 数据绑定约定作为轻量默认。
```

### ⑤ 交互（连线起连 / 校验）

```js
// 连线生命周期（源码 click/position/dragEnd 已核实）：
// mousedown on .output → connection=true; dispatch('connectionStart', {output_id, output_class})
//                      → drawConnection(e) 创建临时 SVG 线跟随鼠标
// mousemove            → updateConnection(鼠标坐标) 更新临时线
// mouseup              → 目标 ele.classList[0] === 'input'（或 force_first_input 命中节点本体）
//                      → createConnection() 双向写 connections + 画正式线
//                      → dispatch('connectionCreated', {output_id, input_id, output_class, input_class})
// 目标不是 input       → 取消：dispatch('connectionCancel', true)
// 断线：选中 main-path → Del / 删除钮 → removeConnection()（splice 双向数组 + 移除 DOM）

// 校验要点（Drawflow 缺失、nodeflow-ui 必须补）：
function canConnect(srcNodeId, srcPort, dstNodeId, dstPort) {
  if (srcNodeId === dstNodeId) return false;              // 禁止自连
  if (getModule(srcNodeId) !== getModule(dstNodeId)) return false; // 禁止跨模块
  if (typeMismatch(srcNode.outputs[srcPort].type, dstNode.inputs[dstPort].type)) return false; // 类型检查
  if (dstNode.inputs[dstPort].connections.length >= 1 && !dstPort.multiple) return false; // 单连约束
  return true;   // 通过后写双向 connections：{node: dstId, output: dstPortKey} / {node: srcId, input: srcPortKey}
}
// 拖拽节点时同步写回 pos_x/pos_y 并 updateConnectionNodes(id) 重画所有相关连线。
```

### ⑥ 序列化（export / import JSON）

```js
// Drawflow 真实实现（源码核实）：保存格式 = 运行时内存格式，无版本号、无 DTO 转换
export() {
  const dataExport = JSON.parse(JSON.stringify(this.drawflow));  // 深拷贝防引用污染
  this.dispatch('export', dataExport);
  return dataExport;   // { drawflow: { 模块名: { data: { id: node } } } }
}
import(data, notifi = true) {
  this.clear();                                  // 重置为 {drawflow:{Home:{data:{}}}}
  this.drawflow = JSON.parse(JSON.stringify(data));
  this.load();                                   // 逐节点 addNodeImport 重建 DOM → updateConnectionNodes 画线
  if (notifi) this.dispatch('import', 'import');
}

// nodeflow-ui 建议的升级版格式（兼容 Drawflow 结构 + 版本化 + 类型）：
{
  "version": 1,                       // Drawflow 没有版本字段（迁移教训）
  "drawflow": { "Home": { "data": {
    "node-1": {
      "id": "node-1", "name": "concat",
      "data": { "sep": "," },
      "class": "fn", "html": "concat",
      "inputs":  { "in-1": { "connections": [{ "node": "node-2", "input": "out-1" }] } },
      "outputs": { "out-1": { "connections": [] } },
      "pos_x": 120, "pos_y": 80,
      "meta": { "type": "string", "group": "文本处理" }   // 类型/分组元信息（新增）
    } } } }
}
// 加载流程：校验 version → 逐节点按注册表（noderegister）恢复模板 → 重建 connections 索引 → 渲染。
// 节点注册表映射（Drawflow：noderegister[name] = html/组件；nodeflow-ui 建议 name → {render, ports, compute}）。
```

## 信息来源

- https://github.com/jerosoler/Drawflow （仓库页：README 全文、Features、安装/运行/API/事件/Export 示例、star 6.1k/fork 882/231 commits、MIT license）
- https://github.com/jerosoler/Drawflow/blob/master/src/drawflow.js （核心源码，首尾段已读：构造器、start/事件委托、click/position/dragEnd、端口增删、节点/连线删除、模块、序列化、事件总线；中段 48KB 未读取）
- https://cdn.jsdelivr.net/gh/jerosoler/Drawflow@master/src/drawflow.js （jsDelivr 镜像，同上）
- https://sourcegraph.com/github.com/jerosoler/Drawflow/-/raw/src/drawflow.js （Sourcegraph raw 镜像，同上）
- https://raw.githubusercontent.com/jerosoler/Drawflow/master/src/drawflow.css （默认样式：节点/端口/连线/删除钮全部类名）
- https://raw.githubusercontent.com/jerosoler/Drawflow/master/package.json （MIT、零依赖、main 指向 dist）
- https://registry.npmjs.org/drawflow/latest （npm 最新 0.0.60，2024-09-03 发布）
- https://github.com/jerosoler/Drawflow/commits/master.atom （最后提交 2024-09-03，维护状态）
- https://raw.githubusercontent.com/DefinitelyTyped/DefinitelyTyped/master/types/drawflow/index.d.ts （@types/drawflow：完整方法签名、DrawflowNode/DrawflowConnection/事件类型定义）
- https://raw.githubusercontent.com/jerosoler/Drawflow/master/docs/drawflow-element.js （LitElement 示例：addNode/addConnection 真实调用）
- https://raw.githubusercontent.com/jerosoler/Drawflow/master/docs/index.html （LIVE DEMO 页面，JS 驱动仅提取到标题与菜单）
- https://jerosoler.github.io/Drawflow/ （Live Demo，抓取时 EOF，待核实）
- https://docs.drawflow.js.org/ （官方文档站，多次尝试 TLS 握手失败/超时，不可达，待核实）
