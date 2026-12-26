# Meridiana Quant Research — Note #001: Architettura Integrata, Metodologia Anti-Leakage ed Evidenze Out-of-Sample

> 🇮🇹 **Italiano** | 🇬🇧 **[English version](RESEARCH_NOTE_001_QUANTITATIVE_PLATFORM_EN.md)**

**Data pubblicazione:** 26 Dicembre 2026  
**Stato programma:** Attivo — Avvio fase *Paper Shadow* settimanale *forward*  
**Perimetro:** Ricerca quantitativa multi-asset su conto paper simulato (nessun capitale reale)

---

## 1. Executive Summary

Questa nota tecnica presenta i principi ingegneristici, la governance sperimentale e i risultati fuori campione di una **piattaforma quantitativa proprietaria strutturata su tre pilastri integrati**:

1. **Pilastro I — Intelligence Fondamentale, Settoriale e Macroeconomica (*Point-in-Time*):** acquisizione giornaliera controllata, archivio storico immutabile, scoring separato per orizzonte temporale, filtri di qualità-valore e lettura del ciclo macroeconomico reale con ritardi ufficiali di pubblicazione.
2. **Pilastro II — Governance Scientifica, Laboratorio Challenger e Modello Costi Reali:** confronto multi-strategia in sola osservazione protetto da *gate* formali firmati prima della valutazione e da una contabilità trasparente su **tre viste costi sempre separate**.
3. **Pilastro III — Motore ML, Rilevamento Regimi Non Supervisionati e Deep Learning GPU:** pipeline strettamente causale certificata da test sentinella automatici anti-leakage, validazione *walk-forward* espansiva con *purge + embargo* e test biennale sigillato.

**Risultato chiave della fase di ricerca conclusa:** combinare una regola sistematica a basso turnover con un modello lineare regolarizzato arricchito da indicatori tecnici stazionari e ciclo macro *point-in-time*, protetto da un meccanismo di **controllo del turnover (isteresi di rango)** e da uno **scudo di esposizione guidato da regimi non supervisionati**, ha migliorato in modo coerente tanto la validazione *walk-forward* pluriennale (`2019–2023`, comprendente lo shock pandemico 2020 e il mercato orso tassi 2022) quanto il **test finale sigillato di 2 anni (`2024–2026`)**:
- **Rendimento 2 anni netto spread/slippage:** **`+46,15%`** (Sharpe **`+1,32`**, Max Drawdown **`13,01%`**), contro **`+28,09%`** (Sharpe `+0,79`, Max Drawdown `18,76%`) del benchmark azionario USA e **`+41,01%`** (Sharpe `+1,19`, Max Drawdown `13,19%`) della baseline sistematica pura.
- **Abbattimento dei costi di frizione:** il controllo di isteresi riduce gli ordini eseguiti in 2 anni da `136` (modello lineare puro) a **`15`**, riducendo lo slippage simulato di circa il **90%**.
- **Protezione anti-crash fuori campione:** durante la finestra *walk-forward* `2019–2023`, lo scudo non supervisionato ha ridotto il Max Drawdown dal **`22,96%` al `16,22%`**, senza generare alcun falso allarme né penalizzazione nel biennio successivo.

Al tempo stesso, il protocollo ha **bocciato con piena trasparenza** i modelli complessi che non hanno superato le baseline nette di costi (esperimenti intraday ad alta frizione, ensemble ad alberi decisionali e reti neurali profonde in modalità Long-Only), confermando che nei mercati giornalieri la disciplina su **qualità del dato, causalità, controllo del turnover e gestione del rischio** genera più valore della sola complessità algoritmica.

---

## 2. Principi Metodologici Non Negoziabili

L'intera piattaforma è governata da cinque invarianti architetturali applicati trasversalmente a tutti e tre i pilastri:

