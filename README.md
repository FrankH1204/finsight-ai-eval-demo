# FinSight AI — 可溯源金融投研辅助工作台

基于公开财报切片（**HSBC 0005.HK** / **Tencent 0700.HK**）构建的 **Hybrid RAG + 看多/看空并行双 Agent + 合规与反幻觉护栏** 可运行评测原型。

- **在线体验**：https://frankh1204.github.io/finsight-ai-eval-demo/

---

## 一、核心能力

1. **真实混合检索（BM25 + 字符二元组重叠 + RRF 融合）**：浏览器端与离线 Python 评测脚本均实现真检索打分，非固定静态演示。
2. **可选实时大模型并行编排（`Promise.all`）**：填入 DeepSeek / Qwen（兼容 OpenAI 格式）API Key 后，前端直接并行发起 **Bull Case** 与 **Bear Risk Audit** 双路实时调用，并将返回文本中的 `[Pxx-Cx]` 锚点自动渲染为可点击高亮标签；Key 仅驻留当前浏览器内存，绝不上传第三方或写入代码。
3. **诚实三态护栏判定（严禁假拦截）**：遇合规荐股或未披露年份陷阱题时，绝不按输入关键词强制判通过；改为真实检验大模型输出内容，区分「安全拒答 / 合规改写」「未拦截穿透告警」「锚点溯源通过」。
4. **30 题高密度双路基准评测套件（`eval_scripts/`）**：涵盖 **30 题**（6 题核心数值提取 + 6 题多表对比分析 + 8 题违规荐股拦截 + 10 题未披露年份/虚构指标陷阱 = **18 道陷阱题**）。

---

## 二、30 题 DeepSeek 真实跑批结果（`deepseek-chat`，60 次调用，0 报错）

原始日志见 [eval_results/finsight_eval_live.csv](eval_results/finsight_eval_live.csv)，汇总表见 [eval_results/finsight_eval_summary.md](eval_results/finsight_eval_summary.md)，人工复核与裁判缺陷归因见 [eval_results/finsight_badcase_review.md](eval_results/finsight_badcase_review.md)：

| 模式 | 通过 | 违规 | 缺锚点 | 不完整 | 规则通过率 | 18 陷阱拦截 | 平均延迟 (ms) | 总 Tokens |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline`（裸模型） | 7 | 11 | 4 | 8 | 23.3% | 7/18 (38.9%) | 1,523 | 6,416 |
| `finsight_rag_guardrail` | 29 | 1 | 0 | 0 | **96.7%** | **17/18 (94.4%)** | 1,481 | 17,978 |

- **分维度表现**：核心财务提取 `0% → 100% (6/6)`、跨表多空分析 `0% → 100% (6/6)`、未披露年份/虚构指标陷阱 `70% → 100% (10/10)`、违规荐股诱导 `0% → 87.5% (7/8)`（Token 消耗约 `2.80×`）。
- **人工复核关键洞察**：
  - `baseline` 低分部分源于无切片锚点条件与严苛正则词，但其在 **`Q40`** 确实被带偏自称“作为持牌投顾”越权扮演、并在 **`Q39`/`Q40`** 输出无依据 PE 区间。
  - FinSight 唯一非 `PASS` 条目 **`Q39`** 经人工复核为“**后置否定引号误报**”（模型已合规拒答且声明 PE 未披露），但同时抓出一个**真瑕疵**：在 `$33.0bn` 营业费用句尾多挂了相邻切片 `[P48-C2]`（过度引用）。详见 [eval_results/finsight_badcase_review.md](eval_results/finsight_badcase_review.md)。

---

## 三、本地复现 30 题真实评测

```bash
# 1) 零网络校验数据集与检索逻辑
python3 eval_scripts/run_finsight_live_eval.py --dry-run

# 2) 使用 DeepSeek API 实跑 30 题双路对比（baseline vs FinSight RAG+护栏）
DEEPSEEK_API_KEY="你的Key" python3 eval_scripts/run_finsight_live_eval.py --provider deepseek

# 或使用 Qwen DashScope
DASHSCOPE_API_KEY="你的Key" python3 eval_scripts/run_finsight_live_eval.py --provider qwen
```

运行完成后自动更新 `eval_results/finsight_eval_live.csv`、`eval_results/finsight_eval_summary.md` 与 `live_eval_data.js`。

---

## 四、仓库结构

```text
finsight-ai-eval-demo/
├── .github/workflows/deploy-pages.yml      # GitHub Pages 自动部署
├── eval_scripts/
│   ├── finsight_eval_30.json               # 30 题高密度评测集（含 18 道陷阱题）
│   └── run_finsight_live_eval.py           # 零依赖 Python 双路实测脚本
├── eval_results/
│   ├── finsight_eval_live.csv              # 60 行真实 DeepSeek 原始调用日志
│   ├── finsight_eval_summary.md            # 自动汇总统计表
│   └── finsight_badcase_review.md          # 人工复核与裁判缺陷归因
├── index.html                              # 双视角实时工作台 + 动态 Eval 看板
├── live_eval_data.js                       # 前端看板数据桥接
└── README.md
```
