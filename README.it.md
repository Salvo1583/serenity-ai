<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=SerenityAI&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=Un%20second%20brain%20AI%20per%20i%20mercati%20finanziari&descSize=18&descAlignY=58" alt="SerenityAI" width="100%" />
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/codice-privato-555555?style=for-the-badge&logo=github" alt="Codice privato" />
  <img src="https://img.shields.io/badge/vetrina-progetto-36BCF7?style=for-the-badge" alt="Vetrina del progetto" />
</p>

> [!NOTE]
> Questo repository è una **vetrina del progetto**: il codice sorgente è privato. Una demo è disponibile su richiesta.

## 🧭 Panoramica

**SerenityAI** legge quello che analisti, account di notizie, istituzioni e aziende pubblicano sui mercati, e trasforma migliaia di post sparsi in un quadro strutturato e interrogabile.

Un post da solo dice poco. Messi in fila nel tempo e incrociati, i post mostrano **chi prende posizione**, **di cosa si comincia a parlare**, **chi cambia idea**, **cosa è successo davvero** e, con i prezzi, **chi aveva ragione**.

Non è un generatore di segnali: è un **second brain** su cui ragionare, sia per i movimenti di breve periodo sia per i temi di lungo periodo.

## ✨ Funzionalità principali

- 📥 **Raccolta da più fonti**: post social, notizie, trascrizioni di video e podcast, comunicati ufficiali e prezzi di mercato, da tre famiglie di fonti: account di opinione, notizie e voci che muovono il mercato (banche centrali, governi, aziende)
- 🧠 **Classificazione con LLM** di ogni post: posizione, tesi, titoli riconosciuti anche senza cashtag, temi
- 🧱 **Tre livelli separati**, la scelta di progetto centrale:
  - **Posizione**: chi argomenta a favore o contro un titolo
  - **Attenzione**: di cosa si parla, in quanti e se sta crescendo
  - **Fatti**: cosa è successo davvero
- 💬 **Domande in linguaggio naturale** su tutta la base di conoscenza
- 📈 **Backtest walk-forward** per misurare quali fonti e segnali sono affidabili prima di fidarsi
- 📊 **Dashboard** per esplorare consenso, attenzione ed eventi

## 🏗️ Come funziona

```mermaid
flowchart TD
    S1[Account di opinione] --> I[Raccolta]
    S2[Notizie] --> I
    S3[Istituzioni e aziende] --> I
    I --> L[Classificazione LLM<br/>posizione · tesi · titoli]
    L --> DB[(Base di conoscenza)]
    DB --> P[Posizione]
    DB --> A[Attenzione]
    DB --> F[Fatti]
    P & A & F --> Q[Domande · dashboard · backtest]
```

## 🧰 Tecnologie

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-6566F1?style=flat&logo=openrouter&logoColor=white)
![Backtesting](https://img.shields.io/badge/Backtest_walk--forward-555555?style=flat)

> [!IMPORTANT]
> SerenityAI è uno strumento di ricerca. Non fornisce consulenza finanziaria.

## 📬 Contatti

Realizzato da **Salvatore Cutaia**, ingegnere informatico specializzato in agenti AI e automazioni.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
