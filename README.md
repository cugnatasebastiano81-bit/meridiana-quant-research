# Meridiana Quant Research — Diario Pubblico di Ricerca Quantitativa

> 🇮🇹 **Italiano** | 🇬🇧 **[English version](README.en.md)**

> **Piattaforma integrata a tre pilastri per l'analisi fondamentale-macroeconomica, la validazione scientifica su costi reali e l'allocazione sistematica basata su Machine Learning, rilevamento di regimi non supervisionati e Deep Learning.**

Questo repository raccoglie esclusivamente **report metodologici, evidenze aggregate fuori campione e aggiornamenti settimanali *paper shadow***. Per tutela della proprietà intellettuale, **il codice sorgente, le formule proprietarie, i set di feature, gli iperparametri e i segnali operativi pre-esecuzione restano strettamente privati**.

---

## Architettura Integrata a Tre Pilastri

```mermaid
flowchart LR
    P1["Pilastro I: Intelligence Fondamentale,\nSettoriale & Macro Point-in-Time"] --> P2["Pilastro II: Governance a Gate,\nSistemi Challenger & 3 Viste Costi"]
    P1 --> P3["Pilastro III: Motore ML / Regimi\nNon Supervisionati / Deep Learning GPU"]
    P2 --> P3
    P3 --> PS["Diario Settimanale Paper Shadow\n(Validazione Forward su Dati Nuovi)"]
```

- **Pilastro I — Intelligence Fondamentale, Settoriale e Macroeconomica (*Point-in-Time*):** pipeline giornaliera automatizzata con controlli bloccanti di integrità dati, archiviazione in snapshot immutabili datati, scoring multi-fattoriale separato per orizzonte (medio-lungo fondamentale vs breve swing), filtri di solidità patrimoniale/valutazione, salvaguardie su eventi societari (trimestrali imminenti) e lettura macroeconomica su 5 pilastri (crescita, lavoro, inflazione, tassi/curva, dollaro/materie) con ritardi di pubblicazione ufficiali.
- **Pilastro II — Governance Scientifica, Laboratorio Challenger in Ombra e Modello Costi Reali:** protocollo a *gate* firmati prima di ogni sperimentazione, divieto assoluto di modifiche retroattive, portafogli sfidanti multi-stile (valore/qualità, slancio, rotazione fondi, rotazione su regimi economici) eseguiti in sola osservazione e valutazione su **tre viste costi sempre separate** (Lordo, Netto spread/slippage, Netto commissioni reali con cambio FX esplicito).
- **Pilastro III — Motore Quantitativo ML, Regimi Non Supervisionati e Deep Learning:** feature strettamente causali verificate da test sentinella automatici anti-leakage, validazione *walk-forward* espansiva con blocchi *purge + embargo* e test finale sigillato biennale, selezione di modelli che devono battere sia benchmark passivi sia baseline semplici/lineari al netto dei costi reali.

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

## Documenti e Diario Settimanale

- **Relazione Completa #001:** [RESEARCH_NOTE_001_PIATTAFORMA_QUANTITATIVA.md](RESEARCH_NOTE_001_PIATTAFORMA_QUANTITATIVA.md)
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
