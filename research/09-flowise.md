# Flowise 深度调研

> 本调研为 nodeflow-ui（全新节点流 UI 项目）的 skill 前置调研，供后续设计参考。
> 所有信息均来自官网 flowiseai.com、官方文档 docs.flowiseai.com、GitHub 仓库 FlowiseAI/Flowise 及核心源码（raw.githubusercontent.com / jsdelivr 直读），核实时间：2026 年（flowise-ui 版本 3.1.4；GitHub 页面显示 Stars 55.2k / Forks 24.9k）。
> **重点参考方向**：Agentflow V2 的控制节点（Condition / Iteration / Loop / Execute Flow / Human Input）与「内嵌子流程」执行语义，以及它们在后端执行引擎（buildAgentflow.ts）中的实现方式。

---

# 1. 项目概览

**一句话定位**：Flowise 是一个开源的「可视化 LLM 应用编排」平台——用拖拽节点图的方式构建 AI Agent 与 LLM 工作流（官方表述 "Build AI Agents, Visually"、"open source generative AI development platform for building AI Agents and LLM workflows"），并提供 API/SDK/嵌入聊天组件等完整闭环。

**技术栈**（已核实 package.json 与源码）：
- Monorepo（pnpm workspace + turbo），三大模块：`server`（Node.js 后端）、`ui`（React 前端）、`components`（第三方节点集成包）、另有 `api-documentation`（swagger）
- 前端：**React 18 + Vite 5 + React Flow（`reactflow@^11.5.6`，v11 包名）+ MUI 5 + Redux Toolkit + zustand 风格 context**；图标 @tabler/icons-react；富文本 TipTap；代码编辑 CodeMirror
- 后端：Node.js + **Express + TypeScript + TypeORM**（SQLite/Postgres/MySQL），BullMQ 队列（可选 Redis），SSE 流式（SSEStreamer）
- 节点实现语言：TypeScript，每个节点一个类（`implements INode`），通过 `module.exports = { nodeClass: Xxx }` 导出，服务端动态 `import()` 加载（`new nodeModule.nodeClass()`）
- 三大可视化 Builder：**Assistant**（最易用，单 Agent+RAG）、**Chatflow**（单 Agent/聊天机器人/简单 LLM 流，DAG 有向图）、**Agentflow V2**（全部控制流节点，重点）

**许可与社区**（核实时间 2026 年）：
- License：**Apache-2.0**（README 明示 "Source code in this repository is made available under the Apache License Version 2.0"，仓库根 LICENSE.md 9725 字节）
- GitHub Stars：**55.2k**（shields.io badge 与 GitHub 页面头部一致）；Forks 24.9k；Issues 698 / PRs 347
- 维护状态：非常活跃，由 HenryHeng（henryheng@flowiseai.com）与团队维护，几乎每日提交；有商业版 Flowise Cloud / Enterprise（核心开源，Enterprise 目录在仓库内以闭源逻辑存在）
- 包名：`flowise`（CLI）、`flowise-ui`（前端）、`flowise-components`（节点包）

**URL 清单**：
- 官网：https://flowiseai.com ｜ Cloud：https://cloud.flowiseai.com
- 仓库：https://github.com/FlowiseAI/Flowise
- 文档：https://docs.flowiseai.com/（Agentflow V2 节点参考：https://docs.flowiseai.com/using-flowise/agentflowv2）
- 社区：Discord（discord.gg/jbaHfsRVBW）、GitHub Discussions

---

# 2. 节点流设计风格

> 以下以 Agentflow V2 画布（`packages/ui/src/views/agentflowsv2/`）为准，源码均已核实。

## 2.1 节点外观

- **自定义节点组件**：`AgentFlowNode.jsx`（普通 React 组件 + `memo`），在 React Flow 中注册为 `nodeTypes = { agentFlow: CanvasNode, stickyNote: StickyNote, iteration: IterationNode }`；**节点类型只有 3 种**：`agentFlow`（普通节点）、`iteration`（迭代容器）、`stickyNote`（便签）。没有按节点类别做几十种自定义节点——同一渲染组件靠 `data.name` 区分图标/颜色/字段摘要。
- **卡片式布局**：MUI `MainCard` 卡片，包含：左侧图标区（50px，用节点主题色圆角块 + 类别图标，或白底圆形 + `/api/v1/node-icon/{name}` 图片）、标题区（`data.label`，0.85rem）、字段摘要区（`data.inputs` 里已配置的模型/工具，以 20px 小图标行展示）、底部输出锚点区。
- **主题色系统**：每个节点定义 `color`（如 Condition `#FFB938`、Iteration `#9C89B8`、ExecuteFlow `#a3b18a`，见 `AGENTFLOW_ICONS` 常量表）；节点背景 = `lighten/darken(color)` 按明暗主题与 hover 态变化；边框/选中光晕用 `getStateColor()`（selected→原色、hover→80% alpha、默认→50% alpha）。
- **状态徽章**：`data.status` 存在时在节点右上角渲染圆形 Avatar 徽章：`INPROGRESS`→旋转 Loader（warning 色）、`ERROR`→感叹号（error 色）、`STOPPED/TERMINATED`→停止/取消图标、`FINISHED`→对勾（success 色）；错误信息通过 Tooltip 展示。
- **节点工具栏**：React Flow `NodeToolbar`（浮在节点上方）：复制 / 删除 / 信息按钮（`NodeInfoDialog` 显示 schema 信息）。
- **版本警告**：节点 `data.version` 与注册表 `componentNode.version` 比对，旧版节点左上角显示橙色警告徽章（`syncNodes()` 可一键升级节点 schema）。

## 2.2 端口（Handle）

