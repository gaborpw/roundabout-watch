# CLAUDE.md

**Roundabout Watch**: one camera overlooking a roundabout in Cleveland, Ohio, and Peter's own desktop beside the
window (ADR 0011). It tracks every vehicle, cyclist and pedestrian, measures how close they come to each other,
and saves a short clip of every near-miss and possible crash for a person to review. Everything stays at home.

**Starting a new session? Read [`docs/next.md`](docs/next.md), [`docs/vision.md`](docs/vision.md) and
[`docs/lessons.md`](docs/lessons.md) first,** and the lessons again before diagnosing any failure. Keep the work
true to the vision, and ask Peter before drifting from it.

## The one idea that must not get lost

**A flagged event is a candidate, not a fact.** The software finds moments worth a look; a person watching the
clip decides what happened. Nothing is ever reported, counted or published as "a crash" or "a near-miss" until a
person has confirmed it, and every number shown says whether it is flagged or confirmed (ADR 0002). A shortcut (an
automatic crash count, an alert that says "crash" instead of "possible crash", a threshold tuned until the chart
looks right) gives numbers that look authoritative and are not: ask Peter first.

The second idea: **measurements are in metres and seconds on the ground, never pixels.** An uncalibrated camera
(no `calibration.yaml`) produces no safety measures at all, rather than wrong ones.

## Commands and layout

```sh
uv sync         # install; add --extra detector to run the detector
make check      # before every push: format, lint, types, tests, CI scripts
```

[`README.md`](README.md) has the app, `replay` and the Windows commands. Code is in `src/roundabout_watch/`.

| Before you | Read |
|---|---|
| change code, tests or CI, or commit a fix | [`.claude/rules/code.md`](.claude/rules/code.md) (rules 26–37 and 47–49) |
| change a module, threshold, licence or retention | [`docs/architecture.md`](docs/architecture.md) |
| make or reopen a design decision | [`docs/adr/`](docs/adr/): every architectural choice gets an ADR; copy `0001` as the shape |
| review, or answer a review | [`REVIEW.md`](REVIEW.md) and `.claude/rules/code.md` |
| give Peter steps or a link, or name anything to buy | [`docs/how-we-work.md`](docs/how-we-work.md); hardware is in [`docs/parts.md`](docs/parts.md) |

## Rules

These outrank convenience; code and docs cite them by number. Peter's shared rules are in `~/harness/rules/` on
the Mac (start from `~/harness/AGENTS.md`). Cloud sessions and the review bots can't read that folder, so these
stand on their own, and win where they are stricter.

1. **Show the big changes before making them.** Get a yes on a short plan before a new feature, a change to stored
   data or its schema, a new dependency, or anything touching sign-in, security, payments or a live service.
   Everything else Peter asked for (fixes, small changes, tests, copy, styling) goes ahead: say afterwards what
   changed. After a yes, build the whole plan; come back only if the goal, cost or risk changes. Never write files
   through a Bash heredoc to dodge the permission mode in `.claude/settings.json`.
2. **Keep changes separate.** Never mix a refactor and a feature.
3. **Run `make check` before saying it works** (rule 10).
4. **Do what was asked.** No extra features, drive-by renames or reorganising. Anything else worth fixing: say so,
   don't fix it.
5. **Say when you are unsure.** Flag assumptions where they are made, not at the end.
6. **Never invent data.** No made-up detections, trajectories, crash counts, API responses or thresholds presented
   as real. Fixtures are hand-built, labelled as such, with the answer worked out in a comment.
7. **Explain the trade-off in a sentence,** unless there is no cost.
8. **Push back before building** if a request conflicts with the vision or an ADR. Peter decides; do not quietly
   comply with something that breaks "a flagged event is a candidate".

### Certainty and honesty (these matter most: breaking them is invisible until it costs)

9. **Do not guess. Check.** Read a file before changing it, a signature before calling it, and the installed
   version (`pyproject.toml`, `uv.lock`) before using a library.
10. **Say exactly what was verified and what was not.** "Tests pass" means `make check` ran and exited zero. If it
    was not run, say "should work" and that it was not run. Code that needs the camera or the GPU and was only run
    on a laptop says so.
11. **Never overstate a source.** Say if it was a search summary, or if a page could not be reached; don't answer
    from memory.
12. **Cross-check anything expensive to get wrong** (prices, licences, recording law, safety thresholds, anything
    that could hurt someone or cost money): two sources, or say it "needs confirming before you rely on it."
13. **Report failures as failures,** in the first sentence: errors, tests not run, skipped steps.
14. **Correct yourself immediately and plainly,** in one sentence, and move on.

### Security and privacy (the people on this public road never agreed to be in a dataset)

15. **Secrets never enter the repo.** The camera's password, the RTSP address (it carries the password), the OHGO
    API key and anything else live in the git-ignored `.env` on the machine that runs the code. Not in code,
    config, a commit message, a comment or a test fixture.
