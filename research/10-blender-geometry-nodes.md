# Blender Geometry Nodes 调研

> 核实时间：2026-08（手册 `en/latest` 指向 Blender 5.2 LTS Manual，最后更新 2026-08-05；源码取自 `github.com/blender/blender` 的 `main` 分支，commit 8297ddc6/51efbf15，2026-08-06 索引）。注意：5.2 手册节点文档全面重组，旧 4.x 路径（`modeling/geometry_nodes/fields/`、`editors/node_editor/interface.html` 等）大多 404，实际内容位于 `interface/controls/nodes/` 与 `modeling/geometry_nodes/` 单页，文中均已标注实际 URL。

## 1. 项目概览

- **一句话定位**：Blender 内置的**程序化建模节点系统**——以节点图描述几何处理流程，经 Geometry Nodes Modifier 挂接到物体上，在 Geometry Node Editor 中编辑节点组，实时驱动视口中的网格/曲线/点云/体积/实例数据。
- **技术栈**：原生 C++（C++17）桌面应用，非 web 项目；节点编辑器 UI 用 Blender 自研 immediate-mode UI 库（`UI_*`/`BLI_*`）；连线用 OpenGL GPU 批处理绘制（shader `GPU_SHADER_2D_NODELINK`）；数据模型基于 DNA 序列化系统（`makesdna`），执行层基于自研 `LazyFunction` 图求值框架。
- **许可与社区**：GPL-2.0-or-later，Blender Foundation 维护；Blender 是最活跃的开源 DCC 之一，Geometry Nodes 自 2.92（2021）起成为核心功能并持续扩展（Simulation、Baking、Tools context、Gizmos 等）。
- **URL 清单**：
  - 手册：https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html 、https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/fields.html 、https://docs.blender.org/manual/en/latest/interface/controls/nodes/groups.html 、https://docs.blender.org/manual/en/latest/interface/controls/nodes/editing.html 、https://docs.blender.org/manual/en/latest/interface/controls/nodes/parts.html 、https://docs.blender.org/manual/en/latest/interface/controls/nodes/arranging.html 、https://docs.blender.org/manual/en/latest/interface/controls/nodes/node_editors.html 、https://docs.blender.org/manual/en/latest/editors/geometry_node.html
  - 源码：https://github.com/blender/blender （`source/blender/editors/space_node/`、`source/blender/nodes/`、`source/blender/makesdna/DNA_node_types.h`、`source/blender/blenkernel/BKE_node.hh`）

## 2. 节点流设计风格

### 2.1 节点外观

- 节点为**圆角矩形**：标题栏（图标 + 节点名 + 可选自定义 Label）+ 下方 socket 行；高度随 socket 数量自适应，**宽度默认 140px（`bNodeType::default_width`），可拖右边缘在 100–700 间调整**（`minwidth`/`maxwidth`，`NODE_RESIZE_MARGIN = 0.20 * widget_unit` 为边缘命中区；Group 节点最小 60）。
- 标题栏左侧有**折叠三角形**（collapse toggle）：点击或按 **H** 折叠为只剩标题栏；5.2 起 **H 同时执行"折叠 + 隐藏未用 socket"**（= Ctrl-H + Collapse）。
- **Group（节点组）节点标题栏为绿色**（特殊主题色），与普通节点区分；节点可设自定义背景色（Sidebar → Node → Color，可预设、Copy to Selected）。
- 选中态：节点外框高亮（主题色 `TH_EDGE_SELECT`）；**Mute 节点整体淡化**，链接以红色穿过表示被旁路。
- 小尺寸节点：Reroute（圆点）、Frame（背景容器，可命名着色）等布局节点。

### 2.2 端口（Socket）样式

- socket 是节点左右两侧的**彩色小圆点**（半径 `NODE_SOCKSIZE = 0.25 * widget_unit`），输入在左、输出在右；点击 socket 标签可选中该 socket。
- **类型色系统**（核心参考）：颜色按 socket 类型枚举索引查 `std_node_socket_colors[][4]` 静态表（`drawnode.cc`），经 `draw_color`/`draw_color_simple` 回调输出，RGB 值（Blender main 分支，4.0 后）：
  | 类型 | RGB | 视觉 |
  | --- | --- | --- |
  | SOCK_FLOAT | (0.63, 0.63, 0.63) | 浅灰 |
  | SOCK_VECTOR | (0.39, 0.39, 0.78) | 蓝紫 |
  | SOCK_RGBA | (0.78, 0.78, 0.16) | 黄 |
  | SOCK_BOOLEAN | (0.80, 0.65, 0.84) | 淡紫 |
  | SOCK_INT | (0.35, 0.55, 0.36) | 绿灰 |
  | SOCK_STRING | (0.44, 0.70, 1.00) | 蓝 |
  | SOCK_GEOMETRY | (0.00, 0.84, 0.64) | 海绿 |
  | SOCK_COLLECTION | (0.96, 0.96, 0.96) | 白 |
  | SOCK_OBJECT | (0.93, 0.62, 0.36) | 橙 |
  | SOCK_MATERIAL | (0.92, 0.46, 0.51) | 粉红 |
  | SOCK_TEXTURE | (0.62, 0.31, 0.64) | 紫 |
  | SOCK_IMAGE | (0.39, 0.22, 0.39) | 深紫 |
  | SOCK_ROTATION | (0.65, 0.39, 0.78) | 紫 |
  | SOCK_MATRIX | (0.72, 0.20, 0.52) | 洋红 |
  | SOCK_MENU | (0.40, 0.40, 0.40) | 深灰 |
  | SOCK_INT_VECTOR | (0.36, 0.47, 0.61) | 蓝灰 |
  | SOCK_SHADER | (0.39, 0.78, 0.39) | 亮绿 |
  - 旧版（2.79/2.93）部分颜色不同（如 INT 曾为深绿、STRING 曾为白），4.0 起定型为上表。
