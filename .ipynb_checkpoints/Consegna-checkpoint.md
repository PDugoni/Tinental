# Prova tecnica — AI Engineer @ Tinental

## Contesto

Tinental sviluppa **Caleno**, una piattaforma IoT per l'ottimizzazione energetica di
infrastrutture idriche: schede a bordo campo controllano pompe e inverter su acquedotti
reali, con l'obiettivo di ridurre i consumi elettrici senza mai compromettere il servizio.

L'impianto di questo esercizio è **simulato**, ma la struttura del problema e il tipo di dati
sono quelli con cui lavoriamo davvero.

### L'impianto

Una stazione di sollevamento alimenta un serbatoio di accumulo, dal quale la rete di
distribuzione preleva acqua secondo un profilo giornaliero tipico.

- **Serbatoio**: sezione utile **800 m²**, altezza utile 1,0 – 5,0 m.
  Limiti **operativi** ammessi: **1,5 m ≤ livello ≤ 4,5 m**.
- **Pompe**: due gruppi centrifughi in parallelo, comando **ON/OFF** (nessun inverter,
  nessuna regolazione di velocità). Possono lavorare singolarmente o entrambe insieme.
- **Acquisizione**: dati orari da PLC, storicizzati da una scheda a bordo campo.

## File forniti

| File | Contenuto |
|---|---|
| `dati_storici_impianto.csv` | 60 giorni di dati orari (11/06/2026 – 09/08/2026) |
| `prelievo_previsto_24h.csv` | Previsione del prelievo per martedì 11/08/2026 |
| `fasce_tariffarie.csv` | Fascia oraria e prezzo dell'energia per ogni ora della settimana |

### `dati_storici_impianto.csv`

| Colonna | Unità | Descrizione |
|---|---|---|
| `timestamp` | — | Istante di inizio dell'ora di riferimento |
| `livello_serbatoio_m` | m | Livello nel serbatoio, misurato **all'inizio** dell'ora |
| `portata_prelievo_ls` | l/s | Portata prelevata dalla rete, **media sull'ora** |
| `portata_pompata_ls` | l/s | Portata immessa dalle pompe, **media sull'ora** |
| `prevalenza_m` | m | Prevalenza alla mandata, media sull'ora |
| `potenza_kw` | kW | Potenza elettrica assorbita dalla stazione, media sull'ora |
| `pompa_1_stato` | 0/1 | Stato di marcia della pompa 1 |
| `pompa_2_stato` | 0/1 | Stato di marcia della pompa 2 |

**Convenzione di bilancio** — con la convenzione qui sopra vale:

```
livello[t+1] = livello[t] + (portata_pompata[t] - portata_prelievo[t]) * 3.6 / 800
```

(3,6 converte l/s in m³/h; 800 m² è la sezione del serbatoio.)

I dati arrivano dalla catena di acquisizione reale, con tutto quello che ne consegue.

### `fasce_tariffarie.csv`

`giorno_settimana` segue la convenzione Python: **0 = lunedì … 6 = domenica**.

## Cosa ti chiediamo

Il tempo di riferimento complessivo è **4–5 ore**. I tempi indicati per ogni punto servono
solo a farti tarare lo sforzo.

### 1 — Esplorazione e qualità del dato (~1 h)

Guarda i dati e dicci cosa non torna. Per ogni problema che trovi: come lo hai individuato,
quanto pesa, e come lo tratteresti.

Poi la domanda che ci interessa di più: **come rileveresti automaticamente questi problemi su
un impianto in produzione**, dove nessuno sta guardando i grafici?

### 2 — Modello energetico (~1 h 30)

Ricava dai dati un modello della potenza elettrica assorbita in funzione delle grandezze
idrauliche (portata, prevalenza, configurazione delle pompe).

Validalo con un criterio che ritieni sensato e dicci **quanto ti fidi del risultato**: dove il
modello è affidabile, dove no, e in quali condizioni non lo useresti.

### 3 — Scheduling a 24 ore (~1 h 30)

Usando il profilo di prelievo previsto e le fasce tariffarie, proponi un **piano orario di
accensione delle pompe** per il 11/08/2026 che minimizzi il costo dell'energia.

Vincoli:

- livello del serbatoio sempre tra **1,5 m** e **4,5 m**;
- livello iniziale (ore 00:00) = **2,85 m**;
- livello a fine orizzonte (ore 24:00) **non inferiore** a quello iniziale
  (non vale svuotare il serbatoio per risparmiare);
- pompe **ON/OFF**, decisione oraria, configurazioni ammesse: nessuna, P1, P2, entrambe;
- massimo **6 avviamenti** complessivi nelle 24 ore (somma delle due pompe).

L'approccio è libero: programmazione lineare intera, programmazione dinamica, euristica,
ricerca esaustiva. Conta che i vincoli siano rispettati, che il costo sia calcolato
correttamente e che tu sappia motivare la scelta del metodo.

Confronta il tuo piano con quello che avrebbe fatto la logica attualmente in uso
sull'impianto (la puoi dedurre dallo storico) e quantifica la differenza.

### 4 — Nota scritta, mezza pagina (~30 min)

- Cosa si rompe quando questo sistema va in produzione su un impianto vero?
- Cosa monitoreresti, e con quali soglie o criteri?
- Cosa faresti con due settimane di tempo invece di cinque ore?

**Questa parte pesa quanto le altre tre e la leggeremo per prima.**

## Regole

- **Strumenti AI**: usali pure (Claude, ChatGPT, Copilot, quello che preferisci). Li usiamo
  tutti quotidianamente. Ti chiediamo solo due righe su come li hai usati, dove ti sono
  serviti e dove ti hanno portato fuori strada.
- **Librerie**: qualsiasi libreria Python. Se usi pacchetti poco comuni, indica come installarli.
- **Tempo**: 4–5 ore è il budget su cui l'esercizio è tarato, non un limite che verificheremo.
  Se qualcosa non ci sta, lascialo indietro e scrivi cosa avresti fatto. Una consegna parziale
  e ragionata vale più di una completa e affrettata.
- **Consegna**: repo Git o archivio zip, con notebook o script, la nota del punto 4 e un
  `README` breve con le istruzioni per far girare tutto.
- **Dubbi**: scrivici. Chiarire il testo non fa parte della prova.

## Dopo la consegna

Ci vediamo per circa un'ora e mezza: ci racconti la tua soluzione, poi cambiamo un paio di
requisiti e ragioniamo insieme su come cambierebbe l'approccio. Non dovrai scrivere codice
dal vivo.
