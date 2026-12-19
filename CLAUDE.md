# app-boilerplate-site

Il sito della documentazione del template `app-boilerplate`. Come funziona, come si modifica una pagina
e come si tiene allineato al template: `README.md`.

## Tempi e stato

La stessa regola del `CLAUDE.md` del template.

- **Prima di iniziare un lavoro si dà una stima** della durata e del costo.
- **Ogni singola attività si misura**, con l'ora di inizio e di fine e con i token consumati fra le due.
  Per esempio: lettura del
  CHANGELOG, scrittura delle pagine, `npm run build` e controlli, commit e push, attesa della Action,
  pulizia.
- **Le misure si aggiungono a un file fuori dal repository**:
  `C:\repos\_tempi\app-boilerplate-site.csv`. Colonne:
  `data,progetto,lavoro,attività,inizio,fine,durata_s,note,token_input,token_output,token_cache,costo_stimato_usd`
  (durata in secondi). Se la cartella o il file non esistono, si creano, con la riga d'intestazione.
  Si registra ogni attività di ogni lavoro.
- **I token non si contano a mano**: li legge dai log della sessione lo script del template,
  `C:/repos/app-boilerplate/template/scripts/tempi-token.mjs`. All'inizio, con `--richiesta`, dà l'ora
  della richiesta, da cui parte la prima attività; ogni attività comincia dove finisce quella prima. A
  fine lavoro si aggiungono le righe con le colonne dei token vuote e si lancia con
  `--csv C:/repos/_tempi/app-boilerplate-site.csv --lavoro "<lavoro>"`: le riempie e stampa la tabella.
  Un'attività che non si può separare resta vuota e il lavoro riceve la riga "Totale del lavoro",
  spiegata nelle note, da non sommare alle altre. Le righe `Riepilogo finale` (in sospeso finché il turno
  non è finito: la completa il `--csv` dopo, anche senza `--lavoro`) e `Ripresa della sessione` (la cache
  riscritta dopo una pausa o un riassunto del contesto) le aggiunge lo script. Il costo è una stima a listino, non una fattura.
- **Le attese dell'utente vanno su una riga a parte**: una risposta che non arriva o la sessione ferma
  sono l'attività `Attesa dell'utente`, mai dentro una riga di lavoro, e non entrano nei totali.
  Cominciano alla fine del turno prima, che `--richiesta` stampa nella seconda riga.
- **Sulle righe di push**, nelle note, i minuti di quota di Actions della run, se ci sono.
- **L'ora di fine si prende alla fine dell'ultimo comando dell'attività** (`date` in coda), non all'inizio del
  comando dopo: altrimenti i token spesi per scrivere quel comando finiscono nell'attività prima.
- **Alla fine di ogni lavoro si mostra la tabella di tempi e token**: i token
  (input, output, cache, totale) prima di tutto e le attività con più token totali in cima; il costo in
  dollari è solo l'ultima colonna, indicativa.
  Si confronta con la stima.
- **Ogni messaggio all'utente finisce con una riga di stato**:
  - `✅ FINITO`;
  - `⏳ IN CORSO:` quando si aspetta un proprio processo (Action, verify, build) e dall'utente non serve
    niente: che cosa sta girando e quanto manca circa;
  - `⏸️ ASPETTO TE:` con che cosa serve, solo quando serve una risposta dell'utente;
  - `⛔ FERMO:` con il motivo.
- **Non ci si ferma mai senza riga di stato.** Un turno non finisce dopo un comando o con un
  aggiornamento a metà: o si va avanti fino alla fine del lavoro, o si scrive un messaggio che si chiude
  con `⏳ IN CORSO:`, `⏸️ ASPETTO TE:` o `⛔ FERMO:`. Il 2026-12-12 un lavoro è rimasto fermo 4 ore e mezza dopo la
  build, senza che l'utente potesse accorgersene.
