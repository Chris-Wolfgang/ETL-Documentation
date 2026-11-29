type: fix

The transformer samples in Pipeline Composition and Error Handling now check `MaximumItemCount` right after yielding an item, as the Getting Started pages do, so the item after the limit is never pulled.
