# Provenance

Exact revisions used to produce the recorded lift/run, and what was
borrowed from where. Everything in this repository is GPL-3.0-only unless a
file says otherwise. Game inputs, generated code and saves are **not** in
this repository (see `.gitignore`); they live in the per-user work folder
(`../work/` next to this checkout, or `$SMS_WORK`).

## Game input (user-local, not committed)

- Title: Super Mario Sunshine (USA), GameCube `GMSE01`, disc 0, revision 0
- Extracted `main.dol` SHA-256:
  `13934c863d649b1ddca1ca4d7748f49d28a571685cbee5fb1542545c32869955`
  (checked by `scripts/smsdisc.py`, `DOL_SHA256`); 4,128,928 bytes, entry
  `0x8000522C`
- 174 files on the disc; no REL modules. The DSP program the game uploads,
  `jdsp[]` in `main.dol`, is 7,392 bytes, FNV-1a-64 `598CD1528550A1E3` (the
  host tells JAudio from AX by this fingerprint).

## Lift (pinned Nimbus Lifter)

- Nimbus Lifter (Kit 07), commit `c88fc7143bd231727871bfa7aaf6c026b3c6cd3a`
  (pinned by `scripts/make_core.sh` since `fdd9def`; it reads the
  `gx_scope_skip` key in `lift/dgx.json`):
  https://github.com/thebabyhippo303/Nimbus-Lifter/tree/c88fc7143bd231727871bfa7aaf6c026b3c6cd3a
  The first pin (`905b6ce`) was `b481a6a2ebf35b8caa77c011d58ef439ba03f249`.
- Command: `nimbus-lift --profile lift-profile.json --input <disc.iso>
  --out <work>/ppc --compile --opt O2 --jobs N` (`scripts/make_core.sh`;
  `SMS_OPT` overrides the optimisation)
- Recorded result (first boot, gaming desktop, lifter `b481a6a`, `-O2`):
  13,141 guest functions, 368 compile units, `GMSE01.so` 243 MB, SHA-256
  beginning `8706ed28` (`docs/STATUS.md`). The digests of the `c88fc71` lift
  used for gameplay are not recorded here.
- The Direct GX profile `lift/dgx.json` was made by the lifter's
  `dgx_game.py`, which proved this game's `GXBegin` (`0x8035DF88`) against
  Beyblade VForce's (`0x80040BF0`, the same 2002 SDK build).
- The generated source tree and `.so` stay in the work folder. They are
  derived from the copyrighted game binary and are never committed here.

## Renderer (required, no fallback)

- Eye of Providence: https://github.com/thebabyhippo303/eye-of-providence
- The host opens exactly one EoP GX window session and refuses to start
  without it (`--eop is required`, checked by `scripts/gate.sh`).
- Recorded runs: the first gameplay (title, airstrip) used the 0.1.2
  release; the file-select fix was first shown on a local build of EoP's
  main branch (HEAD `ffd4dc9`, which includes `b6b670d`), not on a release.
  The launcher run of 2026-12-18 19:09-19:15 CST (file select to Mario in
  control on Delfino Airstrip) used the 0.1.4 release; the README's
  file-select, plane and airstrip pictures are from it. The title picture is
  from the 0.1.2 run.

## Renderer release used by setup

- Eye of Providence 0.1.4 Linux release, a GitHub pre-release
  (https://github.com/thebabyhippo303/eye-of-providence/releases/tag/v0.1.4,
  tag commit `c0dd6c3daf0f74c8ac731071de3ef3f93c670fcd`), tarball
  `eye-of-providence-0.1.4-linux-x86_64.tar.gz` SHA-256
  `6c8d4ec6a961226e4a9200025a48833f2ba327dd0a6d263cfaf241ea9ca844d8`
  (pinned in `scripts/build_eop.sh`).
- Before that: 0.1.3 (tag commit `76074334d015adf675e71c48d88b4ab10e7287fc`,
  tarball SHA-256
  `3f35c953c297d3f29a332acd875222a654c3ee6b074e0c0e00690be9791460c3`,
  pinned since `be7e291`), and before that 0.1.2.

## Changes made to Eye of Providence for this port

Eye of Providence belongs to the same owner. This port does not carry a
patched copy: each change was made in the renderer's own repository.

