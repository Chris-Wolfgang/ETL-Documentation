# Pipeline Composition

This guide shows how to wire an extractor, transformer, and loader together into a complete ETL pipeline. The design uses lazy evaluation and a pull-based model — the loader drives the pipeline, pulling items through the transformer from the extractor.

## The Pull Model

```
Loader.LoadAsync(transformer.TransformAsync(extractor.ExtractAsync()))
```

When the loader starts enumerating items:

1. It pulls from the transformer's `IAsyncEnumerable<TDestination>`
2. The transformer pulls from the extractor's `IAsyncEnumerable<TSource>`
3. The extractor reads from the data source and yields items one at a time

No buffering. No intermediate collections. Items flow through the pipeline one at a time, keeping memory usage constant regardless of dataset size.


## Defining Your Data Types

An ETL typically needs:

- A **source type** representing the raw data from the extractor
- A **destination type** representing the data the loader writes
- Optionally, they can be the same type if no transformation is needed (see [When You Do Not Need to Transform Data](#when-you-do-not-need-to-transform-data) below)

```csharp
// Source: what the extractor yields
public record SourcePerson
{
    public string? first_name { get; set; }
    public string? last_name { get; set; }
    public string? date_of_birth { get; set; }
}

// Destination: what the loader writes
public record DestinationContact
{
    public string? FullName { get; set; }
    public DateTime? BirthDate { get; set; }
}
```

### Type flow

The type parameters enforce a clear data flow through the pipeline:

![Type flow: Extractor<TSource> to Transformer<TSource, TDestination> to Loader<TDestination>](../assets/pipeline-type-flow-light.svg#only-light)
![Type flow: Extractor<TSource> to Transformer<TSource, TDestination> to Loader<TDestination>](../assets/pipeline-type-flow-dark.svg#only-dark)

With chained transformers, each intermediate type must match:

![Chained transformer type flow: Extractor<A> through Transformer<A,B>, Transformer<B,C>, Transformer<C,D> to Loader<D>](../assets/pipeline-type-flow-chained-light.svg#only-light)
![Chained transformer type flow: Extractor<A> through Transformer<A,B>, Transformer<B,C>, Transformer<C,D> to Loader<D>](../assets/pipeline-type-flow-chained-dark.svg#only-dark)

The compiler verifies that every link is type-compatible. If you wire a `Transformer<A, B>` into a `Transformer<C, D>`, the code does not compile.


## Building the Transformer

The transformer converts `TSource` to `TDestination`. The recommended way to build one is to inherit from `TransformerBase<TSource, TDestination, TProgress>`, which handles orchestration (progress reporting, cancellation wiring, configuration validation, progress timer setup) and leaves you to implement a single `TransformWorkerAsync` method. That is what this guide does.

Inheritance from the base class is **optional**. The same choice exists for extractors and loaders — see [Your First Extractor](../getting-started/your-first-extractor.md#interfaces-vs-the-base-class) and [Your First Loader](../getting-started/your-first-loader.md#interfaces-vs-the-base-class) for the full "Interfaces vs. the Base Class" discussion. You can implement any of the four transformer interfaces (`ITransformAsync`, `ITransformWithCancellationAsync`, `ITransformWithProgressAsync`, `ITransformWithProgressAndCancellationAsync`) directly if you need full control. The four interfaces form the same diamond shape as the extractor and loader interfaces — see [Architecture](../architecture.md#interfaces).

The remainder of this guide uses `TransformerBase<TSource, TDestination, TProgress>`:

```csharp
public class PersonToContactTransformer
    : TransformerBase<SourcePerson, DestinationContact, Report>
{
    protected override async IAsyncEnumerable<DestinationContact> TransformWorkerAsync
    (
        IAsyncEnumerable<SourcePerson> items,
        [EnumeratorCancellation] CancellationToken token
    )
    {
        await foreach (var person in items.WithCancellation(token).ConfigureAwait(false))
        {
            token.ThrowIfCancellationRequested();

            if (CurrentSkippedItemCount < SkipItemCount)
            {
                IncrementCurrentSkippedItemCount();
                continue;
            }

            var contact = new DestinationContact
            {
                FullName = $"{person.first_name} {person.last_name}",
                BirthDate = DateTime.TryParse(person.date_of_birth, CultureInfo.InvariantCulture, DateTimeStyles.None, out var dob) ? dob : null,
            };

            IncrementCurrentItemCount();
            yield return contact;

            // Stop as soon as the limit is reached, so the item after it is never pulled
            if (CurrentItemCount >= MaximumItemCount)
            {
                break;
            }
        }
    }

    protected override Report CreateProgressReport() => new(CurrentItemCount);
}
```

The same rules apply as extractors:

- Call `IncrementCurrentItemCount()` exactly once per yielded item
- Implement `SkipItemCount` and `MaximumItemCount` yourself
- Respect the `CancellationToken`
- Use `[EnumeratorCancellation]` on the token parameter

### Inline transformations without TransformerBase

For simple one-off transformations, you can use an inline `async IAsyncEnumerable` method instead of creating a full transformer class:

```csharp
async IAsyncEnumerable<DestinationContact> TransformPeople
(
    IAsyncEnumerable<SourcePerson> people,
    [EnumeratorCancellation] CancellationToken token
)
{
    await foreach (var person in people.WithCancellation(token).ConfigureAwait(false))
    {
        yield return new DestinationContact
        {
            FullName = $"{person.first_name} {person.last_name}",
            BirthDate = DateTime.TryParse(person.date_of_birth, CultureInfo.InvariantCulture, DateTimeStyles.None, out var dob)
                ? dob
                : null,
        };
    }
}

// Wire it into the pipeline:
await loader.LoadAsync
(
    TransformPeople(extractor.ExtractAsync(cancellationToken), cancellationToken),
    cancellationToken
);
```

This approach is lightweight but does not provide progress reporting, skip/max support, or contract testability. Use `TransformerBase` for anything reusable or complex.


## Wiring the Pipeline

### Basic pipeline (no progress, no cancellation)

```csharp
// Extract from JSONL
using var sourceStream = File.OpenRead("people.jsonl");
var extractor = new JsonLineExtractor<SourcePerson>(sourceStream, extractorLogger);

// Transform
var transformer = new PersonToContactTransformer();

// Load to JSONL
using var destStream = File.Create("contacts.jsonl");
var loader = new JsonLineLoader<DestinationContact>(destStream, loaderLogger);

// Wire and run
await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync()
    )
);
```

### With cancellation

```csharp
using var cts = new CancellationTokenSource();
cts.CancelAfter(TimeSpan.FromMinutes(5));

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

### With progress reporting

```csharp
var extractProgress = new Progress<JsonReport>(r =>
    Console.WriteLine($"Extracted: {r.CurrentItemCount}")
);

var transformProgress = new Progress<Report>(r =>
    Console.WriteLine($"Transformed: {r.CurrentItemCount}")
);

var loadProgress = new Progress<JsonReport>(r =>
    Console.WriteLine($"Loaded: {r.CurrentItemCount}")
);

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(extractProgress, cancellationToken),
        transformProgress,
        cancellationToken
    ),
    loadProgress,
    cancellationToken
);
```

### With skip and maximum item counts

Skip and maximum counts, like `ReportingInterval`, are construction-time configuration: pass them in the stage's options record.

```csharp
// Skip the first 1000 items and extract only the next 500
var extractor = new JsonLineExtractor<SourcePerson>
(
    sourceStream,
    new JsonLineExtractorOptions { SkipItemCount = 1000, MaximumItemCount = 500 }
);

// Transformers and loaders take the same settings independently, through
// TransformerOptions / LoaderOptions or a library's own options record,
// e.g. new JsonLineLoaderOptions { ReportingInterval = 5000 } to report every 5 seconds
```

(The `SkipItemCount`, `MaximumItemCount` and `ReportingInterval` properties still have setters, but they are obsolete and will be removed.)


## When You Do Not Need to Transform Data

Every ETL has a transformer stage. When no transformation is needed — for example, reading a fixed width file and writing it to a CSV file — do **not** connect the loader directly to the extractor. Skipping the transformer entirely is an antipattern:

- It breaks the three-stage shape the rest of the framework is built around.
- Adding a transformer later (for logging, validation, enrichment, rate limiting, etc.) requires restructuring the pipeline.
- It is harder for readers of the code to see the ETL pattern.

Instead, use [`PassThroughTransformer<T>`](https://chris-wolfgang.github.io/ETL-Transformers/api/Wolfgang.Etl.Transformers.PassThroughTransformer-1.html) from `Wolfgang.Etl.Transformers` — a pass-through transformer that pulls each item from its source enumerable and yields it unchanged:

```csharp
using var sourceStream = File.OpenRead("data.jsonl");
var extractor = new JsonLineExtractor<Person>(sourceStream, extractorLogger);

var transformer = new PassThroughTransformer<Person>();

using var destStream = File.Create("output.json");
var loader = new JsonSingleStreamLoader<Person>(destStream, loaderLogger);

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cancellationToken),
        cancellationToken
    ),
    cancellationToken
);
```


## Chaining Transformers

Prefer many small, focused transformers over one large transformer:

1. **Smaller transformers are easier to test.** Each one has a narrow input/output contract and a single responsibility, which keeps unit tests small and focused.
2. **Smaller transformers are more reusable.** A transformer that validates an `Address`, for example, can be reused in any ETL that produces an `Address` — you just add conversion transformers on either side to adapt from the ERP/CRM/etc. format to `Address` and back. Composing a complex transformation from smaller pieces across projects is much easier than reusing a monolithic transformer.

When several transformers need to be chained together, compose them with `Then(...)` from `Wolfgang.Etl.Transformers` rather than nesting `TransformAsync` calls manually. Each `Then` call joins two transformers into a [`ChainTransformer<TSource, TIntermediate, TDestination>`](https://chris-wolfgang.github.io/ETL-Transformers/api/Wolfgang.Etl.Transformers.ChainTransformer-3.html) (or [`ChainTransformerWithCancellation<...>`](https://chris-wolfgang.github.io/ETL-Transformers/api/Wolfgang.Etl.Transformers.ChainTransformerWithCancellation-3.html) when both sides accept a `CancellationToken`), and the compiler checks that every link lines up:

- The input of the chain is the input of the first transformer.
- The output of transformer N is the input of transformer N+1.
- The output of the chain is the output of the last transformer.

```csharp
using Wolfgang.Etl.Transformers;

var transformer = new CleanDataTransformer()   // SourcePerson   -> CleanPerson
    .Then(new EnrichTransformer())             // CleanPerson    -> EnrichedPerson
    .Then(new MapToContactTransformer());      // EnrichedPerson -> DestinationContact

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cancellationToken),
        cancellationToken
    ),
    cancellationToken
);
```

This gives you a single transformer object you can hand to the loader, while still keeping each step independently testable, reusable, and composable.

To spell the types out, construct the chain directly: `new ChainTransformerWithCancellation<SourcePerson, CleanPerson, EnrichedPerson>(new CleanDataTransformer(), new EnrichTransformer())`. The [Transform Chains](../cookbook/transform-chains.md) recipe builds a complete chain from the package's [`SelectTransformer`](https://chris-wolfgang.github.io/ETL-Transformers/api/Wolfgang.Etl.Transformers.SelectTransformer-2.html) and [`WhereTransformer`](https://chris-wolfgang.github.io/ETL-Transformers/api/Wolfgang.Etl.Transformers.WhereTransformer-1.html).


## Interchangeability

Because all extractors implement the same interfaces, you can swap data sources without changing the rest of the pipeline:

```csharp
// Read from JSONL
var jsonExtractor = new JsonLineExtractor<SourcePerson>(jsonStream, jsonLogger);