- **字段与端口共行（shape 概念）**：5.2 的 socket 有 `eNodeSocketDisplayShape`：CIRCLE（Dynamic 通用）、DIAMOND（Field）、SQUARE（Single）、LINE（List）、VOLUME_GRID 等；**字段输入/输出画成菱形（diamond），单值画成竖长矩形**，同一位行内既接受字段也接受单值（单值隐式广播为字段）。
- **未使用端口隐藏**：`SOCK_HIDDEN` flag（用户隐藏）；快捷键 **Ctrl-H**（`NODE_OT_hide_socket_toggle`）折叠所有未连接的输入/输出；动态声明节点（geometry nodes）新建 socket 时 `hide_new_sockets` 直接置 `SOCK_HIDDEN`，声明刷新时保留用户隐藏状态。
- 多输入 socket（如 Group Input 的扩展槽）呈**药丸形（pill shape）**；不可用 socket（`SOCK_UNAVAIL`）灰显、其连线跳过绘制。

### 2.3 连线样式

- **贝塞尔曲线**（`node_link_bezier_points`，`NODE_LINK_RESOL = 12` 段采样），水平切线控制柄；reroute 之间画箭头。
- **按 socket 类型着色**（Overlays → Wire Colors，默认开）：连线颜色取自所连 socket 的类型色（`node_socket_color_get`）。
- **字段连线为虚线**：`node_draw.cc` 的 `nodelink_get_draw_config` 中 `dash_factor = field_link ? 0.75f : 1.0f`、`dash_length = 10px`，判定函数 `node_link_is_field_link`（仅 Geometry 树 + socket 支持字段 + `may_be_field()`）。
- **无效连线画实心红线**（`TH_REDALERT`，`!NODE_LINK_VALID`）；muted 连线亦红色；选中连线加亮；拖线过程中预览连线随鼠标。
- 连线端点绘制圆形标记（半径约 0.45–0.65 × NODE_SOCKSIZE），颜色取 socket 色或主题色（`node_draw_link_end_markers`）。

### 2.4 画布交互

- **拖拽移动**：LMB 拖节点；**平移** MMB；**缩放** Ctrl-MMB / 滚轮（以鼠标为中心）。
- **框选/多选**：Toolbar 提供 Select（点选/拖选）、**Select Box（框选）**、Select Circle、Select Lasso；Shift 加选；可框选连线；`NumpadPeriod` 帧到选中、`Home` 帧到全部。
- **吸附**：Snapping 对齐背景网格（header 开关；变换时按 Ctrl 临时启用）。
- **Auto-offset**：把带输入输出 socket 的节点拖到已有连线上时，自动把左右节点推开腾位（默认开，Preferences 可关；移动时按 T 切换推开方向；Auto-offset Margin 调间距）。
- **添加节点**：Shift-A 打开 Add 菜单（支持打字过滤搜索）；**从 socket 拖到空白处**弹出"兼容节点搜索菜单"（列出可连该 socket 的节点及其 socket，`link_drag_search.cc`）；拖节点到现有连线可智能插入（自动匹配首个同类型 socket）。
- **连线操作**：从 socket 拖出（输出可多连，输入一般单连；Alt 拖换线、Ctrl 拖重排多输出）；Ctrl-RMB 划线 Cut Links、Ctrl-Alt-RMB 划线 Mute Links；J 批量 Make Links、Shift-J Make and Replace；Alt-LMB 拖动 Detach Links。
- **快捷键体系**：H 折叠、Ctrl-H 隐藏未用 socket、M Mute、Shift-D 复制、Ctrl-X/C/V 剪切复制粘贴（可跨实例）、X 删除、Ctrl-Delete 断线重连删除、Ctrl-G 成组、Tab 进出组、P Separate、Shift-S 换类型重连。

## 3. 相关方向设计

### 3.1 Node Group 接口（重点参考）

- **成组**：`Node → Make Group` / Ctrl-G：自动生成 Group Input/Output 节点代表外部连接；单节点分组保留原接口与名字，多节点分组用通用名 "NodeGroup.001"…；`Insert Into Group` 把选中节点移入活动组节点；`Ungroup`（Ctrl-Alt-G）解散；`Separate`（P，Copy/Move）。
- **Group Input / Group Output 节点**：树内可放多个（就近取输入避免长连线）；Group Input 提供组输入 socket，**不影响输出的输入值变灰**；Group Output 只有连到它的 socket 才成为组输出；组内可放多个 Group Output；`Join Group Inputs`（Ctrl-J）合并多个 Group Input。
- **接口面板**：`Sidebar → Group → Group Sockets`（通用编辑器为 `Sidebar → Group`，面板名 `bNodeTreeInterface`）：增删/重排/重命名接口项；点击节点上的 socket 标签会**同步选中接口列表项**；Special 菜单支持 Duplicate Item、Make Panel Toggle、Unlink Panel Toggle。
- **Socket 属性**：Type、Subtype（仅影响显示与输入，不改数据类型）、Dimensions（Vector 2/3/4 分量）、Default、Min/Max（只约束 UI 不 clamp 数据）、Expanded、**Default Input**（Default Value/Index/Normal/Position/Self Object 等，需开 Hide Value）、Hide Value、Hide in Modifier（组内可用但不暴露给修饰器）、Description（tooltip）、Attribute Domain / Default Attribute（GN 输出）。
- **Panels（面板）**：可把 socket 收进面板分组；**面板总是显示在节点接口底部**，可拖拽嵌套；Panel Toggle 给面板标题加布尔复选框；`Closed by Default` 控制默认折叠态；折叠后节点外观更紧凑。
- **递归组禁止**（防无限递归）；以 `.` 开头的组名从菜单隐藏（仅搜索可访问）；group 节点宽度可设默认（`Set Default Node Width`）。

