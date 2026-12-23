![Joe-rq — Hybrid-Intelligence Autonomous Systems](assets/banner.webp)

<p align="center">
  <a href="https://github.com/Joe-rq?tab=repositories"><img src="https://img.shields.io/badge/54-public%20repos-000000?style=flat-square" alt="54 public repos"></a>
  <a href="https://joe-rq.github.io"><img src="https://img.shields.io/badge/personal%20site-joe--rq.github.io-14262b?style=flat-square" alt="personal site"></a>
  <img src="https://img.shields.io/github/followers/Joe-rq?style=flat-square&color=000000" alt="followers">
  <img src="https://img.shields.io/badge/focus-hybrid%20intelligence-000000?style=flat-square" alt="focus">
  <img src="https://img.shields.io/badge/method-prereg%20%E2%86%92%20freeze%20%E2%86%92%20verify-000000?style=flat-square" alt="method">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&pause=1200&color=000000&center=true&vCenter=true&width=560&lines=%E5%85%88%E6%8E%A2%E7%B4%A2%E8%BE%B9%E7%95%8C%EF%BC%8C%E5%86%8D%E6%8A%8A%E8%BE%B9%E7%95%8C%E8%90%BD%E6%88%90%E7%B3%BB%E7%BB%9F%E3%80%82;Human+at+both+ends+%C2%B7+Machine+in+the+middle;No+evidence+%3D+not+measured" alt="typing">
</p>

---

## 🧭 定位

**混合智能自主系统设计者** —— 先探索人与 AI 的协作边界，再把边界落成能长期自主工作的系统。

FDE 是过渡角色：人在现场把模型接进真实工作流。往前一步是设计系统本身 —— 人只在两头，前端定意图、定假设、定“什么叫通过”，后端看证据、担责任；中间的生成与验证交给机器。混合智能是设计方法，自主系统是交付物。

方法上只调两个旋钮：`V`（确认成本）与 `E`（扩展收益），`I_eff = R × V × E × M`。所有项目同一套做法：先预注册、再冻结规则、跑完再三档验证（成功 / 失败 / 不确定），没有证据就是“未测量”。

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Modal-000000?style=flat-square" alt="Modal">
</p>

---

## 🔬 现在在做的三件事

三个验证载体，共通问题都是：什么时候该人核对、什么时候可交给机器自主跑，切换的触发条件是什么。