// Or read from an XML file -- same TRecord, different source format
var xmlExtractor = new XmlSingleStreamExtractor<SourcePerson>(xmlStream, xmlOptions, xmlLogger);

// Or read from a database -- same TRecord, totally different source model
var dbExtractor = new DbExtractor<SourcePerson>
(
    connection,
    "SELECT first_name, last_name, date_of_birth FROM persons",
    new DbExtractorOptions(),
    logger: dbLogger
);
```

The transformer and loader do not care where the data came from — file, stream, or database. Similarly, you can swap the loader:

```csharp
// Write to JSONL
var jsonLoader = new JsonLineLoader<DestinationContact>(stream, jsonLogger);

// Or write to an XML file -- same TDestination, different destination format
var xmlLoader = new XmlSingleStreamLoader<DestinationContact>(stream, xmlOptions, xmlLogger);

// Or write to a database -- same TDestination, totally different destination model.
// The auto-generated INSERT needs [Table("contacts")] on DestinationContact
// (or use a DbLoader constructor that takes your own command text).
var dbLoader = new DbLoader<DestinationContact>
(
    connection,
    WriteMode.Insert,
    new DbLoaderOptions(),
    logger: dbLogger
);
```


## Complete Example: JSONL to Fixed Width

Reads records from a JSONL file, transforms them (department code lookup, formatting), and writes a fixed-width output file with a header and separator line:

```csharp
// Source record -- matches the JSONL structure
public record SourceEmployee
{
    public string? Name { get; set; }
    public string? Department { get; set; }
    public decimal Salary { get; set; }
    public DateTime HireDate { get; set; }
}

