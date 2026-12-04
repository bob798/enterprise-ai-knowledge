# FDE 02-01｜从业务目标到 Agent 架构

> 一页纸知识模块｜设计假设，非生产实测

## 学习目标
能够从业务价值、约束和风险推导 Agent 方案，解释选型取舍，并制定交付验收标准。

## 推导方法
```mermaid
flowchart LR
 A[企业目标] --> B[价值链与瓶颈] --> C[业务约束] --> D[决策模型] --> E[Runtime 与 Harness] --> F[MVP 与评测]
```

先比较人工、规则自动化、Workflow 与 Agent：确定性流程优先规则；开放式判断才引入模型；高风险操作由确定性规则及人工审批控制。

## 决策与执行
| 层次 | 机制 | 作用 |
|---|---|---|
| 业务决策 | OODA | Observe 观察、Orient 研判、Decide 决策、Act 行动，反馈后再研判 |
| 推理范式 | ReAct / Plan-and-Execute | 交替推理与工具调用，或先规划后执行 |
| 执行控制 | Loop / FSM / Graph | 控制步骤、分支、终止 |
| 调度 | Request / Event-driven | 请求触发或事件唤醒 |
| 状态隔离 | Session / Actor | 独立上下文、并发与隔离 |
| 恢复 | Checkpoint / Durable Execution | 持久化、恢复、重试 |
| Harness | Context、Memory、Tools、Policy、Evaluation | 完整工程支撑 |

OODA 是决策模型，不是 Runtime；原始模型包含多向反馈，并非固定四步工作流。上述分类是工程归纳，不是行业统一标准。

## 选型矩阵
| 模式 | 优点 | 局限 | 适用 |
|---|---|---|---|
| Loop + State | 简洁、动态工具调用 | 需额外实现约束与恢复 | 开放式分析 |
| FSM | 显式转换、可审计 | 状态膨胀 | 审批、商机阶段 |
| Graph | 分支、并行、组合 | 图维护成本 | 多阶段流程 |
| Plan-and-Execute | 全局计划、进度可追踪 | 规划开销、计划失效 | 长任务 |
| Event-driven | 异步唤醒、低空闲开销 | 重复、乱序、幂等 | 长期跟进 |
| Actor | 独立状态、并发隔离 | 分布式协调成本 | 大量独立实体 |

模式可组合；后三者并非与 Loop/FSM/Graph 同一分类维度。自主性取决于模型权限与控制策略，而非容器形式。

## FDE 交付物
业务目标及基线 → 需求与约束 → ADR（备选、理由、代价）→ 架构与接口 → MVP → 技术及商业指标验证。

## 实战与课程
- [课程大纲](course-agent-design.md)
- [销售助手案例](cases/sales-agent.md)
- [Runtime 对照实验](experiments/runtime-comparison.md)

## 参考
- [Boyd 决策模型研究（National Academies）](https://www.nationalacademies.org/read/18844/chapter/4)
- [ReAct 原论文](https://arxiv.org/abs/2210.03629)
- [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [Orleans](https://dotnet.github.io/orleans/)