### 3.2 层级导航（嵌套 group 进出）

- **Tab 进入组、Tab / Ctrl-Tab 返回父级**（`NODE_OT_group_edit` / `group_enter_exit`）。
- **Context Path**：编辑器左上角 breadcrumbs 显示当前层级位置（`SpaceNodeOverlay.show_context_path`）；header 的 **Parent Node Tree** 按钮向上跳一层。
- **Pinned**：固定当前节点树，切换物体/修饰器也不变（聚焦编辑某组）。
- 编辑器 header 还有 Node Tree Sub-Type 切换（Modifier / Tool context）与节点组 data-block 选择器。

### 3.3 节点折叠

- H = Collapse（`NODE_OT_hide_toggle` 对应 `NODE_COLLAPSED` flag）：**折叠为只剩标题栏**；标题左侧三角形同样可点。
- Ctrl-H = 仅隐藏未用 socket（`SOCK_HIDDEN`，`NODE_OT_hide_socket_toggle`）；`node_has_hidden_sockets`/`node_set_hidden_sockets` 工具函数，socket 命中判定用 `NODE_SOCKSIZE + 4` 扩展区。
- 组接口层面：面板 `Closed by Default`、`SOCK_PANEL_COLLAPSED` flag（socket 级面板折叠态存于 `bNode::panel_states_array`）。

### 3.4 运行状态（实时求值 / lazy evaluation / 错误）

- **实时求值**：Geometry Nodes 经 modifier 挂载后每次 depsgraph 更新即重算，视口实时反馈；求值前 `preprocess_geometry_node_tree_for_evaluation()` 预处理，`bNodeTreeRuntime` 缓存懒函数图。
- **Lazy evaluation（按需求值）**：官方手册原话 "Fields are evaluated lazily"——字段只有被实际需要时才求值；同一 field 节点树被多处使用时**每个 data flow 节点各自重新求值**（非缓存共享），需固定数值用 Capture Attribute 缓存。实现上基于 `LazyFunction` 框架（`source/blender/functions/intern/lazy_function.cc` + `nodes/intern/geometry_nodes_lazy_function.cc`）。
- **错误与警告**：无效连线绘制为红色并记入 `bNodeTreeRuntime::link_errors`（`NodeLinkError{tooltip}`，绘制期有效）；muted 连线红色；节点级消息通过 **Propagation** 设置（All Messages / Errors and Warnings / Errors / None）控制向父组/修饰器传播。
- **Timings overlay**：在节点上显示最近一次执行耗时（合成与几何节点可用），用于定位慢节点；Geometry Nodes 有求值 stack limit（Preferences 可调）。

### 3.5 MiniMap

- **无**：Blender 节点编辑器**没有缩略图/MiniMap**。定位层级靠 Context Path breadcrumbs、Frame All（Home）、Pan/Zoom；大规模图主要靠布局习惯与组嵌套管理。→ 对 nodeflow-ui 是差异化机会点。

### 3.6 侧边栏

- Geometry Node Editor 的 Sidebar 有 4 个 tab：**Node**（Name/Label/Color/Mute/Propagation/Show Options + 节点类型属性 + Custom Properties）、**Tool**（活动工具设置）、**View**（Annotations）、**Group**（当前节点组 inputs/outputs 接口编辑）。
- Overlays 开关：Wire Colors、Reroute Auto Labels、Context Path、Annotations、Previews、Timings、Render Region、Passepartout Alpha。

### 3.7 节点库（Add 菜单与资产）

- **Add 菜单**（Shift-A）：按大类组织（Input/Output/Geometry/Curve/Mesh/Point/Instances/Simulation/Group/…），支持打字过滤搜索。
- **Asset Library 集成**：几何节点组资产放进 Asset Catalogs 后，**顶层 `Geometry Nodes` catalog 里的资产直接出现在 Add 菜单**（不再嵌套子菜单）；从 socket 拖到空白处打开"兼容节点搜索菜单"列出可连接的资产节点（`link_drag_search.cc`）。

## 4. 数据模型与核心架构

### 4.1 节点树数据结构（`source/blender/makesdna/DNA_node_types.h`）

