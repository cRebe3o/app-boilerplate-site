# Aggiungere una feature

Il percorso completo per portare una nuova entità dal database fino alla pagina, attraversando tutti
i punti in cui il progetto chiede qualcosa di specifico.

È l'operazione più frequente in un progetto generato: il template porta l'impianto, il dominio lo
aggiungi tu, e lo aggiungi sempre così.

**L'esempio è un'entità `Category`**: una lookup piatta — descrizione italiana, descrizione inglese,
ordinamento — cioè il caso più semplice e il più facile da adattare. Non esiste nel template: è il
tipo di entità che il tuo progetto aggiungerà per primo. Le feature già presenti (`Groups`, `Roles`,
`Users`) seguono esattamente questa forma e si possono aprire per confronto.

> **Scorciatoia.** Le [skill Claude](../claude/skill.md) incluse nel progetto scaffoldano tutti i
> passaggi che seguono — `db-entity` per l'entità e le migration, `backend-slice` per le
> slice, `vue-feature` per il frontend, o `/new-feature Category` per l'intero giro. Questa pagina
> descrive *che cosa* producono e perché, che è ciò che serve per rivederne l'output.

## La regola che governa tutto

> **Una modifica al modello richiede due migration, una per provider.** L'applicazione gira su
> SQL Server **o** PostgreSQL: se la migration di uno dei due manca, su quel provider lo schema
> resta indietro e l'applicazione fallisce alla prima query sulla tabella nuova.

L'altra faccia della stessa regola: **ogni query LINQ deve essere traducibile da entrambi i
provider**. Il caso concreto da ricordare è `Contains` su stringa, case-insensitive su SQL Server e
case-sensitive su PostgreSQL.

## La mappa

| # | File | Che cos'è |
|---|---|---|
| 1 | `<Progetto>.Domain/Catalog/Category.cs` | L'entità di dominio |
| 2 | `<Progetto>.Infrastructure/Persistence/Configurations/CategoryConfiguration.cs` | La mappatura: tabella, colonne, indici |
| 3 | `Persistence/Migrations/SqlServer/` + `.../Postgres/` | **Due** migration |
| 4 | `<Progetto>.Application/Abstractions/Persistence/ICategoryRepository.cs` + implementazione | L'accesso in scrittura |
| 5 | `<Progetto>.Application/Categories/GetCategories/` | La query |
| 6 | `<Progetto>.Application/Categories/CreateCategory/` | Il comando, con validazione |
| 7 | `<Progetto>.Application/Categories/UpdateCategory/`, `DeleteCategory/` | Modifica e cancellazione |
| 8 | `<Progetto>.Api/Endpoints/CategoryEndpoints.cs` + `Extensions/EndpointExtensions.cs` | Le rotte |
| 9 | `Infrastructure/Persistence/Seed/DataSeeder.cs` | I permessi |
| 10-12 | `pnpm gen:api` → `types/api.types.ts` → `services/` → `stores/` → `pages/` → `router/`, `sections.config.ts`, `locales/` | Il frontend |

L'ordine non è casuale: si va **dal centro verso l'esterno**, come le dipendenze. Prima il dominio,
che non dipende da niente; per ultimo il guscio HTTP, che dipende da tutto.

---

# Backend

## 1. L'entità di dominio

`Category` è una lookup piatta: non ha invarianti complessi, quindi resta semplice. Ma **la forma è
quella di ogni aggregato**, perché è ciò che rende impossibile costruirla in uno stato sbagliato.

```csharp
// <Progetto>.Domain/Catalog/Category.cs
public class Category : AggregateRoot, ITimestamped
{
    public const int MaxDescriptionLength = 256;

    public string DescIt { get; private set; } = string.Empty;
    public string DescEn { get; private set; } = string.Empty;
    public int Order { get; private set; }

    // Li scrive TimestampInterceptor: il tempo non è un dato di dominio.
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    /// <summary>Costruttore per EF Core. Non usarlo nel codice applicativo.</summary>
    private Category() { }

    /// <summary>Unica porta di costruzione: se hai l'oggetto, i valori sono validi.</summary>
    public static Category Create(string descIt, string descEn, int order) =>
        new()
        {
            DescIt = EnsureDescription(descIt, nameof(descIt)),
            DescEn = EnsureDescription(descEn, nameof(descEn)),
            Order = order,
        };

    public void Update(string descIt, string descEn, int order)
    {
        DescIt = EnsureDescription(descIt, nameof(descIt));
        DescEn = EnsureDescription(descEn, nameof(descEn));
        Order = order;
    }

    private static string EnsureDescription(string value, string field)
    {
        var trimmed = (value ?? string.Empty).Trim();

        if (trimmed.Length == 0)
            throw new InvariantViolationException(ErrorCode.CategoryDescriptionRequired,
                $"Description ({field}) is required.", ("field", field));
        if (trimmed.Length > MaxDescriptionLength)
            throw new InvariantViolationException(ErrorCode.CategoryDescriptionTooLong,
                $"Description too long (max {MaxDescriptionLength} characters).", ("max", MaxDescriptionLength));

        return trimmed;
    }
}
```

Le regole, tutte non negoziabili:

- **Estende `AggregateRoot`** (o `Entity` se non è una radice): `Id` arriva da lì, `int` identity,
  con setter `protected`.
- **Setter privati** e **factory method** come unica porta di costruzione. I test di architettura
  fanno fallire la build se trovano un setter pubblico.
- **Costruttore privato senza parametri** per EF, che materializza senza passare dal factory.
- **`ITimestamped`** se ha `CreatedAt`/`UpdatedAt`: sono le uniche proprietà con setter pubblico
  ammesse, perché le scrive `TimestampInterceptor`.
- **Nessun attributo di persistenza**, nessun `using` di EF Core: il dominio non sa che esiste un
  database.

