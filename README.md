<div align="center">

<img src="./assets/atlas-terminal-v6.svg" alt="Qingtian Yi (Atlas) — LLM Post-Training & Agent Harness" width="100%">

<p><strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a></p>

<a href="https://github.com/Josepheeeee?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Repositories"></a>
<a href="mailto:qingtianyi3@gmail.com"><img src="https://img.shields.io/badge/Email-qingtianyi3%40gmail.com-2458B8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
<img src="https://img.shields.io/badge/M.S.%20Data%20Science-CUHK--Shenzhen-4338CA?style=for-the-badge" alt="CUHK-Shenzhen">

</div>

## 👋 Hi, I’m Qingtian Yi (Atlas)

### LLM Algorithm & Agent Harness Engineer · Post-Training · Data Synthesis · Automated Evaluation

M.S. candidate in Data Science at **The Chinese University of Hong Kong, Shenzhen** (Class of 2028; B.A. at **Dalian University of Technology**, Top 6%). Previously an LLM Algorithm Intern on the AI Agent Algorithm team at **Tinet Cloud (天润云)**, working across controllable multi-turn trajectory synthesis, 8×H20 27B LoRA SFT / vLLM serving, data quality forensics, and calibrated LLM-as-a-Judge & hybrid rubric evaluation.

<table>
<tr>
<td width="50%" valign="top">

**Research & Engineering Focus**

<code>LLM Post-Training (SFT / GRPO)</code> <code>Agent Harness</code><br>
<code>Trajectory Synthesis</code> <code>LLM-as-a-Judge Calibration</code><br>
<code>Hybrid Retrieval &amp; Context Governance</code> <code>Failure Attribution</code>

</td>
<td width="50%" valign="top">

**Engineering Principles**

Deterministic safety contracts before model claims<br>
Leakage-safe holdout splits · explicit verification boundaries<br>
Reproducible runs · honest reporting of non-significant gains

</td>
</tr>
</table>

---

## ✨ Featured Work

<table>
<tr>
<td width="50%" valign="top">

### 🛍️ [Globex Shopping Agent](https://github.com/Josepheeeee/globex-shopping-agent)

Cross-border multi-turn shopping agent and resumable harness built with `AgentScope 2.x + FastAPI + AG-UI/SSE + React 18` and reusable `agent-core`.

- **Retrieval & Context:** `BM25 + Qdrant RRF + Cross-Encoder` **Recall@5 98.96%** (+4.17 pct vs. dense); pressure-triggered compaction cuts real input tokens by **35.85%** on a 36-run long-horizon verification split.
- **Safety & Gates:** 4-tuple loop detection, HITL idempotent stock transactions, **472 deterministic safety contracts + 12/12 real-model smoke checks**, and a **600-case** family-grouped Skill suite.

</td>
<td width="50%" valign="top">

### ⚖️ [Shopping Process Judge](https://github.com/Josepheeeee/shopping-process-judge)

Reward v3 stabilization and VitaBench-style sliding-window process evaluation for long-horizon shopping trajectories.