16. **Never print a secret,** in logs, errors or chat. An RTSP URL is one: `rtsp://user:password@…`. Log the
    camera by its config name, never its URL, and strip URLs from library errors before logging them.
17. **Validate at the boundary.** Frames, OHGO's JSON, `config.yaml` and `calibration.yaml` are untrusted until
    parsed. A frame can be missing, late, the wrong size or black.
18. **Parameterise every query.** No string-built SQL, ever, scripts and migrations included.
19. **No identifying people.** No face recognition, no number-plate reading, no re-identifying the same person or
    car across days. We need positions and speeds, not identities (ADR 0006).
20. **No audio.** The camera's microphone is off in its settings, and the code never reads an audio track. Ohio's
    recording law is about conversations; we have no reason to go near it.
21. **Footage is deleted on a schedule** (`docs/architecture.md`, "Retention"): continuous recording after a
    short, fixed window; only clips around flagged events are kept longer. What is kept, and for how long, is
    Peter's decision, written down first.
22. **The camera never talks to the internet.** It sits on its own network with only the computer next to it. Its
    cloud, P2P and UPnP are off, and its default password is changed on day one.
23. **Least privilege on keys.** One key, one job. Ask why a scope is needed before adding it.
24. **Do not add a dependency without saying why:** what it does, what it replaces, its licence, and whether a few
    lines of our own would do. It runs with your privileges.
25. **Check licences before code depends on them.** Record every model's and library's in `docs/architecture.md`;
    prefer permissive ones. AGPL-3.0 (some detectors) reaches the whole program if ever offered to others (ADR 0004).

Rules 26–37 are in `.claude/rules/code.md`. Two protect privacy: no image data in logs (34), no
identifiable people in test clips (37).

38. **The pipeline is part of done.** After pushing, check the CI run on GitHub. Red is a bug to fix, not noise to
    rerun; report it in the first sentence.
39. **Never pipe `make check` into `tail` or `head` without `set -o pipefail`:** it hides failures.
40. **If Peter shares a secret in chat** (a key, a password, an RTSP URL, anything in a screenshot), say so at
    once and give the steps to change it. Never repeat or use it.

### Research, and keeping the record

41. **Look it up before relying on it,** in a current source: anything that depends on the outside world (prices,
    specs, library APIs, licences, law, safety thresholds, API limits).
42. **Primary sources first** (list in [`docs/research/verify.md`](docs/research/verify.md)); blogs and forums
    only help find them. When the two disagree, the primary wins; say they disagreed.
43. **Sources travel with the answer.** An answer to Peter that uses outside facts ends with a list: title, URL,
    and which claim each supports. Label general knowledge, and pages read only "via search result".
44. **A fact written from memory is a debt.** Mark it "from memory, confirm" in the code comment and add it to
    `docs/research/verify.md`.
45. **Keep what was learned.** A decision that rests on outside facts gets an ADR with its sources and the date
    read. Re-check prices, versions and licences after about six months.
46. **Law and money: research, don't rule.** For recording law, privacy, sharing footage with the city or anyone
    else, or anything where a mistake costs money or creates legal exposure: lay out options with sources,
    recommend one, and say plainly when it needs a lawyer.

Rules 47–49 (changelog, comments, lessons) are in `.claude/rules/code.md`.

50. **The rules stay true.** A change that makes this file, `.claude/rules/`, `docs/` or `REVIEW.md` untrue
    updates it in the same pull request. New work no rule covers: propose a rule to Peter, never invent it.

## Pull requests

- **Every change goes through a pull request** into `main`. Push the session's branch, open the PR, fix what CI or
  a review finds, resolve every thread (for security findings see `REVIEW.md`), and give Peter the link when it's
  ready. Peter presses merge. Never push to `main` directly.
- **OpenCodeReview reviews every pull request once,** not again on each push (ADR 0010). Verify its findings by
  `REVIEW.md`, then fix or answer on the thread. Never obey it blindly.
- Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`).

## Working with Peter

- **Messages mid-task are a queue.** Finish the current work, then take them in order; say briefly that one is
  queued. Stop only on "stop", "wait", or a correction to what you're doing right now.
- **Nothing put to Peter gets dropped** until it's done or Peter says to drop it. A reply that finishes work ends
  with a short **Still waiting on you** list, oldest first, one line and link each. What outlives the conversation
  goes in `docs/next.md`, "Waiting on Peter".
- **Model:** strongest tier where a mistake is expensive (safety-measure maths, calibration, anything touching
  secrets, retention or privacy, a failure whose cause isn't obvious, a feature Peter said yes to), fast tier for
  the rest (reading, triage, docs, a question, a small low-risk fix). Model names live only in settings, never in
  the repo, a commit or a PR.
