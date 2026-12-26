# fangyunok · AI Agent 工程与评测

我用 Python 和 Go 开发智能体应用和评测工具。我关心模型从哪里找到证据、哪些操作需要人确认，以及更新后怎样发现原本能完成的任务出了问题。

## 三个可以直接查看的案例

### [Claim Studio](https://github.com/fangyunok/claim-studio)　文案里的承诺有证据吗？

“可以预览直播画面”和“保证观众永远看不到错误”常被写进同一句话。Qwen 通过 MCP 查找产品资料，保留有依据的功能说明，标出缺少依据的承诺。编辑确认文案与来源后，才能生成字幕视频。

[看这条文案](https://github.com/fangyunok/claim-studio/blob/main/data/audit_cases.jsonl#L3) · [对比五种检索策略](https://github.com/fangyunok/claim-studio/blob/main/docs/RETRIEVAL_RESULTS.md) · [查看审批实现](https://github.com/fangyunok/claim-studio/blob/main/src/growth_agent/approval.py)

### [EnterpriseFlow](https://github.com/fangyunok/enterprise-flow-agent)　报销点了两次确认，会提交几次？

示例订单共 1,290 元，按制度可申请 1,230 元。Agent 负责查订单和制度，业务代码核算金额。LangGraph 保存审批进度，用户重试时拿到同一申请编号。

[看工作台](https://github.com/fangyunok/enterprise-flow-agent/blob/main/docs/assets/workbench.png) · [查看恢复测试](https://github.com/fangyunok/enterprise-flow-agent/blob/main/tests/test_workflow.py) · [查看只读工具实测](https://github.com/fangyunok/enterprise-flow-agent/blob/main/results/agent_layer_benchmark.md)

### [Multimodal Shopping Agent](https://github.com/fangyunok/multimodal-shopping-agent)　搜不到目标商品，该改召回还是改排序？

在 500 条根据商品信息生成的中文查询上，从纯向量检索改为混合检索加重排后，原商品进入前十的次数从 **334 增至 459**。剩下 41 次里，27 次在前 100 个候选里就找不到原商品，另外 14 次才是排序问题。

[查看检索实验](https://github.com/fangyunok/multimodal-shopping-agent/blob/main/results/real_text_query/hybrid_retrieval_benchmark.md) · [看导购交互测试](https://github.com/fangyunok/multimodal-shopping-agent/blob/main/frontend/tests/shopping.spec.ts)

## 评测与调试

| 项目 | 可以追查的问题 |
| --- | --- |
| [AgentQA Harness](https://github.com/fangyunok/agentqa-harness) | 回复看起来正确，工具却查错了订单，哪条断言能发现？[多工具用例](https://github.com/fangyunok/agentqa-harness/blob/main/data/cases/multi_tool.jsonl#L4) |
| [Code Review Eval Harness](https://github.com/fangyunok/code-review-eval-harness) | 模型指出了一个缺陷，同一行里另一个缺陷算漏报吗？[标注样本](https://github.com/fangyunok/code-review-eval-harness/blob/main/data/samples.jsonl#L5) |
| [DevAgent Pipeline](https://github.com/fangyunok/devagent-pipeline) | 测试失败源于需求遗漏，还是生成的代码有误？[两条失败轨迹](https://github.com/fangyunok/devagent-pipeline/blob/main/reports/latest/report.md) |
| [Agent Sidecar](https://github.com/fangyunok/agent-sidecar) | 怎样用 Go 离线统计 Claim Studio 的延迟、Token 用量和引用？[审核样例](https://github.com/fangyunok/agent-sidecar/tree/main/testdata/sample_runs) |

## 模型与业务决策

| 项目 | 实验与示例 |
| --- | --- |
| [电商导购后训练](https://github.com/fangyunok/ecommerce-llm-post-training) | Qwen 微调后把 159 元说成比 99 元便宜。[模型回答](https://github.com/fangyunok/ecommerce-llm-post-training/blob/main/outputs/evaluation/sft_1_5b_v2_extended.jsonl#L7)与[规则结果](https://github.com/fangyunok/ecommerce-llm-post-training/blob/main/outputs/evaluation/hybrid_rules_v1_extended.jsonl#L7)可以逐项对照。 |
| [FinScope](https://github.com/fangyunok/finscope-agent) | 把储蓄期限从半年改为三个月，确认前后会用哪个值？[20 组模拟场景](https://github.com/fangyunok/finscope-agent/blob/main/data/evaluation_cases.json) |
| [MovieLens 电影推荐](https://github.com/fangyunok/gnn-rl-recommender-system) | LightGCN 召回后，策略重排对多样性和召回率各有什么影响？[三组随机种子实验](https://github.com/fangyunok/gnn-rl-recommender-system/blob/main/docs/EXPERIMENT_005_MULTISEED.md) |