| 载体 | 在探什么 | 关键数字 |
|---|---|---|
| **[unlimited-svg-cad](https://github.com/Joe-rq/unlimited-svg-cad)** — CAD 工程图转 SVG / DXF 工作台 | 监督微调与自蒸馏未过质量门槛后，转向推理时选优与几何校验（先探边界，再换可证实的路） | 36 张确认图平均渲染 F1 **0.9969** · 严重退化 **0/36**（能力来自推理选优，非自训模型） |
| **[ai-factor-lab](https://github.com/Joe-rq/ai-factor-lab)** — 可审计的自主研究系统 | 研究本身可不可信：假设先冻结，证据再说话 | 账本 · 预注册 · 阳性对照 · 三档裁决 · 合成数据起步；配套 [scinet-factor-validation](https://github.com/Joe-rq/scinet-factor-validation) 密封 Sharpe 4.18 |
| **[ReJev](https://github.com/Joe-rq/ReJev)** — 轻量决策模型后训练 | 决策模型如何训练、能力结论如何被可靠证明 | **52.32% → 80.27%**（四 seed 均值，SD 1.78pp）· 独立 test2 **3,800 题** · 四随机种子方差验证 |

---

## ⚡ 推理系统

同一套做法用在 LLM 推理上：先量出硬件真正把时间花在哪，再决定改哪一段；每个吞吐数字都能用一条命令重算。

| 项目 | 做了什么 | 实测 |
|---|---|---|
| **[minicpm-infer-lab](https://github.com/Joe-rq/minicpm-infer-lab)** — MiniCPM5-2B 在两款国产加速卡上的 attention 优化（FlagOS 开放计算全球挑战赛 S2） | 沐曦 C500：每层重复的序列长度准备，改成每步做一次；天数 BI-V150：prefill 的 Q 分块从 2 调到 16 | 16K 总吞吐 **+5.95%**（95% 区间 +5.40% 至 +6.51%）和 **+46.4%**（三窗均值），同条件配对自测；组委会复测：天数 +56.79%，沐曦 +4.56%（均值） |

技术报告、补丁、配对数据和复核脚本都在仓里。另有 **PascalInfer**（进行中，仓库暂未公开）：16 GB 内存、2 GiB 显存的笔记本上的端侧推理实验，用 C++ 做固定 token 回放，用 Python 做 CPU / Vulkan 配对测量，已跑通 MiniCPM5-1B 与 15B MoE 的短请求实验。

---

## 🧩 支撑层

- **[harness-lab](https://github.com/Joe-rq/harness-lab)** — AI Coding 交付治理：需求全生命周期追踪、范围门禁（可选 PreToolUse 钩子硬阻断无活跃需求或越界写入）、Review / QA / Ship 证据链随 Git 落盘，零第三方运行依赖。
- **[agent-traj-bench](https://github.com/Joe-rq/agent-traj-bench)** — 从真实 AI 编程会话里挖出的可验证修复任务（种子集），用来评测 Agent 的真实修复能力，而不是 Demo。

## 🏥 背景：从医疗信息化交付来

3 年+ 医疗信息化一线交付（HIS / LIS / PACS / 医保），习惯先问：真实问题是什么、系统边界在哪里、如何验收、出问题如何回退。这段经历现在是背景，不是主线。

- **[MedMirror](https://github.com/Joe-rq/MedMirror)** — 可复核的医疗大模型 Eval 工作流：受控协议、有界追问、来源查证、Evidence Package。30 条真实模型试次 · 284 项离线测试。
- **[MediAppHub](https://github.com/Joe-rq/MediAppHub)** — 独立交付的医疗产品：19 张表 · 17 个 API · 50+ 项测试 · 2 名真实用户持续使用至今。

---

## 📦 公开仓库

共 **54 个公开仓库（不含 fork，不含私人仓库）**，按主题列出主要的，完整列表见 [Repositories](https://github.com/Joe-rq?tab=repositories)。

**推理系统：** [minicpm-infer-lab](https://github.com/Joe-rq/minicpm-infer-lab)

**研究 / 评测：** [unlimited-svg-cad](https://github.com/Joe-rq/unlimited-svg-cad) · [ai-factor-lab](https://github.com/Joe-rq/ai-factor-lab) · [scinet-factor-validation](https://github.com/Joe-rq/scinet-factor-validation) · [ReJev](https://github.com/Joe-rq/ReJev) · [MedMirror](https://github.com/Joe-rq/MedMirror) · [iris-eval](https://github.com/Joe-rq/iris-eval) · [academic-paper-workflow](https://github.com/Joe-rq/academic-paper-workflow) · [chi-bench-dsh](https://github.com/Joe-rq/chi-bench-dsh)

**Agent / Harness：** [harness-lab](https://github.com/Joe-rq/harness-lab) · [agent-traj-bench](https://github.com/Joe-rq/agent-traj-bench) · [agent-flow-lite](https://github.com/Joe-rq/agent-flow-lite) · [EduAssistant](https://github.com/Joe-rq/EduAssistant) · [dsh-research-agent](https://github.com/Joe-rq/dsh-research-agent) · [lesson-design-agent](https://github.com/Joe-rq/lesson-design-agent) · [studymate-agent](https://github.com/Joe-rq/studymate-agent) · [rag-agent-showcase](https://github.com/Joe-rq/rag-agent-showcase) · [harness-practice](https://github.com/Joe-rq/harness-practice)

**交付 / 工具：** [MediAppHub](https://github.com/Joe-rq/MediAppHub) · [fde-delivery-os](https://github.com/Joe-rq/fde-delivery-os) · [ai-native-delivery-workbench](https://github.com/Joe-rq/ai-native-delivery-workbench) · [travel-reimbursement-agent](https://github.com/Joe-rq/travel-reimbursement-agent) · [drg-compliance-copilot](https://github.com/Joe-rq/drg-compliance-copilot) · [skills](https://github.com/Joe-rq/skills) · [siyuan-llm-wiki](https://github.com/Joe-rq/siyuan-llm-wiki) · [mcp-server-wechat](https://github.com/Joe-rq/mcp-server-wechat)

---

## ⚖️ 我的工程原则

1. **能确定性解决的，不默认交给 LLM。**
2. **先预注册、再冻结、跑完再验证。** 假设和判据跑前定死，成功 / 失败 / 不确定三档裁决，证据链可复现、可追溯、可审计 —— 没有证据就是“未测量”。
3. **没有 Eval，就不要轻易相信 Demo。** 结论必须附带证据链。
4. **最终交付的是系统，不是 Prompt。** Spec、Harness、Eval、部署、知识转移 —— 目标是下一位接手者（人或 Agent）能继续运行、测试和迭代。

## 👀 现在关注

混合智能人机协作 · CAD 图转 SVG · 因子挖掘 · 自主系统的可审计性 · LLM 推理系统

## 📫 联系方式

- 个人主页（作品与证据链总览）: [joe-rq.github.io](https://joe-rq.github.io)
- GitHub: [@Joe-rq](https://github.com/Joe-rq)
- Hugging Face: [@joe-q](https://huggingface.co/joe-q)
- Email: [qrq-hit@foxmail.com](mailto:qrq-hit@foxmail.com)

> 先探索边界，再把边界落成系统。
