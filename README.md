# Analisi delle vendite e degli scostamenti dal budget di un negozio online (2009-2011)

**Autore:** Matteo Dei · **Stato:** in corso (esplorazione, pulizia, analisi in SQL, analisi statistica e dashboard completate)

## Contesto

Il progetto simula il lavoro di un analista dati in un'azienda di vendita online: rispondere alle domande della direzione sulle vendite, sui resi e sull'andamento rispetto al piano. L'azienda dei dati è un negozio online con sede nel Regno Unito, senza negozi fisici, che vende soprattutto articoli regalo; molti clienti sono grossisti (descrizione del dataset UCI).

## Domande di business

|#|Domanda|Metrica|Decisione|
|-|-|-|-|
|1|Come è andato il 2011 rispetto al budget, mese per mese?|Ricavo reale contro budget, scostamento assoluto e in % (gennaio-novembre 2011)|Dove indagare e se rivedere le previsioni|
|2|Quali paesi generano il ricavo e dove cresce o cala rispetto al budget?|Ricavo per paese, 2011 contro 2010|Dove investire nell'export|
|3|Quanto pesano i resi e dove sono più alti?|Valore dei resi in % delle vendite, per mese e per paese|Dove intervenire su qualità e logistica|
|4|Quanto dipende il ricavo da pochi clienti e quanti tornano a comprare?|Quota di ricavo dei primi clienti, frequenza di acquisto (solo righe con Customer ID)|Fidelizzazione o nuovi clienti|
|5|Quali prodotti fanno la maggior parte del fatturato e quali spiegano il picco di fine anno?|Ricavo per StockCode, curva di Pareto|Scorte prima della stagione alta|

## Dati

