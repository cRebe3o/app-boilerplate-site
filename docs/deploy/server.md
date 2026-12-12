# Deploy sul tuo server

Con l'opzione `include_deploy` un progetto generato si pubblica da solo su un server Linux tuo,
ogni volta che spingi un tag di versione (`v1.2.0`). Niente servizi a pagamento in mezzo, niente
porte aperte sul router: GitHub costruisce le immagini, il server le scarica e le avvia, e un
tunnel di Cloudflare porta il traffico dall'indirizzo pubblico al server.

Questa pagina spiega il giro e gli attori a chi non l'ha mai fatto. I comandi passo per passo
stanno nel progetto generato, in `deploy/README.md`, già con i nomi del progetto.

> Negli esempi i dati sono segnaposto: `<tuo-server>` è l'indirizzo del server, `<utente>`
> l'utente con cui ci entri in SSH, `app.esempio.it` l'indirizzo pubblico dell'app,
> `<proprietario>/<repository>` il repository su GitHub, `<nome>` il nome tecnico dell'app
> (`deploy_name`). Sostituiscili con i tuoi, e non scrivere quelli veri in documenti pubblici.

## Il giro

<svg viewBox="0 0 760 250" role="img" aria-label="Schema del deploy: lo sviluppatore spinge un tag su GitHub; GitHub Actions costruisce le immagini e le mette su GHCR; il runner sul server le scarica e avvia i container; Cloudflare porta il traffico degli utenti ai container" style="width:100%;height:auto;max-width:760px;font-family:var(--font);font-size:13px">
  <defs>
    <marker id="freccia" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="var(--text-soft)"/>
    </marker>
  </defs>
  <g stroke="var(--border-strong)" fill="var(--bg-soft)">
    <rect x="10" y="20" width="130" height="56" rx="8"/>
    <rect x="200" y="20" width="150" height="56" rx="8"/>
    <rect x="410" y="20" width="130" height="56" rx="8"/>
    <rect x="200" y="160" width="150" height="70" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <rect x="410" y="160" width="150" height="70" rx="8" fill="var(--accent-soft)" stroke="var(--accent)"/>
    <rect x="620" y="160" width="130" height="70" rx="8"/>
    <rect x="620" y="20" width="130" height="56" rx="8"/>
  </g>
  <g fill="var(--text)" text-anchor="middle">
    <text x="75" y="44" font-weight="600">Sviluppatore</text>
    <text x="75" y="62" fill="var(--text-soft)">git push del tag v*</text>
    <text x="275" y="44" font-weight="600">GitHub Actions</text>
    <text x="275" y="62" fill="var(--text-soft)">check e build</text>
    <text x="475" y="44" font-weight="600">GHCR</text>
    <text x="475" y="62" fill="var(--text-soft)">immagini del tag</text>
    <text x="275" y="186" font-weight="600">Runner sul server</text>
    <text x="275" y="204" fill="var(--text-soft)">job deploy:</text>
    <text x="275" y="220" fill="var(--text-soft)">deploy.sh &lt;tag&gt;</text>
    <text x="485" y="186" font-weight="600">Container</text>
    <text x="485" y="204" fill="var(--text-soft)">web · api · db</text>
    <text x="485" y="220" fill="var(--text-soft)">127.0.0.1 del server</text>
    <text x="685" y="186" font-weight="600">Cloudflare</text>
    <text x="685" y="204" fill="var(--text-soft)">tunnel e</text>
    <text x="685" y="220" fill="var(--text-soft)">app.esempio.it</text>
    <text x="685" y="44" font-weight="600">Utente</text>
    <text x="685" y="62" fill="var(--text-soft)">nel browser</text>
  </g>
  <g stroke="var(--text-soft)" stroke-width="1.5" fill="none" marker-end="url(#freccia)">
    <path d="M140,48 L198,48"/>
    <path d="M350,48 L408,48"/>
    <path d="M275,76 L275,158"/>
    <path d="M460,76 L320,158"/>
    <path d="M350,195 L408,195"/>
    <path d="M685,76 L685,158"/>
    <path d="M620,195 L562,195"/>
  </g>
  <g fill="var(--text-faint)" font-size="11.5" text-anchor="middle">
    <text x="300" y="120">il job</text>
    <text x="405" y="120">pull</text>
    <text x="379" y="186">up --wait</text>
  </g>
