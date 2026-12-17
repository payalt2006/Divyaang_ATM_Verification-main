# Performance Notes - Divyaang ATM Verification

## Current considerations

- Enrolled embeddings are cached as `.npy` files to avoid recomputing voice features.
- The speech route sleeps briefly to allow microphone and serial hardware to settle.
- TensorFlow/Keras is only needed for voice model scripts; the core Flask flow can run with lighter dependencies.

## Measuring changes

- Capture timings or trace screenshots before and after a performance change.
- Prefer small, measurable improvements and note them in the changelog.
- Avoid loading heavy assets or dependencies unless they are needed for the first interaction.