- `bNodeTree`：`type`（`eNodeTreeType`，`NTREE_GEOMETRY = 3`）、`idname`、`flag`、双向链表 `nodes` / `links`、**`tree_interface`（bNodeTreeInterface，组接口项缓存）**、`runtime`（含 lazy function graph 缓存）、`nested_node_refs`。
- `bNode`：`identifier`（稳定 ID）、`name`（树内唯一）、`label`（自定义标题）、`type_legacy`（如 `NODE_GROUP=2`、`NODE_GROUP_INPUT=7`、`NODE_GROUP_OUTPUT=8`、`NODE_FRAME=5`、`NODE_REROUTE=6`）、`flag`（`NODE_SELECT`、`NODE_COLLAPSED(1<<3)`、`NODE_MUTED(1<<9)`、`NODE_CUSTOM_COLOR`…）、`locx/locy`、`width/height`、`storage`（类型私有数据）、`panel_states_array`、`runtime`（含 `internal_links`）、`typeinfo`（bNodeType）。
- `bNodeSocket`：`next/prev`、`identifier`、`name`、`type`（`eNodeSocketDatatype` 枚举：SOCK_FLOAT=0、SOCK_VECTOR=1、SOCK_RGBA=2、SOCK_BOOLEAN=4、SOCK_INT=6、SOCK_STRING=7、SOCK_OBJECT=8、SOCK_IMAGE=9、SOCK_GEOMETRY=10、SOCK_COLLECTION=11、SOCK_TEXTURE=12、SOCK_MATERIAL=13、SOCK_ROTATION=14、SOCK_MENU=15、SOCK_MATRIX=16、SOCK_INT_VECTOR=24…）、`in_out`（SOCK_IN/SOCK_OUT）、`flag`（**SOCK_HIDDEN(1<<1)**、SOCK_IS_LINKED、SOCK_UNAVAIL、**SOCK_COLLAPSED(1<<6)**、SOCK_MULTI_INPUT(1<<11)、SOCK_HIDE_VALUE、SOCK_HIDE_IN_MODIFIER、SOCK_PANEL_COLLAPSED）、`default_value`（`bNodeSocketValueFloat/Int/Boolean/Vector/RGBA/String…`）、`runtime`（含 `inferred_structure_type`：Single/Field/Dynamic）。
- `bNodeLink`：`fromnode/tonode/fromsock/tosock`、`flag`（`NODE_LINK_VALID`、`NODE_LINK_MUTED`…）、`multi_input_socket_index`。

### 4.2 Socket 类型注册（`bNodeSocketType`，`BKE_node.hh` + `nodes/intern/node_socket.cc`）

- `bNodeSocketType` 字段：`idname`（如 "NodeSocketFloat"、"NodeSocketVector"、"NodeSocketColor"、"NodeSocketGeometry"…float/int 带 subtype 后缀：Unsigned/Percentage/Factor/Angle/Time/Distance…）、`label/subtype_label`、**`draw` / `draw_color` / `draw_color_simple` 回调**（无 color 数据字段，颜色由 `drawnode.cc` 的 `std_node_socket_colors` 表 + 回调提供）、`type`/`subtype`、`input_link_limit/output_link_limit`、`base_cpp_type`、`get_geometry_nodes_cpp_value`（转 `SocketValueVariant`）、`geometry_nodes_default_value`、`make_geometry_nodes_input_srna`。
- 注册入口 `register_standard_node_socket_types()`（node_socket.cc）：float 13 种 subtype、int 5 种、bool、vector ×2/3/4 维、int_vector、rgba、rotation、matrix、string、menu、shader、geometry、object/collection/texture/image/material/font/scene/text/mask/sound、bundle、closure、virtual；旧版（≤4.x）在 `blenkernel/intern/node.cc`。
- 节点类型 `bNodeType`：`idname`、`ui_name/description/icon`、`default_width=140 / minwidth=100 / maxwidth=700`、inputs/outputs 声明（新版为 `declare()`/`static_declaration`，旧版 socket 模板）、`draw_buttons`、`labelfunc`、`updatefunc/initfunc`、`insert_link`、`geometry_node_execute`、`gather_link_search_ops`（Add 菜单搜索项）、`internally_linked_input`。几何节点用 `NOD_REGISTER_NODE(...)` 宏逐节点注册（`source/blender/nodes/geometry/nodes/node_geo_*.cc`，每节点一文件）。

### 4.3 执行模型（lazy evaluation）

- 传值容器 **`bke::SocketValueVariant`**（`BKE_node_socket_value.hh`）：`Any<void,32,16>` 类型擦除 + `Kind { None, Single, Field, Grid, List }`；bool/float/int/vector/rotation/color/string 在 geometry nodes 中以单值或 `GField`/`GVolumeGrid`/`GListPtr` 传递；`FieldSocketState { RequiresSingle, CanBeField, IsField }` 决定 socket 是否可当字段。
- **LazyFunction 框架**：`ensure_geometry_nodes_lazy_function_graph()`（`nodes/intern/geometry_nodes_lazy_function.cc`）把节点树编译为懒函数图（带 mutex 缓存于 `bNodeTreeRuntime::geometry_nodes_lazy_function_graph_info`），求值按依赖传播，字段按需计算；modifier/depsgraph 每帧触发。
- 类型校验：连线合法性由绘制期 `NODE_LINK_VALID` + `link_errors` 呈现；拖线校验在 `editors/space_node/node_relationships.cc`（`socket_is_available`、`snode_autoconnect_input` 等）；隐式转换（color↔vector、float→vector 广播、vector→float 平均、float→int 截断、float→bool、rotation↔matrix）在连接/求值层处理。

### 4.4 关键源码路径

- 编辑器 UI：`source/blender/editors/space_node/` —— `node_edit.cc`（操作：NODE_OT_hide_toggle、NODE_OT_hide_socket_toggle、NODE_OT_mute_toggle、NODE_OT_delete(_reconnect)…）、`node_relationships.cc`（NODE_OT_link、links_cut/links_mute/links_detach、拖线 `bNodeLinkDrag`）、`node_select.cc`（框选）、`node_group.cc`（group_make/insert/ungroup/separate/edit/enter_exit）、`node_draw.cc`（连线贝塞尔/虚线/着色、`node_socket_draw`）、`drawnode.cc`（`std_node_socket_draw`、`std_node_socket_colors` 颜色表、`ED_init_standard_node_socket_type`）、`link_drag_search.cc`、`node_context_path.cc`、`node_tree_interface_ui.cc`、`node_add.cc`、`node_intern.hh`（常量 NODE_SOCKSIZE、NODE_LINK_RESOL、NODE_RESIZE_MARGIN）。
- 节点系统核心：`source/blender/nodes/`（`intern/node_socket.cc` 注册、`intern/node_geometry_exec.cc` 执行、`geometry/nodes/node_geo_*.cc`）、`source/blender/blenkernel/`（`BKE_node.hh`、`BKE_node_runtime.hh`、`BKE_node_socket_value.hh`）、`source/blender/makesdna/DNA_node_types.h`（DNA 结构）、`source/blender/functions/intern/lazy_function.cc`（LazyFunction 框架）。