// Destination record -- fixed-width layout
public record OutputEmployee
{
    [FixedWidthField(0, 30)]
    public string? EmployeeName { get; set; }

    [FixedWidthField(1, 4, Header = "Dept")]
    public string? DeptCode { get; set; }

    [FixedWidthField(2, 12, Format = "N2", Alignment = FieldAlignment.Right)]
    public decimal AnnualSalary { get; set; }

    [FixedWidthField(3, 10, Format = "yyyy-MM-dd")]
    public DateTime StartDate { get; set; }
}

// Transformer
public class EmployeeTransformer
    : TransformerBase<SourceEmployee, OutputEmployee, Report>
{
    private static readonly Dictionary<string, string> DeptMap = new()
    {
        ["Engineering"] = "ENGR",
        ["Marketing"] = "MKTG",
        ["Sales"] = "SALE",
    };



    protected override async IAsyncEnumerable<OutputEmployee> TransformWorkerAsync
    (
        IAsyncEnumerable<SourceEmployee> items,
        [EnumeratorCancellation] CancellationToken token
    )
    {
        await foreach (var emp in items.WithCancellation(token).ConfigureAwait(false))
        {
            token.ThrowIfCancellationRequested();

            if (CurrentSkippedItemCount < SkipItemCount)
            {
                IncrementCurrentSkippedItemCount();
                continue;
            }

            var deptKey = emp.Department ?? string.Empty;
            var deptCode = DeptMap.TryGetValue(deptKey, out var code) ? code : "UNKN";

            var output = new OutputEmployee
            {
                EmployeeName = emp.Name,
                DeptCode = deptCode,
                AnnualSalary = emp.Salary,
                StartDate = emp.HireDate,
            };

            IncrementCurrentItemCount();
            yield return output;

            // Stop as soon as the limit is reached, so the item after it is never pulled
            if (CurrentItemCount >= MaximumItemCount)
            {
                break;
            }
        }
    }



    protected override Report CreateProgressReport() =>
        new(CurrentItemCount);
}

