# Wolfgang.Etl Framework

The Wolfgang.Etl framework is a set of .NET libraries for building ETL (Extract, Transform, Load) pipelines. Each pipeline stage is built on abstract base classes that provide cancellation, progress reporting, pagination, and async streaming out of the box. Stages are wired together using `IAsyncEnumerable<T>`, creating a lazy, pull-based pipeline where items flow one at a time without buffering the entire dataset in memory.

## How the Pipeline Works

The pipeline uses a **pull model**. The loader drives execution:

```csharp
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

1. The loader calls `LoadAsync`, which starts enumerating items
2. Each pull triggers the transformer to yield the next transformed item
3. Each transformer pull triggers the extractor to read and yield the next source item

No intermediate collections. Memory usage stays constant regardless of dataset size.

## Packages

The framework ships as several focused NuGet packages. See [Installation](getting-started/installation.md) for the full list and install commands, or browse [Libraries](libraries/index.md) for what each format-specific package does.

## Built-in Capabilities

The `Wolfgang.Etl.Abstractions` package contains the interfaces (`IExtractAsync`, `ITransformAsync`, `ILoadAsync` and their cancellation/progress variants) that every component in the framework is built on. These interfaces are what makes the design flexible by allowing users to swap out one component for another. In addition to the interfaces, the library contains abstract base classes (`ExtractorBase`, `TransformerBase`, `LoaderBase`) that implement a lot of the boilerplate code, combined with the [TestKit](reference/testkit.md) making developing your own libraries easier.

Every extractor, transformer, and loader built on the base classes exposes these features:

| Feature | Description |
|---------|-------------|
| **Cancellation** | Pass a `CancellationToken` to any async method |
| **Progress reporting** | Pass an `IProgress<TProgress>` to receive periodic callbacks |
| **Skip items** | Set `SkipItemCount` to skip the first N items (the base class carries and validates the setting; the worker method applies it, as every shipped library does) |
| **Limit items** | Set `MaximumItemCount` to stop after N items (validated by the base class, applied by the worker method) |
| **Async streaming** | Items flow one at a time via `IAsyncEnumerable<T>` |
| **Interchangeability** | Any extractor can replace any other extractor of the same `TSource` |

## What You Need to Build an ETL

| Component | Count | Description |
|-----------|-------|-------------|
| Source type | 1 | A class/record representing the raw data |
| Destination type | 1 | A class/record representing the target data |
| Extractor | 1 | Reads source data and yields `IAsyncEnumerable<TSource>` |
| Transformer | 1-N | Converts `TSource` to `TDestination` |
| Loader | 1 | Consumes `IAsyncEnumerable<TDestination>` and writes to the target |

!!! tip "Every ETL has a transformer stage"
    When no transformation is needed — for example, reading a fixed width file and writing it to a CSV file — use [`PassThroughTransformer<T>`](https://chris-wolfgang.github.io/ETL-Transformers/api/Wolfgang.Etl.Transformers.PassThroughTransformer-1.html) from `Wolfgang.Etl.Transformers`. It pulls each item from the extractor and yields it unchanged, preserving the three-stage shape.

    Connecting the loader directly to the extractor is an antipattern: it breaks the three-stage shape the rest of the framework is built around, and adding a transformer later (for logging, validation, enrichment, rate limiting, etc.) requires restructuring the pipeline.


## Quick Links

- **[Installation](getting-started/installation.md)** — get started with NuGet packages
- **[Your First ETL](getting-started/your-first-etl.md)** — build an end-to-end pipeline using pre-built libraries
- **[Your First Extractor](getting-started/your-first-extractor.md)** — build a custom extractor from scratch
- **[Your First Transformer](getting-started/your-first-transformer.md)** — build a custom transformer from scratch
- **[Your First Loader](getting-started/your-first-loader.md)** — build a custom loader from scratch
- **[Architecture](architecture.md)** — base classes, interfaces, and design patterns
- **[Libraries](libraries/index.md)** — FixedWidth, DbClient, XML, JSON and TestKit overviews
- **[Guides](guides/index.md)** — pipeline composition, error handling, progress, performance
