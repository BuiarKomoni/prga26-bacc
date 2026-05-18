# Mandato di Progetto - BACC 2026

## Premessa

Il progetto nasce dalla richiesta del committente Matteo Vairani
(`<vairani@niu.swiss>`) di evolvere la presenza web del Carnevale di Barbengo
in una soluzione gestibile internamente, con contenuti aggiornabili e raccolta
donazioni online.

## Breve descrizione del progetto

BACC2026 e una web app Laravel con due aree:
1. area pubblica (home, eventi, news, sostienici);
2. area amministrativa protetta per gestione contenuti e monitoraggio donazioni.

## Obiettivi principali

1. Centralizzare la pubblicazione di eventi e news.
2. Abilitare donazioni online in modo semplice e trasparente.
3. Ridurre la dipendenza da piattaforme esterne poco flessibili.
4. Garantire usabilita su mobile e desktop.

## Funzionalita richieste

### AS-IS
1. Pagine pubbliche per home, eventi, news e dettaglio news.
2. Login amministrativo e dashboard unica.
3. CRUD admin per eventi e news.
4. Flusso base checkout/success/cancel.

### TO-BE
1. Verifica server-side completa della sessione Stripe in callback success.
2. Hardening produzione su mail transazionali e gestione errori.
3. Copertura test funzionali estesa.

## Requisiti tecnici

1. Stack: Laravel 13, PHP 8.3, Blade, Vite, Tailwind, MySQL.
2. Persistenza su tabelle: `eventos`, `news_items`, `donazioni`.
3. Middleware `auth` per area riservata.
4. Gestione immagini su disco `public`.

## Soluzione proposta

1. Controller separati: `PublicController`, `AdminController`,
   `StripeController`.
2. Validazioni centralizzate tramite `EventoRequest` e `NewsRequest`.
3. Layout condiviso e componenti Blade per coerenza UI.
4. Pacchetto consegna con codice zippato separato dalla documentazione.

## Fasi di sviluppo

1. Setup tecnico e modellazione database.
2. Implementazione area pubblica.
3. Implementazione area admin (CRUD).
4. Integrazione donazioni.
5. Consolidamento documentazione e consegna.

## Aspetti organizzativi

1. Sviluppo operativo: BK (Buiar Komoni).
2. Validazione periodica con committente.
3. Tracciamento avanzamento su diario attivita e checklist consegna.

## Periodo di lavoro

Gennaio - Giugno 2026.

## Persone coinvolte

- Committente: Matteo Vairani
- Sviluppatore: BK (Buiar Komoni)
- Supervisione didattica: docenti del modulo PRGA

