# Your First ETL

This guide builds a complete end-to-end ETL pipeline using libraries that already exist — no custom extractor or loader required. The scenario: read employee records from a SQL Server database table and write them to a single JSON file.

By the end you will have a runnable program that demonstrates the framework's three-stage pipeline shape: extractor → transformer → loader.


## Prerequisites

- A supported [.NET SDK](https://dotnet.microsoft.com/download). The framework's `Wolfgang.Etl.Abstractions` package runs on .NET Framework 4.6.2+, .NET Core 3.1, and .NET 5+ (or any runtime supporting `netstandard2.0`). Individual library packages may have a narrower matrix — see [Installation](installation.md) and the relevant [Libraries](../libraries/index.md) page.
- A SQL Server instance with an `Employees` table (any provider works — `Microsoft.Data.SqlClient` is the default in this example)

Three NuGet packages do all the heavy lifting — the two framework libraries and the SQL Server provider:

```bash
dotnet add package Wolfgang.Etl.DbClient
dotnet add package Wolfgang.Etl.Json
dotnet add package Microsoft.Data.SqlClient
```

`Wolfgang.Etl.Abstractions` is pulled in automatically as a transitive dependency.


## Step 1: Define your record type

The record type matches the columns of the `Employees` table you want to extract:

```csharp
using System.ComponentModel.DataAnnotations.Schema; // [Column]

public record Employee
{
    [Column("id")]         public int Id { get; set; }
    [Column("first_name")] public string? FirstName { get; set; }
    [Column("last_name")]  public string? LastName { get; set; }
    [Column("email")]      public string? Email { get; set; }
    [Column("hire_date")]  public DateTime HireDate { get; set; }
}
```

Without `[Column]` attributes, a column binds to a property only when the names match ignoring case: `id` binds to `Id` and `email` to `Email`, but `first_name` does **not** bind to `FirstName` — the property is silently left at its default (`null`, or `0001-01-01` for `HireDate`). Once a type has `[Column]` attributes, each attribute names the column its property reads. Aliasing the columns in the SQL (`SELECT first_name AS FirstName, ...`) works too. Use `record` for value equality and a clean `ToString()` for free.


## Step 2: Build a pass-through transformer

Every ETL has a transformer stage — even when you do not need to convert the data. For this scenario the source and destination types are the same (`Employee` → `Employee`), so the transformer is a thin pass-through.

```csharp
public class EmployeePassThrough : TransformerBase<Employee, Employee, Report>
{
    protected override async IAsyncEnumerable<Employee> TransformWorkerAsync
    (
        IAsyncEnumerable<Employee> items,
        [EnumeratorCancellation] CancellationToken token
    )
    {
        await foreach (var employee in items.WithCancellation(token).ConfigureAwait(false))
        {
            IncrementCurrentItemCount();
            yield return employee;
        }
    }



    protected override Report CreateProgressReport() => new(CurrentItemCount);
}
```

For brevity this pass-through has no constructor that takes `TransformerOptions`, so `SkipItemCount` and `MaximumItemCount` stay at their defaults and the worker does not apply them. A reusable transformer passes the options to `base(options)` and applies both in its worker, as [Your First Transformer](your-first-transformer.md) shows.

!!! tip "Use the built-in PassThroughTransformer&lt;T&gt; in real code"
    The class above is written out so you can see what a transformer does. `Wolfgang.Etl.Transformers` ships the same thing ready-made — add the package (`dotnet add package Wolfgang.Etl.Transformers`) and the whole step becomes one line: `var transformer = new PassThroughTransformer<Employee>();`.


## Step 3: Wire and run the pipeline

```csharp
const string connectionString = "Server=.;Database=YourDb;Integrated Security=true;TrustServerCertificate=true";
using var cts = new CancellationTokenSource();

// Open the connection -- the DbExtractor never opens or closes it
await using var connection = new SqlConnection(connectionString);
await connection.OpenAsync(cts.Token);

// Extractor: SQL Server -> Employee
var extractor = new DbExtractor<Employee>
(
    connection,
    "SELECT id, first_name, last_name, email, hire_date FROM employees",
    new DbExtractorOptions(),
    logger: extractorLogger
);

// Transformer: pass-through
var transformer = new EmployeePassThrough();

// Loader: Employee -> JSON array file
await using var fileStream = File.Create("employees.json");
var loader = new JsonSingleStreamLoader<Employee>(fileStream, loaderLogger);

// Wire and run
await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cts.Token),
        cts.Token
    ),
    cts.Token
);
```

That is the entire pipeline. The loader pulls items through the transformer from the extractor on demand — no buffering, no intermediate collections, memory usage stays constant regardless of how many rows the table has.

The output `employees.json` is a JSON array:

```json
[{"Id":1,"FirstName":"Alice","LastName":"Smith","Email":"alice@example.com","HireDate":"2020-01-15T00:00:00"},{"Id":2,"FirstName":"Bob","LastName":"Jones","Email":"bob@example.com","HireDate":"2019-03-22T00:00:00"}]
```


## Variation: choose the output format at runtime

The extractor and transformer do not care which loader is on the other end of the pipeline — every loader for `Employee` honors the same contract. That means you can decide the output format at run time and assign the corresponding loader to a single variable.

This variation extends the pipeline above to accept a `--format json|csv` command-line argument and pick the matching loader. Steps 1 and 2 are unchanged; only the wiring changes.

Add the CSV package alongside the JSON one:

```bash
dotnet add package Wolfgang.Etl.Csv
```

Then type the loader variable as `ILoadWithCancellationAsync<Employee>` and assign whichever concrete instance matches the requested format. The rest of the pipeline does not change. (`CsvLoader<T>` writes through a `StreamWriter`, while the JSON loaders take the `Stream` itself; each loader also takes its own typed `ILogger<...>`.)

```csharp
// args[0] is "json" or "csv"
var format = args.Length > 0 ? args[0] : "json";
var path = $"employees.{format}";

await using var fileStream = File.Create(path);
await using var fileWriter = new StreamWriter(fileStream);

ILoadWithCancellationAsync<Employee> loader = format switch
{
    "json" => new JsonSingleStreamLoader<Employee>(fileStream, jsonLoaderLogger),
    "csv"  => new CsvLoader<Employee>(fileWriter, csvLoaderLogger),
    _      => throw new ArgumentException($"Unknown format: {format}")
};

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cts.Token),
        cts.Token
    ),
    cts.Token
);
```

`ILoadWithCancellationAsync<Employee>` is the framework interface every cancellation-aware loader implements (see [Architecture](../architecture.md#interfaces) for the full diamond). Because the variable is typed as the interface — not as `JsonSingleStreamLoader<Employee>` or `CsvLoader<Employee>` — the same `LoadAsync` call drives whichever loader was selected.

The same swap works in the other direction: keep the loader fixed and swap the extractor at run time when the source format depends on configuration. Any extractor of `TSource` can replace any other extractor of the same `TSource`.


## What's next

You just built an ETL using two pre-built libraries. When you need to do more:

- **[Your First Extractor](your-first-extractor.md)** — build a custom extractor when no library exists for your source format
- **[Your First Transformer](your-first-transformer.md)** — build a custom transformer for your domain-specific mapping logic
- **[Your First Loader](your-first-loader.md)** — build a custom loader when no library exists for your destination format
- **[Pipeline Composition](../guides/pipeline-composition.md)** — variations on the basic pattern: chaining multiple transformers, cancellation, progress reporting, error handling, the full worked example
- **[Libraries](../libraries/index.md)** — what extractors and loaders are available out of the box (FixedWidth, DbClient, XML, JSON, and more)
- **[Architecture](../architecture.md)** — the layered design that makes components from different libraries swappable