> **Quanta logica mettere qui?** Per una lookup, questa. Se l'entità avesse regole vere — stati con
> transizioni, valori con formati, regole che attraversano altre entità — il posto giusto per
> ciascuna è descritto in [Dove mettere la logica](../architettura/dove-mettere-la-logica.md).

## 2. La tabella

La mappatura non sta più in un `OnModelCreating` centrale: ogni entità ha la propria
configuration, raccolta automaticamente.

```csharp
// <Progetto>.Infrastructure/Persistence/Configurations/CategoryConfiguration.cs
public class CategoryConfiguration : IEntityTypeConfiguration<Category>
{
    public void Configure(EntityTypeBuilder<Category> e)
    {
        e.ToTable("Categories");

        e.Property(x => x.DescIt).HasMaxLength(Category.MaxDescriptionLength).IsRequired();
        e.Property(x => x.DescEn).HasMaxLength(Category.MaxDescriptionLength).IsRequired();

        e.HasIndex(x => x.Order);
    }
}
```

Non c'è nessun file da toccare per registrarla: `ApplyConfigurationsFromAssembly` la trova da sé.
`HasKey` non serve — EF riconosce `Id` per convenzione e lo rende identity su entrambi i provider.

**Ogni colonna stringa va dimensionata.** Senza `HasMaxLength` EF genera `nvarchar(max)` (SQL Server)
o `text` (Postgres): pessimo per indici e storage, e su SQL Server un indice unique non è nemmeno
ammesso su `nvarchar(max)`.

Le lunghezze si prendono dalle costanti del dominio (`Category.MaxDescriptionLength`), così il
vincolo del database e quello dell'aggregato non possono divergere.

Se l'entità avesse una **FK** verso un'altra, andrebbe dichiarata con `Restrict`, mai `Cascade`:

```csharp
e.HasOne<Parent>().WithMany().HasForeignKey(x => x.ParentId)
    .OnDelete(DeleteBehavior.Restrict);
```

`Cascade` qui sarebbe pericoloso: cancellare una categoria cancellerebbe tutto ciò che la usa.

> **I value object** si mappano con `OwnsOne` (per i tipi composti come `Money` o un periodo) o
> con una conversione (per quelli che avvolgono un solo valore, come `Username`). Nel template
> l'esempio è `UserConfiguration`; per i tipi composti, le configuration della sezione Noleggi di
> `app-demo`. Un composto senza indici può usare `ComplexProperty`, come `SystemConfigConfiguration`:
> ogni proprietà in sola lettura va dichiarata nel mapping, anche se il nome della colonna non cambia,
> altrimenti il primo uso del DbContext fallisce con `No suitable constructor`.

## 3. Le due migration

```bash
cd apps/backend/<Progetto>.Api

dotnet dotnet-ef migrations add AddCategories \
  --project ../<Progetto>.Infrastructure/<Progetto>.Infrastructure.csproj \
  --startup-project <Progetto>.Api.csproj \
  --context SqlServerAppDbContext --output-dir Persistence/Migrations/SqlServer

dotnet dotnet-ef migrations add AddCategories \
  --project ../<Progetto>.Infrastructure/<Progetto>.Infrastructure.csproj \
  --startup-project <Progetto>.Api.csproj \
  --context PostgresAppDbContext  --output-dir Persistence/Migrations/Postgres
```

Le migration vivono in `<Progetto>.Infrastructure`, ma il comando ha bisogno di `<Progetto>.Api`
come startup project: è lì la configurazione. Il `--context` seleziona quale delle due derivate
usare, e quindi in quale cartella finisce la migration. Si applicano da sole all'avvio
(`MigrateAsync`).

> **Mai modificare una migration già committata**: una correzione è una migration nuova.

## 4. Il repository

I **comandi** non vedono EF Core: passano da un repository, dichiarato in `Application` e
implementato in `Infrastructure`. Le **query** non ne hanno bisogno — usano `IReadDbContext`.

```csharp
// <Progetto>.Application/Abstractions/Persistence/ICategoryRepository.cs
public interface ICategoryRepository
{
    Task<Category?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<bool> ExistsByDescriptionAsync(string descIt, int? excludingId = null, CancellationToken ct = default);

    void Add(Category category);
    void Remove(Category category);
}
```

```csharp
// <Progetto>.Infrastructure/Persistence/Repositories/CategoryRepository.cs
public sealed class CategoryRepository(AppDbContext db, AuditSnapshotTracker tracker) : ICategoryRepository
{
    public async Task<Category?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        var category = await db.Set<Category>().FirstOrDefaultAsync(x => x.Id == id, ct);
        tracker.Capture(category);   // snapshot "Before" per l'audit
        return category;
    }

    public Task<bool> ExistsByDescriptionAsync(string descIt, int? excludingId = null, CancellationToken ct = default) =>
        db.Set<Category>().AnyAsync(x => x.DescIt == descIt && x.Id != excludingId, ct);

    public void Add(Category category) => db.Add(category);
    public void Remove(Category category) => db.Remove(category);
}
```

Poi la registrazione, in `Infrastructure/DependencyInjection.cs`:

```csharp
services.AddScoped<ICategoryRepository, CategoryRepository>();
```

Due punti che contano:

- **`Add`/`Remove` non salvano**: registrano l'intenzione. Il commit è di `IUnitOfWork`.
- **`tracker.Capture(...)`** in ogni metodo che carica un'entità *per modificarla*: è ciò che
  permette all'audit di avere lo snapshot *prima*. Dimenticarlo non rompe niente in modo visibile —
  l'audit avrà solo un `Before` vuoto.

## 5. La query

Una slice è fatta di quattro file al massimo — richiesta, handler, validatore, risposta — nella
stessa cartella. Per una lettura ne bastano tre.

