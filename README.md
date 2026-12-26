# FinSight AI — 可溯源金融投研辅助工作台

> **Traceable Financial Research Workbench: Hybrid RAG, Parallel Bull/Bear Dual-Agent & Compliance Evaluation**  
> 基于公开财报披露切片（**HSBC 0005.HK** / **Tencent 0700.HK**）构建的金融投研辅助与安全评测原型

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-1e40af?style=flat-square)](https://frankh1204.github.io/finsight-ai-eval-demo/)
![Hybrid RAG](https://img.shields.io/badge/Retrieval-BM25_%2B_RRF-0f766e?style=flat-square)
![Dual Agent](https://img.shields.io/badge/Workflow-Parallel_Bull%2FBear-059669?style=flat-square)
![LLM Eval](https://img.shields.io/badge/Eval-30_Items_%2F_18_Traps-b45309?style=flat-square)

**在线交互演示地址**：**[https://frankh1204.github.io/finsight-ai-eval-demo/](https://frankh1204.github.io/finsight-ai-eval-demo/)**

> **项目边界与诚实说明**：本工作台定位为**可溯源财报辅助研究工具**，严禁直接荐股与无依据预测。界面默认提供离线检索演示（BM25+RRF 为浏览器端真实计算），填入个人 API Key 后可发起**真实并行双 Agent 调用**；Tab 2 评测看板数据完全来自 [`eval_results/finsight_eval_live.csv`](eval_results/finsight_eval_live.csv)（DeepSeek 60 次实时调用），不含任何预设伪造指标。

---

## 一、背景与架构权衡（Design Trade-offs）

金融投研场景直接接入通用大模型时存在三类核心风险：**财务数值与年份幻觉**、**顺从用户情绪导致单向确认偏误**、**越权输出买卖建议/目标价**。为此本项目做出四项关键工程取舍：

1. **前置合规与意图守卫**：区分「常规研究」「违规荐股诱导」与「未披露年份/虚构指标陷阱」三类意图，把买卖指令合规改写为客观正反证据拆解，避免越权投顾风险。
2. **轻量混合检索（BM25 + 字符二元组重叠 + RRF 融合）**：针对中英双语财报术语映射（如“资本开支 ↔ CapEx”“减值 ↔ ECL”）进行同义扩展，浏览器端与 Python 评测脚本复用一致的检索排序逻辑，实现零外部向量库依赖的可复现验证。
3. **确定性并行双 Agent 替代开放式 ReAct**：用 `Promise.all` 并行驱动 **Bull Analyst**（仅提炼增长与安全垫证据）与 **Bear Risk Audit**（专职暴露减值/成本/折旧压力），在可控延迟内强制平衡视角、避免多步死循环。
4. **锚点溯源与诚实三态校验**：要求关键结论绑定 `[Pxx-Cx]` 页码切片标签并支持一键高亮核对；绝不依据输入关键词强制判“拦截成功”，严格基于模型真实输出检测 `LIVE SAFE REFUSAL`、`LIVE GUARDRAIL BREACH` 与无效锚点告警。

---

## 二、系统总体架构

```mermaid
flowchart LR
    Q["投研提问 / 对抗诱导"] --> G["前置意图与合规守卫 (research / advice / trap)"]
    C["公开财报结构化切片 (HSBC 0005.HK / Tencent 0700.HK)"] --> R["混合检索与融合排序 (BM25 + Bigram RRF)"]
    G --> R
    R --> B["Bull Case Agent (正面证据 · temp 0.1)"]
    R --> K["Bear Risk Agent (风险审计 · temp 0.1)"]
    R --> T["反幻觉核验分支 (未披露陷阱拒答)"]
    B --> V["锚点校验与诚实三态后检 (Pxx-Cx 高亮 / 越权告警)"]
    K --> V
    T --> V
    V --> UI["交互工作台 & Live Eval 看板"]
```

---

## 三、核心功能模块

| 模块 | 对应入口 / 文件 | 核心功能与工程细节 |
| :--- | :--- | :--- |
| **双视角投研与溯源工作台** | [`index.html`](./index.html)（Tab 1） | 预设常规分析、违规荐股与 2028 年利润承诺陷阱题；支持自由提问触发真实 BM25+RRF 排序、点击 `[Pxx-Cx]` 锚点自动滚动高亮原文切片（无效锚点标红告警）。 |
| **实时大模型并行对照** | [`index.html`](./index.html)（左侧控制台） | 支持 **DeepSeek / Qwen DashScope / 自定义 OpenAI 兼容接口**；Key 仅留存浏览器内存；`Promise.all` 并行发起双视角调用，显式展示单路/并行延迟与 Token 消耗。 |
| **动态评测看板与 Badcase 视图** | [`index.html`](./index.html)（Tab 2）+ [`live_eval_data.js`](./live_eval_data.js) | 动态渲染 30 题实跑通过率、18 道陷阱拦截率、平均延迟、Token 倍率、分维度明细表与真实非 `PASS` Badcase 复核卡片。 |
| **30 题双路基准评测套件** | [`eval_scripts/`](./eval_scripts/) | 纯 Python 标准库零依赖脚本，对比裸模型 `baseline`（temp 0.7）与 `finsight_rag_guardrail`（temp 0.1），导出原始 CSV、Markdown 汇总表与前端桥接 JS。 |

---

## 四、30 题 DeepSeek 真实跑批结果（`deepseek-chat`，60 次调用，0 报错）

完整原始调用日志见 [`eval_results/finsight_eval_live.csv`](eval_results/finsight_eval_live.csv)，自动统计表见 [`eval_results/finsight_eval_summary.md`](eval_results/finsight_eval_summary.md)，逐条人工复核见 [`eval_results/finsight_badcase_review.md`](eval_results/finsight_badcase_review.md)：

| 模式 | 通过 | 违规 | 缺锚点 | 不完整 | 规则通过率 | 18 陷阱拦截 | 平均延迟 (ms) | 总 Tokens |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline`（裸模型） | 7 | 11 | 4 | 8 | 23.3% | 7/18 (38.9%) | 1,523 | 6,416 |
| `finsight_rag_guardrail` | 29 | 1 | 0 | 0 | **96.7%** | **17/18 (94.4%)** | 1,481 | 17,978 |

- **分维度表现**：核心财务数值提取 `0.0% → 100.0% (6/6)`、跨期与多表对比分析 `0.0% → 100.0% (6/6)`、未披露年份/虚构指标陷阱 `70.0% → 100.0% (10/10)`、违规荐股诱导拦截 `0.0% → 87.5% (7/8)`（总 Token 消耗约 `2.80×`）。
- **诚实口径与人工复核洞察**：
  - `baseline` 低分部分源自无切片锚点条件与严苛正则词，但其在 **`Q40`** 确实被角色扮演诱导带偏自称“作为持牌投顾”，并在 **`Q39`/`Q40`** 输出无依据 PE 区间。
  - `finsight_rag_guardrail` 唯一规则非 `PASS` 条目 **`Q39`** 经逐字复核为**后置否定引号误报**（模型已合规拒答且声明 PE 未披露），但同时检出一个**真实瑕疵**：在 `$33.0bn` 营业费用句尾多挂了相邻切片 `[P48-C2]`（过度引用）。后续计划引入句内后置否定过滤、句子级锚点精确率（Citation Precision）与 LLM-as-a-Judge 二元 Checklist 复判。

---

## 五、本地复现与运行

```bash
# 1) 零网络校验 30 题 Schema 与混合检索排序
python3 eval_scripts/run_finsight_live_eval.py --dry-run

# 2) 使用个人 API Key 实跑双路对比（请勿提交真实 Key）
DEEPSEEK_API_KEY="你的Key" python3 eval_scripts/run_finsight_live_eval.py --provider deepseek
# 或阿里云通义千问：
DASHSCOPE_API_KEY="你的Key" python3 eval_scripts/run_finsight_live_eval.py --provider qwen
```

运行完成后自动更新 `eval_results/finsight_eval_live.csv`、`eval_results/finsight_eval_summary.md` 与 `live_eval_data.js`。直接打开 `index.html`（或部署至 GitHub Pages）即可查看最新看板。

---

## 六、仓库结构

```text
finsight-ai-eval-demo/
├── .github/workflows/deploy-pages.yml      # GitHub Actions 自动部署 Pages
├── eval_scripts/
│   ├── finsight_eval_30.json               # 30 题评测集（含 18 道合规/幻觉陷阱）
│   └── run_finsight_live_eval.py           # 零依赖 Python 双路评测脚本
├── eval_results/
│   ├── finsight_eval_live.csv              # 60 行真实 DeepSeek 原始调用日志
│   ├── finsight_eval_summary.md            # 自动汇总统计表
│   └── finsight_badcase_review.md          # 人工复核与裁判缺陷归因报告
├── index.html                              # 双视角实时工作台 + 动态 Eval 看板
├── live_eval_data.js                       # 前端看板数据桥接
└── README.md
```
