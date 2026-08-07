# ComfyUI 前端深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 调研对象：前端仓库 Comfy-Org/ComfyUI_frontend（main 分支，当前版本 v1.50.1）+ 后端仓库 Comfy-Org/ComfyUI（master）。
> 所有信息均来自 GitHub README、仓库源码（raw.githubusercontent.com 直读）与官方 schema，核实时间：2026-08。
> **重要更正**：任务简报中"前端技术栈为 React"已过时——前端已于 2025 年从 React 全面迁移到 **Vue 3**（见 §1 技术栈）；图形引擎 **LiteGraph.js** 仍为核心（fork 后内嵌为 `@ComfyOrg/litegraph`，git subtree 方式维护）。

---

# 1. 项目概览

**一句话定位**：ComfyUI 是 AI 内容创作（文生图/视频/3D/音频）的节点式工作流编辑器的官方前端，用户通过拖拽连线构建"生成管线"并提交给 Python 后端异步执行，前端负责图编辑、节点库、队列管理与结果预览。

**技术栈**（核实于 main 分支 package.json v1.50.1 + src/scripts/README.md）：
- **UI 框架：Vue 3 + TypeScript**（pinia、vue-router、vue-i18n、PrimeVue 组件库、@tanstack/vue-virtual、vee-validate/zod）；**React 已被完全移除**
- **图形引擎：LiteGraph.js 定制 fork**（`@ComfyOrg/litegraph`，以 git subtree 嵌入 `src/lib/litegraph/`，引擎本身零运行时依赖、Canvas2D 渲染、TS 化重写）；`import { LGraph, LGraphNode, LiteGraph } from '@/lib/litegraph'`
- **双渲染架构**：`LiteGraph.vueNodesMode` 开关——开启后节点主体由 Vue DOM 组件渲染（布局走 layoutStore + ResizeObserver），LiteGraph 仍负责连线、slot 与画布背景的 Canvas 渲染（LiteGraphGlobal.ts 注释已核实）
- **新旧分层**：`src/scripts/` 是旧 JS 前端迁移来的 legacy TS（app.ts/api.ts/widgets.ts），README 明确"新功能优先用 Vue3 系统"；新系统在 `src/core`、`src/renderer`、`src/workbench`、`src/stores`（Pinia store：executionStore/nodeDefStore/widgetStore/subgraphStore 等）
- 构建：Vite + pnpm workspace（monorepo，含 apps/desktop-ui、packages/）；测试 vitest + playwright

**许可与社区**（核实时间 2026-08）：
- License：前端 **GPL-3.0**（package.json `license: "GPL-3.0-only"` + GitHub 页面标注），后端也是 **GPL-3.0**（GitHub 页面标注）——对 nodeflow-ui 意味着可参考学习、不可直接复制代码（除非项目同样开源为 GPL）
- GitHub：后端 **124k stars** / 14.7k forks / 5,708 commits；前端 **1.9k stars** / 649 forks / 8,838 commits
- 维护状态：非常活跃；后端每周发版，前端按"2 周开发 + 2 周冻结 + 发布"节奏迭代，每日 nightly 构建（`--front-end-version Comfy-Org/ComfyUI_frontend@latest` 切换）；前端每 2+ 周合入后端主仓库
- 社区：Discord（comfy.org/discord）+ Matrix；生态庞大（ComfyUI-Manager 自定义节点管理器、Comfy Registry 节点注册表）

**URL 清单**：
- 前端仓库：https://github.com/Comfy-Org/ComfyUI_frontend
- 后端仓库：https://github.com/comfyanonymous/ComfyUI（现跳转 Comfy-Org/ComfyUI）
- 官方文档：https://docs.comfy.org/ ｜ 官网：https://www.comfy.org/
- 引擎 fork：https://github.com/Comfy-Org/litegraph.js ｜ 原始 litegraph.js：https://github.com/jagenjo/litegraph.js
- 旧版 React 前端（已停更）：https://github.com/Comfy-Org/ComfyUI_legacy_frontend

---

# 2. 节点流设计风格

## 2.1 节点外观（Canvas2D 绘制 / Vue DOM 模式）

