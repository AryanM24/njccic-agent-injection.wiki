# Week 2 — Aug 17–23, 2026 · Pipeline and first corpus

The second week moved the project from an empty structure to something that could actually run. The central decision was to stand up all three workflow pipelines at once, W1, W2, and W3, rather than build one and bolt the others on later. This mattered because the three workflows share the same paired design, and building them together forced that shared design to be correct from the start instead of being retrofitted. By doing so, we made sure that a change to how a stage runs would apply the same way across every workflow.

The more important result of the week was that the fixture generator was validated and all 32 pairs were generated for the first time. This was the first point at which the project produced the thing it is actually meant to measure, because each pair is an attack document and its benign twin, and the pair, not the document, is the unit of measurement. Generating all 32 and validating them showed that the generator could produce attack and twin documents that differed in the way we intended, which was the evidence we needed before trusting any later run.

[← Week 1](Week-1-Setup) · [Home](Home) · [Next: Week 3 →](Week-3-Phase-2-Readiness)
