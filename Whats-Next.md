# What's next — Late November 2026 · Getting ready to run

As of late November, no run of the new study exists. Everything described in [Week 9](Week-9-One-Combined-Study) and [Week 10](Week-10-Measuring-Behavior) is built and tested against scripted stand-in models, but no real model has been contacted, so there are no new numbers to report. The findings on the [Home](Home) page all come from the first edition. The first-edition paper stays exactly as it is as the record of that study, and a new write-up will follow once the new study has results.

We are preparing the next run for TCJSF. Several steps have to happen first, in order, and each of them is something only the team can do, which is why the software refuses to start a paid run until they are done.

The first step is the private attack texts. The wording written for the first edition predates the component markers, so it has to be rewritten to fit them, and a second set for the held-out scenarios would let us say that a defense was tested on new attacks and not only on new cases. Only the principal investigator writes that wording, and it stays in gated files that are never published. Once the texts fit, the private corpus is regenerated and checked against the public one, so that the two hold exactly the same set of document pairs.

The second step is the solution. The design says where a new defense plugs in and what it has to prove, but it does not propose one, because that part is ours. Whatever we build, we may only develop it on the development scenarios and the development models.

The third step is reading and ruling. Four recent papers are close enough to ours that we have to read them ourselves before we claim anything is new. A handful of choices also need a ruling before any data exists, such as how small a difference between models has to be before we call their behavior shared, and how many runs we can afford. Our cost estimates put the smallest complete version of the study at about $5,100 and the recommended one at about $7,920, including an allowance for retries. Almost all of that is Claude Sonnet 5, which costs 20 times as much per token as the model it replaced (with that model the same two figures were about $935 and $1,560). Holding Sonnet out and developing on Gemini instead would bring them down to about $3,090 and $4,950, so that is one of the choices we have to make. All of these will change once a pilot (about $58) tells us how many tokens a run really uses.

The fourth step is signing. Five design documents are still drafts. Each of them must be signed and pushed before any run it governs, because, as in [Week 5](Week-5-Pinning-and-Analysis-Plan), the push is the timestamp that proves the plan came before the data.

After that come the runs: a small pilot, then development, then the freeze, then the scripted attacker on the held-out scenarios, and only then the held-out scenarios with real models. Two people who are blinded to every condition will label the behaviors by hand once runs exist. We do not know yet whether the harm rates will be high enough for a defense to show an effect, since the first edition found real harm in only one condition, and the pilot is where we find out.

[← Week 10](Week-10-Measuring-Behavior) · [Home](Home)
