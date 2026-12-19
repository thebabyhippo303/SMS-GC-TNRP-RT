# Status — 2026-12-18 (playable on Delfino Airstrip, with sound)

## Done

- **Disc intake** (laptop, `../work/disc`): `GMSE01`, disc 0, revision 0;
  `main.dol` SHA-256 `13934c86…9955`, 4,128,928 bytes, code at `0x80003100`
  (`0x2440` bytes) and `0x80005600` (`0x36DAC0` bytes), entry `0x8000522C`.
  174 files: 122 Yaz0 `.szs` archives, 24 `.aw` wave banks, 21 THP movies,
  one `.afc` stream, one `.asn`, one `.arc`. No REL modules.
- **Audio library:** JAudio (`JAIAsnData`, `DSP-MAIN`, `DSPMIX`); no AX
  strings in the DOL. The DSP runs Nintendo EAD's own microcode, not AX, so
  the host's AX/MusyX handler (`host/gc_ax.cpp`, from Beyblade) does not
  apply: a new DSP handler is needed.
- **Direct GX profile** (`lift/dgx.json`): the Nimbus Lifter's
  `dgx_game.py --ref-dol <Beyblade disc> --ref-gxbegin 80040BF0` proved
  this game's `GXBegin` (`0x8035DF88`, `0xF0` bytes) identical to Beyblade
  VForce's apart from call targets and the `__GXData` slot; the FIFO header
  store is `sth r31,-32768(r3)` at `0x8035E058` (count register 31);
  `__GXData` at `r13 - 29432`; GX library `0x8035A5C4..0x80363B70`.
- **Skeleton:** host, scripts and launcher from Beyblade VForce, renamed and
  adapted (one DOL, this disc, controls); `sms-gc` builds.

## The audio DSP protocol (from the CPU side of the CC0 decompilation)

Read in `doldecomp/sms` (CC0): `libs/JSystem/src/dsptask.c`, `dspproc.c`,
`JAudio/JASystem/JASAudioThread.cpp`, `JASDSPInterface.{hpp,cpp}`. No
emulator code was read.

- Boot: `DspBoot` adds a prior DSP task whose IRAM image is the `jdsp[]`
  array linked into the DOL (`sms_jdsp.inc`), init vector 0, resume vector
  0x10, yield buffer 8 KiB; the init callback waits for one DSP mail.
- CPU to DSP: a command is a word count (0 means 2), then a DSP interrupt
  (`DSPAssertInt`), then the words. A command with a callback is
  acknowledged by the DSP mailing `0xF355_xxxx` where `xxxx` is the
  command's top 16 bits (`DspFinishWork`).
- DSP to CPU: every mail carries the prefix `0xF355` in its top half;
  `0xF355FFxx` asks for the next audio frame (the audio thread runs
  `DSPBuf::updateDSP`, then `finishDSPFrame`); before the audio thread runs,
  the CPU answers with "release halt" (a two-word map).
- Commands: `0x81000000 | channel count` + channel buffer, render tables,
  ADPCM filter table, effects buffer (setup, acknowledged); `0x82000000 |
  sub_frames << 16 | mixer level` + left and right PCM output buffers (sync
  frame).
- Voices: 64 `DSPBuffer` records of `0x180` bytes, DMA'd to the DSP as-is:
  enable/done flags, pitch, six sends (bus, target and current volume,
  delay), an auto-mixer, AFC decoder state, FIR (up to 20 taps) and IIR
  filters, a distance filter; sample sources: AFC ADPCM (low and high
  quality), PCM8 / PCM16 in ARAM, PCM16 in main RAM (direct or resampled),
  and oscillators (square, saw, patterns, constant).

So the host needs a JAudio microcode handler, keyed by the fingerprint of
`jdsp[]` at upload, beside the AX one: first acknowledging setup and frame
requests silently (enough to boot), then decoding and mixing the voices.

## Sound and the sun (2026-12-18, laptop, quick tests, not proof)

- **JAudio mixer** in the host (`jaudio_voices`, `jaudio_fetch`), written
  from the game's own DSP program (`docs/JAUDIO-DSP.md`): AFC (high and low
  quality), PCM16 and PCM8 voices from ARAM with loops and ADPCM history;
  the 4.12 pitch resampler with the game's 4-tap table; the six sends or
  the auto-mixer (the game's pan-law table, surround) with volume ramps and
  the stop ramp; the buses folded to stereo, scaled by the mixer level and
  written into the sync frame's output buffers. A 16,000-field replay
  (`SMS_AUDIO_DUMP`): RMS 2,332, no clipping; 1,468 voices ended. The owner
  listened to a recording and heard the voices. Not yet: reverb (effects
  lines), oscillator voices, send delays.
- **EFB depth peek:** `GXPeekZ` reads are answered from Eye of Providence's
  depth snapshot through `sagas_gx_efb_peek_z`, new in **Eye of Providence
  0.1.3** (released for this: https://github.com/thebabyhippo303/eye-of-providence/releases/tag/v0.1.3,
  now pinned in `scripts/build_eop.sh`). In 5,000 fields 7,620 of the
  sun's depth peeks were answered from the snapshot (846 before the first
  snapshot answered 0). The answer comes from the GPU, so it is not
  deterministic: `SMS_EFB_PEEK=0` answers 0 for exact replays. The glare
  itself is not checked on screen yet.

