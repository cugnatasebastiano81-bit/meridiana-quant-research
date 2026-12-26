# Meridiana Quant Research — Diario Pubblico di Ricerca Quantitativa

> 🇮🇹 **Italiano** | 🇬🇧 **[English version](README.en.md)**

> **Piattaforma integrata a tre pilastri per l'analisi fondamentale-macroeconomica, la validazione scientifica su costi reali e l'allocazione sistematica basata su Machine Learning, rilevamento di regimi non supervisionati e Deep Learning.**

Questo repository raccoglie esclusivamente **report metodologici, evidenze aggregate fuori campione e aggiornamenti settimanali *paper shadow***. Per tutela della proprietà intellettuale, **il codice sorgente, le formule proprietarie, i set di feature, gli iperparametri e i segnali operativi pre-esecuzione restano strettamente privati**.

---

## Architettura Integrata a Tre Pilastri

| Livello | Ruolo nella piattaforma |
|---|---|
| **Pilastro I — Intelligence Fondamentale, Settoriale & Macro (*Point-in-Time*)** | Pipeline giornaliera automatizzata con controlli bloccanti di integrità dati e snapshot immutabili datati. Scoring multi-fattoriale separato per orizzonte (medio-lungo fondamentale vs breve swing), filtri di solidità patrimoniale/valutazione, salvaguardie su eventi societari (trimestrali imminenti) e lettura macroeconomica su 5 pilastri (crescita, lavoro, inflazione, tassi/curva, dollaro/materie) con ritardi ufficiali di pubblicazione. |
| **Pilastro II — Governance Scientifica, Challenger in Ombra & Costi Reali** | Protocollo a *gate* firmati prima di ogni sperimentazione e divieto assoluto di modifiche retroattive. Portafogli sfidanti multi-stile (valore/qualità, slancio, rotazione fondi, rotazione su regimi economici) eseguiti in sola osservazione e valutati su **tre viste costi sempre separate** (Lordo, Netto spread/slippage, Netto commissioni reali con cambio FX esplicito). |
| **Pilastro III — Motore Quantitativo ML, Regimi Non Supervisionati & Deep Learning** | Feature strettamente causali verificate da test sentinella automatici anti-leakage, validazione *walk-forward* espansiva con blocchi *purge + embargo* e test finale sigillato biennale. Promozione consentita solo ai modelli che battono sia benchmark passivi sia baseline semplici/lineari al netto dei costi reali. |
| **Output — Diario Settimanale *Paper Shadow*** | Registrazione *append-only* su dati futuri realmente inediti, con rendicontazione aggregata pubblica e verifica automatica anti-esposizione IP. |

---

## Evidenza Validata Principale (Test Sigillato Biennale Out-of-Sample)

