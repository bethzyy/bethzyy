<div align="center">

# Yingying Zhao

**AI 应用 & Agent 开发者 · 北京**
一个人指挥一群 AI 智能体，做到"能交付产品"的程度——从联发科固件刷机到 Android APK，从评测到前端，端到端做完。

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Agent](https://img.shields.io/badge/Multi--Agent-编排-8B5CF6?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-121212?style=flat-square&logo=modelcontextprotocol&logoColor=white) ![LLM](https://img.shields.io/badge/LLM-GLM·Claude·Qwen·DeepSeek-8B5CF6?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)

🚀 一年做出 **30+ 个 AI 应用**（微信小程序 / Chrome 插件 / Android / Web / 桌面）　🤖 **懂 Agent 内部**：900 行复刻 Claude Code 核心架构　✅ **讲证据**：评测给结论、内容无出处不显示、题库全量盲审

</div>

## 我怎么用 AI 干活（核心能力）

| 环节 | 做法 | 证据 |
|---|---|---|
| 🧩 **拆活** | 把大目标拆成可验证的小任务，**并行派给多个子代理**（调研 / 实现 / 审查各司其职），我负责裁决和验收 | K8 项目：刷机、构建、题库、前端、评分 5 条线同时推进 |
| 🔍 **盯质量** | AI 产出先过机器验证（测试、盲审、统计检验），再人工抽检；**不接受"看起来对"** | 题库全量 AI 盲审 + 人工裁决；tcm-eval-harness 的"判不了就拦住" |
| 🪨 **啃硬骨头** | 让 AI 读没有文档的代码和固件（mtkclient 补丁 +1292 行、boot 镜像 ramdisk 修补），再到真机上一轮轮验证 | `flash/` 目录 + 750 行踩坑记录 |
| 🛡 **防幻觉** | 无出处不显示、零捏造、评分宁可多给分不错判——**产品规则写进代码，不靠提示词** | yaoshi、tailorCV、训练机评分 |
| 📒 **沉淀经验** | 每次踩坑写回记录，下次让 AI 先读经验再动手 | `K8刷机经验_完整记录.md`（750 行） |

## 精选项目

### 1. [iEnglish K8 → 中考英语听说训练机 + AI 学习助手](https://github.com/bethzyy/ienglish-k8-trainer) `2026.12`
一台封闭的联发科学习机（MT6737M / Android 7.0 / 1 GB，开机必须登录、没浏览器、没 ADB），改造成孩子正在用的听说训练机，**一个 125 MB 的 APK 全包**：内嵌 HTTP 服务（1300 行 Java）、兼容 WebView 56 的 ES5 前端、题库 + 528 段音频、Vosk 离线识别、本地评分 + GLM 纠偏、GLM 语音对话。
*AI 做了什么*：逆向 preloader、写 mtkclient 补丁、无 Gradle 手搓 aapt2/javac/d8 构建链、61 个题库流水线脚本。*我做了什么*：定"不错判"的评分规则、裁决盲审结果、真机验收、写成 400 行大白话指南。

<img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/home.png" width="200"> <img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/home_gaokao.png" width="200"> <img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/assistant.png" width="200">

### 2. [mvpCC — 900 行还原 Claude Code 核心](https://github.com/bethzyy/mvpCC) `2026.04`
逆向 Claude Code 架构写的教学版 CLI：Agentic Loop、5 个核心工具、流式输出、权限分级、Verbose 教学模式。**懂 Agent 内部怎么转，才能把 Agent 用好、做好。**
`TypeScript` `Anthropic SDK` `Vitest`

### 3. [tcm-eval-harness — 给结论的 LLM 评测](https://github.com/bethzyy/tcm-eval-harness) `2026.11`
换模型、改提示词，一条命令回答"比上一版变差了吗"：**过了 / 没过 / 题目太少判不了**——第三种会真的拦住流程。非劣检验 + 回归测试 + 可复现。AI 项目的质量门，就该这么做。
`Python` `统计检验` `可复现`

### 4. [tailorCV — 零捏造的简历定制](https://github.com/bethzyy/tailorCV) `2026.03`
按 JD 定制简历，**Writer-Reviewer 多模型闭环**打磨；每处修改可回溯依据（90%+ 依据覆盖），不编造经历。
`Flask` `GLM` `pdfplumber` `python-docx`

### 5. [yaoshi — 药食档案](https://github.com/bethzyy/yaoshi) `2026.11`
每味食材的性味、归经、功效、禁忌都能点回原文；**不推荐、不判体质、无出处不显示**；不同医书说法并列，不合并不打分。[在线浏览](https://bethzyy.github.io/yaoshi/)
`静态站` `引用可追溯` `反幻觉`

<details>
<summary><b>更多项目</b></summary>

- [multicc](https://github.com/bethzyy/multicc) — Windows 多终端 Claude Code 管理器：我日常同时跑多个 Agent 的工作台（Electron / React / xterm.js）
- [hotel](https://github.com/bethzyy/hotel) — 多平台酒店搜索比价（Flask / Nuxt3 / PostgreSQL / Docker / Redis）
- [KnowMeow](https://github.com/bethzyy/KnowMeow) — 猫咪行为识别微信小程序，本地优先 + 云端增强（FastAPI / OpenCV / CogVLM）
- [MDEase](https://github.com/bethzyy/MDEase) — 所见即所得的 Markdown Chrome 插件
- [PRDCopilot](https://github.com/bethzyy/PRDCopilot) — 对话式 PRD 写作助手（13 板块 / 65 分制 / 雷达图）
- [retire](https://github.com/bethzyy/retire) — 北京退休金测算与三档方案对比（Flask / GLM）
- [bigFile](https://github.com/bethzyy/bigFile) — 纯 C 的大文件分片上传系统，断点续传

</details>

## 能胜任的工作

- **AI 应用开发**：LLM 集成（GLM / Claude / Qwen / DeepSeek）、多模型路由与降级、Prompt 工程、成本控制、评测闭环
- **Agent 开发**：Agentic Loop、工具调用、MCP、Skills、多代理编排（子代理并行 + 审查 + 人工裁决）
- **端到端交付**：Android / 微信小程序 / Web / Chrome 插件 / 桌面（Electron）；底层：Linux、刷机、无 Gradle 构建

## 做事原则

- **不糊弄数据**——评测要么有结论，要么明说判不了
- **不编内容**——没有出处就不显示；评分宁可多给分、不错判
- **能落地**——每个项目都是家人朋友在真实使用的东西

---

**English** — AI application & agent developer in Beijing. I work as a one-person team directing multiple AI agents: parallel sub-agents for research, implementation and review, with machine-checked quality gates (blind review, statistical evaluation) and human verdicts. I ship end-to-end, from MediaTek firmware flashing and hand-built APKs (no Gradle) to ES5 front-ends, offline speech recognition and LLM-based scoring. Rigor is the rule: evaluations that return a verdict, content that never appears without a source. Featured: [ienglish-k8-trainer](https://github.com/bethzyy/ienglish-k8-trainer), [mvpCC](https://github.com/bethzyy/mvpCC), [tcm-eval-harness](https://github.com/bethzyy/tcm-eval-harness), [tailorCV](https://github.com/bethzyy/tailorCV), [yaoshi](https://github.com/bethzyy/yaoshi).

📫 bethz@263.net · 💼 [LinkedIn](https://www.linkedin.com/in/yingying-zhao-97aa84192/)
