<div align="center">

<img src="./assets/atlas-terminal-v7.svg" alt="易擎天 (Atlas) — 大模型后训练与 Agent Harness" width="100%">

<p><a href="./README.md">English</a> · <strong>简体中文</strong></p>

<a href="https://github.com/Josepheeeee?tab=repositories"><img src="https://img.shields.io/badge/浏览项目仓库-181717?style=for-the-badge&logo=github&logoColor=white" alt="浏览项目仓库"></a>
<a href="mailto:qingtianyi3@gmail.com"><img src="https://img.shields.io/badge/联系邮箱-qingtianyi3%40gmail.com-2458B8?style=for-the-badge&logo=gmail&logoColor=white" alt="联系邮箱"></a>
<img src="https://img.shields.io/badge/数据科学硕士-香港中文大学（深圳）-4338CA?style=for-the-badge" alt="香港中文大学（深圳）">

</div>

## 👋 你好，我是易擎天（Atlas）

### 大模型算法与 Agent Harness 工程师 · 后训练 · 数据合成 · 自动化评测

**香港中文大学（深圳）** 数据科学理学硕士在读（2028 届；本科 **大连理工大学** 985，专业前 6%）。曾任 **天润云（Tinet Cloud）** AI 智能体算法团队大模型算法实习生，深耕可控多轮轨迹合成、8×H20 27B LoRA SFT 与 vLLM 部署、SFT 数据质量诊断，以及高信度 LLM-as-a-Judge 校准与条件激活细则混合评测。

---

## ✨ 可视化项目展板

> 点击下方任意项目卡片，即可直达对应仓库查看源码、架构图与可复现评测脚本。

### 🛍️ 主打个人项目

<a href="https://github.com/Josepheeeee/globex-shopping-agent">
  <img src="./assets/card-globex-hero.svg" alt="Globex 跨境电商多轮选购 Agent 与可恢复 Harness 工程" width="100%">
</a>

<details>
<summary>📸 展开预览 Globex 七页移动端界面总览（首页 · 商品会话 · 收藏 · 订单 · 长期偏好 · 扩展中心 · 自动化）</summary>
<br>
<p align="center">
  <a href="https://github.com/Josepheeeee/globex-shopping-agent">
    <img src="https://raw.githubusercontent.com/Josepheeeee/globex-shopping-agent/main/assets/readme/globex-app-overview.png" alt="Globex 七页移动端总览图" width="100%">
  </a>
</p>
</details>

### 🔬 大模型后训练与自动化评测

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Josepheeeee/shopping-process-judge">
    <img src="./assets/card-process-judge.svg" alt="Shopping Process Judge 购物过程评测" width="100%">
  </a>
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Josepheeeee/retail-agent-eval">
    <img src="./assets/card-retail-eval.svg" alt="Retail Agent Eval 零售服务 Agent 分层评测" width="100%">
  </a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Josepheeeee/foundation-model-eval">
    <img src="./assets/card-foundation-eval.svg" alt="Foundation Model Eval 基座评测与 LightSFT 数据选择" width="100%">
  </a>
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Josepheeeee/shopping-agent-posttraining">
    <img src="./assets/card-shopalign.svg" alt="ShopAlign 长程购物 Agent 后训练" width="100%">
  </a>
</td>
</tr>
</table>

### 🧩 系统工程与应用 AI

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/Josepheeeee/deepvision-nl2sql">
    <img src="./assets/card-deepvision.svg" alt="DeepVision NL2SQL" width="100%">
  </a>
</td>
<td width="50%" valign="top">
  <a href="https://github.com/Josepheeeee/afac-document-repair">
    <img src="./assets/card-afac.svg" alt="AFAC 金融文档表格结构修复" width="100%">
  </a>
</td>
</tr>
</table>

<sub>更多工程仓库：<a href="https://github.com/Josepheeeee/seagate-fail-monitor"><strong>Seagate Fail Monitor</strong></a> —— 基于合成数据的制造质量监控全栈演示（FastAPI + React），支持确定性故障注入与恢复验证。</sub>

---

## 🧭 闭环工程方法

<img src="./assets/closed-loop-v1.svg" alt="大模型与 Agent 闭环工程方法图" width="100%">

我更愿意保留一条清晰且经过验证的边界，也不会给出看似亮眼却缺乏证据支撑的结论。每个项目 README 都标注了当前实现边界、数据切分口径以及最快的本地复现路径。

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

<div align="center">
  <sub>感谢访问 · 欢迎通过 <a href="mailto:qingtianyi3@gmail.com">qingtianyi3@gmail.com</a> 联系，或点击上方项目卡片直达仓库。</sub>
</div>