</svg>

1. **Spingi un tag** `v*` dal tuo computer, su un commit di `main`.
2. **GitHub Actions** controlla il tag, costruisce le immagini del backend (`api`) e del frontend
   (`web`, nginx con i file statici) e le mette su **GHCR** con il tag come versione.
3. **Il runner sul server** riceve il job di deploy e lancia `deploy/deploy.sh <tag>`:
   - backup del database (non al primo rilascio, quando il database non esiste ancora);
   - immagini del tag, scaricate solo se sul server mancano;
   - con Grafana, le due chiavi dei token copiate da `secrets/` in due volumi di Docker, uno per
     `api` e uno per `grafana` (dalla 9.1.0): se una chiave manca o l'utente del runner non la
     può leggere, il rilascio si ferma prima di avviare qualcosa;
   - avvio con `docker compose up -d --wait`, che aspetta gli healthcheck: il backend è sano solo
     dopo migration e seed;
   - pulizia delle immagini vecchie, tenendo gli ultimi tre tag per poter tornare indietro.
4. **L'app è online** su `app.esempio.it`: Cloudflare porta il traffico dal tunnel a
   `localhost:<porta>` sul server, dove ascolta il container `web`. nginx passa `/api` al backend:
   un solo indirizzo, niente CORS.

Se qualcosa va storto (una migration che fallisce, un backend che non diventa sano), il job è rosso
e i container vecchi restano accesi: il sito resta alla versione precedente.

## Gli attori

| Chi | A che cosa serve |
|---|---|
| **Repository su GitHub** | il codice e il workflow `.github/workflows/deploy.yml` |
| **GitHub Actions** | esegue il workflow: il controllo del tag e la build delle immagini girano sui computer di GitHub |
| **GHCR** (GitHub Container Registry) | tiene le immagini, private come il repository |
| **Self-hosted runner** | un programma installato sul server, registrato solo sul tuo repository: riceve da GitHub solo il job di deploy, mai la build |
| **Server Linux** con Docker e Compose | fa girare i container dell'app, con limiti di CPU e memoria |
| **Cloudflare** | il dominio, e il tunnel (`cloudflared` sul server) che porta il traffico da `<nome>.<dominio>` alla porta locale dell'app senza aprire porte sul router |
| **Portainer** (facoltativo) | una pagina per vedere container, immagini, log e consumi del server |
| **Grafana** (con `include_grafana`) | dietro l'app su `app.esempio.it/grafana`, si apre dal menu **Metriche** con il permesso `telemetry.dashboard` |

## Le risposte di Copier

| Domanda | Di base | Che cosa decide |
|---|---|---|
| `include_deploy` | no | se il progetto ha `deploy/`, l'immagine del frontend e il workflow |
| `deploy_name` | il nome della cartella del progetto | la cartella sul server (`/srv/<nome>`), l'etichetta del runner, il primo pezzo dell'indirizzo; solo minuscole, cifre e trattini |
| `deploy_base_domain` | `esempio.it` | il tuo dominio su Cloudflare |
| `deploy_hostname` | `<nome>.<dominio base>` | l'indirizzo pubblico dell'app |

Un progetto già generato accende il deploy con `copier update --data include_deploy=true`.

## Preparare il server, una volta sola

Tutto è in `deploy/README.md` del progetto, con i comandi da incollare. In breve:

1. **L'utente `deploy`**, nel gruppo `docker`. Attenzione: chi è nel gruppo `docker` può diventare
   root sul server, quindi `deploy` non ha password di login né chiavi SSH; lo usa solo il runner.