- **输入口**：单个 `Handle type="target" position={Left}`，样式为 5×20px 的**竖条**（透明背景 + 主题色内条），`id={data.id}`；`data.hideInput` 为真则不渲染（如 Start 节点）。
- **输出口**：动态数量。节点 schema 的 `outputAnchors` 数组驱动渲染；**位置按高度均分**（`getAnchorPosition`：`spacing = clientHeight / (anchors.length + 1)`），每次布局变化调用 `useUpdateNodeInternals()` 通知 React Flow 重测 Handle 边界。
- **输出口样式**：20×20 圆点（`IconCircleChevronRightFilled`，节点主题色），默认 `opacity: 0`、hover 节点才显示（带 0.2s 过渡）；Handle 本体透明、内层视觉元素 `pointer-events: none`。
- **多输出语义**：Condition 节点 outputs 固定为 `0`（条件命中）与 `1`（Else）；Condition Agent / Human Input 有动态输出锚点；连线时 `sourceHandle` 携带分支信息（见 2.3）。
- **可连性校验**：`onConnect` 先过 `isValidConnectionAgentflowV2(params, reactFlowInstance)`（utils/genericHelper.js），不合法直接 return。

## 2.3 连线样式

- **自定义边** `AgentFlowEdge.jsx`：`getBezierPath` 贝塞尔曲线，`markerEnd` 箭头。
- **渐变描边**：`<linearGradient>`（`edge-gradient-{id}`），从 `data.sourceColor` 渐变到 `data.targetColor`（两端的节点主题色）；选中加粗到 3px + drop-shadow。
- **可点选**：先画一条 15px 透明 `stroke` 的隐形 path（`agent-flow-edge-selector`）承载 hover/点击。
- **分支标签**：`EdgeLabelRenderer` + `EdgeLabel`（`transform` 定位在起点），显示 `edgeLabel`：Condition 分支显示 `'0'/'1'`，Human Input 显示 `proceed/reject`，标签颜色取源节点色；标签有 `nodrag nopan` 类避免触发拖拽/平移。
- **删除交互**：hover 边时在边中点用 `foreignObject` 渲染圆形 × 删除按钮（点击 `deleteEdge(id)`）。
- **连线预览**：`connectionLineComponent={ConnectionLine}`（自定义连线过程预览线，跟随源节点色）。
- **边 ID 规范**：`${source}-${sourceHandle}-${target}-${targetHandle}`；保存时 `edges` 的 `data` 里带 `{ sourceColor, targetColor, edgeLabel, isHumanInput }`。

## 2.4 画布交互

- React Flow v11 标准交互：节点拖拽、滚轮缩放、空白拖拽平移、`deleteKeyCode={['Delete']}`、`snapToGrid` + `snapGrid={[25, 25]}`（可开关）、`minZoom={0.5}`、`fitView`。
- **MiniMap + Controls + Background** 全部内置；Controls 里额外放了「磁吸开关」「背景开关」两个自定义按钮。
- **拖放建节点**：从 `AddNodes` 面板拖出（`dataTransfer` 携带 JSON），`onDrop` 用 `reactFlowInstance.project()` 换算画布坐标，`getUniqueNodeId/getUniqueNodeLabel` 生成唯一 id/标签，`initNode(nodeData, newNodeId, true)` 实例化 data。
- **Start 节点唯一**：拖入第二个 `startAgentflow` 被拒绝（只允许一个入口节点）。
- **迭代容器投放**：拖入位置落在某个 `iteration` 节点边界内时自动设置 `parentNode`（React Flow 子节点语义）；**禁止嵌套 Iteration**、**禁止 Human Input 放进 Iteration**（snackbar 提示）。
- **粘贴导入**：监听 window paste，内容含 `{"nodes":[...],"edges":[...]}` 即加载为 flow。
- **保存**：`reactFlowInstance.toObject()`（含 viewport）→ JSON.stringify 存为 `flowData` 字符串；保存前清理 `selected/status` 与凭证字段。
- 状态管理：Redux（`state.canvas` / `SET_DIRTY` 脏标记），`flowContext`（React Context）提供 `reactFlowInstance / setReactFlowInstance / deleteNode / duplicateNode / deleteEdge` 等。

---

# 3. 相关方向设计（重点）

## 3.1 控制节点（Agentflow V2，执行语义已核实）

所有节点位于 `packages/components/nodes/agentflow/`，`category: 'Agent Flows'`，实现为 `class Xxx_Agentflow implements INode`，核心是构造函数里声明 `inputs: INodeParams[]`（配置 schema）+ `outputs: INodeOutputsValue[]`（输出锚点 schema）+ `run(nodeData, input, options)`（执行函数，返回 `{ id, name, input, output, state, chatHistory? }`）。