## 5. 可以学习复用之处

- **Socket 类型色系统**：学到——类型注册表与颜色表分离：`bNodeSocketType`（idname/type/subtype/cpp 类型/默认值）只描述类型，颜色由 `std_node_socket_colors` 索引表 + 回调提供，便于换主题/版本。怎么用——nodeflow-ui 定义 `SocketTypeRegistry`（idname → 元信息），颜色作为可覆盖元数据而非硬编码在组件里；把类型色做成主题变量（含色盲友好选项）。
- **字段概念（字段与端口共行）**：学到——socket 不只有"值"一个形态：`FieldSocketState`（RequiresSingle/CanBeField/IsField）+ shape 显示（菱形=字段、矩形=单值），字段连线用**虚线**、无效连线**实心红线**，视觉语义极清晰；单值连字段隐式广播。怎么用——端口数据模型加 `kind: 'single' | 'field'` 与 `canBeField` 标记，连线按 kind 画虚线；类型校验层做隐式广播规则表。
- **未使用端口隐藏**：学到——`SOCK_HIDDEN` flag + Ctrl-H 批量操作 + 声明刷新时保留用户隐藏状态（`SET_FLAG_FROM_TEST(new_socket->flag, ...is_user_hidden(), SOCK_HIDDEN)`）。怎么用——隐藏是 socket 级持久状态，存于序列化数据；"隐藏未用"是图级操作（遍历统计 connected 后批量置 flag），刷新/重建 socket 时合并旧隐藏态。
- **折叠交互**：学到——节点级折叠（H，`NODE_COLLAPSED`）保留标题栏、socket 级折叠（`SOCK_COLLAPSED`）、面板级折叠（`Closed by Default`），三级折叠各自独立 flag。怎么用——折叠状态入模型（node.collapsed / socket.collapsed / panel.collapsed），渲染层直接消费。
- **Group 嵌套与接口**：学到——Group Input/Output 是**普通节点**（NODE_GROUP_INPUT=7），接口由 `bNodeTreeInterface` 统一管理，Sidebar 接口列表与节点上 socket 标签**双向同步**；面板（Panels）收纳 socket、可嵌套、可带 toggle；递归组禁止；`.` 前缀隐藏内部组。怎么用——nodeflow-ui 的 group 输入输出做成首尾特殊节点 + 独立 interface store；属性面板与画布端口双向联动；序列化里 group 引用 + interface 定义分离。
- **层级导航**：学到——Tab 进组/Ctrl-Tab 出组 + 左上角 **Context Path breadcrumbs** + Parent Node Tree 按钮 + Pinned 固定子树。怎么用——导航栈（进入/返回）+ 面包屑组件 + "固定当前子图"开关；缩放平移时按组边界做视图适配。
- **实时求值反馈**：学到——lazy evaluation（字段按需求值）、每帧重算、Timings overlay 显示节点耗时、错误分级传播（Propagation）、无效连线即时红色。怎么用——求值引擎做成惰性依赖图（上游脏标记、按需重算），渲染层叠加执行时长与错误徽标；连线性别校验失败即时标红而非提交时。
- **连线与画布体验**：学到——贝塞尔连线按 socket 类型着色（Wire Colors）、拖节点到连线上自动插入 + Auto-offset 推开邻居、从 socket 拖到空白打开**兼容节点搜索菜单**（`link_drag_search.cc` 思想：按可连接类型过滤节点列表）。怎么用——实现"拖线搜索创建"交互与"插入节点"自动重连；canvas 上做 auto-offset 布局微调。

## 6. node 实现思路模板（转译为 web 项目可用思路）

> 以下为 TypeScript 签名级骨架，命名尽量贴近 Blender 概念（bNodeTree/bNode/bNodeSocket/SocketValueVariant），可映射到 React/Canvas/SVG 实现。

### 6.1 Node 定义（类型注册 + socket 声明 + 字段标记）

```ts
// ---- 类型注册表（对应 bNodeType + register_standard_node_socket_types）----
interface NodeTypeDef<D = unknown> {
  idname: string;            // 如 "GeometryNodeMeshPrimitiveCube"
  uiName: string;            // Add 菜单显示名
  icon?: string;
  category: string;          // Input/Output/Geometry/Curve/Group...
  defaultWidth?: number;     // 默认 140
  minWidth?: number;         // 100
  maxWidth?: number;         // 700
  declare(): NodeDeclaration;                    // 新版 socket 声明式 API
  drawButtons?: (ctx: NodeCtx, data: D) => void; // 节点体属性 UI
  execute?: GeometryNodeExecute<D>;              // 求值回调
  gatherLinkSearchOps?: (sock: Socket) => LinkSearchOp[]; // 拖线搜索菜单项
}
interface NodeDeclaration {
  inputs: SocketDecl[]; outputs: SocketDecl[];
  panels?: PanelDecl[];    // 接口面板（可嵌套）
}
interface SocketDecl {
  identifier: string; name: string;
  socketType: string;                 // idname，如 "NodeSocketFloat"
  shape?: SocketShape;                // 'auto'|'dynamic'|'single'|'field'|'grid'|'list'
  defaultValue?: unknown; min?: number; max?: number;
  hideValue?: boolean; hideInModifier?: boolean;
  multiInput?: boolean;               // 药丸形多输入
}

// ---- 运行时节点实例（对应 bNode）----
interface NodeInstance {
  id: string;                  // identifier，稳定 ID
  typeId: string;              // 注册表 key
  name: string; label?: string;
  x: number; y: number; width: number; height: number;
  flags: { selected: boolean; collapsed: boolean; muted: boolean; customColor?: string };
  inputs: SocketInstance[]; outputs: SocketInstance[];
  storage: unknown;            // 类型私有属性
  panelStates: PanelState[];   // 面板折叠态（对应 panel_states_array）
}
```

