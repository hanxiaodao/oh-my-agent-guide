# 得物高可控智能客服 Agent 工程实践与售后规则落地方案

> **参考来源**：得物技术团队《从"机械应答"到"服务伙伴"：得物高可控智能客服的 Agent 工程实践》（2026.07）及相关供应链/压测 Agent 实践  
> **适用场景**：垂直电商/循环电商（如多抓鱼）非标品品相争议售后、商品审核与高可控业务 Agent 架构设计

---

## 一、 得物高可控 Agent 核心知识总结

得物在垂直电商客服与供应链提效上跑出了成熟的“高可控 Agent”工程范式，其核心由四个逐层递进的模块组成。

### 全局心智图

| 模块 | 解决的核心痛点 | 得物的核心解法 | 对应工程组件/技术栈 |
| :--- | :--- | :--- | :--- |
| **1. 架构演进** | 规则一多 Prompt 就崩，多 Agent 又难控状态 | `Single-Agent → Multi-Agent → Harness` | LangGraph 状态机、Checkpoint、HITL、Agent Harness |
| **2. 数据飞轮** | 人工改 Prompt 像“打地鼠”，越改越脆 | **PE 自动化 + DPO 偏好训练** | 自动化评测平台、DSPy/GEPA、LoRA/DPO 微调 |
| **3. 策略与对齐** | 模型会“答题”但不会“办事”，多轮决策短视 | **RL 策略训练 + 人工经验对齐** | 过程轨迹评测（Trajectory Eval）与结果评测 |
| **4. 消息流控制** | C 端用户连发碎消息，Agent 抢答、刷屏、答非所问 | **非对称半双工流控 + 多消息合并** | Redis Streams 异步事件流、版本栅栏、状态管理 |

---

### 模块一：架构演进（Single-Agent → Multi-Agent → Harness）

1. **Single-Agent（单智能体）瓶颈**：将所有售后规则、SOP 和几十个业务工具塞进单个 System Prompt，导致上下文膨胀、注意力稀释、SOP 遵从度下降（如跳步直接承诺退款）。
2. **Multi-Agent（多智能体）新坑**：按领域拆分子 Agent 后局部精度提升，但引入了“路由分错全盘皆错”、交接上下文丢失以及黑盒难排障的问题。
3. **Harness（受控运行环境）跃迁**：
   * 核心理念：**“好的 Harness 不是铁笼，是环境。”**
   * 工程本质：将目标边界、工具权限、状态依赖、确定性校验器、回滚与数据回流做成 Agent 的运行上下文。**确定性高的动作下沉给 Harness（取证、金额校验、高风险中断），泛化理解留给 LLM（情绪安抚、综合解释）。**

### 模块二：高可控性数据飞轮（PE 自动化 + DPO 训练）

* **快循环（PE 自动化）**：将线上 Bad Case 沉淀进评测集 → 大模型自动分析失败归因 → 生成候选 Prompt 变体 → 在离线回归集（含 Golden Set）跑分对比，整体提升且无核心回归才准许上线。
* **慢循环（DPO 偏好训练）**：Prompt 承载上限有限，且长 Prompt 推高 Token 成本与延迟。将线上人工坐席修改 Agent 草稿的记录沉淀为偏好对（`Chosen`: 人工改好的合规回复 vs `Rejected`: Agent 原始越界回复），定期做 DPO 微调，将业务手感与红线内化进模型权重。

### 模块三：RL 策略训练与人工经验对齐

* **DPO vs RL**：DPO 管“单步像不像好客服”（静态偏好对齐）；RL 管“整局能不能把事办成”（多轮长程决策，平衡问题解决率、转人工率与赔付成本）。
* **人工经验对齐**：纯结果奖励容易导致模型“钻空子”（如胡乱赔付换取低转人工率），因此需将金牌一线人员的经验抽成过程约束与评分准则（Rubric / Reward Model），在安全空间内优化多轮策略。

### 模块四：多轮半双工消息流控制

针对 C 端用户短时间内连发多条碎片化消息（文字+图片+订单卡片）的真实 IM 场景，采用**非对称双工原则**：
* **用户 → Agent：全双工，可打断**（Agent 后台推理未发出前，若用户补发新信息，立即中断旧任务、合并重算）。
* **Agent → 用户：半双工，不可打断**（一旦决定输出完整回复，保持原子化有序投递，避免多条并发回复撞车）。
* **配套机制**：滑动时间窗防抖 + 轻量级语义完整性判断，实现多消息合并。

### 补充：得物其他高价值工程实践
* **交互范式演进**：从“AI 帮填表单”演进到 **“AI 来开车，人来踩刹车（从填表单变成审卡片）”**，Copilot 侧边栏直接嵌入业务工作台，一线人员从执行者变成审核卡片的监督者。
* **确定性取证先行**：规则和脚本先从样本库/业务系统整理证据，大模型后置做推理归因。
* **Trace 驱动治理**：依托 Langfuse 记录全链路 Trace，将线上 Bad Case 固定为回归现场，从质量、延迟、成本三维度验证修复。

---

## 二、 实战问答与架构深挖