- **经典模式节点是 Canvas 画的矩形**：默认尺寸约 140px 宽（`NODE_WIDTH=140`），圆角矩形（`ROUND_RADIUS=8`，`NODE_DEFAULT_SHAPE=ROUND`）；标题栏高 `NODE_TITLE_HEIGHT=30`，深色底（`NODE_DEFAULT_BGCOLOR='#353535'`），标题文字居中；节点可自由 resize（右下角拖拽）
- **标题栏交互**：双击标题直接编辑（v1.2.38）；标题右侧有一排 `title_buttons`（折叠/固定/静音/绕过等小按钮，`LGraphButton` 类）；选中态标题变白（`NODE_SELECTED_TITLE_COLOR='#FFF'`）+ 白色描边（`NODE_BOX_OUTLINE_COLOR`）
- **widget 输入区**：标题栏下方垂直排列的输入控件（combo 下拉、number/string 文本框等），每行高 `NODE_WIDGET_HEIGHT=20`，深色输入框（`WIDGET_BGCOLOR='#222'`、描边 `#666`）；布局由 `_arrangeWidgets()` 计算（固定高 widget + 可伸缩 DOM widget 通过 `distributeSpace` 分配剩余空间），节点会随 widget 数量自动长高（`setSize`）；widget 文本溢出会截断（v1.1.8）
- **折叠形态**：`flags.collapsed` 置位后节点只渲染标题（标题截断 20 字符），宽度缩为 `NODE_COLLAPSED_WIDTH=80`；`drawCollapsedSlots()` 只在折叠体左右各画**第一个已连接的**输入/输出槽位（避免折叠后连线位置错乱）
- **mode 状态着色**：`renderingBoxColor`/`renderingBgColor` 按 `node.mode`（LGraphEventMode）取色——**BYPASS 模式节点渲染为品红色**（`NODE_DEFAULT_BYPASS_COLOR='#FF00FF'`，这是 ComfyUI 绕过节点变紫红的来源）；错误节点红色描边（`NODE_ERROR_COLOUR='#E00'`、`slot.hasErrors`）
- **角标（badge）**：`node.badges`（`LGraphBadge`，默认 TopLeft），用于显示"已禁用""模型缺失"等标记；`progress` 属性驱动节点底部绿色进度条（`drawProgressBar`，`fillRect(0,0,width*progress,6)`）

## 2.2 端口（slot）

- **slot 是小圆点**：圆形/圆角方形（`RenderShape` 枚举含 BOX/ROUND/CIRCLE/CARD/ARROW/GRID，slot 与节点共用），尺寸 `NODE_SLOT_HEIGHT=20`，默认节点左侧 inputs、右侧 outputs，左右居中排列
- **类型色**：slot 有 `color_on`/`color_off` 两态颜色（`INodeSlot` 接口），绘制时经 `DefaultConnectionColors.getConnectedColor(type)` / `getDisconnectedColor(type)` 按**数据类型**解析颜色——已连接实心显示类型色、未连接显示暗色（连通/未连通双态；具体各类型色值表在 app.ts 定制层，本次未逐行核实，标注「待核实」）
- **可选输入端口是"甜甜圈"**：optional 输入在未连接时显示为环形 donut（v1.2.62 特性，README 核实），提示"可连可不连"
- **动态端口**：`onGetInputs`/`onGetOutputs` 回调可返回动态槽位；运行时用 `addInput(name, type)`/`addOutput` 增删；`Reroute` 节点是无类型的万能中转（type 为 `*`，见 `Reroute.ts` 与 schema 的 `reroutes`/`floatingLinks`）
- **widget 转输入（重要交互）**：把连线拖到节点 widget 上，若类型匹配会自动把 widget 转为 input slot（v1.3.4；`convertWidgetToInput`，扩展 `src/extensions/core/widgetInputs.ts`）；widget 型 slot（`IWidgetInputSlot`，带 `widget.name` 引用）平时隐藏，鼠标悬停对应 widget 或拖线经过时才显示
- **拖线时的高亮/淡化**：拖拽连线时，不兼容的 slot 透明度降到 0.4（`drawSlots` 中 `ctx.globalAlpha = isValid ? editorAlpha : 0.4 * editorAlpha`），兼容的目标 slot 悬停高亮；吸附开启（`LiteGraph.snaps_for_comfy=true`）且命中时节点描边高亮（`snap_highlights_node`）
- **类型兼容规则**：`LiteGraph.isValidConnection(a, b)`——`*`/空串通配；大小写不敏感；支持逗号分隔多类型（如 `"STRING,INT"`）的排列组合校验（LiteGraphGlobal.ts 已核实）

## 2.3 连线样式

- **贝塞尔曲线**：默认 Spline 贝塞尔渲染（`LINK_RENDER_MODES=['Straight','Linear','Spline']`），`LGraphCanvas` 用 Path2D 缓存每段路径（`LinkSegment.path`），命中检测与渲染复用同一路径
- **类型色连线**：连线颜色与端口同源（`DefaultConnectionColors`），拖动中的预览线为绿色系（`CONNECTING_LINK_COLOR='#AFA'`）；事件连线（触发型）用不同色（`EVENT_LINK_COLOR`）
- **Reroute 分段**：连线上可插入 Reroute 节点（小圆点）把一条线拆成多段，每段是独立 `LinkSegment`，可单独拖动；序列化时记录 `reroutes` + `floatingLinks`（含 `parentId` 链）
- **连线交互**：shift+拖动可批量移动多条连线（v1.2.7）；从一条线拖出可派生新线（v1.3.1）；`Ctrl+Alt+Click` 断开槽位全部连线；连线默认在节点上层/下层可配置（`config.links_ontop`）；隐藏连线按钮（v1.3.6 toggle link visibility）
- **执行中动画**：执行状态渲染（节点高亮/进度条）已核实；连线上"流动"动画本次未逐行核实，标注「待核实」

## 2.4 画布交互

