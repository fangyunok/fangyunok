# fangyunok · 大模型与 Agent 评测

我用 Python 和 Go 做评测工具，关注三个问题。**裁判打得准吗？Agent 真的把事办完了吗？新版本把哪些题做差了？**

[裁判校准](https://github.com/fangyunok/llm-judge-eval)　·　[多轮 Agent 基准](https://github.com/fangyunok/agent-benchmark)　·　[评测工作台](https://github.com/fangyunok/eval-platform)　·　[检索实验](https://github.com/fangyunok/retrieval-eval-lab)

## 一次版本对比 · 总分提高了，能上线吗？

同样的 40 道电商题，Qwen 微调后通过了 24 道，比基座多 6 道。把两版回答逐题对齐，会看到 **14 道改善，8 道退步**。其中一道题要求选最便宜的台灯，模型把 89 元说成比 79 元便宜。

[![基座通过 18 题，微调通过 24 题。持续通过 10 题，新增失败 8 题，改善 14 题，持续失败 8 题](assets/shop-flow.svg)](https://github.com/fangyunok/eval-platform/tree/main/examples/shop)

这些数字来自历史回答的规则评分。抽查还发现，基座曾把 480 元的商品推荐给预算只有 400 元的人，评分器却判通过。下一步要同时复核回答和评分规则。

[在工作台复现](https://github.com/fangyunok/eval-platform) · [查看原始回答与误判](https://github.com/fangyunok/eval-platform/tree/main/examples/shop) · [阅读六家 AI 团队的评测方法笔记](https://github.com/fangyunok/eval-platform/blob/main/docs/field-guide.md)

## 两个容易漏掉的失败

**[LLM Judge Eval](https://github.com/fangyunok/llm-judge-eval) · 裁判每次都选第一项。** 同一顺序重复打分很稳定，交换两份回答才发现裁判改选了。用 12 道合成题验证换位检查，再把自己的判决与独立标注对齐，查看一致率、Cohen’s κ 和缺失票数。

[下载离线盲评页](https://github.com/fangyunok/llm-judge-eval/raw/refs/heads/main/review.html) · [查看逐题判决](https://github.com/fangyunok/llm-judge-eval/blob/main/reports/candidate.md)

**[Agent Benchmark](https://github.com/fangyunok/agent-benchmark) · 改一次地址，写了两次订单。** 模拟写入成功后回执丢失，重试时保留原请求号，避免重复操作。12 个售后任务分别跑正常、写前超时和写后丢回执三种场景。改进规则策略后，三个场景都能完成的任务从 4 个增至 11 个。

[对比旧策略](https://github.com/fangyunok/agent-benchmark/blob/main/reports/baseline.traces.jsonl#L27) · [查看改进后的轨迹](https://github.com/fangyunok/agent-benchmark/blob/main/reports/candidate.traces.jsonl#L27) · [接入自己的 Agent](https://github.com/fangyunok/agent-benchmark/blob/main/docs/protocol.md)

## [Retrieval Eval Lab](https://github.com/fangyunok/retrieval-eval-lab) · 重排改善了哪些查询？

同一批 60 条中英文查询，混合检索加入重排后，前五名命中从 **19 条增至 26 条**。新命中的 7 条里，6 条是英文，只有 1 条是中文。还有 5 条虽然留在前五，名次却下降了。

| 查询组 | 混合检索 | 加入重排 | Hit@5 变化及 95% 区间（百分点） |
| --- | ---: | ---: | ---: |
| 英文 | 10/30 | 16/30 | +20.00 [ +6.67, +36.67 ] |
| 中文 | 9/30 | 10/30 | +3.33 [ 0.00, +10.00 ] |

每个主题各有一条中文和英文查询。将同一主题的查询放在一起，做 5,000 次配对重采样。中文的区间包含 0，还不能确定重排能稳定改善中文检索。可以从两种策略都没命中的 20 条中文查询开始排查。

[逐条看名次变化](https://github.com/fangyunok/retrieval-eval-lab/blob/main/reports/report.md) · [下载离线交互看板](https://github.com/fangyunok/retrieval-eval-lab/raw/refs/heads/main/reports/report.html) · [复核统计方法](https://github.com/fangyunok/retrieval-eval-lab/blob/main/retrieval_eval/metrics.py)

## 工程回归与诊断

| 项目 | 检查什么 | 示例 |
| --- | --- | --- |
| [AgentQA Harness](https://github.com/fangyunok/agentqa-harness) | 按用例和评分项对齐两个版本，识别缺失评分和工具调用回退 | [配对测试](https://github.com/fangyunok/agentqa-harness/blob/main/tests/test_compare.py) |
| [Code Review Eval Harness](https://github.com/fangyunok/code-review-eval-harness) | 分开看解析率、严重缺陷漏报和误报，按指标方向设置通过条件 | [门禁用例](https://github.com/fangyunok/code-review-eval-harness/blob/main/tests/test_gate_metrics.py) |
| [DevAgent Pipeline](https://github.com/fangyunok/devagent-pipeline) | 从测试失败追查需求遗漏和实现错误，用同义改写测试知识检索 | [12 条改写查询](https://github.com/fangyunok/devagent-pipeline/blob/main/tests/fixtures/retrieval_paraphrases.jsonl) |
| [Agent Sidecar](https://github.com/fangyunok/agent-sidecar) | 用 Go 离线比较各策略的规则通过率、人工审核数和延迟分位数 | [审核包样例](https://github.com/fangyunok/agent-sidecar/tree/main/testdata/sample_runs) |

## 在应用里验证

### [Claim Studio](https://github.com/fangyunok/claim-studio) · 文案里的承诺有证据吗？

“可以预览直播画面”和“保证观众永远看不到错误”写在了同一句话里。Qwen 通过 MCP 查找产品资料，标出缺少依据的承诺。评测按问题和证据卡分别统计召回，产品越界单独计数。

[看原文](https://github.com/fangyunok/claim-studio/blob/main/data/audit_cases.jsonl#L3) · [检索边界测试](https://github.com/fangyunok/claim-studio/blob/main/tests/test_retrieval_evaluation.py) · [五种检索策略对照](https://github.com/fangyunok/claim-studio/blob/main/docs/RETRIEVAL_RESULTS.md)

### [EnterpriseFlow](https://github.com/fangyunok/enterprise-flow-agent) · 制度检索能应对不同问法吗？

报销流程按制度核算费用，人工确认后提交。关键词检索在 208 条模板生成问题上的 Recall@5 为 91.3%，在 18 条人工改写问题上为 72.2%。人工组样本较少，可以从逐条记录追查漏掉的条款。

[分组结果](https://github.com/fangyunok/enterprise-flow-agent/blob/main/docs/EVALUATION.md) · [审批恢复测试](https://github.com/fangyunok/enterprise-flow-agent/blob/main/tests/test_workflow.py) · [工作台](https://github.com/fangyunok/enterprise-flow-agent/blob/main/docs/assets/workbench.png)

### [Multimodal Shopping Agent](https://github.com/fangyunok/multimodal-shopping-agent) · 搜不到商品，该改召回还是改排序？

500 条根据商品信息生成的中文查询中，原商品有 473 次进入前 100 个候选，重排后有 459 次进入前十。剩下的 41 次中，27 次在召回阶段丢失，14 次进入了候选集但名次靠后。

[检索实验](https://github.com/fangyunok/multimodal-shopping-agent/blob/main/results/real_text_query/hybrid_retrieval_benchmark.md) · [多目标召回与排序测试](https://github.com/fangyunok/multimodal-shopping-agent/blob/main/tests/test_benchmark.py)

## 其他实验

- [电商导购后训练](https://github.com/fangyunok/ecommerce-llm-post-training)　Qwen 微调后把 159 元说成比 99 元便宜。对照[模型回答](https://github.com/fangyunok/ecommerce-llm-post-training/blob/main/outputs/evaluation/sft_1_5b_v2_extended.jsonl#L7)和[规则结果](https://github.com/fangyunok/ecommerce-llm-post-training/blob/main/outputs/evaluation/hybrid_rules_v1_extended.jsonl#L7)。
- [FinScope](https://github.com/fangyunok/finscope-agent)　用 [20 组模拟序列](https://github.com/fangyunok/finscope-agent/blob/main/docs/evaluation_report.json)验证跨会话记忆、资料确认和重启后重复请求的行为。
- [MovieLens 推荐](https://github.com/fangyunok/gnn-rl-recommender-system)　对照[三组随机种子的实验](https://github.com/fangyunok/gnn-rl-recommender-system/blob/main/docs/EXPERIMENT_005_MULTISEED.md)，用[逐种子差值](https://github.com/fangyunok/gnn-rl-recommender-system/blob/main/src/gnn_rl_recommender/aggregation.py)分析策略重排对多样性和召回的影响。
