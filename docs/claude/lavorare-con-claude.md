# Lavorare con Claude

Le altre pagine di questa sezione descrivono l'organizzazione dal punto di vista di Claude. Questa
è dal tuo: come chiedere una modifica, che cosa controllare nei momenti in cui Claude si ferma,
come correggere la rotta e come tenere una sessione in buono stato.

## Aprire la sessione

Apri Claude Code **nella root del monorepo**, non in `apps/backend` o `apps/frontend`. Da lì:

- vale il `.claude/` del progetto: skill, comandi, permessi;
- si carica il `CLAUDE.md` di root, e quelli delle app quando Claude ci entra;
- una modifica che attraversa backend e frontend sta in una sessione sola.

Prima di cominciare, conviene che il working tree sia pulito o su un branch dedicato: alla fine
avrai un diff che contiene solo questa modifica, più facile da rivedere e da committare.

## Chiedere una modifica

Una buona richiesta dice **che cosa deve succedere**, non come scriverlo: il come lo sanno le
istruzioni del progetto.

| Meno efficace | Più efficace |
|---|---|
| "Crea un'entità Supplier con un controller" | "Mi serve l'anagrafica fornitori: ragione sociale, partita IVA univoca, email, attivo sì/no. La vedono tutti, la modificano gli amministratori" |
| "Sistema il dialog" | "Nel dialog dei fornitori, se il salvataggio fallisce il dialog si chiude lo stesso. Deve restare aperto e mostrare l'errore" |
| "Aggiungi un filtro" | "Nella lista fornitori voglio filtrare per attivo/non attivo, insieme alla ricerca che c'è già" |

Che cosa aiuta mettere nella richiesta:

- **il comportamento atteso** dal punto di vista di chi usa l'applicazione;
- **le decisioni che hai già preso**: chi può fare che cosa, se la cancellazione è logica, se ci
  sono dati esistenti da migrare;
- **un riferimento**, se ne hai uno: "come la pagina dei gruppi";
- **per un bug, come si riproduce** e che cosa succede invece di ciò che ti aspetti.