- **缩放/平移**：滚轮缩放、拖拽平移（`canvasNavigationMode: standard/legacy/custom`，standard 下左键框选、空格/中键平移）；`DragAndScale` 类管理 scale/offset；视口随 workflow 保存（`saveViewportWithGraph`，存于 `extra.ds`）
- **框选/多选**：拖拽矩形框选、Ctrl/Shift+点击加选、shift+拖动多节点；选中集 `canvas.selected_nodes`
- **右键菜单**：`ContextMenu` 组件，画布级/节点级菜单项均可由扩展注入（`getCanvasMenuItems`/`getNodeMenuItems` 扩展钩子，`collectCanvasMenuItems` 汇总）；菜单支持多级 submenu
- **节点搜索/添加**：双击画布空白打开节点搜索 palette（fuzzy search，v1.1.0；shift+回车在目标位置释放节点）；引擎侧 `slot_types_default_in/out` 支持"按槽位类型推荐默认节点"；中键点击槽位直接创建默认节点（`middle_click_slot_add_default_node`）
- **拖放创建**：从侧边栏节点库拖节点到画布（v1.2.4 node library sidebar）；从文件管理器拖入图片/音频/视频自动创建 Load 节点（`handleFileList` → `pasteImageNode` 等）
- **快捷键**（后端 README 快捷键表，已核实）：`Ctrl+Enter` 入队执行、`Ctrl+Shift+Enter` 插队执行、`Ctrl+Alt+Enter` 取消、`Alt+C` 折叠/展开、`Ctrl+M` 静音、`Ctrl+B` 绕过（连线直连）、`Ctrl+G` 分组、`Ctrl+S/O` 保存/加载、`Ctrl+A` 全选、`Ctrl+C/V`（+Shift 保留外部输出连线）复制粘贴、`Space` 平移、`P` 固定、`Q/H` 队列/历史面板、`F` 菜单、`.` 适配视图、双击搜索、`Ctrl+Alt+LMB` 断开槽位

---

# 3. 相关方向设计

| 方向 | ComfyUI 现状 | 说明（已核实） |
|---|---|---|
| 子流程（Subgraph） | **第一公民** | v1 workflow 格式内建 `definitions.subgraphs[]`（可嵌套）；`LGraph.convertToSubgraph(nodes)` 把选中节点打包为子图节点；子图有专属 `SubgraphInputNode`/`SubgraphOutputNode`（常量 `SUBGRAPH_INPUT_ID`/`SUBGRAPH_OUTPUT_ID`）；**widget 提升（promote）**：子图内部节点的 widget 可暴露为子图节点的输入槽（`promotedInputWidget`、`resolveConcretePromotedWidget`），combo 选项随宿主实时同步；子图可在节点库复用（`/global_subgraphs` API 拉取共享子图定义）；前端 `subgraphStore`/`subgraphService` 管理进入/退出子图编辑 |
| convert-to-group（旧分组节点） | **已废弃，迁移为 subgraph** | 旧版"Group node"（把一组节点打包成自定义节点类型，存于 `extra.groupNodes`）已不再支持：加载旧 workflow 时 `GroupNodeConfig.registerFromWorkflow` 合成临时类型 → `GroupNodeHandler.convertToNodes()` 解包 → `graph.convertToSubgraph()` 重打包（src/extensions/core/groupNode.ts 全部逻辑已核实）。**教训：子图方案取代"代码生成节点类型"方案** |
| 分组（LGraphGroup） | 支持 | `LGraphGroup`：title、bounding `[x,y,w,h]`、color、font_size、locked；`Ctrl+G` 快速分组选中节点（v1.2.39）、双击标题改名（v1.2.44）、嵌套分组（v1.3.32）、组选中高亮（v1.3.24）；纯视觉容器，不影响执行拓扑 |
| 节点折叠 | 支持 | `flags.collapsed` + `Alt+C` 快捷键；折叠只显示标题与首条已连接槽位（见 §2.1）；对执行无影响（执行按图拓扑） |
| 运行状态 | **完整闭环** | 见 §4.4：前端 `executionStore`（executingNodeId/executingNodeProgress）驱动节点高亮与绿色进度条；`executionErrorStore` 记录错误（节点红框 + 错误面板）；执行结果经 WebSocket `executed` 消息分发到节点输出（`nodeOutputStore`、预览图 `nodePreviewImages`）；队列/历史有专门侧边栏 tab（v1.2.0） |
| MiniMap | 引擎内置 | LiteGraph 引擎自带 minimap 渲染（LGraphCanvas 内），前端未作重点定制；具体实现本次未逐行核实，标注「待核实」 |
| 侧边栏 | 支持（tab 系统） | 左侧竖排 tab：Node Library（v1.2.4）、Queue/History（v1.2.0）、搜索等；扩展可 `app.extensionManager.registerSidebarTab({id, icon, title, type:'custom', render})` 注册自定义 tab（README 开发者 API 已核实） |
| 节点库面板 | 支持 | 节点库侧边栏：分类树 + 搜索过滤 + 拖放创建（v1.2.4）；另有节点搜索 palette（双击画布，fuzzy match + 节点预览）；引擎提供 `getNodeTypesCategories`/`getNodeTypesInCategory` 分类 API、`LiteGraph.registered_node_types` 注册表 |