- **0.1.3: `sagas_gx_efb_peek_z`** (EoP commit `7607433`, released in
  `v0.1.3`). `GXPeekZ` for hosts with no FIFO path: the export answers from
  the renderer's depth snapshot. Sunshine reads the depth under the sun every
  frame to decide its glare.
- **0.1.4: NaN light attenuation** (EoP commit `b6b670d`, released in
  `v0.1.4`). A light with all-zero terms gave a 0/0 = NaN spot attenuation
  that blacked the whole lit colour (the file-select blocks); NaN is now 0,
  as on hardware. 0.1.4 is 0.1.3 plus this commit and `8d5b4ef`, `09f3cde`
  (TMEM preloads, for Harvest Moon's font); EoP's 69 tests pass and its
  trial scene is pixel-identical to 0.1.3.
- **Not released: `ffd4dc9`** (hand-set texcoord scale). It broke Harvest
  Moon's village field and was reverted on EoP's main branch as `2ed54ae`;
  it is not in 0.1.4.

## Started from

- **Beyblade VForce GameCube port** (same owner, GPL-3.0-only),
  https://github.com/thebabyhippo303/Beyblade-GC-Ember1.1-Template at
  `1574a8e`: the host (`host/`), scripts, launcher, tests and build files,
  renamed (`sms-gc`, `SMS_*` switches) and adapted to this game (one DOL, no
  REL modules, this disc's ID and `main.dol` digest, controls). That port's
  own provenance carries over with the files.

## Borrowed components (copied with the Beyblade files, notices preserved)

- **Hashi `gc-dev`** and **`gc-cheats`** (`third_party/hashi/components/`):
  GPL-3.0, `third_party/hashi/LICENSE`. Origin and revisions: the
  Beyblade port's `PROVENANCE.md`.
- **DejaVu Sans** glyphs for the IPL ROM font (`scripts/make_ipl_font.py` ->
  `host/ipl_font_ansi.inc`); license in `third_party/fonts/DejaVu-LICENSE`.
  Nintendo's ROM font is not used or shipped.
- From the Beyblade host, by the owner's permission there: code adapted from
  the private Nimbus host (2 MiB pages, the idea of the idle-loop skip and
  thread placement, the deterministic GPU sync design); the VI interrupt rule
  follows the public description of the GameCube VI.

## Written for this port

- The JAudio DSP handler and mixer in `host/gc_host.cpp` (GPLv3): the
  protocol from the CPU side of the CC0 decompilation (`doldecomp/sms`:
  `libs/JSystem/src/dsptask.c`, `dspproc.c`, `JASAudioThread.cpp`,
  `JASDSPInterface.{hpp,cpp}`), the mixing from our own reading of the game's
  DSP program (`docs/JAUDIO-DSP.md`, disassembled with the owner's
  `gcdsptool`). No microcode or emulator code is reproduced.
- The other host changes, `scripts/`, `launcher/`, `docs/`: GPLv3.
  `docs/screenshots/` are captures of this port running.

## Inputs read during intake (not in this repository)

- The symbol map of the Super Mario Sunshine decompilation,
  https://github.com/doldecomp/sms `config/GMSE01/symbols.txt` (CC0-1.0),
  used by `dgx_game.py` to find the GX library's functions. The map stays in
  the work folder.
- Beyblade VForce's `main.dol` (`GXBegin` at `0x80040BF0`) as the proven
  reference for the 2002 SDK build's `GXBegin`.

## Facts taken from other projects (no code)

The public Super Mario Sunshine recompilation that ran on the ModernGekko
runtime (SunPad's legacy engine, https://github.com/chrissotraidis/sunpad,
`docs/LEGACY-ENGINE.md`, GPL-3.0) records game facts this port checks for
itself before relying on them: the scheduler's idle loop near `0x80348814`
(checked: `SelectThread`, used by `--idle`), a widescreen patch and a 60 FPS
code (not used). No code from SunPad, ModernGekko, RecompCore, DolRecomp or
Dolphin is used.

## Hashi

`third_party/hashi` holds Hashi components (`gc-dev`: memory card, DTK, SRAM;
`gc-cheats`). Upstream, https://github.com/thebabyhippo303/hashi-lib, is now
licensed GPL-3.0 (its `LICENSE` at `5759a7031c9cbeef36b8af0333ca1bca4ca06981`,
copied to `third_party/hashi/LICENSE`); its source files still carry the MIT SPDX
header they had, as the copies here do.
