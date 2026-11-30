<div align="center">

<img src="./assets/atlas-terminal-v6.svg" alt="易擎天 (Atlas) — 大模型后训练与 Agent Harness" width="100%">

<p><a href="./README.md">English</a> · <strong>简体中文</strong></p>

<a href="https://github.com/Josepheeeee?tab=repositories"><img src="https://img.shields.io/badge/浏览项目仓库-181717?style=for-the-badge&logo=github&logoColor=white" alt="浏览项目仓库"></a>
<a href="mailto:qingtianyi3@gmail.com"><img src="https://img.shields.io/badge/联系邮箱-qingtianyi3%40gmail.com-2458B8?style=for-the-badge&logo=gmail&logoColor=white" alt="联系邮箱"></a>
<img src="https://img.shields.io/badge/数据科学硕士-香港中文大学（深圳）-4338CA?style=for-the-badge" alt="香港中文大学（深圳）">

</div>

## 👋 你好，我是易擎天（Atlas）

### 大模型算法与 Agent Harness 工程师 · 后训练 · 数据合成 · 自动化评测

**香港中文大学（深圳）** 数据科学理学硕士在读（2028 届；本科 **大连理工大学** 985，专业前 6%）。曾任 **天润云（Tinet Cloud）** AI 智能体算法团队大模型算法实习生，深耕可控多轮轨迹合成、8×H20 27B LoRA SFT 与 vLLM 部署、SFT 数据质量诊断，以及高信度 LLM-as-a-Judge 校准与条件激活细则混合评测。

<table>
<tr>
<td width="50%" valign="top">

**核心方向**

<code>大模型后训练（SFT / GRPO）</code> <code>Agent Harness</code><br>
<code>多轮轨迹合成</code> <code>LLM-as-a-Judge 校准</code><br>
<code>混合检索与上下文治理</code> <code>失败归因（RCA）</code>

</td>
<td width="50%" valign="top">

**工程原则**

确定性安全契约优先于模型结论<br>
防泄漏留出切分 · 明确标注验证边界<br>
实验可复现 · 如实披露未显著增益与局限

</td>
</tr>
</table>

---

## ✨ 代表项目

<table>
<tr>
<td width="50%" valign="top">

### 🛍️ [Globex · 跨境电商多轮选购 Agent](https://github.com/Josepheeeee/globex-shopping-agent)

基于 `AgentScope 2.x + FastAPI + AG-UI/SSE + React 18` 构建的 DDD 分层多智能体 Runtime 与可复用 `agent-core` 底座。

- **检索与上下文**：`BM25 + Qdrant RRF + Cross-Encoder` 混合精排留出集 **Recall@5 达 98.96%**（较纯向量 +4.17pct）；压力触发式上下文压缩在 36 次长对话复核中实现真实输入 Token 下降 **35.85%**。
- **护栏与门禁**：四元组无进展循环检测、人工审批幂等扣库存、**472 项确定性安全契约 + 12/12 真实模型冒烟**双轨门禁及 **600 条**按家族留出的 Skill 场景评测。

</td>
<td width="50%" valign="top">

### ⚖️ [Shopping Process Judge · 购物过程评测](https://github.com/Josepheeeee/shopping-process-judge)

面向长程购物 Agent 轨迹的 Reward v3 稳定性校验与 VitaBench 风格滑动窗口过程裁判工程。