2. **La cartella `/srv/<nome>/`** con il file `.env` (`chmod 600`, di `deploy`) e `backups/`. Nel
   `.env` stanno tutti i segreti: password del database, chiave dei token, admin iniziale.
3. **Il runner**: su GitHub, *Settings → Actions → Runners → New self-hosted runner*; sul server i
   comandi di download, la registrazione con l'etichetta `<nome>`, poi l'installazione come
   servizio con l'utente `deploy`.
4. **La route del tunnel** dalla dashboard di Cloudflare: *Published application* da
   `app.esempio.it` a `http://localhost:<porta>`.
5. **Con Grafana**, la coppia di chiavi dei token in `/srv/<nome>/secrets/`, con permessi precisi
   (la privata `640` con il gruppo del backend, la pubblica `644`), leggibili dall'utente
   `deploy`. I container non le montano da lì: a ogni rilascio `deploy.sh` le copia nei volumi.
   Chiavi cambiate: si rilancia il tag in uso, poi `docker compose restart api grafana`.

Più app sullo stesso server convivono: ognuna ha la sua cartella, la sua porta web, la sua porta
del database e la sua sottorete.

## Dove stanno configurazioni e segreti

**Solo sul server**: nel `.env` (`chmod 600`) e, con Grafana, nelle chiavi in `secrets/`. GitHub
non tiene nessun segreto dell'app. Per scaricare le immagini private il job usa il token che
GitHub gli dà per la sola durata del job (`GITHUB_TOKEN`, permesso `packages: read`): fa il login
a GHCR all'inizio e il logout alla fine.

## Rilasciare e controllare

```bash
git tag v1.0.0
git push origin v1.0.0
```

In **Actions** si segue il workflow `deploy`: `check` in pochi secondi, `build` qualche minuto,
`deploy` circa un minuto. In Portainer, se c'è, i container dell'app sono *healthy* e le immagini
hanno il tag nuovo. Dopo il primo rilascio:

- il sito risponde `200`, il login funziona e la console del browser è pulita;
- **il limite dei login vede l'indirizzo vero di chi si collega**: con undici login sbagliati di
  fila arriva il `429`. Contano anche i login riusciti degli ultimi 15 minuti, quindi può arrivare
  prima. Subito dopo, la **controprova da un'altra rete** (il telefono senza Wi-Fi): lì il login
  deve riuscire. Se anche il telefono riceve `429`, il backend vede tutti con l'indirizzo del
  tunnel, e va controllata l'intestazione `CF-Connecting-IP`.

Il primo rilascio non fa backup: il database non c'è ancora. Chi ha l'app aperta nel browser vede
la versione nuova dopo aver ricaricato la pagina.