## First gameplay (laptop, live play in the Eye of Providence window, quick test, not proof)

Played with keys in the window (computer use, laptop), overlay on, the
current host and core, Eye of Providence 0.1.2, renderer at 1×:

- Intro film, title screen (30 FPS at 100% speed, ~360% headroom), file
  select, "Do you want to create a file … in Slot A?" → **"File created."**
  (memory card), a new game, the opening films, then **Delfino Airstrip in
  the engine**: Peach's dialogue, then Mario walks and jumps under control,
  29-31 FPS of 30 at 99-100% speed, 182-262% headroom, CPU thread 38-55%.
- Fixed on the way (each a loud stop first): ARAM DMA direction (bit 31);
  GXDrawCubeFace outside Direct GX scopes (Nimbus Lifter `gx_scope_skip`);
  PI FIFO registers with their halves swapped (the draw-sync thread
  exited and the OS deadlocked); EFB peeks answered 0 like the Nimbus host.
- **Gaps seen:** no sound (JAudio voices not mixed); the file-select
  previews were black squares (fixed, below); the sea on the file-select beach has white
  speckles (probably an EFB copy or indirect-texture effect); the sun is
  always "covered" (EFB peek answers 0, no glare); the opening films dip
  to 81-90% speed (THP decode on the CPU, the first hybrid-core kernel).

## First boot (laptop, quick tests, not proof)

- **Lift** (gaming desktop, `scripts/make_core.sh`, Nimbus Lifter `b481a6a`,
  `-O2`): 13,141 guest functions, 368 compile units, `GMSE01.so` 243 MB,
  SHA-256 `8706ed28…`.
- **Boot:** the Dolphin OS starts (kernel of 5 June 2002, 24 MB), the disc
  reads work, and the game reaches its intro film "Welcome to Isle Delfino",
  drawn correctly through Eye of Providence 0.1.2 (typed Direct GX). No loud
  stop in 60 guest seconds.
- **DSP:** the host tells the JAudio microcode from AX by its fingerprint
  (`jdsp[]`, 7,392 bytes, FNV-1a-64 `598CD1528550A1E3`) and runs its
  protocol: setup acknowledged (`F3558100`), sync frames (7 sub-frames,
  mixer level `0x5000`) and the per-sub-frame handshake (release halt, then
  `DCD10004` + `F355FF00`); 23,758 sub-frames in 60 guest seconds. No voices
  are mixed yet: the game is silent.
- **Idle loop:** `0x80348814` in `SelectThread` (`lwz r0,-22976(r13)`;
  `cmplwi`; `beq`), checked by the host; 24-31% of guest time skipped.
- **Speed:** the intro film runs below real speed (overlay: 24.7 FPS of 30,
  Speed 81%, CPU 97%, GPU 1%). Profile of the CPU thread (perf, 12 s):
  `__THPDecompressiMCURowNxN` 33%, `__THPHuffDecodeDCTCompY/U/V` 19%, the
  lifter's out-of-line paired-single helpers (`ps_madd`, `ps_add`, `ps_sub`,
  `ps_mul`, `psq`) about 30%, `ext_write` (locked-cache writes) 6%. The THP
  decoder is the first native-kernel candidate of the hybrid core; inlining
  paired-single operations in the lifter would help every GameCube game.

## File-select blocks fixed (2026-12-18, laptop, Agent OS desktop, quick test)

- The black boxes on the file-select screen were the 3D file blocks
  (`fileloadblocka/b/c.bmd`, CMPR 64x64 faces, lit). Their colour channel
  uses lights 0 and 1; light 1 is unused (colour, angle and distance terms all 0),
  so its spot attenuation is 0/0. The NaN survived the multiply by its zero
  colour and the integer conversion wiped the lit colour to black. Fixed in Eye
  of Providence `b6b670d` (NaN attenuation is 0, as on hardware); the blocks
  show A, B and C. (`docs/screenshots/file-select-blocks.png` now shows the
  same screen on the 0.1.4 release; see below.)
- Ruled out on the way (renderer probes): the textures (decoded as on the
  disc, `gcarc.py tex` and `GC_TEX_DUMP`), texcoords, normals, fog, mipmaps,
  the block shadows' destination-alpha passes and constant destination alpha.

## Airstrip check after the ARAM fix (2026-12-18, laptop, quick test)

- With ARAM at 16 MiB (`0449f98`) the game still boots, creates its file and
  reaches the Delfino Airstrip arrival (Peach, the Toads, the plane). The pink
  and orange streaks across the runway are Shadow Mario's goop: the reference
  (mirror `tools/gc-reference/dolphin_frames.sh`, title to the arrival) draws
  the same, and Eye of Providence 0.1.3 does too.

## Eye of Providence 0.1.4 and the launcher path (2026-12-18, laptop, computer use)

