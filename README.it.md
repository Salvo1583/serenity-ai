<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=MarketMosaic&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Opinioni%2C%20fatti%20e%20capitali%3A%20i%20mercati%20ricomposti&descSize=18&descAlignY=58" alt="MarketMosaic" width="100%" />
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/codice-privato-555555?style=for-the-badge&logo=github" alt="Codice privato" />
  <img src="https://img.shields.io/badge/vetrina-progetto-36BCF7?style=for-the-badge" alt="Vetrina del progetto" />
</p>

> [!NOTE]
> Questo repository è una **vetrina del progetto**: il codice sorgente è privato. Una demo è disponibile su richiesta.

## 🧭 Panoramica

**MarketMosaic** raccoglie quello che analisti, testate, istituzioni e aziende dicono sui mercati, ci aggiunge quello che fanno davvero i capitali informati e trasforma tutto in un quadro strutturato e interrogabile.

Il nome viene dalla *mosaic theory* dell'analisi finanziaria: tanti piccoli tasselli pubblici, nessuno decisivo da solo, che acquistano senso una volta messi insieme. In fila nel tempo mostrano **chi prende posizione**, **di cosa si comincia a parlare**, **chi cambia idea**, **cosa è successo davvero** e, con i prezzi, **chi aveva ragione**.

Non è un generatore di segnali: è uno strumento di ricerca su cui ragionare.

## 📊 In numeri

| Post e dichiarazioni | Eventi di mercato | Titoli seguiti | Prezzi storici e giornalieri |
|:-:|:-:|:-:|:-:|
| **87.000+** | **77.000+** | **3.500+** | **oltre 5 milioni di righe** |

<sub>Fotografia di dicembre 2026. Lo storico parte da gennaio 2020.</sub>

## ✨ Funzionalità principali

- 📥 **Raccolta da più fonti**: post social, notizie in tempo reale, banche centrali, governi, sale stampa delle aziende, documenti SEC, dati macro e prezzi
- 👔 **Smart money**: operazioni dei dirigenti (Form 4), quote degli attivisti (13D), portafogli istituzionali (13F), fondi ARK e operazioni dei politici USA
- 🧠 **Classificazione con LLM** di ogni post: posizione, tesi, temi e titoli riconosciuti anche senza cashtag
- 🧱 **Tre livelli separati**, la scelta di progetto centrale:
  - **Posizione**: chi argomenta a favore o contro un titolo
  - **Attenzione**: di cosa si parla, in quanti e se sta crescendo
  - **Fatti**: cosa è successo davvero
- 💬 **Agente di ricerca** che risponde in linguaggio naturale leggendo la base di conoscenza e interrogandola in sola lettura
- 🧪 **Laboratorio di strategie**: ogni regola si scrive e si data *prima* della prova, poi si giudica su dati mai visti. Quello che non funziona si scarta e si registra
- 🖥️ **Nuova dashboard web** con grafici interattivi, quadro di mercato, protagonisti e temi emergenti

## 🏗️ Come funziona

```mermaid
flowchart TD
    S1[Opinioni] --> R[(Archivio grezzo<br/>immutabile)]
    S2[Notizie e istituzioni] --> R
    S3[Smart money] --> R
    S4[Macro e prezzi] --> R
    R --> L[Classificazione LLM<br/>posizione · tesi · eventi]
    R --> DB[(Base di conoscenza)]
    L --> DB
    DB --> P[Posizione]
    DB --> A[Attenzione]
    DB --> F[Fatti]
    P & A & F --> Q[Dashboard · agente di ricerca · laboratorio]
```

Il database si ricostruisce da zero a partire dall'archivio grezzo e dalle classificazioni salvate, quindi ogni numero è riconducibile alla sua fonte.

## 🧰 Tecnologie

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
> MarketMosaic è uno strumento di ricerca. Non fornisce consulenza finanziaria.

## 📬 Contatti

Realizzato da **Salvatore Cutaia**, ingegnere informatico specializzato in agenti AI e automazioni.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
