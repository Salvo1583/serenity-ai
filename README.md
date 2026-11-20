<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=SerenityAI&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=An%20AI%20second%20brain%20for%20financial%20markets&descSize=18&descAlignY=58" alt="SerenityAI" width="100%" />
</p>

<p align="center"><b>🇬🇧 English</b> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github" alt="Source private" />
  <img src="https://img.shields.io/badge/project-showcase-36BCF7?style=for-the-badge" alt="Project showcase" />
</p>

> [!NOTE]
> This repository is a **project showcase**: the source code is private. A demo is available on request.

## 🧭 Overview

**SerenityAI** reads what analysts, news accounts, policymakers and companies publish about the markets, and turns thousands of scattered posts into a structured, queryable picture.

One post on its own says little. Lined up over time and cross-checked, posts show **who is taking a position**, **what people are starting to talk about**, **who changed their mind**, **what actually happened**, and, once prices are added, **who was right**.

It is not a signal generator: it is a **second brain** to reason on, for both short-term moves and long-term themes.

## ✨ Key features

- 📥 **Multi-source ingestion**: social posts, news, video and podcast transcripts, official statements and market prices, from three families of sources: opinion accounts, news, and market-moving voices (central banks, governments, companies)
- 🧠 **LLM classification** of every post: stance, thesis, tickers recognized even without cashtags, topics
- 🧱 **Three separate layers**, the core design choice:
  - **Position**: who argues for or against a stock
  - **Attention**: what is being discussed, by how many, and whether it is growing
  - **Facts**: what actually happened
- 💬 **Natural-language Q&A** over the whole knowledge base
- 📈 **Walk-forward backtesting** to measure which sources and signals are reliable before trusting them
- 📊 **Dashboard** to explore consensus, attention and events

## 🏗️ How it works

```mermaid
flowchart TD
    S1[Opinion accounts] --> I[Ingestion]
    S2[News] --> I
    S3[Policy & companies] --> I
    I --> L[LLM classification<br/>stance · thesis · tickers]
    L --> DB[(Knowledge base)]
    DB --> P[Position]
    DB --> A[Attention]
    DB --> F[Facts]
    P & A & F --> Q[Q&A · dashboard · backtest]
```

## 🧰 Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat&logo=openrouter&logoColor=white)
![Backtesting](https://img.shields.io/badge/Walk--forward_backtesting-555555?style=flat)

> [!IMPORTANT]
> SerenityAI is a research tool. It does not provide financial advice.

## 📬 Contact

Built by **Salvatore Cutaia**, Computer Engineer specialized in AI agents & automations.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
