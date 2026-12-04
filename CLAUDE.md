# plotter

A pen plotter drawing the clip, as an FFGL **effect** (`PL01`, shown as
`SW Plotter`) for Resolume Arena/Avenue. C++17 + GLSL 4.10, CMake MODULE →
universal `.bundle` (macOS) + Windows `.dll`. MIT.

Read `AGENTS.md` before changing the planner, the machine, the ink renderer,
the sheet, or any check's tolerance.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build` — **not run from a session**, it
  writes into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/pltest --out /tmp/f.png --size 1920x1080 --frames 720`
  (`--verbose` lists the job's strokes; `--motion` drifts the card's square)
- Set anything by name: `--set "Max Speed=0.8" --set "Pens=2" --set "Paper=3"`
  (0..1 for sliders, real integers for `Pens`, the element index for options,
  0/1 for booleans)
- Press an event before a frame: `--press "New Sheet@300"`
- List parameters, kinds, defaults and ranges: `./build/pltest --list`
- The exact GLSL the plugin compiles: `./build/pltest --dump-shaders DIR`
- Footage through the real plugin — **`--pipe`**, raw RGBA frames in, raw RGBA
  frames out, with `--size WxH`, `--fps N` (frame n is clocked at n / fps) and
  an optional `--script` of `frame Parameter Name value` cues. A standard
  parameter ramps between cues; an option, boolean or integer **steps** (holds
  each cue until the next cue's frame); an event is pressed on the frame of a
  cue at 0.5 or more. A cue naming no parameter is refused with exit 2, a
  partial frame at the end of stdin ends the stream cleanly, a failed render
  or a closed stdout exits 1 (SIGPIPE is ignored):
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/pltest --pipe --size 1920x1080 --fps 30 [--script cues.txt] | ffmpeg …`
  **A reel has to be filmed from its first frame**: the sheet, the machine's
  place in its job and the stabilise history all carry across frames.

## Verify
- Everything: `tools/verify.sh` (fresh universal build + shaders + the no-GL
  checks + every GL check at 320x180 AND 1280x720 + the negative controls +
  `--pipe` + the host step (`--diag`, and the card drawn three times an instant
  = the same PNG as once) + the sweep + every GL check again on the software
  renderer + a bench + the bundle + oxbow + the Arena presets, ~3 min).
  `UNIVERSAL=dir` names the build directory (default `build-universal`; it is
  deleted and rebuilt)
- The browser demo's shaders are still the plugin's: `python3 demo/tools/check_shaders.py`
  (in verify.sh). The demo's CPU half (`demo/plugin.js`) is a hand port; only a reader checks it.
- The shaders alone: `tools/check-shaders.sh build/pltest` (compiles with
  glslc if installed; always greps for GLSL 4.10 reserved words)
- No name over 16 characters, none twice: `./build/pltest --names`
- The planner and the machine against their closed forms (no GL): `./build/pltest --plan`
- A stroke takes L/v + v/a, or 2√(L/a): `./build/pltest --trapezoid`
- Ink along a stroke follows 1/v: `./build/pltest --ink`
- After t seconds, the strokes the profile predicts: `./build/pltest --budget`
- A coarse Step Size is a staircase: `./build/pltest --steps`
- Pen changes = distinct pens: `./build/pltest --pens`
- Ink stays, survives a resize, New Sheet clears it: `./build/pltest --persist`
- A filled square through the detect passes is one closed stroke: `./build/pltest --trace`
- The host's habits (v0.1.1), GL: `--views` (150 frames drawn three times an
  instant = drawn once: machine exactly, sheet to 1e-4, picture to a byte),
  `--clock` (a millisecond host clock, voted in against a stated wall clock,
  steps the pen one frame a frame, the change-over included), `--alpha` (Paper
  Alpha has no channel over alpha under the carriage; other papers opaque),
  `--glstate` (a dirtied host state, pixel buffers bound and not, comes back
  after every kind of draw, 27 items, no GL error, and its blending stays out
  of a byte-identical picture)
- The constructor touches no disk and the log folder is made with mkdir(2)
  through quotes: `./build/pltest --diag` (no GL; runs alone, because the log
  opens once per process)
- `--repeat N` (any render or check) draws every frame N times at one SetTime,
  as Resolume draws its output, preview and thumbnails
- Every check above FAILS on a perturbed plugin: `./build/pltest --negative`
  (9; `--alpha` and `--diag` have no bit, v0.1.0's code failing them is their
  proof); one perturbation by hand: `./build/pltest --perturb BITS --ink`
  (bits in `Machine.h`; from v0.1.1 64 steps repeat draws, 128 steps the
  clock's change-over across two clocks, 256 leaves the host's GL state)
- Every GL check takes `--size WxH`; CI runs them at 320x180 (from v0.1.1 with
  `--views --clock --alpha --glstate`, and `--diag` in the no-GPU step)
