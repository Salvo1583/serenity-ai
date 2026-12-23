<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=MarketMosaic&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Market%20opinions%2C%20facts%20and%20money%20flows%2C%20pieced%20together&descSize=18&descAlignY=58" alt="MarketMosaic" width="100%" />
</p>

<p align="center"><b>🇬🇧 English</b> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github" alt="Source private" />
  <img src="https://img.shields.io/badge/project-showcase-36BCF7?style=for-the-badge" alt="Project showcase" />
</p>

> [!NOTE]
> This repository is a **project showcase**: the source code is private. A demo is available on request.

## 🧭 Overview

**MarketMosaic** collects what analysts, news desks, policymakers and companies say about the markets, adds what informed money actually does, and turns it all into one structured, queryable picture.

The name comes from the *mosaic theory* of investment analysis: many small public pieces, none decisive alone, that make sense once they are put together. Lined up over time, they show **who is taking a position**, **what people are starting to talk about**, **who changed their mind**, **what actually happened** and, with prices, **who was right**.

It is not a signal generator: it is a research tool to reason on.

## 📊 In numbers

| Posts and statements | Market events | Securities tracked | Daily and historical prices |
|:-:|:-:|:-:|:-:|
| **87,000+** | **77,000+** | **3,500+** | **5 million+ rows** |

<sub>Snapshot of December 2026. History starts in January 2020.</sub>

## ✨ Key features

- 📥 **Multi-source ingestion**: social posts, real-time news, central banks, governments, company press rooms, SEC filings, macro data and prices
- 👔 **Smart money tracking**: insider trades (Form 4), activist stakes (13D), institutional holdings (13F), ARK funds and US politicians' trades
- 🧠 **LLM classification** of every post: stance, thesis, topics, and securities recognized even without a cashtag
- 🧱 **Three separate layers**, the core design choice:
  - **Position**: who argues for or against a stock
  - **Attention**: what is being discussed, by how many, and whether it is growing
  - **Facts**: what actually happened
- 💬 **Research agent** that answers questions in natural language by reading the knowledge base and running read-only queries
- 🧪 **Strategy lab**: each rule is written and dated *before* the test, then judged on data it has never seen. What fails is discarded and recorded
- 🖥️ **New web dashboard** with interactive charts, market overview, key players and emerging themes

## 🏗️ How it works

```mermaid
flowchart TD
    S1[Opinions] --> R[(Raw archive<br/>immutable)]
    S2[News & policy] --> R
    S3[Smart money] --> R
    S4[Macro & prices] --> R
    R --> L[LLM classification<br/>stance · thesis · events]
    R --> DB[(Knowledge base)]
    L --> DB
    DB --> P[Position]
    DB --> A[Attention]
    DB --> F[Facts]
    P & A & F --> Q[Dashboard · research agent · strategy lab]
```

The database can be rebuilt from scratch from the raw archive and the saved classifications, so every number can be traced back to its source.

## 🧰 Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat&logo=openrouter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-555555?style=flat)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)

> [!IMPORTANT]
> MarketMosaic is a research tool. It does not provide financial advice.

## 📬 Contact

Built by **Salvatore Cutaia**, Computer Engineer specialized in AI agents & automations.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