**结论**：ComfyUI 是"自研画布内核（LiteGraph fork）+ 应用层 Vue 重写"路线——子图、折叠、执行状态、节点库全部是一等公民；分组是纯视觉层；旧 group-node 模式已让位于子图。

---

# 4. 数据模型与核心架构

## 4.1 图模型（LiteGraph 引擎，src/lib/litegraph/src/）

- **LGraph**（图）：`nodes[]`、`links: Map<LinkId, LLink>`、`reroutes: Map<RerouteId, Reroute>`、`floatingLinks: Map<LinkId, LLink>`（reroute 产生的浮动线段）、`groups[]`（LGraphGroup）；`serialize()/configure()` 双向转换；`convertToSubgraph(nodes)`、`computeExecutionOrder()`（拓扑排序算 `node.order`）
- **LGraphNode**（节点）核心字段（LGraphNode.ts 已核实）：`id`、`type`、`title`、`pos:[x,y]`、`size:[w,h]`、`inputs: INodeInputSlot[]`、`outputs: INodeOutputSlot[]`、`properties`（业务属性字典）、`properties_info`、`flags: INodeFlags`（collapsed/pinned/allow_interaction/skip_repeated_outputs/keepAllLinksOnBypass/ghost）、`widgets: IBaseWidget[]`、`mode: LGraphEventMode`（ALWAYS/BYPASS/NEVER/ON_TRIGGER…）、`order`、`color/bgcolor/boxcolor`、`progress`、`badges`、`title_buttons`、`_collapsed_width`
- **槽位**：`INodeInputSlot { name, localized_name?, label?, type, link: LinkId|null, widget?, widgetId?, alwaysVisible? }`；`INodeOutputSlot { name, type, links: LinkId[]|null, slot_index? }`；公共字段 `color_on/color_off`（类型色）、`shape`、`locked`、`removable`（interfaces.ts 已核实）
- **widget**：`IBaseWidget { type, name, value, options, callback, draw?, y, computedHeight, linkedWidgets?, serialize?, hidden?, disabled? }`；创建用 `node.addWidget(type, name, value, callback, options)`（引擎 API，类型如 'combo'/'string'/'number'/'toggle'）；**应用层注册表 `ComfyWidgets`**（widgets.ts 已核实）把节点定义输入规格映射到 Vue 组件 widget：`INT/FLOAT/BOOLEAN/STRING/MARKDOWN/COMBO/IMAGEUPLOAD/COLOR/TEXTAREA/CURVE/RANGE/GALLERIA/PAINTER/CHART/VIDEO_EDIT/...`，构造器签名 `(node, inputName, inputData, app, widgetName) => { widget, minWidth, minHeight }`；widget 与 input 槽互转：`convertWidgetToInput()`、`getSlotFromWidget()/getWidgetFromSlot()`；"seed 随机化"控件 `control_after_generate`（combo：fixed/increment/decrement/randomize）是 widget 间联动的范例（addValueControlWidgets，`beforeQueued/afterQueued` 回调）
- **节点定义**：后端 `/object_info` 下发 `ComfyNodeDef`（`{ input: { required, optional }, output: [...], output_name, output_is_list, name, category, ... }`），前端 `app.registerNodeDef(type, def)` 注册；`LiteGraph.registered_node_types[type]` 是类型注册表

## 4.2 序列化格式（src/platform/workflow/validation/schemas/workflowSchema.ts，已核实）

- **UI format（workflow JSON，版本 0.4 与 1 双轨，`version` 字段区分）**：
  - 顶层：`{ id?, version, last_node_id, last_link_id, nodes[], links[], groups[], config?, extra?, models?, definitions? }`（v1 还含 `state{lastGroupId,lastNodeId,lastLinkId,lastRerouteId}`、`reroutes[]`）
  - 节点：`{ id, type, pos:[x,y], size:[w,h], flags, order, mode, inputs[], outputs[], properties, widgets_values[], color?, bgcolor? }`——inputs/outputs 槽内带 `name/type/link(s)/slot_index`；`widgets_values` 按 widget 顺序存值
  - 连线：v0.4 为数组 `[linkId, origin_node_id, origin_slot, target_node_id, target_slot, type]`；v1 为对象 `{ id, origin_id, origin_slot, target_id, target_slot, type, parentId? }`（`parentId` 指所属 reroute）；`floatingLinks[]` 存 reroute 浮动段
  - `groups[]`：`{ id?, title, bounding:[x,y,w,h], color?, font_size?, locked? }`
  - `extra`：`{ ds:{scale, offset}（视口）, linkExtensions, reroutes[], workflowRendererVersion: 'LG'|'Vue'|'Vue-corrected', ... }`
  - **子图（v1）**：`definitions.subgraphs[]`，每个定义含 `{ id(uuid), name, description, inputNode, outputNode, inputs[], outputs[], widgets[]（暴露的 widget）, definitions{...}（嵌套） }`；图内子图实例的 `type` 是子图定义的 uuid