- **设计要点**：10 轮一窗、2 轮重叠，先引用原文再对搜索、候选、证据、决策、终止五维度逐窗打分与向后传递。
- **严谨边界**：区分无效 reward 与 0 分，锁定数据集 SHA-256 指纹，配套离线规则对比与云端 27B LoRA 训练脚本。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [Retail Agent Eval · 零售服务 Agent 分层评测](https://github.com/Josepheeeee/retail-agent-eval)

以 τ-bench 零售任务为可执行环境的分层轨迹评分、证据校验与失败归因驱动优化框架。

- **设计要点**：六层业务 Rubric 绑定 `error_type`、`earliest_error_event` 与证据支持级别（`direct / inferred / none`），拒绝强迫模型编造根因。
- **严谨边界**：将评判尺子校准（盲标包 + 冗长干扰鲁棒性检查）与官方终态通过率严格分离，避免把 Judge 波动误当成助手提升。

</td>
<td width="50%" valign="top">

### 🧪 [Foundation Model Eval · 基座评测与 LightSFT 选样](https://github.com/Josepheeeee/foundation-model-eval)

固定协议基座能力测量与评测驱动的等预算 LightSFT 数据选择框架（面向 `Qwen3-8B/4B-Base`）。

- **设计要点**：覆盖 GSM8K、SVAMP、MMLU-Pro、BBH、IFEval、HumanEval+ 与 RULER，坚持原生确定性指标、不拼凑无依据总分。
- **严谨边界**：长度分层等预算 B1 vs 错题加权 B2 对照、防污染检查、LlamaFactory 4 卡 LoRA 配置导出及配对 Bootstrap 95% CI 统计。

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛒 [ShopAlign · 购物 Agent 后训练闭环](https://github.com/Josepheeeee/shopping-agent-posttraining)

面向长程购物 Agent 的可复现 **LoRA SFT + veRL GRPO** 后训练与评测流水线。

- **实测结果**：Baseline **1.0%** → SFT **57.0%** → GRPO **58.5%**，并如实说明当前 SFT→GRPO 差值尚未达到统计显著。

</td>
<td width="50%" valign="top">

### 🧩 [DeepVision NL2SQL · 有状态查询智能体](https://github.com/Josepheeeee/deepvision-nl2sql)

结合数据表路由、Schema 感知语义解析、受约束 DSL、确定性 SQL 编译与只读 **MCP** 工具的自然语言查询系统。

- **架构亮点**：LLM 专注语义映射，确定性代码牢牢掌控 SQL 结构合法性与只读执行安全边界。

</td>
</tr>
</table>

<details>
<summary>更多工程项目（文档智能与全栈质量监控）</summary>
<br>

- **[AFAC Document Repair](https://github.com/Josepheeeee/afac-document-repair)** — 面向复杂金融表格的保守式结构修复方案（团队 B 榜第 7，聚焦表头修复与回归覆盖）。
- **[Seagate Fail Monitor](https://github.com/Josepheeeee/seagate-fail-monitor)** — 基于合成数据的制造质量监控全栈演示（FastAPI + React），支持确定性故障注入与恢复验证。

</details>

---

## 🧰 核心技术栈

**大模型后训练与推理**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/LLaMA--Factory-1E293B?style=flat-square" alt="LLaMA-Factory">
  <img src="https://img.shields.io/badge/vLLM-0F766E?style=flat-square" alt="vLLM">
  <img src="https://img.shields.io/badge/veRL-15803D?style=flat-square" alt="veRL">
  <img src="https://img.shields.io/badge/LoRA%20SFT%20%2F%20GRPO-4338CA?style=flat-square" alt="LoRA SFT / GRPO">
  <img src="https://img.shields.io/badge/Liger--Kernel-7C3AED?style=flat-square" alt="Liger-Kernel">
</p>

**评测与 Agent Harness**
<p>
  <img src="https://img.shields.io/badge/AgentScope%202.x-1D4ED8?style=flat-square" alt="AgentScope">
  <img src="https://img.shields.io/badge/AG--UI%20%2F%20SSE-0284C7?style=flat-square" alt="AG-UI / SSE">
  <img src="https://img.shields.io/badge/MCP-0F766E?style=flat-square" alt="MCP">
  <img src="https://img.shields.io/badge/LLM--as--a--Judge-B45309?style=flat-square" alt="LLM-as-a-Judge">
  <img src="https://img.shields.io/badge/OpenTelemetry-4338CA?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry">
  <img src="https://img.shields.io/badge/Langfuse-111827?style=flat-square" alt="Langfuse">
</p>

**系统底座与混合检索**
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/React%2018-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 18">
  <img src="https://img.shields.io/badge/Qdrant-DC2626?style=flat-square" alt="Qdrant">
  <img src="https://img.shields.io/badge/Redis%20Streams-B91C1C?style=flat-square&logo=redis&logoColor=white" alt="Redis Streams">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

---

## 🧭 我的工程方法

~~~text
问题定义 → 明确数据与工具契约 → 可控轨迹合成 / SFT
        → 确定性 Harness 护栏 → 校准配对评测 → 如实结论
~~~

我更愿意保留一条清晰且经过验证的边界，也不会给出看似亮眼却缺乏证据支撑的结论。每个项目 README 都标注了当前实现边界、数据切分口径以及最快的本地复现路径。

<div align="center">
  <sub>感谢访问 · 欢迎通过 <a href="mailto:qingtianyi3@gmail.com">qingtianyi3@gmail.com</a> 联系，或直接浏览上方项目仓库。</sub>
</div>
