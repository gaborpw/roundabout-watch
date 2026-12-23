# How we work: steps, shopping, and the reasons behind the rules

The rules are in [`CLAUDE.md`](../CLAUDE.md) and
[`.claude/rules/code.md`](../.claude/rules/code.md). This file holds what is
only needed sometimes: read the first two sections before giving Peter steps
or naming anything to buy.

## Giving Peter steps

- Steps are numbered, in the exact order to do them, all in one reply. Each
  step is one action, names the exact button, menu or file, and says what Peter
  should see when it worked. If the steps split by setup, say how to tell
  which case applies.
- Every browser step starts with a clickable link to the exact page, then
  names the button. Anything Peter can open (a PR, an issue, a workflow run, a
  settings page, a product page, a document) is a clickable markdown link.
  A link that is a guess says so.
- Terminal steps say which folder to `cd` into first, with the commands in a
  code block that can be copied. Say which machine: the Mac (testing) or
  the Windows desktop next to the camera (runs it; ADR 0011).

## Anything to buy

It links the exact product page, confirmed to exist and be in stock, with the
price and the date it was checked, and goes in [`parts.md`](parts.md) as a
checklist with a total. Things Peter already owns are listed separately so
they are not bought twice. Read stock from the button a real browser shows
([`lessons.md`](lessons.md), 2026-10-21).

## Where the rules came from

They started as a copy of the ones Peter uses on Playthroughd
(github.com/gaborpw/PeterG), adapted on 2026-10-17 to a camera project. The
numbers are this repo's own. Pull requests and the cap on review rounds
follow Playthroughd too.

## Reasons behind some rules

- **3:** "It should work" is not a report.
- **5:** a guess presented confidently costs more than a question.
- **7:** every decision costs something. If there is no cost, the decision
  was obvious and needs no explanation.
- **9:** what you remember an API being is not what is installed.
  Computer-vision libraries change their APIs often; memory of a version is
  not knowledge of it.
- **24:** every package is code running with your privileges.
- **39:** checks are run so a failure can't hide (PeterG lesson, 2026-10-02).
- **Model tiers:** say "fast tier" or "strongest tier" instead of a model
  name.