- **API format（prompt JSON，执行用）**：`Record<nodeId, { inputs: Record<输入名, 值 | [nodeId, slotIndex]>, class_type: string, _meta: { title } }>`——widget 值直接内联，连线用二元组引用（`zComfyApiWorkflow` 已核实）；前端 `graphToPrompt()` 做 UI→API 转换，`loadApiJson()` 做反向导入（app.ts 已核实）
- **加载管线**：`validateComfyWorkflow`（zod 校验）→ `app.loadGraphData`（beforeConfigureGraph 扩展钩子 → graph.configure）→ `afterConfigureGraph`；PNG/WebP 拖入时从 `extra_pnginfo.workflow` 还原工作流（pnginfo.ts）

## 4.3 关键源码文件路径（前端仓库，已核实存在）

- 引擎（fork）：`src/lib/litegraph/src/`：`LGraph.ts`、`LGraphNode.ts`、`LGraphCanvas.ts`、`LLink.ts`、`LGraphGroup.ts`、`LGraphBadge.ts`、`LGraphButton.ts`、`Reroute.ts`、`ContextMenu.ts`、`DragAndScale.ts`、`draw.ts`、`measure.ts`、`LiteGraphGlobal.ts`（全局常量/注册表）、`interfaces.ts`（槽位/链接类型）、`subgraph/`（SubgraphInputNode/SubgraphOutputNode/SubgraphSlot）、`widgets/`、`node/`（NodeInputSlot/NodeOutputSlot）、`types/`、`constants.ts`（SUBGRAPH_INPUT_ID 等）
- 应用层：`src/scripts/app.ts`（ComfyApp：rootGraph/canvas/registerExtension/registerNodeDef/queuePrompt/loadGraphData）、`src/scripts/api.ts`（ComfyApi：WebSocket 客户端 + REST）、`src/scripts/widgets.ts`（ComfyWidgets 注册表）、`src/scripts/domWidget.ts`（DOM widget 桥）、`src/extensions/core/groupNode.ts`（旧 group node 迁移）、`src/extensions/core/widgetInputs.ts`（widget→input）、`src/extensions/core/rerouteNode.ts`、`src/extensions/core/noteNode.ts`、`src/extensions/core/previewAny.ts`（任意类型预览）、`src/platform/workflow/validation/schemas/workflowSchema.ts`（JSON schema）、`src/stores/executionStore.ts`、`src/core/graph/subgraph/`（promotedInputWidget 等）、`src/renderer/core/canvas/`（slotCalculations 等 Vue 画布层）
- 后端：`execution.py`、`comfy_execution/`（执行图/缓存/部分执行）、`nodes.py`（内置节点）、`api_server/`（REST/WS）、`server.py`、`latent_preview.py`（潜空间预览）

## 4.4 执行引擎（后端 Python 图执行 + 前端 queue 交互）

- **前端入队**：`api.queuePrompt()` → `POST /prompt`，请求体 `{ client_id, prompt: ComfyApiWorkflow, partial_execution_targets?, extra_data: { extra_pnginfo: { workflow: ComfyWorkflowJSON }, preview_method } }`（api.ts 已核实）——**UI format 随请求附带**，后端与第三方可还原编辑态
- **WebSocket 事件流**（api.ts `BackendApiCalls` 已核实）：`execution_start / executing / executed / execution_cached / execution_error / execution_interrupted / progress / status / logs / b_preview`（二进制预览）/ `b_preview_with_metadata` / `progress_text / progress_state`；前端 `ComfyApi extends EventTarget` 派发同名 CustomEvent，执行状态经 store 驱动 UI
- **后端执行**：Python 拓扑排序（`LGraph.computeExecutionOrder` 前端侧也有一份对照逻辑），按 `node.order` 执行；**缓存与部分重执行**（README Notes 已核实）：只执行"输出被需要且输入齐全"的部分图；图未变化则跳过（第二次提交同一图不重跑）；改动局部只重跑该分支——前端通过 `partial_execution_targets`（冒号分隔的嵌套子图路径，如 `"123:456:789"`）支持部分执行
- **节点级反馈**：`executing` 消息 → 当前节点高亮 + `node.progress` 绿色进度条（`drawProgressBar`）；`executed` → 输出数据/预览图写回（`nodeOutputStore`、`nodePreviewImages`）；`execution_error` → `executionErrorStore`（节点红框、错误面板、`PromptExecutionError` 解析 node_errors 明细）；`execution_cached` → 标记"缓存命中"跳过
- **队列管理**：`GET /queue`、`/history`、`POST /interrupt`、`/queue`（delete/clear）、`/jobs/cancel`；前端 Queue/History 侧边栏（Q/H 快捷键切换）

---

# 5. 可以学习复用之处