**Rilanciare un tag a mano** (dalla 9.0.0): **Actions → deploy → Run workflow**, con un tag già
rilasciato. Valgono le stesse protezioni del tag spinto (solo il proprietario, anche come chi
lancia l'esecuzione; tag esistente con commit su `main`); `build` si salta e parte solo `deploy`.
Serve a rimettere in pari un server rimasto spento durante un rilascio.

**Run workflow non torna indietro** (dalla 9.2.0). Prima del backup e di `deploy.sh`, il job confronta il
tag scelto con quello in uso sul server (`APP_TAG` nel `.env`):

| Tag in uso | Tag scelto | Che cosa succede |
|---|---|---|
| `v1.9.0` | `v1.10.0` | parte: è più nuovo (conta la versione, non l'ordine alfabetico) |
| `v1.9.0` | `v1.9.0` | parte: è un rilancio |
| `v1.9.0` | `v1.8.0` | **si ferma** senza toccare niente: tornare indietro si fa a mano, con il backup |
| `v1.3.0` | `v1.3.0-rc1` | **si ferma**: la versione finale è più nuova della sua pre-release |

Il motivo è il database: se il tag più nuovo ha applicato una migration, il codice vecchio non la
conosce. Per questo conta anche un rilascio **fallito a metà**: `deploy.sh` scrive il tag che sta
provando in `APP_TAG_ATTEMPTED` prima di avviarlo, e il confronto si fa con il più recente dei due. Se
`v1.4.0` è fallito dopo la migration, si può rilanciare `v1.4.0` ma non `v1.3.0`.

**Un Run workflow può cancellare un rilascio in attesa.** Su un server parte un rilascio alla volta e ne
aspetta al massimo uno: accodandone un altro, GitHub cancella, senza errore, quello che aspettava. Per
esempio: `v1.3.0` è in corso, `v1.4.0` aspetta, si lancia Run workflow di `v1.3.0`: `v1.4.0` sparisce.
Prima di un Run workflow si controlla in **Actions** che non ci sia niente in corso o in attesa; un
rilascio cancellato si rilancia.

**Le immagini vengono dal commit del tag.** Il build mette in ogni immagine la label
`org.opencontainers.image.revision` con il commit da cui viene. Prima di `deploy.sh`, il job
`deploy` chiede a Compose le immagini dell'app (tutte tranne quella del database), le scarica da
GHCR e si ferma se una ha la label di un altro commit, o non ce l'ha. Così non parte un'immagine
di un build finito a metà o di un tag rispostato, né una rimasta sul server con lo stesso nome.
Protegge dagli sbagli, non da chi può scrivere su GHCR, che può scrivere anche la label. Un tag
costruito prima della 9.0.0 non ha la label: si rimette solo a mano, con `deploy.sh`.

## Quando un rilascio va storto

Se il job è rosso il sito è ancora alla versione di prima, e di solito basta correggere e
rilasciare un tag nuovo. Se invece il rilascio è partito ma la versione nuova ha un problema, si
torna indietro:

1. **Il backup**, se il rilascio ha applicato una migration: il codice vecchio non la conosce. Si
   ripristina il backup fatto subito prima di quel rilascio; il suo nome è nel log del job, alla
   riga `Backup:`. Se lo stesso tag è fallito più volte, serve quello di prima del **primo** tentativo: i
   successivi sono già migrati, e `deploy.sh` lo ricorda. I dati scritti dopo si perdono.
2. **Il tag precedente**, lanciando `deploy.sh <tag>` dal server come utente `deploy`. Le immagini
   degli ultimi tre tag sono già sul server, quindi non serve il login a GHCR. `deploy.sh` mette
   sul server il `backup.sh` della cartella da cui lo lanci: dal checkout dell'ultimo rilascio,
   come dice il README, resta quello attuale. Da un checkout di un tag di prima della 9.0.0 torna
   il `backup.sh` di allora, che ignora `BACKUP_DIR` nel `.env`: con il disco a parte e il cron, i
   backup tornerebbero in `backups/` senza avvisi.

È stato provato su un progetto di prova con SQL Server: un gruppo creato con la versione
`v1.1.0-prova.2` sparisce dopo il ritorno a `v1.1.0-prova.1` con il ripristino del backup, e la
sessione nel browser resta valida.

## I backup

`deploy.sh` fa un backup a ogni rilascio, e `backup.sh` si lancia anche a mano: `pg_dump` per
PostgreSQL, `BACKUP DATABASE` compresso per SQL Server. Il nome dice l'app, il tag in uso e
quando: `<app>_<tag>_<AAAA-MM-GG>_<HHMMSS>.dump` (o `.bak.gz`), in ora locale. Restano gli ultimi
14 (`BACKUP_KEEP`, un intero maggiore di 0), e la rotazione tocca solo i backup di questa app.

**Su un disco a parte e ogni notte** (dalla 9.0.0). `BACKUP_DIR` nel `.env` porta i backup su un
altro disco; se la cartella non c'è o non è scrivibile, `backup.sh` si ferma con un errore invece
di salvare sul disco di sistema (un disco non montato non diventa una cartella vuota). Il README
del progetto, alla sezione "Backup automatici", spiega il cron delle 3:00 come utente `deploy` in
`/etc/cron.d`, il disco montato con `fstab` per UUID e `nofail`, e come controllare che i backup
arrivino (`backup.log`). Ogni backup scrive in un file temporaneo suo, quindi il cron e un
rilascio partiti insieme finiscono tutti e due. Una cartella dei backup per installazione: due
installazioni dello stesso progetto nella stessa cartella si toglierebbero i backup a vicenda.

Un backup che sta solo sul server si perde con il server. `deploy/copia-backup.ps1` li copia su un
PC Windows con `scp` e una chiave SSH, anche ogni giorno dall'Utilità di pianificazione (con
`BACKUP_DIR`, gli si indica la cartella con `-RemoteDir`). È il PC a
prenderli: sul server non c'è nessuna credenziale verso la copia, quindi chi compromette il server
non può cancellare anche quella. **La cartella sul PC deve stare su un disco cifrato con
BitLocker**: i backup contengono tutti i dati dell'app.

## Server Windows e dual boot

Un server che a volte parte con Windows 11 riceve i rilasci anche lì (dalla 9.0.0, sezione
"Server Windows e dual boot" del README del progetto): Docker Desktop con il motore WSL 2 e
l'integrazione con la Ubuntu di WSL, e app, runner e tunnel dentro WSL. Le due installazioni,
Linux e Windows, hanno dati e segreti separati. Su Windows i container non montano file dalla
Ubuntu di WSL (le chiavi di Grafana stanno nei volumi dalla 9.1.0), così ripartono anche quando
Docker Desktop si avvia prima della Ubuntu; i backup vanno in `/mnt/d/windows/<deploy_name>`, una
cartella per installazione, e `wsl --shutdown` ferma tutti i container, database compreso. Il
README spiega anche l'orologio
(`RealTimeIsUniversal`), il runner che GitHub cancella se l'ora è sbagliata e l'avvio rapido da
spegnere. Un rilascio uscito mentre il server era acceso con l'altro sistema si rimette con
**Run workflow**.

## Il database dal PC

Il database pubblica la sua porta solo su `127.0.0.1` del server: dalla rete non si vede. Dal PC
ci si arriva con un tunnel SSH:

```powershell
ssh -N -L 14330:127.0.0.1:14330 <utente>@<tuo-server>    # SQL Server
ssh -N -L 54320:127.0.0.1:54320 <utente>@<tuo-server>    # PostgreSQL
```

Poi Management Studio su `127.0.0.1,14330` (con **Trust server certificate**: il certificato nel
container è autofirmato, la connessione resta cifrata), oppure pgAdmin o `psql` su
`127.0.0.1:54320`. La password è nel `.env` del server. Con l'utente amministratore del database
si legge soltanto: una modifica a mano non passa dall'app né dall'audit.

Il tunnel SSH funziona da dove il PC raggiunge il server, di solito la rete di casa. Da fuori casa
serve una VPN verso quella rete.

## I limiti del piano GitHub Free

Con il piano gratuito, su un repository privato mancano gli **environment** (revisori, segreti e
regole per i rilasci) e la **protezione di tag e branch**: chi ha accesso in scrittura potrebbe
spingere un tag. Le protezioni stanno quindi altrove:

- il job di deploy parte solo per un tag, solo se l'ha spinto il proprietario del repository e
  solo se il commit è su `main`;
- il runner è registrato solo sul tuo repository, con un'etichetta solo sua;
- i segreti non passano da GitHub;
- il repository resta senza altri collaboratori con accesso in scrittura.

I job su GitHub (controllo e build) consumano i minuti inclusi nel piano; il runner sul server no.
Lo spazio delle immagini su GHCR oggi è gratuito.

## Vedi anche

- [Observability](observability.md): Grafana con Prometheus, Loki e Tempo, anche sul server
- [Deploy su Render](render.md): l'alternativa con un servizio ospitato
- [Configurazione](../progetto/configurazione.md): le impostazioni del backend in produzione
