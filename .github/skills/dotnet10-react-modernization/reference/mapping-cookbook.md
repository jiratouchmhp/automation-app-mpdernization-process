# Mapping cookbook — before / after

Worked snippets for the most common legacy→modern transforms. Use as patterns,
not literal copy: always preserve the behavior documented in the relevant
`BR-###` / `ENT-###` / `DO-###` records.

## LINQ-to-SQL entity → EF Core entity + config

Before (LINQ-to-SQL designer):
```csharp
[Table(Name="dbo.TravelApplication")]
public partial class TravelApplication {
    [Column(IsPrimaryKey=true, Storage="_ApplicationID")] public Guid ApplicationID {get;set;}
    [Column(Storage="_ReferenceNo")] public int ReferenceNo {get;set;}
}
```

After (.NET 10 EF Core):
```csharp
public class TravelApplication {
    public Guid ApplicationId { get; set; }
    public int ReferenceNo { get; set; }
    public ICollection<TravelAppCostDetail> CostDetails { get; set; } = [];
}

public class TravelApplicationConfig : IEntityTypeConfiguration<TravelApplication> {
    public void Configure(EntityTypeBuilder<TravelApplication> b) {
        b.ToTable("TravelApplication");                 // preserve table name
        b.HasKey(x => x.ApplicationId);
        b.Property(x => x.ApplicationId).HasColumnName("ApplicationID");
        b.HasMany(x => x.CostDetails).WithOne().HasForeignKey("ApplicationID");
    }
}
```

## BLL manager method → use-case handler

Before:
```csharp
public class TravelApplicationManager : BaseManager {
    public Guid SubmitTravelApplication(Guid id) { /* validate, set status, email */ }
}
```

After:
```csharp
public record SubmitTravelApplication(Guid Id);

public class SubmitTravelApplicationHandler(
    AppDbContext db, IValidator<SubmitTravelApplication> validator,
    IEmailSender email, TimeProvider clock) {
    public async Task<Result> Handle(SubmitTravelApplication cmd, CancellationToken ct) {
        await validator.ValidateAndThrowAsync(cmd, ct);
        var app = await db.TravelApplications.FindAsync([cmd.Id], ct)
                  ?? throw new NotFoundException(cmd.Id);
        app.Transition(ApplicationStatus.Submitted, clock);   // BR state machine
        await db.SaveChangesAsync(ct);
        await email.SendAsync(EmailTemplates.Submitted(app), ct);
        return Result.Ok();
    }
}
```

## Status enum + transitions (workflow BR)

```csharp
public enum ApplicationStatus { Created, Submitted, InRecommendation,
    AwaitingFinalApproval, NotRecommended, Rejected, Approved, Withdrawn }

static readonly Dictionary<ApplicationStatus, ApplicationStatus[]> Legal = new() {
    [ApplicationStatus.Created]   = [ApplicationStatus.Submitted, ApplicationStatus.Withdrawn],
    [ApplicationStatus.Submitted] = [ApplicationStatus.InRecommendation, ApplicationStatus.Withdrawn],
    // ... enumerate exactly what the legacy state machine allows (one BR per edge)
};
public void Transition(ApplicationStatus to, TimeProvider clock) {
    if (!Legal[Status].Contains(to)) throw new InvalidTransition(Status, to);
    Status = to;
}
```

## MVC controller action → minimal API endpoint

Before: `public ActionResult Submit(Guid id) { ... }`

After:
```csharp
app.MapPost("/api/applications/{id:guid}/submit",
    async (Guid id, SubmitTravelApplicationHandler h, CancellationToken ct) =>
        (await h.Handle(new SubmitTravelApplication(id), ct)).ToHttpResult())
   .RequireAuthorization("CanSubmitTaf")
   .WithName("SubmitTravelApplication");
```

## ValidationManager → FluentValidation

```csharp
public class CreateTafValidator : AbstractValidator<CreateTravelApplication> {
    public CreateTafValidator() {
        RuleFor(x => x.EmployeeHENumber).NotEmpty();
        RuleFor(x => x.TravelStartDateTime).LessThan(x => x.TravelEndDateTime);
        // mirror every legacy rule from the relevant BR records
    }
}
```

## ExtJS grid → shadcn DataTable

Before: `new Ext.grid.GridPanel({ store, columns, ... })`

After (React):
```tsx
const { data } = useApplications();          // react-query
return <DataTable columns={columns} data={data ?? []} />; // TanStack + shadcn
```

## ExtJS wizard form → react-hook-form stepper

```tsx
const form = useForm<TafForm>({ resolver: zodResolver(tafSchema) });
const steps = ['Employee','Travel','Funding','Documents','Approvals','Submitted'];
// render <Tabs> with one sub-form per step; gate Next on per-step validation,
// matching the legacy ProgressCode-indexed card validation (BR records).
```

## Microsoft AJAX call → typed fetch + react-query

```ts
export function useSubmitTaf() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (id: string) => api.post(`/api/applications/${id}/submit`),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['applications'] }),
  });
}
```

## Zod schema mirrors server validation

```ts
export const tafSchema = z.object({
  employeeHENumber: z.string().min(1),
  travelStart: z.coerce.date(),
  travelEnd: z.coerce.date(),
}).refine(v => v.travelStart < v.travelEnd, { path: ['travelEnd'] });
```

## Soft-delete predicate → EF Core 10 named query filter

Before (predicate repeated in every query / BLL method):
```csharp
var apps = db.TravelApplications.Where(a => !a.IsDeleted).ToList();
```

After (.NET 10 — one named global filter, opt out where needed):
```csharp
b.HasQueryFilter("SoftDelete", a => !a.IsDeleted);   // in IEntityTypeConfiguration

// normal reads are filtered automatically:
var apps = await db.TravelApplications.ToListAsync(ct);

// admin/audit views opt out by name (EF Core 10 supports multiple named filters):
var all = await db.TravelApplications
    .IgnoreQueryFilters(["SoftDelete"])
    .ToListAsync(ct);
```

## Manual backing field → C# 14 field-backed property

Before (manual backing field for normalization in a ported `BR`):
```csharp
private string _referenceNo;
public string ReferenceNo {
    get => _referenceNo;
    set => _referenceNo = value?.Trim().ToUpperInvariant();
}
```

After (C# 14 `field` keyword):
```csharp
public string ReferenceNo {
    get => field;
    set => field = value?.Trim().ToUpperInvariant();
}
```

## Built-in OpenAPI + hardened JSON (Program.cs)

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOpenApi();                       // Microsoft.AspNetCore.OpenApi
builder.Services.ConfigureHttpJsonOptions(o =>
    o.SerializerOptions.AllowDuplicateProperties = false);   // reject duplicate props at the boundary

var app = builder.Build();
app.MapOpenApi();                                    // serves /openapi/v1.json for client generation
```
