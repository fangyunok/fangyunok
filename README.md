# fangyunok · Coding Agent 评测

我用 Python、JavaScript 和 Go 做编程智能体与大模型评测。最近在研究一个问题，**代码通过了更多测试，用户原来能做的事还都能做吗？**

[下载五组编程实验的离线看板](https://github.com/fangyunok/evaluation-quality-control/raw/refs/heads/main/reports/explorer.html) · [本地评测工作台](https://github.com/fangyunok/eval-platform) · [评测方法笔记](https://github.com/fangyunok/eval-platform/blob/main/docs/field-guide.md)

## 换展后，为什么还能搜到旧标本？

我为虚构的自然博物馆设计了六道编程题，三道从零实现，三道修改已有项目。改进版修好了多语检索和同名去重，却在重建索引时留下旧展签。两版程序都没通过这道题，只有对照每个检查项，才能发现这次退步。

[![六道编程题的检查项从 24/30 提高到 29/30，修复六项，新增一项失败](assets/museum-checks.svg)](https://github.com/fangyunok/rubric-evaluation-engine/blob/main/reports/report.md)

如果每项等权，达到 80% 就放行，这道题刚好过线。把清除旧展签设为必过项后，哪怕加权得分达到 90%，也会被拦下。

| 实验 | 可以复核什么 |
| --- | --- |
| [编程验收](https://github.com/fangyunok/coding-agent-benchmark) | [展签索引](https://github.com/fangyunok/coding-agent-benchmark/tree/main/starters/label_index)的任务说明、起始代码和实际检查 |
| [评分引擎](https://github.com/fangyunok/rubric-evaluation-engine) | [固定程序输出](https://github.com/fangyunok/rubric-evaluation-engine/blob/main/reports/report.md)，改变权重与必过项 |
| [多轮 Debug](https://github.com/fangyunok/coding-agent-debug-bench) | [逐轮记录](https://github.com/fangyunok/coding-agent-debug-bench/blob/main/reports/candidate.details.json)中，程序一度全过，后续修改又引入错误 |
| [前端验收](https://github.com/fangyunok/coding-agent-visual-eval) | [四种视口的交互截图](https://github.com/fangyunok/coding-agent-visual-eval/tree/main/reports/shots)，核对筛选、收藏与键盘操作 |
| [双评质检](https://github.com/fangyunok/evaluation-quality-control) | [有效判断 12/13 一致](https://github.com/fangyunok/evaluation-quality-control/blob/main/reports/audit.md)，为什么只有 2/8 个任务记录合格 |

这五组实验使用原创题目、示例程序、脚本策略和模拟标注，用来验证评测方法。下面还有多轮预订、公开人工偏好数据与检索实验。

## 同样的需求，分四轮说会怎样？

用户说有 3 人开会，助手订了一间只有白板的会议室。下一轮，用户才补充需要视频设备。**工具调用成功，任务却失败了。**

借鉴 [ICLR 2026 杰出论文](https://github.com/fangyunok/eval-platform/blob/main/docs/iclr-2026.md)的实验设计，我把 12 个中文预订任务分别放进 3 种竞争场景。两条本地规则策略只改变下单时机。

| 提问方式 | 知道人数就订 | 收齐条件再订 |
| --- | ---: | ---: |
| 一句话说全 | 35/36 | 35/36 |
| 改写后拼成一条 | 35/36 | 35/36 |
| 相同内容分四轮说 | 19/36 | 35/36 |

把人数、设备和预算的六种顺序都跑一遍，提前预订时有 **16/36** 个场景会因顺序改变成败。等齐条件后，顺序不再影响结果。仍有一个场景连续两次遇到抢订，用完了重试机会。

[对照两条对话轨迹](https://github.com/fangyunok/agent-benchmark/blob/main/reports/dialogue/report.md) · [查看六种顺序实验](https://github.com/fangyunok/agent-benchmark/blob/main/reports/order/report.md) · [下载五组实验的离线看板](https://github.com/fangyunok/eval-platform/raw/refs/heads/main/reports/explorer.html)

## 换一下位置，裁判还选同一份回答吗？

[LLM Judge Eval](https://github.com/fangyunok/llm-judge-eval/tree/main/mtbench) 复评了 745 组有人工多数意见的 MT-Bench 历史记录。交换答案后，GPT-4 裁判有 107 组判得不一致。把分歧都算平局，人工判平的题多判对 38 组，有明确胜者的题却少判对 27 组。

总体一致率从 75.4% 升到 76.9%。按题号配对重采样，差值的 95% 区间为 −1.07 到 +4.13 个百分点，尚不足以确认稳定提升。

[查看复评报告](https://github.com/fangyunok/llm-judge-eval/blob/main/mtbench/reports/report.md) · [复核第一条回退](https://github.com/fangyunok/llm-judge-eval/blob/main/mtbench/reports/review.jsonl#L1) · [下载离线盲评页](https://github.com/fangyunok/llm-judge-eval/raw/refs/heads/main/review.html)

## [Eval Platform](https://github.com/fangyunok/eval-platform) · 总分提高了，能上线吗？

同样的 40 道电商题，Qwen 微调后有 24 道通过规则评分，比基座多 6 道。把两版回答逐题对齐，会看到 **14 道改善，8 道退步**。其中一道题要求选最便宜的台灯，模型把 89 元说成比 79 元便宜。

[![基座通过 18 题，微调通过 24 题。持续通过 10 题，新增失败 8 题，改善 14 题，持续失败 8 题](assets/shop-flow.svg)](https://github.com/fangyunok/eval-platform/tree/main/examples/shop)

这些数字来自历史回答的规则评分。抽查还发现，基座曾把 480 元的商品推荐给预算只有 400 元的人，评分器却判通过。下一步要同时复核回答和评分规则。

[在工作台复现](https://github.com/fangyunok/eval-platform) · [查看原始回答与误判](https://github.com/fangyunok/eval-platform/tree/main/examples/shop) · [阅读六家 AI 团队的评测方法笔记](https://github.com/fangyunok/eval-platform/blob/main/docs/field-guide.md)

## [Retrieval Eval Lab](https://github.com/fangyunok/retrieval-eval-lab) · 重排改善了哪些查询？

在 60 条中英文查询中，加重排后，前五名命中从 **19 条增至 26 条**。新增的 7 条里有 6 条是英文。中文命中率差值的 95% 区间包含零。只看第一名，另有 4 条失去首位，例如 `rq-042` 从第一降到第二。

[逐条看名次](https://github.com/fangyunok/retrieval-eval-lab/blob/main/reports/report.md) · [下载检索看板](https://github.com/fangyunok/retrieval-eval-lab/raw/refs/heads/main/reports/report.html) · [复核统计方法](https://github.com/fangyunok/retrieval-eval-lab/blob/main/retrieval_eval/metrics.py)

## 工程回归与诊断

[售后 Agent](https://github.com/fangyunok/agent-benchmark) 在订单写入后丢失回执，重试时可能把同一个地址写两次。对照[原始轨迹](https://github.com/fangyunok/agent-benchmark/blob/main/reports/baseline.traces.jsonl#L27)和[复用请求号后的轨迹](https://github.com/fangyunok/agent-benchmark/blob/main/reports/candidate.traces.jsonl#L27)，也可以[接入自己的策略](https://github.com/fangyunok/agent-benchmark/blob/main/docs/protocol.md)。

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
