# Node-RED 深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 所有信息均来自官网 nodered.org/docs、GitHub 仓库 node-red/node-red 及核心源码（raw.githubusercontent.com 直读），核实时间：2026 年（main 分支版本 5.0.4；GitHub 仓库页显示 Star 23.5k / Fork 3.9k）。

---

# 1. 项目概览

**一句话定位**：Node-RED 是一个基于 Node.js 的低代码事件驱动编程工具，用「连线节点」的方式构建流（flow），官网自称 "Low-code programming for event-driven applications"。

**技术栈**：
- 运行时：Node.js（Express、mqtt、jsonata、i18next、moment、acorn、bcrypt 等，见根 package.json，已核实）；`engines.node >= 22.9`
- 前端（editor-client）：**jQuery + 原生 DOM 操作 + d3（缩放/拖拽/选择）+ Font Awesome 4.7 图标**，无 React/Vue 等框架；节点与连线均用 **SVG** 渲染（`.red-ui-flow-node` 是 `<rect>`，连线是 `<path>`）
- 编辑器画布结构：`#red-ui-workspace-chart` 容器内嵌 `<svg>`，按 layer 分层（eventLayer > grid > groupLayer > linkLayer > junctionLayer > nodeLayer，源码 view.js 注释已核实）
- 打包构建：scripts/build（uglify-js/sass）；monorepo（packages/node_modules/@node-red/*）

**许可与社区**（核实时间 2026 年）：
- License：**Apache-2.0**（README、根 package.json、所有源码头注释均标注；OpenJS Foundation 项目）
- GitHub Stars：**23.5k**、Forks 3.9k（GitHub 仓库页核实）；npm 周下载量未核实，标注「待核实」
- 维护状态：非常活跃；OpenJS Foundation 旗下，核心维护者 Nick O'Leary、Dave Conway-Jones；当前 main 分支版本 5.0.4；社区有官方论坛（discourse.nodered.org）与 Slack；节点生态位于 flows.nodered.org（节点/流程/合集三个库）

**URL 清单**：
- 官网：https://nodered.org/
- 仓库：https://github.com/node-red/node-red
- 文档：https://nodered.org/docs/
- 创建节点指南：https://nodered.org/docs/creating-nodes/
- Flow 库：https://flows.nodered.org/
- 论坛：https://discourse.nodered.org/
- npm：https://www.npmjs.com/package/node-red

---

# 2. 节点流设计风格

## 2.1 节点外观（极简圆角矩形）

- **节点是 SVG 元素**：`.red-ui-flow-node` 为 `<rect>`（stroke 1px 边框、`cursor: move`），默认尺寸 `node_width=100`、`node_height=30`（view.js 顶部常量，已核实）；极简风格靠细边框 + 背景色呈现，无复杂阴影。
- **图标 + 标签规则**（官方 appearance 文档 + inject 真实定义，均已核实）：
  - `icon`：字符串或函数（函数在节点加载/编辑后求值，this 指向节点实例；palette 中调用时 this 无实例，须返回合法值）。
  - 图标来源三种：①内置 stock icons（`alert.svg`、`arrow-in.svg`、`bridge.svg`、`db.svg`、`debug.svg`、`envelope.svg`、`feed.svg`、`file.svg`、`function.svg`、`hash.svg`、`inject.svg`、`light.svg`、`serial.svg`、`template.svg`、`white-globe.svg` 等 16 个）；②节点包自带 `icons/` 目录自定义 SVG（要求**白色透明背景、2:3 比例、最小 40x60**，图标文件名需全局唯一）；③Font Awesome 4.7（`icon: "font-awesome/fa-automobile"`）。
  - `label`：字符串或函数（惯例 `return this.name||"default"`）；`paletteLabel` 覆盖 palette 显示名；`labelStyle` 返回 CSS 类（内置 `node_label_italic`，有 name 时斜体）；`align: 'right'` 供流末端节点右对齐内容。
  - `outputLabels`/`inputLabels`：字符串或函数（函数接收端口索引），**hover 端口时**以 tooltip 显示（`.red-ui-flow-port-tooltip`，16px 端口标签，已核实样式）；不可由 msg 动态生成。
  - 颜色语义：`color` 为背景色，官方用**柔和色板**（muted palette），列出 23 个常用色如 `#3FADB5 #87A980 #A6BBCF #AAAA66 #C0C0C0 #C0DEED #C7E9C0 #D7D7A0 #D8BFD8 #DAC4B4 #DEB887 #DEBD5C #E2D96E #E6E0F8 #E7E7AE #E9967A #F3B567 #FDD0A2 #FDF0C2 #FFAAAA #FFCC66 #FFF0F0 #FFFFFF`（inject 用 `#a6bbcf`，已核实）。
  - `button`：节点边缘按钮（如 Inject/Debug 的触发按钮），`{onclick, enabled, visible, toggle}`，toggle 绑定 defaults 里的布尔属性；官方原则「编辑器不是仪表盘」，普通节点不应有按钮。
- **交互态**：选中态 `g.red-ui-flow-node-selected`（高亮描边 `.red-ui-flow-node-highlight`，stroke-width 2 选中色）；hover 直接 CSS；未部署变更标记 `.red-ui-flow-node-changed`、错误标记 `.red-ui-flow-node-error`（节点角上小图标）；未知类型 `.red-ui-flow-node-unknown`（虚线边框）；禁用节点虚线 + 半透明（`.red-ui-workspace-disabled`/`.red-ui-flow-node-disabled`，stroke-dasharray 8,3）。以上样式均已在 flow.scss 核实。

## 2.2 端口（input/output 小方块）

- **端口是 SVG 小方块（rect）不是圆点**：`.red-ui-flow-port`，`stroke` 边框 + `fill` 背景色（CSS 变量 `--red-ui-node-port-background`），`cursor: crosshair`（flow.scss 已核实）。input 端口在节点左侧、output 在右侧。
- 端口数量由节点定义 `inputs`（0 或 1）与 `outputs`（0 或多个）决定；hover 端口时高亮（`.red-ui-flow-port-hovered`，stroke/fill 变选中色）+ 显示端口标签 tooltip。
- 多输出端口垂直排列，输出索引 0..n-1；`outputLabels` 函数按索引返回标签。
- 子流程内部端口是**灰色方块节点**（`.red-ui-flow-subflow-port`，在子流程 tab 中作为可连线节点存在，见 3.1 节）。
- 连线进行中拖动线悬停端口同样高亮；端口无自定义形状概念（均为小方块）。

## 2.3 连线样式（折线）

- **SVG `<path>` 渲染，直角折线（orthogonal）风格**：主连线 `.red-ui-flow-link-line`（stroke-width 3、`pointer-events: none`）；上方叠加同路径 `.red-ui-flow-link-outline`（stroke-width 5 半透明描边）与**加宽 20px 的隐形命中路径** `.red-ui-flow-link-background`（opacity 0、stroke-width 20）——保证细线易点选（flow.scss 已核实）。
- 拖动连线中的预览线 `.red-ui-flow-drag-line`（stroke-width 3、选中色、`pointer-events: none`）；幽灵/非法连线 `.red-ui-flow-link-ghost` / `-unknown`（虚线）。
- 选中态 `g.red-ui-flow-link-selected path.red-ui-flow-link-line` 变选中色；连线可整体选中、删除。
- 连线数据结构（运行时）：`node.wires` 为二维数组 `wires[outputIndex] = [目标节点id,...]`；编辑器内 link 对象 `{source, sourcePort, target}`（nodes.js `addLink/removeLink`、`nodeLinks[id].in/out` 索引，已核实）。
- 折线路径的具体拐弯算法在 view.js 的 drawLink 中（本次抓取被截断未逐行核实，标注「待核实」；风格确认为直角折线）。

## 2.4 画布交互

- **画布规模**：固定超大 SVG 空间 8000×8000（`space_width/height`），外层 div 滚动 + d3.zoom 缩放（`scaleFactor`，支持平滑缩放动画 `zoomAnimator`、触控双指手势）。
- **拖拽节点**：mousedown 记录 `mousedown_node`/`mouse_offset`，mousemove 更新 x/y + `n.dirty=true` 触发重绘（view.js 已核实）；多选节点组成 `movingSet` 一起移动。
- **缩放平移**：d3.zoom；滚轮缩放；按住空白拖拽平移（`mouse_mode === RED.state.PANNING`，cursor grabbing）；触摸双指缩放。
- **框选（lasso）**：空白处拖出虚线矩形（`.nr-ui-view-lasso`，stroke-dasharray 10 5），选中内部节点与连线。
- **连线交互**：从 output 端口按下拖出到 input 端口（`mousedown_port_type`/`mousedown_port_index` 记录），`canvasMouseUp` 时校验合法性后 `RED.nodes.addLink`。
- **右键菜单**：`contextmenu` 事件弹 `RED.contextMenu`（workspace 级菜单）。
- **网格**：20px（`gridSize=20`），**吸附默认关闭**（`snapGrid=false`，设置里可开）；未在源码中检索到对齐参考线，标注「待核实」。
- **快捷键**：Ctrl/⌘+C/V 复制粘贴（`clipboard` 变量）、Delete 删除、双击节点打开编辑对话框、Ctrl/⌘+I 导入、Ctrl/⌘+E 导出、空格按住平移（`spacebarPressed`，源码已核实存在）；完整快捷键表见官方 keyboard 文档页（本次未抓取，标注「待核实」）。
- **删除**：删除节点级联删除相连连线（`RED.nodes.removeNode` 清理 `nodeLinks`）；删除被引用的 config 节点会提示。
- **无障碍**：主要交互均有键盘可达操作（菜单/动作系统 `RED.actions`，如 `core:create-subflow`、`core:show-import-dialog`）。

---

# 3. 相关方向设计（重点）

## 3.1 Subflow 定义复用（子流程编辑器、实例化）

- **创建**：菜单 Subflow → Create subflow（空白）或 **Selection to Subflow**（选区转子流程，要求流入选区的连线都指向同一节点——子流程实例最多 1 个输入）；子流程自动进入 palette，像普通节点一样拖入使用；**子流程不能包含自身实例（直接或间接）**。
- **子流程编辑器**：子流程在 workspace 以独立 tab 打开（可关闭隐藏）；工具栏提供：
  - 输入端口：最多 1 个（`addSubflowInput`，`subflow.in.length===1` 时禁止再加）
  - 输出端口：任意多个（`addSubflowOutput`，spinner 增减）
  - **Status 输出**：勾选后添加 status 端口，子流程内 `status` 节点把 `msg.payload`（字符串或 status 对象）转发为**子流程实例节点**的状态
  - 端口在子流程内部是灰色方块节点（`type:"subflow", direction:"in"/"out"/"status"`，源码 subflow.js 已核实），可正常连线。
- **实例化机制**：子流程实例节点 `type: "subflow:<子流程id>"`（subflow.js 中 `l.target.type == "subflow:"+activeSubflow.id` 已核实）；编辑器维护 `subflows` 表与 `RED.nodes.subflow(id)`；实例的 `inputs/outputs` 由子流程定义动态刷新（`refresh()` 更新所有实例并 `RED.editor.updateNodeProperties`）。
- **属性（env）**：子流程定义 `env` 数组（name/type/value/ui），实例通过 `node.env` 覆盖；实例编辑对话框按 env 定义渲染表单（input/select/checkbox/spinner/cred/conf-types 等类型，`buildEnvUI` 已核实）；子流程内通过环境变量读取。实例未覆盖的值不写进 JSON（`exportSubflowInstanceEnv` 只导出与默认不同的项）。
- **外观定制**：子流程编辑对话框 Appearance tab 可改 palette 分类、是否显示标签、颜色、图标、端口标签；Module Properties tab 可设 version/license/module name 用于**把子流程打包成 npm 模块**（官方 subflow-modules 文档）。
- **删除**：删除子流程会同时删除所有实例及其连线（`deleteSubflow`）。

## 3.2 配置节点（config node 共享配置）

- **定义**：与普通节点同构，两个差异：①`category: 'config'`（不出现在 palette 普通分类，显示在侧边栏 Config nodes 列表）；②编辑模板 input id 用 `node-config-input-<属性>`（config-nodes 文档 + 源码均已核实）。
- **引用**：普通节点 defaults 里 `server: {value:"", type:"remote-server"}` 声明指向 config 节点类型；编辑器自动把编辑对话框中的该 input 替换为**下拉选择（已有实例）+ 新建/编辑按钮**；运行时用 `RED.nodes.getNode(config.server)` 取回 config 节点实例（共享连接对象，如 MQTT broker）。
- **作用域**：默认全局（跨 flow 共享状态）；config 节点负责创建/关闭共享连接（`this.on('close', ...)` 断连）。
- **实例跟踪**：config 节点被哪些节点使用由编辑器 `_users` 追踪（`updateConfigNodeUsers`），删除/修改时校验引用（`identifyImportConflicts`）。
- **特殊类型**：`global-config` 节点（存 `env` 与 `modules`，Flow.js 启动时读取其 env 初始化全局环境变量，已核实）。

## 3.3 运行状态（status dot 颜色、debug 消息）

- **status API**：`this.status({fill:"red",shape:"ring",text:"disconnected"})`；status 对象三字段：`fill`（red/green/yellow/blue/grey）、`shape`（ring/dot）、`text`（<20 字符）；空对象 `{}` 清除状态。字符串/数字/布尔也可直接传（Node.js 源码 `Node.prototype.status` 自动包装，已核实）。
- **渲染**：节点下方绘制状态圆点/圆环 + 文本，颜色走 CSS 变量 `--red-ui-node-status-colors-*`；`@each red green yellow blue grey gray` 生成 `.red-ui-flow-node-status-dot-{color}` / `-ring-{color}` 类（flow.scss 已核实）；默认色值映射（view.js `status_colours`）：red `#c00`、green `#5a8`、yellow `#F9DF31`、blue `#53A3F3`、grey `#d3d3d3`。
- **开关**：菜单 View 里 Display Node Status 可整体开关（`showStatus` 变量）。
- **运行时流转**：`node.status()` → `Flow.handleStatus` → ①发 `node-status` 事件（含 id/status）给编辑器实时刷新；②组装 `{status: {…, source:{id,type,name}}}` 消息投递给本 flow 的 **status 节点**（可按 scope 过滤，含 group 距离计算），触发其他流（Node-RED 0.12+）。
- **debug 消息**：debug 节点把 msg 发给编辑器 Debug 侧边栏；`node.warn()/node.error()` 日志也会进 Debug tab；日志对象含 id/type/z/name/msg 字段（`log_helper`，已核实）。

## 3.4 MiniMap

- **无内置 MiniMap**：Node-RED 编辑器没有官方 minimap 组件（未在 editor-client 源码与文档中发现相关模块；社区有第三方插件，标注「待核实」）。定位手段是左侧 **Explorer 侧边栏**（flow/节点树）与 `RED.view.reveal(id)`（滚动定位 + 闪烁高亮动画 `node-reveal-highlight`，flow.scss 已核实）。

## 3.5 侧边栏（info/debug/节点面板）

- **节点面板（palette）**：左侧分类列表（`category` 属性决定，核心分类如 common/function/network/storage/analysis/input/output/advanced，第三方包可自定义）；每个条目 = 图标 + paletteLabel + 类型提示；hover 显示 help 第一段；**从 palette 拖节点到画布创建实例**（拖拽 ghost 节点 `.red-ui-flow-node-ghost`）；palette 可搜索、折叠分类（palette.js 源码存在，分类渲染细节本次未逐行核实，标注「待核实」）。
- **Info tab**：选中节点时显示其 HTML 定义的 help（`<script type="text/html" data-help-name="...">`），含输出属性说明（`<dl class="message-properties">`）。
- **Debug tab**：消息流实时输出（树形展开 msg 对象、时间、节点来源），可清空/过滤。
- **其他 tab**：Config nodes（配置节点管理）、Explorer（流程/节点/子流程树）、Context data（flow/global 上下文查看）、Help。
- **Palette Manager**：管理节点模块——安装（输入包名 → 内置 npm 安装）、卸载、禁用/启用单个节点组（nodeSet）、检查更新（registry 的 `enableNodeSet/disableNodeSet/setModulePendingUpdated`，已核实）。

## 3.6 节点库与 npm 安装机制

- **打包规范**（packaging 文档已核实）：package.json 必须含 `"node-red": {"version": ">=2.0.0", "nodes": {"sample": "sample/sample.js"}}`（`nodes` 映射 节点组名→js 文件，runtime 按此发现节点）；`keywords` 含 `node-red` 便于搜索；`examples/` 目录放示例 flow（`.json`，根目录）；推荐 scoped 包名（2022 年起要求 `@scope/...`）。
- **加载流程**：runtime 启动时扫描用户目录 `~/.node-red` 的 node_modules（`registry/lib/loader.js` 解析 package.json 的 node-red 字段 → `registry.addModule` 登记 module/nodeSet/type → 按需 `loader.loadNodeSet` 执行节点 js（调 `RED.nodes.registerType`）并把 HTML 定义（`getAllNodeConfigs` 拼接）发给编辑器注册类型）。依赖内置 `npm` 包（根 package.json 依赖 `npm: 11.19.0`，已核实）供 Palette Manager 执行安装/卸载。
- **本地开发**：`npm install <文件夹路径>` 在 `~/.node-red` 中符号链接本地模块，重启即加载。
- **发布**：发布到 npm 后需在 flows.nodered.org 手动提交（2020 年 4 月起不再自动收录）。

---

# 4. 数据模型与核心架构

## 4.1 节点定义（HTML 文件，编辑器侧）

```js
RED.nodes.registerType('node-type', {
  category: 'common',           // palette 分类；config 节点为 'config'
  color: "#a6bbcf",             // 背景色（柔和色板）
  defaults: {                   // 可编辑属性（进 flow JSON）
    name:   { value: "" },
    count:  { value: 1, required: true, validate: RED.validators.number() },
    server: { value: "", type: "remote-server" },  // type = 指向 config 节点类型
  },
  credentials: { username: {type:"text"}, password: {type:"password"} },
  inputs: 1,                    // 0 或 1
  outputs: 2,                   // 0 或多个（可用函数返回动态数量，如 Function 节点）
  icon: "file.svg",             // 或 "font-awesome/fa-xxx" 或函数
  label: function() { return this.name||"default"; },
  paletteLabel: "...",
  labelStyle: function() { return this.name?"node_label_italic":""; },
  inputLabels: "in",
  outputLabels: function(index) { return "out "+index; },
  align: 'right',
  button: { enabled:fn, visible:fn, toggle:"propName", onclick:fn },
  oneditprepare: fn, oneditsave: fn, oneditcancel: fn, oneditdelete: fn, oneditresize: fn,
  onpaletteadd: fn, onpaletteremove: fn,
});
```
（字段清单来自官方 node-html 文档，真实示例见 core 节点 `20-inject.html`，均已核实。）

**defaults 属性条目**：`value`（默认值）、`required`（非空校验）、`validate`（函数返回 true/false，或错误串）、`type`（config 节点指针）。编辑器按 `node-input-<属性名>`（config 节点 `node-config-input-<属性名>`）id 自动把模板 input 与属性绑定。**保留属性名**：单字符 `x y z w h g l d` 等 + `id/type/wires/inputs/outputs`（nodes.js `internalProperties` 列表，已核实）。

**HTML 文件三段式**：①`<script type="text/javascript">` 节点定义（registerType）；②`<script type="text/html" data-template-name="node-type">` 编辑对话框模板；③`<script type="text/html" data-help-name="node-type">` Info tab 帮助文本（第一个 `<p>` 用作 palette tooltip）。JS 文件（运行时）与 HTML 文件（编辑器）**同名同目录**，`registerType` 的 type 必须一致。

## 4.2 flow JSON 序列化格式

顶层为**数组**（整个 flow 配置；含 `type:"tab"` 的 flow tab 节点时即完整配置）。已核实官方示例（function 节点 example 01）：

```json
[
  {"id":"ec5a531b.68b65","type":"inject","z":"90acd374.2feda","name":"","props":[{"p":"payload"},{"p":"topic","vt":"str"}],"repeat":"","crontab":"","once":false,"onceDelay":0.1,"topic":"","payload":"World","payloadType":"str","x":150,"y":100,"wires":[["961abba6.04a028"]]},
  {"id":"961abba6.04a028","type":"function","z":"90acd374.2feda","name":"return a message","func":"...","outputs":1,"noerr":0,"initialize":"","finalize":"","x":330,"y":100,"wires":[["1b0f8c3e.1fd7e4"]]},
  {"id":"1b0f8c3e.1fd7e4","type":"debug","z":"90acd374.2feda","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","statusVal":"","statusType":"auto","x":530,"y":100,"wires":[]},
  {"id":"4e5bf6b2.b4dd58","type":"comment","z":"90acd374.2feda","name":"...","info":"...","x":170,"y":40,"wires":[]}
]
```

规则：每个节点对象 = `id`（16 位 hex）+ `type` + `z`（所属 flow tab id）+ 业务 defaults 字段 + `x/y` 坐标 + `wires`（**二维数组**，`wires[i]` = 第 i 个输出连到的目标节点 id 数组；空数组 = 无连线）。config 节点与普通节点在同一数组；子流程实例 `type:"subflow:<子流程id>"`（含 `env` 覆盖、`x/y/wires`）；tab 节点 `type:"tab"`（含 `label/disabled/locked/info/env`）。credentials **不写入 flow JSON**（单独存储、加密）。

## 4.3 运行时消息模型（msg 对象）

- `msg` 是普通 JS 对象：约定 `payload`（任意类型：string/number/boolean/Buffer/object/array/null），其他属性自由（`topic`、`req`、`headers`…）；运行时自动注入 `_msgid`（`redUtil.generateId()`，同一条消息分发给多个目标共享 `_msgid`，Node.js `send()` 已核实）。
- **发送**：`node.send(msg)` / `send([msg1, msg2])`（多输出）/ `send([[m1,m2], msg3])`（某输出多条）；input 回调里优先用注入的 `send` 参数（复用收到的 msg 对象以保留属性）；`msg===null` 不发送。
- **错误**：`done(err)` 或 `node.error(err, msg)` → `Flow.handleError` 组装 `msg.error = {message, source:{id,type,name,count}, code?, stack?}` 投递给 catch 节点（`scope` 过滤、`uncaught` 语义、10 次循环检测）。
- **完成**：`done()` → `handleComplete` 组装 `msg.complete = {source}` 投递给 complete 节点。
- **状态**：`{status, source:{id,type,name}}` 投递给 status 节点。

## 4.4 运行时节点对象与注册

```js
function SampleNode(config) {
  RED.nodes.createNode(this, config);   // 初始化基类（id/type/z/wires/事件系统）
  this.on('input', function(msg, send, done) { ... send(msg); done(); });
  this.on('close', function(removed, done) { ... });   // removed=true 表示被删除
  this.status({fill:"green", shape:"dot", text:"connected"});
  this.log/warn/error/debug/trace(...);
}
RED.nodes.registerType("sample", SampleNode, {
  credentials: {...},        // 与 HTML 定义一致
  settings: {...}            // 可选：暴露给编辑器的自定义设置
});
```

- `Node` 基类继承 `EventEmitter`，重写 `on/emit` 特化 `input`/`close` 事件（多个 input 回调、close 异步完成计数）；**发送路径优化**：无连线时 `send` 替换为 NO-OP、单线时 `this._wire` 直连（`updateWires`，已核实）。
- **注册表**（registry/lib/registry.js，已核实）：`nodeConstructors`（type→构造函数）、`nodeTypeToId`（type→nodeSet id）、`subflowModules`（子流程构造器）、`getNodeConstructor(type)`；模块加载时 `addModule` 登记 module→nodes→types，`type_already_registered` 冲突检测；图标查找 `getNodeIconPath(module, icon)`（模块 icons 目录 → 回退 node-red 内置）。
- **编辑器侧注册**：`RED.nodes.registerType`（= registry.registerNodeType）把定义存入 `nodeDefinitions[type]`，附带 `def.set`（nodeSet 引用）与 i18n `def._` 方法；palette/渲染/编辑对话框全部由该定义驱动。

## 4.5 关键源码文件路径（main 分支，已逐一核实存在）

```
packages/node_modules/@node-red/
  editor-client/src/js/
    nodes.js                    # RED.nodes：registerType/节点存储/links/importNodes/exportNodeSet
    red.js                      # RED 主命名空间（本次未抓取）
    ui/view.js                  # 画布：SVG 分层/节点渲染/连线路径/拖拽/缩放/lasso/状态渲染
    ui/subflow.js               # 子流程编辑器：in/out/status 端口、env 表单、实例刷新
    ui/palette.js               # palette 面板（本次未抓取全文）
    ui/workspaces.js            # flow tab 管理（本次未抓取）
    ui/tab-info.js / tab-debug.js  # 侧边栏（本次未抓取）
  editor-client/src/sass/flow.scss  # 节点/端口/连线/状态样式（已核实）
  runtime/lib/
    nodes/Node.js               # 节点基类：send/status/error/on('input'|'close')/updateWires
    nodes/index.js              # RED.nodes 运行时入口：createNode/registerType/getNode
    nodes/credentials.js        # 凭证存储（加密）
    flows/Flow.js               # 执行模型：activeNodes/catch/status/complete、send 事件链
    flows/Subflow.js / Group.js # 子流程运行时（Subflow 本次未抓取）
  registry/lib/
    registry.js                 # 类型注册表：registerNodeConstructor/getNodeConstructor/addModule
    loader.js                   # 扫描加载 node_modules 节点包（本次未抓取）
  nodes/core/common/20-inject.html  # 真实节点定义范例（已核实）
根：package.json（依赖与版本，已核实）
```

## 4.6 执行模型（消息流事件驱动）

- 部署时 `Flow.start()`：先建 config 节点（含循环依赖检测，100 次尝试报错）→ 普通节点 → 子流程实例（`Subflow.create(parent, global, def, instanceNode)` 展开成内部节点组，`subflowInstanceNodes` 记录）→ 收集 `catchNodes`/`statusNodes`/`completeNodeMap`；`Flow.stop()` 按 diff 停止节点（`node.close(removed)`，**close 超时 15s** 由 `nodeCloseTimeout` 控制）。
- **消息投递链**（`Flow.send` → hooks 事件链）：`onSend`（数组）→ 每个 SendEvent `preRoute`（解析目标节点）→ `preDeliver`（按需 clone，**默认 `setImmediate` 异步投递**，可配 `runtimeSyncDelivery` 同步）→ `deliverMessageToDestination` → `node.receive(msg)` → `emit('input')` → 节点回调。
- 分支/合并天然由 wires 数组驱动；消息不排队、无拓扑排序，**事件驱动 + 单消息流**；`msg` 多目标投递时默认共享同一对象（首个目标不 clone，之后 clone，`cloneMessage` 标志，已核实）。
- 错误/状态/完成三路「旁路事件」由 flow 级收集器分发（catch/status/complete 节点），支持 `scope`（指定节点数组）、group 距离过滤（Flow.js `handleError/handleStatus` 已核实）。

---

# 5. 可以学习复用之处

| 维度 | 学到了什么 | 怎么用（nodeflow-ui） |
|---|---|---|
| 节点渲染与样式 | SVG rect + 柔和色板 + 白色图标 2:3 + 简短标签；`icon/label/labelStyle/color` 全部允许「静态值或函数」动态求值 | 节点类型注册表内置同样字段；色板作为默认主题；标签函数 `this.name||type` 惯例直接采用 |
| 图标规则 | 内置 stock icons + 包内 icons/ 目录 + Font Awesome 三类来源；文件名全局唯一避免冲突 | 设计 icons 目录扫描机制 + 内置图标集 + 图标 URL 解析（module/icon 两级命名空间） |
| 端口与连线 | 端口=小方块 SVG rect、hover 高亮 + tooltip 端口标签；连线=折线 + 3px 主线 + 20px 隐形命中路径 | 端口样式与 tooltip 直接借鉴；隐形加宽点击路径是低成本高收益技巧 |
| 画布交互 | d3 缩放 + 超大固定 SVG 空间 + scroll 容器；lasso 虚线框选；拖拽用 dirty 标记增量重绘；movingSet 多选集合 | 画布用「固定大空间 + 平移缩放」；dirty 重绘模式适合 DOM 操作型实现 |
| 图模型与序列化 | 节点对象自包含：id/type/z/业务字段/x/y/wires 二维数组；纯 JSON 数组可剪贴板分享；wires 按输出索引 | flow JSON 格式可以直接对齐（含 tab 节点、subflow: 引用类型、config 节点同数组）；导出/导入/剪贴板照此设计 |
| 扩展机制 | npm 包声明式注册（package.json `node-red.nodes` 字段）+ 类型注册表 + HTML 定义下发编辑器 + palette manager 在线安装；`type→构造器` 单一映射 | 前端也要「类型注册表」：定义（UI 侧）与实现（运行侧）分离；npm 包发现协议可参考 |
| 运行状态 | `status({fill,shape,text})` 三字段 + 5 色语义 + 节点下圆点渲染 + status 事件可被流捕获 | 运行状态作为一等公民：UI 订阅状态事件更新节点徽标；状态消息本身可路由 |
| 配置节点 | 共享配置实体：category:'config'、下拉选择器、`type` 指针属性、引用计数 `_users` | 图里引入「配置节点」概念，节点属性支持「引用类型」，编辑器自动渲染选择器 |
| 子流程 | 端口即节点（in/out/status 灰色方块）+ 实例 type 引用定义 + env 属性覆盖 + 实例数动态刷新 | 子流程编辑器 = 普通编辑器 + 端口节点；实例与定义分离、属性覆盖默认值——直接照搬此模型 |

---

# 6. node 实现思路模板（Node-RED 风格）

以下骨架引用 Node-RED 真实 API 名称（`RED.nodes.registerType`、`this.on('input')`、`node.status`、`wires` 等），供 nodeflow-ui 实现参考。

## 6.1 ① Node 定义（HTML 定义 + registerType 注册）

```js
// 编辑器侧：node-definition.js（对应 Node-RED 的 .html 文件）
RED.nodes.registerType('sample', {
  category: 'common',                       // palette 分类
  color: "#a6bbcf",                         // 背景色（柔和色板）
  icon: "sample.svg",                       // 或函数 / font-awesome/fa-xxx
  inputs: 1,
  outputs: 2,
  defaults: {                               // 可编辑属性
    name:   { value: "" },
    prefix: { value: "hello" },
    count:  { value: 1, required: true, validate: RED.validators.number() },
    server: { value: "", type: "remote-server" }   // config 节点引用
  },
  credentials: { username: {type:"text"}, password: {type:"password"} },
  label: function() { return this.name || "sample"; },
  labelStyle: function() { return this.name ? "node_label_italic" : ""; },
  outputLabels: function(index) { return "out" + index; },
  oneditprepare: function() { /* 打开编辑框前：初始化 UI */ },
  oneditsave: function() { /* 点 OK：从表单收集复杂值 */ },
  oneditcancel: function() {},
});
// 编辑对话框模板（input id 与 defaults 自动绑定）：
//   <div class="form-row"><label for="node-input-name">Name</label>
//     <input type="text" id="node-input-name"></div>
// 帮助文本：<script type="text/html" data-help-name="sample">…</script>
```

```js
// 运行侧：node.js（与 HTML 定义同目录同名，registerType 的 type 必须一致）
module.exports = function(RED) {
  function SampleNode(config) {
    RED.nodes.createNode(this, config);     // 基类：id/type/z/wires/事件
    this.prefix = config.prefix;
    var node = this;
    this.on('input', function(msg, send, done) {
      msg.payload = node.prefix + ":" + msg.payload;
      send(msg);                            // 优先用注入的 send
      done();                               // 完成回调（错误时 done(err)）
    });
  }
  RED.nodes.registerType("sample", SampleNode, {
    credentials: { username: {type:"text"}, password: {type:"password"} }
  });
};
```

## 6.2 ② 端口/Handle（inputs/outputs 定义、动态）

```js
// 静态：定义里 inputs: 0|1, outputs: N
// 动态输出数（如 Function 节点）：outputs 可放进 defaults 由用户配置
defaults: { outputs: { value: 1, validate: RED.validators.number() } },
// 渲染时按 node.outputs（实例值）或 node._def.outputs（定义值）决定端口个数：
function renderPorts(node) {
  const inputCount = node._def.inputs;       // 0 或 1
  const outputCount = (typeof node.outputs === 'number') ? node.outputs : node._def.outputs;
  // 左侧渲染 input 端口（svg rect .red-ui-flow-port），右侧垂直排列 output 端口
  // hover 端口时显示 outputLabels[index]（端口 tooltip）
}
// 运行时 wires 为二维数组，端口索引即数组下标：
//   node.wires[0] = [目标节点id, ...]   // 输出 0 的连线
// 连线校验规则：
function isValidConnection(src, srcPort, dst, dstPort) {
  return src !== dst                       // 禁止自连
    && dst._def.inputs > 0                 // 目标必须有输入
    && srcPort < (src.outputs ?? src._def.outputs)  // 源端口存在
    && !alreadyLinked(src, srcPort, dst);  // 同端口到同目标只允许一条
}
```

## 6.3 ③ 数据流（msg 对象传递、status 上报）

```js
// 消息：任意对象，约定 payload；运行时自动注入 _msgid
function receive(node, msg) {
  if (!msg._msgid) msg._msgid = generateId();
  node.emit('input', msg);                  // → 节点 this.on('input') 回调
}
// 节点发送：send 支持三种形态（Node.js send 的简化版）
function send(msg) {
  if (msg == null) return;
  if (!Array.isArray(msg)) msg = [msg];
  const events = [];
  for (let i = 0; i < node.wires.length; i++) {        // 每个输出
    const targets = node.wires[i];
    const msgs = msg[i] ? (Array.isArray(msg[i]) ? msg[i] : [msg[i]]) : [];
    for (const t of targets) for (const m of msgs) {
      if (m != null) events.push({ msg: m, source: {id, port:i}, dest: t, clone: 已克隆过 });
    }
  }
  // 先收集后投递（多目标共享同一 msg，首个不 clone，之后 clone）；
  // 默认 setImmediate 异步投递，避免深层链式递归爆栈
  events.forEach(ev => flow.deliver(ev));
}
// 状态上报：UI 订阅 node-status 事件刷新节点徽标；status 节点可捕获
node.status({ fill: "green", shape: "dot", text: "connected" });
// 错误上报：组装 msg.error = { message, source:{id,type,name,count} } → catch 节点
node.error(err, msg);
```

## 6.4 ④ 渲染（节点模板渲染入口）

```js
// Node-RED 方式：节点 DOM 由编辑器按定义统一构建（定义驱动，非模板引擎）
function createNodeSVG(node, def) {
  const g = svg.append("g").classed("red-ui-flow-node", true);
  g.append("rect")                            // 主体
    .attr("width", nodeWidth).attr("height", nodeHeight)
    .attr("fill", def.color)                  // 颜色语义：类型区分
    .attr("rx", 2);                           // 极简圆角
  // 图标：def.icon 求值 → SVG image（白底透明 2:3）或 <text class="fa-lg">
  // 标签：<text class="red-ui-flow-node-label">，文本 = def.label.call(node)
  //       align:'right' → text-anchor: end
  // 端口：左侧/右侧 <rect class="red-ui-flow-port">
  // 状态：<circle class="red-ui-flow-node-status-dot-green"> + <text class="...-status-label">
  // 选中/错误/变更/禁用 → 追加 class（node.dirty 标记触发增量重绘）
}
// 重绘策略：交互只改 node.x/y 等字段 → node.dirty = true → redraw() 只重算 dirty 节点
```

## 6.5 ⑤ 交互（连线起连/校验）

```js
// 起连：output 端口 mousedown
port.on("mousedown", (evt) => {
  if (evt.button !== 0) return;
  mouseMode = CONNECTING;
  startNode = node; startPort = portIndex;
  dragLine = svg.append("path").classed("red-ui-flow-drag-line", true);
});
// 拖拽：mousemove 更新 dragLine 路径（折线：水平出 → 垂直 → 水平入），
//       悬停目标端口时加 .red-ui-flow-port-hovered 高亮
// 落线：mouseup
canvas.on("mouseup", () => {
  if (mouseMode !== CONNECTING) return;
  if (targetPort && isValidConnection(startNode, startPort, targetNode, targetPort)) {
    RED.nodes.addLink({ source: startNode, sourcePort: startPort, target: targetNode });
    startNode.wires[startPort].push(targetNode.id);   // 同步图模型
  }
  mouseMode = DEFAULT;
});
// 删除连线：点击连线（20px 隐形命中路径）选中 → Delete → removeLink + wires 清理
// 拖拽节点：mousedown 记录 offset → mousemove 改 x/y → dirty → 重绘
// 框选：空白 mousedown 起 lasso 虚线矩形 → mouseup 收集包围的节点/连线
```

## 6.6 ⑥ 序列化（flow JSON、type→构造器映射）

```js
// 导出：图模型 → 纯 JSON 数组（Node-RED 格式）
function exportFlow() {
  return nodes.map(n => ({
    id: n.id, type: n.type, z: n.z,
    ...pick(n, Object.keys(n._def.defaults)),   // 业务字段平铺
    x: n.x, y: n.y,
    wires: n.wires                              // 二维数组：输出索引 → [目标 id]
  }));
}
// 导入：数组 → 实例化（type→构造器映射是关键）
const constructors = {};                    // type → 定义（含 defaults/渲染/逻辑）
function importFlow(json, workspaceId) {
  const nodeMap = {};
  for (const n of json) {
    const def = constructors[n.type];       // 未知类型 → 渲染为 "unknown" 虚线占位节点
    const node = createNodeInstance(n, def); // 填 defaults 默认值、校验 required/validate
    nodeMap[n.id] = node;
  }
  for (const n of json) {                   // 第二遍建连线（wires 引用的 id 已全部存在）
    (n.wires || []).forEach((targets, port) =>
      targets.forEach(tid => addLink(nodeMap[n.id], port, nodeMap[tid])));
  }
  return nodeMap;
}
// 特殊类型映射：
//   "tab"            → flow tab（含 label/disabled/env）
//   "subflow:<id>"   → 子流程实例（def 来自子流程定义；inputs/outputs 动态刷新）
//   category==='config' → config 节点（不进 palette，进配置侧边栏；被 defaults.type 引用）
// 剪贴板：Ctrl+C/V 导出/导入选中节点子集（Node-RED 用 createExportableNodeSet
//   自动附带被引用的 config 节点，可照做）
```

---

# 信息来源（全部已核实）

**官方文档（nodered.org/docs）**：
- https://nodered.org/docs/creating-nodes/ （创建节点总览）
- https://nodered.org/docs/creating-nodes/node-html （HTML 定义：registerType/定义字段/编辑模板/帮助）
- https://nodered.org/docs/creating-nodes/node-js （JS 文件：构造器/input/send/close/status/log）
- https://nodered.org/docs/creating-nodes/properties （defaults 字段/校验/保留属性）
- https://nodered.org/docs/creating-nodes/credentials （credentials 定义与访问）
- https://nodered.org/docs/creating-nodes/appearance （icon/颜色色板/label/端口标签/button）
- https://nodered.org/docs/creating-nodes/status （status 对象：fill/shape/text）
- https://nodered.org/docs/creating-nodes/config-nodes （config 节点定义与引用）
- https://nodered.org/docs/creating-nodes/packaging （npm 打包：package.json node-red 字段）
- https://nodered.org/docs/user-guide/editor/workspace/subflows （子流程：创建/编辑/端口/属性/env）
- https://nodered.org/docs/user-guide/editor/workspace/import-export （导入导出 JSON）

**GitHub 仓库与源码（raw.githubusercontent.com / github.com，main 分支）**：
- https://github.com/node-red/node-red （README：Apache-2.0、OpenJS、Star 23.5k/Fork 3.9k）
- https://raw.githubusercontent.com/node-red/node-red/main/package.json （版本 5.0.4、依赖清单、engines node>=22.9、内置 npm 11.19.0）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/editor-client/package.json （@node-red/editor-client 5.0.4）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/editor-client/src/js/nodes.js （RED.nodes：registerType/节点与连线存储/importNodes/保留属性）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/editor-client/src/js/ui/view.js （画布分层/交互/状态颜色映射/缩放/选区）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/editor-client/src/js/ui/subflow.js （子流程端口增删/实例刷新/env 表单）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/editor-client/src/sass/flow.scss （节点/端口/连线/状态/禁用/选中样式）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/runtime/lib/nodes/Node.js （节点基类：send/status/error/on('input'|'close')/updateWires）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/runtime/lib/flows/Flow.js （执行模型：start/stop/send 事件链/handleStatus/handleError/handleComplete）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/registry/lib/registry.js （类型注册表/模块登记/图标查找）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/nodes/core/common/20-inject.html （真实节点定义范例：category/color/defaults/icon/label/button）
- https://raw.githubusercontent.com/node-red/node-red/main/packages/node_modules/@node-red/nodes/examples/function/function/01%20-%20Send%20message%20to%20output%20port.json （真实 flow JSON 格式）
- https://github.com/node-red/node-red/tree/main/packages/node_modules/@node-red/runtime/lib/nodes 及 .../runtime/lib、.../nodes/examples/function/function （目录结构核实，确认 registry 为独立包、示例文件命名）

**未核实/待核实项**：npm 周下载量、palette.js 分类渲染细节、view.js 折线路径具体算法、编辑器完整快捷键表、MiniMap（Node-RED 无内置 minimap 的结论基于文档与源码检索未见，建议以「无内置」为准）、flows.nodered.org 节点总数。