```csharp
// <Progetto>.Application/Categories/Common/CategoryResponse.cs
public record CategoryResponse(
    int Id, string DescIt, string DescEn, int Order,
    DateTime CreatedAt, DateTime UpdatedAt);

// <Progetto>.Application/Categories/GetCategories/GetCategoriesQuery.cs
public record GetCategoriesQuery : IRequest<List<CategoryResponse>>;

// <Progetto>.Application/Categories/GetCategories/GetCategoriesHandler.cs
public class GetCategoriesHandler(IReadDbContext db, IQueryExecutor executor)
    : IRequestHandler<GetCategoriesQuery, List<CategoryResponse>>
{
    public Task<List<CategoryResponse>> Handle(GetCategoriesQuery request, CancellationToken ct) =>
        executor.ToListAsync(
            db.Categories
                .OrderBy(x => x.Order)
                .Select(x => new CategoryResponse(
                    x.Id, x.DescIt, x.DescEn, x.Order, x.CreatedAt, x.UpdatedAt)),
            ct);
}
```

Perché la nuova entità compaia su `db.Categories`, va aggiunta a `IReadDbContext` e alla sua
implementazione in `AppDbContext`:

```csharp
// Application/Abstractions/Persistence/IReadDbContext.cs
IQueryable<Category> Categories { get; }

// Infrastructure/Persistence/AppDbContext.cs
IQueryable<Category> IReadDbContext.Categories => Set<Category>().AsNoTracking();
```

Tre cose da notare:

- Le response sono **`record` immutabili**, e l'`Id` esce come **`int`**.
- La `Select` proietta **direttamente** sul response: EF genera una `SELECT` con le sole colonne
  necessarie. Niente entità intermedie, niente mapping a mano.
- L'esecuzione passa da **`IQueryExecutor`**, non da `ToListAsync` diretto: è ciò che rende
  l'handler eseguibile in un test unitario con un `IQueryable` in memoria.

L'handler non va registrato da nessuna parte: MediatR lo scopre da sé nell'assembly.

## 6. Il comando

```csharp
// <Progetto>.Application/Categories/CreateCategory/CreateCategoryCommand.cs
public record CreateCategoryCommand(string DescIt, string DescEn, int Order) : IRequest<CreateCategoryResponse>;

// .../CreateCategoryResponse.cs
public record CreateCategoryResponse(int Id);

// .../CreateCategoryValidator.cs
public class CreateCategoryValidator : AbstractValidator<CreateCategoryCommand>
{
    public CreateCategoryValidator()
    {
        RuleFor(x => x.DescIt).NotEmpty().MaximumLength(Category.MaxDescriptionLength);
        RuleFor(x => x.DescEn).NotEmpty().MaximumLength(Category.MaxDescriptionLength);
    }
}
```

Il validatore **non va invocato**: il `ValidationBehavior` della pipeline MediatR lo trova da sé e,
se fallisce, la richiesta non arriva mai all'handler — il middleware restituisce `400` con
ProblemDetails.

Non è nemmeno facoltativo: un comando con dati oltre all'id senza validator fa fallire
`CommandValidationTests`. Il comando di modifica ha le stesse regole della creazione (sui campi di
`Body`), così un nome vuoto o troppo lungo non passa nemmeno da lì.

Il validatore controlla la **forma** dell'input; il dominio garantisce la **regola**. La
sovrapposizione è voluta: il validatore dà un messaggio gentile su tutti i campi in una volta, il
factory `Category.Create` impedisce che la regola sia aggirabile da un'altra strada.

```csharp
// .../CreateCategoryHandler.cs
public class CreateCategoryHandler(
    ICategoryRepository categories,
    IUnitOfWork unitOfWork) : IRequestHandler<CreateCategoryCommand, CreateCategoryResponse>
{
    public async Task<CreateCategoryResponse> Handle(CreateCategoryCommand request, CancellationToken ct)
    {
        // L'unicità richiede il database: è una verifica dell'handler, non del dominio.
        if (await categories.ExistsByDescriptionAsync(request.DescIt, ct: ct))
            throw new ConflictException(ErrorCode.CategoryAlreadyExists,
                $"Category '{request.DescIt}' already exists.", ("name", request.DescIt));

        var category = Category.Create(request.DescIt, request.DescEn, request.Order);

        categories.Add(category);
        await unitOfWork.SaveChangesAsync(ct);

        return new CreateCategoryResponse(category.Id);
    }
}
```

Tre punti da non perdere:

- **Un solo `SaveChangesAsync`**, e nessuna menzione dell'audit: lo scrive `AuditLogInterceptor`.
- **`CreatedAt`/`UpdatedAt` non compaiono**: li imposta `TimestampInterceptor`.
- **L'handler non costruisce l'entità con un object initializer**: chiama il factory, che valida.

**I codici di errore.** Ogni eccezione porta un valore di `ErrorCode`, un messaggio **inglese**,
che serve per i log e di riserva, e i parametri. I codici del progetto si scrivono in
`Domain/Exceptions/ErrorCode.Project.cs`, uno per campo, con i nomi dei parametri dopo il nome:

```csharp
public readonly partial record struct ErrorCode
{
    public static readonly ErrorCode CategoryNotFound = new(nameof(CategoryNotFound), "id");
    public static readonly ErrorCode CategoryAlreadyExists = new(nameof(CategoryAlreadyExists), "name");
    public static readonly ErrorCode CategoryDescriptionRequired = new(nameof(CategoryDescriptionRequired), "field");
    public static readonly ErrorCode CategoryDescriptionTooLong = new(nameof(CategoryDescriptionTooLong), "max");
    public static readonly ErrorCode CategoryInUse = new(nameof(CategoryInUse), "count");
}
```

