# 案例｜B2B 销售助手 Agent

状态：设计案例，未接入真实 CRM，未验证收益。

## 业务推导
企业目标：营收增长、人均产出提高。价值链：获客 → 商机识别 → 需求挖掘 → 方案报价 → 商务跟进 → 成交/复购。假设瓶颈为信息获取、跟进遗漏、决策质量。MVP 聚焦商机分析、知识检索与跟进建议；后续再扩展方案、风险预警、复购。

领域模型：Account、Contact、Opportunity、Interaction、Insight（带证据）、Action、Outcome。商机阶段：Lead → Qualified → Discovery → Proposal → Negotiation → Won/Lost；支持暂停、回退和各阶段关闭。业务规则决定转换，模型只提议。

## 架构
```mermaid
flowchart TD
 E[客户消息 / CRM / 定时事件] --> D[Dispatcher: 去重与调度]
 D --> O[OODA: 感知 / 研判 / 决策 / 行动]
 O --> R[ReAct Loop + State]
 O --> F[Business FSM]
 R --> H[Context / Memory / Tool Registry]
 H --> T[检索 / Mock CRM / 邮件草稿]
 T --> P[权限与审批]
 P --> S[执行记录与持久化]
 S --> O
 F --> S
```

ADR：采用 Single Agent + Skills，Event-driven 调度、Loop 执行、Business FSM 约束；暂不采用 Multi-Agent 或全图编排，避免不必要复杂度。固定审批步骤使用确定性流程。业务状态（商机）、任务状态（分析/跟进）、执行状态（步骤/工具结果）独立持久化。审批应绑定具体操作参数；使用幂等键、版本检查、重试上限、审计及租户隔离。

候选栈：Python/FastAPI 或 Java/Spring Boot；PostgreSQL、pgvector（按需）、Worker/Queue、可替换 LLM adapter。无需先接真实 CRM。

## 示例
输入：客户想引入 AI 客服，但担心准确率与集成成本。
Observe：取邮件及历史；Orient：确认需求，预算和决策人未知；Decide：建议需求调研与可验收 PoC；Act：生成邮件草稿、审批后创建跟进任务；Feedback：新回复触发重新评估。禁止模型编造预算或未经审批发送。

## 验收
建议目标（非结果）：需求提取准确率 ≥90%，工具成功率 ≥95%，建议采纳率 ≥70%，准备耗时降低 50%。生产试点用历史基线或对照组验证，成交率与周期需足够观察期。ROI = (可归因收益 - 总成本) / 总成本；成本包含模型、集成、人工审核及运维。 
