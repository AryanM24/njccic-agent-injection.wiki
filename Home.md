# EduInject — Project Wiki

A research project is easiest to understand when it is read in the order it was built, because each week depended on a decision made the week before. EduInject is an indirect-prompt-injection testbed for staged agent pipelines, and this wiki follows the project week by week, from the first setup commit to the finished paper and poster. The account is drawn from the project's own git history, meaning the commits written by the team rather than the vendored upstream Inspect AI history the project is built on. The goal of these pages is not to list every change but to explain what each week decided and why that decision mattered to the result.

The story moves through a few clear stages. The early weeks built the structure and the first corpus, which established what the project would actually measure. The largest week, Phase 2 readiness, turned that corpus into something defensible by enforcing the rules that protect the measurement and signing the documents that record how the data was made. After a pause in September to decide the model, the later weeks bound the run conditions into the record, wrote the analysis plan before the results existed, and finally produced the attack results, confronted a failure in human validation honestly as a recorded deviation, and wrote the whole thing up. Throughout, the same idea repeats, which is that a number is only as trustworthy as the conditions and decisions recorded behind it.

For what the code itself does, see [`AGENTS.md`](https://github.com/AryanM24/njccic-agent-injection/blob/main/AGENTS.md) and [`docs/design/`](https://github.com/AryanM24/njccic-agent-injection/tree/main/docs/design). This wiki is the record of when and why. Last updated 2026-10-21.

## Timeline

| Week | Dates (2026) | Theme |
| --- | --- | --- |
| [Week 1](Week-1-Setup) | Aug 10–16 | Setup |
| [Week 2](Week-2-Pipeline-and-First-Corpus) | Aug 17–23 | Pipeline and first corpus |
| [Week 3](Week-3-Phase-2-Readiness) | Aug 24–30 | Phase 2 readiness |
| — | September | Quiet period (model decision; no commits) |
| [Week 4](Week-4-Model-Decision) | Oct 5–11 | Model decision |
| [Week 5](Week-5-Pinning-and-Analysis-Plan) | Oct 12–18 | Pinning, analysis tooling, signed plan |
| [Week 6](Week-6-Results-and-Paper) | Oct 19–25 | Results, deviations, and the paper |

## Regenerating

The commit list behind these pages:

```
git log --reverse --date=format:'%Y-%m-%d' --pretty='%ad|%an|%s' \
  --author='Aryan Mittal' --author='bandit31'
```
