# app-boilerplate-site

Il sito della documentazione del template `app-boilerplate`. Come funziona, come si modifica una pagina
e come si tiene allineato al template: `README.md`.

## Tempi e stato

La stessa regola del `CLAUDE.md` del template.

- **Prima di iniziare un lavoro si dà una stima** della durata.
- **Ogni singola attività si misura**, con l'ora di inizio e di fine. Per esempio: lettura del
  CHANGELOG, scrittura delle pagine, `npm run build` e controlli, commit e push, attesa della Action,
  pulizia.
- **Le misure si aggiungono a un file fuori dal repository**:
  `C:\repos\_tempi\app-boilerplate-site.csv`. Colonne:
  `data,progetto,lavoro,attività,inizio,fine,durata_s,note` (durata in secondi). Se la cartella o il
  file non esistono, si creano, con la riga d'intestazione. Si registra ogni attività di ogni lavoro.
- **Alla fine di ogni lavoro si mostra la tabella dei tempi**, con le attività più lunghe in cima,
  confrontata con la stima.
- **Ogni messaggio all'utente finisce con una riga di stato**:
  - `✅ FINITO`;
  - `⏸️ ASPETTO TE:` con che cosa serve;
  - `⛔ FERMO:` con il motivo.
- **Non ci si ferma mai senza riga di stato.** Un turno non finisce dopo un comando o con un
  aggiornamento a metà: o si va avanti fino alla fine del lavoro, o si scrive un messaggio che si chiude
  con `⏸️ ASPETTO TE:` o `⛔ FERMO:`. Il 2026-12-12 un lavoro è rimasto fermo 4 ore e mezza dopo la
  build, senza che l'utente potesse accorgersene.