| 节点 | name（注册名） | 执行语义（已核实源码/文档） |
|---|---|---|
| **Start** | `startAgentflow` | 唯一入口。`startInputType: chatInput / formInput / webhookTrigger / scheduleInput`；初始化 `$flow.state`（Flow State 键值对声明，**后续节点只能更新已声明的键**）；`ephemeralMemory` 开关 |
| **Agent** | `agentAgentflow` | LLM 自主推理循环：选 Tools（`agentTools`）、查知识库/向量库、memory、`agentSelectedTool`；多模态；可 Update Flow State |
| **LLM** | `llmAgentflow` | 直连模型：Messages（System/User/Assistant/Developer）、结构化 JSON 输出（zod schema）、memory、Update Flow State |
| **Tool** | `toolAgentflow` | **确定性执行**：指定一个已注册 Tool，`toolInputArgs` 解析输入参数并调用，不经过 LLM 选择 |
| **Condition** | `conditionAgentflow` | **If/Else 分支**：`conditions` 数组（ICondition：`{type: string\|number\|boolean, value1, operation, value2}`），顺序求值（contains/notContains/endsWith/equal/notEqual/larger/smaller/regex/isEmpty…），命中的条件标记 `isFulfilled: true`；输出锚点 `0`（命中）/ `1`（Else）。连线时 `sourceHandle` 含分支编号 |
| **Condition Agent** | `conditionAgentAgentflow` | LLM 场景分类路由：Instructions + Scenarios 数组，每个 scenario 对应一个动态输出锚点，LLM 判定走哪条路 |
| **Iteration** | `iterationAgentflow` | **For-each 循环容器**：`iterationInput`（数组，`{{ }}` 变量引用）；执行器对数组逐项执行容器内的子节点序列，子节点可读 `{{ $iteration }}` / `{{ $iteration.字段 }}`；UI 上是可缩放的嵌套画布（见 3.2）；不允许嵌套 |
| **Loop** | `loopAgentflow` | **回跳循环**：`loopBackTo`（此前已执行节点的 id）+ `maxLoopCount`（文档默认 5）；无前向输出锚点，执行器跳回目标节点重跑（服务端 `loopCounts` Map + `MAX_LOOP_COUNT=10` 兜底，`{{ $loopCount }}` 可读当前次数） |
| **Human Input** | `humanInputAgentflow` | **HITL 暂停**：展示问题（固定文本或 LLM 生成），用户 proceed/reject（可选 feedback），对应两条输出边；执行挂起、checkpoint 保存可恢复（服务端 `IHumanInput {type, startNodeId, feedback}`） |
| **Direct Reply** | `directReplyAgentflow` | 终点：发消息给用户并终止当前路径（无输出锚点） |
| **Custom Function** | `customFunctionAgentflow` | 服务端 JS：Input Variables（`$变量名` 注入作用域）、可访问 `$flow.sessionId/chatId/chatflowId/input/state`、`$vars.*`，函数必须返回字符串；可 Update Flow State |
| **Execute Flow** | `executeFlowAgentflow` | **子流程调用**：见 3.2 |
| Retriever / HTTP / StickyNote | — | 检索器、HTTP 请求（可选凭证）、便签（无执行逻辑） |

**控制流数据传递**：所有节点通过 `{{ 变量 }}` 模板语法引用数据：`{{ 前序节点id.output.路径 }}`（`outputMatch = /^(.*?)\.output\.(.+)$/`）、`{{ $flow.state.key }}`（共享状态）、`{{ $form.* }}`、`{{ $webhook.* }}`、`{{ $vars.* }}`（全局变量）、`{{ $iteration }}`、`{{ $chat_history }}`、`{{ $loopCount }}`、`{{question}}`——由执行器 `resolveVariables()` 统一在运行前替换。

## 3.2 内嵌子流程（Execute Flow + Iteration 容器）

- **Execute Flow 节点（跨 flow 子流程）**：`Select Flow`（`asyncOptions` + `loadMethod: 'listFlows'` 拉取所有 Chatflow/Agentflow 列表）、`Input`、`Override Config`（JSON，覆盖子 flow 配置）、`Base URL`（分布式部署时可指向其他实例）、`Return Response As`（userMessage/assistantMessage）、`Update Flow State`。
  执行方式（ExecuteFlow.ts 已核实）：**HTTP POST `${baseURL}/api/v1/prediction/${selectedFlowId}`**，body `{ question, chatId, overrideConfig }`，带 `flowise-tool: true` 头（标识内部调用，禁用流式）；响应解析 `text/json/sourceDocuments/usedTools/artifacts` 后作为本节点 output 返回，并可用 `updateFlowState(state, updates)` 回写当前 flow 的 state；`selectedFlowId === 当前 flow id` 时报错（防自调用）；服务端以 `isRecursive` 标记递归执行。
- **Iteration 容器（flow 内子图）**：前端 `IterationNode.jsx` 是**内嵌了另一个 React Flow 实例的节点**——卡片内是 `Background` 画布 div（`reactFlowWrapper`），可 `NodeResizer` 自由缩放（minWidth 300 / minHeight 250），子节点通过 `parentNode` 挂入；节点本体保留输入 Handle 与输出锚点。执行器为容器内子节点单独建立执行序列，并传入 `iterationContext = { value: 当前数组项 }`。
- **两个层级可对比**：Iteration 是「同一 flow 内、容器边界内」的子流程；Execute Flow 是「跨 flow、按 ID 调用完整独立流程」的子流程（复用与模块化的主力）。

## 3.3 运行状态（执行高亮/结果）

- 节点 `data.status`：`INPROGRESS / FINISHED / ERROR / STOPPED / TERMINATED / TIMEOUT`（`ExecutionState`），前端据此渲染徽章（见 2.1）。
- **实时高亮**：执行器每完成一个节点，通过 SSE 推送 `streamNextAgentFlowEvent(chatId, { nodeId, nodeLabel, status })`，前端更新节点状态徽章；整图进度用 `streamAgentFlowExecutedDataEvent` 推送执行记录数组。
- **执行记录**：`agentFlowExecutedData[]` = `{ nodeId, nodeLabel, data(节点返回的 input/output/state/error), previousNodeIds, status }`，持久化到 `Execution` 表（`executionData` JSON、`state`、`sessionId`），UI 有 executions 详情页（`views/agentexecutions/`，可回放每个节点的 input/output）。
- **错误传播**：节点异常 → 记录 ERROR（或 TERMINATED，若是 Abort）→ 抛错终止整个 flow → SSE 推最终状态。
- **流式输出**：LLM/Agent 结果经 `streamTokenEvent` 逐字推送；`streamUsedToolsEvent / streamSourceDocumentsEvent / streamArtifactsEvent` 推结构化结果。

## 3.4 属性面板（右侧配置）