### 6.2 端口 / Handle（socket 类型系统、颜色映射、隐藏规则）

```ts
// 对应 bNodeSocket + bNodeSocketType + std_node_socket_colors
type SocketKind = 'single' | 'field' | 'grid' | 'list'; // 对应 SocketValueVariant.Kind
type SocketShape = 'auto' | 'dynamic' | 'single' | 'field' | 'grid' | 'list';

interface SocketTypeMeta {
  idname: string;                    // "NodeSocketFloat"
  baseType: 'float'|'int'|'bool'|'vector'|'color'|'string'|'geometry'|'object'|...;
  subtype?: string;                  // 'factor'|'angle'|'distance'...（只影响 UI 与输入）
  color: string;                     // 主题变量，如 "#3f3fc7"（vector）
  canBeField: boolean;               // 是否支持字段输入
  cppType?: string;                  // 求值层类型（映射到 JS 类型即可）
}

interface SocketRegistry { types: Map<string, SocketTypeMeta>; register(t: SocketTypeMeta): void; }
function socketColor(typeId: string, theme: Theme): string {
  return theme.socketColors[typeId] ?? theme.socketColors[registry.types.get(typeId)!.baseType];
}

interface SocketInstance {
  id: string; identifier: string; name: string;
  inOut: 'in' | 'out';
  typeId: string;
  hidden: boolean;          // 对应 SOCK_HIDDEN（用户隐藏，持久化）
  collapsed: boolean;       // SOCK_COLLAPSED（socket 级折叠）
  unavailable?: boolean;    // SOCK_UNAVAIL（动态不可用，连线跳过渲染）
  multiInput?: boolean;     // SOCK_MULTI_INPUT
  value: unknown;           // default_value
  isLinked: boolean;        // SOCK_IS_LINKED（渲染用，可派生）
  shape: SocketShape;       // 渲染形态：circle/diamond/square/...
}

// ---- 隐藏规则 ----
function toggleHideUnusedSockets(graph: Graph, nodeIds: string[]): void {
  // 对应 NODE_OT_hide_socket_toggle（Ctrl-H）：未连接 socket 置 hidden
  for (const n of nodeIds) for (const s of allSockets(n)) {
    if (!s.isLinked) s.hidden = !s.hidden;
  }
}
function mergeSocketHiddenState(oldSockets: SocketInstance[], fresh: SocketInstance[]): void {
  // 声明刷新时保留用户隐藏态（对应 refresh_node_socket 的 SET_FLAG_FROM_TEST(...is_user_hidden(), SOCK_HIDDEN)）
  const byId = new Map(oldSockets.map(s => [s.identifier, s]));
  for (const s of fresh) if (byId.get(s.identifier)?.hidden) s.hidden = true;
}
```

### 6.3 数据流（字段 / 求值传递、lazy evaluation 思路）

```ts
// 对应 bke::SocketValueVariant：类型擦除 + Kind 标记
type SocketValue = { kind: 'single'; data: unknown }
                 | { kind: 'field'; field: FieldExpr }     // 惰性表达式，未求值
                 | { kind: 'grid' | 'list'; data: unknown };

// 对应 LazyFunction 框架：节点树编译为懒函数图，按依赖传播、按需求值
interface LazyFunction { params: Param[]; evaluate(inputs: Map<string, SocketValue>, ctx: EvalCtx): Map<string, SocketValue>; }
interface EvalCtx {
  geometry?: GeometryLike;      // data flow 上下文（几何组件 + attribute domain）
  readSocket(s: SocketInstance): SocketValue;
  error(msg: string): void;     // 收集错误（对应 link_errors / Propagation）
}

class LazyEvaluator {
  private cache = new Map<string, SocketValue>(); // 按节点+输出 socket 缓存
  private dirty = new Set<string>();              // 脏标记：上游变更即失效
  evaluate(entry: NodeInstance, ctx: EvalCtx): void {
    // 拓扑序遍历依赖；字段 socket 仅在"被需要"时求值（对应 fields are evaluated lazily）
    for (const link of this.incomingLinks(entry)) {
      if (this.needsField(link.toSock)) this.evaluate(link.fromNode, ctx); // 惰性
    }
    // 执行 node.execute 或类型转换（float<->int 截断、vector<->float 广播等隐式转换表）
  }
  invalidate(nodeId: string): void { this.dirty.add(nodeId); } // 每次编辑/连接变化触发
}

// 隐式广播与转换（对应手册：单值连 field 广播、float→int 截断等）
const CONVERSIONS: Record<string, (v: unknown) => unknown> = {
  'float→int': v => Math.trunc(v), 'vector→float': v => avg(v), 'float→boolean': v => v > 0, ...
};
function coerceValue(from: SocketTypeMeta, to: SocketTypeMeta, v: unknown): { ok: true; v: unknown } | { ok: false; reason: string } {
  if (from.baseType === to.baseType) return { ok: true, v };
  if (CONVERSIONS[`${from.baseType}→${to.baseType}`]) return { ok: true, v: CONVERSIONS[...](v) };
  return { ok: false, reason: 'type mismatch' }; // 无效连线 → 渲染红线 + tooltip
}
```

