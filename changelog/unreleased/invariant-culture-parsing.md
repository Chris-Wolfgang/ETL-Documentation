type: fix

Your First Transformer and Pipeline Composition parse numbers and dates with `CultureInfo.InvariantCulture`, so the samples (and the guide's own test) give the same result on every machine culture.