### Q1：如何用 Harness 思路设计“品相争议售后 Agent”，避免乱承诺假一赔三或超额补偿？

* **核心骨架**：采用固定流程（FSM）+ 独立垂类品相争议 Agent：`判断用户身份/争议订单 → 安抚 → 调查取证 → 做出判断 → 发券校验 / 人工审核`。
* **关键补丁（防漏洞）**：
  1. **状态门控**：用状态机（如 LangGraph）控制工具可见性，未完成“取证节点”（调取入库抓码对应的细节瑕疵拍图）前，模型上下文中根本不挂载发券/赔付工具。
  2. **防口头越权**：将决策与话术解耦，发券校验未通过或触发人工审核时，回复必须走受控模板或经过发前合规校验，杜绝“接口拦住了、但模型嘴上答应了”。

### Q2：上线后出现误判，如何设计“PE 自动化 + DPO”的数据飞轮闭环？

* **核心骨架**：`提取 Bad Case → Agent 分析 → 生成 Prompt → 自动化评测 → 人工确认 → 更新 Prompt`。
* **关键补丁（防“打地鼠”）**：
  1. **先归因再改 Prompt**：Agent 分析阶段必须先做根因分流（检索漏召回 / 工具入参错 / 规则指令不清），只有确认是指令问题才进入 Prompt 生成。
  2. **带 Golden Set 跑回归**：自动化评测必须带上历史核心回归集，确认整体指标提升且红线用例无退化，再交人工确认发布。
  3. **补上慢循环（DPO）**：当规则膨胀导致 Prompt 过长、成本延迟飙升或语气分寸难以靠文字稳定控制时，用线上“人工修改记录”构建偏好对，定期微调小模型降本提稳。

### Q3：如何基于 Redis/消息队列实现“用户侧全双工可打断 + 多消息合并”，并处理并发竞态？

* **核心骨架**：`滑动窗口防抖 → 新消息记录 → Run 过程中识别新消息 → 中断/更新计划`。
* **关键补丁（防分布式脏写与乱序）**：
  1. **版本栅栏（`turn_version` / Fencing Token）**：每次合并新消息触发新 Run 时，在 Redis 中递增 `turn_version`；任何异步工具回调返回或准备下发回复前，先做版本比对（CAS），版本号不匹配的旧结果直接丢弃。
  2. **区分可中断区与不可中断区**：查单、查知识库、生成草稿属于**只读阶段**，识别到新消息随时中断重算；一旦进入发券、改状态等**写操作阶段**，加会话级锁或状态屏障，等原子操作完成后再处理新消息，防止中断导致重复发券。

---

## 三、 核心专题：工程上如何让 Agent 严格按照售后规则处理问题？

> **核心原则**：大模型本质是概率生成的，靠几千字 Prompt 无法保证 100% 规则遵从。工程上必须**把“语义理解与沟通”留给大模型，把“流程推进、规则裁决、金额计算和写操作鉴权”全部收归确定性代码。**

### 1. 显式状态机 + 动态工具绑定（防跳步）

将业务进度显式保存在 State 中，并在每个节点动态绑定允许调用的工具子集（`llm.bind_tools`）。

```python
from typing import TypedDict, Literal, Optional

class AfterSalesState(TypedDict):
    session_id: str
    turn_version: int                 # 并发打断防脏写版本号
    phase: Literal["IDENTIFY", "EVIDENCE", "DECIDE", "EXECUTE", "HITL"]
    order_info: Optional[dict]        # 订单/品类/实付金额/签收时间
    qc_evidence: Optional[dict]       # 抓码对应的入库质检图与瑕疵记录
    extracted_facts: Optional[dict]   # LLM 提取的结构化争议事实
    policy_decision: Optional[dict]   # 规则引擎算出的唯一合法方案
    human_approved: bool
```

* `IDENTIFY` / `EVIDENCE` 阶段：仅暴露只读工具（`get_order`, `get_qc_photos_by_code`）。
* 只有代码校验 `order_info` 和 `qc_evidence` 均非空后，状态机才允许流转到 `DECIDE` 节点。

### 2. 规则引擎代码化 + “决策令牌”模式（防算错、防乱传参）

拆成 **“LLM 提事实 → 代码跑规则 → 下发合法选项与决策凭证”** 三步：

