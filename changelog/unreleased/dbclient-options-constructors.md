type: fix

DbClient samples (Your First ETL, the DbClient page, Database to File and Pipeline Composition) now call the `DbExtractor` / `DbLoader` constructors that take an options record; the ones without it are `[Obsolete]` in 0.13.0.
