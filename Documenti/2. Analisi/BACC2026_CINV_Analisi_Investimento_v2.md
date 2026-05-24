# BACC 2026
## Analisi Costi – Benefici
**Buiar Komoni**  
Anno scolastico 2025/2026

---

## Indice

1. [Introduzione](#1-introduzione)
   - 1.1 Descrizione del progetto
   - 1.2 Generalità
   - 1.3 Scopo del progetto
   - 1.4 Mandato
   - 1.5 Importanza dell'analisi degli investimenti
   - 1.6 Procedimento
   - 1.7 Riepilogo dei costi complessivi
2. [Raccolta dei dati](#2-raccolta-dei-dati)
   - 2.1 Dati di progetto
   - 2.2 Tariffari
   - 2.3 Investimenti iniziali: personale
   - 2.4 Investimenti iniziali: hardware e software
   - 2.5 Cash Flow annuali previsti
3. [Analisi dei costi totali](#3-analisi-dei-costi-totali)
   - 3.1 Costi iniziali complessivi
   - 3.2 Costi operativi cumulati
   - 3.3 Totale spesa progetto
4. [Interpretazione dei risultati e conclusioni](#4-interpretazione-dei-risultati-e-conclusioni)

---

## 1. Introduzione

### 1.1 Descrizione del progetto

BACC 2026 è una web application responsive dedicata al Carnevale di Barbengo (Barbengo Arte Cultura Carnevale). Il progetto consente la gestione dinamica di contenuti (eventi e news), l'accesso a un'area amministrativa protetta e la raccolta di donazioni online tramite pagamento elettronico. Il sistema è sviluppato con tecnologia Laravel (PHP), garantendo modularità, manutenibilità e sicurezza.

### 1.2 Generalità

Il committente è Matteo Vairani (`vairani@niu.swiss`), rappresentante del Carnevale di Barbengo. Lo sviluppo è stato svolto interamente da un singolo sviluppatore (Buiar Komoni) nell'ambito del modulo PRGA dell'anno scolastico 2025/2026.

### 1.3 Scopo del progetto

Il progetto BACC ha l'obiettivo di centralizzare la comunicazione dell'associazione, semplificare la pubblicazione di eventi e news, e abilitare donazioni online in modo trasparente e accessibile da mobile e desktop.

### 1.4 Mandato

Realizzare una piattaforma web accessibile da browser che consenta:
- la pubblicazione e gestione di eventi e news tramite area admin
- il flusso completo di donazione online con Stripe
- l'invio di email di conferma tramite MailerSend
- la protezione dell'area admin tramite middleware di autenticazione

### 1.5 Importanza dell'analisi degli investimenti

Prima di impegnare risorse nella realizzazione di BACC 2026, è fondamentale valutare se l'investimento è economicamente sostenibile per l'associazione committente. L'analisi permette di stimare i costi reali di sviluppo e gestione, e di confrontarli con i benefici attesi (monetari e non).

### 1.6 Procedimento

L'analisi segue i seguenti passaggi:

1. Stima dei costi iniziali (personale, hardware e software)
2. Definizione dei flussi di cassa annuali (uscite operative)
3. Calcolo dei costi totali su 5 anni
4. Interpretazione dei risultati e conclusione

**Indicatori utilizzati:**

<u>**Tabella 1**</u>: Indicatori di analisi dell'investimento utilizzati.

| Tipo | Indicatore |
|------|-----------|
| Statici | Costi del progetto |
| Statici | Benefici monetizzabili / quantitativi / qualitativi |
| Statici | Redditività (ROI) |
| Statici | Periodo di recupero (PBP – Payback Period) |

### 1.7 Riepilogo dei costi complessivi

Gli indicatori statici consentono di verificare se i benefici diretti e indiretti (donazioni, risparmio operativo, visibilità) compensano il costo dell'investimento nel tempo.

---

## 2. Raccolta dei dati

### 2.1 Dati di progetto

- Durata stimata: **5 anni**
- Tasso d'interesse calcolatorio: **10%**
- Valore di recupero a fine vita: **CHF 0** (nessun valore residuo previsto)

### 2.2 Tariffari

Viene indicato il tariffario applicato abitualmente in area informatica in Ticino.

<u>**Tabella 2**</u>: Tariffario orario per funzione professionale in area informatica (Ticino).

| Funzione | Tariffa oraria [CHF] |
|---------|---------------------|
| Primo contatto / appuntamento | 70 |
| Sviluppatore | 50 |
| Analista | 45 |
| Responsabile comunicazione | 30 |

*Fonte: [05 - Calcolo preventivo.xlsx](https://opencampus.edu.ti.ch/contentfolder/download/119935) (HopeWeCanDoIt sagl, 2024). Il documento calcola un costo orario interno di CHF 43.42 e una tariffa di fatturazione oraria di CHF 109.70 (senza IVA) per una società di consulenza informatica in Ticino. Le tariffe della tabella sopra sono applicate al contesto specifico del progetto BACC 2026, in linea con il profilo associativo no-profit del committente.*

### 2.3 Investimenti iniziali: personale

Per la completa realizzazione del progetto sono stimate **105 ore** di lavoro, per un costo totale di **CHF 5'200**.

<u>**Tabella 3**</u>: Investimenti iniziali per il personale – ripartizione per attività.

| Funzione | Ore | Tariffa [CHF/h] | Costo [CHF] |
|---------|-----|----------------|------------|
| Analisi requisiti e use case | 10 | 45 | 450 |
| Sviluppo backend (Laravel, DB, Stripe) | 60 | 50 | 3'000 |
| Sviluppo frontend (Blade, Tailwind) | 20 | 50 | 1'000 |
| Testing, documentazione e consegna | 15 | 50 | 750 |
| **Totale** | **105** | | **5'200** |

### 2.4 Investimenti iniziali: hardware e software

Gli investimenti iniziali per hardware e software ammontano a **CHF 350**.

<u>**Tabella 4**</u>: Investimenti iniziali per hardware e software.

| Voce | Costo [CHF] | Giustificazione |
|-----|------------|----------------|
| Dominio + hosting (1 anno) | 200 | Server per il primo anno |
| Promozione lancio sito | 150 | Comunicazione sui social dell'associazione |
| Stripe (commissioni transazione) | 0 | Costo variabile, nessun fisso iniziale |
| MailerSend (piano base) | 0 | Piano gratuito sufficiente per i volumi iniziali |
| Laravel, PHP, MySQL | 0 | Open source, nessun costo di licenza |
| **Totale** | **350** | |

### 2.5 Cash Flow annuali previsti

I flussi di cassa annuali sono costituiti dai costi operativi ricorrenti e dalle potenziali entrate da donazioni.

**Uscite annuali:**

<u>**Tabella 5**</u>: Uscite operative annuali ricorrenti.

| Voce | Costo annuale [CHF] |
|-----|-------------------|
| Rinnovo hosting + dominio | 200 |
| MailerSend (superamento piano gratuito) | 120 |
| Manutenzione sviluppatore (5h × CHF 50) | 250 |
| **Totale uscite annuali** | **570** |

**Entrate potenziali annuali (donazioni):**

<u>**Tabella 6**</u>: Scenari di entrata annuale tramite donazioni online.

| Scenario | Donatori stimati | Donazione media [CHF] | Entrata annua [CHF] |
|---------|-----------------|----------------------|-------------------|
| Pessimistico | 20 | 15 | 300 |
| Realistico | 50 | 20 | 1'000 |
| Ottimistico | 100 | 25 | 2'500 |

---

## 3. Analisi dei costi totali

### 3.1 Costi iniziali complessivi

<u>**Tabella 7**</u>: Riepilogo dei costi iniziali complessivi.

| Voce | Costo [CHF] |
|-----|------------|
| Personale | 5'200 |
| Hardware e software | 350 |
| **Totale costi iniziali** | **5'550** |

I costi annuali totali includono anche le componenti figurative:

```
Costi annuali = Costi monetari annuali
              + Ammortamento annuale (5'550 / 5 anni = 1'110)
              + Interessi sul capitale medio (5'550 / 2 × 10% = 278)
              = CHF 570 + CHF 1'110 + CHF 278 = CHF 1'958/anno
```

### 3.2 Costi operativi cumulati

5 anni × CHF 570 = **CHF 2'850**

### 3.3 Totale spesa progetto

CHF 5'550 + CHF 2'850 = **CHF 8'400**

---

## 4. Interpretazione dei risultati e conclusioni

**Riepilogo finale:**

<u>**Tabella 8**</u>: Riepilogo finale dei costi e delle entrate su 5 anni.

| Voce | Importo [CHF] |
|-----|--------------|
| Costi iniziali (personale + HW/SW) | 5'550 |
| Costi operativi cumulati (5 anni) | 2'850 |
| **Totale spesa progetto (5 anni)** | **8'400** |
| Entrate donazioni scenario realistico (5 anni) | 5'000 |
| **Costo netto stimato (5 anni)** | **3'400** |

**Conclusioni:**

- L'impegno finanziario complessivo per realizzare e gestire BACC 2026 per 5 anni è stimato in **CHF 8'400**.
- A differenza di progetti senza ricavi, BACC prevede entrate reali tramite donazioni online. Nello scenario realistico (50 donatori × CHF 20/anno), le entrate cumulate su 5 anni raggiungono **CHF 5'000**, riducendo il costo netto a **CHF 3'400**.
- I **benefici qualitativi** non monetizzabili includono: maggiore visibilità dell'associazione, semplificazione della gestione interna, comunicazione professionale verso la comunità.
- I **benefici quantitativi** includono: risparmio di tempo per l'aggiornamento dei contenuti (~2h/settimana risparmiata rispetto alla gestione manuale).
- Si raccomanda di monitorare periodicamente i costi operativi e di promuovere attivamente il canale donazioni per avvicinarsi allo scenario ottimistico.
- L'investimento risulta **sostenibile** considerando la natura no-profit dell'associazione e il supporto istituzionale del committente.