- 双击节点打开 **`EditNodeDialog`**（不是固定侧栏，是模态对话框）：内容由 `data.inputParams`（`INodeParams[]`，已过滤 `hidden` 项）驱动渲染；字段类型对应 `NodeParamsType`：`string / number / boolean / password / json / code / options / multiOptions / asyncOptions / datagrid / file / folder / tabs` 等。
- `show/hide` 条件显隐：`show: { 'conditions[$index].type': 'string' }` 这类路径表达式在**服务端 initNode 时**就求值（`showHideInputParams`），`$index` 用于数组元素级联；前端只渲染 `display !== false` 的字段。
- `asyncOptions` + `loadMethod`：服务端调用节点的 `loadMethods[methodName]`（如 `listFlows`、`listRuntimeStateKeys`）动态拉取下拉项，request body 带 `previousNodes / currentNode`（可实现级联依赖）。
- `acceptVariable: true` 的字段允许输入 `{{ }}` 变量（前端有变量提示下拉）。
- 另有一个「节点信息」Dialog（`NodeInfoDialog`）展示节点的描述/文档/输入输出 schema。

## 3.5 节点库（面板分类搜索）

- `AddNodes.jsx`（`views/canvas/AddNodes.jsx`，37KB）：画布左上角展开的节点面板，数据来自 `nodesApi.getAllNodes`（`/api/v1/node-types`，返回 `nodesPool.componentNodes` 全量节点，服务端可按 category 过滤：`getAllNodesForCategory`）。
- 节点按 `category` 分组展示（Chat Models / Agents / Tools / Utility…），Agentflow V2 节点归在 `Agent Flows` 类别；有搜索框按 label/name 过滤；拖出即建节点（onDrop 流程见 2.4）。
- 面板也能展示市场模板（Marketplace）与 AI 生成 flow（`generateAgentflowv2`：LLM 直接产出 nodes/edges JSON）。

---

# 4. 数据模型与核心架构

## 4.1 Flow JSON 数据结构（已核实 Canvas.jsx 保存逻辑与 agentflowv2Generator.ts）

```jsonc
{
  "nodes": [
    {
      "id": "conditionAgentflow_0",            // getUniqueNodeId 生成
      "type": "agentFlow",                     // 'agentFlow' | 'iteration' | 'stickyNote'
      "position": { "x": 100, "y": 200 },
      "width": 300, "height": 250,             // React Flow 测量值
      "parentNode": "iterationAgentflow_1",    // 迭代容器内的子节点
      "extent": "parent",                      // 子节点限定在父内拖动
      "data": {
        "label": "Condition",
        "name": "conditionAgentflow",          // 组件注册名（type→构造器映射的 key）
        "version": 1.0,
        "category": "Agent Flows",
        "color": "#FFB938",
        "icon": "conditionAgentflow",
        "inputs": { "conditions": [...] },     // 用户配置值（默认值预填）
        "inputParams": [...],                  // 可编辑字段 schema（show/hide 已求值）
        "inputAnchors": [...],                 // 可连线的输入锚点 schema
        "outputs": {},
        "outputAnchors": [ { "id": "…-output-0", "label": "0", "name": "0" }, … ],
        "credential": "",
        "status": "FINISHED"                   // 运行时状态，保存时清空
      }
    }
  ],
  "edges": [
    {
      "id": "conditionAgentflow_0-…-0-…-llmAgentflow_1-…",
      "type": "agentFlow",
      "source": "conditionAgentflow_0",
      "sourceHandle": "…output-0",             // condition 的 'true'→'0' 归一化
      "target": "llmAgentflow_1",
      "targetHandle": "…",
      "data": { "sourceColor": "#FFB938", "targetColor": "#64B5F6", "edgeLabel": "0", "isHumanInput": false }
    }
  ],
  "viewport": { "x": 0, "y": 0, "zoom": 1 }
}
```

## 4.2 节点定义 schema（INode 系接口，packages/components/src/Interface.ts 已核实）

```ts
interface INode extends INodeProperties {           // 一个节点 = 一个类实例
    credential?: INodeParams                         // 凭证字段（如 executeFlow 的 chatflowApi）
    inputs?: INodeParams[]                           // 配置字段 schema
    output?: INodeOutputsValue[]                     // 输出锚点 schema
    loadMethods?: { [key: string]: (nodeData, options?) => Promise<INodeOptionsValue[]> }
    init?(nodeData, input, options?): Promise<any>   // 初始化（模型实例等）
    run?(nodeData, input, options?): Promise<any>    // 执行函数
}
interface INodeProperties {
    label: string; name: string; type: string; icon: string; version: number
    category: string                                 // 'Agent Flows' 等分组
    baseClasses: string[]                            // 类型标记（如 [this.type]）
    tags?: string[]; description?: string; color?: string
    badge?: string; deprecateMessage?: string
    hideOutput?: boolean; hideInput?: boolean
}
interface INodeParams {                              // 单个配置字段
    label: string; name: string; type: NodeParamsType | string
    default?: …; options?: INodeOptionsValue[]; array?: INodeParams[]  // datagrid 子项
    show?: INodeDisplay; hide?: INodeDisplay         // 条件显隐（支持 $index 路径）
    acceptVariable?: boolean; loadMethod?: string; optional?: boolean
    credentialNames?: string[]; rows?: number; placeholder?: string; …
}
interface INodeData extends INodeProperties {        // 画布节点 data 的运行时形态
    id: string
    inputs?: ICommonObject                           // 用户配置值（默认值预填）
    outputs?: ICommonObject
    inputAnchors: INodeParams[]; inputParams: INodeParams[]; outputAnchors: INodeParams[]  // server 端 INodeData 扩展
    credential?: string; instance?: any; loadMethod?: string
}
```

**序列化要点**：组件库的 schema（inputs/outputs 数组）与画布实例 data（inputs 对象 + anchors 数组）是**两套形态**，`initNode()`（components 侧与 ui 的 genericHelper.js 各有一份）负责转换：`inputs[]` → 默认值对象 `inputs` + `inputParams`（可编辑字段）+ `inputAnchors`（连线字段）；`outputs[]` → `outputAnchors`（`${nodeId}-output-${index}`）。保存时只存实例形态，加载时按 `name` 找到组件 schema 再校验/升级（`updateOutdatedNodeData`）。

