# AI 驱动跨境电商增长运营助手：第一阶段数据分析报告

## 执行摘要

- 清洗后共 23,465 条评论、1,206 个商品。
- 评论量最大的部门为 **Tops**，占全部评论的 44.6%。
- 共识别 28 个高潜力商品（高表现、低于中位评论量、推荐率至少 85%）。
- 共识别 31 个用户反馈风险商品（至少 10 条评论且低分率高或均分偏低）。
- 低评分评论中最常见的关键词主题为 **size_fit**，命中 3,545 条。

## 核心运营指标

| 指标 | 结果 | 口径 |
|---|---:|---|
| GMV | N/A | 原始文件无订单、数量、价格或收入字段 |
| Sales | N/A | 无法由评论数推导真实销量 |
| Average Order Value | N/A | 缺少 GMV 与唯一订单数 |
| Category Contribution | 44.6%（Tops） | 使用评论量作为需求代理，不是 GMV 贡献 |
| Product Performance Score | 0–100 | 评分 30% + 推荐 25% + 评论需求代理 20% + 有用反馈 10% + 文本覆盖 5% + 低分风险反向 10% |

交易指标状态：Unavailable: source contains reviews but no orders, quantity, price, or revenue.

## 数据清洗结果

- 删除重复记录：21
- 删除无效记录：0
- 缺失评论正文：825（保留并标记，不进行虚构填充）
- 品类未知记录：14
- 原始行号列已删除；列名统一为 snake_case；类别空值统一为 `Unknown`。

## 商品机会

### 综合表现最高的商品

|   product_id | department   |   review_count |   average_rating |   product_performance_score |
|-------------:|:-------------|---------------:|-----------------:|----------------------------:|
|         1123 | Jackets      |             30 |             4.70 |                       94.11 |
|         1026 | Bottoms      |             21 |             4.81 |                       93.62 |
|          378 | Intimate     |              7 |             5.00 |                       93.30 |
|          834 | Tops         |            149 |             4.54 |                       93.22 |
|          375 | Intimate     |             19 |             4.79 |                       93.19 |
|          674 | Intimate     |             15 |             4.73 |                       93.18 |
|          839 | Tops         |             48 |             4.56 |                       93.12 |
|          260 | Intimate     |             15 |             4.80 |                       92.89 |
|          960 | Jackets      |             26 |             4.65 |                       92.87 |
|          395 | Intimate     |              9 |             4.89 |                       92.84 |

### 高潜力商品

|   product_id | department   |   review_count |   average_rating |   product_performance_score |
|-------------:|:-------------|---------------:|-----------------:|----------------------------:|
|          241 | Intimate     |              2 |             5.00 |                       87.58 |
|          163 | Intimate     |              2 |             5.00 |                       87.37 |
|          268 | Intimate     |              2 |             5.00 |                       86.97 |
|          452 | Intimate     |              2 |             5.00 |                       86.97 |
|          490 | Bottoms      |              2 |             5.00 |                       86.82 |
|          365 | Intimate     |              2 |             5.00 |                       86.82 |
|          915 | Tops         |              2 |             5.00 |                       86.68 |
|          632 | Intimate     |              2 |             5.00 |                       86.41 |
|          563 | Trend        |              2 |             5.00 |                       86.41 |
|          753 | Intimate     |              2 |             5.00 |                       86.19 |

高潜力规则用于筛选“口碑好但曝光/需求代理尚未充分释放”的商品，适合做流量、素材、定价和落地页测试，不代表已验证的销量增长。

## 用户反馈问题

反馈主题使用透明的英文关键词规则识别，适合 MVP 阶段快速定位问题；后续可用多语言大模型做上下文分类与情感原因抽取。

| issue_type         |   mentioned_reviews |   share_of_low_rating_reviews |   average_rating_when_mentioned |   total_positive_feedback |
|:-------------------|--------------------:|------------------------------:|--------------------------------:|--------------------------:|
| size_fit           |                3545 |                          0.67 |                            2.46 |                     11951 |
| fabric_comfort     |                2343 |                          0.44 |                            2.39 |                      8424 |
| quality            |                1506 |                          0.29 |                            2.31 |                      5741 |
| color              |                 923 |                          0.17 |                            2.48 |                      2950 |
| value_price        |                 508 |                          0.10 |                            2.34 |                      1967 |
| delivery_packaging |                 258 |                          0.05 |                            2.25 |                      1085 |

## 销售下降商品

本数据没有交易日期或销量序列，因此不输出虚假的下降判断。`declining_sales_flag` 保留为空，待接入至少包含 `order_date`、`product_id`、`quantity` 的订单表后，可按 7/28 天环比、同比和趋势斜率识别。

## 增长优化建议

1. 对高潜商品开展曝光增量测试，并以 CTR、CVR、Sales、GMV 和毛利验证，而不是仅看评论量。
2. 对反馈风险商品先按 `primary_issue` 排查详情页尺码说明、面料描述、质检与退货原因，再决定是否扩量。
3. 建立评论主题 × 商品 × 品类的周度监控；优先处理“低评分 + 高有用反馈”的问题。
4. 接入订单与流量漏斗表，补齐 GMV、AOV、转化率、退款率和销售趋势，形成完整增长诊断。

## 后续 AI 分析数据

- `clean_reviews.csv`：清洗后的评论级事实表，可用于主题分类、情感分析和 RAG。
- `product_metrics.csv`：商品级特征、表现分、机会/风险标记与建议动作。
- `category_metrics.csv`：品类需求代理贡献、评分、推荐率和风险。
- `feedback_issues.csv`：低评分评论问题主题汇总。
- `ai_feature_table.csv`：供 AI 排序、解释和运营建议生成的紧凑特征表。
- `metric_availability.csv`：核心指标的可用性与缺失字段说明。

## 接入真实交易数据的最小字段

`order_id, order_date, product_id, quantity, unit_price`。建议追加 `discount, refund_amount, cost, currency, traffic, clicks`，以支持净 GMV、毛利、退款率和转化漏斗。
