Main_Corretto --> Contiene lo sviluppo della consegna nella forma di Jupyter Notebook

OLD_Main --> Contiene una prima soluzione con un errore non visto nei dati.



**Problemi per un impianto vero:**

- Modello puramente deterministico. Il modello assume i valori di Prelievo previsto come dati certi quando realisticamente possono essere soggetti a fluttuazioni di cui il modello
  non tiene conto. Per esempio, nel modello, il livello del serbatoio scende fino a 1.82 metri, vicino al limite minimo di 1.5 m --> Studiare la sensitività del modello alle fluttuazioni
  perché il margine attuale è già stretto
- Medie di Pompata e Potenze assunte fisse nel tempo (giustificate dal modello ML). Cambiamenti fisici nel comportamento dell'impianto, come usura, potrebbero rendere questi valori 
  obsoleti e il piano "ottimo" smetterebbe di esserlo senza che nessun errore venga sollevato.
- Nel modello ottimale risulta utilizzata quasi esclusivamente la pompa 1 per motivi di efficienza energetica. Questo potrebbe portare ad un'eccessiva usura del singolo impianto -->
  si potrebbe aggiungere un vincolo sul numero di accessioni della singola pompa
- Miopia ad orizzonti temporali più omogenei. Il piano è ottimo per il giorno martedì 11/08/26 ma non tiene in nessun conto le necessità dei giorni successivi o precedenti.

**Controlli proposti**

- Controllo dello scostamento fra Prelievo previsto e reale ed eventuali modifiche del piano ottimale a seconda delle fluttauzioni
- Controllo regolare (e.g. settimanale o bisettimale) dei livelli di soglia di Pompata per individuare eventuali derive e sistemare conseguentemente i valori medi del modello
- Limiti fisici ai valori misurati dai sensori per segnalare eventuali misurazioni anomale: spike, valori non fisici, ecc...
- Vincoli sui valori di accesione e spegnimento delle pompe per evitare accensioni/spegnimenti troppo ravvicinati o utilizzi eccessivi

**Possibili lavori aggiuntivi**

- Lavoro a monte sullo studio più approfondito dell'impianto: conoscenza dei limiti operativi,...
- Utilizzare un modello stocastico invece di uno deterministico. Invece di un singolo profilo di Prelievo previsto, si potrebbero generare diversi scenari dalla distribuzione storica
  del singolo giorno simulando diverse possibili fluttuazioni (alto/basso/medio prelievo) e minimizzando la funzione obiettivo in modo tale che i vincoli siano rispettati in tutti gli 
  scenari, pesati per la loro probabilità; oppure generando scenari campionando pattern orari reali da giorni storici simili, evitando così l'incidenza di pattern giornalieri e rendendo il 
  modello più robusto alle fluttuazioni.
- Utilizzare orizzonti rolling su finestre di 24/48 ore per non trattare i giorni come istanze isolate ma come un andamento continuo