# Progress Reporting

Every ETL component built on the Abstractions base classes can report progress to a caller-supplied `IProgress<TProgress>`. This guide covers how to consume progress, tune how often it fires, define custom report types, and integrate with a console UI. For the TestKit patterns used to assert on progress callbacks in unit tests, see [TestKit](../reference/testkit.md).


## The IProgress pattern

All ETL components support the standard .NET `IProgress<T>` pattern. Each component provides four overloads of its main method:

| Overload | Description |
|----------|-------------|
| `ExtractAsync()` | No cancellation, no progress |
| `ExtractAsync(CancellationToken)` | Cancellation only |
| `ExtractAsync(IProgress<TProgress>)` | Progress only |
| `ExtractAsync(IProgress<TProgress>, CancellationToken)` | Both |

The same four overloads exist for `LoadAsync` and `TransformAsync`.


## Basic progress reporting

Pass an `IProgress<TProgress>` to receive periodic progress callbacks:

```csharp
var progress = new Progress<FixedWidthReport>(report =>
{
    Console.WriteLine
    (
        $"Extracted {report.CurrentItemCount} items, " +
        $"line {report.CurrentLineNumber}"
    );
});

await foreach (var record in extractor.ExtractAsync(progress, cancellationToken))
{
    Process(record);
}
```

For loaders:

```csharp
var loadProgress = new Progress<FixedWidthReport>(report =>
{
    Console.WriteLine($"Loaded {report.CurrentItemCount} records.");
});

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cancellationToken),
        cancellationToken
    ),
    loadProgress,
    cancellationToken
);
```

Progress callbacks fire on a background thread at the configured `ReportingInterval`. The component's state properties (`CurrentItemCount`, `CurrentLineNumber`, and so on) are read atomically, so the callback always sees a consistent snapshot.


## ReportingInterval

`ReportingInterval` controls how frequently progress callbacks fire. It is an `int` property (milliseconds) on every extractor, transformer, and loader, configured through the stage's options record when it is constructed:

```csharp
var extractor = new JsonLineExtractor<MyRecord>
(
    stream,
    new JsonLineExtractorOptions { ReportingInterval = 500 } // Milliseconds
);
```

The default is 1000 (one second). Lower values give smoother UI updates at the cost of more callback overhead. Higher values reduce overhead for batch workloads where an occasional progress log is enough.


## Report types

Every progress type derives from the `Report` base class in `Wolfgang.Etl.Abstractions`:

```csharp
public record Report
{
    public Report(int currentItemCount);
    public Report(int currentItemCount, DateTimeOffset? startedAt, TimeSpan elapsed, int? totalItemCount = null);

    public int CurrentItemCount { get; }
    public DateTimeOffset? StartedAt { get; init; }   // when the first item was processed
    public TimeSpan Elapsed { get; init; }            // time since then
    public int? TotalItemCount { get; init; }         // set it when the total is known up front

    public double ItemsPerSecond { get; }             // derived from CurrentItemCount and Elapsed
    public double? PercentComplete { get; }           // null unless TotalItemCount is set
    public TimeSpan? EstimatedRemaining { get; }      // null unless TotalItemCount is set
}
```

(Signatures only.) A stage fills the timing values by calling the four-argument constructor from `CreateProgressReport()` with the base class's protected `StartedAt` and `Elapsed`; the convenience bases `ExtractorBase<TSource>`, `TransformerBase<TSource, TDestination>` and `LoaderBase<TDestination>` already do this.

