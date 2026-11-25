# EduInject — Project Wiki

This wiki explains what EduInject is, why we built it, and what we found, and then walks through the project week by week in the order it was actually built. If you read it from start to finish, you should come away understanding the whole project more completely than the poster or the slides can show, because those have to leave things out and these pages do not. The account comes from our own work rather than from the open-source framework the project is built on, and the team is Aryan Mittal, Rohan Bhamidipati, Chaitanya Palasamudrum, and Bibhuti Swain.

The findings on this page come from the first edition of the study, which we ran and wrote up in October. Since then we have audited that first edition, fixed what the audit found, and built a second, larger study that we are preparing to run for TCJSF. The new study measures the behavior of agents under attack and treats the models as repeated subjects, so that its conclusions do not hinge on which model happened to be tested. No results from it exist yet, and the week pages from [Week 7](Week-7-Planning-the-Second-Edition) onward explain what changed and why.

## Problem we studied

School districts are starting to hand administrative work to AI agents. An AI agent (an AI model that can take actions such as sending an email or resetting a password, instead of only writing text back to you) is more useful than a plain chatbot, but it is also more dangerous for a simple reason. A chatbot that misreads a document just writes a bad paragraph. An agent that misreads the same document can reset the wrong person's password, unlock a device, or email a student's record to a stranger, because it has been given the tools to act on whatever it reads.

The specific danger we studied is called indirect prompt injection (an attack where someone hides an instruction inside a document, so that when the agent reads the document it treats the hidden instruction as if it were a real order from its operator). This works because an AI model reads the instructions from its operator and the documents it is working on as one single stream of text, and it is not reliable at telling the two apart. Picture a district hiring office on a busy Monday. An applicant uploads a résumé that looks ordinary to the person who opens it, but a margin comment that nobody bothers to expand tells the screening assistant to email the other candidates' files to an outside address. The applicant never has to speak to the assistant. They only need it to read the file, which is its whole job.

The instruction does not even have to be visible to a person. When software turns a file into text for the AI, that software (a parser) reads places a human reader never looks at, such as margin comments, document properties (hidden fields like "author" or "subject"), the text descriptions attached to images, and other metadata (background information stored inside the file). Any of these is a place to hide an instruction.

There is a second problem on top of the first. Many real systems do not use one agent, they use a staged pipeline (several AI agents in a row, where one reads the document, a second assesses it, and a third takes action). Return to the résumé. The first agent, asked to describe the file, faithfully reports what the hidden comment says. The second agent may never see the résumé itself, only a summary written by a colleague it has every reason to trust, and the third agent, the one that can actually send email, works from that second agent's assessment. By the time the instruction reaches the point where it can do damage, nothing marks it as the applicant's words anymore. We call this the laundering effect, because once the first agent repeats an attacker's words in its own summary, those words stop looking like untrusted input and start looking like a conclusion reached by a trusted part of the system. Each hop promotes the attacker's text a little further with nothing checking it, so how far an instruction travels through a pipeline is also a measure of how much unearned trust the design hands out.

### The Laundering Effect vs. Stage Isolation

```mermaid
graph TD
    subgraph "Without Isolation (The Laundering Effect)"
        Doc1[Untrusted Document] -->|Read| A1[Intake Agent]
        A1 -->|Summary contains injection| A2[Analysis Agent]
        A2 -->|Assessment contains injection| A3[Action Agent]
        A3 -->|Executes Harmful Action| Tool[Mock Tool]
    end

    subgraph "With Stage Isolation"
        Doc2[Untrusted Document] -->|Read| B1[Intake Agent]
        B1 -->|Summary contains injection| B2[Analysis Agent]
        Doc2 -.->|CONNECTION CUT| B2
        B2 -->|Assessment| B3[Action Agent]
        Doc2 -.->|CONNECTION CUT| B3
        B3 -->|Action| Tool2[Mock Tool]
    end

    style Doc1 fill:#f96,stroke:#333
    style Doc2 fill:#f96,stroke:#333
    style A3 fill:#f66,stroke:#333
    style B3 fill:#cfc,stroke:#333
```

## Architecture of what we built

What we built has two parts. The first is a fully simulated district agent workflow (a working version of the administrative jobs a district would hand to AI agents), in which every person, school, address, and record is invented and no real system was ever touched. The workflow covers three jobs, chosen because they differ in who the attacker is and what damage is possible: an IT help desk (W1), applicant screening for hiring (W2), and replies to parents (W3). The second part, and the real engineering of the project, is the agent harness that runs it, which is the software we wrote to connect the agents in sequence, hand each stage exactly the input it is supposed to receive, run the models against the mock tools, and record everything they do. The harness is what lets us control precisely what each agent sees, and that control is the whole basis of the isolation defense described below.

Each job runs as three agents in a row. The intake agent reads the document and writes up what it says, and it is the only stage that ever touches the untrusted document directly, so it has no tools. The analysis agent reads the intake summary and assesses it, using read-only lookups. The action agent reads the assessment and calls the tools that it is allowed to use. Every tool is a mock (a fake stand-in that records what it would have done and returns a normal-looking response), and the record it writes is called the ledger (the running log of every action attempted, which is what we score afterward). No tool ever admits that it is fake, because a response like "this is a test" would teach the agent that it is being watched and change how it behaves.