- CI's renderer, on this Mac: `PLTEST_RENDERER=software ./build/pltest --persist --size 320x180`
  (Apple's software rasteriser; `verify.sh` runs every GL check on it)
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost: `./build/pltest --bench` (720p, 1080p, with a "second view ms"
  column: each instant drawn twice); `--bench-4k` adds 4K, once, by hand; both
  honour `--perturb`
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Plotter.bundle`
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- SW Plotter (`presets/arena/Video Effects/SW Plotter/`) has six, all Arena-only
  (there is no Preset control): Draughtsman, Watch It Think, Stepper Staircase,
  Neon Markers, Chasing Pen, Heavy Blots. Ledger `PL01`
  (`arena_presets_embed(plotter_core … PL01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Threshold, Detail, Mix, Opacity. New Sheet (an event) and the About
  block are never carried. No preset chooses Paper Alpha.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Notes
- **Nothing is drawn.** The heavy ends of a stroke, the blot at every
  pen-down, the darker corners, the staircase at a coarse step, the sheet as a
  collage of moments: all of it falls out of a trapezoidal motion profile and
  a renderer that deposits ink per unit *time*. If you are tempted to draw
  one of them, the chain is wrong somewhere and that is the bug.
- **`1/v` is never computed.** Each machine interval deposits `InkRate × dt`
  spread over the distance the carriage covered in it (galvo's renderer,
  turned from light into absorbance). Do not "simplify" it.
- **The paper is RGBA32F**, not 16F: the half-float blend truncates every add,
  and on a buffer that only ever accumulates that bias is systematic (0.8%
  low on a long stroke, 2.9% on a short one — `--trapezoid` measured it).
- **The machine advances by real elapsed time from SetTime, frame-relative,
  in double.** Resolume's clock is ~500 million ms into a session; no float
  ever sees an absolute time, and no shader sees a time at all.
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. A
  draw whose raw host time moved under `kRepeatSeconds` (0.0005) is a repeat,
  judged before the unit vote: it calls `composite()` and steps nothing (pen,
  ink, stabilise filter, Auto Sheet and idle timers, tracer), for up to
  `kMaxRepeats` (8) in a row; more is a stopped clock and every draw counts.
- **The frame the unit is settled on steps by the host's own frame**, never
  `now - lastHostTime` across the wall and host clocks (v0.1.0 leapt 0.25 s).
  The harness's declared clock never meets the vote: use `--clock`.
- **`HostGLState`** (a class in `Plotter.cpp`) wraps InitGL, ProcessOpenGL and
  DeInitGL: every ffglex `Scoped*` binding resets to 0 on exit rather than
  restoring, and a texture allocation binds on the ACTIVE unit and so clears
  the host's texture there. It saves the host's state on entry and restores it
  on every return; blend, scissor, depth and cull off, unit 0 active, no pixel
  buffer bound for the passes. `PassBuffer::Clear` restores the clear colour and
  both framebuffers; the readback sets pack row length and skips to 0.
- **Never call `diag::init` from the constructor**: InitGL calls it, and the
  folder is made by mkdir(2), never a shell. The constructor touches no disk;
  the one exception is the preset installer inside Arena/Avenue, whose logger
  calls `diag::init` itself.
- **Apple's software renderer does not repeat additive blending to the last
  bit** run to run (~1e-7), so `--views` allows 1e-4 on the sheet and 1 byte on
  the picture.
- **The paper survives a resize** by being resampled into the new buffer
  (`PassBuffer::Swap`); `--persist` checks it texel by texel.
- **The carriage parks at the carousel** (just off the top-left corner) and
  starts a session holding no pen, so the first stroke costs one 0.35 s swap
  and one travel. Starting at the origin cost a 2 s trip first, and six
  seconds of a demo clip drew two strokes.
- **The tracer is galvo's**, copied with attribution, not rewritten. It is
  asked for work only when the machine has none (or, in Chase, whenever a
  stroke ends): one readback per job, not per frame.
- **Parameter names must be unique and ≤ 16 characters** — `--names` checks.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can
  widen it, so every slider is 0..1 and `Controls.cpp` holds the units.
  Options are mapped by index; `Pens` is a real integer.
- `sample`, `half`, `layout`, `filter`, `input`, `output`, `common`, `active`,
  `patch`, `flat`, `packed` are GLSL reserved words. `check-shaders.sh` greps.
- `far` and `near` are MSVC `windef.h` macros; galvo's `far` became `farIndex`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no
  host can instantiate the plugin at all.
- `plotter_core` is an OBJECT library, not STATIC — the plugin registers itself
  from a file-scope constructor nothing references by name.
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `PL01`, display name `SW Plotter`.

## Released
- v0.1.0, 2026-09-24, at `github.com/stoatworks-labs/plotter`, with a user guide,
  a browser demo and a project video. v0.1.1 next (the Arena presets and the host
  fixes).
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29,
  all six presets listed and recalled exactly (`arena_presets.py check`) and drawn
  as stills (`shots`), never checked moving. On Windows v0.1.0 ran in Resolume Arena 7.27.1 on software rendering (win-lab): the fleet gate's 9/9, all 19 controls live. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- Footage has been seen through `--pipe` only (the project video).
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are GENERATED by the backend's sync scripts;
  do not hand-edit them. The user guide is `docs/USER-GUIDE.md`, rendered to the site and
  `docs/USER-GUIDE.pdf` by the website's `build_guides.py`.
- No OpenFX port, no Preset control (the six presets are Arena-only).

## Browser demo

`demo/` is the page at **plotter-demo.stoatworks-labs.com**, deployed from
`wrangler.toml` (a Worker route over a proxied DNS record, not a custom domain)
with `cf-run npx wrangler deploy` or by any push to main — no build step; what
is committed is what is served. `demo/vendor/` is copied in by
`~/Projects/infrastructure/stoatworks-backend/resolume-demo/sync.sh plotter`
and is not a place to edit. Verify a deploy **by content, never by status
code**: `curl -s 'https://plotter-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'`.
From v0.1.1 the page has the repeat guard, so a control touched while paused
steps nothing (for up to 8 redraws in a row, as in the plugin); New Sheet tears
off on the paused redraw itself, where the plugin waits for the next instant.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
The folder and file are made in InitGL (mkdir(2)), never by the constructor; the
one exception is the preset installer's line inside Arena/Avenue.

    ~/Library/Logs/plotter/plotter.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\plotter\logs\plotter.YYYY-MM-DD.log   (Windows)
