# 价值链分析（Value Chain Analysis）

## 1. 定义
Michael Porter（1985）将企业拆解为具有战略意义的活动，分析成本优势、差异化优势及活动间的关联。

## 2. 价值链模型
```mermaid
flowchart TB
  subgraph S[支持活动]
    direction TB
    S1[企业基础设施] ~~~ S2[人力资源管理] ~~~ S3[技术开发] ~~~ S4[采购]
  end
  subgraph P[基本活动]
    direction LR
    A[内部物流] --- B[生产运营] --- C[外部物流] --- D[市场销售] --- E[售后服务]
  end
  S -->|资源与能力| P
  P --> M[利润空间 Margin]
  S --> M
```
横向看价值创造，纵向看能力支撑，关联看协同，整体看利润。连线不代表严格时间顺序；利润是全部活动的经济结果。图为经典模型简化重绘。

## 3. 利润机制
- 价值创造 = 客户支付意愿 − 单位总成本（简化模型）
- 客户剩余 = 支付意愿 − 实际售价
- 单位利润 = 实际售价 − 单位总成本

增长路径：降低成本、提高售价、扩大销量（需考虑边际成本及需求）。创造价值不等于获取利润。

## 4. 活动协同（Strategic Fit）
一致性：共同服务战略；相互强化：一个活动改善另一个活动；整体优化：重组活动减少整体成本。
识别：输入输出、资源复用、成本传导、质量传导、反馈增强。例：支付接口标准化 → 售前及对接成本下降 → 服务反馈反哺产品。单项技术可能有优势，但可复制性、互补资源和业务瓶颈会限制其持续性。

## 5. 分析方法
定义客户价值 → 拆解活动 → 分析收入与成本贡献 → 识别协同 → 定位瓶颈 → 选择技术 → 验证整体收益。

## 6. 边界与依据
价值链聚焦企业内部；初步行业分析还需产业价值体系、商业模式与五力模型。
- Porter, *Competitive Advantage*, 1985.
- [HBS: The Value Chain](https://www.isc.hbs.edu/strategy/business-strategy/Pages/the-value-chain.aspx)
- [HBS: Fit Across the Value Chain](https://www.isc.hbs.edu/strategy/creating-a-successful-strategy/Pages/fit-across-the-value-chain.aspx)

实践步骤为应用性扩展，并非波特原始定义。