```python
from pydantic import BaseModel
from typing import Literal, List

# Step 1: 约束 LLM 仅输出结构化事实（Structured Outputs）
class DisputeFacts(BaseModel):
    defect_type: Literal["undisclosed_damage", "normal_wear", "suspected_fake", "other"]
    defect_location: str
    user_request: Literal["partial_refund", "return_refund", "fake_compensation", "consult"]
    confidence: float

# Step 2: 确定性规则引擎（代码/配置表）算出唯一合法动作集合
class PolicyDecision(BaseModel):
    decision_id: str                  # 落库的决策凭证 ID
    allowed_actions: List[str]        # 例如 ["COUPON_AUTO", "RETURN_REFUND"]
    max_compensation_yuan: float      # 赔付上限
    hitl_required: bool               # 是否必须转人工
    reason_code: str                  # 用于话术解释和审计

def evaluate_after_sales_policy(facts: DisputeFacts, order: dict, qc: dict) -> PolicyDecision:
    # 规则1：疑似假货（涉及终身追责/假一赔三）或高客单价，代码强制拦截转人工
    if facts.defect_type == "suspected_fake" or order["amount"] >= 1000:
        return PolicyDecision(
            decision_id=gen_id(), allowed_actions=["ESCALATE_TO_HUMAN"],
            max_compensation_yuan=0, hitl_required=True, reason_code="HIGH_RISK_FAKE_OR_AMOUNT"
        )
    # 规则2：电子品30天内无忧退货等硬边界由代码直接算天数
    if order["category"] == "electronics" and order["days_since_receipt"] <= 30:
        return PolicyDecision(
            decision_id=gen_id(), allowed_actions=["RETURN_30D_FREE"],
            max_compensation_yuan=order["amount"], hitl_required=False, reason_code="ELECTRONICS_30D_POLICY"
        )
    # 规则3：非标品漏检瑕疵，按实付比例由代码算出固定档位券额
    if facts.defect_type == "undisclosed_damage" and not qc["defect_marked"]:
        cap = min(round(order["amount"] * 0.15, 2), 30.0)
        return PolicyDecision(
            decision_id=gen_id(), allowed_actions=["COUPON_AUTO", "RETURN_REFUND"],
            max_compensation_yuan=cap, hitl_required=False, reason_code="QC_MISSED_MINOR_DEFECT"
        )
    # 低置信度兜底转人工
    return PolicyDecision(
        decision_id=gen_id(), allowed_actions=["ESCALATE_TO_HUMAN"],
        max_compensation_yuan=0, hitl_required=True, reason_code="LOW_CONFIDENCE_FALLBACK"
    )
```

* **零信任写接口**：在 `EXECUTE` 阶段，**不让 LLM 直接传 `amount`（金额）**。规则引擎将 `PolicyDecision` 落库并签发 `decision_id`，工具签名设计为 `execute_action(decision_id, action_code, idempotency_key)`，下游接口凭 `decision_id` 反查金额并校验幂等键，彻底阻断模型幻觉篡改金额。

### 3. 话术与方案解耦 + 发前合规护栏（防“嘴炮越权”）

* **结构化卡片渲染**：赔付金额、退货按钮、审核进度直接由后端根据 `policy_decision` 渲染为前端标准交互卡片，LLM 仅负责安抚与解释文案。
* **Pre-Send Guardrail（发前同步校验，50–150ms）**：
  * 正则/词典硬校验：抽取回复中的金额数字，若 `金额 > max_compensation_yuan`，或在 `hitl_required=True` 时出现“假一赔三”“立刻打款”“免单”等承诺词，直接拦截。
  * 小模型语义判别：高风险会话用轻量判别模型核对 `(policy_decision, draft_reply)` 是否存在越权承诺。
  * 降级策略：带报错重试最多 1 次，仍不通过则降级为确定性安抚模板 + 静默转人工。

### 4. HITL 挂起与“审卡片”交接

当 `hitl_required=True` 时，依托 LangGraph `interrupt()` + Postgres/MySQL Checkpointer 冻结状态；向客服工作台推送聚合卡片（含订单号、入库抓码图、买家瑕疵图、规则命中原因、处理建议），人工一键“同意/修改”后通过 `Command(resume=human_decision)` 恢复执行。

### 5. 对抗性红线评测 + Trace 审计

* **对抗测试集（Golden Set）**：模拟刁钻买家（如第 31 天强行要求电子品退货、情绪施压诱导模型承诺假一赔三、商品页已注明瑕疵但谎称漏检）。
* **分阶段指标**：离线统计 `Fact Extraction 准确率`、`Policy 路由命中率`、`Guardrail 拦截率/漏放率`。
* **全链路 Trace**：用 Langfuse 记录 `extracted_facts`、`policy_decision`、`draft_reply`、`guardrail_status` 与 `human_override`，精准归因线上客诉。

---

## 四、 业务对照：得物 vs 多抓鱼（面试复用视角）

| 对比维度 | 得物模式 | 多抓鱼模式 | 架构落地启示 |
| :--- | :--- | :--- | :--- |
| **商品与核心判断** | 全新潮品为主，抓“真假鉴别 + 出厂瑕疵”，同 SKU 可复用 | 二手非标孤品（“一物一码”），除鉴真外更难的是**品相分级与动态定价** | Agent 需串联局部瑕疵定位、成色定级标准与历史成交定价模型 |
| **履约与资金风险** | 撮合验货为主，平台通常不背大规模买断库存 | **C2B2C 自营买断**，72h 内打款，错判直接导致资损或滞销 | 写操作必须设严格风控阈值、决策令牌与 HITL 拦截 |
| **团队体量与投入** | 独角兽规模，可重资产投入专属硬件与单品模型 | 百人级精干团队，正快速扩鞋包、首饰、家居摆件等新品类 | 坚持**通用 Agent 运行时 + 可配置品类 Schema/规则资产**解耦，压低扩品类边际成本 |