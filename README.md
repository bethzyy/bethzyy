<div align="center">

# Yingying Zhao

**AI 应用 & Agent 开发者 · 北京**
做 AI 应用是本职，下面这些是业余项目——业余的都做到了上线，专业的可以细聊。

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Multi-Agent](https://img.shields.io/badge/Multi--Agent-8B5CF6?style=flat-square) ![LLM](https://img.shields.io/badge/LLM-GLM·Claude·Qwen·DeepSeek-8B5CF6?style=flat-square) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

</div>

## 我怎么用 AI 干活

- **拆活** — 大目标拆成能验证的小任务，并行派给多个子代理；我负责裁决和验收
- **盯质量** — AI 的产出先过机器（测试、盲审、统计检验），再人工抽检，不接受"看起来对"
- **啃硬骨头** — 让 AI 读没文档的代码和固件，再到真机上一点点磨
- **防幻觉** — 规则写进代码，不靠提示词：无出处不显示，宁可多给分不错判

## 项目

### [iEnglish K8 → 中考英语听说训练机 + AI 学习助手](https://github.com/bethzyy/ienglish-k8-trainer) `2026.12`
一台封闭的联发科学习机（Android 7、没 ADB、开机必须登录），现在是孩子在用的听说训练机。
一个 125 MB 的 APK 全包：内嵌 HTTP 服务、ES5 前端、题库 + 528 段音频、离线语音识别、GLM 评分与语音对话。
刷机补丁、无 Gradle 的构建链、题库流水线交给 AI 写；评分规则、真机验收、400 行大白话指南由我定。

<img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/home.png" width="190"> <img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/home_gaokao.png" width="190"> <img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/assistant.png" width="190">

`Android 7` `WebView 56 / ES5` `Java` `Vosk` `GLM` `mtkclient` `aapt2 · d8 · apksigner`

### [multicc — Claude Code 多终端管理器](https://github.com/bethzyy/multicc) `2026.09`
Windows 上同时跑多个 Claude Code：平铺布局、会话存档、专注模式。
这是我日常指挥一群 Agent 的工作台——先给自己造工具。

`Electron` `React` `TypeScript` `xterm.js` `node-pty`

### [mvpCC — 900 行还原 Claude Code](https://github.com/bethzyy/mvpCC) `2026.04`
教学版 CLI：Agentic Loop、5 个核心工具、流式输出、权限分级。
懂 Agent 内部怎么转，才能把 Agent 用好。

`TypeScript` `Anthropic SDK` `Commander` `Vitest`

### [tcm-eval-harness — 给结论的 LLM 评测](https://github.com/bethzyy/tcm-eval-harness) `2026.11`
换模型、改提示词，一条命令回答"比上一版变差了吗"：过了 / 没过 / 题目太少判不了。
第三种会真的拦住流程——"没查到差别"不等于"没有差别"。

`Python` `非劣检验` `回归测试` `可复现`

<details>
<summary><b>还有几个</b></summary>
<br>

- [yaoshi](https://github.com/bethzyy/yaoshi) — 药食档案：每条说法都能点回原文，无出处不显示 `静态站` · [在线](https://bethzyy.github.io/yaoshi/)
- [MDEase](https://github.com/bethzyy/MDEase) — 像飞书一样直接编辑 .md 的 Chrome 插件 `JavaScript` `marked.js`
- [hotel](https://github.com/bethzyy/hotel) — 多平台酒店比价 `Flask` `Nuxt3` `PostgreSQL` `Docker`
- [KnowMeow](https://github.com/bethzyy/KnowMeow) — 猫咪行为识别小程序，本地优先 `微信小程序` `FastAPI` `OpenCV`
- [PRDCopilot](https://github.com/bethzyy/PRDCopilot) — 对话式 PRD 写作助手 `JavaScript`

</details>

## 看机会

AI 应用开发 · Agent 开发 · 本职就是干这个的，业余也能一个人把事做到上线

📫 bethz@263.net · 💼 [LinkedIn](https://www.linkedin.com/in/yingying-zhao-97aa84192/)

---

**English** — AI application & agent developer in Beijing. This is my day job; the projects below are what I build in my spare time — and they all ship. I run a one-person team of AI agents: parallel sub-agents, machine-checked quality gates, human verdicts. Featured: [ienglish-k8-trainer](https://github.com/bethzyy/ienglish-k8-trainer) · [multicc](https://github.com/bethzyy/multicc) · [mvpCC](https://github.com/bethzyy/mvpCC) · [tcm-eval-harness](https://github.com/bethzyy/tcm-eval-harness).
