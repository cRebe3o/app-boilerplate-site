# Infrastruttura — panoramica

L'impianto tecnico che un progetto generato ha già montato: dove finiscono i dati, come attraversa
il sistema una richiesta, che cosa succede all'avvio. È la parte che non si riscrive per ogni
progetto, ed è la ragione per cui il template esiste.

## In una frase

> **PostgreSQL è dormiente.** Dal 16 dicembre 2026 si sviluppa e si generano migration solo per SQL
> Server. Il supporto a PostgreSQL resta nel codice, con le migration ferme alla 9.3.1, pronto da
> riattivare; Copier non lo offre più alla generazione. Vedi [Il database: solo SQL Server](../progetto/ciclo-di-lavoro.md#il-database-solo-sql-server).

L'applicazione salva i propri dati su **SQL Server** oppure su **PostgreSQL**, tramite **Entity
Framework Core**: la scelta si fa in configurazione, senza modificare una riga di codice
applicativo.

| Provider | Come | Note |
|---|---|---|
| **SQL Server** | EF Core (`Microsoft.EntityFrameworkCore.SqlServer`) | Default se `Database:Provider` non è specificato |
| **PostgreSQL** | EF Core (`Npgsql.EntityFrameworkCore.PostgreSQL`) | Si attiva con `Database:Provider=PostgreSQL` |

Un valore diverso da `SqlServer` o `PostgreSQL` fa fallire l'avvio con un messaggio esplicito: un
errore di configurazione deve fermarsi subito, non a metà di una richiesta.

## Perché due provider SQL

- **Flessibilità di installazione.** Molte organizzazioni sono standardizzate su SQL Server — DBA,
  backup, procedure di ripristino, competenze. Altre, soprattutto in cloud e in hosting a basso
  costo, hanno PostgreSQL. Poter installare l'applicazione in entrambi i mondi elimina un ostacolo
  che non è tecnico ma organizzativo.
- **Libertà di hosting.** SQL Server on-premise oggi, Postgres gestito su Render o Azure domani,
  senza riscrivere nulla.
- **Costo quasi nullo.** I due provider condividono **lo stesso identico modello EF Core**: cambia
  solo il driver e il set di migration. Non ci sono due implementazioni da mantenere in parallelo.

Per un template è un requisito quasi obbligato: il provider giusto non lo decide chi scrive il
boilerplate, lo decide il cliente del progetto che ne nascerà.

## Come si sceglie

La variabile `db_provider` risposta alla generazione imposta il valore iniziale, ma resta una
normale voce di configurazione:

```json
{
  "Database": { "Provider": "SqlServer" },
  "ConnectionStrings": {
    "SqlServer": "Server=.;Database=MioProgetto;Trusted_Connection=True;TrustServerCertificate=True",
    "PostgreSQL": "Host=localhost;Database=mioprogetto;Username=postgres;Password=postgres"
  }
}
```

| Valore di `Database:Provider` | Effetto |
|---|---|
| `SqlServer` | SQL Server via EF Core |
| `PostgreSQL` | PostgreSQL via EF Core (Npgsql) |
| *chiave assente* | Default `SqlServer` |
| *qualsiasi altro valore* | Errore esplicito **all'avvio**, con i valori ammessi nel messaggio |

In sviluppo i segreti vanno in `appsettings.local.json` (gitignored), che vince su
`appsettings.json`. In produzione non si toccano i file: si usano le variabili d'ambiente, dove il
doppio underscore separa le sezioni. Una variabile d'ambiente vince su tutto.

```bash
Database__Provider=PostgreSQL
ConnectionStrings__PostgreSQL="Host=…;Database=mioprogetto;Username=…;Password=…;SSL Mode=Require"
```

## Che cosa non cambia fra i due provider

Cambiando provider non cambia **niente di visibile**:

- **Le funzionalità**: accesso, utenti e permessi, audit, configurazione, monitoraggio.
- **Le API e il frontend**: gli identificativi sono **numeri interi** su entrambi; il frontend non sa
  quale database ci sia sotto, e non deve saperlo.
- **Le regole sul seed**: i dati iniziali vengono creati **solo se il database è vuoto** (basta che
  esista un solo ruolo perché il seeder esca subito). Mai una cancellazione, mai un reseed automatico.
- **L'audit**: ogni scrittura produce lo stesso record, con gli snapshot prima/dopo in JSON.

## Come funziona, in parole semplici

```
   Handler (AppDemo.Application)
            │
            │  dipende solo da astrazioni:
            │  I*Repository + IUnitOfWork   (comandi)
            │  IReadDbContext + IQueryExecutor (query)
            ▼
   ─────────────────────────────────  confine Application / Infrastructure
            │
   Repository / IReadDbContext (AppDemo.Infrastructure)
            │
            ▼
   AppDbContext (abstract, provider-agnostico)
   tutto il model config vive qui
            │
  ┌─────────┴─────────┐
  ▼                   ▼
SqlServerAppDbContext   PostgresAppDbContext
  (derivata vuota)        (derivata vuota)
  │                   │
Migrations/SqlServer  Migrations/Postgres
  │                   │
  ▼                   ▼
SQL Server          PostgreSQL
```

1. **Un solo modello dati.** Gli aggregati in `AppDemo.Domain` valgono per entrambi i provider; la
   mappatura vive nelle `IEntityTypeConfiguration` di `Infrastructure/Persistence/Configurations/`.
2. **Un solo `AppDbContext`.** È `abstract` e applica **tutta** la configurazione del modello.
3. **Due derivate vuote.** `SqlServerAppDbContext` e `PostgresAppDbContext` non aggiungono nulla:
   esistono **solo** per separare i due set di migration (è il pattern Microsoft "migrations with
   multiple providers").
4. **Uno switch all'avvio.** `AddDatabase` legge `Database:Provider` e registra la derivata giusta
   dietro il tipo `AppDbContext`.

Chi scrive un handler non vede niente di tutto questo: dipende da un repository o da
`IReadDbContext`, e non sa quale dei due provider stia girando — né che ci sia EF Core sotto.

## La pipeline di una richiesta

La persistenza è metà del quadro. L'altra metà è il percorso che ogni richiesta compie, uguale per
tutte le feature:

```
HTTP
 │
 ├─ UseForwardedHeaders     IP e schema reali del client, solo dai proxy configurati
 ├─ UseCors                 preflight OPTIONS
 ├─ ExceptionHandling       ogni eccezione → ProblemDetails (RFC 7807)
 ├─ RateLimiter             partizionato per IP
 ├─ RequestLocalization     Accept-Language → it | en
 ├─ Authentication          JWT Bearer (+ Negotiate su /windows-login)
 └─ Authorization           policy sui claim "permissions"
      │
      ▼
   Endpoint (solo routing)  →  IMediator.Send(comando)
                                   │
                                   ├─ LoggingBehavior      durata ed esito
                                   ├─ ValidationBehavior   FluentValidation → 400
                                   └─ Handler              orchestrazione
                                        │
                                        ├─ repository / IReadDbContext   (astrazioni)
                                        ├─ aggregato di dominio          (la decisione)
                                        └─ IUnitOfWork.SaveChangesAsync()
                                                 │
                                                 └─ commit → eventi di dominio
```

Le quattro regole che discendono da questo schema, e che valgono per ogni feature aggiunta dopo:

- **Gli handler non vedono mai `AppDbContext`.** Dipendono da astrazioni: `I{Aggregato}Repository` +
  `IUnitOfWork` per i comandi, `IReadDbContext` + `IQueryExecutor` per le query.
- **Gli endpoint non contengono logica.** Instradano e dichiarano il permesso richiesto.
- **I validator non si invocano.** Il `ValidationBehavior` li trova da sé: se la validazione
  fallisce, l'handler non viene mai raggiunto.
- **Le eccezioni non si catturano negli handler.** Si lancia `NotFoundException`,
  `ConflictException` e simili; il middleware le traduce in risposte HTTP coerenti.

## L'avvio

| Passo | Che cosa succede |
|---|---|
| **Schema** | `Database.MigrateAsync()` applica le migration mancanti del provider attivo e crea il database se non esiste. Mai `EnsureCreated`, mai drop |
| **Seed** | `SeedAsync(isDevelopment)`: popola **solo uno store vuoto**. Se esiste anche un solo ruolo aggiunge soltanto i permessi nuovi e, in `Development`, riporta l'admin alle credenziali della configurazione |

Il seed crea i 18 permessi di sistema, quattro ruoli (`SuperAdmin`, `Admin`, `Viewer`, `Custom`),
due gruppi e gli utenti iniziali. Gira **dentro una transazione**: senza, un'interruzione a metà
lascerebbe dati parziali che il gate al riavvio non riconoscerebbe come "database già popolato".

> **Regola operativa**: non esiste wipe né reseed automatico. Per ripartire da zero il database si
> droppa a mano.

## Che cosa cambia per chi sviluppa

**Gli handler non vedono EF Core.** I comandi passano dai repository, le query da `IReadDbContext`:

```csharp
// Comando — l'aggregato si carica intero, si modifica, si salva.
var contract = await contracts.GetByIdAsync(request.Id, ct)
    ?? throw new NotFoundException(ErrorCode.RentalContractNotFound, $"Rental contract {request.Id} not found.", ("id", request.Id));

contract.Confirm(clock.UtcNow);
await unitOfWork.SaveChangesAsync(ct);
```

```csharp
// Query — IQueryable componibile, proiettato direttamente sul response record.
var items = await executor.ToListAsync(
    db.Groups.Select(g => new GroupResponse(g.Id, g.Name, g.Description)), ct);
```

Il perché di questa asimmetria è in [Comandi e query](../architettura/comandi-e-query.md).

**Una nuova entità richiede una migration**, SQL Server: quelle Postgres restano ferme. Vivono in
`<Progetto>.Infrastructure`, ma il comando ha bisogno di `<Progetto>.Api` come startup project
(è lì la configurazione):

```bash
cd apps/backend/<Progetto>.Api

dotnet dotnet-ef migrations add <Nome>   --project ../<Progetto>.Infrastructure/<Progetto>.Infrastructure.csproj   --startup-project <Progetto>.Api.csproj   --context SqlServerAppDbContext --output-dir Persistence/Migrations/SqlServer
```

Il percorso completo, passo per passo, è nella pagina
[Aggiungere una feature](../guide/nuova-feature.md).

La regola da non violare mai: **il codice resta portabile**. Ogni query LINQ deve essere traducibile
anche su PostgreSQL, niente SQL scritto a mano né tipi o funzioni specifici di SQL Server: è ciò che
tiene PostgreSQL riattivabile.
Le uniche query provider-specifiche ammesse sono le due implementazioni di
`IDatabaseStatsProvider` in `Infrastructure/Services/`, una per provider, dietro l'interfaccia.

⚠️ **Trappola nota**: `Contains` su stringa è **case-insensitive su SQL Server** (per la collation
di default) e **case-sensitive su PostgreSQL**. Per questo l'username di login si salva in minuscolo
e si confronta con input già normalizzato.

## Domande frequenti

**Posso usare i due database contemporaneamente?**
No. Un'istanza dell'applicazione usa un solo provider; lo switch è globale, non per entità.
Istanze diverse possono usare provider diversi.

**Posso passare a PostgreSQL?**
Il codice lo supporta ancora, ma oggi no senza riattivarlo: le migration Postgres sono ferme alla
9.3.1, e lo schema non avrebbe le tabelle aggiunte dopo. La procedura è nel template,
`docs/riattivare-postgresql.md`: una migration iniziale nuova dal modello di oggi, poi le verifiche.

**Posso migrare i dati da SQL Server a PostgreSQL, o viceversa?**
Non con gli strumenti inclusi. Lo schema è equivalente sui due provider, quindi un export/import è
fattibile, ma è un lavoro a sé.

**Serve creare lo schema a mano?**
No. La migration `InitialCreate` dell'impianto è inclusa nel template;
quelle del tuo dominio le generi tu, per SQL Server (vedi
[Generare e aggiornare](../progetto/generazione.md)). Tutte si applicano da sole all'avvio con
`MigrateAsync()`, che crea anche il database se non esiste.

**`MigrateAsync` crea sempre il database?**
Solo dove l'utente ha il permesso di farlo. Dietro un connection pooler — Neon, per esempio, che
espone host `*-pooler` — la `CREATE DATABASE` non è consentita e il login viene rifiutato: in quel
caso il database va creato a monte.

## Approfondimenti

- **[Clean Architecture](../architettura/clean-architecture.md)** — i quattro layer e la regola delle dipendenze
- **[Comandi e query](../architettura/comandi-e-query.md)** — repository, unit of work, `IReadDbContext`
- **[Architettura](architettura.md)** — il modello EF, lo schema relazionale, i due set di migration
- **[Implementazione](implementazione.md)** — il codice: switch, `AppDbContext`, pipeline, handler, seed
- **[Decisioni](decisioni.md)** — perché la chiave primaria è `int`, perché i repository solo sulle scritture