Each library defines its own `Report` subclass with properties relevant to that format — line numbers for FixedWidth, command text and elapsed time for DbClient, skipped-item counts for JSON and XML, and so on. The [Report and TProgress](../architecture.md#report-and-tprogress) table on the Architecture page lists each library's report type and its extra properties.


## Monitoring all pipeline stages

Each stage reports its own progress independently. Pass a separate `IProgress<TProgress>` to each component to monitor the whole pipeline:

```csharp
var extractProgress = new Progress<FixedWidthReport>(r =>
    logger.LogInformation("Extracted: {Count} items", r.CurrentItemCount)
);

var transformProgress = new Progress<Report>(r =>
    logger.LogInformation("Transformed: {Count} items", r.CurrentItemCount)
);

var loadProgress = new Progress<JsonReport>(r =>
    logger.LogInformation("Loaded: {Count} items", r.CurrentItemCount)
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

Each stage's progress type can differ — the extractor reports `FixedWidthReport`, the transformer reports `Report`, and the loader reports `JsonReport`. The framework lets each component use its own report type.


## Custom progress types

To add domain-specific information to progress reports, create a custom report type, use it as the `TProgress` type argument of the base class, and override `CreateProgressReport`. Library classes such as `FixedWidthExtractor<TRecord>` fix their own report type (`FixedWidthReport`), so a custom report belongs on your own `ExtractorBase<TSource, TProgress>` (or transformer / loader) subclass:

```csharp
public record ImportProgress : Report
{
    public ImportProgress
    (
        int currentItemCount,
        int skippedCount,
        long lineNumber,
        string currentFileName
    )
        : base(currentItemCount)
    {
        SkippedCount = skippedCount;
        LineNumber = lineNumber;
        CurrentFileName = currentFileName;
    }



    public int SkippedCount { get; }
    public long LineNumber { get; }
    public string CurrentFileName { get; }
}

public class CustomerFileExtractor : ExtractorBase<CustomerRecord, ImportProgress>
{
    private readonly TextReader _reader;
    private long _lineNumber;



    // Pass options to base(options) so callers can set SkipItemCount,
    // MaximumItemCount and ReportingInterval
    public CustomerFileExtractor
    (
        TextReader reader,
        string fileName,
        ExtractorOptions? options = null
    )
        : base(options)
    {
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
        CurrentFileName = fileName;
    }



    public string CurrentFileName { get; }



    protected override async IAsyncEnumerable<CustomerRecord> ExtractWorkerAsync
    (
        [EnumeratorCancellation] CancellationToken token
    )
    {
        var skipBudget = SkipItemCount;

        string? line;
        while ((line = await _reader.ReadLineAsync().ConfigureAwait(false)) is not null)
        {
            token.ThrowIfCancellationRequested();
            Interlocked.Increment(ref _lineNumber);

            if (string.IsNullOrWhiteSpace(line))
            {
                IncrementCurrentSkippedItemCount();
                continue;
            }

            // The base class validates SkipItemCount and MaximumItemCount;
            // the worker applies them
            if (skipBudget > 0)
            {
                skipBudget--;
                IncrementCurrentSkippedItemCount();
                continue;
            }

            IncrementCurrentItemCount();
            yield return CustomerRecord.Parse(line);

            if (CurrentItemCount >= MaximumItemCount)
            {
                break;
            }
        }
    }



    // Called on the progress timer's thread, so read the counter atomically
    protected override ImportProgress CreateProgressReport() =>
        new
        (
            CurrentItemCount,
            CurrentSkippedItemCount,
            Interlocked.Read(ref _lineNumber),
            CurrentFileName
        );
}
```

The same pattern works for transformers and loaders — subclass the base class you need and override `CreateProgressReport` to return your custom report type.


## Progress bar integration

A worked example integrating progress reporting with a console progress bar:

```csharp
var totalLines = File.ReadLines("data.txt").Count();

var progress = new Progress<FixedWidthReport>(report =>
{
    var percent = totalLines > 0
        ? (double)report.CurrentLineNumber / totalLines * 100
        : 0;

    var bar = new string('#', (int)(percent / 2));
    Console.Write
    (
        $"\r[{bar,-50}] {percent:F1}% " +
        $"({report.CurrentItemCount} items, " +
        $"{report.CurrentSkippedItemCount} skipped)"
    );
});

var extractor = new FixedWidthExtractor<MyRecord>
(
    stream,
    new FixedWidthExtractorStreamOptions<MyRecord> { ReportingInterval = 200 } // Update 5 times per second
);

await foreach (var record in extractor.ExtractAsync(progress, cancellationToken))
{
    await ProcessAsync(record);
}

Console.WriteLine(); // New line after progress bar
Console.WriteLine($"Done. {extractor.CurrentItemCount} items extracted.");
```

Libraries like [Spectre.Console](https://spectreconsole.net/) provide richer progress widgets that plug in the same way — route each progress callback into your chosen UI library.


## Testing progress reporting

Progress callbacks fire asynchronously, which makes them awkward to assert on directly. The TestKit package provides:

- **`ManualProgressTimerCore`** (attached with `WithManualProgressTimer`) — lets your test fire the progress callback on demand with `Tick()`, making callback timing deterministic. It works through the base class, so the component needs no timer-injection code.
- **`ManualTimeSource`** (attached with `WithTimeSource`) — freezes the clock behind `Report.Elapsed`, `ItemsPerSecond` and `EstimatedRemaining`.
- **Contract test base classes** (`ExtractorBaseContractTests`, `TransformerBaseContractTests`, `LoaderBaseContractTests`) — automatically verify that your component's progress callbacks fire correctly without you writing the assertions yourself.

See [TestKit § Progress Timing in Tests](../reference/testkit.md#progress-timing-in-tests) for an example.


## See Also

- [Pipeline Composition](pipeline-composition.md) — the full pipeline-level progress example
- [Performance](performance.md) — tuning `ReportingInterval` for throughput
- [TestKit](../reference/testkit.md) — asserting on progress callbacks in tests
