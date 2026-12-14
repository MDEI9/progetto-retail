# Analisi delle vendite e degli scostamenti dal budget di un negozio online (2009-2011)

**Autore:** Dei Matteo · **Stato:** in corso (settimana 7 del piano di studio)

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
* **Contenuto:** 1.067.371 righe, dal 01/12/2009 al 09/12/2011. Ogni riga è un articolo in una fattura. Colonne: Invoice, StockCode, Description, Quantity, InvoiceDate, Price (in sterline), Customer ID, Country. Le fatture che iniziano con "C" sono cancellazioni.
* **File grezzo:** non incluso nel repository (è grande); va scaricato dalla pagina UCI.

## Budget fittizio

Il dataset non contiene un budget. Per esercitare l'analisi degli scostamenti ho costruito un budget fittizio per il 2011 a partire dal fatturato 2010, con una crescita ipotetica del 5%:

> budget del mese \*m\* del 2011 = ricavo del mese \*m\* del 2010 × 1,05

Si confronta gennaio-novembre 2011, perché dicembre 2011 è incompleto (i dati arrivano al 9 dicembre). Il 2010 è l'unico anno completo. Il 5% è stato fissato prima di guardare i risultati. Le conclusioni sugli scostamenti sono quindi dimostrative.

## Metodo

Python (pandas) per esplorazione e pulizia, tabelle di sintesi con SQL, un test statistico e una regressione semplice, dashboard in Power BI. Il lavoro è in notebook numerati.

## Cosa ha mostrato l'esplorazione (notebook 01)

* 53.628 fatture (8.292 cancellazioni), 5.942 clienti, 5.305 codici prodotto, 43 paesi.
* Il Regno Unito vale il 91,9% delle righe e l'84,9% del ricavo.
* Mancano il 22,8% dei Customer ID: sono quasi tutte vendite normali, che per le analisi sui clienti vanno escluse.
* Ci sono voci che non sono prodotti (spedizioni, commissioni, rettifiche, buoni regalo, test), resi, rettifiche di magazzino e 34.335 righe duplicate (3,22%).
* Il ricavo è stagionale, con un picco da settembre a novembre in entrambi gli anni.

## Limiti

* Dati del 2009-2011 di una sola azienda.
* Nessun costo né margine: non si possono calcolare profitti.
* Il budget è fittizio.
* Il 22,8% delle righe non ha Customer ID: le analisi sui clienti coprono solo il resto.
* I prezzi sono in sterline e non sono stati convertiti.
* La documentazione UCI descrive StockCode come codice di 5 cifre, ma nei dati ci sono anche codici con lettere (alcuni sono prodotti, altri voci di servizio).

## Struttura del repository

```
progetto-retail/
├── README.md
├── notebooks/
│   ├── 01\_esplorazione.ipynb
│   ├── 02\_pulizia.ipynb            (in arrivo)
│   ├── 03\_analisi\_budget.ipynb     (in arrivo)
│   └── 04\_statistica.ipynb         (in arrivo)
├── dashboard/                      (screenshot e file Power BI)
└── data/                           (solo tabelle di sintesi, file piccoli)
```

## Risultati

Da compilare a fine progetto.