## 4.3 关键源码文件路径（均已核实存在）

```
packages/components/src/Interface.ts               # INode/INodeParams/INodeData/ICondition 等核心类型
packages/components/nodes/agentflow/               # Agentflow V2 全部控制节点
  ├─ Condition/Condition.ts   Iteration/Iteration.ts   Loop/Loop.ts
  ├─ ExecuteFlow/ExecuteFlow.ts   HumanInput/HumanInput.ts
  ├─ Agent/Agent.ts(72KB)   Tool/Tool.ts   LLM/LLM.ts   Retriever/Retriever.ts
  ├─ Start/Start.ts   DirectReply/DirectReply.ts   CustomFunction/CustomFunction.ts
  ├─ HTTP/HTTP.ts   StickyNote/StickyNote.ts   ConditionAgent/ConditionAgent.ts
  └─ utils.ts  # updateFlowState 等共享工具
packages/components/src/agentflowv2Generator.ts   # LLM 生成 flow JSON（nodes/edges schema 参照）
packages/components/src/index.ts                  # 包导出入口
packages/server/src/utils/buildAgentflow.ts       # ★ Agentflow V2 执行引擎（99KB）
packages/server/src/utils/buildChatflow.ts        # Chatflow（DAG）执行引擎
packages/server/src/services/nodes/index.ts       # 节点注册表 API（getAllNodes/getNodeByName/node-icon/loadMethods）
packages/server/src/services/predictions/index.ts # prediction 入口
packages/server/src/NodesPool.ts                  # 启动时扫描加载全部组件节点
packages/server/src/Interface.ts                  # IReactFlowNode/IReactFlowEdge/IReactFlowObject/ExecutionState 等
packages/ui/src/views/agentflowsv2/               # ★ Agentflow V2 画布
  ├─ Canvas.jsx (nodeTypes/edgeTypes/onConnect/拖放/保存)   AgentFlowNode.jsx (节点渲染)
  ├─ IterationNode.jsx (内嵌 React Flow 的迭代容器)        AgentFlowEdge.jsx (自定义边)
  ├─ ConnectionLine.jsx  EditNodeDialog.jsx  StickyNote.jsx  MarketplaceCanvas.jsx
packages/ui/src/views/canvas/                     # Chatflow 画布（CanvasNode.jsx / NodeInputHandler.jsx / AddNodes.jsx）
packages/ui/src/utils/genericHelper.js            # initNode / isValidConnectionAgentflowV2 / getUniqueNodeId 等
packages/ui/src/store/constant.js                 # AGENTFLOW_ICONS（15 个节点的图标+颜色）
packages/ui/src/store/context/ReactFlowContext.js # flowContext（画布实例共享）
```

## 4.4 执行模型（后端如何处理 condition/iteration/execute flow）

以 `packages/server/src/utils/buildAgentflow.ts` 为准（已核实）：

1. **建图**：`constructGraphs()` 从 flowData 的 nodes/edges 构建**正向图 `graph`**（nodeId → 后继 ids）与**反向图 `reversedGraph`**（nodeId → 前驱 ids，用于执行记录 `previousNodeIds` 与依赖等待）。
2. **调度**：维护 `nodeExecutionQueue`（待执行队列，每项 `{ nodeId, data, inputs }`）与 `waitingNodes: Map<nodeId, IWaitingNode>`。`IWaitingNode = { nodeId, receivedInputs: Map, expectedInputs: Set, isConditional: boolean, conditionalGroups: Map<string, string[]> }`——**多输入合并等待**：一个节点只有收到全部前驱输出（或所在条件分支组命中）才出队执行。
3. **执行**：`executeNode()` 内 `resolveVariables()` 把 `data.inputs` 里的 `{{ }}` 引用替换为运行值（`agentFlowExecutedData` 查前序输出、`agentflowRuntime.state` 查 `$flow.state`、`iterationContext.value` 查 `$iteration`、`loopCounts` 查 `$loopCount`）；然后 `import(nodeInstanceFilePath)` + `new nodeModule.nodeClass()` + `nodeInstance.run(nodeData, input, options)`；`options.agentflowRuntime = { state, chatHistory, form, webhook }` 是**贯穿全图的共享执行上下文**（节点返回的 `state` 会回写）。
4. **分支**：`processNodeOutputs()` 读 `nodeResult`——Condition 节点返回的 `output.conditions` 里带 `isFulfilled`，据此决定激活 `0` 还是 `1` 输出边（对应 `sourceHandle`）；Human Input 按 `proceed/reject`（`IHumanInput`）选择路径；Condition Agent 按 LLM 命中的 scenario 选择对应锚点。未命中的分支被跳过（不入队）。
5. **循环**：Loop 节点把控制流**回跳**到 `loopBackTo` 指定的已执行节点（`loopCounts` Map 计数，超 `MAX_LOOP_COUNT`（默认 10）报错）。
6. **迭代**：Iteration 节点出队后，执行器以 `isRecursive=true` + `iterationContext` 逐项重新调度容器内子图（子节点 `parentNode === iterationNode.id` 归组），每项结束后汇总。
7. **子流程**：Execute Flow 节点在 `run()` 里直接 `POST /api/v1/prediction/{flowId}` 调目标 flow（可带 `overrideConfig`），结果作为本节点 output；目标 flow 是 `AGENTFLOW` 类型时由 `executeAgentFlow` 递归执行（`isRecursive` 标记避免重复持久化）。
8. **记录与状态**：每节点完成推 `agentFlowExecutedData.push({ nodeId, nodeLabel, data, previousNodeIds, status })`，经 SSE 实时同步前端；全部完成后写 `Execution` 表（state 汇总：有 TERMINATED→TERMINATED、有 ERROR→ERROR、有 STOPPED→STOPPED，否则 FINISHED）；最终文本取最后一个节点 output 的 `content`。

