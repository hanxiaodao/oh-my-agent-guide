# Stanford CS329Z Lecture 5 学习文档：DSPy vs. LangGraph（智能体框架与工程编排）

## 课程元信息

* **课程名称**：CS329Z: Engineering AI Agents（Stanford University）  
* **讲次主题**：Lecture 5 — DSPy vs. LangGraph: AI Agent Frameworks Explained  
* **主讲人**：Michael Ryan（斯坦福大学计算机系博士生，DSPy 核心贡献者）  
* **视频链接**：[DSPy vs. LangGraph: AI Agent Frameworks Explained (YouTube)](http://www.youtube.com/watch?v=q0Q-Hy8TTps)  
* **课程主页**：[cs329z.stanford.edu](https://cs329z.stanford.edu/)

### 本讲核心主线 [00:00:05]

如同 PyTorch 将手写反向传播抽象为 `loss.backward()`，智能体框架将提示词拼接、状态流转、工具重试与可观测性抽象为可复用的工程组件。本讲围绕**自主性光谱（Models → Workflows → Agents）**，通过同一日历邮件处理任务的实战代码对比 **DSPy** 与 **LangGraph**，盘点主流开源 Agent Harness，介绍以 Temporal 为代表的持久化编排与可观测性工具（MLflow / LangSmith / Langfuse），并总结一线工程最佳实践。

## 一、智能体工程的三大支柱与自主性光谱 [00:02:52]

### 1.1 "搭建"vs."工程化"AI 系统

仅写代码调通一个 Agent 只是"搭建（Building）"；真正的**工程化（Engineering）**必须同时具备三大支柱：

* **System（系统本体）**：模型、工作流或智能体代码。  
* **Data（数据资产）**：训练/验证样本、运行轨迹（Rollouts）、人类反馈。  
* **Evaluation & Metrics（评测与指标）**：精确匹配、通过率、LLM-as-a-Judge、成本与延迟。

### 1.2 自主性光谱与框架版图 [00:04:21]

核心分野在于**控制流（Control Flow）掌握在谁手中**：

* **Models（模型层）**：单次调用（OpenAI / Anthropic API、LiteLLM）。  
* **Workflows / Compound AI Systems（工作流层）**：控制流写在**人类代码**中（分支、循环、路由明确可控），模型只是被调用的组件。代表框架：**DSPy、LangGraph**。  
* **Agents（智能体层）**：控制流交给**大模型自身**，由模型自主决定调用哪些工具、循环几步、何时停止。代表：各类开源 Agent Harness（以及 DSPy/LangGraph 内置的 Agent 模块）。  
* **横切保障层** [00:08:13]：  
  * **可观测性（Observability）**：记录轨迹、报错、Token 耗时并暴露给开发者排查（MLflow、LangSmith、Langfuse）。  
  * **可靠性/持久化编排（Reliability / Durable Execution）**：不仅记录，更在节点崩溃或限流时自动重试与断点续跑（Temporal）。

## 二、DSPy 深度解析：用编程与优化替代手写 Prompt [00:09:11]

DSPy 的核心哲学是**"编程而非提示（Programming, not prompting）"**，围绕三大核心抽象展开：

* **Signatures（签名）** [00:10:57]：  
  * 声明式定义模型的输入与输出契约（如 `email -> event_name, date, start_time, duration`），支持 Python 强类型（`Literal`、`float`、`datetime`、`Optional`）与字段描述；类文档字符串（Docstring）作为系统指令。  
  * 底层由确定性的 **Adapters（适配器）** 自动将签名编译为 Prompt 并解析校验输出（默认 Chat Adapter 失败后自动降级至 JSON Adapter 兜底）[00:13:00]。  
* **Modules（模块）** [00:20:15]：  
  * 定义完成签名契约的推理策略，如 `dspy.Predict`、`dspy.ChainOfThought`（自动在最终输出前插入 `reasoning` 字段）、`dspy.BestOfN`，以及内置智能体模块 **`dspy.ReAct`**（仅需一行代码传入工具函数列表即可构建 Agent）与 **`dspy.RLM`**（递归语言模型，将超长收件箱放入代码环境执行变量检索）[00:36:11]。  
  * 借鉴 PyTorch 风格，可通过继承 `dspy.Module` 并在 `forward()` 中用原生 Python 编排多步调用与条件判断。  
* **Optimizers（优化器）** [00:26:31]：  
  * 给定标注数据集（严格划分 Train / Dev / Test 防止过拟合）与自定义评测函数（可返回分数及文本错误反馈），由优化器（如 GEPA）自动迭代改写提示词指令或筛选 Few-shot 样本。  
  * **课堂实测效果**：在邮件日程提取任务上，小模型 Gemma 3 12B 原始准确率仅 **55%**；经 GEPA 优化器自动重写指令后，在测试集上准确率直接跃升至 **100%**，媲美大模型 [00:30:35]。

## 三、LangGraph 深度解析：基于状态机的图编排 [00:42:21]

LangGraph 将工作流与智能体建模为显式的**有向状态图（State Machine）**：

* **Shared State（共享状态）**：贯穿全图的数据结构（如包含 `email`、`details`、`emoji`、`status` 或 `messages` 历史），所有节点从中读取并按字段增量更新。  
* **Nodes（节点）**：普通 Python 函数，每个节点可自由调用不同模型（如绑定 `with_structured_output`）或外部 API。  
* **Edges & Conditional Edges（普通边与条件边）** [00:47:48]：固定流向使用普通边；动态分支通过定义路由函数（如检查是否成功提取到日程，有则路由至 `pick_emoji`，无则直接路由至 `END`）实现。  
* **构建 Agent** [00:51:26]：通过 `create_agent`（底层构成 `Model ⇄ Tools` 条件循环图）快速搭建，复杂多步扩展可结合 `deepagents` 包。

### DSPy vs. LangGraph 核心对比与组合使用 [00:50:07]

| 对比维度 | DSPy | LangGraph |
| :---- | :---- | :---- |
| **核心抽象** | Signatures \+ Modules \+ Optimizers（原生 Python 控制流） | State \+ Nodes \+ Edges（显式状态机图） |
| **最大优势** | **声明式接口 \+ 自动化 Prompt/权重优化**，极易切换底座模型并系统提分 | **显式状态管理、图可视化、重试与分布式节点编排**，贴合复杂生产流水线 |
| **能否组合？** | **完全互补**：可将经过 DSPy 优化的高精度模块封装为 LangGraph 中的单个 Node，兼得自动优化与强健图编排 [00:50:42] | **完全互补**：可将经过 DSPy 优化的高精度模块封装为 LangGraph 中的单个 Node，兼得自动优化与强健图编排 [00:50:42] |

## 四、主流开源 Agent Harness 对比 [00:55:40]

Agent Harness 是包裹在 LLM 外围的工具、记忆与上下文循环框架。不同 Harness 在极简性、状态保持与生态复杂度上做出截然不同的权衡：

| 开源 Harness | 工具集与执行方式 | 上下文与记忆管理 | 核心特点 |
| :---- | :---- | :---- | :---- |
| **mini-SWE-agent** [00:57:02] | 仅暴露 Bash；每次调用通过 `subprocess.run` 启动无状态新终端 | 线性追加历史，无复杂压缩 | 极简设计，规避持久化 Shell 状态污染，适合标准评测 |
| **OpenHands** [00:58:01] | 持久化终端（Stateful Shell）+ 丰富插件工具 | **事件流（Event Stream）**：记录每步事件并按需重建上下文 | 工程完备，内置死循环检测与熔断机制 |
| **Pi Agent** [00:58:29] | 极简 4 工具，无权限弹窗 | **树形历史结构（Tree）**，支持回溯分叉 | 极简高扩展，在 Terminal-Bench 多款模型上表现优异 |
| **OpenClaw** [00:58:43] | 本地常驻个人助手，每 30 分钟定时自唤醒 | 基于 Markdown 文件构建身份与每日夜间记忆整理 | 面向个人终端的长运行常驻范式 |
| **Meta-Harness（前沿研究）** [00:59:58] | 让 LLM 根据下游评测指标**自己编写并迭代专属 Harness 代码与工具** | 演化式探索 | 展示了脚手架自动演进的潜力（需警惕针对单一基准过拟合） |

## 五、持久化编排（Temporal）与可观测性栈 [01:02:21]

随着智能体执行的任务时长从几分钟迈向数小时甚至数天，基础设施的崩溃恢复成为刚需：

* **Temporal（持久化执行引擎）** [01:03:16]：  
  * 将易失败的外部操作（如调用 LLM 或第三方 API）封装为 **Activities**，用 **Workflows** 编排其调用顺序，由 **Workers** 消费服务端任务队列执行，并完整持久化每一步执行历史与状态。  
  * **故障自愈**：当某个 Worker 偶发崩溃或 API 限流（例如 `pick_emoji` 连续失败 3 次）时，Temporal 自动按策略重试并从断点恢复，且提供清晰的时间线界面追踪每步耗时与重试日志 [01:05:12]。  
* **可观测性平台（MLflow / LangSmith / Langfuse）** [01:06:22]：追踪全链路 Trace、Token 消耗、延迟分布与在线评测分数，是定位多步复杂 Agent 隐蔽故障的必备工具。  
* **元智能体监控（Shepherd 研究）** [01:10:19]：引入独立 Meta-Agent 实时观测主 Agent 的工具调用，发现 Bug 时主动拦截、指导重试或分叉执行路径，显著提升编码基准通过率。

## 六、一线工程最佳实践与框架局限警示 [01:08:04]

* **保持简单（Keep it Simple）**：能用确定性 Workflow 解决的（如固定将邮件转日程），绝不强行上 Agent；若数据量充足且任务单一（如固定格式信息抽取），直接微调专用小模型往往比复杂多步链路更稳更便宜。  
* **面向失败与恢复设计**：强制记录全链路 Trace，设置超时、重试上限与 Token 预算；善用"将工具报错回传给模型自愈"的机制。  
* **一切决策基于专属业务 Eval**：不要盲目迷信通用刷榜指标（如开发日历助手却去追 SWE-bench 分数）；项目启动第一天就应构建覆盖边界与异常场景的领域评测集，驱动后续迭代与自动优化 [01:11:24]。  
* **警惕框架黑盒与依赖风险** [01:13:54]：框架抽象虽提升效率，但开发者仍必须"看懂底层 Prompt（Show me the prompt）"与执行原理，同时评估外部开源库 5–10 年的长期维护风险。

## 七、延伸复盘与架构思考题

* **DSPy \+ LangGraph 混合架构**：在你的后端 Agent 系统中，如果主流程已用 LangGraph 管理状态与并发节点，哪些关键子模块（如意图路由、结构化抽取、摘要压缩）适合引入 DSPy \+ GEPA 做离线自动化 Prompt 优化与小模型降本？  
* **持久化执行选型**：对比"自建 Redis Streams \+ MySQL 状态机 \+ Worker 解耦"与直接引入 **Temporal**，在团队规模、运维复杂度与长程任务断点续跑能力上各自有哪些取舍？  
* **可观测性落地**：在 Langfuse 等监控面板中，除了常规的延迟和 Token 费用，还应该自定义哪些业务级观测指标（如工具调用报错率、重试触发率、上下文截断频次）来提前预警线上退化？
