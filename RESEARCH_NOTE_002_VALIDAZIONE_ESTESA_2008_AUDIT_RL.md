# Meridiana Quant Research — Note #002: Stress Test Storico 2008, Audit Anti-Overfitting (`DSR`/`PBO`), Challenger Multi-Asset e Governance Livello 3

> 🇮🇹 **Italiano** | 🇬🇧 **[English version](RESEARCH_NOTE_002_EXTENDED_VALIDATION_2008_AUDIT_RL_EN.md)**

**Data pubblicazione:** 26 Dicembre 2026  
**Stato programma:** Configurazioni congelate — Monitoraggio parallelo *Paper Shadow* `2027+` (Campione Primario + Challenger Multi-Asset)  
**Perimetro:** Validazione estesa indipendente e audit statistico su conto paper simulato (`10.000 $`, nessun capitale reale)

---

## 1. Sintesi Esecutiva

Dopo la pubblicazione della [Nota #001](RESEARCH_NOTE_001_PIATTAFORMA_QUANTITATIVA.md), il programma di ricerca è stato sottoposto a **quattro verifiche indipendenti ad alta severità**, progettate per smascherare eventuali fragilità nascoste prima dell'avvio della raccolta dati *forward* `2027+`:

1. **Stress Test Storico Indipendente (`2007–2015`, parametri 100% congelati, zero ri-ottimizzazione):** il Portafoglio Ibrido è stato testato all'indietro su un decennio mai osservato in fase di sviluppo, comprendente la **Grande Crisi Finanziaria del 2008 (crollo Lehman)** e la **Crisi del Debito Europeo del 2011**. Mentre il benchmark azionario USA crollava del **`-55,2%`** (e un portafoglio classico `60/40` del `-31,3%`), il Portafoglio Ibrido congelato ha limitato la perdita al **`-7,4%`** (`Max Drawdown 20,1%`), chiudendo i 9 anni a **`+119,5%`** netto frizioni (`+116,6%` netto commissioni reali) contro `+55,2%` del benchmark.
2. **Espansione Ortogonale Multi-Asset (`28` strumenti + parcheggio difensivo):** l'estensione dell'universo a obbligazionario governativo/societario, inflazione, azionario internazionale, fattori stilistici e materie prime ha ridotto la correlazione media di portafoglio (`0,515 → 0,447`) e migliorato la tenuta durante lo shock tassi/inflazione del 2022 (`+8,32%` vs `+3,68%` del campione primario). La configurazione risultante entra in osservazione parallela come **Challenger Multi-Asset**.
3. **Audit Statistico Anti-Overfitting (`DSR` e `CSCV PBO`):** corretto per tutti i **`34` esperimenti reali** del laboratorio su oltre 6 anni fuori campione, il **Deflated Sharpe Ratio** supera il **`92%`** sia per il Campione Primario (**`93,9%`**) sia per il Challenger Multi-Asset (**`92,6%`**), restando sopra il `90%` anche ipotizzando `100` tentativi. L'audit combinatorio **CSCV PBO (`924` split)** mostra inoltre un rischio di overfitting contenuto per la famiglia Multi-Asset (**`30,1%`**) rispetto alla famiglia su universo ristretto (`61,9%`), confermando il valore del monitoraggio parallelo.
4. **Trasparenza sul Livello 3 (*Reinforcement Learning* su GPU — Non Promosso):** un overlay continuo addestrato su GPU con *domain randomization* su costi e latenze ha tagliato drasticamente il rischio di coda sul test biennale (`Max Drawdown 4,3%`, Sharpe `+1,49`) e migliorato la tenuta ai ritardi di esecuzione (`T+2/T+3`). Tuttavia, poiché non ha superato l'asticella di Sharpe sulla validazione pluriennale (`5/7` gate superati), **non è stato promosso** sopra le configurazioni congelate.

---

## 2. Validazione Storica Indipendente: Crisi 2008 & Debito Europeo (`2007–2015`)

Per verificare che le prestazioni del biennio `2024–2026` non siano un artefatto di un mercato rialzista favorevole, le regole del Portafoglio Ibrido e del Challenger Multi-Asset sono state **congelate integralmente** e applicate su `9` anni storici precedenti (`2007-02 → 2016-01`, `15` fold *walk-forward* espansivi, zero ritocchi parametrici):

| Strategia / Benchmark (`2007–2015`, Zero Tuning) | Crisi Lehman `2007–2009` | Crisi Euro `2011` | Rendimento 9 Anni (Netto Slippage) | Rendimento 9 Anni (Netto Comm. Reali) | Sharpe 9 Anni | Max Drawdown 9 Anni |
|---|---:|---:|---:|---:|---:|---:|
| Benchmark Azionario USA (Passivo) | `-55,2%` | `-6,3%` | `+55,2%` | `+55,2%` | `+0,34` | `55,2%` |
| Portafoglio Classico `60/40` (Passivo) | `-31,3%` | `+2,3%` | `+72,4%` | `+72,4%` | `+0,57` | `31,4%` |
| Baseline Sistematica Momentum (senza scudo regimi) | `-9,8%` | `-4,4%` | `+120,8%` | `+121,6%` | `+0,65` | `19,6%` |
| **Portafoglio Ibrido Primario (Congelato)** | **`-7,4%`** | **`-3,3%`** | **`+119,5%`** | **`+116,6%`** | **`+0,65`** | **`20,1%`** |
| Challenger Multi-Asset (Congelato) | `-13,0%` | `-10,8%` | `+81,7%` | `+78,9%` | `+0,49` | `25,0%` |

![Stress Test Storico Crisi 2008 e 2011](charts/03_historical_crisis_2008_stress_test.png)

**Lettura critica:** il test conferma che la rotazione adattiva combinata con lo scudo di regime protegge in modo strutturale il capitale durante crisi sistemiche profonde (`Max Drawdown 20,1%` contro `55,2%` del mercato). Allo stesso tempo evidenzia onestamente che, nel decennio `2007–2015`, il paniere ristretto focalizzato su settori USA + asset difensivi ha retto meglio del paniere multi-asset globale, penalizzato dalla sottoperformance prolungata di azionario internazionale e materie prime nel ciclo post-2011.

---

## 3. Audit Statistico Anti-Overfitting (`DSR`, `CSCV PBO`, Stress & Bootstrap)

Per quantificare la probabilità che i risultati derivino da *multiple testing* (selezione su molte varianti), abbiamo applicato i test istituzionali di Bailey & López de Prado su oltre `6` anni cumulati fuori campione (`1.552` sedute, `34` varianti reali testate nei cicli di ricerca):

| Configurazione (Orizzonte 6 Anni Fuori Campione) | Sharpe Annualizzato | Soglia Haircut `SR0` (`N=34`) | Probabilistic SR (`PSR`) | **Deflated SR (`DSR`)** | **CSCV PBO (`924` split)** | `P(DD > 20%)` su 2y (10k Bootstrap) |
|---|---:|---:|---:|---:|---:|---:|
| Baseline Sistematica Momentum | `+0,74` | `0,37` | `96,6%` | `82,2%` | — | `33,4%` |
| **Portafoglio Ibrido Primario (`16` strumenti)** | **`+1,00`** | `0,37` | **`99,3%`** | **`93,9%`** | `61,9%` *(famiglia ristretta)* | **`16,5%`** |
| **Challenger Multi-Asset (`28` strumenti + parcheggio difensivo)** | **`+0,96`** | `0,37` | **`99,1%`** | **`92,6%`** | **`30,1%`** *(basso overfitting)* | **`18,5%`** |

- **Stress su costi e latenza:** entrambe le configurazioni mantengono la performance quasi intatta fino a **`3×` slippage** (`30 bps/lato`). Lo stress di latenza (`T+2`/`T+3`) ha invece evidenziato una sensibilità fisiologica durante crolli molto rapidi (`2020`) dovuta alla cadenza mensile fissa — input diretto per la sperimentazione del Livello 3.
- **Implicazione operativa:** il Campione Primario resta il riferimento principale, mentre il Challenger Multi-Asset — grazie al **`PBO` dimezzato (`30,1%`)** e alla miglior tenuta nello shock tassi `2022` — viene tracciato in parallelo nel diario settimanale *Paper Shadow* `2027+`.

---

## 4. Disciplina di Governance: Livello 3 (*Reinforcement Learning* su GPU — Non Promosso)

Nella fase successiva abbiamo sviluppato un overlay di gestione dell'esposizione basato su *Reinforcement Learning* continuo su accelerazione GPU (`6` varianti esplorate, portando il conteggio cumulativo a `N=40` esperimenti, con ensemble multi-seed e *domain randomization* su costi e latenze di esecuzione):

- **Punti di forza reali:** il miglior agente RL ha dimezzato il rischio di coda sulla validazione pluriennale (`Max Drawdown 10,5%` vs `14,2%`), risolto la fragilità ai ritardi `T+2/T+3` (`DD 15,3%` vs `29%–33%`) e ottenuto lo **Sharpe più alto dell'intero laboratorio sul test biennale sigillato (`+1,49`, `Max Drawdown 4,27%`)**, mantenendo un `DSR` a 6 anni pari all'`88,7%`.
- **Perché è stato comunque bocciato (`5/7` gate superati):** sulla validazione `2019–2023` l'agente ha mantenuto un'esposizione media troppo prudente (`~50%`), fermandosi a uno Sharpe OOF di **`+0,69`** (inferiore all'asticella prefissata di `+0,88`), con un `PBO` interno alla famiglia RL pari al `67,2%`.

![Audit Statistico Anti-Overfitting e Governance Livello 3 RL](charts/04_statistical_audit_dsr_pbo_and_rl_discipline.png)

> **Nota sulla ricerca esplorativa decorrelata:** in rami isolati di laboratorio (completamente separati dal programma principale e non promossi al *Paper Shadow* `2027+`) sono stati inoltre studiati segnali di posizionamento su derivati digitali a leva conservativa e la loro combinazione multi-strategy con il portafoglio principale. Pur mostrando correlazione prossima a zero e miglioramento teorico di Sharpe e drawdown, tali filoni restano **in quarantena di ricerca** per riserve operative reali (rischio controparte delle piattaforme di scambio, sensibilità allo slippage e complessità fiscale multi-venue).

---

## Disclaimer Legale

Questo documento riporta risultati di ricerca quantitativa sperimentale su dati storici e simulazioni su conti paper virtuali (`10.000 $`). Non costituisce consulenza finanziaria, raccomandazione personalizzata di investimento o sollecitazione al pubblico risparmio. Nessun codice sorgente, formula proprietaria, elenco di strumenti operativi o parametro di calibrazione è divulgato nel presente documento.