> Chatflow（DAG）执行模型是另一套更简单的：`buildChatflow.ts` 用 `constructGraphs` + BFS 深度队列（`INodeQueue { nodeId, depth }`）从起始节点逐层执行到 ending 节点，无 condition/iteration。

---

# 5. 可以学习复用之处

**① 控制节点设计与执行语义（最值得抄）**
- 学到：控制节点是**普通节点 + 执行器特殊处理**的组合——Condition 节点自己算 `isFulfilled`，但「走哪条边」由执行器 `processNodeOutputs` 决定；Iteration/Loop 节点自身 `run()` 很薄（Iteration 只解析数组），真正循环语义在引擎里。节点 schema 与引擎解耦，新增控制节点不用改引擎（除非新语义）。
- 怎么用：nodeflow-ui 把「节点声明（inputs/outputs schema + run）」与「执行器（调度、分支、循环、状态）」分层；控制节点只需声明多输出锚点与返回分支判定数据，引擎统一解释。

**② 子流程复用**
- 学到：两个层次——Execute Flow 用**flow ID 引用 + HTTP/递归调用 + Override Config**实现跨 flow 复用（甚至跨实例 Base URL）；Iteration 用**容器节点 + parentNode 子图**实现 flow 内局部子流程。
- 怎么用：先做「容器节点 = 嵌套子图 + 边界内投放 + extent: 'parent'」；再做「子流程节点 = 按 ID 加载另一个 flow 并执行」；两者共用一份「子图执行器」（`isRecursive` 标记防重复记账）。

**③ 节点渲染**
- 学到：一种节点组件 + `data.name` 分发（图标表 `AGENTFLOW_ICONS`、主题色、字段摘要行），而不是每类节点写一个组件；状态徽章、NodeToolbar、版本警告都是通用叠加层；输出锚点按高度均分 + `useUpdateNodeInternals()`。
- 怎么用：nodeflow-ui 维护「name → { 图标, 颜色, 类别 }」注册表；渲染组件按 `data.inputs` 自动生成摘要；多输出锚点动态布局复用「均分 + 重测」方案。

**④ 图模型与序列化**
- 学到：持久化只存「实例形态」（`toObject()`：nodes/edges/viewport），schema 由组件注册表提供；加载时按 `name` 反查 schema 并做**版本升级**（`updateOutdatedNodeData` 保留已配置值）。
- 怎么用：flow JSON 双形态（schema 与实例）分离 + `name` 作为 type→构造器映射 key + version 字段驱动迁移。

**⑤ 扩展机制（自定义节点包）**
- 学到：`components` 是独立 npm 包（flowise-components），节点 = 单个文件 + `module.exports = { nodeClass }`，服务端启动时 `NodesPool` 扫描注册、前端 `/api/v1/node-types` 拉 schema 渲染面板——**新增节点 = 加一个文件，前后端零改动**（schema 驱动一切）。
- 怎么用：nodeflow-ui 的节点插件协议：每个插件导出 `nodeClass`（含 schema 与 run），宿主自动注册到节点库与执行器。

---

# 6. node 实现思路模板

> 以下骨架以 Flowise 真实 API/概念为参照（INode/INodeParams/INodeData/inputParams/inputAnchors/outputAnchors/agentflowRuntime/processNodeOutputs/loadMethods），给出 nodeflow-ui 自定义节点的 TypeScript 签名级模板。

## 6.1 ① Node 定义（INode schema、类别注册）

```ts
// 参照 Flowise INode / INodeProperties / INodeParams（packages/components/src/Interface.ts）
export interface INodeProperties {
    label: string          // 画布显示名
    name: string           // 注册名（type→构造器映射 key，如 'conditionAgentflow'）
    type: string           // 语义类型（如 'Condition'）
    icon: string           // 图标 key / svg 路径
    version: number        // schema 版本（驱动画布升级）
    category: string       // 节点库分组：'Agent Flows' | 'Chat Models' | 'Tools' | ...
    baseClasses: string[]  // 类型标记（如 [this.type]）
    color?: string         // 主题色（连线渐变/节点底色）
    hideInput?: boolean; hideOutput?: boolean
    description?: string
}
export type NodeParamsType = 'string'|'number'|'boolean'|'options'|'multiOptions'|'asyncOptions'|'json'|'code'|'datagrid'|'password'|'file'|'tabs'
export interface INodeParams {          // 配置字段 schema（→ inputParams/inputAnchors）
    label: string; name: string; type: NodeParamsType | string
    default?: unknown; options?: { label: string; name: string; description?: string }[]
    array?: INodeParams[]               // datagrid/数组字段的子项 schema
    show?: Record<string, unknown>; hide?: Record<string, unknown>  // 条件显隐，支持 'arr[$index].type' 路径
    acceptVariable?: boolean            // 允许 {{ }} 变量
    loadMethod?: string                 // asyncOptions 动态加载
    optional?: boolean; rows?: number; placeholder?: string
}
export interface INodeOutputsValue { label: string; name: string; description?: string; hidden?: boolean; isAnchor?: boolean }

// 节点实现 = 一个类（构造器声明 schema，run 实现执行），与 Flowise 的 module.exports = { nodeClass } 对齐
export class MyConditionNode implements INode {
    label = 'Condition'; name = 'myCondition'; version = 1.0
    type = 'Condition'; category = 'Control'; baseClasses = ['Condition']; color = '#FFB938'
    inputs: INodeParams[] = [ /* 见 6.2 */ ]
    output: INodeOutputsValue[] = [
        { label: '0', name: '0', description: 'Condition 0' },
        { label: '1', name: '1', description: 'Else' }
    ]
    async run(nodeData: INodeData, input: string, options: RunOptions): Promise<NodeResult> { /* 见 6.3 */ }
}

// 类别注册：宿主收集所有 nodeClass（扫描目录 / 插件清单），生成：
//   componentNodes: Record<name, INode>     （服务端执行与 /api/v1/node-types 共用）
//   nodeTypes: Record<type, ReactComponent> （前端渲染，'agentFlow' | 'iteration' | ...）
//   nodePalette: { category: string; nodes: INode[] }[]  （节点库分组）
```

