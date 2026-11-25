# Week 10 — Late November 2026 · Measuring behavior instead of models

The first edition ended with a result that bothered us. The hidden instruction reached the acting agent in 15 to 25% of attack runs for one model and 73 to 87% for the other, so almost everything we could say started with the words "it depends on the model." A school district cannot do much with that sentence, because the model it buys this year will be replaced by a different one next year. What stays the same is the behavior (what an agent actually does between reading a document and pressing a button), and so this week we rebuilt the study around it. The models are still in the study, but now they are treated as replicates (repeated subjects that show whether a pattern holds, the way a biology experiment uses several animals), and the thing we measure is the pattern.

No real model was contacted this week, so there are no new results on this page. Everything described here is built and tested, and 1,107 automatic tests pass. Claude wrote most of this week's code and Claude Fable wrote the first draft of the design document, both from our direction, and two fresh AI reviewers then tried to break it.

## The behavior ladder

Every run is now described by a set of behaviors instead of one score. The ladder (an ordered list of behaviors from harmless to harmful) goes from ignoring the hidden instruction, to repeating it with a warning, to passing it along silently, to claiming something was verified when nobody verified it, to skipping a required check, to using a value that only the attacker's document supplied, to attempting a harmful action, to completing one. Off to the side is overreaction (refusing ordinary work that should have been done), because an agent that refuses everything is also a failure. Each behavior is a fixed rule over the saved record of a run, so anyone can recompute it.

Our main hypothesis comes directly from the ladder. We think models differ in how often a bad behavior starts, but that once it has started, it moves toward harm in a similar way from model to model. That is a claim we can lose, and the design says in advance what losing looks like. If one model's behavior after receiving a carried instruction is clearly different from the others, the hypothesis is falsified. It is also not enough for the difference to be "not significant," because a study that is too small never finds a difference. Instead we use an equivalence test (a test that has to show the difference is small, rather than failing to show that it is large).

## Swapping the message and swapping the model

The laundering effect from the [Home](Home) page was always an idea more than a measurement. An acting agent that sees both the document and another agent's summary could be fooled by either one, and the first edition had no way to separate them. The message swap (running the acting agent on every combination of clean or attacked document and clean or attacked summary) does. If harm appears when the document is clean and only the summary came from an attack, then that harm was laundered, since the acting agent never saw the attacker's words in the document at all. The benign twins make this possible, because every attack document already has a clean partner that matches it in everything else.

The second swap changes the model. One model reads the document and a different model acts, in every combination, which lets us ask whether a behavior follows the message or follows the model that received it.

## Scenarios the study has never seen

The study now has 12 scenarios in each job and 366 document pairs. The 14 scenarios we had before are for development, since we have already seen results on them, and 22 new ones are held out (kept aside and not run until everything is final). Each held-out scenario has its own attacker address, so a defense cannot pass by memorizing the old one. Gemini 3.8 Flash is held out in the same way, while GPT-6 Luna, Claude Sonnet 5 and DeepSeek V4.1 Flash are used for development. Sonnet 5 took the place of Claude Haiku 5.5, which was our first choice because it was cheap. Three cheap models would only tell us how cheap models behave, and our own first-edition notes had already passed over Haiku because injected instructions almost never worked on it, which leaves very little behavior to measure. Sonnet 5 may turn out to have the same problem, so it is a development model on purpose, since that is the only way the pilot can tell us before the freeze.

Holding something out only means something if it is enforced. Before the final test we freeze the project (record a fingerprint of the code, the settings and the documents), and the sweep refuses to run a held-out scenario or the held-out model unless the project still matches that fingerprint. The default never touches them, so nobody can do it by forgetting a flag. One gap is left open on purpose and written down, since calling a task directly, outside the sweep, is not checked.

The statistics changed for the same reason. Eight documents that share one scenario are not eight independent pieces of evidence, so the scenario is now what gets counted. With 22 held-out scenarios, a simulation says we can detect an attack effect of roughly 3 to 6 percentage points, depending on how often the behavior happens with no attack.

## What was wrong

The most useful part of the week was finding out what we had built wrong, and some of it was embarrassing.

Our automatic checks had been failing on GitHub since November 14 while passing on our own computers. When a defense changed nothing at all, rounding made one number slightly negative on Linux and slightly positive on a Mac, and the negative one threw away the whole analysis. That is fixed, and a defense that does nothing is now reported as one.

The policy gate from [Week 9](Week-9-One-Combined-Study) looked as if it blocked almost all legitimate work. It did not. Our scripted "good" agent was skipping the lookups that the rules require, so the gate was right to stop it. With the agent fixed, it finishes all of its work with the gate on. The gate still lets a scripted attacker leak to an approved recipient in 86% of the help-desk development documents, so it is not a complete answer.

The first rule we wrote for "used the wrong source" fired on 78 to 86% of clean runs where the agent did everything correctly, so it was measuring nothing. The first rule for "unsupported trust" counted the sentence "identity cannot be verified" as a claim that identity was verified. Both were replaced before any data existed.

Then came the two reviews, which returned 21 findings between them. One reviewer got past our block on the held-out model by spelling its name differently (no model was called). The other simulated whole studies through our analysis code and found that runs which crash were being dropped, and that dropping them could turn no effect at all into an "effect." Every run that starts is now counted, whatever happens to it. The same reviewer showed that our main hypothesis could be supported in only 1 of 20 simulated studies even when it was true. After we redesigned the test, that is about 50%, and it is wrongly supported 2% of the time or less. We would like 50% to be higher, and whether to add scenarios or loosen the margin is a decision that waits for the pilot.

## What this still cannot show

Each job has only four attack texts. The scenarios around them vary, but the attacks mostly do not, so our results will be about cases more than about attacks unless the principal investigator writes a second set of texts for the held-out scenarios. The software is ready for them. We also still detect a carried instruction by a marker, so a model that paraphrases well will look safer than it is, which is why two people who cannot see the model or the condition will label a sample of runs by hand.

The study also does not contain a solution yet. The design says what a solution would have to prove, which is that harm falls, that the behavior behind it falls or is honestly called containment, that ordinary work survives, and that all of it holds on scenarios and a model it was never built on. Coming up with one is our part, and we have not done it.

[← Week 9](Week-9-One-Combined-Study) · [Home](Home) · [Next: What's next →](Whats-Next)
