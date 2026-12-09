# Denormalization
Intentionally duplicate data to speed reads.
- Tradeoff: faster reads, harder writes
- Use when joins are expensive
- Keep consistency via app logic or triggers
