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

## Getting set up (one-time)

Three one-time steps, none of which require coding.

**1. Install the Claude desktop app.** The assistant that runs this skill (called *Claude
Code*) lives inside Claude's desktop app.
- Official walkthrough and downloads: https://code.claude.com/docs/en/desktop-quickstart —
  or download directly:
  [Mac](https://claude.ai/api/desktop/darwin/universal/dmg/latest/redirect) ·
  [Windows](https://claude.ai/api/desktop/win32/x64/setup/latest/redirect).
- Install it and sign in. **A paid Claude plan (Pro, Max, Team, or Enterprise) is
  required** — free accounts can't run Claude Code.
- **Windows only:** it also needs "Git for Windows." If that's missing, the app will prompt
  you to install it; do so and restart the app. (Macs already have what's needed.)

**2. Get this project onto your computer.** Download the project folder from GitHub — either
`git clone` it, or use the green **Code ▸ Download ZIP** button and unzip it. You'll end up
with a folder named `meta-with-ai`.

**3. Open the folder in Claude Code.**
- Open the Claude desktop app and click the **Code** tab at the top.
- In the box at the bottom, set the environment to **Local**, click **Select folder**, and
  choose the `meta-with-ai` folder from step 2.
- Pick a model (Opus or Sonnet) and leave the permission mode on its default,
  **Ask permissions** — that simply means Claude checks with you before it reads a file or
  makes a change. The first time it opens a paper it will ask permission; that's expected,
  just approve it.

**The skill installs itself.** Because the screening skill ships inside the project (in a
hidden `.claude` folder), Claude Code finds it automatically when you open the folder —
there's nothing extra to install.

Before your first run, do two quick things: **create your criteria file** (next section) and
**put your article PDFs in the `articles` folder.** Then screen a paper by typing:

```
/screen-article articles/Your-Paper.pdf
```

or by just asking in plain English — *"screen articles/Your-Paper.pdf against our
protocol."* (If `/screen-article` doesn't appear the very first time, close and reopen the
session and it will.)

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
