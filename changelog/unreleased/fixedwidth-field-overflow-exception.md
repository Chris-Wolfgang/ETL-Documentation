type: fix

The error-handling guide no longer lists field overflow under the FixedWidth `MalformedLineException` hierarchy: `FieldOverflowException` is an `InvalidOperationException` thrown by the loader.