Simulazione su conto paper da `10.000 $` (allocazione concentrata Long-Only su paniere liquidissimo di ETF settoriali, indici e asset difensivi USA total-return, ribilanciamento mensile eseguito all'apertura del giorno successivo alla decisione, **zero survivorship bias**, finestra di test sigillata di 2 anni `2024-12 → 2026-12`):

| Strategia / Modello | Vista 1: Lordo | Vista 2: Netto Spread/Slippage | Vista 3: Netto Commissioni Reali* | Sharpe (Netto Frizioni) | Max Drawdown | Stato |
|---|---:|---:|---:|---:|---:|---|
| Benchmark Azionario USA (Passivo) | `+28,09%` | `+28,09%` | `+28,09%` | `+0,79` | `18,76%` | Benchmark |
| Baseline Sistematica Momentum | `+42,62%` | `+41,01%` | `+41,35%` | `+1,19` | `13,19%` | Baseline Ufficiale |
| Modello Lineare Regolarizzato (base) | `+44,90%` | `+40,64%` | `+43,63%` | `+1,17` | `13,57%` | Alto alpha, turnover elevato |
| Modelli Gradient Boosting (Ensemble) | `+23,74%` | `+19,92%` | `+22,45%` | `+0,60` | `17,33%` | Non promosso |
| Rete Neurale Ibrida Deep Learning (GPU) | `+38,58%` | `+34,22%` | `+37,30%` | `+0,91` | `18,06%` | Non promosso (Long-Only)** |
| **Portafoglio Ibrido (Momentum + Lineare + Controllo Turnover + Scudo Regimi)** | **`+46,59%`** | **`+46,15%`** | **`+45,31%`** | **`+1,32`** | **`13,01%`** | **Candidato Campione in Prova Forward** |

*\*Vista 3 modellata su profilo retail europeo a commissione zero sopra soglia minima d'ordine con canone mensile fisso contabilizzato al cambio ufficiale EUR/USD.*  
*\*\*Nella vista secondaria di laboratorio Long/Short neutrale, l'architettura Deep Learning ibrida ha invece ottenuto il miglior profilo difensivo del paniere (Max Drawdown `8,09%`).*

![Performance Out-of-Sample e Tre Viste Costi](charts/01_sealed_test_performance_and_cost_views.png)

![Controllo Drawdown tramite Rilevamento Regimi Non Supervisionati](charts/02_unsupervised_regime_drawdown_control_oof.png)

---

## Validazione Estesa: Crisi 2008, Audit Anti-Overfitting & Disciplina di Governance

Per escludere che i risultati `2024–2026` dipendano da un singolo ciclo di mercato favorevole, le configurazioni congelate sono state sottoposte a **tre verifiche indipendenti** (dettagli completi nella [Nota di Ricerca #002](RESEARCH_NOTE_002_VALIDAZIONE_ESTESA_2008_AUDIT_RL.md)):

| Verifica Indipendente | Evidenza Principale | Esito Governance |
|---|---|---|
| **Stress Test Storico Crisi 2008 (`2007–2015`, zero tuning)** | Durante il crollo Lehman (`-55,2%` benchmark, `-31,3%` portafoglio `60/40`), il Portafoglio Ibrido congelato limita la perdita al **`-7,4%`** (`Max DD 20,1%`) e chiude i 9 anni a **`+119,5%`** vs `+55,2%` benchmark. | **Validazione storica superata** |
| **Audit Statistico (`DSR` 6y & `CSCV PBO`) + Challenger Multi-Asset (`28` strumenti)** | `DSR` corretto per `34` trial reali: **`93,9%`** (Campione Primario) e **`92,6%`** (Challenger Multi-Asset, `PBO 30,1%` — basso overfitting, miglior tenuta nello shock tassi `2022`). | **Monitoraggio parallelo `2027+`** |
| **Livello 3 — *Reinforcement Learning* su GPU (`N=40`)** | Taglia il rischio di coda sul test biennale (`Max DD 4,27%`, Sharpe `+1,49`), ma resta sotto l'asticella OOF pluriennale (`5/7` gate). | **Non promosso** *(disciplina gate)* |

![Stress Test Storico Crisi 2008 e 2011](charts/03_historical_crisis_2008_stress_test.png)

![Audit Statistico Anti-Overfitting e Governance Livello 3](charts/04_statistical_audit_dsr_pbo_and_rl_discipline.png)

---

## Documenti e Diario Settimanale

- **Relazione Completa #001 (Architettura & Test Biennale):** [RESEARCH_NOTE_001_PIATTAFORMA_QUANTITATIVA.md](RESEARCH_NOTE_001_PIATTAFORMA_QUANTITATIVA.md)
- **Relazione Completa #002 (Crisi 2008, Audit DSR/PBO & Livello 3 RL):** [RESEARCH_NOTE_002_VALIDAZIONE_ESTESA_2008_AUDIT_RL.md](RESEARCH_NOTE_002_VALIDAZIONE_ESTESA_2008_AUDIT_RL.md)
- **Avviso Proprietà Intellettuale:** [NOTICE.md](NOTICE.md)
- **Template Aggiornamenti Settimanali:** [WEEKLY_UPDATE_TEMPLATE.md](WEEKLY_UPDATE_TEMPLATE.md)
- **Aggiornamenti Pubblicati:**
  - [Settimana 2026-W52 — Inaugurazione Diario Paper Shadow & Milestone Fase 4B](updates/2026-W52.md)

---

## Disclaimer Legale e Avvertenza sui Rischi

Le informazioni, le analisi, i grafici e le simulazioni pubblicati in questo repository hanno **esclusiva finalità di ricerca scientifica, documentazione metodologica e trasparenza sperimentale**.  
- Tutti i risultati economici riportati derivano da **backtest storici rigorosamente controllati e/o da simulazioni su conti paper virtuali**, senza impiego di capitale reale.  
- Le performance passate o simulate **non sono in alcun modo garanzia né indicatore affidabile di rendimenti futuri**.  
- Null'altro di quanto contenuto in questo repository costituisce consulenza in materia di investimenti, raccomandazione personalizzata, analisi finanziaria regolamentata o sollecitazione al pubblico risparmio ai sensi della normativa europea (MiFID II / ESMA) e italiana (TUF / Consob).  
- Qualsiasi decisione di investimento resta sotto l'esclusiva responsabilità del lettore.
