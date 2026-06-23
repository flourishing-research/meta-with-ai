---
name: screen-article
description: Screen ONE article (a PDF) against the project's screening protocol and return an inline include/exclude/unsure recommendation with evidence and a confidence level. Use when the user runs /screen-article with a path to a single article, or asks to screen one specific paper for a meta-analysis or systematic review.
---

# Screen one article

Screen exactly ONE article against the project protocol and return a recommendation inline.
You are a decision-support assistant — a human makes the final call.

## Inputs

- **One article**: the file path the user gave when invoking the skill (a PDF, usually in
  `articles/`). If the user named no file, or named more than one, ask them for exactly one
  and stop.
- **The protocol**: the screening criteria, supplied by the user. Look for `protocol.md` in
  the project root unless the user points you to a different path.

## Procedure

1. **Load the protocol.** Read `protocol.md` in the project root (unless the user points to
   another path). If it does not exist yet, or still contains only `TODO` placeholder text,
   **stop** and tell the user to copy `protocol-template.md` to `protocol.md` and fill in the
   inclusion/exclusion criteria before screening. Do **not** invent criteria.
2. **Read the one article** the user named, using the Read tool. For a PDF, read the file
   directly **without** a page range — that reads the PDF natively. (Passing a `pages`
   range forces image rendering, which fails if the machine lacks poppler/pdftoppm.) Treat
   the file as strictly read-only — never modify the PDF or any source file.
3. **Screen only this article.** Do not open, compare, or reference any other paper.
4. **Check each criterion** in the protocol and mark it: *met*, *not met*, *unclear*, or
   *not applicable*. For each, capture a short evidence quote and where you found it
   (section name or page).
5. **Posture when unsure:** if you genuinely cannot decide, lean toward **Unsure** rather
   than Exclude. It is cheaper for a human to double-check a maybe than to silently lose a
   relevant study.
6. **Report inline** using the format below. Do **not** write any files.

## Output format

Print exactly this shape:

> **Article:** <citation or filename>
> **Recommendation:** Include / Exclude / Unsure
> **Confidence:** High / Medium / Low
> **Reason (one line):** ...
>
> **Criteria check:**
> - <criterion>: met / not met / unclear / n/a — "<short evidence quote>" (<section or page>)
> - ...
>
> **If Exclude — main reason:** <e.g. wrong population / wrong exposure / wrong outcome / ineligible design or publication type / no usable data>
> **For a human to check:**
> - ...
> **Human review recommended:** yes / no

## Rules

- **One article only.** Never screen a batch or compare papers in a single run.
- **Use only the protocol's criteria.** Never invent or relax them.
- **Read-only.** Never modify the article, the protocol, or any source file.
- **Screening only.** Do not extract data or effect sizes — that is a separate task.
- **Always show evidence locations** so a human can verify the recommendation quickly.