Se manca una decisione che spetta a te, Claude te la chiede prima di scrivere codice
(vedi [Capire](ciclo-di-una-modifica.md#1-capire)). Se ti accorgi di non saperla prendere, dillo:
Claude può presentarti le alternative con le conseguenze, ma la scelta resta tua.

## Comando o richiesta libera?

| Se devi… | Usa |
|---|---|
| Creare un'entità nuova con tutto il CRUD | `/new-feature <Entità>` |
| Aggiungere o togliere un campo ovunque | `/add-field`, `/remove-field` |
| Correggere un bug descritto a parole | `/fix` |
| Rivedere ciò che hai o che ha scritto Claude | `/revisione` per le convenzioni, `/code-review high` per i bug |
| Tutto il resto | Una richiesta in linguaggio naturale: le skill giuste si attivano da sole |

I comandi sono descritti in [Le skill e i comandi](skill.md#i-comandi).

## I momenti in cui Claude si ferma

Ci sono tre punti in cui il lavoro aspetta te. Sono anche i tre punti in cui un tuo controllo
rende di più.

### Le domande

Rispondi a tutte, anche con "scegli tu il default": a quel punto Claude usa il default del
progetto e lo scrive nel riepilogo, così resta visibile.

### Il piano

Quando Claude propone un piano (vedi [Pianificare](ciclo-di-una-modifica.md#2-pianificare)), è il
momento più economico per correggerlo: cambiare una riga del piano costa un minuto, cambiare il
codice dopo costa un giro intero. Controlla soprattutto:

- **i permessi**: nomi e ruoli a cui vanno;
- **le migration**: se toccano dati esistenti, e come;
- **dove sta la logica**: una regola di business deve stare nell'aggregato, non nell'handler o
  nella pagina;
- **che cosa non c'è**: una pagina che ti aspettavi, un filtro, un test.

Se qualcosa non va, rispondi con la correzione invece di approvare: Claude rivede il piano e te lo
ripropone.

### Il riepilogo finale

A fine lavoro Claude ti consegna i file toccati, l'esito dei controlli, le segnalazioni dei reviewer
con ciò che ne ha fatto, e un messaggio di commit proposto (vedi [Chiudere](ciclo-di-una-modifica.md#6-chiudere)).
Prima di committare:

- **leggi il diff**, almeno nelle parti che toccano dominio, permessi e migration;
- **guarda l'esito dei controlli**: se Claude dice che un controllo è rosso per una ragione esterna,
  verifica che lo sia davvero;
- **prova l'applicazione** sul caso che hai chiesto: i test dicono che il codice fa ciò che i test
  verificano, non che fa ciò che volevi.

### La tabella dei tempi e la riga di stato

Dalla 9.3.1 ogni lavoro si chiude con due cose in più.

**La tabella dei tempi**, con i token di ogni attività (input, output, cache, totale), la durata e, come
ultima colonna indicativa, il costo; in cima le attività con più token, e se c'era una stima, il
confronto. L'esempio qui sotto è di prima dei token, con la sola durata. Serve a
capire dove va il tempo e a fare stime migliori la volta dopo. Per esempio, dall'update di `app-demo`
alla 9.3.1:

| Attività | Durata |
|---|---|
| Prova nel browser | 7 min |
| `pnpm verify`, primo giro | 2 min 44 s |
| `/code-review high` | 2 min 12 s |
| `copier update` | 1 min 43 s |
| Conflitti, 4 file | 33 s |

Le stesse misure si aggiungono a un file CSV fuori dal repository, uno per progetto:
`C:\repos\_tempi\<repository>.csv`, con le colonne
`data,progetto,lavoro,attività,inizio,fine,durata_s,note,token_input,token_output,token_cache,costo_stimato_usd`.
Le colonne dei token (input senza la cache, output, cache scritta e letta) e il costo stimato le riempie
lo script del template `scripts/tempi-token.mjs`, che legge i log della sessione di Claude Code: Claude
scrive le righe con quelle colonne vuote e lo lancia a fine lavoro. Il costo è una stima ai prezzi di
listino dell'API, non una fattura. Sta fuori perché riguarda il modo di lavorare
e non il codice: non compare nei diff e non viene toccato da un update. Claude lo crea alla prima misura,
e si apre con Excel.

Due regole tengono le misure oneste. Le **attese** di una tua risposta, o una sessione rimasta ferma,
vanno su una riga a parte, `Attesa dell'utente`, e non entrano nei totali del lavoro: nei registri del
12 e 13 dicembre 2026 due righe con dentro le attese valevano più di sette ore, e il lavoro vero era
circa la metà del totale. L'attesa comincia quando finisce il turno di Claude, e il totale la lascia
fuori da sé. Sulle righe di push, rilascio e deploy, nelle note, ci sono i **minuti di
quota** di GitHub Actions consumati dalla run, perché la quota gratuita è una sola per tutti i
repository.

Due righe le aggiunge lo script da solo:

- **`Riepilogo finale`**: dall'ultimo comando alla fine del turno, cioè il tempo e i token per scrivere il
  riepilogo e la tabella. Mentre Claude li scrive il turno non è finito: nella tabella la riga è vuota,
  e si completa la volta dopo che lo script lavora su quel file;
- **`Ripresa della sessione`**: dopo una lunga pausa, o un riassunto del contesto, Claude Code riscrive la
  cache della conversazione. È un costo vero, ma non dell'attività in cui cade: il 16 dicembre 2026 una
  riga da 301 token di output costava 2,61 $, e 2,60 erano la cache riscritta dopo quasi nove ore.

**Le durate sembrano corte, ma sono quasi giuste.** Controllate sui log del 16 dicembre 2026: un lavoro su
circa 30 file registrato in 9 min 22 s ne era durato 10 min 2 s, e la differenza era il riepilogo finale.
Il tempo lungo di una giornata sta fra un turno e l'altro: leggere, decidere, rispondere. Per finire
prima conviene dare a Claude tutte le risposte insieme, più che accorciare i suoi passi.

**La riga di stato**, l'ultima di ogni messaggio. Dice a colpo d'occhio se tocca a te, anche leggendo dal
telefono:

| Riga | Che cosa vuol dire | Che cosa fai |
|---|---|---|
| `✅ FINITO` | il lavoro chiesto è fatto e verificato | niente, o la richiesta successiva |
| `⏸️ ASPETTO TE: confermi il merge su main?` | Claude non può andare avanti senza di te, e dice che cosa serve | rispondi |
| `⛔ FERMO: Docker Desktop è spento` | qualcosa impedisce di continuare, e dice che cosa | togli l'ostacolo, o cambi strada |

## Correggere la rotta

Puoi interrompere Claude in qualsiasi momento (Esc) e scrivere una correzione. Conviene farlo
appena vedi che va nella direzione sbagliata, non alla fine.

- **"No, così no"** non basta: di' che cosa è sbagliato e che cosa vuoi invece. "Il filtro va lato
  server, non nello store" è una correzione che Claude può applicare.
- **Se la stessa correzione ti serve due volte**, non è un problema di questa sessione: è
  un'istruzione che manca. Va scritta dove serve (vedi [Le istruzioni](istruzioni.md#dove-va-una-regola-nuova)),
  così la terza volta non succede.
- **Se la modifica è andata troppo lontano**, è più rapido scartarla e ripartire con una richiesta
  migliore che correggerla un pezzo alla volta. Le modifiche sono nel working tree: le scarti con
  git, che usi tu.

## Tenere in buono stato la sessione

Claude lavora dentro un contesto di dimensione limitata: ogni file letto, ogni output di test, ogni
scambio lo riempie. Quando è pieno, la parte vecchia viene riassunta e i dettagli si perdono.

- **Una sessione, un compito.** Finita una modifica e committata, inizia una sessione nuova
  (`/clear`) per la successiva. Il contesto della modifica precedente non serve più e occupa
  spazio.
- **Le ricerche larghe vanno a Explore**: è il motivo per cui esiste
  (vedi [I subagenti](subagenti.md#explore)). Se chiedi "dove si usa X in tutto il progetto?",
  Claude dovrebbe delegarla da sé; puoi anche chiederlo esplicitamente.
- **Non incollare log interi**: incolla l'errore e le righe intorno. Se serve di più, Claude lo
  chiede o lo legge da sé.
- **Le cose da ricordare oltre la sessione** non stanno nella conversazione: stanno nei
  `CLAUDE.md`, nelle skill, nel codice. Ciò che dici a Claude oggi, domani non lo sa più.

## Seguire la sessione dal telefono

Un lavoro lungo (una verifica, un rilascio, una feature in più passi) non chiede di restare alla
scrivania. Con **Remote Control** la sessione che gira sul tuo computer si segue e si guida dall'app
Claude per iOS e Android o da [claude.ai/code](https://claude.ai/code); Claude continua a lavorare
in locale, con i tuoi file, i server MCP e i permessi del progetto.

- **Da una sessione già aperta**: `/remote-control`, o la forma breve `/rc`. Nel terminale compare
  l'indicatore `/rc active`; rilanciare il comando mostra l'indirizzo e un codice QR da inquadrare
  con il telefono, e permette di disconnettere. Nell'estensione di VS Code e nell'app Desktop si
  scrive lo stesso comando nella casella del prompt.
- **Dall'avvio**: `claude --remote-control` (o `--rc`) apre una sessione normale già collegata.
- **Le notifiche sul telefono**: con l'app installata e lo stesso account, in `/config` si attivano
  "Push when Claude decides" (quando un lavoro lungo finisce o serve una decisione) e "Push when
  actions required" (richieste di permesso e domande). Si può anche chiederla nel messaggio, per
  esempio "avvisami quando finiscono i test". Mentre stai scrivendo nel terminale le notifiche non
  arrivano.

Requisiti: un abbonamento Pro, Max, Ultra, Team o Enterprise (non una chiave API; in Team ed
Enterprise lo attiva prima un Owner) e l'accesso con `/login` tramite claude.ai. Il computer deve
restare acceso e `claude` aperto: il telefono è una finestra sulla sessione locale, non la esegue.
Dettagli e casi particolari nella
[documentazione di Remote Control](https://code.claude.com/docs/en/remote-control).

## Che cosa non chiedere

- **Di modificare i file generati o i segreti**: `api.generated.ts`, le migration committate,
  `appsettings.local.json`. Claude rifiuta e propone la strada giusta, e gli
  [hook](permessi-e-hook.md#gli-hook) lo impediscono comunque.
- **Di saltare la verifica "perché è una modifica piccola"**: le modifiche piccole sono quelle che
  rompono i test di architettura senza che nessuno se lo aspetti.
- **Di committare e pushare in automatico a fine lavoro**, come abitudine. Puoi chiederlo per una
  singola modifica, ma la revisione del diff prima del commit è il tuo controllo, e saltarlo
  toglie l'ultimo livello.

## Da qui

- **[Il ciclo di una modifica](ciclo-di-una-modifica.md)** — gli stessi passi visti da Claude
- **[Le skill e i comandi](skill.md)** — che cosa puoi invocare
- **[Permessi e hook](permessi-e-hook.md)** — che cosa Claude può fare senza chiederti
