# Week 1 — Aug 10–16, 2026 · Setting the foundation

Every project depends on an early choice about what it is built on, and this one began by treating its foundation as something to borrow rather than something to rebuild. The whole testbed sits on top of Inspect AI (an open-source framework for evaluating AI models, made by the UK AI Security Institute), and the first week was spent setting up the repository so that Inspect stayed an ordinary outside dependency instead of a copy we would have to maintain ourselves.

That sounds like a small decision, but it shaped everything after it. Because Inspect handles the machinery of running a model many times and recording what happened, we did not have to write that machinery, and we could spend the rest of the project on the parts that are actually ours: the fake district office, the hidden-instruction documents, and the scoring rules. Keeping a clean line between our code and the borrowed framework from the very first commit is what let the later weeks move quickly, because we never had to untangle the two.

[← Home](Home) · [Next: Week 2 →](Week-2-Pipeline-and-First-Corpus)