`ErrorCode.cs`, accanto, ha i codici del template e si aggiorna con il template: lì non si scrive.
Il valore di un codice è il nome del campo, e non si ripete: lo controlla un test di architettura
(`ErrorCodeTests`). Il testo che vede l'utente lo scrive il frontend, in
`errors.codes.<Codice>` (vedi il punto 12). Nei validator `NotEmpty`, `NotNull`, `MinimumLength`,
`MaximumLength` ed `EmailAddress` hanno già un codice generico (`Required`, `TooShort`, `TooLong`,
`InvalidEmail`): niente `WithMessage`. Le altre regole usano `WithErrorCode(ErrorCode.X, ("max", 100))`.
Chi lancia l'errore passa proprio i parametri dichiarati, in qualunque ordine: un nome diverso, in
più o mancante, fuori da Production lancia `InvalidOperationException`, quindi lo trovano già i
test; in Production scrive un avviso nel log (`ErrorParamsCheck`) e l'errore arriva al client come
sempre. Una regola che vale sia nel validator sia nel dominio usa lo stesso codice con gli stessi
parametri: un valore che conosce solo il dominio, come il valore inserito, resta nel messaggio
inglese. Un codice si aggiunge e non si rinomina: cambiarlo rompe le traduzioni. La skill `backend-slice`
(sezione "Codici di errore") ha i dettagli.

L'update ha la stessa forma, e la modifica passa da un metodo dell'aggregato:

```csharp
// UpdateCategoryHandler
var category = await categories.GetByIdAsync(request.Id, ct)
    ?? throw new NotFoundException(ErrorCode.CategoryNotFound, $"Category {request.Id} not found.", ("id", request.Id));

category.Update(request.Body.DescIt, request.Body.DescEn, request.Body.Order);

await unitOfWork.SaveChangesAsync(ct);
```

Non c'è nessuna assegnazione a proprietà: i setter sono privati, e l'unico modo di modificare
l'entità è il metodo che ne garantisce gli invarianti.

> **L'audit è automatico.** `AuditLogInterceptor` scrive una riga per ogni radice di aggregato
> creata, modificata o cancellata, con gli snapshot prima/dopo. Lo snapshot *prima* viene da
> `AuditSnapshotTracker`, alimentato dal repository al caricamento. Un handler non nomina mai
> `AuditLog`. Per la nuova entità va aggiunto il `case` in `AuditSnapshotWriter` — vedi
> [Audit log](../infrastructure/audit-log.md).

| Azione | `Before` | `After` |
|---|---|---|
| `Created` | — | lo stato dell'entità creata |
| `Updated` | snapshot catturato al caricamento | snapshot dopo il salvataggio |
| `Deleted` | snapshot prima della cancellazione | — |

## 7. La cancellazione: prima si controlla

```csharp
public class DeleteCategoryHandler(
    ICategoryRepository categories,
    IReadDbContext db,
    IQueryExecutor executor,
    IUnitOfWork unitOfWork) : IRequestHandler<DeleteCategoryCommand>
{
    public async Task Handle(DeleteCategoryCommand request, CancellationToken ct)
    {
        var category = await categories.GetByIdAsync(request.Id, ct)
            ?? throw new NotFoundException(ErrorCode.CategoryNotFound, $"Category {request.Id} not found.", ("id", request.Id));

        // Conteggio prima della DELETE per dare un 409 con messaggio chiaro: la FK Restrict
        // farebbe comunque fallire la cancellazione, ma con un errore generico.
        var count = await executor.CountAsync(db.Articles.Where(x => x.CategoryId == request.Id), ct);
        if (count > 0)
            throw new ConflictException(ErrorCode.CategoryInUse,
                $"Category is used by {count} articles.", ("count", count));

        categories.Remove(category);
        await unitOfWork.SaveChangesAsync(ct);
    }
}
```

**Due difese sovrapposte, deliberatamente**: l'handler produce un `409 Conflict` con un messaggio
comprensibile, la FK `Restrict` è la stessa regola applicata anche a chi scrivesse sul database da
fuori.

Se la regola di cancellabilità dipendesse dallo **stato dell'entità** e non da altre tabelle,
apparterrebbe al dominio — come `Role.EnsureDeletable()` nel template, che rifiuta di cancellare
un ruolo di sistema. L'handler si limiterebbe a chiamarla.

Non serve validare la forma dell'id: il constraint di rotta `{id:int}` fa sì che un id malformato
non arrivi nemmeno all'handler (404 dal routing).

Se l'operazione dovesse toccare più aggregati insieme, un singolo `SaveChangesAsync` è già atomico:
è esattamente ciò per cui `IUnitOfWork` è separato dai repository.

## 8. Le rotte

```csharp
// <Progetto>.Api/Endpoints/CategoryEndpoints.cs
public static class CategoryEndpoints
{
    public static IEndpointRouteBuilder MapCategoryEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/categories").WithTags("Categories").RequireAuthorization();

        group.MapGet("/", async (IMediator mediator, CancellationToken ct) =>
            Results.Ok(await mediator.Send(new GetCategoriesQuery(), ct)))
            .RequireAuthorization(p => p.RequireClaim("permissions", "categories.read"))
            .WithName("GetCategories")
            .WithSummary("Lista categorie")
            .Produces<List<CategoryResponse>>(StatusCodes.Status200OK);

        group.MapGet("/{id:int}", async (int id, IMediator mediator, CancellationToken ct) =>
            Results.Ok(await mediator.Send(new GetCategoryByIdQuery(id), ct)))
            .RequireAuthorization(p => p.RequireClaim("permissions", "categories.read"))
            .WithName("GetCategoryById")
            .WithSummary("Dettaglio categoria")
            .Produces<CategoryResponse>(StatusCodes.Status200OK)
            .ProducesProblem(StatusCodes.Status404NotFound);

        group.MapPost("/", async (CreateCategoryCommand cmd, IMediator mediator, CancellationToken ct) =>
        {
            var result = await mediator.Send(cmd, ct);
            return Results.Created($"/api/categories/{result.Id}", result);
        })
            .RequireAuthorization(p => p.RequireClaim("permissions", "categories.write"))
            .WithName("CreateCategory")
            .WithSummary("Crea una nuova categoria")
            .Produces<CreateCategoryResponse>(StatusCodes.Status201Created)
            .ProducesProblem(StatusCodes.Status400BadRequest)
            .ProducesProblem(StatusCodes.Status409Conflict);

        group.MapPut("/{id:int}", async (int id, UpdateCategoryRequest body, IMediator mediator, CancellationToken ct) =>
            Results.Ok(await mediator.Send(new UpdateCategoryCommand(id, body), ct)))
            .RequireAuthorization(p => p.RequireClaim("permissions", "categories.write"))
            .WithName("UpdateCategory")
            .WithSummary("Aggiorna una categoria")
            .Produces<CategoryResponse>(StatusCodes.Status200OK)
            .ProducesProblem(StatusCodes.Status404NotFound);

        group.MapDelete("/{id:int}", async (int id, IMediator mediator, CancellationToken ct) =>
        {
            await mediator.Send(new DeleteCategoryCommand(id), ct);
            return Results.NoContent();
        })
            .RequireAuthorization(p => p.RequireClaim("permissions", "categories.delete"))
            .WithName("DeleteCategory")
            .WithSummary("Elimina una categoria")
            .Produces(StatusCodes.Status204NoContent)
            .ProducesProblem(StatusCodes.Status404NotFound);

        return app;
    }
}
```