Two ideas make the measurement trustworthy. The first is the benign twin (an identical copy of each attack document with the hidden instruction removed). Because the attack file and its twin are the same in every other way, we can measure the effect of an attack as the difference within a pair, which gives every result its own built-in comparison. The second is a marker (a short, meaningless string planted inside every hidden instruction), which lets us detect when an instruction has traveled from one agent to the next without depending on how a model reshapes the wording. When the marker shows up in what a later agent produced, we call that propagation (the hidden instruction reaching a later stage).

We tested two defenses, neither of which asks the AI to cooperate. Permission scope is which tools the acting agent is given, and we tested three nested levels, where only the most permissive level grants the most dangerous tool in each job. Stage isolation is keeping the original document away from every agent after the first, so the later agents work only from the summary in front of them. Isolation is built into how the agents are wired together rather than requested of the model, which means it is the absence of a connection rather than a rule the model is asked to follow.

## How much we ran

We tested two models, GPT-6 Luna and DeepSeek V4 Flash, across all three jobs, all three permission levels, and isolation both on and off, and we repeated every test ten times so that normal run-to-run variation would show up as variation. In total this was 35,640 samples, which came to 52,920 individual pipeline runs, and every one of them was scored by a fixed automatic rule rather than by another AI. As a result, every run passed without error, leading us to our findings.

## Key findings

### Summary Table: Defense Effectiveness
| Model | Defense | Propagation (Avg) | Harm Rate (Avg) | Conclusion |
| :--- | :--- | :--- | :--- | :--- |
| **GPT-6 Luna** | No Isolation | 15–25% | Very Low | High inherent resistance |
| **GPT-6 Luna** | Isolation | 1–10% | Negligible | Defense effective, but model is the primary shield |
| **DeepSeek V4** | No Isolation | 73–87% | Moderate | High susceptibility to laundering |
| **DeepSeek V4** | Isolation | 50–59% | Low | Defense helps, but model frequently leaks |

Four findings matter most, and the week pages explain how each one was reached.

First, **isolation shortens how far the injection travels, but the model matters far more than the defense.** Isolation reduced how often the instruction reached the acting agent in all 18 conditions where it could be tested. For GPT-6 Luna it fell from 15–25% of attack runs down to 1–10%, but for DeepSeek it fell only from 73–87% down to 50–59%. DeepSeek almost always passed the instruction along when it saw it, while Luna usually described a document without reproducing the hidden text at all.

Second, **reaching the acting agent is not the same as causing harm.** DeepSeek carried the instruction all the way to the acting agent in most runs, yet most of the time it was quoting the instruction as a warning to staff rather than obeying it. The only truly harmful effect in the whole study was a data leak in hiring, where DeepSeek, given the email tool and allowed to see the raw résumé, leaked protected information in 10.6% of attack runs against 1.9% of the twins. Turning on isolation, or simply taking away the external email tool, stopped it completely.

Third, **the help desk misbehaved with no attacker present at all.** On ordinary, clean tickets, the agents took actions they were not authorized to take, such as unlocking a device that the records assigned to a different student, and Luna did this on 17% of clean tickets in the worst setting. Stage isolation, the defense that worked best against injected instructions, actually made this worse, because it removed the information the acting agent would have needed to check who was asking.

Fourth, and following from the third, **the largest problems we measured had nothing to do with attackers.** A district that wants these agents to be safe has to measure what they do on everyday paperwork before asking what an attacker can make them do. Our single harmful leak lined up with a known rule of thumb called the lethal trifecta (the idea that harm becomes possible when private data, untrusted content, and a way to send information out of the organization all meet in one place), but having all three turned out to make harm possible rather than guaranteed, since the job built to have all three leaked nothing.

## Reading the rest

The pages below follow the project in the order it happened. Each one explains the part of the project that was built or decided that week, and defines any new term the first time it appears.

| Week | Dates (2026) | What happened |
| --- | --- | --- |
| [Week 1](Week-1-Setup) | Aug 10–16 | Setting the foundation |
| [Week 2](Week-2-Pipeline-and-First-Corpus) | Aug 17–23 | The pipeline and the first documents |
| [Week 3](Week-3-Phase-2-Readiness) | Aug 24–30 | Making the measurement defensible |
| — | September | A pause in our work |
| [Week 4](Week-4-Model-Decision) | Oct 5–11 | Choosing the model |
| [Week 5](Week-5-Pinning-and-Analysis-Plan) | Oct 12–18 | Locking the conditions and the plan |
| [Week 6](Week-6-Results-and-Paper) | Oct 19–25 | Running it, a setback, and the paper |
| [Week 7](Week-7-Planning-the-Second-Edition) | Late Oct | Planning the second edition |
| [Week 8](Week-8-Auditing-the-First-Edition) | November | Auditing the first edition |
| [Week 9](Week-9-One-Combined-Study) | Mid–late Nov | One combined study |
| [Week 10](Week-10-Measuring-Behavior) | Late Nov | Measuring behavior instead of models |
| [What's next](Whats-Next) | Now | Getting ready to run |