## 6.2 ② 端口 / Handle（inputs/outputs、动态）

```ts
// 数据形态一：schema（组件侧）
inputs: INodeParams[] = [
    { label: 'Conditions', name: 'conditions', type: 'datagrid', acceptVariable: true,
      default: [{ type: 'string', value1: '', operation: 'equal', value2: '' }],
      array: [ /* 子字段：type(options) → value1/operation/value2，带 show/hide 级联 */ ] },
    { label: 'Input', name: 'input', type: 'string', acceptVariable: true, rows: 4 }
]
// 数据形态二：画布实例（宿主 initNode 负责转换，参照 Flowise initNode）
//   inputs: { conditions: [...], input: '' }            ← 默认值对象（用户配置）
//   inputParams: INodeParams[]                          ← 可编辑字段（属性面板渲染）
//   inputAnchors: INodeParams[]                         ← 可连线字段（变量引用来源）
//   outputAnchors: { id: `${nodeId}-output-${i}`, label, name }[]  ← 渲染输出 Handle

// 前端渲染（参照 AgentFlowNode.jsx）：
//   输入：<Handle type="target" position={Position.Left} id={nodeId} />（hideInput 时不渲染）
//   输出：outputAnchors.map((a, i) => (
//     <Handle type="source" position={Position.Right} id={a.id}
//             style={{ top: calcAnchorY(i, anchors.length, clientHeight) }} />))
//   动态锚点布局后调用 useUpdateNodeInternals() 重测 Handle 边界（必须，否则连线挂点错位）
// 连线合法性：onConnect 前过 isValidConnection(params, nodes)（目标类型/循环/分支约束），不合法 return
```

## 6.3 ③ 数据流（执行上下文、控制流分支）

```ts
// 执行上下文（参照 buildAgentflow.ts 的 agentflowRuntime）
interface AgentflowRuntime {
    state: Record<string, unknown>        // $flow.state：Start 声明键，节点 run 后回写
    chatHistory: Message[]                // 运行期对话历史
    form?: Record<string, unknown>        // Start form 输入
    iterationContext?: { value: unknown } // 当前迭代项（Iteration 容器内）
    loopCounts?: Map<string, number>      // Loop 回跳计数
}
interface RunOptions {
    agentflowRuntime: AgentflowRuntime
    previousNodes: INodeData[]            // 供 loadMethod 级联
    isLastNode?: boolean; sseStreamer?: SseStreamer; appDataSource?: DataSource
}
interface NodeResult {                    // 每个节点 run 的返回契约
    id: string; name: string
    input: Record<string, unknown>        // 执行入参（用于记录/回放）
    output: Record<string, unknown>       // 供后继节点 {{ nodeId.output.* }} 引用
    state?: Record<string, unknown>       // 回写共享状态
    chatHistory?: Message[]; error?: { name: string; message: string }
}

// 控制节点 run 范式（以 Condition 为例，参照 Condition.ts）：
async run(nodeData: INodeData, _: string, options: RunOptions): Promise<NodeResult> {
    const state = options.agentflowRuntime.state
    const conditions = normalize(nodeData.inputs.conditions)   // string → JSON.parse
    for (const c of conditions) {                              // 顺序求值
        c.isFulfilled = compare(c.type, resolveVar(c.value1, state), c.operation, resolveVar(c.value2, state))
        if (c.isFulfilled) break
    }
    if (!conditions.some(c => c.isFulfilled)) conditions.push({ isFulfilled: true }) // 落到 Else
    return { id: nodeData.id, name: this.name, input: { conditions }, output: { conditions }, state }
}

// 宿主执行器分支逻辑（参照 processNodeOutputs）：
//   1) 节点完成后读 result.output 中的分支标记（isFulfilled / scenario 命中 / humanInput.proceed|reject）
//   2) 由 graph 找后继边，过滤未命中分支的边（按 sourceHandle 匹配）
//   3) 命中节点的后继入 nodeExecutionQueue；多输入节点在 waitingNodes 收齐所有前驱输出才出队
//   4) Iteration：命中后以 isRecursive + iterationContext 重新调度 parentNode 子图；Loop：回跳 loopBackTo
// 变量解析（宿主统一做，参照 resolveVariables）：正则 /{{(.*?)}}/g 替换
//   {{ nodeId.output.path }} → agentFlowExecutedData 查前序输出；{{ $flow.state.k }} → runtime.state
//   {{ $iteration }} / {{ $vars.* }} / {{ $form.* }} / {{ $loopCount }} / {{question}}
```

## 6.4 ④ 渲染（自定义节点组件）