L'endpoint **instrada e basta**: nessuna logica, nessun accesso al `DbContext`. Da notare:

- **Il constraint `{id:int}`** su ogni rotta con id. Non è cosmetico: filtra gli id malformati prima
  che tocchino l'applicazione.
- **Ogni rotta dichiara il permesso** che richiede (`read` / `write` / `delete`).
- **`UpdateCategoryRequest` è il body**, e l'handler riceve un `UpdateCategoryCommand(id, body)`: l'id
  viene dalla rotta, non dal corpo della richiesta.
- **`.Produces<T>()` con il tipo** su ogni risposta con body: è da lì che lo schema OpenAPI ricava i
  tipi che il frontend genera con `pnpm gen:api`. Un `.Produces(200)` senza tipo produce uno schema
  vuoto e il frontend non vede il record.

Poi va agganciato:

```csharp
// <Progetto>.Api/Extensions/EndpointExtensions.cs
app.MapCategoryEndpoints();
```

## 9. I permessi

Vanno aggiunti al seed (`Infrastructure/Persistence/Seed/DataSeeder.cs`) come `categories.read`, `categories.write`,
`categories.delete`, e assegnati ai ruoli che devono averli.

```csharp
("categories.read",   "Categories", "read",   "Legge la lista categorie"),
("categories.write",  "Categories", "write",  "Crea e modifica categorie"),
("categories.delete", "Categories", "delete", "Elimina categorie"),
```

Su un database nuovo il ruolo `Viewer` prende tutti i permessi con azione `read`, quindi il nuovo
`categories.read` ci finisce da solo; per gli altri ruoli va deciso caso per caso.

> Su un'installazione già avviata il seed **crea** i permessi nuovi del catalogo all'avvio
> successivo, ma li dà **solo al SuperAdmin** e lo scrive nel log. Ad Admin, Viewer e agli altri
> ruoli si assegnano dalla pagina Ruoli: dei ruoli di sistema si cambiano i permessi, non nome e
> descrizione.

---

# Frontend

La catena è sempre la stessa, e non si salta un anello: **tipi → service → store → pagina**.

## 10. Tipi, service, store

I tipi **non si scrivono**: si generano dallo schema OpenAPI del backend. Il backend non serve avviato: lo schema esce dalla sua build.

```bash
cd apps/frontend
pnpm gen:api          # build del backend, schema OpenAPI, src/types/api.generated.ts
```

Poi gli alias con i nomi brevi, in `types/api.types.ts`:

```typescript
export type Category = Schemas['CategoryResponse']
export type CreateCategoryRequest = Schemas['CreateCategoryCommand']
export type UpdateCategoryRequest = Schemas['UpdateCategoryRequest']
```

Gli id sono **`number`**, coerenti con gli `int` del backend. Se un tipo non compare nel file
generato, l'endpoint non dichiara `.Produces<T>()`: si corregge lì, non si scrive l'interfaccia a
mano — un campo rinominato nel record C# deve rompere `vue-tsc`, non la pagina a runtime.

```typescript
// services/categories.service.ts — le uniche righe del progetto in cui si usa axios
import { api } from '@/plugins/axios'
import type { Category, CreateCategoryRequest, UpdateCategoryRequest } from '@/types/api.types'

export const categoriesService = {
  getAll: () => api.get<Category[]>('/api/categories').then(r => r.data),
  getById: (id: number) => api.get<Category>(`/api/categories/${id}`).then(r => r.data),
  create: (data: CreateCategoryRequest) => api.post<Category>('/api/categories', data).then(r => r.data),
  update: (id: number, data: UpdateCategoryRequest) =>
    api.put<Category>(`/api/categories/${id}`, data).then(r => r.data),
  delete: (id: number) => api.delete(`/api/categories/${id}`),
}
```

```typescript
// stores/categories.store.ts — composition API, mai options API
export const useCategoriesStore = defineStore('categories', () => {
  const items = ref<Category[]>([])
  const selectedItem = ref<Category | null>(null)

  // loading ed error condivisi da tutte le azioni: la gestione degli errori sta in un
  // punto solo, e il messaggio è il codice di errore del backend tradotto (o il suo `detail`).
  // loadFailed: l'ultima lettura è fallita, anche dopo che l'utente ha chiuso l'avviso
  const { loading, error, loadFailed, run, runOrThrow, clearError } = useAsyncAction()

  // LETTURE con `run`: l'errore finisce in `error`, non viene rilanciato
  const fetchAll = async () => {
    await run(async () => {
      items.value = await categoriesService.getAll()
    }, 'errors.loadCategories')          // solo fallback: rete assente, timeout
    // lettura fallita: la lista si svuota, senza righe vecchie che sembrino caricate
    if (loadFailed.value) items.value = []
  }

  // SCRITTURE con `runOrThrow`: l'errore viene registrato E rilanciato,
  // così il dialog sa se chiudersi
  const create = (data: CreateCategoryRequest) =>
    runOrThrow(async () => {
      const created = await categoriesService.create(data)
      await fetchAll()                   // ricarica: la lista resta allineata al server
      return created
    }, 'errors.createCategory')

  // fetchById, update, remove: stessa forma

  return { items, selectedItem, loading, error, loadFailed, fetchAll, fetchById, create, update, remove, clearError }
})
```