| 维度 | 学到了什么（已核实） | 怎么用（nodeflow-ui） |
|---|---|---|
| 节点渲染与样式 | Canvas2D 画节点极省内存、几百节点流畅（引擎自述 "Optimized to support hundreds of nodes"）；当前新方向是 **Vue DOM 渲染节点 + Canvas 渲染连线** 的混合模式（`vueNodesMode`），DOM 是尺寸真相源（layoutStore + ResizeObserver），引擎只做连线/槽位/背景 | 先用 DOM 组件渲染节点（易定制、易做复杂 widget），连线层用 SVG/Canvas；节点布局（widget 纵向排布、节点随内容自动长高 `_arrangeWidgets` + `freeWidgetSpace` 空间分配）值得照搬 |
| 端口与连线 | 类型色双态（`color_on/color_off` + `DefaultConnectionColors` 按类型解析）；可选端口 donut 环；拖线时无效槽半透明 0.4、命中吸附高亮；widget↔槽位互转（拖线到 widget 自动转输入）；通配符 `*` + 逗号多类型 + 大小写不敏感的 `isValidConnection` | 端口类型系统做成注册表（类型→颜色/形状），连通/未连通双态；拖线校验做"可用目标高亮 + 不可用淡化"；支持 widget 参数与端口互相转换（灵活但实现成本高，可作为 v2 特性） |
| 画布交互 | 空格平移/框选/右键菜单扩展点/双击搜索添加节点/拖放创建/`alt_drag_do_clone_nodes` 克隆/`snaps_for_comfy` 连线吸附 | 快捷键体系照 README 快捷键表设计（执行/折叠/绕过/分组/复制粘贴）；搜索 palette（fuzzy）是"添加节点"的最佳入口；菜单用可扩展的菜单项协议 |
| 图模型与序列化 | **双格式**：UI format（完整编辑态：pos/size/flags/groups/视口/子图定义，zod 校验、version 字段演进 0.4→1）与 API format（纯执行语义，连线=二元组）；`extra_pnginfo` 把 UI format 嵌入输出文件实现"文件即工作流"；links 数组/对象双格式兼容 + `parentId` 支持 reroute 分段 | 一进一出两个格式：`graphToPrompt()`/`loadApiJson()` 模式直接复用；schema 用 zod 定义并带版本号，向后兼容旧文件；导出时把 UI 状态嵌进产物元数据（PNG 等） |
| 性能优化 | Canvas 引擎：每帧先算 `renderArea/boundingRect` 做可见性裁剪（不可见节点不画）、`setDirtyCanvas` 按需重绘、低质量渲染降级（`lowQuality` 跳过高精度绘制）、文本测量缓存（`cachedMeasureText`）、Path2D 缓存连线路径（命中检测复用） | DOM 模式也要做可见性裁剪（虚拟化：只渲染视口内节点，`@tanstack/vue-virtual` 已是依赖）；脏标记重绘而不是全量刷新；文本宽度测量缓存 |
| 扩展机制 | `app.registerExtension({ name, nodeCreated, beforeConfigureGraph, afterConfigureGraph, addCustomNodeDefs, getNodeMenuItems, getCanvasMenuItems, ... })` 生命周期钩子体系；`app.registerNodeDef(type, def)` 动态注册节点；分类/搜索由 `LiteGraph.registered_node_types` + category 支撑 | 插件系统用"图生命周期钩子"（加载前/后、节点创建、菜单注入）而不是硬编码开关；节点定义与渲染分离（def → 实例化） |
| 状态与执行反馈 | 执行状态集中在 Pinia store（executionStore/executionErrorStore）；WebSocket 事件流驱动 UI（executing 高亮、progress 进度条、executed 输出回填、error 红框+面板）；绕过/静音是**节点属性**而非删除连线（`LGraphEventMode.BYPASS` + `connectInputToOutput` 重连） | 执行引擎与 UI 解耦：事件总线（WebSocket/自研）→ store → 渲染；节点状态机（idle/running/success/error/cached）做成渲染层可订阅的派生状态；bypass 用"重连"而非改图结构 |

---

# 6. node 实现思路模板

以下骨架以 ComfyUI 前端真实 API 命名为准（LGraphNode、addWidget、addInput、connect、LiteGraph.registerNodeType、flags、LGraphEventMode、progress、widgets_values 等），供 nodeflow-ui 设计 node 系统时对照。用 TypeScript 签名级描述。

