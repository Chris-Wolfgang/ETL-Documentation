# Performance

This guide covers framework-level performance characteristics and practical tips that apply across the libraries. For per-library optimizations (span-based parsing, compiled delegates, zero-copy field slicing, and so on), see each library's README.


## Memory Model

The framework's pull-based `IAsyncEnumerable<T>` pipeline processes items one at a time. No intermediate collections are created between pipeline stages. This means:

- **Constant peak live memory** regardless of file size
- Gen2 heap pressure stays flat from 0 to 1M+ records
- The only scaling factor is the size of a single record, not the total dataset

This holds true as long as you do not materialize the `IAsyncEnumerable` into a list or array. The pipeline is designed for streaming — items enter, flow through, and exit without accumulating.


## General Performance Tips

### Use the Stream constructor when available

When a library offers both a `Stream` constructor and a `TextReader` constructor, prefer the `Stream` one — libraries typically configure a larger read buffer internally than the `StreamReader` default buffer. If you need to use a `TextReader` constructor, wrap your stream in a `StreamReader` with an explicitly larger buffer:

```csharp
// Preferred: use the Stream constructor
using var stream = File.OpenRead("data.txt");
var extractor = new FixedWidthExtractor<MyRecord>(stream, logger: logger);
```

```csharp
// Alternative: manual large buffer with TextReader constructor
using var stream = File.OpenRead("data.txt");
using var reader = new StreamReader
(
    stream,
    encoding: Encoding.UTF8,
    detectEncodingFromByteOrderMarks: true,
    bufferSize: 65536
);
var extractor = new FixedWidthExtractor<MyRecord>(reader, logger);
```

### Use SkipItemCount and MaximumItemCount instead of LINQ

The base class properties `SkipItemCount` and `MaximumItemCount` are implemented inside each component's worker (`ExtractWorkerAsync`, `TransformWorkerAsync`, `LoadWorkerAsync`). Set them through the stage's options record when you construct it. Compared with LINQ's `Skip()` / `Take()` on the output:

- **The stage counts them.** Skipped items show up in `CurrentSkippedItemCount` and in progress reports; items dropped by `Skip()` downstream are invisible to the stage.
- **No extra package.** On targets below .NET 10, `Skip()` / `Take()` over `IAsyncEnumerable<T>` need the `System.Linq.Async` package.
- **A component can skip cheaply where its source allows it.** A database extractor can push the skip into the query, for example. Whether skipped items are still read or parsed depends on the component: `JsonLineExtractor` deserializes every line before consulting the skip budget, so that blank, malformed or `null` lines do not use it up.

`MaximumItemCount` and `Take()` both stop pulling from the source once the limit is reached.

```csharp
// Preferred: the extractor skips and limits, and reports the skipped count
var extractor = new JsonLineExtractor<MyRecord>
(
    stream,
    new JsonLineExtractorOptions { SkipItemCount = 1000, MaximumItemCount = 500 }
);

// Same items from an extractor without the options, but the 1000 skipped records
// are not counted by the stage, and System.Linq.Async is needed below .NET 10
var plainExtractor = new JsonLineExtractor<MyRecord>(stream);
var items = plainExtractor
    .ExtractAsync(cancellationToken)
    .Skip(1000)
    .Take(500);
```

### Avoid materializing IAsyncEnumerable into lists

The entire framework is designed for streaming. Materializing the async enumerable into a `List<T>` or array defeats the constant-memory model:

```csharp
var transformer = new PassThroughTransformer<MyRecord>();

// Bad: loads entire dataset into memory
var allRecords = new List<MyRecord>();
await foreach (var record in extractor.ExtractAsync(cancellationToken))
{
    allRecords.Add(record);
}
await loader.LoadAsync
(
    transformer.TransformAsync(allRecords.ToAsyncEnumerable(), cancellationToken),
    cancellationToken
);

// Good: stream from the extractor through the transformer into the loader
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

### Keep record types simple

Record types with complex computed properties, lazy initialization, or heavy constructor logic add overhead per item. Use simple POCOs with auto-properties:

```csharp
// Good: simple POCO
public record CustomerRecord
{
    [FixedWidthField(0, 30)]
    public string? Name { get; set; }

    [FixedWidthField(1, 10)]
    public int Id { get; set; }
}

// Bad: computed property runs on every access
public record CustomerRecord
{
    [FixedWidthField(0, 30)]
    public string? Name { get; set; }

    [FixedWidthField(1, 10)]
    public int Id { get; set; }

    // This getter runs expensive logic
    public string DisplayName => ComputeDisplayName(Name, Id);
}
```

### Tune ReportingInterval

Progress reporting fires on a background thread at `ReportingInterval` milliseconds. A very low interval (e.g., 50 ms) can add contention on shared state reads. For maximum throughput in batch scenarios, increase the interval or omit progress reporting entirely:

```csharp
// High-throughput batch: no progress reporting
await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cancellationToken),
        cancellationToken
    ),
    cancellationToken
);

// Interactive: report every 500 ms (set at construction)
var interactive = new JsonLineExtractor<MyRecord>
(
    stream,
    new JsonLineExtractorOptions { ReportingInterval = 500 }
);

await foreach (var record in interactive.ExtractAsync(progress, cancellationToken))
{
    Process(record);
}
```


## Profiling Your Pipeline

When optimizing, measure before and after. The framework's constant-memory model means you should focus on:

1. **Throughput** (records/second) — use `Stopwatch` around the `LoadAsync` call
2. **Allocation rate** — use `dotnet-counters` or BenchmarkDotNet with `MemoryDiagnoser`
3. **GC pressure** — monitor Gen0/Gen1/Gen2 collection counts

```csharp
var sw = Stopwatch.StartNew();

await loader.LoadAsync
(
    transformer.TransformAsync
    (
        extractor.ExtractAsync(cancellationToken),
        cancellationToken
    ),
    cancellationToken
);

sw.Stop();

logger.LogInformation
(
    "Processed {Count} records in {Elapsed:F2}s ({Rate:F0} records/sec)",
    extractor.CurrentItemCount,
    sw.Elapsed.TotalSeconds,
    extractor.CurrentItemCount / sw.Elapsed.TotalSeconds
);
```


## Library-specific performance

Each library has its own performance characteristics and optimizations — span-based parsing, compiled accessor delegates, larger I/O buffers, and multi-TFM fast paths on net8.0+ where span APIs are available. The specifics live in each library's README, along with benchmark numbers for that library's workloads:

- [ETL-FixedWidth README](https://github.com/Chris-Wolfgang/ETL-FixedWidth#readme)
- [ETL-Json README](https://github.com/Chris-Wolfgang/ETL-Json#readme)
- [ETL-Xml README](https://github.com/Chris-Wolfgang/ETL-Xml#readme)
- [Etl-DbClient README](https://github.com/Chris-Wolfgang/Etl-DbClient#readme)

If you are processing high volumes and performance is critical, target `net8.0` or later — most libraries have span-based fast paths on newer TFMs that fall back to string-based implementations on netstandard2.0.


## See Also

- [Pipeline Composition](pipeline-composition.md) — streaming pipeline architecture
- [Custom Parsers & Converters](custom-parsers.md) — customizing parsing and serialization hooks
- [Progress Reporting](progress-reporting.md) — tuning `ReportingInterval`
