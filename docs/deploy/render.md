# Deploy su Render

Pubblicare backend e frontend da GitHub su [Render](https://render.com). Sono due servizi distinti,
che si configurano una volta e poi si aggiornano da soli a ogni push.

Render è l'esempio usato qui perché è il percorso più rapido per mettere online un progetto appena
generato; i concetti — variabili d'ambiente, CORS, cookie cross-site, rewrite della SPA — valgono
identici su qualunque altro hosting.

| Servizio | Tipo Render | Root directory | Build |
|---|---|---|---|
| Backend | **Web Service** | `apps/backend/<Progetto>.Api` | Docker (rilevato dal `Dockerfile`) |
| Frontend | **Static Site** | `apps/frontend` | `pnpm install && pnpm run build` → `dist` |

> **Prerequisiti**: repository su GitHub, account Render collegato, e le credenziali del database
> (SQL Server; PostgreSQL, che su Render è disponibile nativamente, è [dormiente](../progetto/ciclo-di-lavoro.md#il-database-solo-sql-server)).

## 1. Backend — Web Service

**New → Web Service**, collega il repository e configura:

| Campo | Valore |
|---|---|
| Name | `<progetto>-backend` |
| Root Directory | `apps/backend/<Progetto>.Api` |
| Environment | `Docker` |

Render trova da sé il `Dockerfile` nella root directory. L'immagine espone la porta **8080**, e
Render la rileva automaticamente. L'`HEALTHCHECK` del `Dockerfile` su `/health` serve al
[deploy sul tuo server](server.md), dove `docker compose up --wait` aspetta migration e seed:
Render non lo usa e lo ignora.

### Variabili d'ambiente

In .NET il **doppio underscore** sostituisce i due punti della gerarchia: `Auth__Jwt__Secret`
corrisponde a `Auth:Jwt:Secret` in `appsettings.json`. L'elenco completo delle chiavi, con
default e obbligatorietà, è in [Configurazione](../progetto/configurazione.md).

| Variabile | Valore | Note |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | `Production` | Carica `appsettings.Production.json` |
| `ConnectionStrings__SqlServer` | `Server=…;Database=…;…` | Connection string di produzione (provider di default) |
| `Auth__Jwt__Secret` | *(casuale, min 32 caratteri)* | **Obbligatorio**: senza, o con quello di esempio, o più corto di 32 caratteri, l'app non si avvia |
| `ForwardedHeaders__Enabled` | `true` | **Necessarie**, tutte e tre: senza, il login con password si blocca per tutti. Vedi [sotto](#indirizzo-del-client-e-limite-dei-login) |
| `ForwardedHeaders__TrustAllProxies` | `true` | |
| `ForwardedHeaders__ForwardedForHeader` | `CF-Connecting-IP` | |
| `Seed__AdminPassword` | *(password dell'admin iniziale)* | Usata **solo** al primo seed, su database vuoto |
| `Cors__AllowedOrigins__0` | `https://<progetto>-frontend.onrender.com` | L'URL del frontend, esatto |
| `Database__SizeLimitMb` | *(es. `512`)* | Facoltativa: il tetto di spazio del piano, che il motore non conosce. Senza, la pagina Monitoraggio usa un riferimento indicativo e lo segnala |
| `Auth__Msal__TenantId` · `Auth__Msal__ClientId` | *(dal portale Azure)* | Solo se si usa l'accesso con account Microsoft. Il ClientId è quello dell'**app API** — vedi la [guida ad Azure](../autenticazione/azure-app-registration.md) |

**Per usare PostgreSQL** al posto di SQL Server, due variabili, dopo averlo riattivato nel template: oggi è [dormiente](../progetto/ciclo-di-lavoro.md#il-database-solo-sql-server) e le sue migration sono ferme alla 9.3.1.

```bash
Database__Provider=PostgreSQL
ConnectionStrings__PostgreSQL="Host=…;Database=…;Username=…;Password=…;SSL Mode=Require"
```

Le migration si applicano da sole al primo avvio. Vedi
[Infrastruttura](../infrastructure/panoramica.md).

> ⚠️ **Attenzione ai connection pooler.** `MigrateAsync` crea il database se non esiste, ma solo dove
> l'utente ha il permesso di farlo. Dietro un pooler — Neon, per esempio, che espone host `*-pooler`
> — la `CREATE DATABASE` non è consentita e il login viene rifiutato con `08P01 database does not
> exist`. In quel caso il database va creato a monte, prima del primo deploy.

Swagger UI e lo schema OpenAPI fuori da `Development` non ci sono: per averli anche su Render,
`OpenApi__Enabled=true`.

### Indirizzo del client e limite dei login

Il backend limita i tentativi **per indirizzo del client**: 10 login con password sbagliata ogni 15
minuti, 5 errori del frontend al minuto. Su Render, però, ogni richiesta arriva dal proxy di Render
(lo dice Render stesso: *"your app sees the proxy's IP by default"*), e l'indirizzo vero sta in
un'intestazione che l'API legge solo se configurata (vedi
[Configurazione](../progetto/configurazione.md#forwardedheaders)).

**Senza configurazione, tutti gli utenti hanno lo stesso indirizzo e condividono un solo limite.**
Dieci password sbagliate in 15 minuti, di chiunque, bloccano il login con password **di tutti** per
il resto dei 15 minuti (429); anche gli errori del frontend si fermano a 5 al minuto per tutta
l'app, e il registro di audit scrive per tutti l'indirizzo del proxy. Fino alla 6.1.0 il problema non
si vedeva perché l'API accettava `X-Forwarded-For` da chiunque, anche quello inventato da un
attaccante per aggirare il limite: la 7.0.0 ha chiuso quel buco, e da lì la configurazione serve.

Render non pubblica gli indirizzi dei suoi proxy, quindi non si possono elencare in `KnownProxies`,
e su Render `X-Forwarded-For` conserva ciò che il client scrive: fidarsi di quello rimetterebbe in
mano all'attaccante il limite. Davanti a Render c'è Cloudflare, che scrive `CF-Connecting-IP`
**sovrascrivendo** quella mandata dal client. La configurazione è quindi:

```bash
ForwardedHeaders__Enabled=true
ForwardedHeaders__TrustAllProxies=true
ForwardedHeaders__ForwardedForHeader=CF-Connecting-IP
```

`TrustAllProxies` va bene solo perché `CF-Connecting-IP` lo riscrive sempre il proxy: con
`X-Forwarded-For` sarebbe un errore.

> **Da verificare dopo il deploy.** È la soluzione proposta, non ancora provata su un deploy vero.
> Due prove: undici login sbagliati di fila, ognuno con un `CF-Connecting-IP` inventato diverso,
> devono dare **429 all'undicesimo** (vuol dire che il valore inventato viene ignorato); due persone
> da due reti diverse non devono bloccarsi a vicenda.
>
> ```bash
> for i in $(seq 1 11); do
>   curl -s -o /dev/null -w "%{http_code}\n" -X POST https://<progetto>-backend.onrender.com/api/auth/login \
>     -H "Content-Type: application/json" -H "CF-Connecting-IP: 203.0.113.$i" \
>     -d '{"username":"prova","password":"sbagliata"}'
> done
> ```

## 2. Frontend — Static Site

**New → Static Site**, stesso repository:

| Campo | Valore |
|---|---|
| Name | `<progetto>-frontend` |
| Root Directory | `apps/frontend` |
| Build Command | `pnpm install && pnpm run build` |
| Publish Directory | `dist` |

Per far usare pnpm a Render serve la variabile `ENABLE_PNPM=true`. In alternativa si può usare npm,
con `npm install && npm run build`.

### Variabili d'ambiente

| Variabile | Valore |
|---|---|
| `NODE_VERSION` | `26` |
| `VITE_API_BASE_URL` | `https://<progetto>-backend.onrender.com` |
| `VITE_AUTH_STRATEGY` | `jwt`, `msal` oppure `windows` |
| `VITE_APP_ACCESS_MODE` | `public` o `private` |
| `VITE_LIST_PAGING` | Facoltativa: `pagination` per le liste a pagine. Senza, vale `apps/frontend/.env`, di base `infinite` |
| `VITE_MSAL_CLIENT_ID` · `VITE_MSAL_TENANT_ID` · `VITE_MSAL_API_CLIENT_ID` | Solo con `msal` |

`NODE_VERSION` sceglie la versione di Node e vale prima di ogni altra indicazione. Senza, Render usa
la sua di default, che per i servizi creati dal 21 ottobre 2026 è la 24.22.1: il template è
verificato su Node 26.

> **`VITE_AUTH_STRATEGY=windows` non ha senso su un hosting pubblico.** L'autenticazione integrata
> richiede che il browser possa negoziare Kerberos/NTLM con il server, cioè una rete aziendale
> Windows: è la strategia per i deploy intranet, non per Render.

Due avvertenze che costano tempo:

> **`VITE_API_BASE_URL` punta al BACKEND**, non al frontend. È l'errore più facile da fare, e il
> sintomo è una pagina che si carica ma non mostra dati.

> **Le variabili `VITE_*` sono iniettate al momento del build**, non a runtime. Cambiarle in
> dashboard non basta: bisogna rifare il build (*Manual Deploy → Clear build cache & deploy*).

Le variabili impostate nella dashboard di Render **hanno la precedenza** su un eventuale
`.env.production` committato nel repository.

### Il routing della SPA

Vue Router usa la history mode: ogni URL profondo (`/users/42`) deve servire `index.html`,
altrimenti un refresh della pagina restituisce 404.

Non serve configurare nulla: il file `apps/frontend/public/_redirects` contiene già la regola, e
Render la applica.

```
/* /index.html 200
```

(Se un domani sparisse, l'equivalente da dashboard è *Redirects/Rewrites*: source `/*`, destination
`/index.html`, action **Rewrite**.)

## 3. CORS

Il backend accetta richieste solo dalle origin dichiarate. In `appsettings.Production.json` c'è già
un valore, sovrascrivibile con `Cors__AllowedOrigins__0`.

```json
{
  "Cors": {
    "AllowedOrigins": [ "https://mioprogetto-frontend.onrender.com" ]
  }
}
```

L'URL deve corrispondere **esattamente**: protocollo incluso, **senza** barra finale.

```
✅ https://mioprogetto-frontend.onrender.com
❌ https://mioprogetto-frontend.onrender.com/
❌ http://mioprogetto-frontend.onrender.com
```

La policy abilita `AllowCredentials`, senza il quale il cookie del refresh token non viaggerebbe.
In sviluppo, invece, il backend accetta qualunque porta su `localhost`.

## 4. Segreti

**Nessun segreto nei file versionati.** Le connection string e i secret in `appsettings.json` sono
volutamente **vuoti**: i valori arrivano da `appsettings.local.json` (in `.gitignore`) in sviluppo e
dalle variabili d'ambiente in produzione.

Da tenere solo nell'ambiente: `ConnectionStrings__SqlServer` (o `__PostgreSQL`), `Auth__Jwt__Secret`,
`Seed__AdminPassword`.

> Se in passato una credenziale è finita in un commit, **non basta toglierla dal file**: resta nella
> history di Git. Va **ruotata** (password del database cambiata, secret rigenerato) e, se il
> repository è pubblico, va valutata la riscrittura della history con `git filter-repo` o BFG.

I ClientId e i TenantId di Azure, invece, **non sono segreti**: sono identificativi pubblici, presenti
nel bundle del frontend. Non serve nasconderli — serve solo non confonderli fra loro.

## 5. Deploy automatico

Collegato il repository, Render ridistribuisce a ogni push sul branch configurato (`main`).
Si disattiva da *Settings → Build & Deploy → Auto-Deploy*.

## 6. Observability

Il backend è instrumentato con OpenTelemetry, ma in produzione la telemetria è **spenta** finché
non si sceglie una destinazione.

**Con `include_grafana`** la destinazione è già nel progetto: cinque *Private Service* di tipo
Docker (Collector, Prometheus, Loki, Tempo e Grafana), ognuno con la sua cartella di
`observability/` come *Root Directory* e un disco per i dati (piani a pagamento). Al backend si
aggiungono `Telemetry__Endpoint=http://<collector>:4317`, `Grafana__Url=http://<grafana>:3000` e
`Grafana__Jwt__PrivateKeyFile=/etc/secrets/grafana-jwt-private.pem`, con la chiave privata come
*Secret File*; la pubblica va a Grafana. La tabella completa delle variabili è in
`observability/README.md` del progetto, e il quadro in [Observability](observability.md#in-produzione).

**Senza `include_grafana`** si sceglie un collector esterno e si aggiunge una variabile d'ambiente
al servizio, in *Environment*, senza ricompilare:

| Variabile | Valore |
|---|---|
| `Telemetry__Endpoint` | l'endpoint OTLP del collector (Grafana Cloud, un Tempo self-hosted, …) |
| `Telemetry__ServiceName` | il nome con cui il servizio appare, es. `NomeProgetto.Api` |
| `Telemetry__SampleRatio` | `0.1` campiona il 10% delle tracce; omessa le esporta tutte |

Se il collector richiede autenticazione — Grafana Cloud lo fa — la credenziale viaggia in
`OTEL_EXPORTER_OTLP_HEADERS`, che l'SDK legge da sé. È un segreto: va trattata come
`Auth__Jwt__Secret`.

Con la telemetria attiva, una richiesta lenta si legge come un albero — chiamata HTTP, comando
MediatR, query SQL — invece che come una riga di log con un tempo complessivo. Vedi
[Observability](observability.md).

## 7. Diagnostica

**Il backend non parte.**
Guarda i log (*Logs*). Le cause tipiche falliscono tutte all'avvio con un messaggio esplicito:
`Auth__Jwt__Secret` mancante, di esempio o più corto di 32 caratteri, connection string mancante, `Database__Provider` con un valore non
ammesso (i soli ammessi sono `SqlServer` e `PostgreSQL`). Se il database è esterno a Render,
controlla che il firewall consenta le connessioni in ingresso da Render.

**Il backend parte ma ogni chiamata dà 500.**
Controlla che le migration esistano nel repository: se il progetto è stato generato e nessuno ha mai
eseguito `migrations add`, lo schema non viene creato e ogni query fallisce. Vedi
[Generare e aggiornare](../progetto/generazione.md).

**Il frontend è bianco, o non carica i dati.**
Quasi sempre `VITE_API_BASE_URL` sbagliata o non ri-buildata. Controlla anche che la rewrite verso
`index.html` sia attiva.

**Errori CORS.**
`Cors__AllowedOrigins__0` non coincide *esattamente* con l'URL del frontend.

**Non resto connesso / il refresh fallisce.**
Frontend e backend sono su due origin diverse, quindi il cookie del refresh token è cross-site: deve
essere `SameSite=None; Secure`, e quindi la connessione **deve** essere HTTPS. Vedi
[Autenticazione](../autenticazione/autenticazione.md#il-cookie-e-il-samesite).

**Non riesco ad accedere la prima volta.**
L'utente `admin` viene creato dal seed con la password di `Seed__AdminPassword`. Se la variabile non
era impostata al primo avvio, la password è casuale e non recuperabile: il modo più rapido è
svuotare il database e ripartire con la variabile valorizzata — il seed gira solo su database vuoto.

**Il login con password risponde 429 a tutti, anche a chi non ha sbagliato.**
Mancano le variabili `ForwardedHeaders__*`: tutti gli utenti hanno l'indirizzo del proxy e
condividono il limite di dieci tentativi ogni 15 minuti. Vedi
[Indirizzo del client e limite dei login](#indirizzo-del-client-e-limite-dei-login).

**La prima richiesta dopo un po' di inattività va in timeout.**
È il piano gratuito: i servizi vanno in sleep dopo 15 minuti e il risveglio richiede 30–60 secondi.
Il frontend lo gestisce già — mostra un avviso mentre il backend si sveglia, invece di sembrare
rotto. Per eliminare il problema serve un piano a pagamento, oppure un ping periodico che tenga
sveglio il servizio.