* **Fonte:** UCI Machine Learning Repository, *Online Retail II* (https://archive.ics.uci.edu/dataset/502/online+retail+ii).
* **Citazione:** Chen, D. (2012). Online Retail II \[Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D
* **Licenza:** CC BY 4.0.
* **Contenuto:** 1.067.371 righe, dal 01/12/2009 al 09/12/2011, in un file Excel con due fogli (Year 2009-2010 e Year 2010-2011). Ogni riga è un articolo in una fattura. Colonne: Invoice, StockCode, Description, Quantity, InvoiceDate, Price (in sterline), Customer ID, Country. Le fatture che iniziano con "C" sono cancellazioni.
* **File grezzo:** non incluso nel repository (è grande); va scaricato dalla pagina UCI.

## Budget fittizio

Il dataset non contiene un budget. Per esercitare l'analisi degli scostamenti ho costruito un budget fittizio per il 2011 a partire dal fatturato 2010, con una crescita ipotetica del 5%: budget del mese \*m\* del 2011 = ricavo dei prodotti del mese \*m\* del 2010 × 1,05

Si confronta gennaio-novembre 2011, perché dicembre 2011 è incompleto (i dati arrivano al 9 dicembre). Il 2010 è l'unico anno completo. Il 5% è stato fissato prima di guardare i risultati. Le conclusioni sugli scostamenti sono quindi dimostrative.

## Metodo

Python (pandas) per esplorazione e pulizia, tabelle di sintesi con SQL (SQLite, su un database costruito dal dataset pulito), analisi statistica in Python (intervalli di confidenza, test di confronto e una regressione semplice), dashboard in Power BI. Il lavoro è in notebook numerati, da eseguire in ordine.

## Cosa ha mostrato l'esplorazione (01\_esplorazione)

* 53.628 fatture (8.292 cancellazioni), 5.942 clienti, 5.305 codici prodotto, 43 paesi.
* Il Regno Unito vale il 91,9% delle righe e l'84,9% del ricavo.
* Mancano il 22,8% dei Customer ID: sono quasi tutte vendite normali, che per le analisi sui clienti vanno escluse.
* Ci sono voci che non sono prodotti (spedizioni, commissioni, rettifiche, buoni regalo, test), resi e rettifiche di magazzino.
* Il file Excel ha due fogli che si sovrappongono per nove giorni di dicembre 2010 (22.523 righe doppie): la copia viene tolta nella pulizia.
* Il ricavo è stagionale, con un picco da settembre a novembre in entrambi gli anni.

## Decisioni di pulizia (02\_pulizia)

Le righe non vengono eliminate ma etichettate (colonna `TipoRiga`). L'unica rimozione riguarda la sovrapposizione tra i due fogli del file Excel. Il dataset pulito ha 1.044.848 righe (1.067.371 di partenza) e un ricavo netto di 18.909.762,12.

|Problema|Decisione|Impatto|
|-|-|-|
|Fogli sovrapposti (01-09/12/2010)|Tolta la copia del secondo foglio|22.523 righe, 377.488 di ricavo; dicembre 2010 passa da 1.126.445 a 748.957|
|Righe identiche nello stesso foglio|Tenute, segnate (`RigaRipetuta`)|11.812 righe, ricavo 54.228; cambiano il ricavo mensile dei prodotti dello 0,1-0,4%|
|Resi (fatture con "C")|Tenuti, colonna `Reso`|19.494 righe; tasso di reso in valore sui prodotti 2,82%|
|Spedizioni, oneri, buoni, test|Etichettati in `TipoRiga`|5.911 righe nel dataset di partenza|
|Rettifiche di magazzino (prezzo zero, senza cliente)|Categoria a parte|5.914 righe, ricavo 0|
|Righe a prezzo zero con cliente|Prodotti, segnate (`PrezzoZero`)|62 righe|
|Ordine da 80.995 pezzi e sua cancellazione|Trattato a parte|ricavo netto 0|
|Customer ID mancante|Tenuti; esclusi dalle analisi sui clienti (`ClienteNoto`)|cliente noto nel 77,5% delle righe|
|Etichette dei paesi|EIRE e RSA uniformati a Ireland e South Africa|43 paesi|
|Descrizioni multiple per codice|StockCode come chiave, descrizione più frequente|5.305 codici, 353 senza descrizione|

**Definizioni usate nelle analisi.** Ricavo prodotti: quantità × prezzo delle righe di tipo `prodotto`, al netto dei resi. Vendite lorde: ricavo prodotti delle righe che non sono resi. Tasso di reso in valore: resi diviso vendite lorde. Spedizioni e oneri restano separati.

Le righe ripetute dentro lo stesso foglio sono tenute perché potrebbero essere righe vere; i risultati principali sono calcolati anche senza di esse per mostrare quanto la scelta incide (crescita gennaio-novembre 2011 su 2010 del ricavo prodotti: +2,2% con le righe ripetute, +2,3% senza).

## Cosa hanno mostrato le analisi in SQL (03\_analisi\_budget)

Le analisi sono query SQL su un database SQLite costruito dal dataset pulito (tabella `vendite`). Il budget è fittizio, quindi i risultati sono dimostrativi.

* **Valori estremi.** Due casi anomali nel ricavo prodotti: la coppia di fatture 541431 e C541433 (cliente 12346, vendita e reso da 77.183,60 a 16 minuti di distanza, gennaio 2011) e la fattura 556444 (60 pezzi a 649,50 invece di 4,95, cioè 38.970,00 nel ricavo di giugno 2011; la riga C556445 con importo opposto è classificata tra gli oneri). La pulizia non è stata modificata e l'effetto è mostrato come variante.
* **Budget.** Gennaio-novembre 2011: budget 8.827.361, reale 8.591.018, scostamento di -236.343 (-2,7%). Sei mesi sono sotto budget (1, 2, 3, 4, 10, 11) e cinque sopra; aprile è il peggiore (-28,0%). Con una crescita ipotizzata del 3% e del 7% lo scostamento è -0,8% e -4,5%; senza la fattura 556444 è -275.313 (-3,1%).
* **Paesi.** Il Regno Unito pesa l'83,9% del ricavo 2011 ed è a -4,7% rispetto al budget (-357.920); l'Irlanda è a -28,5%; Australia, Francia e Spagna sono sopra il budget, partendo da basi piccole.
* **Resi.** Tasso di reso in valore complessivo 2,82% (2,44% senza la coppia 12346). Tre mesi superano il 5%: maggio 2010, gennaio 2011 (13,62%) e aprile 2011. Tra i paesi più grandi la Francia è al 5,67%.
* **Clienti.** Il primo quinto dei clienti noti porta il 76,8% del ricavo; i clienti con 5 o più fatture sono il 36,4% e portano l'84,8% del ricavo; i primi 10 clienti pesano il 16,2%.
* **Prodotti.** 1.050 codici su 4.909 (il 21,4%) fanno l'80% del ricavo. Alcuni prodotti, tra cui articoli con "Christmas" nel nome, fanno oltre il 70% del loro ricavo tra settembre e novembre, che pesa il 39,5% (2010) e il 40,8% (2011) del ricavo di gennaio-novembre.

## Cosa ha mostrato l'analisi statistica (04\_statistica)

L'analisi usa la tabella per fattura (39.515 fatture di vendita, valore lordo senza resi). Con tanti dati i p-value sono quasi sempre piccoli, quindi si riportano anche le dimensioni degli effetti.

* **Forma della distribuzione.** Il valore per fattura è molto asimmetrico: media 494,31 (intervallo al 95%: 482,56-506,05) e mediana 301,80 (300,54-303,03, bootstrap). Il 1% delle fatture più grandi (395) porta il 17,0% del valore.
* **Regno Unito contro estero.** Il Regno Unito è il 91,6% delle fatture. Le fatture estere hanno valori più alti: mediana 421,65 contro 296,76, differenza di -124,89 (intervallo -143,76/-107,01). Mann-Whitney e test di Welch sui logaritmi danno p < 0,001; il rapporto tra le medie geometriche (UK / estero) è 0,58.
* **2011 contro 2010 (gennaio-novembre).** Meno fatture (17.407 contro 18.077, -3,7%) ma con un valore medio più alto (+6,9%; mediana +1,1%): il valore totale lordo cresce del 2,9%. Mese per mese, il numero di fatture varia da -13,9% (aprile) a +12,4% (maggio) e il valore mediano da -1,8% a +6,8%.
* **Regressione.** Sul logaritmo del valore (35.484 fatture), a parità delle altre variabili: Regno Unito -41,8% (da -44,3% a -39,1%), 2011 +5,2% (da +2,6% a +7,8%), settembre-novembre +9,0% (da +6,2% a +11,9%). Il R² è 0,0176: il modello descrive differenze medie, ma spiega pochissimo del valore di una singola fattura. Lo stesso modello calcolato con statsmodels dà gli stessi coefficienti.
* **Sensibilità.** Le tre fatture più grandi (tutte del Regno Unito e del 2011) pesano molto sul totale: senza di esse la crescita lorda di gennaio-novembre scende da +2,9% a +0,8% e la mediana resta 301,80.

## Limiti

* Dati del 2009-2011 di una sola azienda.
* Nessun costo né margine: non si possono calcolare profitti.
* Il budget è fittizio.
* Il 22,5% delle righe del dataset pulito non ha Customer ID: le analisi sui clienti coprono solo il resto.
* I prezzi sono in sterline e non sono stati convertiti.
* La documentazione UCI descrive StockCode come codice di 5 cifre, ma nei dati ci sono anche codici con lettere (alcuni sono prodotti, altri voci di servizio).
* Non so perché 11.812 righe siano identiche dentro lo stesso foglio: potrebbero essere errori o righe vere.
* Le righe a prezzo zero senza cliente con quantità positiva sono classificate come rettifiche per deduzione dalle descrizioni, non per certezza.
* Per le 62 righe a prezzo zero con un cliente non è nota la causa.
* Due casi anomali restano nel ricavo prodotti (fattura 556444 e coppia 541431/C541433): l'effetto sul budget è mostrato come variante, ma la pulizia non li corregge.
* I tassi di reso dei paesi con poche vendite non sono significativi (per esempio la Nigeria ha resi superiori alle vendite lorde).
* L'analisi statistica riguarda le fatture di vendita lorde (senza resi) e la tabella non contiene il cliente: i test trattano le fatture come indipendenti, mentre fatture dello stesso cliente non lo sono del tutto, quindi i p-value sono probabilmente un po' ottimistici.
* Il R² della regressione è basso (0,0176): le differenze trovate sono nette ma piccole rispetto alla variabilità tra una fattura e l'altra, e non indicano cause.

## Struttura del repository

```
progetto-retail/
├── README.md
├── notebooks/
│   ├── 01_esplorazione.ipynb
│   ├── 02_pulizia.ipynb
│   ├── 03_analisi_budget.ipynb
│   └── 04_statistica.ipynb
├── dashboard/
│   ├── dashboard_retail.pbix       dashboard Power BI (3 pagine)
│   ├── dashboard_retail.pdf        le tre pagine in PDF
│   ├── pagina_1_budget.png         screenshot: ricavo contro budget
│   └── pagina_2_paesi.png          screenshot: scostamento per paese
└── data/
    ├── riepilogo_tipo_riga.csv         ricavo e righe per tipo di riga
    ├── registro_pulizia.csv            impatto della rimozione della sovrapposizione
    ├── ricavo_mensile_prodotti.csv     ricavo prodotti per mese
    ├── prodotti.csv                    una descrizione per codice
    ├── budget_mensile.csv              budget e reale 2011, scostamenti per mese
    ├── ricavo_paesi.csv                ricavo 2010 e 2011 e scostamento per paese
    ├── resi_mensili.csv                vendite lorde, resi e tasso di reso per mese
    ├── fatture.csv                     una riga per fattura di vendita: data, paese, righe e valore
    ├── confronto_fatture_mensile.csv   fatture e valore mediano per mese, 2011 contro 2010
    └── regressione_valore_fattura.csv  coefficienti della regressione sul valore per fattura
```

Per riprodurre il lavoro: scaricare il file Excel dalla pagina UCI, metterlo in una cartella su Drive e eseguire i notebook in ordine.

## Risultati

Il budget è fittizio (crescita del 5% sul 2010, fissata prima di guardare i dati): gli scostamenti mostrano il metodo di analisi, non l'andamento reale dell'azienda. Le risposte alle domande di business sono nelle sezioni dei notebook sopra; qui sono riassunte.

* **1. Rispetto al budget (notebook 03).** Gennaio-novembre 2011 il ricavo dei prodotti è 8.591.018 contro un budget di 8.827.361: -236.343 (-2,7%). Sei mesi su undici sono sotto budget; aprile è il peggiore (-28,0%). Lo scostamento resta negativo anche con una crescita ipotizzata del 3% (-0,8%) e del 7% (-4,5%): la sua dimensione dipende molto da questa ipotesi.
* **2. Paesi (notebook 03).** Il Regno Unito pesa l'83,9% del ricavo 2011 ed è a -4,7% rispetto al budget (-357.920): da solo è sotto budget più dell'intero scostamento, mentre gli altri paesi insieme sono sopra di 121.577. L'Irlanda è a -28,5% (-97.354). Spagna (+87,2%), Francia (+49,6%) e Australia (+341,9%) sono sopra il budget, ma partono da basi piccole (l'Australia aveva 29.309 di ricavo nel 2010).
* **3. Resi (notebook 03).** Il tasso di reso in valore (resi diviso vendite lorde) è 2,82%, 2,44% senza la coppia di fatture 541431 e C541433 del cliente 12346. Tre mesi superano il 5%: maggio 2010 (5,78%), gennaio 2011 (13,62%, un mese che include quella coppia) e aprile 2011 (6,45%). La dashboard mostra i resi per mese; il dettaglio per paese è nel notebook 03, dove la Francia, tra i paesi più grandi, è al 5,67%.
* **4. Clienti (notebook 03).** Tra i clienti noti il primo quinto porta il 76,8% del ricavo; i clienti con 5 o più fatture sono il 36,4% e portano l'84,8% del ricavo; i primi 10 clienti, da soli, pesano il 16,2%.
* **5. Prodotti (notebook 03).** 1.050 codici su 4.909 (il 21,4%) fanno l'80% del ricavo. Settembre-novembre pesa il 39,5% (2010) e il 40,8% (2011) del ricavo di gennaio-novembre; alcuni prodotti, tra cui articoli con "Christmas" nel nome, fanno oltre il 70% del loro ricavo in quei mesi.
* **Valore per fattura (notebook 04).** Sulle fatture di vendita lorde la mediana è 301,80 e la media 494,31. Nel 2011 ci sono meno fatture (-3,7%) con un valore medio più alto (+6,9%; mediana +1,1%): il valore totale lordo cresce del 2,9%, e dello 0,8% senza le tre fatture più grandi. Le fatture estere hanno una mediana più alta di quelle del Regno Unito (421,65 contro 296,76).

### Dashboard

La dashboard Power BI ha tre pagine: ricavo contro budget per mese, scostamento per paese e tasso di reso per mese. Il cursore "Crescita ipotizzata" cambia l'ipotesi del 5% e ricalcola budget e scostamenti. Qui le prime due pagine; le tre pagine sono in `dashboard/dashboard_retail.pdf` e il file Power BI in `dashboard/dashboard_retail.pbix`.

![Dashboard, pagina 1: ricavo 2011 contro budget per mese](dashboard/pagina_1_budget.png)

![Dashboard, pagina 2: scostamento dal budget per paese](dashboard/pagina_2_paesi.png)

### Cosa non si può concludere

* Il budget è fittizio: lo scostamento non dice se l'azienda sia andata bene o male nel 2011.
* Senza costi e margini non si può dire nulla sulla redditività.
* L'analisi statistica descrive differenze tra gruppi di fatture, non cause: il R² della regressione è 0,0176.
* Le analisi sui clienti coprono solo le righe con Customer ID.
* Due casi anomali restano nei dati: senza la fattura 556444 lo scostamento sarebbe -275.313 (-3,1%).
