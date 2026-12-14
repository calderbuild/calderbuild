# Calder (Lin Luo)

AI Agent & Evaluation Engineer (`@calderbuild`). I build production multi-agent systems backed by deterministic guardrails and run preregistered empirical LLM evaluations to catch where language models diverge from headline benchmarks and LLM-as-judge scores.

中文简介：罗林（Calder / `@calderbuild`），AI Agent 工程与大模型实证评测开发者，主要做多智能体编排、AI Agent 防幻觉确定性安全闸与失效评测，开源项目涵盖多人聚会选址（MeetSpot）、AI 自动生成 PRD（VibeDoc）与多智能体视频流水线（AgentCut）。个人主页与技术文章见 [calderbuild.github.io](https://calderbuild.github.io/)。

[Website](https://calderbuild.github.io/) | [Projects](https://calderbuild.github.io/projects/) | [Empirical Writing](https://calderbuild.github.io/blog/) | [Research](https://calderbuild.github.io/about/#research) | [X (@CalderBuild)](https://x.com/CalderBuild) | [LinkedIn](https://www.linkedin.com/in/lin-luo-2bb268454/) | [Telegram](https://t.me/CalderBuild)

<div align="center">
  <img height="180em" src="./assets/github-stats.svg" alt="Calder (Lin Luo) GitHub stats"/>
  <img height="180em" src="./assets/top-langs.svg" alt="Calder (Lin Luo) top languages"/>
</div>

## Selected Open-Source Systems

76 original public repositories totaling 1,370 stars and 169 forks (verified 2026-12-14). Most of these projects test how well multi-agent workflows hold up when backed by deterministic checks.

| Project | Stars / Forks | Problem Solved & Architecture | Recognition & Links |
| --- | --- | --- | --- |
| [MeetSpot](https://github.com/calderbuild/MeetSpot) | 542 / 62 | Fair meeting point AI agent for group commute optimization and location recommendation, pairing geometric center calculation with LLM constraint parsing | 2nd Prize, Soul App Agent Hackathon Final; [Live Demo](https://meetspot-irq2.onrender.com/) |
| [VibeDoc](https://github.com/calderbuild/VibeDoc) | 375 / 46 | Open-source AI PRD generator and software architect turning a rough product idea into PRDs, architecture diagrams, and coding prompts | Best Topic Award, OpenManus Hackathon |
| [WeFinance](https://github.com/calderbuild/WeFinance) | 131 / 16 | Vision LLM bill scanner and personal finance agent turning receipt photos into structured transactions and budget summaries | Excellence Award, 12th Nvidia Sky Hackathon; [Anna App Store](https://anna.partners/store/@calderbuild/wefinance) |
| [AgentCut](https://github.com/calderbuild/agentcut) | 70 / 8 | Six-agent AI video generator and FFmpeg video pipeline (FastAPI SSE) turning one prompt into a narrated, subtitled MP4 | Offline FFmpeg/ffprobe contract test suite |
| [MD_Audit](https://github.com/calderbuild/MD_Audit) | 22 / 2 | Markdown SEO audit agent combining deterministic technical SEO checks with LLM semantic review for GEO and AEO | Python FastAPI + Vue 3 |
| [Negotiation Arena](https://github.com/calderbuild/negotiation-arena) | 10 / 0 | Agent-to-agent negotiation workspace where two LLM agents negotiate on behalf of users with real-time SSE streaming | [Live Demo](https://negotiation-table.vercel.app) |
| [SafeReceipt](https://github.com/calderbuild/SafeReceipt) | 3 / 1 | AI agent accountability protocol issuing verifiable on-chain audit receipts for autonomous agent actions | GCC Cohort 4 closed pitch; [Live Demo](https://safereceipt.vercel.app/) |

## Research and Empirical Evaluation

### [QualityAgent (IEEE IRAI 2026)](https://calderbuild.github.io/about/#research)

First-author peer-reviewed paper presented orally in Melbourne (with A. Matharaarachchi, La Trobe University). A three-agent LangGraph pipeline over a 219-entry standards-aligned knowledge base turns industrial defect images into ISO 9001 CAPA and AIAG-VDA PFMEA documents. Controlled ablation on MVTec AD (N=29) showed RAG was the only statistically significant factor (Cliff's delta = 0.31, p = 0.005). After measuring a 66% LLM error rate on fixed AIAG-VDA Action Priority table lookups, I replaced that step with deterministic code, bringing lookup accuracy to 100%, and demoted LLM-as-judge to a screening layer after item-level Cohen's kappa fell to -0.004 under 4-to-5 scale compression. Awarded the IEEE IES SYPA Travel Award and selected as an IEEE IES Generative AI Challenge 2026 Global Finalist (575 teams from 57 countries).

### [Who Speaks for Whom? On-Behalf Constraint Loss](https://calderbuild.github.io/blog/2026/12/12/who-speaks-for-whom-on-behalf-constraints/)

Preregistered multi-party group-chat study (seed=41, 30 chats per model) showing `deepseek-v4-pro` retained 67/68 (98.5%) self-stated constraints while dropping to 44/90 (48.9%) on third-party relayed constraints. A single-sentence prompt boundary edit lifted third-party recall on the first 10 chats from 22/34 (64.7%) to 32/34 (94.1%).

### [Why I Stopped Trusting Clean Benchmarks and LLM-as-Judge Alone](https://calderbuild.github.io/blog/2026/12/06/why-clean-benchmarks-and-llm-judges-fail/)

Field notes connecting QualityAgent ablations with production B2B invoice auditing, where local OCR fell from 82.5% on clean benchmarks to 43.8% across 660 real invoice fields.

## Stack

Python (FastAPI), TypeScript / React, SQL (MySQL 8.0), LangGraph, RAG, deterministic guardrails and empirical ablation, FFmpeg, Docker, Linux. Active contributor in Datawhale and WaytoAGI.

## Contact

Website: [https://calderbuild.github.io/](https://calderbuild.github.io/) | Email: johnrobertdestiny@gmail.com | X: [@CalderBuild](https://x.com/CalderBuild) | LinkedIn: [Lin Luo](https://www.linkedin.com/in/lin-luo-2bb268454/) | Telegram: [@CalderBuild](https://t.me/CalderBuild)
