---
name: autoquery
description: Add or change database tables and their CRUD or query APIs with ServiceStack AutoQuery and OrmLite. Use when creating a data model, adding, renaming or removing columns, writing migrations, or adding filters, sorting or paging to a Query API. Covers new features that store data.
---

# AutoQuery

`AGENTS.md` has the rules for this project. Follow it where it differs from this skill.

AutoQuery implements query and CRUD APIs from their Request DTOs, so don't write a Service for them. A new feature needs two files: its DTOs and a migration.

## 1. Data model and APIs

Add both to `MyApp.ServiceModel/<Feature>.cs`:

```csharp
using System.Collections.Generic;
using ServiceStack;
using ServiceStack.DataAnnotations;

namespace MyApp.ServiceModel;

public class Product : AuditBase
{
    [AutoIncrement]
    public int Id { get; set; }
    [Index(Unique = true)]
    public string Sku { get; set; } = "";
    public string Name { get; set; } = "";
    public decimal Price { get; set; }
    public string? Notes { get; set; }
}

[Tag("Products")]
[AutoApply(Behavior.AuditQuery)]
public class QueryProducts : QueryDb<Product>
{
    public int? Id { get; set; }
    public List<int>? Ids { get; set; }
    public string? NameContains { get; set; }
    public decimal? MinPrice { get; set; }
}

[Tag("Products")]
[ValidateHasRole("Employee")]
[AutoApply(Behavior.AuditCreate)]
public class CreateProduct : ICreateDb<Product>, IReturn<IdResponse>
{
    [ValidateNotEmpty]
    public string Sku { get; set; } = "";
    [ValidateNotEmpty]
    public string Name { get; set; } = "";
    [ValidateGreaterThan(0)]
    public decimal Price { get; set; }
    [Input(Type = "textarea")]
    public string? Notes { get; set; }
}

[Tag("Products")]
[ValidateHasRole("Employee")]
[AutoApply(Behavior.AuditModify)]
public class UpdateProduct : IPatchDb<Product>, IReturn<IdResponse>
{
    public int Id { get; set; }
    public string? Sku { get; set; }
    public string? Name { get; set; }
    [ValidateGreaterThan(0)]
    public decimal? Price { get; set; }
    public string? Notes { get; set; }
}

[Tag("Products")]
[ValidateHasRole("Manager")]
[AutoApply(Behavior.AuditSoftDelete)]
public class DeleteProduct : IDeleteDb<Product>, IReturnVoid
{
    public int Id { get; set; }
}
```

- `AuditBase` adds the created, modified and deleted columns, which `[AutoApply]` populates. Without it, remove the `[AutoApply]` attributes
- `AuditSoftDelete` marks the row as deleted and `AuditQuery` hides deleted rows. Use them together
- `IPatchDb<T>` only updates the properties sent, so make all of them except the primary key nullable
- `[ValidateHasRole]` and other auth attributes protect an API. Without one it's public
- `[Input]` customizes the field in generated forms

If it exists, `MyApp.ServiceModel/Bookings.cs` is a complete example, including `[Reference]` to load related data.

## 2. Migration

Add the next numbered class to `MyApp/Migrations/`, e.g. `Migration1001.cs`. Declare a copy of the model inside it instead of using the one in `MyApp.ServiceModel`, so the migration doesn't change when the model does:

```csharp
using ServiceStack;
using ServiceStack.DataAnnotations;
using ServiceStack.OrmLite;

namespace MyApp.Migrations;

public class Migration1001 : MigrationBase
{
    public class Product : AuditBase
    {
        [AutoIncrement]
        public int Id { get; set; }
        [Index(Unique = true)]
        public string Sku { get; set; } = "";
        public string Name { get; set; } = "";
        public decimal Price { get; set; }
        public string? Notes { get; set; }
    }

    public override void Up() => Db.CreateTable<Product>();
    public override void Down() => Db.DropTable<Product>();
}
```

To change an existing table, make the change to the model and its APIs in `MyApp.ServiceModel`, then add a new migration with only the columns that change:

```csharp
public class Migration1002 : MigrationBase
{
    public class Product
    {
        public int? Stock { get; set; }           // Add a column
        [RenameColumn("Notes")]
        public string? Description { get; set; }  // Rename a column
    }

    public override void Up() => Db.Migrate<Product>();
    public override void Down() => Db.Revert<Product>();
}
```

Use `[AlterColumn]` to change a column's definition and `[RemoveColumn]` to drop it. New columns on a table with data need to be nullable or have a `[Default]`.

Then run it from the `MyApp` host project, as an App with an existing database doesn't run new migrations by itself:

```bash
dotnet run --AppTasks=migrate
```

Never edit a migration that others may have run. For one that only you've run, run `dotnet run --AppTasks=migrate.revert:last` before changing it, which deletes the data in its tables, then migrate again.

## 3. Verify

Restart the App, update any generated TypeScript DTOs, then call the APIs and add a test as described in the `servicestack-api` skill.

## Filters

Each property on a Query DTO filters by the field in its name:

| Property | Filter |
|---|---|
| `Id`, `Name` | `=` |
| `Ids`, `IdIn` | `IN (...)` |
| `MinPrice`, `PriceFrom`, `SincePrice`, `StartPrice`, `PriceGreaterThanOrEqualTo` | `>=` |
| `PriceAbove`, `PriceOver`, `PriceAfter`, `PriceGreaterThan` | `>` |
| `MaxPrice`, `ToPrice`, `UntilPrice`, `EndPrice`, `PriceLessThanOrEqualTo` | `<=` |
| `PriceBelow`, `PriceUnder`, `PriceBefore`, `PriceLessThan` | `<` |
| `PriceBetween` (2 values) | `BETWEEN` |
| `PriceNotEqualTo` | `<>` |
| `NameContains`, `NameStartsWith`, `NameEndsWith` | Case-insensitive `LIKE` |
| `NotesIsNull`, `NotesIsNotNull` | `IS NULL`, `IS NOT NULL` |

- Multiple filters are combined with `AND`
- These also work in the query string without a property, but only properties are included in generated DTOs
- **A name that doesn't match a field is ignored and returns unfiltered results.** Always test a new filter with a value that excludes rows
- For anything else use `[QueryDbField(Template = "...", Field = "...")]`, or a custom implementation

Every Query API also supports:

| Parameter | Example |
|---|---|
| Sort | `orderBy=-Price,Name` (`-` for descending) |
| Page | `skip=20&take=10` |
| Total | `include=total`, otherwise `total` is 0 |
| Fields | `fields=Id,Name`. Others are returned with their default value |

## Custom implementations

Only when the DTOs can't express it, add a method for the same Request DTO to a Service, which replaces the generated one:

```csharp
public class ProductServices(IAutoQueryDb autoQuery) : Service
{
    public async Task<object> Any(QueryProducts request)
    {
        using var db = autoQuery.GetDb(request, Request);
        var q = autoQuery.CreateQuery(request, Request, db);
        q.And(x => x.Price > 0);
        return await autoQuery.ExecuteAsync(request, q, Request, db);
    }
}
```

Docs: [querying](https://docs.servicestack.net/autoquery/rdbms), [CRUD](https://docs.servicestack.net/autoquery/crud), [migrations](https://docs.servicestack.net/ormlite/db-migrations)
