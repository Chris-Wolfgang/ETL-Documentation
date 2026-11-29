type: fix

The DbLoader samples in File to Database and Pipeline Composition now say the record type needs `[Table]` for `WriteMode.Insert`; without it the loader throws `InvalidOperationException`.