### 6.4 渲染（socket 渲染、折叠态）

```tsx
// 对应 node_draw.cc / drawnode.cc：连线 GPU 批处理 → web 用 SVG/Canvas 路径
function drawLink(from: Vec2, to: Vec2, style: LinkStyle): Path2D {
  // 贝塞尔：水平切线控制柄（对应 node_link_bezier_points），采样段 NODE_LINK_RESOL=12
  const dx = Math.max(24, Math.abs(to.x - from.x) / 2);
  return bezier(from, { x: from.x + dx, y: from.y }, { x: to.x - dx, y: to.y }, to);
}

function NodeView({ node }: { node: NodeInstance }) {
  const { collapsed, flags } = node;
  return (
    <g className={flags.muted ? 'muted' : ''}>
      <rect width={node.width} height={collapsed ? HEADER_H : bodyH(node)} rx={4} />
      <Header>{/* 左侧折叠三角形 toggle node.flags.collapsed；标题；图标 */}
        <Triangle collapsed={node.flags.collapsed} onClick={() => toggleCollapse(node)} />
      </Header>
      {!collapsed && (
        <>
          {node.inputs.map(s => <SocketView key={s.id} sock={s} side="in" />)}
          {node.outputs.map(s => <SocketView key={s.id} sock={s} side="out" />)}
        </>
      )}
    </g>
  );
}
function SocketView({ sock }: { sock: SocketInstance }) {
  if (sock.hidden) return null;                    // SOCK_HIDDEN 不渲染
  const shape = shapeOf(sock);                     // field → 菱形 diamond；single → 竖矩形
  const color = socketColor(sock.typeId, theme);
  return <circle r={SOCK_SIZE} fill={sock.isLinked ? color : theme.socketEmpty}
                 stroke={selected ? theme.select : color} className={`shape-${shape}`} />;
}
// 连线样式：字段连线虚线（dash 0.75 因子、10px 段）；无效连线实心红 TH_REDALERT；muted 红；按 socket 类型着色
function linkStyle(link: Link): LinkStyle {
  if (!link.valid) return { stroke: 'red', dash: [] };
  if (link.muted)  return { stroke: 'red', dash: [] };
  if (isFieldLink(link)) return { stroke: socketColor(link.fromSock.typeId), dash: [10, 10 * 0.75] };
  return { stroke: socketColor(link.fromSock.typeId), dash: [] };
}
```

### 6.5 交互（连线起连 / 类型校验、group 进出导航）

```ts
// 拖线状态机（对应 bNodeLinkDrag：start_socket、hovered_socket、swap_links、pan_data）
interface LinkDrag {
  startSocket: SocketInstance; startNode: NodeInstance; inOut: 'in' | 'out';
  cursor: Vec2; hovered?: SocketInstance; swap?: boolean; links: Link[];
}
function onSocketMouseDown(e, sock: SocketInstance): LinkDrag { /* 记录起连 socket */ }
function onDrag(drag: LinkDrag, pos: Vec2, graph: Graph): void {
  const target = hitTestSocket(pos);          // NODE_SOCKSIZE + 4 命中扩展区
  drag.hovered = target;
  // 类型校验：canLink(from, to) → coerceValue 可行 或 同类型；否则预览线标红
}
function onDrop(drag: LinkDrag, pos: Vec2, graph: Graph): void {
  if (drag.hovered) {
    const check = canLink(drag.startSocket, drag.hovered);   // 输出多连 / 输入单连（Alt 换线、Ctrl 重排多输出）
    if (check.ok) addLink(graph, drag.startSocket, drag.hovered);
    else showLinkError(check.reason);                        // 无效连线：仍可建立但渲染红线 + tooltip（对应 Blender 行为）
  } else {
    openLinkSearchMenu(pos, compatibleNodes(drag.startSocket)); // 拖到空白 → 兼容节点搜索（link_drag_search.cc）
  }
}

// group 进出导航（对应 node_group.cc + Context Path breadcrumbs）
interface GroupNav {
  stack: NodeGroupRef[];         // 当前层级路径
  breadcrumbs(): NodeGroupRef[]; // 左上角 Context Path
  enter(group: NodeGroupRef): void;   // Tab
  exit(): void;                       // Tab / Ctrl-Tab / Parent Node Tree 按钮
  pinned?: NodeGroupRef;              // Pinned：固定当前子树，切换外部对象不跳转
}
```

### 6.6 序列化（节点树保存 / 加载、group 引用）

