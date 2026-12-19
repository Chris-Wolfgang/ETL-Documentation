type: fix

The extractor, loader and transformer reference pages name the cancellation parameter `token` (its real name) instead of `cancellationToken`, and document the `ArgumentNullException` thrown for a null `items` on every `LoadAsync` and `TransformAsync` overload.
