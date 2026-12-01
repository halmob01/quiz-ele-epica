# Inventario dei componenti riutilizzabili — Quiz Le voci dell'epica

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Quiz con punteggio e classifica condivisa via Apps Script. È una fonte utile per la UX di classe e il protocollo di checkpoint, non la base raccomandata per un nuovo backend. Le integrazioni operative non vengono testate né copiate.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, a contratti/documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| Q01 | [questions.js](../questions.js) | QUESTIONS, validate, score | Banca dati con tema, difficoltà, fonte, risposta e spiegazione; validazione e score | Quiz tematici con metadati didattici | E/A: estrarre schema/valutatore, contenuti specifici; confrontare corso-arabofoni |
| Q02 | [questions.js](../questions.js) | hash, shuffledOptions | Ordine deterministico delle opzioni dal seme | Quiz con ordine stabile durante partita | P/A: hash per shuffle, non autenticazione; test distribuzione e ripristino |
| Q03 | [app.js](../app.js) | renderQuestion, progress, scoreboard, renderEnd | Feedback immediato, avanzamento, risultati | Quiz rapidi per telefono e LIM | E/B: DOM, banca e config; non dipendere dal backend per giocare |
| Q04 | [app.js](../app.js) | ensureIds, fullPrefix, postCheckpoint, maybeSync | Identità sessione, risposte cumulative e retry checkpoint | Protocollo di invio parziale e finale | E/A: separare coda/ACK/API; verificare consistenza fra ricariche; minimizzare dati |
| Q05 | [app.js](../app.js) | pollShared, leaderboard, renderBoard | Lettura e visualizzazione risultati condivisi | Classifica proiettata in classe | E/B: separare vista e trasporto; non imporre confronto pubblico |
| Q06 | [app.js](../app.js) | joinQrSvg, renderHome | QR di ingresso e menu | Accesso rapido per classe | E/B: URL/QR specifici; generare dinamicamente per sessione e destinazione verificata |
| Q07 | [apps-script/Code.gs](../apps-script/Code.gs) | doPost, digest_, LockService, ANSWER_KEY | Verifica token sessione, ricalcolo punti da risposte, scrittura serializzata | Modello di verifica punteggio server | D/A: ricalcolare lato server, ma chiave/domande client e token non impediscono manipolazioni; non trasferire foglio, URL, autorizzazioni |
| Q08 | [apps-script/Code.gs](../apps-script/Code.gs) | doGet, rows_, resetClassifica | Classifica e reset tramite foglio | Requisiti di servizio di classe | X per implementazione: valutare accesso, abuso JSONP, quote, privacy; preferire Supabase con RLS/RPC verificati |
| Q09 | [README.md](../README.md) | Soprannomi, proiezione, checkpoints | Regole d'uso in aula e stato collaudo | Protocollo formativo non valutativo | D/A: test reali multi-telefono e servizio necessari; niente dati personali |

## Adozione

Da riusare: metadati dei quesiti, ordine stabile, interfaccia LIM e semantica dei checkpoint, ricalcolo server. Non riusare endpoint, ID del foglio o chiave delle risposte come meccanismo antifrode. Integrazione preferita da valutare: Feudo II classifica RPC e sessioni, motore quiz di corso-arabofoni.

## Limiti e manutenzione

Analisi statica di sorgenti e contratti selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.