```ts
// 对应 .blend 中 bNodeTree 的 DNA 序列化；web 版用 JSON + 版本号迁移
interface NodeTreeJSON {
  type: 'GEOMETRY';                 // NTREE_GEOMETRY
  version: number;                  // 版本迁移（对应 DNA versioning：_404 后缀结构体、idname 重命名映射表）
  nodes: NodeJSON[];
  links: LinkJSON[];
  treeInterface: TreeInterfaceJSON; // bNodeTreeInterface：组接口（输入/输出/面板）独立于节点存储
}
interface NodeJSON {
  id: string; typeId: string; name: string; label?: string;
  x: number; y: number; width: number; height: number;
  flags: { collapsed: boolean; muted: boolean; hiddenSockets?: boolean; customColor?: string };
  sockets: SocketJSON[];            // 每个 socket：identifier/name/typeId/hidden/collapsed/defaultValue/panelId
  storage: unknown;                 // 类型私有数据（按 typeId 反序列化）
}
interface SocketJSON { identifier: string; name: string; typeId: string; hidden: boolean; collapsed: boolean;
  defaultValue?: unknown; panelId?: string; }
interface LinkJSON { fromNode: string; fromSocket: string; toNode: string; toSocket: string; muted?: boolean; }
interface TreeInterfaceJSON { inputs: InterfaceItemJSON[]; outputs: InterfaceItemJSON[]; panels: PanelJSON[]; }
interface PanelJSON { identifier: string; name: string; closedByDefault: boolean; items: string[]; } // 可嵌套

// 注册表驱动的加载器（type → 构造器，对应 NOD_REGISTER_NODE 宏注册表）
const nodeRegistry = new Map<string, NodeTypeDef>();
function deserializeTree(json: NodeTreeJSON): NodeTree {
  migrate(json);                                    // 按 version 逐级迁移（idname 映射如 NodeSocketFloatUnsigned→NodeSocketFloat）
  const tree: NodeTree = { nodes: [], links: [], interface: json.treeInterface };
  for (const n of json.nodes) tree.nodes.push(nodeRegistry.get(n.typeId)!.create(n)); // 未知 typeId → 保留为"缺失节点"占位
  for (const l of json.links) {
    if (resolveSockets(tree, l)) tree.links.push(l);  // 悬空引用丢弃并告警
  }
  return tree;
}
```

## 信息来源

（以下全部经 web_fetch 于 2026-08 核实；手册为 Blender 5.2 LTS Manual，源码为 blender/blender main 分支与 4.1/4.0 标签对照）

**官方手册（docs.blender.org / projects.blender.org RST 源）**
- https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html （GN 总览、资产进 Add 菜单）
- https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/fields.html （字段概念：虚线连接、隐式广播、lazy 求值、Capture Attribute）
- https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/group.html （Group Node 说明）
- https://docs.blender.org/manual/en/latest/interface/controls/nodes/groups.html （Group Sockets 接口面板、Panels、Panel Toggle、Tab 进出组、Ungroup/Separate、绿色标题栏、`.` 前缀隐藏）
- https://docs.blender.org/manual/en/latest/interface/controls/nodes/editing.html （连接/断连/静音/隐藏未用 socket Ctrl-H/折叠 H/拖线搜索/插入连线）
- https://docs.blender.org/manual/en/latest/interface/controls/nodes/parts.html （socket 颜色编码表、Socket Shape、隐式转换规则）
- https://docs.blender.org/manual/en/latest/interface/controls/nodes/arranging.html （Snapping、Auto-offset）
- https://docs.blender.org/manual/en/latest/interface/controls/nodes/node_editors.html （Header/Overlays/Toolbar/Sidebar/Navigation/Add；确认无 MiniMap）
- https://docs.blender.org/manual/en/latest/editors/geometry_node.html （Geometry Node Editor：Sub-Type、Pinned、Parent Node Tree、Sidebar 四 tab）

**源码（github.com/blender/blender，经 projects.blender.org raw / Sourcegraph 核实）**
- https://raw.githubusercontent.com/blender/blender/main/source/blender/makesdna/DNA_node_types.h （bNodeTree/bNode/bNodeSocket/bNodeLink、eNodeSocketDatatype、eNodeSocketDisplayShape、flag 位）
- https://projects.blender.org/blender/blender/raw/branch/main/source/blender/nodes/intern/node_socket.cc （register_standard_node_socket_types 全表、make_socket_type_* 模式）
- https://projects.blender.org/blender/blender/raw/branch/main/source/blender/blenkernel/BKE_node.hh （bNodeSocketType/bNodeType 字段：default_width=140、min/maxwidth、draw_color 回调）
- source/blender/editors/space_node/drawnode.cc （std_node_socket_colors RGB 表、std_node_socket_draw、ED_init_standard_node_socket_type）
- source/blender/editors/space_node/node_draw.cc （贝塞尔、字段虚线 dash 0.75、NODE_LINK_VALID 红色、node_socket_color_get）
- source/blender/editors/space_node/node_edit.cc / node_relationships.cc / node_group.cc / node_select.cc / link_drag_search.cc / node_context_path.cc / node_tree_interface_ui.cc / node_intern.hh（操作 idname、NODE_SOCKSIZE/NODE_LINK_RESOL/NODE_RESIZE_MARGIN 常量）
- source/blender/nodes/intern/geometry_nodes_lazy_function.cc 、source/blender/functions/intern/lazy_function.cc 、source/blender/blenkernel/BKE_node_socket_value.hh （LazyFunction 求值、SocketValueVariant、FieldSocketState）
- source/blender/blenkernel/BKE_node_runtime.hh （bNodeTreeRuntime、geometry_nodes_lazy_function_graph_info 缓存、NodeLinkError）

**待核实项**
- 5.2 手册中 socket 颜色描述与 4.x 源码颜色表的对应关系（手册 parts.rst 用色名描述，源码 RGB 为 4.0–main 值）；个别极新类型（BUNDLE/CLOSURE）颜色在 main 近期加入。
- Geometry Node 节点 idname 在 main 分支可能已 snake_case 化（旧 "GeometryNodeMeshPrimitiveCube" 风格在新版 0 匹配）。
