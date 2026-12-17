# Wolfgang.Etl.DbClient

ADO.NET database extractor and loader.

| | |
|---|---|
| **NuGet** | `Wolfgang.Etl.DbClient` |
| **Version** | ![NuGet](https://img.shields.io/nuget/v/Wolfgang.Etl.DbClient) |
| **Dependencies** | Wolfgang.Etl.Abstractions, Dapper, Microsoft.Extensions.Logging.Abstractions, System.ComponentModel.Annotations, Microsoft.Bcl.AsyncInterfaces (older targets) |
| **Target Frameworks** | net462, net472, net48, net481, netstandard2.0, net5.0, net6.0, net7.0, net8.0, net9.0, net10.0, net11.0 |
| **Source** | [Etl-DbClient](https://github.com/Chris-Wolfgang/Etl-DbClient) |

## What it does

Streams records from any ADO.NET-compatible database, and writes records back inside a transaction — one command per record by default, or batched: `BatchSize` buffers up to N records per Dapper `ExecuteAsync` call, which reuses the command setup but still executes once per record, while `InsertBatchSize` generates one multi-row `INSERT … VALUES` statement. Works with SQL Server, PostgreSQL, SQLite, MySQL, Oracle — anything with a `DbConnection` provider.

Records can be bound via hand-written SQL, parameterized SQL, or auto-generated SELECT/INSERT from `[Table]` and `[Column]` attributes on your record type. Connection and transaction ownership are separate choices. **Connection:** by default you pass an open `DbConnection` and the library never opens or closes it; alternatively, construct the extractor or loader from a `DbProviderFactory` and a connection string (the overloads that also take `DbExtractorOptions` / `DbLoaderOptions`), or set `ManageConnection`, and it opens and closes the connection itself. **Transaction:** pass a `DbTransaction` to the loader and it never commits or rolls back; without one, the loader begins its own transaction, commits on success and rolls back on failure. For a loader-owned transaction with `BatchSize` = 1, `BatchCommitSize` commits every N rows instead — a later failure then rolls back only the current chunk, not the chunks already committed.

## When to use it

- **Reading from a database** as the source of an ETL pipeline (any relational DB with ADO.NET support)
- **Writing to a database** as the destination — `WriteMode.Insert` (the default) or `WriteMode.Update`; there is no upsert or merge mode
- When you want **transaction isolation control** — the loader respects a caller-supplied `DbTransaction`
- When you want **result-set streaming** rather than buffering the whole query result in memory

## When to use something else

- For bulk insert of millions of rows, use the database's native bulk-load API (e.g. `SqlBulkCopy` for SQL Server) rather than row-by-row `INSERT`. For SQL Server, [`Wolfgang.Etl.SqlBulkCopy`](https://github.com/Chris-Wolfgang/ETL-SqlBulkCopy) provides `SqlBulkCopyLoader<TRecord>` for exactly this case.
- For schema migrations, use a migration tool (EF Core migrations, Flyway, DbUp) — this library is for data movement, not schema evolution.

## Quick example

```csharp
await using var connection = new SqlConnection(connectionString);
await connection.OpenAsync(cancellationToken);

var extractor = new DbExtractor<CustomerRecord>
(
    connection,
    "SELECT id, first_name, last_name FROM customers WHERE active = @active",
    new Dictionary<string, object> { ["active"] = true },
    new DbExtractorOptions()
);

await foreach (var customer in extractor.ExtractAsync(cancellationToken))
{
    // ...
}

public record CustomerRecord
{
    [Column("id")]         public int Id { get; set; }
    [Column("first_name")] public string? FirstName { get; set; }
    [Column("last_name")]  public string? LastName { get; set; }
}
```

`[Column]` (from `System.ComponentModel.DataAnnotations.Schema`) maps each snake_case column to its property. Without it a column binds only to a property whose name matches ignoring case, so `first_name` would not reach `FirstName`.

## More detail

- **API reference** — see the [Etl-DbClient README](https://github.com/Chris-Wolfgang/Etl-DbClient#readme) and XML doc comments on the public types
- **Examples** — see the [`examples/` folder](https://github.com/Chris-Wolfgang/Etl-DbClient/tree/main/examples) in the source repo
- **Release notes** — [Releases](https://github.com/Chris-Wolfgang/Etl-DbClient/releases)