```tsx
// 一个通用节点组件 + name 分发（参照 AgentFlowNode.jsx，避免每类节点一套组件）
export const FlowNode = memo(({ data }: { data: NodeData }) => {
    const { icon, color } = nodeMeta[data.name]          // name → { icon, color } 注册表（AGENTFLOW_ICONS 模式）
    return (
        <div onMouseEnter={...} onMouseLeave={...}>
            <NodeToolbar> {/* 复制/删除/信息按钮 */} </NodeToolbar>
            {data.status && <StatusBadge status={data.status} error={data.error} />}  {/* INPROGRESS/ERROR/FINISHED… */}
            <Card sx={{ borderColor: stateColor(data.selected, hovered, color), bgcolor: tint(color) }}>
                {!data.hideInput && <Handle type="target" position={Position.Left} />}
                <IconBox color={color} icon={icon} />        {/* 50px 主题色图标块 */}
                <Typography>{data.label}</Typography>
                <FieldSummary data={data} />                {/* inputs 摘要：模型/工具小图标行 */}
                {data.outputAnchors.map((a, i) => <OutputHandle key={a.id} ... />)}
            </Card>
        </div>
    )
})
// 特殊容器节点（Iteration 模式）：卡片内嵌 <ReactFlow> 子画布 + NodeResizer（minWidth/minHeight），
// 子节点经 parentNode 挂入；禁止嵌套与特定节点类型（如 Human Input）。
```

## 6.5 ⑤ 交互（连线起连 / 校验）

```ts
// 起连：onConnect(params) → 校验 → 构造边数据
const onConnect = (params) => {
    if (!isValidConnection(params, reactFlowInstance)) return
    const sourceName = params.sourceHandle.split('_')[0]
    const edgeLabel = branchLabel(sourceName, params.sourceHandle)  // condition→'0'/'1'；humanInput→'proceed'/'reject'
    const newEdge = {
        ...params,
        type: 'agentFlow',
        id: `${params.source}-${params.sourceHandle}-${params.target}-${params.targetHandle}`,
        data: {
            sourceColor: nodeMeta[sourceName]?.color,
            targetColor: nodeMeta[targetName]?.color,
            edgeLabel,
            isHumanInput: sourceName === 'humanInput'
        }
    }
    setEdges(eds => addEdge(newEdge, eds))
}
// 校验要点（参照 isValidConnectionAgentflowV2）：目标节点存在且非自身、source 只能连 target、
// 分支源输出编号与目标输入匹配、不允许环（Loop 节点除外，它显式回跳）。
// 拖放建节点：onDrop → project() 换算坐标 → getUniqueNodeId/getUniqueNodeLabel → initNode(schema, id) →
// 落入迭代容器边界内则设 parentNode（并拒绝嵌套 iteration / humanInput）。
// 自定义连线预览：connectionLineComponent（跟随源节点色，参照 ConnectionLine.jsx）。
```

## 6.6 ⑥ 序列化（flow JSON、type→构造器映射）

```ts
// 保存（参照 Canvas.jsx handleSaveFlow）：
function serializeFlow(instance): string {
    const nodes = instance.getNodes().map(n => ({
        ...n,
        data: { ...clone(n.data), selected: false, status: undefined }   // 清理运行时字段
    }))
    const flowData = JSON.stringify({ ...instance.toObject(), nodes })   // { nodes, edges, viewport }
    return flowData                                                      // 存库（ChatFlow.flowData 字符串）
}
// 加载：
function deserializeFlow(flowData: string): { nodes; edges } {
    const { nodes, edges } = JSON.parse(flowData)
    nodes.forEach(n => {
        const schema = componentNodes[n.data.name]                       // type→构造器映射（name 为 key）
        if (schema.version > n.data.version) n.data = upgradeNodeData(schema, n.data)  // 版本升级保留配置
    })
    return { nodes, edges }
}
// type→构造器映射（参照 nodeTypes/edgeTypes 注册）：
const nodeTypes = { agentFlow: FlowNode, iteration: IterationNode, stickyNote: StickyNote }
const edgeTypes = { agentFlow: FlowEdge }
// 服务端（参照 NodesPool）：扫描节点目录 → 收集 { name: nodeClass } → 供
//   /api/v1/node-types（面板）、node-icon/{name}（图标）、prediction（执行 import(nodeInstanceFilePath)）使用
```

---

# 信息来源（均已核实）

- GitHub README（license Apache-2.0、模块结构、安装）：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/README.md
- 官方文档首页（三大 Builder、能力矩阵）：https://docs.flowiseai.com/
- Agentflow V2 文档（全部控制节点参考 + Flow State 详解）：https://docs.flowiseai.com/using-flowise/agentflowv2
- GitHub 仓库页面（Stars 55.2k / Forks 24.9k）：https://github.com/FlowiseAI/Flowise
- Stars badge API：https://img.shields.io/github/stars/FlowiseAI/Flowise.json
- 核心类型 INode/INodeParams/INodeData/ICondition：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/components/src/Interface.ts
- 控制节点源码：`packages/components/nodes/agentflow/{Condition,Iteration,ExecuteFlow,Agent,Tool,LLM,Start,HumanInput,DirectReply,CustomFunction,Loop,Retriever,HTTP,StickyNote,ConditionAgent}/…ts`
- 执行引擎：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/server/src/utils/buildAgentflow.ts
- Chatflow 执行引擎：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/server/src/utils/buildChatflow.ts
- 服务端类型：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/server/src/Interface.ts ｜ 入口：…/packages/server/src/index.ts
- 节点服务 API：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/server/src/services/nodes/index.ts
- 前端画布（Agentflow V2）：`packages/ui/src/views/agentflowsv2/{Canvas,AgentFlowNode,IterationNode,AgentFlowEdge}.jsx`（raw.githubusercontent.com）
- 节点 schema 生成/连线校验工具：`packages/ui/src/utils/genericHelper.js`；图标/颜色注册表：`packages/ui/src/store/constant.js`
- 前端依赖（reactflow@^11.5.6、React 18、MUI 5）：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/ui/package.json
- 仓库文件树（jsdelivr）：https://data.jsdelivr.com/v1/packages/gh/FlowiseAI/Flowise@main
- LLM 生成 flow JSON（nodes/edges schema 佐证）：https://raw.githubusercontent.com/FlowiseAI/Flowise/main/packages/components/src/agentflowv2Generator.ts