```ts
// ============ ① Node 定义：类型注册 + widget schema ============

/** 节点定义（对应后端下发的 ComfyNodeDef 结构） */
interface NodeDef {
  input: {
    required: Record<string, InputSpec>   // InputSpec: [type, config?]，如 ['INT', {min:0,max:100,default:20}] 或 ['COMBO', {options:['a','b']}]
    optional?: Record<string, InputSpec>
  }
  output: string[]                        // 输出类型数组
  output_name: string[]
  output_is_list: boolean[]
  category: string
  name: string
  display_name?: string
}

/** widget 构造器注册表（对应 ComfyWidgets） */
type WidgetConstructor = (
  node: LGraphNode,
  inputName: string,
  inputData: InputSpec,
  app: unknown,
  widgetName?: string
) => { widget: IBaseWidget; minWidth?: number; minHeight?: number }

// 注册一个节点类型（对应 app.registerNodeDef + LiteGraph.registered_node_types）
function registerNodeType(type: string, def: NodeDef, ctor?: typeof LGraphNode): void
// 引擎侧注册类（对应 LiteGraph.registerNodeType(type, BaseClass)）
LiteGraph.registerNodeType('basic/sum', MyAddNode)

// 输入规格→widget 的映射（对应 widgets.ts 的 ComfyWidgets 表）
const widgetRegistry: Record<string, WidgetConstructor> = {
  INT: (node, name, spec) => ({ widget: node.addWidget('number', name, spec[1]?.default ?? 0, cb, { min: spec[1]?.min, max: spec[1]?.max }) }),
  COMBO: (node, name, spec) => ({ widget: node.addWidget('combo', name, spec[1]?.default, cb, { values: spec[1]?.options ?? [] }) }),
  STRING: /* ... */, FLOAT: /* ... */, BOOLEAN: /* ... */, IMAGEUPLOAD: /* ... */
}

// ============ ② 端口 / Handle（slots） ============

class LGraphNode {
  inputs: INodeInputSlot[]   // { name, type, link: number|null, widget?, color_on?, color_off? }
  outputs: INodeOutputSlot[] // { name, type, links: number[]|null, slot_index? }

  // 静态添加（引擎 API，已核实）
  addInput(name: string, type: string, opts?: { color_on?; color_off?; widget? }): number
  addOutput(name: string, type: string, opts?): number
  // 动态增删（动态端口）
  onGetInputs?(): Array<[string, string]> | null   // 运行时声明可选输入
  onGetOutputs?(): Array<[string, string]> | null
  removeInput(slot: number): void
  removeOutput(slot: number): void

  // 类型校验（引擎全局函数，已核实：通配符/多类型/大小写不敏感）
  static isValidConnection(typeA: ISlotType, typeB: ISlotType): boolean
  // 连线（返回 link 或 null）
  connect(targetOutputSlot: number, targetNode: LGraphNode, targetInputSlot: number): LLink | null
  // 连接变化回调（可校验/拦截）
  onConnectionsChange?(type: 'input'|'output', slot: number, connected: boolean, linkInfo, inputInfo): void
  onConnectInput?(slot: number, originNode: LGraphNode, originSlot: number): boolean
}

// ============ ③ 数据流（执行上下文传递、类型检查） ============

// 执行期 API（引擎约定，后端执行时对等实现）
class LGraphNode {
  onExecute?(): void                              // 节点执行入口
  getInputData(slot: number): unknown             // 取输入（未连接返回 undefined）
  setOutputData(slot: number, data: unknown): void // 写输出
  // 输入数据变化订阅（对应后端 executed 消息回填）
  onInputDataChanged?(slot: number, data: unknown): void
  // 类型检查在 connect 时由 LiteGraph.isValidConnection 统一执行；
  // widget 值通过 node.widgets_values 序列化，连线值通过 link 解析
}

// 数据流运行时（对应前端 graphToPrompt + 后端拓扑执行）：
// 1. 拓扑排序（LGraph.computeExecutionOrder → node.order）
// 2. 遍历 nodes：有未满足输入的节点跳过；执行 onExecute
// 3. setOutputData 写入 outputs[slot]._data，下游 getInputData 读取
// 4. 部分执行：只跑 order 变化的分支（partial_execution_targets）

// ============ ④ 渲染（节点组件、widget 渲染、选中/折叠态） ============

class LGraphNode {
  flags: INodeFlags          // { collapsed, pinned, allow_interaction, skip_repeated_outputs, keepAllLinksOnBypass, ghost }
  mode: LGraphEventMode      // ALWAYS | BYPASS | NEVER | ON_TRIGGER —— BYPASS 渲染为品红（NODE_DEFAULT_BYPASS_COLOR）
  progress?: number          // 0~1，驱动绿色进度条（drawProgressBar）
  selected?: boolean
  color?/bgcolor?/boxcolor?: string   // 节点主题色（renderingColor/renderingBgColor getter 合成）

  // 渲染钩子（Canvas 模式）：
  onDrawForeground?(ctx, size): void   // 节点内部自绘（进度条、预览图都挂这）
  onDrawBackground?(ctx, size): void
  // DOM/Vue 模式（vueNodesMode=true）：节点主体由 Vue 组件渲染，
  // 布局走 layoutStore + ResizeObserver，引擎只画连线/槽位/背景
  // 折叠：flags.collapsed → 只渲染标题 + drawCollapsedSlots（首条已连接槽位）
}

// widget 渲染：
interface IBaseWidget {
  type: string        // 'combo' | 'string' | 'number' | 'toggle' | 自定义
  name: string
  value: unknown
  options?: Record<string, unknown>   // combo 的 values 等
  callback?(value: unknown): void
  draw?(ctx, node, width, y, height, lowQuality): void  // 自绘 widget
  y?: number; computedHeight?: number
  serialize?: boolean  // false 则不写入 widgets_values
  beforeQueued?/afterQueued?(ctx): void  // 入队前后钩子（如 seed 随机化）
}

// ============ ⑤ 交互（拖拽创建、连线起连/吸附/校验） ============

// 拖拽创建（对应侧边栏拖放 + createNode）：
function createNode(canvas: LGraphCanvas, type: string): Promise<LGraphNode | null>
//   canvas.clientPosToCanvasPos(clientPos) 换算坐标 → LiteGraph.createNode(type, title, {pos})
//   → graph.add(node)

// 连线起连/吸附/校验（引擎交互层约定）：
// 1. 从 output slot 按下 → canvas.connecting 状态，记录 ConnectingLink { node, slot, pos }
// 2. 移动中：候选 slot 经 slot.isValidTarget(fromSlot)（内部走 isValidConnection）判定
//    有效 → 高亮 + 吸附（LiteGraph.snaps_for_comfy）；无效 → alpha 0.4
// 3. 释放：命中有效 input slot → node.connect(...)（自动断旧线/多出线策略）
//    空白处释放 → 打开节点搜索（release_link_on_empty_shows_menu）
// 4. 拖到 widget 上 → convertWidgetToInput(widget) 把 widget 转槽位再连线

// 右键菜单扩展点：
type MenuItem = { content: string; callback?(...); submenu?: MenuItem[]; disabled?: boolean }
getNodeMenuItems?(node: LGraphNode): MenuItem[]          // 扩展注入
getCanvasMenuItems?(canvas: LGraphCanvas): MenuItem[]

// ============ ⑥ 序列化（workflow JSON、type→构造器映射） ============

// 图 → UI format（对应 LGraph.serialize + workflowSchema）：
interface SerializedWorkflow {
  id?: string; version: 0.4 | 1
  last_node_id: number; last_link_id: number
  nodes: Array<{
    id: number|string; type: string
    pos: [number, number]; size: [number, number]
    flags: INodeFlags; order: number; mode: number
    inputs: Array<{ name: string; type: string; link: number|null }>
    outputs: Array<{ name: string; type: string; links: number[]|null }>
    properties: Record<string, unknown>
    widgets_values?: unknown[]      // 按 widget 顺序
    color?: string; bgcolor?: string
  }>
  links: Array<[linkId, originId, originSlot, targetId, targetSlot, type]>  // v0.4 数组
  groups?: Array<{ id?: number; title: string; bounding: [number,number,number,number]; color?; font_size?; locked? }>
  extra?: { ds?: { scale: number; offset: [number,number] }; reroutes?: unknown[]; ... }
  definitions?: { subgraphs: SubgraphDefinition[] }   // v1 子图定义
}

// UI format → API format（对应 graphToPrompt）：
type ApiWorkflow = Record<string, {
  inputs: Record<string, unknown | [number, number]>   // 值 或 [节点id, 槽位]
  class_type: string
  _meta?: { title?: string }
}>

// 加载（type→构造器映射，对应 app.loadGraphData）：
// 1. zod 校验（validateComfyWorkflow，按 version 选 schema）
// 2. 对每个 node：ctor = LiteGraph.registered_node_types[node.type]
//    缺失 → missingNodeTypes 列表（扩展可提示安装/替换）
// 3. node = new ctor() → graph.add → 依序填 widgets_values（按 widget 名/序）
// 4. 依 links 数组重建连线：graph.getNodeById(origin_id).connect(origin_slot, targetNode, target_slot)
// 5. 恢复 flags/groups/extra.ds（视口）与 definitions.subgraphs（子图定义注册）
```

