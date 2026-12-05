<div align="center">

# Yingying Zhao

**AI 应用 & Agent 开发者 · 北京**
把大模型做成真能用的产品——从固件刷机到 APK、从评测到前端，一个人端到端交付。

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![LLM](https://img.shields.io/badge/LLM-GLM·Claude·Qwen-8B5CF6?style=flat-square)

</div>

## 我能做什么

| | |
|---|---|
| 🧠 **Agent & LLM 工程** | Agentic Loop、Writer-Reviewer 多模型闭环、带统计结论的模型评测、反幻觉（无出处不显示） |
| 📱 **端到端产品化** | Android APK（无 Gradle 手工构建）/ 微信小程序 / Chrome 插件 / Web 全栈；离线语音识别 + 云端 ASR |
| 🔧 **底层折腾能力** | 联发科平台刷机：mtkclient 补丁、preloader、boot 镜像 ramdisk 修补，把一台没有 ADB 的封闭学习机开出来 |
| 🛡 **质量洁癖** | 题库盲审 + 人工裁决；评分"宁可多给分、不错判"；评测要么有结论要么明说判不了 |

## 精选项目

### 1. [iEnglish K8 → 中考英语听说训练机 + AI 学习助手](https://github.com/bethzyy/ienglish-k8-trainer) `2026.12`
把一台闲置的封闭学习机（MT6737M / Android 7.0 / 1 GB，开机必须登录、没浏览器、没 ADB）改造成孩子正在用的听说训练机。一个 125 MB 的 APK 全包：内嵌 HTTP 服务、兼容 WebView 56 的 ES5 前端、题库 + 528 段音频、Vosk 离线识别；评分 = 本地关键词算法 + GLM 纠偏，按北京中考机考流程出模拟考成绩单。附带 K8 开 ADB 的完整刷机方法和 400 行大白话改造指南。

<img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/home.png" width="200"> <img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/home_gaokao.png" width="200"> <img src="https://raw.githubusercontent.com/bethzyy/ienglish-k8-trainer/main/docs/images/assistant.png" width="200">

`Android 7` `WebView 56 / ES5` `Vosk` `GLM` `mtkclient` `aapt2 · d8 · apksigner`

### 2. [tcm-eval-harness — 给结论的 LLM 评测](https://github.com/bethzyy/tcm-eval-harness) `2026.11`
换一个模型、改一段提示词，一条命令回答"比上一版变差了吗"：**过了 / 没过 / 题目太少判不了**——第三种会真的拦住流程，因为"没查到差别"不等于"没有差别"。非劣检验 + 回归测试 + 可复现，不是排行榜。
`Python` `统计检验` `可复现`

### 3. [mvpCC — 900 行还原 Claude Code 核心](https://github.com/bethzyy/mvpCC) `2026.04`
逆向 Claude Code 架构写的教学版 CLI：Agentic Loop、5 个核心工具、流式输出、权限分级、Verbose 教学模式。
`TypeScript` `Anthropic SDK` `Vitest`

### 4. [tailorCV — 零捏造的简历定制](https://github.com/bethzyy/tailorCV) `2026.03`
按 JD 定制简历，Writer-Reviewer 多模型闭环打磨；每处修改都能回溯依据（90%+ 依据覆盖），不编造经历。
`Flask` `GLM` `pdfplumber` `python-docx`

### 5. [yaoshi — 药食档案](https://github.com/bethzyy/yaoshi) `2026.11`
每味食材的性味、归经、功效、禁忌都能点回原文；不推荐、不判体质、**无出处不显示**；不同医书说法并列，不合并不打分。[在线浏览](https://bethzyy.github.io/yaoshi/)
`静态站` `引用可追溯`

<details>
<summary><b>更多项目</b></summary>

- [multicc](https://github.com/bethzyy/multicc) — Windows 多终端 Claude Code 管理器（Electron / React / xterm.js / node-pty）
- [hotel](https://github.com/bethzyy/hotel) — 多平台酒店搜索比价（Flask / Nuxt3 / PostgreSQL / Docker / Redis）
- [KnowMeow](https://github.com/bethzyy/KnowMeow) — 猫咪行为识别微信小程序，本地优先 + 云端增强（FastAPI / OpenCV / CogVLM）
- [MDEase](https://github.com/bethzyy/MDEase) — 所见即所得的 Markdown Chrome 插件
- [PRDCopilot](https://github.com/bethzyy/PRDCopilot) — 对话式 PRD 写作助手（13 板块 / 65 分制 / 雷达图）
- [retire](https://github.com/bethzyy/retire) — 北京退休金测算与三档方案对比（Flask / GLM）
- [bigFile](https://github.com/bethzyy/bigFile) — 纯 C 的大文件分片上传系统，断点续传

</details>

## 做事原则

- **不糊弄数据**——评测要么有结论，要么明说判不了
- **不编内容**——没有出处就不显示；评分宁可多给分、不错判
- **能落地**——每个项目都是家人朋友在真实使用的东西

---

**English** — AI application & agent developer based in Beijing. I ship end-to-end on my own: from MediaTek firmware flashing to hand-built APKs (no Gradle), embedded HTTP servers, WebView-56-era ES5 front-ends, offline speech recognition and LLM-assisted scoring. I care about rigor: evaluations that return a verdict, content that never appears without a source, and scoring that never punishes a correct answer. Featured work: [ienglish-k8-trainer](https://github.com/bethzyy/ienglish-k8-trainer), [tcm-eval-harness](https://github.com/bethzyy/tcm-eval-harness), [mvpCC](https://github.com/bethzyy/mvpCC), [tailorCV](https://github.com/bethzyy/tailorCV), [yaoshi](https://github.com/bethzyy/yaoshi).

📫 bethz@263.net · 💼 [LinkedIn](https://www.linkedin.com/in/yingying-zhao-97aa84192/)
