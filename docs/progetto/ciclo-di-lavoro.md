# Come funziona il ciclo di lavoro

Questa pagina segue una modifica dall'inizio alla fine: dal momento in cui la si scrive nel template
a quando gira nei progetti generati, è descritta su questo sito ed è online sul server. È scritta per
chi non conosce il processo. Ogni passo ha una scheda con sette righe: che cos'è, che cosa
controlla, perché c'è, quando parte, chi lo avvia, che cosa succede se fallisce e quanto dura.

Dalla 9.3.1 le durate si misurano: Claude segna inizio e fine di ogni attività in un file per repository, in
`C:\repos\_tempi\` (vedi [Contribuire al template](contribuire.md#i-tempi)).

I dettagli dei singoli passi stanno in altre pagine, citate di volta in volta. Qui c'è il filo che li
lega.

## Chi c'è nel giro

| Repository | Che cos'è | Che cosa riceve dal giro |
|---|---|---|
| `app-boilerplate` | il **template**: Copier genera i progetti dalla sua cartella `template/` | le modifiche, la verifica, i rilasci con il tag `vX.Y.Z` |
| `app-demo` | il progetto di riferimento, allineato al template, con in più un dominio dimostrativo (Noleggi) | ogni tag, per primo, con `/aggiorna-dal-template` |
| Del Voltone | un progetto in produzione generato dal template | i tag, con lo stesso `/aggiorna-dal-template` |
| `app-boilerplate-site` | questo sito | le pagine toccate dal rilascio e il numero di versione nel piè di pagina |

E chi lavora:

- **Chi mantiene il template** decide che cosa fare, avvia le skill che pubblicano
  (`/rilascio-template`, `/aggiorna-dal-template`) e dà le conferme. Git resta suo: commit, push,
  branch e tag solo quando li chiede.
- **Claude** (Claude Code) scrive le modifiche, lancia verifiche e revisioni, fa la prova nel
  browser, prepara CHANGELOG e messaggi di commit.
- **GitHub** fa girare le Action: la verifica del template, la build del sito, il deploy dei
  progetti.

Nessun passaggio fra repository è automatico: un tag del template arriva in un progetto solo
quando qualcuno lancia l'update in quel progetto.

## Il quadro

<svg viewBox="0 0 760 650" role="img" aria-label="Schema del ciclo di lavoro. Nel template: modifica, hook e pnpm verify sulla combinazione toccata, code-review, security-review e push per lotto, Action verify leggera; se è rossa si torna alla modifica; a lotto pronto /rilascio-template, che lancia la Action completa e crea il tag. Il tag va con /aggiorna-dal-template in app-demo e in Del Voltone. Dopo app-demo il confronto con il template, poi l'aggiornamento del sito. I progetti vanno sul server con il loro tag e il deploy." style="width:100%;height:auto;max-width:760px;font-family:var(--font);font-size:13px">
  <defs>
    <marker id="freccia-ciclo" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--text-soft)"/>
    </marker>
  </defs>
  <g stroke="var(--border-strong)" stroke-dasharray="4 4">
    <path d="M258,10 L258,640"/>
    <path d="M513,10 L513,640"/>
  </g>
  <g fill="var(--text-soft)" text-anchor="middle" font-weight="600">
    <text x="140" y="28">Template</text>
    <text x="385" y="28">Progetti generati</text>
    <text x="640" y="28">Sito e server</text>
  </g>
  <g stroke="var(--border-strong)" fill="var(--bg-soft)">
    <rect x="40" y="50" width="200" height="46" rx="8"/>
    <rect x="40" y="120" width="200" height="46" rx="8"/>
    <rect x="40" y="190" width="200" height="46" rx="8"/>
    <rect x="40" y="260" width="200" height="46" rx="8"/>
    <rect x="40" y="330" width="200" height="46" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <rect x="40" y="470" width="200" height="46" rx="8"/>
    <rect x="275" y="400" width="220" height="46" rx="8"/>
    <rect x="275" y="540" width="220" height="46" rx="8"/>
    <rect x="530" y="470" width="220" height="46" rx="8"/>
    <rect x="530" y="580" width="220" height="46" rx="8"/>
  </g>
  <g fill="var(--text)" text-anchor="middle">
    <text x="140" y="70" font-weight="600">1 · Modifica</text>
    <text x="140" y="87" fill="var(--text-soft)">nel template o in app-demo</text>
    <text x="140" y="140" font-weight="600">2-3 · Hook e pnpm verify</text>
    <text x="140" y="157" fill="var(--text-soft)">la combinazione toccata</text>
    <text x="140" y="210" font-weight="600">4 · Le due revisioni</text>
    <text x="140" y="227" fill="var(--text-soft)">per lotto, poi push su main</text>
    <text x="140" y="280" font-weight="600">5 · Action verify</text>
    <text x="140" y="297" fill="var(--text-soft)">leggera, circa 5 min</text>
    <text x="140" y="350" font-weight="600">6-7 · /rilascio-template</text>
    <text x="140" y="367" fill="var(--text-soft)">Action completa, tag</text>
    <text x="140" y="490" font-weight="600">9 · Confronto</text>
    <text x="140" y="507" fill="var(--text-soft)">confronta-app-demo.mjs</text>
    <text x="385" y="420" font-weight="600">8 · app-demo</text>
    <text x="385" y="437" fill="var(--text-soft)">/aggiorna-dal-template</text>
    <text x="385" y="560" font-weight="600">8 · Del Voltone</text>
    <text x="385" y="577" fill="var(--text-soft)">/aggiorna-dal-template</text>
    <text x="640" y="490" font-weight="600">11 · Deploy sul server</text>
    <text x="640" y="507" fill="var(--text-soft)">tag del progetto, backup</text>
    <text x="640" y="600" font-weight="600">10 · Sito</text>
    <text x="640" y="617" fill="var(--text-soft)">pagine e templateVersion</text>
  </g>
  <g stroke="var(--text-soft)" stroke-width="1.5" fill="none" marker-end="url(#freccia-ciclo)">
    <path d="M140,96 L140,118"/>
    <path d="M140,166 L140,188"/>
    <path d="M140,236 L140,258"/>
    <path d="M140,306 L140,328"/>
    <path d="M240,360 L330,398"/>
    <path d="M240,370 L300,538"/>
    <path d="M300,446 L200,468"/>
    <path d="M140,516 L140,603 L528,603"/>
    <path d="M495,423 L580,468"/>
    <path d="M495,563 L640,563 L640,518"/>
  </g>
  <g stroke="var(--text-soft)" stroke-width="1.5" fill="none" stroke-dasharray="5 4" marker-end="url(#freccia-ciclo)">
    <path d="M40,283 L24,283 L24,73 L38,73"/>
  </g>
  <g fill="var(--text-faint)" font-size="11.5" text-anchor="middle">
    <text x="16" y="180" transform="rotate(-90 16 180)">rosso: si torna a 1</text>
    <text x="196" y="322">lotto pronto</text>
    <text x="318" y="372">tag vX.Y.Z</text>
    <text x="232" y="440">dopo l'update</text>
    <text x="568" y="436">tag v* del progetto</text>
  </g>
</svg>

In parole:

1. Una modifica si scrive nel template, o prima in `app-demo` se si vede.
2. Gli hook di Claude Code la proteggono e la formattano mentre la si scrive.
3. `pnpm verify` la prova su un progetto generato, nella sola combinazione che la modifica tocca.
4. Quando il lotto è chiuso, `/code-review high` sui commit non ancora rivisti e `/security-review`, poi il
   push su `main`.
5. Il push fa partire la Action `verify` leggera su GitHub. Rossa, si torna al passo 1.
6. Le correzioni si accumulano sotto *Non rilasciato* nel CHANGELOG. Quando il lotto è pronto per
   uscire, `/rilascio-template` rivede solo ciò che non è ancora stato rivisto e lancia la Action
   completa.
7. Poi la stessa skill sceglie la versione, scrive il CHANGELOG e pubblica il tag.
8. Il tag arriva nei progetti con `/aggiorna-dal-template`: prima `app-demo`, poi gli altri.
9. Dopo `app-demo`, il confronto con il template dice se qualcosa si è perso per strada.
10. Il sito descrive ciò che è stato rilasciato.
11. Ogni progetto va online con un tag suo, che fa partire il deploy sul server.

I passi da 1 a 3 si ripetono per ogni modifica, il 4 e il 5 una volta per lotto, dal 6 all'11 una
volta per rilascio.

## Tre ritmi: per modifica, per lotto, per rilascio

Dalla versione dopo la 9.3.1 la verifica non si ripete uguale a ogni passo. Il 13 dicembre 2026 la
quota gratuita di GitHub Actions è finita a metà mese, e il deploy di un progetto in produzione non
è partito; lo stesso giorno, in Del Voltone, `pnpm verify` completo è partito 18 volte, circa un
quarto del tempo di lavoro. Da allora ogni controllo ha il suo ritmo:

| Ritmo | In locale | Su GitHub |
|---|---|---|
| **Per modifica** | `pnpm verify` sulla sola combinazione toccata, o la parte toccata (`--frontend`, `--backend`); commit in locale | niente |
| **Per lotto** | prova nel browser; `/code-review high` e `/security-review` sui commit nuovi, poi un push | Action `verify` **leggera**, che parte da sola; non si aspetta |
| **Per rilascio** | solo ciò che la Action non prova: Windows, script, hook, percorsi | Action `verify` **completa**, lanciata da `/rilascio-template`; il deploy solo se è cambiato |

Un **lotto** è un gruppo di modifiche che si rilascerebbe insieme: una funzione, una correzione con
il suo test. È chiuso quando alla domanda "lo rilascerei così?" la risposta è sì.

Nei progetti generati vale lo stesso principio: `pnpm verify --frontend` per una modifica solo di
frontend o di testi, `--backend` solo di backend, completo una volta per lotto, prima del merge o del
tag; niente verifica dopo un merge senza conflitti di un branch già verde.

### La quota di GitHub Actions

L'account GitHub è gratuito e resta senza limite di spesa: 2.000 minuti al mese per **tutti** i
repository insieme (template, sito, deploy dei progetti), circa 65 al giorno. GitHub conta la somma
dei minuti di tutti i job, non la durata a orologio: con nove job in parallelo, una verifica di 5
minuti ne costava circa 45. Oggi la Action leggera ne costa circa 6, la completa circa 20, circa 40
se prova anche il deploy. Se a metà mese i minuti consumati superano i 1.000, si spende quota solo
per la Action completa al rilascio, e più lotti si spingono in un push solo: il deploy di un progetto
in produzione non deve restare senza quota.

## Il database: solo SQL Server

Dal 16 dicembre 2026 si sviluppa, si verifica e si generano migration **solo per SQL Server**.
PostgreSQL non è stato tolto: è **dormiente**. Ogni progetto generato contiene ancora
`PostgresAppDbContext`, le migration Postgres (ferme alla 9.3.1), Npgsql e i file Docker e di deploy
per PostgreSQL, ma non si mantengono più a ogni modifica, e Copier non offre più la scelta: un
progetto nuovo su PostgreSQL nascerebbe senza le migration delle versioni successive.

Perché la porta resti aperta, il codice resta **portabile**: niente SQL scritto a mano, niente
funzioni o tipi di colonna specifici di SQL Server, sempre dal modello di EF Core. Un caso che li
richiede si decide prima con chi mantiene il template. Riattivare PostgreSQL ha una procedura
scritta nel template, `docs/riattivare-postgresql.md`: una migration iniziale nuova dal modello di
oggi, le combinazioni PostgreSQL di nuovo nella Action e nelle regole, le prove.

## I passi, uno per uno

### 1. Dove si fa una modifica

- **Che cos'è.** La scelta del posto in cui scrivere e provare la modifica. Il lavoro parte dalla
  voce con priorità più alta di `docs/backlog.md`, nel template.
- **Che cosa controlla.** Una sola domanda: *la modifica si vede?* Una skill, uno script, un test o
  una correzione del backend senza effetti sull'interfaccia si scrivono direttamente nel template.
  Una pagina, un componente o un comportamento dell'app si provano prima in `app-demo`, su un
  branch; poi si portano nel template e il branch si butta.
- **Perché.** Il template non si avvia: contiene variabili di Copier (`[[ project_slug ]]`), quindi
  per vedere una pagina serve un progetto vero. Il branch di `app-demo` si butta perché la modifica
  deve tornare in `app-demo` dal rilascio, come in qualsiasi altro progetto: così l'update prova il
  tag vero.
- **Quando parte.** All'inizio di ogni lavoro.
- **Chi lo avvia.** Chi mantiene il template sceglie la voce, o chiede a Claude di ripartire dal
  backlog.
- **Se fallisce.** Una voce bloccata si salta e si prende la successiva; una voce messa da parte va
  in `docs/backlog-hold.md`.
- **Quanto dura.** Dipende dalla modifica. Il passaggio da `app-demo` al template, con un merge a
  tre vie per file, aggiunge da qualche minuto a mezz'ora.

Come si porta una modifica da `app-demo` al template:
[Contribuire al template](contribuire.md#portare-una-modifica-da-app-demo-al-template).

Una regola vale qui e in tutti i passi seguenti: **ogni bug trovato diventa un test che lo blocca**.
Prima si scrive il test che fallisce per quel bug, poi la correzione, e il test resta.

### 2. Gli hook di Claude Code

- **Che cos'è.** Due script che Claude Code lancia da solo a ogni modifica di file, configurati in
  `.claude/settings.json` dei progetti generati. Prima di una modifica, `protect-files.mjs`; dopo,
  `format.mjs`.
- **Che cosa controlla.** `protect-files.mjs` blocca le scritture su `api.generated.ts`, sulle
  migration già committate e sui file di segreti, anche quando passano da un comando della shell.
  `format.mjs` formatta il file (Prettier ed ESLint `--fix` su `.ts` e `.vue`, `dotnet format` su
  `.cs`) e rimanda a Claude gli errori di ESLint che non sa correggere.
- **Perché.** Sono regole che non dipendono dal giudizio di nessuno: farle rispettare a un programma
  costa meno che ricordarle.
- **Quando parte.** A ogni `Edit`, `Write` o comando della shell di Claude, in un progetto generato
  (`app-demo`, Del Voltone, i progetti di prova). La radice del template non ha hook.
- **Chi lo avvia.** Claude Code, da solo.
- **Se fallisce.** La modifica bloccata non avviene, e il messaggio dice che cosa fare invece. Un
  errore di ESLint va corretto subito.
- **Quanto dura.** Pochi secondi per file; il limite è di 10 secondi per il blocco e 60 per la
  formattazione.

Non sono hook di git: un commit fatto a mano non passa da qui. Dettagli in
[Permessi e hook](../claude/permessi-e-hook.md).

### 3. `pnpm verify` sulla combinazione toccata

- **Che cos'è.** Il comando che dice se un progetto è sano: build, test e coverage del backend,
  controllo delle migration e di `api.generated.ts`, controllo delle vulnerabilità, typecheck, lint,
  formato e test del frontend, chiavi delle traduzioni. Stampa un esito per passo.
- **Che cosa controlla.** Nel template lo si lancia su un progetto **generato** con Copier dal commit
  corrente, nella combinazione che la modifica tocca: di solito SQL Server senza lavori, con i lavori
  programmati o Grafana se la modifica li riguarda. Le combinazioni sono quattro, tutte su SQL Server
  (con e senza lavori, con e senza Grafana): tutte e quattro le prova la Action completa al rilascio.
- **Perché.** Il template non compila: un errore si vede solo nel progetto generato. Un file copiato a
  mano in un progetto di prova non basta, perché salta Copier: un `[[ ]]` letterale in un test diventa
  un'espressione di Copier e rompe il progetto, e la copia a mano non se ne accorge.
- **Quando parte.** Durante una modifica, sulla combinazione che serve. Le quattro in locale solo come
  ripiego, quando la Action completa non c'è (quota finita, GitHub non raggiungibile), o per ciò che
  la Action non prova: Windows, script, hook, percorsi. Nei progetti generati, la parte toccata dopo
  ogni modifica e il completo una volta per lotto. All'avvio, su Windows, `pnpm verify` ferma i
  processi di test rimasti da una verifica interrotta, che tenevano bloccate le DLL: solo quelli con
  la cartella del progetto nella riga di comando.
- **Chi lo avvia.** Claude.
- **Se fallisce.** Si legge il passo rosso (sono stampate solo le righe d'errore), si corregge nel
  template, si rigenera e si riverifica. Al massimo tre giri sullo stesso problema, poi ci si ferma e
  si propone un'altra strada.
- **Quanto dura.** Da 1½ a 3 minuti per combinazione su un progetto appena generato, più circa un
  minuto per generarlo. Le combinazioni non si lanciano mai insieme: un worker di Vitest può morire
  per memoria. In un progetto con molti test di integrazione dura di più:
  in Del Voltone i soli test del backend arrivano a circa 13 minuti.

### 4. `/code-review`, `/security-review` e push, per lotto

- **Che cos'è.** Le due revisioni di Claude Code, lanciate come skill.
- **Che cosa controlla.**
  - `/code-review high` cerca bug nei soli commit **non ancora rivisti**. Quali sono lo dice
    `node scripts/da-rivedere.mjs`, che tiene il segno in un riferimento git locale, mai pubblicato; se il
    segno manca si riparte dall'ultima versione. Sempre livello `high`, mai `ultra`, che gira nel cloud
    ed è a pagamento.
  - `/security-review` guarda i commit non ancora su `origin/main` e cerca vulnerabilità concrete
    (iniezioni, accessi senza permesso, segreti nel codice, dati esposti).
- **Perché.** Dopo il push `/security-review` quei commit non li vede più. E un bug trovato qui si corregge
  subito, invece di far ripartire la revisione di tutto il lotto al rilascio: la 9.2.0 era passata da
  sette revisioni in circa 33 ore.
- **Quando parte.** Prima del push di un lotto su `main` del template. Durante il lavoro si fa commit in
  locale a ogni modifica e non si spinge.
- **Chi lo avvia.** Claude.
- **Se fallisce.** Un bug importante si corregge con il suo test e si rivede solo la correzione, al massimo
  tre giri. Una vulnerabilità ferma il push e la decisione passa a chi mantiene il template.
- **Quanto dura.** Pochi minuti.

### 5. Le GitHub Action

Tre workflow, in tre posti diversi.

**`verify.yml`, nel template.**

- **Che cos'è.** La verifica del template su GitHub, in due livelli.
- **Che cosa controlla.**
  - In tutti e due, un job controlla le migration già rilasciate (nessuna cambiata dopo un tag), i
    delimitatori di Copier (`controlla-delimitatori.mjs`) e gli script dei tempi e dei processi di
    test.
  - **Leggero**: un solo job genera il progetto SQL Server senza lavori e lancia `pnpm verify`.
  - **Completo**: quattro job, uno per combinazione. Il deploy (due job che costruiscono le immagini
    e lanciano `deploy.sh` due volte sullo stesso tag) solo se dall'ultimo tag sono cambiati i suoi
    file: lo decide un job iniziale, `filtro del deploy`.
- **Perché.** Fa su Linux ciò che Windows nasconde: maiuscole nei percorsi, fuso orario, fine riga. Il
  leggero tiene d'occhio ogni lotto per pochi minuti di quota; il completo prova tutto una volta, sul
  commit che si rilascia.
- **Quando parte.** Il leggero a ogni push e pull request su `main`, anche di Renovate, tranne quando
  cambiano solo `docs/**`, `CHANGELOG.md`, `CLAUDE.md` o `renovate.json`, che non entrano nei progetti.
  Il completo solo a mano: `gh workflow run verify.yml -f livello=completo`. Un push nuovo annulla la
  run leggera ancora in corso, ma non una completa.
- **Chi lo avvia.** Il leggero, il push; il completo, `/rilascio-template`, dopo averlo detto con i
  minuti di quota stimati.
- **Se fallisce.** Un job rosso è un rosso anche se in locale passa: non si rilascia. Si rigenera in
  locale la stessa combinazione e si corregge; il lotto dopo porta la correzione.
- **Quanto dura.** Circa 5 minuti a orologio, il leggero come il completo, perché i job girano in
  parallelo; la quota è un'altra cosa (vedi [La quota di GitHub Actions](#la-quota-di-github-actions)).

Dettagli in [Contribuire al template](contribuire.md#la-action).

**`deploy.yml`, nei progetti generati** con `include_deploy`. Lo descrive il passo 11.

**`build.yml`, nel sito.** Lo descrive il passo 10.

### 6. Le revisioni al rilascio

- **Che cos'è.** Il controllo, dentro `/rilascio-template`, che non resti niente da rivedere.
- **Che cosa controlla.**
  - `/code-review high` solo sui commit che nessuna revisione ha ancora visto: di solito nessuno. I lotti
    già rivisti non si rileggono.
  - `/security-review` guarda solo il commit del rilascio, l'unico non ancora pubblicato: gli altri li
    ha già visti prima del loro push (passo 4).
- **Perché.** Un commit spinto senza revisione non deve uscire in una versione.
- **Quando parte.** `/code-review` all'inizio, prima della Action completa, così una correzione non la fa
  ripetere; `/security-review` dopo il commit e il tag locale.
- **Chi lo avvia.** Claude, dentro la skill.
- **Se fallisce.** Un bug **importante** si corregge come al passo 4, prima di andare avanti. Una
  vulnerabilità ferma il rilascio: il tag resta locale. Ciò che è minore o c'era già diventa una voce
  del backlog e non ferma niente.
- **Quanto dura.** Pochi minuti, quando i lotti sono già stati rivisti.

### 7. `/rilascio-template`

La skill che trasforma un lotto in una versione. Ha due parti.

**La verifica.**

- **Che cos'è.** La prova finale del lotto, su progetti generati.
- **Che cosa controlla.**
  1. L'esito della Action **completa**: se c'è, verde, per lo stesso commit (o dopo cambiati solo file
     che la Action salta), non si ripete in locale; se non c'è, la skill la lancia e ne aspetta
     l'esito. I job del deploy saltati dal filtro vanno bene.
  2. Solo come ripiego (quota finita, GitHub non raggiungibile), genera in `C:\tmp` le quattro
     combinazioni con Copier e lancia `pnpm verify` su ciascuna, una alla volta.
  3. Introduce apposta un errore in ciò che il lotto ha cambiato e controlla che il test giusto diventi
     rosso, poi lo toglie e controlla che torni verde. Un controllo che non sa diventare rosso non
     controlla niente.
  4. Se il lotto ha cambiato un pacchetto, alcuni controlli di compatibilità.
  5. Se `docs/backlog.md` ha righe in "Da provare nel browser a fine lotto", la **prova nel
     browser**: Claude avvia backend e frontend di un progetto di prova e prova l'app con Chrome,
     raggiungendo le pagine solo cliccando.
  6. Cancella il database di prova e sposta i progetti di prova in `C:\tmp\_cestino`: spostarli è
     istantaneo, cancellarli è arrivato a durare 17 minuti.
- **Perché.** È l'ultimo momento in cui un errore costa poco: dopo il tag lo ricevono tutti i
  progetti.
- **Quando parte.** Quando il lotto è pronto. Si rilascia subito solo per una vulnerabilità o un bug
  grave.
- **Chi lo avvia.** Solo chi mantiene il template: Claude dice quando il lotto è pronto, ma la skill
  non la lancia da sé.
- **Se fallisce.** Un rosso si corregge con il suo test, e la verifica riparte.
- **Quanto dura.** Da pochi minuti, con la Action valida, a circa 15 minuti con le quattro
  combinazioni in locale; la prova nel browser aggiunge da 5 a 30 minuti, secondo quante righe ha la lista.

**Il rilascio.**

- **Che cos'è.** Numero di versione, CHANGELOG, tag e push.
- **Che cosa controlla.**
  - Il **numero**: `major` quando un progetto deve intervenire a mano per aggiornarsi, `minor` per
    funzioni nuove compatibili, `patch` per correzioni.
  - Il **CHANGELOG**: la voce sotto *Non rilasciato* passa sotto `## [x.y.z] - data`, con che cosa fa
    chi aggiorna e come si torna indietro; si rilegge riga per riga contro il diff dall'ultimo tag.
    In `docs/backlog-done.md` "prossima versione" diventa `vx.y.z`.
  - Il **commit** `chore: rilascia la versione x.y.z` e il **tag** `vx.y.z`, prima solo in locale;
    poi le revisioni del passo 6.
  - La **conferma** di chi mantiene il template, una sola, che copre il push del template e quello
    del sito.
  - Il **push**, `git push --atomic origin main vx.y.z`: commit e tag insieme o nessuno dei due,
    perché `copier update` lavora sui tag.
- **Perché.** Il tag è ciò che i progetti ricevono: deve esistere solo per un commit verificato e
  rivisto.
- **Quando parte.** Subito dopo la verifica.
- **Chi lo avvia.** La skill, con la conferma di chi mantiene il template prima del push.
- **Se fallisce.** Un problema delle revisioni ferma tutto prima del push: il tag resta locale. Un
  push rifiutato non pubblica niente, grazie ad `--atomic`.
- **Quanto dura.** Da 10 a 30 minuti, CHANGELOG compreso, se le revisioni non trovano niente di
  importante.

### 8. `/aggiorna-dal-template` nei progetti

- **Che cos'è.** La skill che porta un progetto generato al tag nuovo con `copier update`. È la
  stessa in `app-demo` e in Del Voltone.
- **Che cosa controlla.**
  1. Il punto di partenza: working tree pulito, versione attuale (`.copier-answers.yml`), ultimo tag.
  2. Il CHANGELOG fra le due versioni, e le domande nuove di Copier, chieste una per una.
  3. Un branch `chore/template-update-<versione>`, poi `copier update`.
  4. I conflitti, risolti con regole precise per `pnpm-lock.yaml`, `api.generated.ts` e le migration.
  5. I comandi di installazione, poi `pnpm verify` completo, backend e frontend, una volta sola dopo i
     conflitti; dopo una correzione solo la parte toccata.
  6. `/code-review high` solo sui file risolti o corretti a mano (il resto è già stato rivisto nel template),
     e `/security-review` su tutto l'update.
  7. Merge su `main` e push, dopo la conferma.
- **Perché.** Copier applica al progetto solo il delta fra le due versioni del template, lasciando il
  codice del progetto. Ma un conflitto o un passo a mano vanno visti e verificati, non accettati alla
  cieca.
- **Quando parte.** Dopo il push del tag. Prima `app-demo`, che fa da prova per gli altri progetti.
  Un progetto in produzione come Del Voltone si aggiorna alle versioni minor o per una correzione di
  sicurezza, non a ogni patch: lì ogni update costa circa 2 ore.
- **Chi lo avvia.** Chi mantiene il template, nel progetto: la skill non si lancia da sola, e nessuno
  avvisa che è uscito un tag.
- **Se fallisce.** Un `pnpm verify` rosso si corregge nel progetto (se la causa è nel progetto) o
  nel template (se è del template, con un rilascio nuovo). Un problema importante delle revisioni
  ferma il merge.
- **Quanto dura.** Circa 30 minuti in `app-demo`. In Del Voltone circa 2 ore l'ultima volta: i soli
  test del backend durano circa 13 minuti, perché avviano l'app a ogni test.

Un file del template modificato a mano in un progetto dà un conflitto al primo update che tocca quel
file. La correzione giusta va nel template: il limite di tempo dei test del backend, per esempio, stava
in `scripts/verify.mjs` e ora ogni progetto lo scrive in `scripts/verify.config.json`, che gli update non
toccano.

### 9. Il confronto con `app-demo`

- **Che cos'è.** `node scripts/confronta-app-demo.mjs`, nella radice del template.
- **Che cosa controlla.** Rigenera il progetto con le risposte di `app-demo` alla versione appena
  installata, lo confronta con `app-demo` e mostra solo le differenze che non stanno nell'elenco
  `docs/differenze-app-demo.yml`.
- **Perché.** `app-demo` deve restare uguale al template, tranne il dominio dimostrativo. Una
  correzione fatta solo da una parte ricomparirebbe al giro dopo.
- **Quando parte.** Dopo l'update di `app-demo`.
- **Chi lo avvia.** Claude, nel template.
- **Se fallisce.** Una differenza nuova si corregge: si riporta la correzione dalla parte che manca,
  o si aggiunge all'elenco con il motivo se è voluta. Un diff già in elenco ma cambiato si rilegge e
  si approva con `--approva <file>`. Finché non dice `Nessuna differenza inattesa.` il sito aspetta.
- **Quanto dura.** Uno o due minuti.

### 10. L'aggiornamento del sito

- **Che cos'è.** Le pagine di questo sito (`app-boilerplate-site`), scritte in Markdown e
  trasformate in HTML da `npm run build`.
- **Che cosa controlla.** Le pagine toccate dal rilascio, secondo la mappa "cambia… → pagina" di
  [Contribuire al template](contribuire.md#aggiornare-questo-sito); il numero di versione nel piè di
  pagina (`SITE.templateVersion` in `build.mjs`), a ogni rilascio anche se nessuna pagina cambia; i
  nomi spariti (una skill rinominata, un pacchetto tolto), con una ricerca nei `docs/`. Poi la Action
  `build.yml` rigenera gli HTML e fallisce se non coincidono con quelli committati.
- **Perché.** Il sito descrive il template rilasciato: se resta indietro, chi lo legge segue regole
  che non valgono più.
- **Quando parte.** Dopo il confronto con `app-demo`.
- **Chi lo avvia.** Claude; il push è coperto dalla conferma data al rilascio.
- **Se fallisce.** Con `build.yml` rossa si lancia `npm run build` e si committano gli HTML
  rigenerati.
- **Quanto dura.** Da 10 minuti a un'ora, secondo quante pagine tocca il rilascio; la Action, meno
  di un minuto.

### 11. Il deploy sul server

- **Che cos'è.** Il workflow `deploy.yml` dei progetti generati con `include_deploy`: costruisce le
  immagini su GitHub e le avvia sul server del progetto con `deploy/deploy.sh <tag>`.
- **Che cosa controlla.**
  - Il tag: deve stare su un commit di `main`.
  - Il **backup** del database, prima di toccare qualcosa. Al primo rilascio non c'è: il database non
    esiste ancora.
  - Il **database**: al primo avvio il backend lo crea, con le migration e il seed; ai rilasci
    successivi applica le migration nuove. Il rilascio è riuscito solo quando il backend risponde
    sano, cioè dopo migration e seed.
  - La pulizia delle immagini vecchie, tenendo gli ultimi tre tag.
- **Perché.** Il rilascio di un progetto non deve dipendere da un computer o da una persona: un tag,
  e il server si aggiorna da solo.
- **Quando parte.** Quando si spinge un tag `v*` **del progetto**, non del template. L'update dal
  template non lo fa partire.
- **Chi lo avvia.** Chi mantiene il progetto, con il push del tag.
- **Se fallisce.** Il job è rosso e i container vecchi restano accesi: il sito resta alla versione
  di prima. Se il rilascio è partito ma la versione nuova ha un problema, si torna indietro a mano:
  se c'era una migration, prima si ricrea il database dal backup fatto subito prima del rilascio (il
  nome è nella riga `Backup:` del log), poi `deploy.sh <tag precedente>`. I dati scritti dopo il
  backup si perdono.
- **Quanto dura.** Da 2 a 6 minuti in `app-demo`, da 7 a 9 in Del Voltone.

Non lancia `pnpm verify` né i test: la verifica del progetto è quella del passo 8, fatta prima.
Dettagli in [Deploy sul tuo server](../deploy/server.md).

## Che cosa blocca un rilascio

**Blocca**, finché non è corretto:

- un job rosso della Action `verify`, o un `pnpm verify` rosso in locale;
- un errore introdotto apposta che nessun controllo vede;
- una vulnerabilità trovata da `/security-review`.
- un bug importante trovato da `/code-review`, cioè introdotto dal lotto: una funzione che c'era e
  si rompe, o dati che si perdono;
- un problema trovato nella prova nel browser che rientra in uno dei casi sopra.

**Non blocca**, e diventa una voce del backlog con la versione in cui si farà:

- un problema minore, anche se trovato da una revisione;
- un problema che c'era già prima del lotto;
- un miglioramento emerso per strada.

Sulla stessa correzione si fanno al massimo tre giri. Se al terzo il problema resta, ci si ferma: si
dice che cosa si è provato e perché non ha funzionato, e decide chi mantiene il template.

## Un esempio dall'inizio alla fine: la 9.3.0

La 9.3.0 ha reso l'infinite scrolling il default delle liste e ha messo il totale in un chip accanto
al titolo. Ecco come è passata dal giro, con i tempi misurati il 12 dicembre 2026: prima dei tre
ritmi, con le sei combinazioni dei due provider in locale e la Action completa a ogni push. Oggi i
passi 2 e 3 sarebbero una sola combinazione in locale, un push per lotto e la Action completa
lanciata al rilascio.

1. **Modifica.** Liste e totale si vedono, quindi si sono provati su un progetto di prova; ogni bug
   trovato (tre letture al cambio delle righe per pagina, la prima pagina letta più volte) ha avuto
   prima il suo test.
2. **Push e Action.** Il push di un commit con un test che conteneva `[[3]]` ha reso rossi tutti e sei
   i job `pnpm verify`: Copier leggeva `[[3]]` come una sua espressione. In locale era verde, perché
   il file era stato copiato a mano nel progetto di prova invece di generarlo. Correzione di una riga,
   `controlla-delimitatori.mjs`, `/security-review`, push: Action di nuovo verde in **10 minuti**.
   L'abitudine di generare sempre i progetti di prova con Copier è diventata una voce del backlog.
3. **Verifica.** Sei progetti generati in **6 minuti**; `pnpm verify` su tutti e sei, uno alla volta,
   in **9 minuti** (da 1 minuto e 26 secondi a 1 minuto e 48 secondi l'uno). Errore introdotto
   apposta (tolta la correzione delle righe per pagina): il test è diventato rosso con "chiamata 3
   volte", poi di nuovo verde, in **mezzo minuto**.
4. **Revisione.** `/code-review high` sulle modifiche del lotto: sei punti, nessuno importante. Sono
   diventati due voci del backlog, per la 9.4.0 e la 9.5.0.
5. **Prova nel browser.** A pagine: "indietro" dal dettaglio torna a pagina 2, sul telefono il chip
   sta accanto al titolo e il paginatore dice "2 / 3", il logout porta alla home. A infinite: il chip,
   "Fine dei risultati" in fondo, il telefono. **3 minuti**.
6. **Rilascio.** Voce del CHANGELOG, commit, tag, controllo dei delimitatori, `/security-review` sul
   commit di rilascio, `git push --atomic origin main v9.3.0`: **2 minuti**, CHANGELOG già scritto. La
   Action non è ripartita: il commit di rilascio tocca solo CHANGELOG e backlog, e vale l'esito verde
   del commit prima.
7. **Pulizia.** Server di prova fermati, database e cartelle di prova cancellati. Dalla 9.3.1 le cartelle
   si spostano nel cestino.
8. **Dopo il tag.** L'update di `app-demo`, il confronto, il sito con `templateVersion` a 9.3.0, gli
   altri progetti quando lo decide chi li mantiene, e per ciascuno il suo tag e il suo deploy.

## Quanto dura un giro

| Passo | Durata tipica |
|---|---|
| Hook di Claude Code | pochi secondi per file |
| `pnpm verify`, una combinazione | da 1½ a 3 minuti; molto di più in un progetto con molti test di integrazione |
| Action `verify` | circa 5 minuti a orologio; di quota circa 6 minuti la leggera, 20 la completa, 40 con il deploy |
| `/security-review` | pochi minuti |
| `/rilascio-template`, verifica | da pochi minuti a circa 15, più la prova nel browser |
| `/code-review high` | qualche minuto per lotto |
| `/rilascio-template`, rilascio | da 10 a 30 minuti |
| `/aggiorna-dal-template` | circa 30 minuti in `app-demo`, fino a 2 ore in un progetto grande |
| Confronto con `app-demo` | uno o due minuti |
| Sito | da 10 minuti a un'ora; la Action meno di un minuto |
| Deploy di un progetto | da 2 a 9 minuti |

Il tempo che conta di più non è nella tabella: i passi dal 6 all'11 sono in serie e partono solo
quando qualcuno li avvia.

## Da qui

- [Contribuire al template](contribuire.md) — dove si lavora, come si porta una modifica da
  `app-demo`, la Action, il rilascio a lotti, la prova nel browser, le dipendenze
- [Generare e aggiornare](generazione.md) — `copier copy` e `copier update` dal lato del progetto
- [Il ciclo di una modifica](../claude/ciclo-di-una-modifica.md) — i passi di Claude dentro un
  progetto generato
- [Deploy sul tuo server](../deploy/server.md) — il deploy, i backup e il ritorno a un tag precedente