- **Design:** 10-turn windows with 2-turn overlap scoring search, candidate selection, evidence grounding, decision making, and termination with quote-first evidence gating.
- **Discipline:** Separates invalid rewards from zero scores, pins dataset SHA-256 hashes, and pairs offline rule checks with calibrated small-Judge & cloud 27B LoRA scripts.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 [Retail Agent Eval](https://github.com/Josepheeeee/retail-agent-eval)

Trustworthy stratified trajectory grading and failure-localized feedback loop for retail service agents on **τ-bench**.

- **Design:** Six-layer business rubric with strict `error_type`, `earliest_error_event`, and evidence support contracts (`direct / inferred / none`) — never forces hallucinated root causes.
- **Discipline:** Separates ruler calibration (human blind packets + verbosity robustness checks) from official terminal pass rate so Judge drift is never mistaken for agent improvement.

</td>
<td width="50%" valign="top">

### 🧪 [Foundation Model Eval](https://github.com/Josepheeeee/foundation-model-eval)

Reproducible foundation-model capability measurement and equal-budget, evaluation-driven **LightSFT** data selection (`Qwen3-8B/4B-Base`).

- **Design:** Fixed completion protocols and deterministic grading across GSM8K, SVAMP, MMLU-Pro, BBH, IFEval, HumanEval+, and RULER without inventing arbitrary composite scores.
- **Discipline:** Length-stratified equal-budget B1 vs. error-weighted B2 selection, contamination checks, LlamaFactory 4-GPU LoRA export, and paired bootstrap 95% CI reporting.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🛒 [ShopAlign — Shopping Agent Post-Training](https://github.com/Josepheeeee/shopping-agent-posttraining)

Reproducible **LoRA SFT + veRL GRPO** post-training and evaluation pipeline for long-horizon shopping agents.

- **Measured Result:** Baseline **1.0%** → SFT **57.0%** → GRPO **58.5%**, transparently documenting that the current SFT→GRPO delta is not statistically significant.

</td>
<td width="50%" valign="top">

### 🧩 [DeepVision NL2SQL](https://github.com/Josepheeeee/deepvision-nl2sql)

Stateful NL2SQL agent combining table routing, schema-aware semantic parsing, constrained DSL, deterministic SQL compilation, and read-only **MCP** tools.

- **Architecture:** The LLM owns semantic mapping while deterministic code strictly enforces SQL syntax, schema contracts, and read-only execution boundaries.

</td>
</tr>
</table>

<details>
<summary>More Engineering Projects (Document AI &amp; Full-Stack Quality Monitoring)</summary>
<br>

- **[AFAC Document Repair](https://github.com/Josepheeeee/afac-document-repair)** — Conservative table-structure repair for complex financial documents via directional morphology and regression checks (Team B-rank #7).
- **[Seagate Fail Monitor](https://github.com/Josepheeeee/seagate-fail-monitor)** — Local synthetic-data reproduction of a manufacturing quality-monitoring workflow (FastAPI + React) with deterministic failure injection and recovery paths.

</details>

---

## 🧰 Core Stack

**Post-Training & Serving**
<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/LLaMA--Factory-1E293B?style=flat-square" alt="LLaMA-Factory">
  <img src="https://img.shields.io/badge/vLLM-0F766E?style=flat-square" alt="vLLM">
  <img src="https://img.shields.io/badge/veRL-15803D?style=flat-square" alt="veRL">
  <img src="https://img.shields.io/badge/LoRA%20SFT%20%2F%20GRPO-4338CA?style=flat-square" alt="LoRA SFT / GRPO">
  <img src="https://img.shields.io/badge/Liger--Kernel-7C3AED?style=flat-square" alt="Liger-Kernel">
</p>

**Agent Harness & Evaluation**
<p>
  <img src="https://img.shields.io/badge/AgentScope%202.x-1D4ED8?style=flat-square" alt="AgentScope">
  <img src="https://img.shields.io/badge/AG--UI%20%2F%20SSE-0284C7?style=flat-square" alt="AG-UI / SSE">
  <img src="https://img.shields.io/badge/MCP-0F766E?style=flat-square" alt="MCP">
  <img src="https://img.shields.io/badge/LLM--as--a--Judge-B45309?style=flat-square" alt="LLM-as-a-Judge">
  <img src="https://img.shields.io/badge/OpenTelemetry-4338CA?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry">
  <img src="https://img.shields.io/badge/Langfuse-111827?style=flat-square" alt="Langfuse">
</p>

**Systems, Retrieval & Runtime**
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

## 🧭 How I Build

~~~text
problem framing → explicit data & tool contracts → controllable synthesis / SFT
                → deterministic harness guards → calibrated paired evaluation → honest conclusion
~~~

I prefer a sharp, verified boundary over an impressive but unsubstantiated headline. Every repository states its exact implementation scope, dataset splits, and the fastest deterministic path to inspect or reproduce it.

<div align="center">
  <sub>Thanks for visiting · Reach out at <a href="mailto:qingtianyi3@gmail.com">qingtianyi3@gmail.com</a> or explore the repositories above.</sub>
</div>