// Pipeline wiring
using var sourceStream = File.OpenRead("employees.jsonl");
var extractor = new JsonLineExtractor<SourceEmployee>(sourceStream, extractorLogger);

var transformer = new EmployeeTransformer();

using var destStream = File.Create("employees.dat");
var loader = new FixedWidthLoader<OutputEmployee>
(
    destStream,
    new FixedWidthLoaderStreamOptions { WriteHeader = true, FieldSeparator = '-' },
    loaderLogger
);

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cancellationToken),
        cancellationToken
    ),
    cancellationToken
);
```

This produces a fixed-width file with a header row, separator line, and formatted data.


## Error Handling

Each component is responsible for handling errors within its domain:

- The **extractor** handles source read failures (file not found, network errors, malformed data)
- The **transformer** handles conversion failures (invalid values, missing fields)
- The **loader** handles write failures (disk full, permissions, API errors)

Unhandled exceptions propagate up through the async enumeration chain and surface at the `LoadAsync` call site.


## Testing the Pipeline

Test the pipeline at two levels: each component in isolation (unit tests), and the components wired together (integration tests).

### Unit testing each component

Each extractor, transformer, and loader should have its own unit-test class that verifies it in isolation from the rest of the pipeline. For extractors, loaders and same-type (`T` → `T`) transformers, inherit the contract test base classes from `Wolfgang.Etl.TestKit.Xunit` (`ExtractorBaseContractTests`, `LoaderBaseContractTests`, `TransformerBaseContractTests`): two factory methods give you more than 40 test cases verifying that your component honors the contract shared by every component built on the Abstractions base classes — see [Your First Extractor](../getting-started/your-first-extractor.md#inherit-the-contract-test-base-class) for a complete example.

`PersonToContactTransformer` changes the type (`SourcePerson` → `DestinationContact`), which the transformer contract base does not cover, so test it directly. A `TestExtractor<T>` from `Wolfgang.Etl.TestKit` makes a convenient in-memory source:

```csharp
public class PersonToContactTransformerTests
{
    [Fact]
    public async Task TransformAsync_builds_FullName_from_first_and_last_name()
    {
        var source = new TestExtractor<SourcePerson>
        (
            new[] { new SourcePerson { first_name = "Alice", last_name = "Smith" } }
        );

        var sut = new PersonToContactTransformer();

        var results = new List<DestinationContact>();
        await foreach (var contact in sut.TransformAsync(source.ExtractAsync()))
        {
            results.Add(contact);
        }

        Assert.Equal("Alice Smith", Assert.Single(results).FullName);
    }
}
```

For the full TestKit API — contract test base classes, test doubles (`TestExtractor<T>`, `TestTransformer<T>`, `TestLoader<T>` and more), and deterministic progress timing — see [TestKit](../reference/testkit.md).

### Integration testing the pipeline

Unit tests verify each component behaves correctly on its own. Integration tests verify the components actually wire together and produce the right end-to-end result:

```csharp
[Fact]
public async Task Pipeline_extracts_transforms_and_loads()
{
    // Arrange
    var sourceJson = "[{\"first_name\":\"Alice\",\"last_name\":\"Smith\"}]";
    var sourceStream = new MemoryStream(Encoding.UTF8.GetBytes(sourceJson));
    var destStream = new MemoryStream();

    var extractor = new JsonSingleStreamExtractor<SourcePerson>
    (
        sourceStream,
        NullLogger<JsonSingleStreamExtractor<SourcePerson>>.Instance
    );

    var transformer = new PersonToContactTransformer();

    var loader = new JsonLineLoader<DestinationContact>
    (
        destStream,
        NullLogger<JsonLineLoader<DestinationContact>>.Instance
    );

    // Act
    await loader.LoadAsync
    (
        transformer.TransformAsync
        (
            extractor.ExtractAsync()
        )
    );

    // Assert
    destStream.Position = 0;
    using var reader = new StreamReader(destStream);
    var output = await reader.ReadToEndAsync();

    Assert.Contains("Alice Smith", output);
}
```

Keep integration tests small — a handful of end-to-end cases that confirm the pipeline is wired correctly. The heavy lifting (boundary conditions, cancellation, progress, skip/max counts) is already covered by the component-level contract tests.


## See Also

Step-by-step guides:

- [Your First Extractor](../getting-started/your-first-extractor.md) — build an extractor from scratch
- [Your First Loader](../getting-started/your-first-loader.md) — build a loader from scratch

Related topics:

- [Error Handling](error-handling.md) — handling malformed data in the pipeline
- [Progress Reporting](progress-reporting.md) — monitoring pipeline progress
- [Performance](performance.md) — optimizing pipeline throughput

API reference:

- [Extractor](../reference/extractor.md)
- [Transformer](../reference/transformer.md)
- [Loader](../reference/loader.md)
- [TestKit](../reference/testkit.md) — test doubles and contract tests
