---
paths:
  - "src/**"
  - "tests/**"
  - ".github/**"
  - ".streamlit/**"
  - "Makefile"
  - "pyproject.toml"
  - "config.yaml"
  - "calibration*.yaml"
  - "CHANGELOG.md"
  - "docs/lessons.md"
---

# Rules for code, tests and CI

Rules 26–37 and 47–49 of `CLAUDE.md`, under the same numbers. Code and docs
cite them as "CLAUDE.md 29". Claude Code loads this file when it reads a
matching file; anyone else, including a review bot, opens it.

## Code practices

26. **Match the file you are in.** Its naming, its comment density, its
    idioms. Consistency across the codebase beats your preference.
27. **Comment the why, never the what.** `# increment i` is noise. `# PET
    needs both tracks to pass the same cell, so a track that left the frame
    early can't produce one` is the reason someone keeps the line.
28. **One source of truth per concept.** Thresholds live in `config.yaml`
    and are read through `config.py`. Ground calibration lives in
    `calibration.yaml`. The shapes that pass between stages live in
    `model.py`. If you need a second place, that is a design problem.
29. **Stages talk through `model.py`, not each other's internals.** Ingest,
    detect, track, project, measure, flag, clip and review are separate
    modules (`docs/architecture.md`), so each can be tested on its own and
    swapped (a new detector should not touch the safety maths).
30. **The maths is pure.** Safety measures take trajectories and return
    numbers: no camera, no GPU, no files. That is what makes them testable
    on a laptop and in CI.
31. **No dead code and no commented-out code.** Git remembers it. Delete it.
32. **Handle the failure path.** The stream drops, the GPU runs out of
    memory, the disk fills, a track vanishes behind a bus. Every one of these
    is normal at a roundabout running 24/7. Reconnect, log, carry on; never
    crash the whole pipeline over one bad frame.
33. **Types everywhere.** Every function has type hints, and `mypy --strict`
    runs in `make check`.

## Errors, logging and tests

34. **Log events, not data.** Log counts, durations, track ids, frame
    numbers, event ids and statuses. Never log secrets, URLs with
    credentials, or image data.
35. **A silent fallback still logs.** A dropped frame, a reconnect, a skipped
    track: log it at warning level with a count, so "the camera was down for
    three hours" is visible the next morning.
36. **Tests come with the change, not after it.** New logic gets a
    `tests/test_<module>.py`. The safety measures are tested against
    hand-worked scenarios (two cars on a collision course at known speeds:
    the TTC is worked out in the comment). A bug fix starts with a test that
    fails without the fix.
37. **Nothing in CI needs a camera or a GPU.** Tests use small hand-built
    trajectories and, when needed, a short clip committed under
    `tests/fixtures/` (recorded by us, labelled, no people identifiable).

Rules 38–46 are in `CLAUDE.md`.

## Keeping the record

47. **Every code change updates `CHANGELOG.md` in the same commit.** One or
    two plain lines under the date: what changed and why, as a person would
    read it. Docs-only commits don't need a line. When a change moves the
    project's state, update `docs/next.md` in the same commit too.
48. **Code explains itself.** Every new file opens with a short docstring
    saying what it is for and how it fits; every non-obvious decision names
    its reason or source.
49. **Every error leaves a lesson.** A `fix:` commit adds an entry to
    `docs/lessons.md` in the same commit: what broke, why, and the guard
    (test, check, rule or script) that now catches it. CI fails a fix
    commit without one (`.github/scripts/lessons.sh`). When a lesson
    repeats, the next fix is automation that makes it impossible.