1. **Zero Data Leakage e Zero Look-Ahead:** ogni variabile tecnica, cross-sezionale e macroeconomica è calcolata esclusivamente con informazioni realmente disponibili al momento della chiusura `t`. Le serie macroeconomiche mensili e trimestrali vengono allineate al **termine effettivo del periodo di riferimento sommato al ritardo ufficiale di pubblicazione**, eliminando ogni distorsione intra-mese o intra-trimestre. Le decisioni assunte alla chiusura `t` vengono sempre eseguite all'apertura della seduta successiva `t+1`.
2. **Validazione *Walk-Forward* con *Purge*, *Embargo* e Test Sigillato:** tutte le trasformazioni apprese (imputazione, normalizzazione, riduzione dimensionale, clustering, pesi dei modelli) vengono stimate esclusivamente sul segmento di addestramento del singolo fold. Tra addestramento e validazione viene interposto un intervallo cuscinetto (*purge + embargo*) superiore alla somma tra finestra storica massima e orizzonte previsionale.
3. **Tre Viste Costi Sempre Separate (Mai Fuse):** ogni strategia viene valutata simultaneamente su:
   - *Vista 1 — Lordo:* pura dinamica dei prezzi.
   - *Vista 2 — Netto Spread & Slippage:* frizioni di mercato proporzionali al nozionale movimentato.
   - *Vista 3 — Netto Commissioni Reali:* struttura commissionale realistica per conto retail europeo (commissione zero sopra soglia minima d'ordine, ticket fisso sotto soglia e canone mensile convertito esplicitamente al cambio ufficiale EUR/USD).
4. **Regola di Promozione Severa:** nessun modello avanzato viene promosso se non supera fuori campione, al netto dei costi, sia il benchmark passivo sia le baseline semplici (regola momentum e modello lineare regolarizzato).
5. **Verifica Automatica Continua:** una suite automatizzata di test unitari e *test sentinella* verifica ad ogni modifica che la perturbazione del futuro non alteri mai il passato, che entità con scale di prezzo/volume diverse non si contaminino tra loro e che le simulazioni rispettino i vincoli di esecuzione.

---

## 3. I Tre Pilastri della Piattaforma

### Pilastro I — Intelligence Fondamentale, Settoriale & Macroeconomica (*Point-in-Time*)
Il primo pilastro trasforma l'universo azionario ed ETF in una base informativa strutturata e verificabile:
- **Controllo qualità in ingresso (Gate di integrità):** ogni batch giornaliero supera verifiche automatiche bloccanti su completezza anagrafica, coerenza temporale e integrità delle serie prima di generare uno snapshot immutabile datato. Eventuali dataset degradati vengono isolati e segnalati senza contaminare lo storico.
- **Scoring multi-fattoriale disaccoppiato:** la valutazione di medio-lungo periodo (solidità fondamentale, redditività, valutazione relativa di settore, struttura finanziaria) è mantenuta rigorosamente separata dalla valutazione tattica di breve periodo (struttura del trend, momentum relativo, volatilità e liquidità), evitando di mescolare orizzonti incompatibili.
- **Filtri prudenziali di qualità-valore ed eventi:** i nuovi ingressi tattici sono protetti da filtri di sostenibilità finanziaria, divieto di inseguimento di titoli in eccesso di estensione e sospensione temporanea degli ingressi a ridosso degli annunci trimestrali degli utili.
- **Contesto Macroeconomico a 5 Pilastri:** monitoraggio sistematico di crescita reale, mercato del lavoro, inflazione, curva dei tassi/tassi reali e dollaro/materie prime. Un audit rigoroso della copertura decennale (`2016–2026`) ha selezionato esclusivamente le serie macroeconomiche con storia continua e lag ufficiale verificabile, escludendo dal backtest storico le serie di liquidità bancaria o monetaria disponibili solo su finestre recenti (mantenute unicamente per il monitoraggio descrittivo corrente).

### Pilastro II — Governance Scientifica, Laboratorio Challenger & Controllo Costi
Il secondo pilastro garantisce che nessuna idea venga promossa per entusiasmo o selezione a posteriori:
- **Sistemi Challenger in ombra:** accanto alla strategia principale convivono portafogli sfidanti indipendenti in sola osservazione (approccio valore-qualità, puro slancio azionario, rotazione di fondi indicizzati, rotazione settoriale guidata dal regime macroeconomico), tutti congelati con regole versionate e misurati sulle medesime finestre *forward*.
- **Gate formali e anti-retroattività:** nessuna regola di un sistema già avviato viene modificata retroattivamente; eventuali variazioni generano una nuova versione con periodo di prova distinto e un gruppo di controllo intatto.
- **Architettura di portafoglio sostenibile su piccoli capitali:** la ricerca ha dimostrato empiricamente che polverizzare un conto da `10.000 $` su decine di micro-posizioni rende insostenibile l'impatto dei costi fissi e dello slippage. Il passaggio a un **allocatore concentrato Top-K** con ribilanciamento *delta-only* (mantenendo in portafoglio i titoli confermati senza venderli e ricomprarli inutilmente) ha azzerato l'erosione commissionale su ordini sopra soglia minima.

### Pilastro III — Motore Quantitativo ML, Regimi Non Supervisionati & Deep Learning
Il terzo pilastro esplora e seleziona in modo disciplinato modelli statistici e di apprendimento automatico su un paniere privo di *survivorship bias* composto da **16 ETF liquidi USA total-return** (tutti gli 11 settori azionari principali, 3 indici di mercato e 2 strumenti difensivi decorrelati: obbligazionario governativo lungo e oro) su oltre 10 anni di dati giornalieri (`2016–2026`):

1. **Test Intraday su Asset Digitali (Esito: Non Promosso):** i primi esperimenti su orizzonti brevi (`1h` e `4h`) hanno mostrato segnali statisticamente positivi sul fronte lordo e sulla previsione della volatilità, ma sono stati erosi dalle frizioni di esecuzione; in linea con la regola di promozione, il filone intraday è stato sospeso senza compromessi.
2. **Modelli Tabellari Livello 1 (Lineare vs Gradient Boosting):** il confronto su 7 fold *walk-forward* espansivi (`2019–2023`) e sul test sigillato biennale (`2024–2026`) ha evidenziato un'ampia superiorità dei modelli lineari regolarizzati rispetto agli ensemble ad alberi decisionali (`GBDT`), che tendono a sovra-adattarsi al rumore di breve periodo. L'integrazione dei nuovi blocchi tecnici stazionari e del ciclo macro *point-in-time* ha portato un incremento sostanziale della capacità predittiva del modello lineare (Spearman Rank IC sul test sigillato passato da `+0,147` a **`+0,199`**, rendimento lordo da `+30,47%` a **`+44,90%`**).
3. **Livello 2A — Rilevamento Regimi Non Supervisionato:** un modello probabilistico di clustering nello spazio delle componenti principali (stimato esclusivamente sui dati di addestramento di ciascun fold e ordinato per livello di stress senza mai osservare la validazione) modula in modo continuo l'esposizione di portafoglio. Su `2019–2023` ha individuato tempestivamente lo shock di volatilità del 2020 riducendo il drawdown massimo di oltre `5` punti percentuali; sul test sigillato `2024–2026` ha mantenuto l'esposizione piena senza falsi allarmi.
4. **Livello 2B — Architettura Ibrida Deep Learning su GPU:** è stata sviluppata e validata una rete neurale multi-input e multi-task (convoluzioni temporali strettamente causali multi-scala, unità ricorrenti unidirezionali su sequenze giornaliere e ramo contestuale macro/cross-sezionale, allenata con ensemble multi-seed su accelerazione GPU). In allocazione Long-Only la rete ha battuto nettamente il benchmark azionario (`+34,22%` netto slippage vs `+28,09%`) e gli ensemble ad alberi, ma non ha superato né la baseline momentum né il modello lineare regolarizzato → **non promossa** nella vista Long-Only. Nella vista secondaria *Long/Short*, invece, l'architettura neurale si è classificata al primo posto assoluto per stabilità (`Max Drawdown 8,09%`).
5. **Passo 4B — Controllo Turnover (*Rank Hysteresis*) e Portafoglio Ibrido:** l'introduzione di un buffer di permanenza calibrato unicamente su validazione OOF per evitare rotazioni marginali attorno alla soglia di selezione, combinato con la fusione bilanciata tra baseline momentum e modello lineare regolarizzato più lo scudo regimi non supervisionato, ha prodotto il **miglior profilo complessivo dell'intero programma di ricerca**.

---

## 4. Tabella Comparativa Completa (Test Sigillato Biennale `2024-12 → 2026-12`)

| Modello (Vista Primaria Long-Only, Conto Paper `10.000 $`) | Ordini (2y) | Vista 1: Lordo | Vista 2: Netto Slippage | Vista 3: Netto Comm. Reali | Sharpe Slippage | Sharpe Comm. Reali | Max Drawdown |
|---|---:|---:|---:|---:|---:|---:|---:|
| Benchmark Azionario USA (Passivo) | — | `+28,09%` | `+28,09%` | `+28,09%` | `+0,79` | `+0,79` | `18,76%` |
| Paniere Equipesato 16 ETF (Passivo) | — | `+28,52%` | `+28,52%` | `+28,52%` | `+1,01` | `+1,01` | `14,33%` |
| Baseline Sistematica Momentum | `54` | `+42,62%` | `+41,01%` | `+41,35%` | `+1,19` | `+1,20` | `13,19%` |
| Modello Lineare Regolarizzato (base) | `136` | `+44,90%` | `+40,64%` | `+43,63%` | `+1,17` | `+1,24` | `13,57%` |
| Modello Lineare + Controllo Turnover + Scudo Regimi | `74` | `+33,84%` | `+31,57%` | `+32,56%` | `+0,97` | `+1,00` | `14,00%` |
| Ensemble Gradient Boosting | `132` | `+23,74%` | `+19,92%` | `+22,45%` | `+0,60` | `+0,66` | `17,33%` |
| Rete Neurale Ibrida Deep Learning (GPU) | `143` | `+38,58%` | `+34,22%` | `+37,30%` | `+0,91` | `+0,98` | `18,06%` |
| **Portafoglio Ibrido (Momentum + Lineare + Hysteresis + Scudo Regimi)** | **`15`** | **`+46,59%`** | **`+46,15%`** | **`+45,31%`** | **`+1,32`** | **`+1,29`** | **`13,01%`** |

![Test Sigillato Biennale e Viste Costi](charts/01_sealed_test_performance_and_cost_views.png)

![Validazione Walk-Forward Scudo Regimi](charts/02_unsupervised_regime_drawdown_control_oof.png)

---

## 5. Igiene Scientifica & Prossimi Passi (Miglioramento Continuo)

Poiché la finestra storica sigillata biennale è stata ormai ispezionata attraverso più cicli di ricerca, **nessuna ulteriore ottimizzazione parametrica verrà eseguita su quella stessa finestra**, onde evitare *adaptive overfitting*.

Il miglioramento continuo del sistema prosegue ora lungo tre direttrici disciplinate:
1. **Diario Settimanale *Paper Shadow* Forward:** congelamento delle configurazioni candidate e registrazione settimanale *append-only* su dati futuri realmente inediti, con rendicontazione pubblica trasparente ogni settimana.
2. **Espansione Ortogonale dei Segnali e dell'Universo:** studio su finestre *walk-forward* dedicate di ulteriori classi di attivo liquide (credito societario, fattori stilistici, esposizione internazionale) e segnali macro-creditizi man mano che maturano serie storiche sufficienti.
3. **Livello 3 — Allocazione Dinamica del Rischio e *Position Sizing*:** sperimentazione di metodi di controllo ottimale e *Reinforcement Learning* focalizzati esclusivamente sulla gestione della dimensione delle posizioni, del budget di rischio e del turnover sopra i segnali già validati.

---

## Disclaimer Legale

Questo documento rappresenta un resoconto di ricerca quantitativa sperimentale condotta su dati storici e conti paper simulati. Non costituisce in alcun modo consulenza finanziaria, raccomandazione di investimento o offerta al pubblico. Nessun codice sorgente, parametro operativo o segnale azionabile in tempo reale è divulgato nel presente documento.
