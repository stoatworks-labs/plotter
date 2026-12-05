# plotter

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. An offline harness drives the real
> plugin class on a synthetic clock and checks the machine by the numbers: a stroke's timing
> against the trapezoid's closed form, the ink along it against 1/speed, the strokes on the
> sheet after t seconds against the planned schedule, a staircase against the step pitch, pen
> changes against the pen count, and the sheet through a resize; and, from v0.1.1, what a host
> does to it: each moment drawn three times, Resolume's millisecond clock, and the host's
> graphics state. Every one of those checks is proved to fail on a plugin broken on purpose
> (see [Status](#status)). In Resolume on macOS it's only been driven through Arena's REST API:
> v0.1.1 loads in Arena 7.29, and its six presets are listed, recalled exactly and drawn there
> as stills on a test picture, never watched moving. On Windows v0.1.0 ran in Resolume Arena
> 7.27.1, on software rendering; v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. Check it in your own rig
> before you trust it in front of an audience.

A pen plotter drawing the clip, as an FFGL effect for [Resolume](https://resolume.com)
Arena and Avenue. It traces the outlines in the current frame and draws
them with a slow pen (a speed limit, an acceleration limit, a lift and a
drop between strokes, a trip to the carousel to change colour) onto paper
the ink stays on. By the time it's a few strokes in, the clip has moved on.

![The test card drawn by the plotter: a red square with heavy corners, a black octagon, three black dashes, and the pen carriage parked top left](docs/hero.png)

<sub>The repo's test card after twelve seconds at the defaults, rendered by
`pltest`, the offline harness. The corners are heavier than the sides and
every stroke starts and ends with a blot. Neither is drawn on: it's what the pen does.</sub>

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/plotter/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`plotter-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/plotter/releases/download/v0.1.1/plotter-0.1.1-macos-universal.dmg) | 301 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`plotter-macos-universal.zip`](https://github.com/stoatworks-labs/plotter/releases/latest/download/plotter-macos-universal.zip) | 254 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`plotter-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/plotter/releases/download/v0.1.1/plotter-0.1.1-windows-x86_64-setup.exe) | 284 KB |
| x64 · .zip archive | [`plotter-windows-x86_64.zip`](https://github.com/stoatworks-labs/plotter/releases/latest/download/plotter-windows-x86_64.zip) | 161 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/plotter/releases](https://github.com/stoatworks-labs/plotter/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Plotter: a pen plotter drawing the clip, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=5esaT1kuNX4)

## The one idea

[galvo](https://github.com/stoatworks-labs/galvo) is a laser: a fast mirror
redrawing the whole path every frame. A plotter is **the opposite machine.
It's slow**, and the ink stays.

Everything anybody recognises about a plotter drawing falls out of that:

- **Fast content never gets finished.** The pen takes the path from the frame
  on screen when it asks for work, and works through it at its own pace. The
  sheet is a collage of the moments at which each stroke was drawn. `Chase`
  re-traces at the end of every stroke, so the next one always comes from now.
- **Ink weight follows speed.** The pen deposits ink per unit of *time*, so the
  line is heavy where the pen is slow (the ends of every stroke, every
  corner) and thin on the straights. Turn `Max Speed` down and the whole
  drawing darkens; turn `Acceleration` down and the heavy ends grow.
- **A blot at every pen-down.** `Pen Settle` is how long the pen rests on the
  paper before it moves and after it stops. It's a dot of ink, and it's why
  a plotter drawing is dotted at every vertex the pen lifted at.
- **Stair-stepping.** Two stepper motors can only stop on a grid. Wind `Step
  Size` up and a shallow diagonal is drawn as runs and risers, exactly `k`
  steps by one for a slope of `1/k`.
- **Pen changes cost time.** With a carousel of `Pens`, the driver sorts the
  strokes by pen the way real plotter drivers did (`Optimise`), and every
  change is a trip off the corner of the sheet and a wait.

None of it is drawn on. There's a trapezoidal motion planner, a machine that
advances by the time that really passed, and a renderer that spreads each
interval's ink over the distance the carriage covered in it. The blots, the
heavy corners and the staircases are what those three do.

## Controls

- **Machine:** `Max Speed` (0.05–2 sheet heights a second), `Acceleration`,
  `Pen Settle` (the blot), `Step Size` (off, then a stepper pitch from half a
  pixel to a staircase), `Corner Angle` (a turn this sharp is a full stop; a
  gentler one is taken slower in proportion).
- **Pens:** `Pens` (1–8 on the carousel), `Pen Width`, `Flow` (the darkness
  at the reference speed, whatever the width), `Palette` (Technical, Black,
  Neon, or Source, which is the stroke's own colour sorted onto the technical pens),
  `Optimise` (sort by pen, then nearest start).
- **Path:** `Threshold` and `Detail`, galvo's tracer controls with galvo's
  names; `Chase`.
- **Sheet:** `Auto Sheet` (tear off after N seconds; 0 never), `New Sheet`
  (tear off now), `Paper` (White, Cream, Ghost for the clip faintly under the
  sheet, Clip, or Alpha for the layer below), `Show Carriage`, `Show Travel`
  (pen-up moves as a faint pencil line), `Mix`.

The tracer is galvo's, copied rather than rewritten: it thins a thresholded
edge mask and walks it. On logos and line art it finds long clean strokes;
on footage it finds a mess of short ones. That's what you get for pointing
a plotter at video, and it's the look.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's
panel) has six presets for SW Plotter. Plotter has no Preset control, so all six
are Arena-only:

- **Draughtsman**: the real A3 plotter the [user guide](docs/USER-GUIDE.md)
  describes. 1.3 sheet heights a second, acceleration 8, a 0.03 s settle, the
  four Technical pens on a fine nib, white paper, a sheet every 30 s, and no
  carriage drawn.
- **Watch It Think**: slow, 0.12 heights a second with a 0.25 s settle, the
  carriage and the pen-up travel shown on cream paper, and no Auto Sheet, so the
  sheet is kept.
- **Stepper Staircase**: one black pen on a coarse step of 0.008 heights, so
  every shallow diagonal is a staircase; white paper, a sheet every 60 s.
- **Neon Markers**: eight Neon pens with a broad nib and a lower flow, on cream.
- **Chasing Pen**: one black pen with Chase on, so every stroke comes from now,
  on Ghost paper, a sheet every 10 s.
- **Heavy Blots**: slow (0.25 heights a second), a 0.15 s settle, Flow 3.0 and a
  10° Corner Angle, so the pen stops at nearly every vertex and the ink pools at
  every stop; cream paper.

`presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

There's nothing to install: the first time Arena or Avenue loads Plotter, it
writes them into `Documents/Resolume Arena/Presets/Video Effects/SW Plotter/`
(Avenue's own folders in Avenue) before Resolume reads that folder. Loaded
anywhere but Resolume, it writes nothing. No preset touches Threshold or Detail
(the tracer's settings belong to the clip), Mix, New Sheet (a button, not a
setting), the About block or Arena's Opacity, and none picks Paper Alpha, which is
a decision about how the layer is set up: they use White, Cream or Ghost. Plotter
only replaces a preset it wrote and you haven't changed: edit one and yours stays,
delete one and it stays gone. Delete the `SW Plotter` folder to get them all back,
or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 24 September 2026. v0.1.1
adds the presets above, and:

- With Resolume's preview or thumbnails open, the pen keeps time. Resolume draws
  each moment again for every view, and each draw used to move the pen: with two
  views open it ran 1.25 times fast and a 30 s Auto Sheet came off at 24 s; with
  three, 1.5 times and 20 s. A repeated draw now moves nothing.
- The pen no longer jumps a quarter of a second of its drawing a few frames into
  every session, when Resolume's clock takes over from the plugin's own.
- On Paper Alpha, the carriage and the nib no longer leave bright fringes on the
  layer below where they cross ink.
- It hands Resolume back its graphics state after every frame, and Resolume's
  blending can't get into the drawing.
- Creating the effect no longer starts a shell: it took 3.9–4.1 ms and now takes
  10–14 µs. The log folder is made when the effect starts drawing, and works with
  an apostrophe or a quote in the path.
- Nothing else about the picture changed: on White, Cream, Ghost and Clip paper,
  still and moving, with Chase and Show Travel on, v0.1.1 renders byte for byte
  what v0.1.0 did.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through
its REST API. It loads, and every one of the six presets is listed under SW
Plotter and recalls exactly the values `presets/arena.json` asks for, read back
through the API. Each was drawn there as a still on a test picture; none was
watched moving, so the pen's pace, and the fixes above, are proven by the
harness, not in Resolume.

Verified by measurement on an M4 Max: on macOS 26.4 for v0.1.0 (2026-09-24),
and again for v0.1.1 on macOS 26.4.1 (2026-11-29), where `tools/verify.sh`
passes against a fresh universal build, its oxbow host step and its Arena
presets step included. Every GL check runs at 320×180 and 1280×720, and again on
Apple's software renderer; every tolerance is derived and written down in
[AGENTS.md](AGENTS.md).

| Check | Result |
| --- | --- |
| Trapezoid timing | a 0.6-height stroke at v = 0.3, a = 0.5 takes **2.7998 s** of pen-down time by the ink on the sheet against 2.8000 predicted (L/v + v/a + two settles); a 0.02-height stroke **0.6000 s** against 0.6000 (2√(L/a)); frame-counted to within one frame |
| Ink follows 1/v | where the speed is half cruise the column density is **2.018×** the middle's against 2.0125 predicted, both ends, tolerance 2% |
| Budget | five bars, 17.68 s of job: at every checkpoint the finished bars, the inked length of the current one and the untouched ones match the closed-form schedule to σ + 1 px |
| Staircase | slope 1/6 at a pitch of 18 px: every run on its level to 0.001 px, risers 0.150 apart (k·p) to 0.33 px; the straight line is 1.75 px away |
| Pen changes | 8 strokes over 4 pens: **4** trips to the carousel with Optimise, 8 without, every stroke in its pen's colour to 0.00% |
| Persistence | 30 idle frames leave the sheet byte for byte; a resize to 2× reproduces the bilinear blend of the old texels at 464,456 inked texels, worst 1.2e-7; New Sheet clears to exactly nothing |
| End to end | a filled square through the plugin's own detect passes is one closed black stroke of perimeter 1.3047 against 1.3333 (±8%), and is drawn on the sheet |
| Three draws an instant | from v0.1.1: 150 frames at the defaults, each instant drawn three times as Resolume's views draw it, against drawn once: the same job clock, pen-down time, strokes, traces, tear-offs and picture, at both rasters and on the software renderer. v0.1.0 ran the job clock to 3.75 s against 2.50 and 794 bytes of the picture differed. `verify.sh` also renders the card both ways and compares the two PNGs byte for byte |
| Resolume's clock | from v0.1.1: a millisecond host clock, voted in, drawn once and three times an instant, steps the pen one frame on every frame, the change-over frame included: **2.000 s** of job in 120 frames. v0.1.0's change-over stepped 0.2500 s, 2.233 s of job |
| Paper Alpha | from v0.1.1: no channel over alpha anywhere under the carriage at five moments of a stroke (v0.1.0: 4 pixels, by up to 28/255); every other paper opaque |
| Host GL state | from v0.1.1: a host state that is nobody's default (its own program, vertex array, buffer and textures on three units, blending, scissor, depth test and culling on, odd pixel-store values, and in a second run pixel buffers bound) comes back with all 27 items unchanged from InitGL, every kind of draw and DeInitGL, with no GL error, and 90 frames under it are byte-identical to 90 under a clean one. v0.1.0 changed 63 items, failed every draw with the host's pixel buffers bound, and 230,387 of 230,400 bytes differed under the host's blending |
| Constructor | from v0.1.1: **10–14 µs**, nothing written (v0.1.0: 3.9–4.1 ms, a shell and a log written); the log folder is made through a path with an apostrophe and quotes in it |
| Unchanged picture | v0.1.1 against v0.1.0 on White, Cream, Ghost and Clip paper, still and moving, Chase and Show Travel on: byte for byte |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| Negative controls | all nine checks **fail** on their perturbed plugin: infinite acceleration (twice), a job every frame, no quantisation, no pen sorting, a resize that clears, and from v0.1.1 a repeat draw that steps, a clock change-over taken across two clocks, and the host's GL state left unguarded. `--alpha` and the constructor check have no perturbed plugin: v0.1.0's code failing them is their proof |
| Mutation | `-0.5` → `-0.6` in the nib's Gaussian: caught by `--trapezoid` at both rasters (−8.8% against 1%) |
| No dead controls | all **19** swept parameters measurably change the picture |
| In an FFGL host | `oxbow` reports `SW Plotter` / `PL01` / `effect`, instantiates it and renders 120 frames |
| Binary | universal (`x86_64 arm64`), exports `plugMain`, ad-hoc signs |
| Render cost | **0.19–0.21 / 0.20–0.22 / 0.53 ms** a frame at 720p / 1080p / 4K as shipped (the tracer runs once a job); **0.73–1.69 / 0.77–2.05 / 1.15 ms** with a trace forced every frame, of which the tracer — readback, trace, plan — is 0.59–1.44 / 0.64–1.72 / 0.98 ms. Ranges over two runs on a shared GPU: the readback stall is what moves. From v0.1.1 a second view of the same instant, as Resolume's preview draws it, costs **0.004 / 0.009 / 0.005 ms** (v0.1.0: 0.125 / 0.136 / 0.482) |

**Not yet done:** in Resolume on macOS it's only been driven through Arena's
REST API (above); nobody has watched it draw in Arena's window or in a show. On Windows, v0.1.0 in Resolume Arena 7.27.1 (win-lab, Mesa llvmpipe, no GPU, 2026-09-24): the DLL loads from Extra Effects, registers as `SW Plotter` / `PL01` / effect, all 25 host controls match the declaration, it renders, Arena's log stays clean and all 19 controls move the picture: 9 of the fleet gate's 9 checks, in two runs (before and after the tear-off fix). Software rendering says nothing about a GPU or about speed. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
Footage has only been seen through `pltest --pipe` (the project video, on
Resolume's bundled demo clips): on a dark ground the Source palette is a dark
pen, because the stroke's colour is sampled at the edge, against the
background. No OpenFX port, and no Preset control: the six presets are only in
Resolume's own menu. There's a
[user guide](https://stoatworks-labs.com/software/plotter/guide/) and a
[browser demo](https://plotter-demo.stoatworks-labs.com/), which is a port to a web page rather
than the plugin. See [AGENTS.md](AGENTS.md) for what's assumed rather than
measured, the traps, and the open questions.

## Browser demo

[plotter-demo.stoatworks-labs.com](https://plotter-demo.stoatworks-labs.com/)
runs the plugin's own shaders in WebGL2 (the detect chain, the ink pass
assembled from the same three pieces, the composite), copied across unedited
and checked character for character by `demo/tools/check_shaders.py` from
`tools/verify.sh`. Its CPU half (galvo's tracer, the planner, the machine
advancing by real elapsed time, the paper's bookkeeping) is a **hand port to
JavaScript**, and nothing checks a port except somebody reading it. The page says so in its
banner and lists every other gap (RGBA8 stabilise buffers, a 16F paper where
the browser has no `EXT_float_blend`, Pens as a dropdown, New Sheet as a
button) in its disclosure. It's served from `demo/` by this repo's own
Worker and redeploys on every push to main.

## Build

    git clone --recursive https://github.com/stoatworks-labs/plotter
    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build
    cmake --install build          # into Resolume's Extra Effects

C++17 + GLSL 4.10, CMake, FFGL 2.1 (SDK vendored as a submodule). macOS
builds are universal (arm64 + x86_64) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster development build. Windows
needs GLEW via vcpkg.

## Building and testing

The offline harness drives the real plugin class headlessly on a synthetic
clock. The planner and the machine are plain C++ and need no GPU.

    ./build/pltest --out /tmp/frame.png     the test card, drawn
    ./build/pltest --plan                   the planner and the machine (no GL)
    ./build/pltest --trapezoid              a stroke takes L/v + v/a
    ./build/pltest --ink                    ink follows 1/v
    ./build/pltest --budget                 the strokes drawn by t seconds
    ./build/pltest --steps                  the staircase
    ./build/pltest --pens                   pen changes
    ./build/pltest --persist                the sheet, and a resize
    ./build/pltest --trace                  through the detect passes
    ./build/pltest --views                  an instant drawn three times moves nothing
    ./build/pltest --clock                  Resolume's millisecond clock, voted in
    ./build/pltest --alpha                  Paper Alpha under the carriage
    ./build/pltest --glstate                the host's GL state, handed back
    ./build/pltest --diag                   the constructor touches no disk
    ./build/pltest --repeat 3 ...           any render or check, drawn as Resolume draws
    ./build/pltest --negative               every check can fail
    ./build/pltest --bench                  720p and 1080p, and a second view
    python3 tools/sweep.py                  no control is silently dead
    tools/verify.sh                         all of it, plus a real host load

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under
`presets/arena/`, which is committed and compiled into the plugin, and
`tools/verify.sh` checks it is current.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
