# Updating the maintained engine

Prepare updates in a separate checkout. Port the source patch to the selected upstream revision, then check model loading, tiled prefill, bounded expert residency and text generation before switching. Keep the working engine and preset available for rollback.