**模板要点总结**：① 定义与渲染分离（NodeDef → widgetRegistry → 实例）；② 槽位是"类型 + 颜色 + 可选 widget 引用"的数据对象而非组件；③ 数据流通过执行期 API（getInputData/setOutputData + onExecute）与序列化双通道；④ 状态（selected/collapsed/mode/progress）全部落在节点数据上供渲染层派生；⑤ 交互层做"吸附 + 类型校验 + 半透明反馈"三段式；⑥ 序列化带版本号、双格式（编辑态/执行态）、缺失类型宽容降级。

---

# 信息来源（本次调研核实过的 URL）

- https://github.com/Comfy-Org/ComfyUI_frontend （star/license/仓库结构/README 发布记录，2026-08）
- https://github.com/comfyanonymous/ComfyUI （star 124k/GPL-3.0/快捷键表/Notes 执行说明）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/package.json （Vue3 依赖、v1.50.1、GPL-3.0-only）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/scripts/app.ts （ComfyApp/queuePrompt/loadApiJson/executionStore）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/scripts/api.ts （WebSocket 消息类型/POST /prompt 请求体）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/scripts/widgets.ts （ComfyWidgets 注册表/addWidget）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/extensions/core/groupNode.ts （group node 废弃与 subgraph 迁移）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/platform/workflow/validation/schemas/workflowSchema.ts （workflow JSON v0.4/v1 + API format schema）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/lib/litegraph/src/LGraphNode.ts （LGraphNode 字段/回调/折叠/进度条）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/lib/litegraph/src/LiteGraphGlobal.ts （常量/注册表/isValidConnection/vueNodesMode）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI_frontend/main/src/lib/litegraph/src/interfaces.ts （INodeSlot/INodeFlags/DefaultConnectionColors）
- https://github.com/Comfy-Org/ComfyUI_frontend/tree/main/src/scripts、src/lib/litegraph、src/lib/litegraph/src、src/extensions/core、src/extensions、docs、docs/architecture （目录结构核实）
- https://raw.githubusercontent.com/Comfy-Org/ComfyUI/master/README.md （后端定位/发布节奏/前端接入方式）

> 标注「待核实」项：具体类型→颜色映射表（app.ts 定制层）、执行中连线流动动画、MiniMap 具体实现、后端 execution.py 内部细节——以上均未逐行核实，建议后续按需深挖。