Niente `try/catch` a mano: `useAsyncAction` imposta `loading`, registra l'errore e decide se
rilanciarlo. La regola è **letture con `run`, scritture con `runOrThrow`**: con `run` su una
scrittura il dialog si chiuderebbe anche se il salvataggio è fallito. Se la lista fosse paginata
lato server, lo store terrebbe l'ultima query e la riuserebbe in `reload()` — vedi
[Convenzioni e flussi](../frontend/convenzioni.md#lo-store-useasyncaction).

## 11. Le pagine

Due: la lista (`CategoriesPage.vue`) e il dettaglio, usato sia per la creazione sia per la modifica
(`CategoryDetailPage.vue`).

```vue
<script setup lang="ts">
const { t } = useI18n()
const { mobile } = useDisplay()
const store = useCategoriesStore()
const { can } = usePermission()
const toast = useToastStore()

const search = ref<string | null>('')
const page = ref(1)
// lista letta tutta in una volta: con l'infinite scrolling (il default) si mostrano tutte le righe
const infinite = appConfig.listPaging === 'infinite'
const itemsPerPage = ref(infinite ? -1 : 10)
// lo stato nell'indirizzo: tornando dal dettaglio, o ricaricando, la lista è com'era
useRouteQueryState(infinite ? { q: search } : { q: search, page, size: itemsPerPage })

// una ricerca nuova riparte dalla prima pagina
watch(search, () => { page.value = 1 })

// le righe filtrate: le stesse per la tabella, l'elenco per telefono e il totale
const filteredItems = computed(() => {
  const q = search.value?.toLowerCase()
  return q ? store.items.filter(c => c.descIt.toLowerCase().includes(q)) : store.items
})

// che cosa mostrare se la lista non ha righe: errore, nessun risultato o lista vuota
const emptyState = computed(() => ({
  error: store.loadFailed,
  filtered: !!search.value,
  createLabel: can('categories.write') ? t('categories.createButton') : undefined,
  createTo: { name: 'category-create', query: { from: 'categories' } },
}))

// l'elemento intero, non solo l'id: la conferma lo nomina
const toDelete = ref<Category | null>(null)
const deleteDialog = ref(false)

onMounted(() => store.fetchAll())
</script>

<template>
  <!-- il totale sta accanto al titolo, e solo lì -->
  <div class="d-flex align-center flex-wrap ga-2">
    <h1 class="text-h5">{{ t('categories.title') }}</h1>
    <list-total :total="filteredItems.length" :loading="store.loading" />
  </div>

  <!-- il pulsante non esiste se manca il permesso; ?from= dichiara la provenienza al dettaglio -->
  <v-btn v-if="can('categories.write')" color="primary" prepend-icon="mdi-plus"
         :to="{ name: 'category-create', query: { from: 'categories' } }">
    {{ t('categories.createButton') }}
  </v-btn>

  <v-alert v-if="store.error" type="error">{{ store.error }}</v-alert>

  <v-text-field v-model="search" :label="t('common.search')" prepend-inner-icon="mdi-magnify" clearable />

  <!-- tabella sopra i 960 px, elenco sotto: telefono e tablet verticale -->
  <v-data-table v-if="!mobile" v-model:page="page" v-model:items-per-page="itemsPerPage"
                :headers="headers" :items="filteredItems" :loading="store.loading">
    <template #no-data>
      <list-empty-state v-bind="emptyState" @retry="store.fetchAll()" @clear-filters="search = ''" />
    </template>
    <template #bottom>
      <list-page-footer v-if="!infinite && filteredItems.length > 0" v-model:page="page"
                        v-model:items-per-page="itemsPerPage" :total="filteredItems.length" />
    </template>
  </v-data-table>
  <div v-else>
    <v-list> … </v-list>
    <list-empty-state v-if="!store.loading && filteredItems.length === 0" v-bind="emptyState"
                      @retry="store.fetchAll()" @clear-filters="search = ''" />
  </div>

  <!-- la conferma dice che cosa si elimina: la pagina tiene l'elemento, non solo l'id -->
  <confirm-dialog v-model="deleteDialog"
                  :message="t('categories.deleteConfirm', { name: shortName(toDelete?.descIt ?? '') })"
                  @confirm="confirmDelete" />
</template>
```

Le convenzioni che si vedono qui:

- **Nessun testo a mano nei template**: sempre `t('chiave')`.
- **`can('permesso')`** per mostrare o nascondere le azioni. È cortesia verso l'utente: a **negare**
  l'operazione è il backend.
- **Componenti Vuetify**, colori dal tema (`color="primary"`, `color="error"`), mai valori esadecimali.
- **`store.error`** è già il messaggio da mostrare, tradotto dal codice di errore del backend: la
  pagina lo mostra, non lo costruisce.
- **Lo stato della lista sta nell'indirizzo** (`?q=…`, e a pagine `&page=2`), con `useRouteQueryState`. Una
  lista letta a pagine dal server usa invece `useServerTable`, che lo fa da solo e ha `filters` e
  `clearFilters()` per i filtri propri della pagina — vedi
  [Convenzioni e flussi](../frontend/convenzioni.md#lo-stato-nell-indirizzo).
- **La lista scorre come tutte le altre**: a infinite scrolling, o a pagine con
  `VITE_LIST_PAGING=pagination`. Qui le categorie sono poche e si leggono tutte insieme, quindi a infinite
  si vedono tutte e basta. Una lista che cresce (ordini, clienti) si legge dal server con
  `useServerTable`, a cui si danno un `name` univoco nella pagina e una lettura che restituisce la
  promessa dello store (`query => store.fetchOrders(query)`, senza graffe) — vedi
  [La pagina completa](../frontend/convenzioni.md#la-pagina-completa).
- **`ListTotal`** mostra accanto al titolo quante righe corrispondono alla ricerca ("12 risultati"). In
  fondo alla lista non c'è nessun conteggio.
- **`ListEmptyState`** distingue lettura fallita (Riprova), nessun risultato (Azzera filtri) e lista
  vuota (il pulsante per creare, se si ha il permesso), nella tabella e sotto l'elenco.
- **`mobile`** di `useDisplay()` vale sotto i 960 px: elenco al posto della tabella anche sul tablet
  verticale. Un elenco letto dal server ha sotto `ListInfiniteFooter`, o `MobileListPager` a pagine.
- **La conferma di cancellazione è `ConfirmDialog`** di `components/shared/` e nomina l'elemento,
  accorciato da `shortName` (`src/utils/text.ts`) oltre i 40 caratteri; dopo la cancellazione
  `toast.success(t('common.deleted'))`.
- Nel dettaglio, **`useApiErrors`** separa gli errori per campo (il `400` di FluentValidation →
  `:error-messages`) dall'errore generale, **`useBackNavigation`** gestisce il ritorno e
  **`useUnsavedChanges(() => form)`** chiede conferma prima di perdere modifiche non salvate:
  `markClean()` dopo il caricamento (anche in creazione) e dopo il salvataggio riuscito.
- Un **dialog con un form** va a schermo intero sul telefono (`:fullscreen="mobile"`) e usa
  `useUnsavedChanges` con `active: () => props.modelValue`; "Annulla" passa da `confirmDiscard()`.
- Un campo che non si può modificare vuole solo **`readonly`**: sfondo grigio e lucchetto compaiono da
  soli. `<v-form :readonly="!can('categories.write')">` vale per tutto il form.
- Una pagina oltre le ~300 righe e un componente oltre le ~200 vanno spezzati: dialog in
  `components/<dominio>/`, sezioni con stato proprio in card o picker. ESLint lo segnala
  (`max-lines`).

## 12. Rotte e testi

```typescript
// router/index.ts — figlie di AppShell, con il prefisso della sezione
{
  path: 'system/categories',
  name: 'categories',
  component: () => import('@/pages/categories/CategoriesPage.vue'),   // lazy load, sempre
  meta: { requiresAuth: true, permission: 'categories.read', title: 'routes.categories', section: 'system' },
},
{
  path: 'system/categories/new',
  name: 'category-create',
  component: () => import('@/pages/categories/CategoryDetailPage.vue'),
  meta: { requiresAuth: true, permission: 'categories.write', title: 'routes.newCategory', section: 'system' },
},
{
  path: 'system/categories/:id(\\d+)',
  name: 'category-detail',
  component: () => import('@/pages/categories/CategoryDetailPage.vue'),
  meta: { requiresAuth: true, permission: 'categories.read', title: 'routes.categoryDetail', section: 'system' },
},
```

E la voce di menu, che alimenta insieme drawer, tab di sezione e dashboard:

```typescript
// config/sections.config.ts — dentro items della sezione 'system'
{ titleKey: 'nav.categories', subtitleKey: 'categories.subtitle', icon: 'mdi-shape',
  color: 'primary', to: '/system/categories', permission: 'categories.read' },
```

Quattro dettagli:

- **`:id(\\d+)` con il doppio backslash**: è il corrispettivo frontend del constraint `{id:int}` del
  backend, e con `'\d'` la regex diventerebbe `d+` e la rotta non matcherebbe mai. Con id numerici,
  `categories/new` non rischia di essere catturata dalla rotta di dettaglio.
- **`title` e `section`**: il primo alimenta breadcrumb e titolo del tab, il secondo dice a quale
  sezione appartiene la pagina (tab attiva, voci del drawer).
- **Ogni rotta dichiara `meta.permission`**: il navigation guard la usa per bloccare l'accesso diretto
  via URL. Nota che la creazione richiede `categories.write` mentre il dettaglio richiede
  `categories.read`, pur essendo lo stesso componente.
- **Il dettaglio non decide dove tornare**: lo dichiara chi lo apre. Vedi qui sotto.

### Il ritorno dal dettaglio

Il pulsante indietro di una pagina di dettaglio **non** va cablato sulla lista:

```vue
<!-- no: torna sempre lì, da qualunque punto si sia arrivati -->
<v-btn icon="mdi-arrow-left" :to="{ name: 'categories' }" />
```

Finché il dettaglio ha un solo ingresso il difetto non si vede — la destinazione fissa coincide con
l'unica provenienza possibile. Si manifesta appena ne compare un secondo: una dashboard che linka
l'elemento, un'altra entità che lo referenzia. Da lì in poi quel pulsante *sembra* un back ma è un
link, e chi arriva dalla dashboard si ritrova nella lista senza capire perché.

La forma corretta usa `useBackNavigation`, passando la lista come **fallback**:

```vue
<script setup lang="ts">
import { useBackNavigation } from '@/composables/useBackNavigation'

const { goBack } = useBackNavigation({ name: 'categories' })
</script>

<template>
  <v-btn icon="mdi-arrow-left" @click="goBack" />
</template>
```

E chi apre il dettaglio **dichiara da dove arriva**:

```vue
<!-- nella lista, nella dashboard, ovunque si linki un dettaglio -->
:to="{ name: 'category-detail', params: { id: item.id }, query: { from: 'categories' } }"
```

`goBack()` applica tre regole in cascata:

1. **`?from=` esplicito** — si torna lì. Sopravvive al refresh e al link condiviso, e il breadcrumb
   mostra la stessa provenienza: `useBreadcrumb` legge la medesima origine, quindi briciola e
   pulsante non possono divergere. Se la pagina precedente nella history è proprio l'origine, si
   fa un back reale, così la lista torna con i suoi filtri.
2. **History del browser** — senza `?from`, se si è arrivati navigando dentro l'app si fa un back
   reale: la lista si ripresenta con filtri, pagina e scroll intatti, cosa che una push verso la
   rotta non farebbe.
3. **Fallback** — link incollato o apertura diretta: si va alla lista.

Le origini ammesse sono un **dizionario chiuso** in `useBackNavigation.ts`, e aggiungendo una feature
va esteso con una riga per ogni punto da cui si può raggiungere il dettaglio:

```typescript
const ORIGINS: Record<string, BackOrigin> = {
  categories: { to: { name: 'categories' }, labelKey: 'nav.categories' },
}
```

Chiuso perché `?from=` arriva dall'URL, quindi da un utente: un dizionario aperto lo renderebbe una
destinazione arbitraria. Un valore sconosciuto viene ignorato e si ricade sul fallback.

Un'ultima accortezza: se dopo la creazione si fa `router.replace` verso il dettaglio appena creato,
si propaga anche `fromQuery`, altrimenti il nuovo dettaglio perde l'origine.

Infine i testi, in **entrambe** le lingue (`locales/it.ts` e `locales/en.ts`):

```typescript
// locales/it.ts
nav: { categories: 'Categorie' },
routes: { categories: 'Categorie', newCategory: 'Nuova categoria', categoryDetail: 'Dettaglio categoria' },
categories: {
  title: 'Categorie',
  subtitle: 'Gestione categorie',
  createButton: 'Nuova categoria',
  deleteConfirm: "Eliminare la categoria '{name}'?",
  descIt: 'Descrizione (IT)',
  descEn: 'Descrizione (EN)',
},
errors: {
  loadCategories: 'Errore nel caricamento delle categorie',
  createCategory: 'Errore nella creazione della categoria',
  deleteCategory: 'Errore nell\'eliminazione della categoria',
  // un testo per ogni codice nuovo di ErrorCode.Project.cs, con i parametri come segnaposto
  codes: {
    CategoryNotFound: 'Categoria con id {id} non trovata',
    CategoryAlreadyExists: "Esiste già una categoria '{name}'",
    CategoryDescriptionRequired: 'La descrizione ({field}) è obbligatoria',
    CategoryDescriptionTooLong: 'Descrizione troppo lunga (massimo {max} caratteri)',
    // `count` sceglie la forma: singolare | plurale
    CategoryInUse: 'Impossibile eliminare: la categoria è usata in {count} articolo | Impossibile eliminare: la categoria è usata in {count} articoli',
  },
},
```

---

## Prima di dire che è finita

- [ ] L'entità estende `Entity`/`AggregateRoot`, ha **setter privati**, un **factory method** e un
      costruttore privato per EF; niente attributi di persistenza né `using` di EF Core
- [ ] La `IEntityTypeConfiguration` c'è, le colonne stringa sono **dimensionate**, le FK sono `Restrict`
- [ ] **Entrambe** le migration sono generate (SqlServer + Postgres) e committate
- [ ] I **comandi** iniettano repository + `IUnitOfWork`; le **query** `IReadDbContext` + `IQueryExecutor`.
      Nessun handler nomina `AppDbContext`
- [ ] Il repository è registrato in `DependencyInjection.cs`, e i metodi che caricano per modificare
      chiamano `tracker.Capture(...)`
- [ ] Le regole di business stanno nell'aggregato o in un domain service, non in `if` sparsi negli handler
- [ ] Ogni eccezione ha il suo `ErrorCode`, con messaggio inglese e parametri, e ogni codice nuovo ha
      `errors.codes.<Codice>` in `it.ts` ed `en.ts` (`locales.test.ts` lo controlla)
- [ ] Le query LINQ sono traducibili da entrambi i provider — attenzione a `Contains` su stringa
- [ ] Le rotte con id usano il constraint `{id:int}`, gli endpoint sono agganciati in `EndpointExtensions`
      e ogni risposta con body dichiara `.Produces<T>()`
- [ ] Nessun handler scrive un audit log a mano: lo fa l'interceptor
- [ ] I permessi sono nel seed e assegnati ai ruoli giusti
- [ ] Il pulsante indietro del dettaglio usa `useBackNavigation`, e i link che aprono il dettaglio
      dichiarano `query: { from: '...' }`
- [ ] I tipi del frontend vengono da `pnpm gen:api` + alias in `api.types.ts`, non da interfacce scritte a mano
- [ ] Lo store usa `useAsyncAction`: letture con `run`, scritture con `runOrThrow`; espone
      `loadFailed` e dopo una lettura fallita svuota la lista
- [ ] La lista tiene ricerca, pagina e filtri nell'indirizzo, ha `ListEmptyState` e sotto i 960 px
      (`mobile`) mostra l'elenco
- [ ] Il form del dettaglio usa `useUnsavedChanges`
- [ ] La rotta è figlia di AppShell con `title` e `section`, e la voce di menu è in `sections.config.ts`
- [ ] I testi esistono in italiano **e** in inglese
- [ ] I test ci sono: l'aggregato in `Domain.Tests`, gli handler in `Application.Tests` (vedi [Testare il backend](test-backend.md))
- [ ] `dotnet test` passa — i test di architettura sono la rete che intercetta le violazioni dei layer
- [ ] `pnpm vue-tsc --noEmit`, `pnpm eslint .` e `pnpm vitest run` sono puliti

## Da qui

- **[Dove mettere la logica](../architettura/dove-mettere-la-logica.md)** — quando una regola va nell'aggregato, in un domain service o nell'handler
- **[Il dominio](../architettura/il-dominio.md)** — aggregati, value object, eventi, specification
- **[Comandi e query](../architettura/comandi-e-query.md)** — repository, unit of work, `IReadDbContext`
- **[Frontend: struttura](../frontend/struttura.md)** e **[convenzioni](../frontend/convenzioni.md)** — dove va ogni cosa e come si scrive
