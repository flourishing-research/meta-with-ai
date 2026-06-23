# Using AI to help screen studies for meta-analyses

*A plain-language overview. No technical background assumed.*

## The problem we're trying to ease

The slowest part of a meta-analysis or systematic review is **screening**: reading through
hundreds or thousands of studies and deciding which ones actually belong. The gold standard
is two people screening every study independently, then a third resolving disagreements.
It's accurate, but it's enormously time-consuming.

## The idea in one paragraph

We can have an AI assistant read each paper and check it against criteria **we agree on in
advance**, then hand back a recommendation — *include*, *exclude*, or *unsure* — together
with the exact evidence it used (quotes, with the page or section) and how confident it is.
**A human still makes every final call.** Think of it as a tireless research assistant that
applies the same checklist to every paper in exactly the same way, and always shows its work.

## Two words that get mixed up: "chatbot" vs. "agent"

This is the distinction worth getting straight, because it's the whole reason this is
practical.

- **A chatbot** (like the ChatGPT website) is a conversation. You paste in text and it
  replies. It can't open our files or carry out a multi-step job on its own — *you* drive
  every step, one copy-paste at a time.

- **An agent** is the same underlying AI, but it can **take actions toward a goal you set**:
  open a PDF, read it, check it against our written criteria, and return a structured
  result — while you watch and stay in control. The difference isn't a smarter brain; it's
  that an agent can *use tools and follow a procedure* instead of only chatting.

Screening one paper at a time by pasting it into a chat box would be miserable. An agent
following a fixed procedure is what makes this realistic.

## How it would work for us

1. **We write the criteria once.** This is the "protocol" — who counts, what intervention
   or exposure, which outcomes, which study designs, which limits. This is the real
   intellectual work, and it stays entirely ours.
2. **The assistant applies them to each paper**, the same way every time, and returns: a
   recommendation, the specific evidence behind it, and a confidence level.
3. **Humans stay in charge.** We spot-check, and anything borderline or low-confidence goes
   to a person.

## We can mirror the methodological gold standard

The accepted standard is two independent reviewers plus a tie-breaker. We can imitate that:
run two or three **independent** AI passes that don't see each other's reasoning, then have
a human (or a separate reconciliation step) settle any disagreement — and we can even
measure how often the passes agree, the same way reviewers report inter-rater agreement.

## What it is, and what it isn't

**It is:** decision *support*; a consistency and speed aid; and a way to make screening
**auditable** — every recommendation arrives with the evidence it rests on.

**It is not:** a replacement for human judgment; a source of final inclusion decisions on
its own; or a data-extraction tool (pulling out effect sizes is a separate, later step).

**Honest caveats:** it can be wrong, and sometimes confidently wrong. It only knows the
criteria we give it. We must verify, and we keep records so the whole process stays
reproducible and reportable (e.g., for PRISMA).

## What a demo looks like

One command, one paper:

```
/screen-article articles/Some-Study-2020.pdf
```

Out comes a short, structured recommendation — the decision, the criteria it checked, the
supporting quotes, and a confidence level — printed right in the session. That's the piece
we'll show first. Everything else (screening a whole list, the two-reviewer mirroring,
tracking agreement, and later data extraction) is something we'd add only after the simple
version earns trust.

## Setting up the criteria file

The criteria live in a file named `protocol.md`. To create it, **make a copy of
`protocol-template.md`, rename the copy to `protocol.md`, and fill in the blanks** with your
own criteria. Leave the template itself unchanged so it stays a clean starting point. Your
filled-in `protocol.md` stays on your own computer — only the blank template is shared in
the project.

## What we'd need from the group

- **Agree on the criteria.** This is yours to define, not the computer's.
- **Decide where a human must sign off.**
- **A few sample papers** — some easy includes, some easy excludes, a few genuinely tricky
  ones — to sanity-check how it behaves.
