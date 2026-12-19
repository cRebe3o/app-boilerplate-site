# Generare e aggiornare un progetto

Un progetto non si clona dal template: si **genera**. Lo strumento è
[Copier](https://copier.readthedocs.io), che rende il template ripetibile in due modi — crea un
progetto nuovo rispondendo a delle domande, e sa **riportare nei progetti già generati** le
migliorie fatte al template dopo.

> Il repository `app-boilerplate` contiene le due guide operative complete, con i comandi
> PowerShell passo per passo: `docs/01-new-project.md` e `docs/02-update-project.md`. Questa pagina
> ne è il riassunto ragionato.

## Prerequisiti

| Strumento | Versione | Note |
|---|---|---|
| **.NET SDK** | 10 | `dotnet --version`. Il tool `dotnet-ef` non va installato globalmente: è un tool locale del progetto, ripristinato da `dotnet tool restore` (il manifest è nella cartella del progetto Api) |
| **Node.js** | 26 LTS (minimo 22.22.2, o 24.15.0 sulla 24) | Il minimo lo fissano Vitest 5, vue-i18n 11 e `nopt` (da `@vue/test-utils`). Node 20 non è più supportato |
| **pnpm** | 12 | Il `packageManager` del progetto è `pnpm@12.18.0`. Si installa in qualsiasi modo, per esempio `npm install -g pnpm`; un pnpm 10 o 11 già installato va bene lo stesso, perché passa da solo alla 12. Node 26 non contiene più Corepack: chi lo preferisce lo installa con `npm install -g corepack`, poi `corepack enable`. Un pnpm 9 avvisa ma resta alla 9: va aggiornato o tolto |
| **Python + Copier** | Python 3.10+, Copier 9 | Solo per generare e aggiornare; conviene un ambiente virtuale dedicato (sotto) |
| **Git** | qualsiasi recente | Copier lavora sui tag del template e `git init` fa parte dei task post-generazione |
| **Database** | SQL Server | In locale: LocalDB (arriva con Visual Studio) o un container Docker (`include_docker=true` genera il `docker-compose.yml`) |
| **Docker Desktop** | facoltativo | Solo per il database in container |

Le versioni esatte dei pacchetti .NET e npm sono pinnate nei `.csproj` e nei `package.json` del
template: non serve sceglierle.

## Le variabili del template

Alla generazione Copier fa dieci domande, più tre se si sceglie il deploy sul proprio server. Sono
definite in `copier.yml` e determinano com'è fatto il progetto che ne esce:

| Variabile | Che cos'è | Default | Dove si vede nel generato |
|---|---|---|---|
| `project_name` | Nome leggibile del progetto (può contenere spazi) | — | Titoli, etichette dell'interfaccia |
| `project_slug` | Nome tecnico, **PascalCase senza spazi** | `project_name` senza spazi | Namespace C#, nomi di cartelle, `.csproj` e `.sln`, `Issuer`/`Audience` del JWT |
| `api_port` | Porta dell'API in sviluppo | `5080` | `launchSettings.json`, `VITE_API_BASE_URL` |
| `frontend_port` | Porta del dev server Vite | `5173` | `vite.config.ts`, origin CORS di sviluppo |
| `db_provider` | non più chiesta: solo `SqlServer` ([PostgreSQL è dormiente](../progetto/ciclo-di-lavoro.md#il-database-solo-sql-server)) | `SqlServer` | `Database:Provider` in `appsettings.json`, immagine del `docker-compose.yml` |
| `access_mode` | `public` o `private` | `public` | `VITE_APP_ACCESS_MODE`, comportamento del router e della pagina di login |
| `include_docker` | Generare o no il `docker-compose.yml` del database | `true` | Presenza del file in radice |
| `include_jobs` | I lavori programmati con Hangfire, e il loro pannello | `false` | Cartelle `Jobs` in Api, Application, Infrastructure e test; voce "Lavori programmati" in Sistema; permesso `jobs.dashboard` |
| `include_grafana` | Grafana per metriche, log e tracce, in sviluppo e in produzione | `false` | Container `lgtm` al posto dell'Aspire Dashboard nel `docker-compose.yml`; cartella `observability/`; voce "Metriche" in Sistema; permesso `telemetry.dashboard`; chiavi di sviluppo create da `scripts/grafana-keys.mjs` |
| `include_deploy` | Il deploy automatico sul tuo server Linux a ogni tag `v*` | `false` | Cartella `deploy/` con compose, script e guida; `Dockerfile` del frontend; workflow `.github/workflows/deploy.yml` |
| `deploy_name` | Solo con il deploy: nome tecnico dell'app sul server (minuscole, cifre e trattini) | nome della cartella, in minuscolo | Cartella `/srv/<nome>`, etichetta del runner, primo pezzo dell'indirizzo |
| `deploy_base_domain` | Solo con il deploy: il tuo dominio su Cloudflare | `esempio.it` | Indirizzo pubblico di base |
| `deploy_hostname` | Solo con il deploy: l'indirizzo pubblico dell'app | `<nome>.<dominio base>` | Guida in `deploy/README.md`, esempio di `.env` (indirizzo di Grafana) |

Due avvertenze che costano tempo:

> **`project_slug` non può contenere spazi.** Diventa un namespace C# e dei nomi di file: usa
> PascalCase (`GestioneOrdini`, non `Gestione Ordini`). `project_name` invece è solo un'etichetta.

> **`include_jobs` si può cambiare dopo.** Chi risponde no non riceve niente di Hangfire: né
> pacchetti, né codice, né tabelle. Per averli più avanti, `copier update --trust --data
> include_jobs=true`. Vedi [Lavori programmati](../infrastructure/lavori-programmati.md).

> **Anche `include_grafana` si può cambiare dopo**, con `copier update --trust --data
> include_grafana=true`: arrivano container, dashboard, proxy e configurazione di produzione, il
> seed aggiunge il permesso al primo avvio e Copier crea le chiavi di sviluppo. Vedi
> [Observability](../deploy/observability.md#con-grafana-include-grafana).

> **Anche `include_deploy` si può accendere dopo**, con `copier update --trust --data
> include_deploy=true`: Copier chiede nome e indirizzo, poi si prepara il server come dice
> `deploy/README.md`. Vedi [Deploy sul tuo server](../deploy/server.md).

> **`db_provider` non è una scelta definitiva.** Decide il valore iniziale di `Database:Provider` e
> quale database avvia Docker, ma il codice generato supporta **entrambi** i provider in ogni caso:
> si cambia idea da configurazione. Vedi [Infrastruttura](../infrastructure/panoramica.md).

### Come il template usa le variabili

Nel repository del template i file portano i segnaposto in una sintassi Jinja **ridefinita**:

```
[[ project_slug ]]      una variabile
[% if include_docker %] un blocco condizionale
```

I delimitatori standard `{{ }}` e `{% %}` non sono utilizzabili perché collidono con le
interpolazioni dei template Vue e delle stringhe C#. Per la stessa ragione il template non usa il
suffisso `.jinja`: **ogni** file viene renderizzato, comprese le cartelle
(`apps/backend/[[ project_slug ]].Api/`).

Conseguenza pratica: se in un progetto generato trovi un `[[` o un `[%`, una variabile non è stata
sostituita — è il primo controllo da fare sul generato.

## Generare un progetto nuovo

Serve Copier (via Python), preferibilmente in un ambiente isolato:

```powershell
python -m venv C:\tools\copier-venv
C:\tools\copier-venv\Scripts\pip install copier
```

Poi la generazione, che chiede le variabili in modo interattivo:

```powershell
copier copy --trust C:\repos\app-boilerplate C:\repos\mio-progetto
```

`--trust` serve perché il template esegue dei task post-generazione — `git init`, `pnpm install`,
`dotnet restore`, `dotnet tool restore` — che Copier non lancia senza autorizzazione esplicita. Con
`--skip-tasks` si generano i soli file, e allora `--trust` non serve.

Le risposte si possono passare anche da riga di comando con `--data project_slug="MioProgetto"` e
simili, utile per rigenerare lo stesso progetto più volte in modo identico.

**Il progetto nasce già nella sua sede definitiva**: non c'è un'area di staging da cui spostarlo. Se
qualcosa non torna, si cancella la cartella e si rigenera.

### Subito dopo la generazione

Il template lo dice da sé, in coda ai task, ma vale la pena averlo qui:

1. Copiare `apps/backend/<Progetto>.Api/appsettings.local.json.example` in
   `appsettings.local.json` (gitignored) e valorizzarlo: provider, connection string, secret JWT,
   utente amministratore iniziale (`Seed:AdminUsername`, `Seed:AdminEmail`,
   `Seed:AdminDisplayName`, `Seed:AdminPassword`; i default sono `admin` / `Administrator`, e in
   sviluppo una password vuota vale `Admin@1234`, che la pagina di login mostra). Con
   `access_mode` `private` in produzione il login con password è spento: l'admin entra con
   Microsoft o Windows (vedi [Configurazione](configurazione.md#auth)).
2. Copiare `apps/frontend/.env.local.example` in `apps/frontend/.env.local` e valorizzarlo.
3. **Avviare il backend.** La migration `InitialCreate` è già inclusa: si
   applica da sola all'avvio (`MigrateAsync`), crea il database se non esiste e, su un database
   vuoto, parte il seed di permessi, ruoli e utenti.

Le migration **successive** — quelle del tuo dominio — si generano solo per SQL Server: quelle
Postgres restano ferme, perché PostgreSQL è dormiente.

```bash
cd apps/backend/<Progetto>.Api

dotnet dotnet-ef migrations add <Nome>   --project ../<Progetto>.Infrastructure/<Progetto>.Infrastructure.csproj   --startup-project <Progetto>.Api.csproj   --context SqlServerAppDbContext --output-dir Persistence/Migrations/SqlServer
```

> **Perché `InitialCreate` è nel template.** Descrive lo schema dell'impianto (utenti, ruoli,
> permessi, log, configurazione), che è identico per ogni progetto generato: rigenerarla a mano
> in ogni progetto produrrebbe lo stesso file con un timestamp diverso. Le migration del *tuo*
> dominio vengono dopo, e sono la storia del tuo progetto.

### Verificare che il progetto sia sano

Tre controlli, in ordine di costo crescente:

| Controllo | Comando | Cerca |
|---|---|---|
| **Residui del template** | ricerca di `[[` o `[%` nei file generati | nessun risultato |
| **Nomi e porte coerenti** | ispezione di `launchSettings.json`, `vite.config.ts`, `.sln` | lo slug e le porte che hai scelto |
| **Compila e passa i test** | `dotnet build apps/backend/<Progetto>.sln`, `dotnet test apps/backend/<Progetto>.sln`; in `apps/frontend`: `pnpm vue-tsc --noEmit`, `pnpm eslint .`, `pnpm vitest run` | nessun errore |

## Aggiornare un progetto quando il template cambia

È la ragione per cui si usa un template Copier invece di un `git clone` iniziale. Quando
`app-boilerplate` riceve un bugfix, una convenzione nuova o dipendenze aggiornate, i progetti già
generati **non le prendono da soli**: le si porta con `copier update`.

```
   template                progetto generato
   ────────                ─────────────────
   v1.0.0  ─────────────▶  generato da qui  (_commit: v1.0.0 in .copier-answers.yml)
      │                          │
      │  bugfix, migliorie       │  il tuo lavoro: feature di dominio
      ▼                          ▼
   v1.1.0  ── copier update ──▶  il DELTA v1.0.0→v1.1.0 applicato come patch,
                                 conservando le tue modifiche
```

Il meccanismo si regge su un file: **`.copier-answers.yml`**, scritto in radice alla generazione.
Contiene le risposte date e `_commit`, cioè la versione del template da cui sei partito. Va
committato, e va committato di nuovo dopo ogni update.

### La procedura, in breve

| # | Passo | Perché |
|---|---|---|
| 1 | Working tree **pulito**, meglio su un branch dedicato | `copier update` sovrascrive file: senza commit non vedi cosa ha cambiato né puoi annullarlo |
| 2 | `copier update --trust` | Ri-pone le domande precompilate: Invio per tenere le risposte, oppure cambiane qualcuna. Le domande **nuove** del template compaiono con il loro default |
| 3 | Risolvi i **conflitti** | Dove il template e il tuo codice toccano le stesse righe restano i marcatori `<<<<<<<` / `=======` / `>>>>>>>`, in stile Git. Copier può anche lasciare file `.rej`: hunk non applicati, da riportare a mano |
| 4 | Verifica che compili | Stesso giro dei controlli sulla generazione |
| 5 | Committa, `.copier-answers.yml` incluso | È così che il prossimo update saprà da dove ripartire |

Opzioni utili: `--pretend` mostra che cosa succederebbe senza scrivere nulla, `--vcs-ref v1.2.0`
aggiorna a una versione precisa invece che all'ultima.

> **Con `--defaults` le domande nuove non si vedono.** Senza terminale (uno script, Claude Code)
> si lancia `copier update --trust --skip-tasks --defaults`, che tiene le risposte salvate e dà
> **in silenzio** il default a ogni domanda nuova: con la v7.1.0 `include_grafana` è finita a no
> così. Prima si confrontano le domande di `copier.yml` della versione di arrivo con
> `.copier-answers.yml`, e la risposta a ognuna di quelle nuove si passa con
> `--data <domanda>=<risposta>`. `--skip-tasks` salta anche i `_tasks` del template: dopo l'update
> si lanciano a mano quelli che valgono per il progetto (`pnpm install`, `dotnet tool restore`,
> `node scripts/grafana-keys.mjs` con Grafana). `/aggiorna-dal-template` fa entrambe le cose da
> sé.

**Alcuni file sono del progetto dopo la generazione**: il template li crea e l'update non li
sovrascrive più (`_skip_if_exists` in `copier.yml`):

- `Domain/Exceptions/ErrorCode.Project.cs`, con i codici di errore del progetto; quelli del template stanno
  in `ErrorCode.cs`, che invece si aggiorna;
- dalla versione dopo la 9.3.1, le icone in `apps/frontend/public/` (`favicon.svg`, `favicon.ico` e i PNG),
  che prima tornavano quelle segnaposto a ogni update, e i loghi in `src/assets/brand/`;
- dalla stessa versione, `scripts/verify.config.json`, con il limite di tempo dei test del backend.

Se uno di questi file cambia nel template, il progetto che lo ha già non riceve la modifica.

**Il template deve avere dei tag di versione** (`v1.0.0`, `v1.1.0`, …): Copier aggiorna "all'ultimo
tag", e senza tag non ha una versione a cui puntare.

> Finché non committi, l'update vive solo nel working tree: se va storto, si scarta con Git come
> qualsiasi altra modifica.

### Le versioni che chiedono qualcosa a mano

Una versione **maggiore** del template vuol dire che dopo l'update qualcosa si fa a mano; a volte
anche una minore chiede un passo a chi ha personalizzato ciò che cambia. Il
dettaglio è nel `CHANGELOG.md` del template, alla voce *Che cosa fa chi aggiorna* di ogni versione.

**7.0.0 — correzioni di sicurezza.** Dopo l'update:

| Chi | Che cosa fa |
|---|---|
| Tutti | Niente, ma lo sa: **tutti gli utenti escono una volta**. I refresh token salvati prima non valgono più (ora c'è l'hash) e i token di accesso senza impronta vengono rifiutati: si rientra con un login |
| Chi pubblica dietro un proxy (Render, IIS, nginx) | Configura `ForwardedHeaders`, **altrimenti il login con password si blocca per tutti** dopo dieci errori. Vedi [Configurazione](configurazione.md#forwardedheaders) e, per Render, [Deploy su Render](../deploy/render.md#indirizzo-del-client-e-limite-dei-login) |
| Chi usa il login Windows fuori da Development | Imposta `Auth__Windows__Enabled=true`: senza, `/api/auth/windows-login` risponde 404 |
| Chi ha un database creato fuori da Development con una versione precedente | Controlla nella pagina Utenti: il seed creava un utente Windows SuperAdmin senza password, con il nome dell'account del servizio. Se nessuno lo usa, va eliminato |
| Chi è in produzione | Controlla che `Auth__Jwt__Secret` sia casuale e lungo almeno 32 caratteri: altrimenti l'API non parte |
| Chi usa Swagger in produzione | Lo riaccende con `OpenApi__Enabled=true` |
| Chi aveva dato apposta `permissions.read` ai Viewer | Lo dà a un ruolo personalizzato: il seed lo toglie ai ruoli di sistema (lo scrive nel log, una volta). Per il resto i database esistenti non chiedono niente |
| Chi ha scritto codice nel progetto | Un handler che assegna ruoli, gruppi o permessi usa `IAdministrationRules`; un endpoint anonimo nuovo va nell'elenco di `EndpointAuthorizationTests`; un test che costruisce a mano `CreateUserHandler`, `ChangePasswordHandler`, `SystemConfigRepository` o i due handler di reset riceve i parametri nuovi dei costruttori; una `v-snackbar` copiata fuori da `App.vue` prende `:close-on-back="false"` |

Che cosa cambia, nel dettaglio: [Autenticazione](../autenticazione/autenticazione.md#sicurezza-che-cosa-e-in-piedi)
per sessioni, ruoli e intestazioni, [Configurazione](configurazione.md) per le chiavi nuove,
[Audit log](../infrastructure/audit-log.md) per i reset registrati.

**7.0.1** riporta la barra in alto al blu della 6.1.0 (la 7.0.0 l'aveva resa grigio scuro): chi
passa dalla 6.1.0 direttamente alla 7.0.1 o successiva non vede cambiamenti di colore. **7.0.2**
non chiede niente: cambia solo l'intestazione di `api.generated.ts`, e se l'update la segna in
conflitto si tiene una delle due versioni e si lancia `pnpm gen:api`.

**8.0.0 — login con password spegnibile, permessi e regola di riserva.** Dopo l'update:

| Chi | Che cosa fa |
|---|---|
| Chi ha `access_mode` `private` | **In produzione il login con password si spegne** (`appsettings.Production.json`). Prima di pubblicare configura `Auth:Msal` (o accende `Auth:Windows:Enabled`) e controlla che chi amministra abbia un utente con il suo account Microsoft o Windows; le password già salvate restano nel database ma non servono più. Per tenere la password: `Auth__Password__Enabled=true`. Se l'update segna in conflitto `appsettings.Production.json`, si tiene il blocco `Password` |
| Chi ha endpoint anonimi propri | Un endpoint senza `RequireAuthorization` che deve restare pubblico ora risponde 401 (regola di riserva): gli aggiunge `.AllowAnonymous()` e la riga in `Anonymous` di `EndpointAuthorizationTests` |
| Chi ha ruoli personalizzati con permessi riservati al SuperAdmin | Al primo avvio il seed li toglie (riga "Seed: tolti ai ruoli i permessi riservati al SuperAdmin" nel log). Chi apriva il pannello dei lavori o Grafana con un ruolo personalizzato ora deve avere il ruolo SuperAdmin |
| Chi ha scritto codice nel progetto | `CreateUserCommand.Password` può essere `null`; `CreateUserValidator` riceve `IAuthMethods`; `Role.AssignPermissions` sul SuperAdmin lancia (per dargli permessi nuovi si usa `AddPermissions`); un test che costruisce a mano `PermissionResponse` riceve `SuperAdminOnly`. Un progetto che usa davvero `Microsoft.Identity.Web`, tolto dal template, lo rimette nel suo csproj |
| Tutti | I tipi del frontend cambiano: se `api.generated.ts` va in conflitto, si tiene una delle due versioni e si lancia `pnpm gen:api` |

Che cosa cambia, nel dettaglio: [Autenticazione](../autenticazione/autenticazione.md#come-si-passa-dall-una-all-altra)
per i metodi di accesso e il cambio della propria password,
[Chi può dare ruoli e permessi](../autenticazione/autenticazione.md#chi-puo-dare-ruoli-e-permessi)
per i ruoli di sistema e i permessi riservati, [Configurazione](configurazione.md#auth) per
`Auth:Password:Enabled`.

**8.1.0** è minore e non tocca chi non scrive codice: il deploy resta spento (`include_deploy`
vale no) e senza deploy il progetto riceve solo l'healthcheck nel `Dockerfile` del backend. Chi ha
scritto codice nel progetto però può trovare due rossi dopo l'update:

| Che cosa si rompe | Che cosa si fa |
|---|---|
| Un test di `CommandValidationTests` fallisce con il nome di un comando | Il test vuole un validator per ogni comando con dati oltre all'id, anche per i comandi del progetto: si aggiunge il validator (skill `backend-slice`) |
| La build fallisce su CA2016 in un pipeline behavior | Con MediatR 12.5 `next` accetta un `CancellationToken`, e CA2016 è un errore di build: `await next()` diventa `await next(cancellationToken)`, come nei behavior del template |

**9.0.0 — `/review` diventa `/revisione`, deploy rilanciabile e backup su un disco a parte.**
Dopo l'update:

| Chi | Che cosa fa |
|---|---|
| Tutti | Scrive `/revisione` al posto di `/review` (in Claude Code `/review` è un alias di `/code-review`). Copier toglie `.claude/skills/review/` e porta `.claude/skills/revisione/`: se il progetto aveva modificato `review/SKILL.md`, le modifiche vanno riportate a mano nel file nuovo, e un rimando a `/review` aggiunto nel progetto va corretto (`git grep "/review"`) |
| Chi ha `include_deploy` | Niente di obbligatorio: i backup nuovi hanno il nome nuovo, e la rotazione toglie anche quelli vecchi nella stessa cartella. Per il disco a parte e il cron, "Backup automatici" in `deploy/README.md`; con `BACKUP_DIR`, `copia-backup.ps1` vuole `-RemoteDir` |
| Chi ha `include_deploy` e vuole rilanciare un tag | **Run workflow** rimette solo i tag costruiti dopo l'update: quelli di prima non hanno la label `revision` e il job si ferma. Si rimettono a mano con `deploy.sh` |
| Chi ha `include_deploy` e torna a un tag di prima dell'update | Lancia `deploy.sh` dal checkout dell'ultimo rilascio, come dice il README: da un checkout del tag vecchio torna il `backup.sh` della 8.1.0, che ignora `BACKUP_DIR` nel `.env` (i backup del cron tornerebbero in `backups/`). Se capita, `BACKUP_DIR=…` nella riga del cron |

Da questa versione ogni voce del `CHANGELOG.md` del template finisce con **Come tornare
indietro**: un update si annulla con `git revert` del suo commit (Copier non torna a una versione
più vecchia), più ciò che il revert non annulla da solo. `/aggiorna-dal-template` lo ricorda, e
prima del merge rilegge con `/code-review high` i file risolti o corretti a mano, e tutto l'update con
`/security-review`. Che cosa cambia, nel
dettaglio: [Deploy sul tuo server](../deploy/server.md#i-backup) per i backup e Run workflow,
[Il ciclo di una modifica](../claude/ciclo-di-una-modifica.md#5-revisionare) per `/revisione`,
`/code-review` e `REVIEW.md`.

**9.2.0 — logo in due versioni, campi in sola lettura, invio dei file.** È minore, ma chi ha
personalizzato queste parti ha qualcosa da fare:

| Chi | Che cosa fa |
|---|---|
| Chi aveva sostituito `src/assets/logo.svg` | Quel file sparisce. Sposta il suo logo in `src/assets/brand/` come `logo-on-light` (per sfondi chiari) e prepara `logo-on-dark` (per sfondi scuri), SVG o PNG. Con un logo solo lo mette con uno dei due nomi e toglie l'altro segnaposto. La favicon va in `public/favicon.svg`. Vedi [Il logo](../frontend/struttura.md#il-logo-per-sfondi-chiari-e-scuri) |
| Chi aveva aggiunto il logo in altri punti | Usa `<app-logo background="…" />`, con il colore del tema che c'è sotto |
| Chi ha campi `readonly` con stile messo a mano | Toglie `class="field-readonly"`, `append-inner-icon="mdi-lock-outline"` e `hint="t('common.readonlyFieldHint')"`: ora basta `readonly`, e il lucchetto comparirebbe due volte. La chiave non c'è più, e `locales.test.ts` lo segnala. Vedi [I campi in sola lettura](../frontend/convenzioni.md#i-campi-in-sola-lettura) |
| Chi invia file e imposta `Content-Type` a mano | Lo toglie: lo mette il browser. Vedi [Inviare un file](../frontend/convenzioni.md#inviare-un-file) |
| Chi ha server senza Docker, e chi sviluppa | Installa .NET **10.0.16**: il runtime ASP.NET Core sul server, l'SDK sul computer. Corregge una vulnerabilità (CVE-2026-128145) anche nel runtime, che l'update non può aggiornare. Con Docker, una build locale vuole `docker build --pull`; `deploy.yml` prende già l'immagine nuova. Altri pacchetti `Microsoft.*` 10.0.x del progetto si portano alla 10.0.16 |
| Chi ha `include_deploy` | Niente: **Run workflow** ora si ferma davanti a un tag più vecchio di quello in uso. Vedi [Deploy sul tuo server](../deploy/server.md#rilasciare-e-controllare) |

**9.3.0 — infinite scrolling di default.** È minore, ma **si vede**: dopo l'update le liste del template
scorrono a infinite, e con loro quelle del progetto già adattate. Si sceglie una delle due strade:

| Voglio… | Che cosa faccio |
|---|---|
| restare a pagine | `VITE_LIST_PAGING=pagination` in `apps/frontend/.env`. Basta questo |
| passare all'infinite scrolling | Adatto le liste del progetto, come qui sotto. Finché una lista non è adattata resta a pagine e continua a funzionare |

In tutti e due i casi:

- in `.env.local` si toglie, o si commenta, una riga `VITE_LIST_PAGING`: vincerebbe su `.env`;
- le chiavi `common.allShown` ("Hai visto tutto") e `common.shownOf` ("X di Y") non ci sono più. Se il
  progetto le usava, `locales.test.ts` lo segnala: al loro posto `common.endOfResults` e
  `common.results`.

**9.3.1** non chiede niente: porta due regole di lavoro per Claude, sui
[tempi](../claude/lavorare-con-claude.md#la-tabella-dei-tempi-e-la-riga-di-stato) e sulle
[cartelle di prova](../claude/come-lavora.md#le-regole-che-valgono-sempre).

Per tornare indietro da una di queste tre versioni basta il `git revert` del commit dell'update.

#### Adattare una lista all'infinite scrolling

Una lista del progetto scritta prima della 9.2.0 si adatta in quattro passi. Il riferimento è
`UsersPage`; per una lista letta tutta in una volta (`v-data-table`) è `GroupsPage`.

1. **Le opzioni di `useServerTable`.** Si aggiungono `name`, `items` e `failed` a `totalCount`, e si
   controlla che la lettura restituisca la promessa dello store:

   ```typescript
   // prima
   const { search, page, itemsPerPage, sortBy, onOptionsUpdate, reload } = useServerTable(
     query => { store.fetchOrders(query) },
     { totalCount: () => store.totalCount }
   )

   // dopo
   const { rows, total, infinite, footer, loadMore, goToPage, setItemsPerPage,
           search, page, itemsPerPage, sortBy, onOptionsUpdate, reload } = useServerTable(
     query => store.fetchOrders(query),       // senza graffe: restituisce la promessa
     {
       name: 'ordini',                        // diverso dalle altre liste della stessa pagina
       items: () => store.orders,
       failed: () => store.loadFailed,
       totalCount: () => store.totalCount,
     }
   )
   ```

2. **Le righe.** Tabella ed elenco per telefono mostrano `rows` invece di `store.orders`, e la tabella
   prende `:page="infinite ? 1 : page"`.
3. **Il fondo.** Nello slot `#bottom` della tabella `ListInfiniteFooter` se `infinite`, altrimenti
   `ListPageFooter`; sotto l'elenco `ListInfiniteFooter`, o `MobileListPager` se non `infinite`.
4. **Il totale.** `<list-total :total="total" :loading="store.loading" />` accanto al titolo, e via ogni
   altro conteggio.

Il fondo a pagine e il totale sono facoltativi: servono ad avere liste uguali a quelle del template. Il
codice completo è in [Convenzioni e flussi](../frontend/convenzioni.md#la-pagina-completa). In sviluppo,
un nome o una promessa che mancano danno un errore che dice che cosa manca.

## Problemi tipici in locale

I problemi di autenticazione hanno la loro tabella in
[Autenticazione](../autenticazione/autenticazione.md#diagnostica); questi sono quelli della
macchina di sviluppo.

| Sintomo | Causa e rimedio |
|---|---|
| **Il backend non parte: indirizzo già in uso** | Un altro progetto (spesso app-demo) usa già la porta dell'API, `api_port` alla generazione (5080 di base). Si ferma l'altro, oppure si avvia questo su un'altra porta (`ASPNETCORE_URLS=http://localhost:5081`) e la si scrive in `VITE_API_BASE_URL` di `.env.local` |
| **Il frontend si apre su una porta diversa da quella attesa** | Vite, se `frontend_port` (5173 di base) è occupata, prende in silenzio la successiva libera. In Development il CORS accetta ogni porta di `localhost`, quindi funziona lo stesso; per fallire invece di cambiare porta, `npx vite --port <porta> --strictPort` |
| **Il container PostgreSQL non parte: porta 5432 già usata** | Sulla macchina c'è un PostgreSQL installato, che ascolta già sulla 5432. Nel `docker-compose.yml` si cambia la porta esterna (`"127.0.0.1:5433:5432"`) e si mette `Port=5433` nella connection string; oppure si usa il PostgreSQL installato e non il container |
| **L'API non parte o si ferma al primo accesso al database** | Docker Desktop è spento, o il container del database non è avviato: `docker compose up -d` dalla radice del progetto. Con SQL Server su LocalDB Docker non serve |
| **pnpm segnala errori strani su `node_modules` dopo un cambio di versione di pnpm** | La versione di pnpm è in `packageManager` del `package.json` e cambia con gli update del template. Si cancella `node_modules` (anche quello di `apps/frontend`) e si rilancia `pnpm install` |
| **Vitest o Vite non trovano pacchetti installati, in una cartella con un percorso lungo** | Su Windows i link dentro `node_modules/.pnpm` superano i 260 caratteri. Si genera il progetto in un percorso corto (`C:\repos\…`, `C:\tmp\…`), non sotto `AppData` |
| **`node` o `claude` lenti, o segnalati dall'antivirus** | L'antivirus analizza ogni file che pnpm, Vite, `dotnet` e Claude Code toccano. Si esclude la **cartella dei repository** (per esempio `C:\repos`), non gli eseguibili: escludere `node.exe` o `claude` toglierebbe la protezione a tutto ciò che lanciano |

## Da qui

- [Panoramica](panoramica.md) — che cosa contiene il progetto che hai appena generato
- [Configurazione](configurazione.md) — le chiavi da valorizzare in `appsettings.local.json` e `.env.local`
- [Le skill Claude](../claude/skill.md) — come aggiungere codice seguendo le convenzioni del template
- [Aggiungere una feature](../guide/nuova-feature.md) — la prima feature di dominio, end to end
