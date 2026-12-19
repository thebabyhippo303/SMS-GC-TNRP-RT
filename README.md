# Super Mario Sunshine · GameCube to Linux

If you stumbled upon this you are viewing a live experiment! Hopefully your favorite games will be finished by us or others (feel free to fork!) Windows and Android come soon. Visit us @ nimbusrecomp.org


A native static-recompilation port of **Super Mario Sunshine** (GameCube,
`GMSE01`, revision 0) built with the TNRP method: the game's PowerPC code is
lifted ahead of time to C (**Nimbus Lifter Kit 07**) and compiled to one
native module, and a fresh host supplies guest RAM, the Flipper device
registers, timing/interrupts, pads, memory card, disc and the audio DSP's
work. Graphics go only through **Eye of Providence (EoP)**, the TNRP Vulkan
renderer, opened as a GX window session and fed typed Direct GX records.
There is no emulator and no interpreter anywhere in this tree, and no
fallback path: an unlifted guest address, an unknown device register or an
unrecognised DSP command is a loud stop that names itself.

The host, scripts and launcher started from the
[Beyblade VForce port](https://github.com/thebabyhippo303/Beyblade-GC-Ember1.1-Template).

## Delfino Airstrip gameplay

| | |
|---|---|
| ![File select: "Select data." with "New" over the lit A, B and C blocks, Mario on the beach, the sea behind mostly white](docs/screenshots/file-select-blocks.png) | ![Opening film: Mario, Peach and a Toad seated in the plane](docs/screenshots/plane.png) |
| ![Delfino Airstrip: Peach says "Mario, be careful! I have a bad feeling about this..."](docs/screenshots/airstrip-peach.png) | ![Delfino Airstrip: Mario in control behind Peach and two Toads, the HUD showing Shines, blue coins, coins and three lives](docs/screenshots/airstrip-control.png) |
| ![Delfino Airstrip: Mario jumping on the runway beside the plane's wheel](docs/screenshots/airstrip-jump.png) | ![Title screen with the performance overlay](docs/screenshots/title.png) |

All pictures are from the native port in the EoP window on the laptop, played
live with the keyboard. The file-select, plane and airstrip pictures are from
a run started from the launcher with the Eye of Providence 0.1.4 release (the
one `setup.sh` installs). The title picture is older and used the 0.1.2
release.

## No game code or assets are in this repository

You need your own disc of the USA release, revision 0 (`GMSE01`): a plain
ISO, an NKit ISO, or the 7z/zip archive it came in. Setup checks the game ID
and the SHA-256 of its `main.dol`. Everything made from the disc (the lifted
C, the compiled core, saves, RAM dumps, renderer caches) is written to
`../work` next to this checkout and is never committed (see `.gitignore`).

## Requirements

- Linux x86-64 with a Vulkan driver (the renderer needs `libvulkan.so.1`,
  `libpng16` and `libfreetype`; see EoP's `REQUIREMENTS.txt`).
- Clang 20 (or clang), CMake 3.25+, Ninja, Python 3, git, curl, tar,
  sha256sum, patch, binutils (`nm`).
- For the launcher window: `python3-gi` with GTK 3. For archives: `7z`.

On Ubuntu:

```sh
sudo apt-get install build-essential git cmake ninja-build clang-20 python3 python3-gi \
  gir1.2-gtk-3.0 p7zip-full curl libvulkan1 libpng16-16t64 libfreetype6
```

## Quick start

```sh
# 1. Once: download Eye of Providence 0.1.6 (checksum pinned), build the host,
#    unpack and check your disc, lift and compile the game (all into ../work).
scripts/setup.sh "/path/to/your/Super Mario Sunshine disc or archive"

# 2. Play: the graphical launcher ...
scripts/launcher.sh
#    ... or straight from the command line (host options pass through)
scripts/run.sh [DISC] [host options...]

# optional: a "Play Super Mario Sunshine" desktop entry with your disc's banner as icon
scripts/desktop.py [DIRECTORY]
```

The lift (Nimbus Lifter, pinned) makes one native core from `main.dol`; this
game has no REL modules. The core is compiled at `-O2` (`SMS_OPT=O0..O3`
overrides). The recorded lift has 13,141 guest functions in 368 compile units
and a 243 MB `.so`. To build Eye of Providence from source instead of
downloading the release, run `EOP_FROM_SOURCE=1 scripts/setup.sh …` (see its
`BUILD.md`). `EOP_LIB=/path/to/libsagas_live_graphics.so` uses a library you
already have, and `EOP_DIR=CHECKOUT` an existing, built checkout. `SMS_WORK`
moves the work folder.

### Launcher

![The launcher: disc, renderer, host and game ready; internal resolution, full screen, vertical sync, overlay and volume](docs/screenshots/launcher.png)

**Choose disc…** takes an ISO, NKit ISO, GCM or an archive (unpacked once
into `../work/disc`); the cover is your disc's own banner. **Set up…** runs
`scripts/setup.sh` with a live log. The Setup card shows whether the disc,
renderer, host and game are ready; a core lifted at another optimisation
level or by an older lift is reported, not used. **PLAY** starts
`scripts/run.sh` with the settings on the right: internal resolution 1x to
6x, full screen, vertical sync, the performance overlay (F3) and volume.
These are Eye of Providence settings: the launcher writes them to the
renderer's files in `../work/eop/user` before each start, and the in-game
**F1** menu changes the same files. **Controls** lists the keys, **Saves
folder** opens `../work/saves`, **About** shows the license and this
repository. If the game stops, the launcher shows the last lines of its log
(kept in `../work/logs`). `launcher/launcher.py --check` prints what is ready
without a window.

## Controls

| Keyboard | GameCube |
|---|---|
| Arrow keys | Control stick |
| `X` | A: jump |
| `Z` | B: dive, talk, pick up |
| `C` / `S` | X / Y: switch nozzle / look around |
| `D` | Z: map |
| `Q` / `W` | L / R: camera / FLUDD spray |
| `Return` | Start: pause |
| `F1` / `F3` / `F11` | Renderer menu / performance overlay / full screen |

The keys are the renderer's pad bindings; the host reads the pad the
renderer reports. A controller works as player 1 (through the renderer's
SDL3 input; bind buttons in F1 → Controls), and its analog R trigger sprays
as hard as it is pressed. Controllers 2-4 attach to the game's channels 2-4.
So far only the keyboard has been used in play, for menus, walking and
jumping; the other game actions in the table are the game's, not yet tried
in this port.

## Status

**Early bring-up, playable on Delfino Airstrip.** In quick tests on the
laptop (not proof) the game boots, plays its intro film, reaches the title
screen and file select, creates its file on the memory card ("File
created."), starts a new game and plays the opening films; on Delfino
Airstrip Mario walks and jumps under control through Peach's dialogue. It
has sound: the host mixes the game's JAudio voices as its own DSP program
does; the owner listened to a recording and heard the voices.

On 2026-12-18 (19:09-19:15 CST) the same path was played through the
launcher on the laptop, with computer use: the launcher showed "Eye of
Providence 0.1.4 (release)" ready, and PLAY started `sms-gc` with the 0.1.4
library. Seen in order: the renderer's first-launch screen (it measures
vertex decoding once for a new renderer version), the intro film, the title,
the file select with the A, B and C blocks lit, file A starting a new game
(the save file was already on the card), the opening films (they cannot be
skipped on a new file), the plane scene with Peach, Peach's dialogue on
Delfino Airstrip, then Mario in control with the HUD (Shines, coins, lives),
walking and jumping. Short key taps (45 ms) were missed on the file select
and in films; 250 ms holds worked.

Open faults:

- **The white sea.** The sea on the file-select beach is mostly white with
  teal specks, also on the 0.1.4 release. The white is draw `00A65CE0`, the foam layer
  `HAYAwave2` of `map.bmd` material `_mat1_1`. The disc material agrees with
  what the renderer gets, so the difference is at run time; skipping the layer
  shows a proper teal sea. The 320x224 EFB copy drawn right after it arrives
  with alpha 0 and is empty in the renderer. Both are being checked against
  the reference frame by frame.
- Sound: no reverb (effects lines), oscillator voices or send delays yet.
- The sun's glare: depth peeks are answered from the renderer's depth
  snapshot; the glare itself is not checked on screen.
- The opening films dip to 81-90% speed (THP decode on the CPU).

Not yet verified: audio against a real GameCube, gameplay beyond the
airstrip, continuing a save after a restart, controllers, any FPS figure from a measured gameplay route, Windows/Android and netplay.
`docs/STATUS.md` has the exact record and the next steps.

## Performance

The performance pass is not done: there is no recorded route and no
frame-time measurement yet. The only numbers are readings of EoP's
performance overlay in quick tests on the laptop (renderer at 1×, Eye of
Providence 0.1.2, paced), not measurements. Nothing has been measured or
recorded on 0.1.4:

| Where | Overlay reading |
|---|---|
| Title screen | 30 FPS of 30, Speed 100%, Max about 360% |
| Delfino Airstrip | 29-31 FPS of 30, Speed 99-100%, Max 182-262%, CPU thread 38-55% |
| Intro film (first boot) | 24.7 FPS of 30, Speed 81%, CPU 97% |

The game draws 30 pictures a second. A profile of the intro film's CPU thread
(perf, 12 s) put the THP decoder at about half the time
(`__THPDecompressiMCURowNxN` 33%, `__THPHuffDecodeDCTCompY/U/V` 19%) and the
lifter's out-of-line paired-single helpers at about 30%. The SDK idle loop
(`0x80348814`) is skipped (`--idle`, 24-31% of guest time at first boot).

Next: a recorded route that replays exactly, then measured uncapped and paced
runs on it.

## Replay and diagnostics

Run options: `--frames N`, `--seconds N`, `--uncapped`, `--status-every N`,
`--trace-{mmio,spr,di,si,dsp,exi} N`, `--save-dir DIR`, `--card-a FILE`,
`--eop-dir DIR`, `--idle ADDR:SDA`, `--rel-core` / `--rel-image` (unused by
this game); see `build/sms-gc --help`. `scripts/run.sh` passes any of them
through and sets `--idle 0x80348814:-22976` for this game's idle loop.
`--frames` and `--seconds` only stop a run; only `--uncapped` lifts the
real-speed pacing.

The pad of channel 1 can be recorded and replayed by video field:
`SMS_PAD_RECORD=FILE` writes `FIELD BUTTONS X Y` lines, `SMS_PAD_REPLAY=FILE`
plays them back and then hands the pad back to live input.
`SMS_PAD_SCRIPT="FIELD:BUTTONS:FIELDS,…"` holds buttons (hex) for headless
runs. Give each replay its own empty `--save-dir`. `SMS_EFB_PEEK=0` answers
depth peeks with 0 instead of the renderer's snapshot, which is not
deterministic; use it for exact replays. `SMS_DET_SYNC=0` raises GPU
draw-done / token interrupts when the renderer reports them instead of at the
emulated point (faster, not exact).

Diagnostics: `SMS_AUDIO_DUMP=FILE` (every pushed audio block),
`SMS_DUMP_RAM=FILE` (guest RAM at a stop), `SMS_FRAME_LOG=FILE` (one line per
game picture), `SMS_TRACE_PERF` (the overlay's numbers once a second),
`SMS_TRACE_VI=LO:HI` and `SMS_TRACE_FIN=LO:HI` (VI accesses / GPU sync state
for a field range), `SMS_TRACE_PAD`, `SMS_TRACE_MC` (memory card),
`SMS_TRACE_AI`, `SMS_TRACE_IRQ`, `SMS_TRACE_PIMASK`, `SMS_TRACE_VEC`,
`SMS_TRACE_IPL`, `SMS_TRACE_FONT`, `SMS_TRACE_SLICE`, `SMS_THREADS` (the SDK
thread list at exit), `SMS_WATCH_PC=ADDR,…`.

Performance switches: `SMS_PLACE=off` leaves thread placement to the
scheduler; `SMS_HUGETEXT=0` / `SMS_HUGERAM=0` keep the core's code / guest RAM
on 4 KiB pages (use `SMS_HUGETEXT=0` when profiling, so `perf` can name the
core's functions).

## Smoke test

```sh
tests/smoke.sh ../work/ppc/native/*.so /path/to/disc.iso /path/to/libsagas_live_graphics.so 120
ctest --test-dir build --output-on-failure   # Hashi gc-dev contract test
scripts/gate.sh                               # source rules (EoP required, no emulator, no game data)
```

`tests/smoke.sh` boots the core headless (under `xvfb-run` without a display)
for the given number of fields and fails on any loud stop.
`scripts/build_all.sh [DISC] [EOP.so]` builds the host, lifts if given a disc,
and runs the smoke test.

## Source layout

| Path | What |
|---|---|
| `host/gc_host.cpp` | The host: DOL/disc loader, Flipper device model (CP/PE/VI/PI/MI/DSP+ARAM+AI/DI/SI/EXI/GP), timing and interrupts, EoP session (Direct GX records, audio, pads, depth peeks, overlay numbers), memory card, IPL RTC/SRAM/font, the JAudio DSP handler and mixer |
| `host/gc_ax.cpp` | The AX DSP microcode's frame work, from Beyblade (this game uses JAudio, not AX) |
| `host/gc_disc.cpp` | The disc image reader (or a bare `main.dol`) |
| `lift/` | Lift profile and the Direct GX profile `dgx.json` |
| `launcher/launcher.py` | The GTK launcher (`--check` prints what is ready without a window) |
| `scripts/setup.sh` · `run.sh` · `launcher.sh` · `desktop.py` | One-time setup, command-line play, the launcher, a desktop entry |
| `scripts/build_eop.sh` · `build_host.sh` · `make_core.sh` · `build_all.sh` | The renderer (release download or source build), the host, the lift, all of it plus the smoke test |
| `scripts/smsdisc.py` | Disc check, archive import, banner |
| `scripts/make_ipl_font.py` | The IPL ROM font from DejaVu Sans (`host/ipl_font_ansi.inc`) |
| `scripts/gate.sh` · `tests/smoke.sh` | Source gate · headless smoke run |
| `third_party/hashi/` | Vendored Hashi components (GPL-3.0): `gc-dev` and `gc-cheats` |
| `docs/STATUS.md` · `docs/JAUDIO-DSP.md` | What is verified and open · reading notes on the game's DSP microcode |

## Timeline

Times from this repository's history (CST), from the first commit; the last
two entries are from the Eye of Providence release and the live test.

- **T+0 (12-18 05:05)**: the repository (GPLv3 LICENSE).
- **T+16m**: Skeleton from the Beyblade VForce port; disc intake (one DOL, no
  REL modules, JAudio not AX); the Direct GX profile proven against
  Beyblade's `GXBegin`.
- **T+43m**: First boot: the intro film plays through Eye of Providence; the
  JAudio microcode handshake; the idle loop.
- **T+52m**: ARAM DMA direction from bit 31; `GXDrawCubeFace` outside Direct
  GX scopes (Nimbus Lifter pinned at `c88fc71`).
- **T+1h22m**: PI FIFO registers with the high half at the lower address;
  EFB peeks answered 0.
- **T+1h28m**: Playable on Delfino Airstrip: title, file select, card save,
  new game.
- **T+1h46m–2h11m**: The JAudio microcode read (`docs/JAUDIO-DSP.md`), then
  the host's mixer: the game has sound.
- **T+2h14m–2h22m**: Depth peeks from Eye of Providence's depth snapshot;
  Eye of Providence 0.1.3 pinned.
- **T+2h29m–6h34m**: The black file-select blocks traced to a 0/0 light
  attenuation; fixed in Eye of Providence `b6b670d`.
- **T+6h46m–8h33m**: The white sea traced to the foam layer `00A65CE0` and the
  EFB copy after it; still open.
- **T+8h28m**: Disc check reads the disc magic word.
- **T+9h24m**: An FST placement change tried and reverted.
- **T+9h47m**: ARAM past 16 MiB is the empty expansion port, not a wrap.
- **T+10h14m**: Airstrip checked after the ARAM fix; the runway goop matches
  the reference.
- **T+13h59m (19:04)**: Eye of Providence 0.1.4 released with `b6b670d`;
  pinned in `scripts/build_eop.sh`. `scripts/gate.sh` now looks for this
  game's `GMSE01.so` instead of Beyblade's `19B532.so` (a copy-over fix).
- **T+14h04m–14h10m**: Played through the launcher on 0.1.4 to Mario in
  control on Delfino Airstrip; the file-select blocks are lit.

## Changes made to Eye of Providence

Eye of Providence is changed in its own repository, tested there and
released; this port pins the release by SHA-256 in `scripts/build_eop.sh`
(**0.1.6**, tag commit `d5b8fdf`). 0.1.6's one change, a texture copy sampled through a larger descriptor placed at its top-left, was made for the Budokai shadows; this game was not re-run on 0.1.6.

- **0.1.3** (EoP commit `7607433`, for this game): `sagas_gx_efb_peek_z`,
  `GXPeekZ` for hosts with no FIFO path. Sunshine reads the depth under the
  sun every frame to decide its glare; the export answers from the
  renderer's depth snapshot.
- **0.1.4** (tag commit `c0dd6c3`): EoP `b6b670d`, for this game: a light
  whose attenuation is 0/0 adds nothing (no NaN). This fixes the black
  file-select blocks. 0.1.4 is 0.1.3 plus this commit and `8d5b4ef`,
  `09f3cde` (TMEM preloads, for Harvest Moon's font). EoP's 69 tests pass,
  and its trial scene is pixel-identical to 0.1.3.
- **Not released:** EoP `ffd4dc9` (hand-set texcoord scale) broke Harvest
  Moon's village field. It was reverted on EoP's main branch as `2ed54ae` and
  is not in 0.1.4. The first showing of the file-select fix was on a local
  build whose HEAD contained it.
- **0.1.5** (tag commit `2da1430`): the CPU-written XFB (`49ef132`,
  `1824c61`, `2da1430`), made for the Dino Thunder, Finding Nemo and Cars
  movies, not for this port. This game's boot was checked on 0.1.5 off
  screen (2,185 frames, no flashed frame); the play above was on 0.1.4.

## License and provenance

The host, scripts, launcher and documents are **GPL-3.0-only** (`LICENSE`).
The vendored Hashi components are GPL-3.0, as upstream Hashi now is
(`third_party/hashi/LICENSE`); the IPL font is drawn from DejaVu Sans
(`third_party/fonts/DejaVu-LICENSE`). Nimbus Lifter (pinned Kit 07 commit),
Eye of Providence (0.1.6 release) and the game disc are not bundled and stay
under their own terms. The JAudio handling was written from the CPU side of
the CC0 Super Mario Sunshine decompilation and our own reading of the game's
DSP program; no emulator code is used. Exact revisions, digests and borrowed
components are in `PROVENANCE.md`.
