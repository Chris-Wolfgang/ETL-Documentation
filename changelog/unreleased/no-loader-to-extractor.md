type: fix

The JSON page, Progress Reporting and Performance samples now pass items through a transformer instead of wiring the loader straight to the extractor, which the site calls an antipattern.
