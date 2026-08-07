# nodeflow-ui 开源节点流项目调研

本目录存放对 `flow-map.md` 所列 14 个开源节点流项目的深度调研文档，作为下一阶段制作 skill 的素材库。

## 文件命名规范

- 每项目一份文档：`NN-项目英文名.md`，`NN` 为两位数字序号（`01`–`14`），按下方清单顺序
- 总览文档固定为 `00-overview.md`
- 所有文档正文使用简体中文；代码、标识符、文件路径、URL 保持原文
- 每份项目文档必须包含文末「信息来源」一节，列出核实过的 URL

## 文档清单

| 序号 | 文件 | 项目 | 分类 |
| --- | --- | --- | --- |
| 00 | `00-overview.md` | 总览对比 | — |
| 01 | `01-comfyui.md` | ComfyUI | 节点编辑器 |
| 02 | `02-react-flow.md` | React Flow (xyflow) | 框架底座 |
| 03 | `03-baklavajs.md` | BaklavaJS | 节点编辑器 |
| 04 | `04-antv-x6.md` | AntV X6 | 框架底座 |
| 05 | `05-logicflow.md` | LogicFlow | 框架底座 |
| 06 | `06-retejs.md` | Rete.js | 节点编辑器 |
| 07 | `07-node-red.md` | Node-RED | 工作流 |
| 08 | `08-langflow.md` | Langflow | 工作流/AI |
| 09 | `09-flowise.md` | Flowise | 工作流/AI |
| 10 | `10-blender-geometry-nodes.md` | Blender Geometry Nodes | 图形引擎 |
| 11 | `11-vue-flow.md` | Vue Flow | 框架底座 |
| 12 | `12-litegraph.md` | LiteGraph.js | 图形引擎 |
| 13 | `13-drawflow.md` | Drawflow | 轻量原型 |
| 14 | `14-projectstorm-react-diagrams.md` | ProjectStorm React Diagrams | 框架底座 |

## 统一文档结构

每份项目文档遵循 6 节统一模板（见 `_template.md`）：

1. 项目概览（技术栈 / 定位 / 许可 / 社区规模）
2. 节点流设计风格（节点外观、端口、连线、画布交互）
3. 相关方向设计（子流、分组、折叠、状态、minimap 等特色方向）
4. 数据模型与核心架构（node/edge/port 数据结构、模型与渲染分离）
5. 可以学习复用之处（对 nodeflow-ui 的启发，按维度归纳）
6. node 实现思路模板（伪代码 / TS 签名骨架：Node 定义、端口/Handle、数据流、渲染、交互、序列化）

## 交付说明（供下一阶段 skill 制作）

本目录调研素材的用途与使用方式：

1. **总览先行**：先读 `00-overview.md` —— 第 4 节「借鉴矩阵」决定每个设计方向参考哪个项目；第 6 节「综合 node 实现思路模板」是 skill 的核心骨架（四层模型 + 注册表 + 类型色 + 执行状态 + 渲染 + 交互 + 序列化 + 子流）。
2. **按需深挖**：做某个具体方向（如端口类型色、子流、执行状态）时，回到对应项目文档的第 3/5/6 节取细节与真实 API 名称。
3. **skill 章节映射建议**：
   - skill 的「数据模型」章节 ← `00-overview.md` §6.1-6.3 + 各文档第 4 节
   - skill 的「节点/端口渲染」章节 ← 各文档第 2 节 + §6.5
   - skill 的「交互」章节 ← §6.6 + ProjectStorm/LogicFlow/X6 文档第 4 节
   - skill 的「执行状态」章节 ← ComfyUI/Node-RED 文档第 3/4 节 + §6.4
   - skill 的「序列化」章节 ← §6.7 + ComfyUI 双格式 + Node-RED flow JSON
   - skill 的「子流」章节 ← §6.8 + BaklavaJS/Blender/Node-RED 文档第 3 节
4. **引用规范**：各文档的「信息来源」均为已核实的 URL；「待核实」标注处需在 skill 制作前补充核实或注明存疑。
5. **许可红线**：ComfyUI（GPL-3.0）、Blender（GPL-2.0+）、Rete scopes 插件（CC-BY-NC-SA）只可参考思路不可复制代码；MIT/Apache 项目可深度借鉴。
