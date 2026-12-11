# Stanford CS329Z Lecture 15 学习文档：How Coding Agents Work（编程智能体与评测演进）

## 课程元信息

* **课程名称**：CS329Z: Engineering AI Agents（Stanford University）  
* **讲次主题**：Lecture 15 — How Coding Agents Work: SWE-agent & Claude Code  
* **主讲人**：John Yang（斯坦福大学计算机系博士生，SWE-bench、SWE-agent 核心作者，SWE-smith 第一作者）  
* **视频链接**：[Stanford CS329Z Lecture 15 (YouTube)](http://www.youtube.com/watch?v=kx6314HoVPI)  
* **推荐论文**：  
  * Yang et al., "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering," NeurIPS (2024)  
  * Wang et al., "OpenHands: An Open Platform for AI Software Developers," ICLR (2025)  
* **课程主页**：[cs329z.stanford.edu](https://cs329z.stanford.edu/)

### 本讲核心主线 [00:00:51]

本讲并非孤立地介绍单个工具，而是揭示**编程智能体（Coding Agents）、训练数据（Data）与评测基准（Evaluation）三者相互驱动的演进脉络**：为什么评测会从 HumanEval 演进到 SWE-bench 再到 Terminal-Bench，以及为什么智能体 Harness 经历了"从无到复杂防呆，再回归极简"的钟摆演化。

## 一、什么是编程智能体（Coding Agent）？ [00:04:21]

### 1.1 最简核心定义（MVP Definition）

* **ReAct 范式的终端实例化**：ReAct 本身是一个抽象概念框架（模型发出 Action → 环境返回 Observation）；**Coding Agent 本质上就是把 ReAct 实例化在命令行终端（CLI）中** [00:05:02]。  
  * **环境（Environment）**：命令行终端（通常运行在 Docker 沙箱容器内）。  
  * **行动（Action）**：模型发出 Bash 命令或工具指令。  
  * **观察（Observation）**：终端返回的标准输出（stdout / stderr）以及文件系统状态变化。  
* **任务边界的扩展** [00:05:48]：早期任务局限于函数补全或修复单元测试；但业界很快发现"终端 \+ 代码"这一设定极其通用，几乎任何数字任务（如在 ProgramBench 中从零复现 `ffmpeg` 等可执行程序行为）都可以装进终端环境交由 Coding Agent 解决。

## 二、历史演进：从程序合成到神经代码模型 [00:07:25]

用机器自动生成代码并非大模型时代的新想法，而是跨越 70 余年的持续探索：

| 发展阶段 | 代表方法与里程碑 | 核心机制与局限 |
| :---- | :---- | :---- |
| 符号程序合成（Program Synthesis） [00:10:41] | **演绎合成（Deductive）**：基于形式化规约与数学证明（如 Lean，适用于卫星等高可靠性领域）**归纳合成（Inductive）**：基于输入输出示例（如遗传编程、树/图空间迭代搜索） | 演绎合成能保证"可证明正确"，但编写形式化规约门槛极高；归纳合成受限于搜索空间爆炸 |
| 软件的自然性（2010s） [00:13:46] | *The Naturalness of Software*、Python/JS 普及 | 高级语言日益强调可读性与去样板化，提出"自然语言本身即可作为程序规约"的愿景 |
| 早期神经代码模型（2010s–2020） [00:15:11] | 代码分类/AST 预测、Code2Vec（代码向量检索）、NL2Bash（2018）、Fill-in-the-Middle（FIM）、CodeBLEU | 仍处于**单轮 Seq2Seq** 阶段，无环境交互闭环；评测主要依赖表面文本相似度（如 CodeBLEU） |

## 三、编程评测的三大范式跃迁（Evaluation Evolution） [00:20:55]

评测标准的每一次升级，都直接推动了下一代编程模型与智能体的诞生：

### 跃迁一：从表面文本相似度 → 执行验证（HumanEval, 2021） [00:22:11]

* **核心洞察**：代码相似度高不代表代码正确（例如阶乘函数中漏掉一个边界条件，CodeBLEU 得分很高但程序完全错误；Python 少一个冒号即彻底崩溃）。  
* **HumanEval 的两大贡献** [00:25:24]：  
  1. 全面转向**基于执行的评测（Execution-based Evaluation）**，用真实测试用例验证功能正确性。  
  2. 正式确立 **`pass@k` 指标** [00:26:34]：由于神经网络采样存在随机性，通过多次采样（如 100 次）并计算与顺序无关的 `pass@k` 概率，稳定度量模型在 K 次尝试内至少解出一次的能力。  
* **深层权衡：像人类一样写代码 vs. 只管通过测试** [00:23:48]：在强化学习（RL）压力下，纯结果导向有时会诱发异常行为（例如早期 Claude Code 倾向于大量堆砌 `try/except` 吞掉报错而非真正修复根因），如何在"人类可读的代码风格"与"解决目标问题"间取得平衡是长期议题。

### 跃迁二：从单轮生成 → 交互式终端循环（InterCode） [00:28:08]

* **核心洞察**：HumanEval、APPS、MBPP 仍要求模型像白板面试一样"一次写完不能运行"；而真实程序员是靠不断运行、看报错、调试迭代来完成开发的。  
* **InterCode 范式**：将 MBPP、HumanEval、NL2Bash、BIRD SQL 等静态基准装进 **Docker 容器 \+ 终端 ReAct 循环**，确立了现代 Coding Agent 的基础底座。  
* **结果奖励 vs. 过程奖励（课堂问答要点）** [00:31:09]：  
  * 目前编程与工具调用评测（包括检查数据库最终状态的 Tau-bench）普遍采用**结果奖励（Outcome Rewards）**。  
  * **过程奖励（Process Rewards）**虽试图约束模型"按人类方式做事"，但在强 RL 下极易遭遇 Reward Hacking（例如奖励代码注释行数，模型就会狂写无意义长段落刷分）。  
* **早期发现** [00:35:34]：早期对话模型（Chat Models）并未针对终端交互训练，多轮提升有限；但 GPT-4 展现出随轮次增加持续提升的趋势（早期 Test-time Compute 曲线），这直接启发了后来基于 Rollout 差异的 GRPO/RL 后训练浪潮。

### 跃迁三：从算法孤岛 → 真实仓库级工程（SWE-bench） [00:37:55]

* **核心洞察**：日常软件工程不是刷 LeetCode，而是面对整个代码库，先**定位问题文件（Localization）**，再理解跨文件依赖并修复真实 Bug。  
* **天然可扩展性（Scalability）** [00:39:44]：与其依赖人工每天手写少量题目，不如直接从开源社区海量真实的 **GitHub Issue \+ PR 配对**中自动构建测试环境。  
* **演进成效**：SWE-bench 从 2023 年底极低的初始解决率，一路伴随模型与智能体突飞猛进，至 2025–2026 年 SWE-bench Verified 已被前沿模型刷至 90%–98%（如 Opus 5.5），传统单 Issue 修复任务已趋近饱和 [01:13:31]。

## 四、编程智能体架构与 Harness 的演化史 [00:43:21]

### 4.1 2024–2026 演进大势

* **2024 年**：Coding Agent Harness 诞生与探索期（大量工具与防呆机制涌现）。  
* **2025 年**：将 Harness 指向自身（如 Darwin Gödel Machine、Meta Harness），并开始用 Harness 采集海量轨迹反哺模型训练。  
* **2026 年**：递归自我改进（RSI）从推理期 Harness 向上游回溯至后训练（Post-train Bench）乃至预训练研究。

### 4.2 SWE-agent 与 Agent-Computer Interface（ACI） [00:46:02]

SWE-bench 最早的基线只是非交互式的 BM25 检索 \+ 让模型直接手写 `git diff` 补丁，效果极差。但直接把早期大模型扔进原生终端同样会暴露大量诡异故障：

* **原生终端的典型翻车案例** [00:47:47]：  
  * *空输出自我怀疑*：GPT-3.5 执行 `rm -rf` 后终端无输出，模型误将其当成聊天对话中的"用户沉默生气"，连续 10 轮反复道歉并试图重新删除。  
  * *编辑命令门槛过高*：原生 `sed` 查找替换对转义符与空格极其敏感，早期模型极易写错。  
* **ACI 的核心工程干预** [00:49:28]：  
  1. **友好交互反馈**：当命令无标准输出时，显式返回提示（如 `(no stdout)`）。  
  2. **行号编辑器 \+ Linter 防护栏**：设计基于起止行号的编辑工具；为避免模型混淆闭区间/开区间引入语法错误，编辑后自动触发 Python Linter，一旦报错立即拦截拒绝本次修改（防止出现连续写入 17 个右大括号的死循环）。  
  3. **适中粒度的文件查看器（Goldilocks Window）** [00:55:10]：单次展示太少会丢失上下文，直接 `cat` 上千行文件又会淹没模型；需控制单次展示窗口大小。  
  4. **轨迹分析与消融实验**：SWE-agent 仅凭 Harness 级优化，就在 2,294 题上将同一模型的解决率从 **1.31% 提升至 12.47%** [00:53:51]。主讲人强调，做 Agent 实验必须跑多次（如 3–5 次）评估方差，并深入做**轨迹分析（Trajectory Analysis）**（例如观察到模型首轮会自发选择搜索定位，或新建文件复现 Issue 中的报错代码），而非盲目看总分 [00:56:52]。

### 4.3 主流架构流派对比 [01:00:40]

\| 代表系统 \| 架构流派 \| 核心设计特点 \| 优势与演进定位 \|  
\| SWE-agent \| Agentic（自主探索） \| 不预设固定步骤，提供终端与 ACI 工具，由模型自主决定先搜索还是先复现 \| 充分释放强模型自主规划能力，成为主流范式 \|  
\| OpenHands [01:03:04] \| Agentic（开放平台） \| 构建完整插件与工具生态（支持网页浏览、图像查看等） \| 证明 Coding Agent 可泛化为**通用智能体（Generalist Agents）**，并催生 SWE-bench Multimodal \|  
\| AutoCodeRover / Agentless [01:01:43] \| Workflow（预设工作流） \| 明确拆分阶段（先定位再修复）；Agentless 引入传统 PL 技术（AST、Language Server 代码调用图）辅助上下文检索 \| 在弱模型时期显著收敛搜索空间、提分明显；随模型变强逐渐让位于更自由的 Agentic 架构 \|  
\| SWE-search / Code Monkeys [01:06:37] \| Test-time Search（测试时搜索） \| 推理阶段并行生成多条 Rollout（如 100 次），再由筛选/验证阶段挑出最优解 \| 验证了推理期算力扩展（Test-time Compute）的巨大收益 \|

### 4.4 回归极简：模型"吞噬"Harness [01:07:52]

* **为什么 Harness 从复杂走向极简？**  
  * 前沿实验室如今会在多种不同 Harness（Codex、SWE-agent、OpenCode、Devin 等）上联合对模型进行后训练，实现 **Bring Your Own Harness**。  
  * **Harness 往往是弥补模型短板的权宜之计（Stopgap）**：随着后训练把这些能力内化进权重，现代模型自己就懂得先用 `wc` 看行数再用 `head`/`tail` 分段读取，不再需要复杂的定制编辑工具。  
* **极简趋势三大代表**：  
  1. **Claude Code** [01:10:40]：其核心 ReAct 循环与工具层本身非常简洁（大部分代码量在于插件体系、Rewind 回退、斜杠命令等面向开发者的产品交互层）。  
  2. **Mini-SWE-agent** [01:11:48]：从早期数十万行代码的 SWE-agent 彻底瘦身，核心实现精简至约 **100 行代码**，仅靠 Bash 即可高效运行并成为众多基准的标准 Harness。  
  3. **Live-SWE-agent** [01:12:20]：在 Mini-SWE-agent 的 Prompt 中仅增加一句引导——"如果发现重复操作，请自己写脚本合成工具来一步完成"。这种**运行时动态自造工具**的方式甚至在效果上超越了 Mini-SWE-agent，表明人类手工注入的工具归纳偏置正变得越来越非必需。

## 五、前沿挑战与下一代编程评测（2026+ 趋势） [01:14:03]

随着传统修 Bug 基准逐渐饱和，新一轮更具挑战性的评测正围绕六个方向展开：

1. **SWE-bench 垂直扩展与防污染** [01:15:13]：向多语言、多模态、科学计算（SWE-bench Science）以及仅抓取最近一个月新 Issue 的无污染 **Live 版本**演进。  
2. **Terminal-Bench 演进（1.0 → 2.1 → 4.0）——从"修代码"到"造产物"** [01:15:35]：  
   * 确立了"评测基准是活的（Living Benchmarks）"理念，持续迭代版本以封堵 Reward Hacks，并从纯人工出题转向"人机协同设计任务"。  
   * **核心范式转变**：Terminal-Bench 1.0 中约 60% 仍是传统软件工程题；而到 4.0，重点已转向**以代码作为行动空间，从零创造复杂数字产物（Artifacts）**——例如用 Blender/Three.js 写一部视频、从零开发 Mac 应用、从零实现 Ruby、根据长篇 PRD 开发游戏并组织模型锦标赛，乃至端到端运行一次后训练实验 [01:16:55]。  
3. **AI 自主科研（RSI 评测）** [01:18:38]：如 **MLE-bench、PaperBench、Post-train Bench**，检验 Coding Agent 能否真正执行预训练/后训练实验、修改算法或数据配方以降低 Loss 或提升下游基准分数。  
4. **从零构建完整代码库（Coding from Scratch / Vibe Coding 评测）** [01:19:15]：沿 **Commit0 (2024) → NL2Repo (2025) → ProgramBench (2026)** 的脉络，检验模型从零构建大型软件系统的能力。  
5. **对抗性网络安全评测（Cybersecurity）** [01:20:09]：构建红蓝对抗环境（一方维护服务、一方尝试攻破），由于存在动态博弈，这类竞争性基准比静态单测基准**更难被刷爆饱和**。  
6. **主动发现问题（Proactive Coding — SWE-sweep）** [01:20:51]：不再给模型明确的 Problem Statement，而是要求智能体像资深工程师一样主动巡检代码库，**自主识别潜在缺陷并决定该修什么**，摆脱人类一步一推的"拉磨式"提示模式。

## 六、延伸复盘与架构思考题

1. **Harness 极简化边界**：当底层模型已经具备强大的 Bash 与自写脚本能力时，在企业级生产环境中，哪些工具仍应保留为强约束的专用封装（如权限审计、生产库只读隔离、自动 Linter 拦截），哪些可以直接下放给极简 CLI 沙箱？  
2. **评测防作弊与过程质量**：面对结果导向（Outcome Reward）可能诱发的 Reward Hacking（如滥用 `try/except` 或硬编码绕过单测），在构建团队内部的自动化评测平台时，如何低成本引入轨迹审计（Trajectory Monitoring）或静态代码质量门控？  
3. **从静态基准到活体/对抗评测**：参考 Terminal-Bench 的版本迭代机制与 SWE-bench Live 的防污染思路，如何为你的业务 Agent 建立一套持续更新、不易饱和的评测集？  
4. **主动式代码巡检（Proactive Coding）**：结合本讲结尾的 SWE-sweep 与第 16 讲的 Proactive Agent 理念，如果要设计一个能在 CI/CD 或夜间后台自动巡检代码库、发现隐患并提交 PR 的智能体，如何平衡其误报率与团队信任度？
