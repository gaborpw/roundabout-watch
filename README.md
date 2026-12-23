# Roundabout Watch

One camera overlooking a roundabout in Cleveland, Ohio, and Peter's desktop
next to it, which tracks every vehicle, cyclist and pedestrian, measures how
close they come to each other, and saves a short clip of every near-miss and
possible crash **for a person to review**. Nothing it flags counts until a
person has watched it (`docs/adr/0002`).

**Status (2026-10-17):** the near-miss maths and a first look exist: `replay`
finds and follows road users in a video file and draws them on a copy. No
camera yet, and no near-miss numbers until calibration. The rest arrives one
pull request at a time (`docs/architecture.md`, "Build order").

## Where to start

| Read | For |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | The rules every change follows |
| [`.claude/rules/code.md`](.claude/rules/code.md) | The rules for code, tests and CI (26–37, 47–49) |
| [`docs/how-we-work.md`](docs/how-we-work.md) | How to give Peter steps and shopping lists, and why some rules exist |
| [`docs/next.md`](docs/next.md) | Where things stand and what's waiting on Peter |
| [`docs/vision.md`](docs/vision.md) | What Peter wants, in Peter's own words |
| [`docs/architecture.md`](docs/architecture.md) | How the code fits together, and the build order |
| [`docs/parts.md`](docs/parts.md) | Everything to buy, as a checklist |
| [`docs/research/`](docs/research/) | Who already does this, and Ohio's data sources |
| [`docs/adr/`](docs/adr/) | Why each decision was made |

## Running the checks

Needs [uv](https://docs.astral.sh/uv/getting-started/installation/). On the
Mac, from the folder you cloned into:

```sh
cd ~/roundabout-watch
uv sync
make check
```

`make check` runs formatting, lint, `mypy --strict` and the tests: exactly
what CI runs. Nothing in it needs a camera or a GPU.

On the Windows PC, `make` isn't installed by default; run the same four
commands it runs:

```
cd C:\Users\gabor\roundabout-watch
uv sync
uv run ruff format --check .
uv run ruff check .
uv run mypy
uv run pytest
```

## Try a video in the app

The easiest way. On the Mac, from the folder you cloned into:

```sh
cd ~/roundabout-watch
git pull
uv sync --extra detector
uv run streamlit run src/roundabout_watch/app.py
```

Your browser opens the app at http://localhost:8501. Drop a video in (up to
1,000 MB), or choose "A file on this computer" and type its path for any
size, then press **Run**. You get the video back with every road user
boxed, numbered and trailed, and what was seen: counts by kind, arrivals
over time, how long each stayed in view, and a timeline. Nothing leaves the
computer, and the video is deleted from the app's temporary folder when
it's done. Stop the app with Ctrl-C in Terminal.

## Calibrate a video in the app

Calibration teaches the software where things are on the road, so it can
measure in metres. Start the app as above, then click **Calibrate** in the
sidebar.

1. Choose your video and a moment with no cars over the spots you want,
   then press **Show this frame**.
2. Click a spot on the road surface that's easy to find on a map: a curb
   corner, a crosswalk corner, a manhole, a lamp post's base. A red cross
   marks it.
3. In Google Maps on a computer, right-click the same spot, then click the
   latitude and longitude at the top of the pop-up to copy them.
4. Back in the app, give the spot a name, paste the numbers into
   **Latitude, longitude**, and press **Add this spot**.
5. Repeat for at least six spots, spread across the picture. Under "How
   well the spots agree", smaller is better; if one spot is far worse than
   the rest, the page says which to re-check.
6. Press **Save as calibration.yaml**. It's saved in this folder and kept
   out of git, because it belongs to one camera view.

## Try it on a video from the command line (the first look)

On the Mac, with a video of the roundabout from the phone (AirDrop puts it in
Downloads). Landscape works best.

```sh
cd ~/roundabout-watch
git pull
uv sync --extra detector
uv run python -m roundabout_watch replay ~/Downloads/IMG_1234.MOV
```

Use the video's real name in place of `IMG_1234.MOV`. It writes
`IMG_1234.tracked.mp4` next to the video, with a box, a number and a trail on
every car, bike and person; open it in QuickTime.

- The first run downloads PyTorch and the detector's weights (368 MB for the
  default size), so it's slow once.
- `--model medium` finds more and runs slower; `--model nano` the opposite.
- The Mac's GPU is used automatically.
- On the Windows desktop the same commands work, on the 3080 Ti: Windows
  gets PyTorch's CUDA 13.0 build (`pyproject.toml`), which needs a recent
  NVIDIA driver. To check that the GPU is in use:
  `uv run python -c "import torch; print(torch.cuda.is_available())"`
  prints `True`.