- Eye of Providence 0.1.4 was released at 19:04 CST (GitHub pre-release,
  tag commit `c0dd6c3daf0f74c8ac731071de3ef3f93c670fcd`, tarball SHA-256
  `6c8d4ec6…44d8`). It is 0.1.3 plus `8d5b4ef`, `09f3cde` (TMEM preloads,
  Harvest Moon's font) and `b6b670d` (the 0/0 light attenuation, this
  game's file-select blocks). `ffd4dc9` is not in it (reverted on EoP main
  as `2ed54ae`). EoP: 69/69 tests; trial scene pixel-identical to 0.1.3.
- `scripts/build_eop.sh` pins 0.1.4. `scripts/gate.sh` now looks for
  `GMSE01.so` instead of Beyblade's `19B532.so` (left over from the copy).
- 19:09-19:15, through the launcher on the SUNSHINE Agent OS desktop, on
  stream: the launcher showed "Eye of Providence 0.1.4 (release)" ready; PLAY
  started `sms-gc` as its child with the 0.1.4 library. Seen: the renderer's
  first-launch screen (it measures vertex decoding once per new renderer
  version), the intro film, the title, the file select with the A/B/C blocks
  lit (black boxes on 0.1.3), the sea still white, file A starting a new game
  (the save file was already on the card), the opening films (not skippable
  on a new file), the plane scene with Peach, Peach's dialogue on Delfino
  Airstrip, then Mario in control with the HUD (Shines, coins, lives),
  walking and jumping.
- Input: on the file select and in films, 45 ms key taps were missed; 250 ms
  holds worked (keyboard input through the renderer).
- Pictures from this run: `docs/screenshots/file-select-blocks.png`
  (replaced), `plane.png`, `airstrip-peach.png`, `airstrip-control.png`,
  `airstrip-jump.png`; `launcher.png` is the 0.1.4 launcher.
- Performance was not measured on 0.1.4.

## Next

1. The picture gaps above; check the sun glare on screen (light rays now show
   on the title screen). The **sea speckles** on the file-select beach (`seaindirect.bmd`, an
   indirect-texture sea: `B_indYURAYURA_s` I4 64x64 + `indirectdummy` I4 8x8;
   a five-stage TEV with two colour channels and alpha blending) are open. Stage
   0 is a compare stage (bias 3, GR16 greater): `C2 = TEXA(map 1) > K0_A (128)`,
   the mask between the crest colour (stage 1, map 0) and the water (stage 2,
   map 2). On screen the sea is mostly white with teal specks, as if the mask
   were mostly set. Eye of Providence's compare math is right (G high, R low),
   **Found the layer (2026-12-18 afternoon):** the white is draw `00A65CE0`,
   the foam `HAYAwave2` (I4 256x256, both map 0 and 1) of `map.bmd` material
   `_mat1_1`, 11 vertices, three TEV stages: colour `2 x (lit colour + prev x
   REG1)`, alpha `2 x (lit alpha + tex x tex) x lit alpha`, blend
   `SRCALPHA / SRCCLR`, z LEQUAL without update. Skipping it shows a proper
   teal sea; forcing its material alpha to 24 gives the reference's look
   without the crests. The disc material agrees with what the renderer gets
   (material colour `ffffffff`, alpha channel unlit, one channel, ambient
   `80808032`), so by the GX formulas the layer is white: the difference is
   at run time. Next: what the game's sea code sets on this material or around
   it (the frame draws a 320x224 RGB565 EFB copy full-screen right after it,
   then the 1,352-vertex wave mesh), against the reference frame by frame.
   (The earlier stage analysis of `00880360` was Mario's own shading, not the
   sea.)
   Right after the foam the frame draws `00C53E00`, a 320x224 RGB565 EFB copy,
   full-screen (z off, `SRCALPHA / INVSRCALPHA`, colour `C0 + tex x vertex
   colour`, alpha `A0 + vertex alpha`): its vertex colours arrive as RGBA
   `ffffff00` (alpha 0) and REG0 is 0, so here it draws nothing; forced to
   alpha 255 it paints black, so the copy texture is empty in the renderer.
   Whether the game shows this pass (and with which copy) is the next check,
   with the foam: the sea's look may be this copy painted over the foam.
2. Sound: reverb (the effects lines), oscillator voices, send delays; PCM16
   from main RAM.
3. A recorded route that replays exactly; then profile gameplay and start
   the hybrid core (THP decode first).

## Not verified

Audio against a real GameCube, gameplay beyond the airstrip, saves, controllers, any FPS figure from
gameplay. (The launcher path was played on 0.1.4; see above.)
- 2026-12-19 02:35 Eye of Providence 0.1.5 (tag commit `2da1430`, the CPU-written XFB) pinned in `scripts/build_eop.sh`. This game's boot checked on the published 0.1.5 library off screen: no flashed frame.
- 2026-12-19 08:35 Eye of Providence 0.1.6 (tag commit `d5b8fdf`: a texture copy sampled through a larger texture descriptor sits at its top-left, which puts Budokai's projected shadows back under the fighters) pinned in `scripts/build_eop.sh`. This game was not re-run on 0.1.6.
