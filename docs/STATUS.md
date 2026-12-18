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
  previews are black squares; the sea on the file-select beach has white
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

## Next

1. The picture gaps above; check the sun glare on screen (light rays now show
   on the title screen). **File-select "previews"** (open): a renderer probe (every draw whose TEV
   stages include the black/white remap `lerp(TEVREG0, TEVREG1, CPREV)`)
   shows the TEV colour registers arrive correctly (the title's letters get
   `TEVREG0 = (0,0,255,0)`, `TEVREG1` white), so the first diagnosis
   (registers seen as zero) was wrong. The `cra1` suns (`load_sun_1/2.bti`,
   52x52 IA4) are never drawn while the screen is up: no draw of that size
   reaches the renderer. The blobs (rounded, about 95x80 on screen) come from
   another pane, next to be identified (`J2DWindow` `w_2` with
   `standard_window.bti` holds the suns in `load.blo`). For an empty ("New") slot `TCardLoad` hides
   both the Shine icons and the `cra1` suns (decomp `CardLoad.cpp`, WINDOW_OPENING),
   so the blobs are not its 2D panes: most likely 3D objects of the file-select
   scene. Found: they are the 3D file blocks `fileloadblocka/b/c.bmd` in
   `scene/option.szs` (textures `F_block_A`, `F_block_01_3`, CMPR 64x64), drawn
   black although CMPR draws correctly elsewhere. Probe: their draws are lit
   (`lit 1`, one colour channel) and stage 0 is `TEXC x RASC`. The lighting is
   sound: ambient 128 grey, material white (register), light 0 white (the
   sun, attenuation constant: cosatt and distatt (1, 0, 0)), diffuse clamped,
   so the lit colour is at least grey. The black comes from the texture term.
   The disc's textures decode bright (`gcarc.py tex`: `F_block_A` a yellow block
   with a red A, `F_block_01_3` a cream face with rivets), so the fault is how
   the renderer samples them. Its decoded copies are right too (`GC_TEX_DUMP`:
   the A, B, C and plain faces decode as on the disc), so the blocks' own
   textures are not the black. Skipping the renderer's 64x64 CMPR draws
   (`EOP_PROBE_SKIP`) removes the blobs entirely, so they are the blocks' own
   draws; everything those draws carry checks out: texcoords 0..1 per face,
   normals present and a valid normal matrix, no fog, no mipmaps (linear,
   clamp), lighting ambient 128 + white sun. The black is not theirs:
   the draws after them (renderer probe, in order) are two untextured cubes
   writing **alpha only** (colour write off), then passes blended with
   **destination alpha** (`DSTALPHA`, `INVDSTALPHA`), the last one writing
   colour. Skipping the block faces removes the blobs because the later passes
   need their alpha. So the black comes from the frame buffer's alpha as the
   renderer keeps it (the GameCube's depends on the EFB pixel format: next,
   the format in use there and how Eye of Providence stores and reads
   destination alpha). The black 64x64 CMPR texture at `00A84160` belongs to
   an additive overlay and is not the cause.
   The passes in detail (EFB `RGBA6_Z24`, alpha from the material register):
   two cubes alpha-only `One/Zero` (z LEQUAL, back culled, alpha 255), a quad
   alpha-only `One/One` (z always), then with no depth test and front faces
   culled: `DSTALPHA/One`, `DSTALPHA/Zero` (alpha 80), and the colour pass
   `DSTALPHA/INVDSTALPHA` (colour 60,70,120, alpha 20). **Constant
   destination alpha** (BP 0x42) is on in the alpha-only passes and the colour
   pass. These passes are the blocks' **shadows** (the grey patches on the
   sand), and they are not the cause: with constant destination alpha off,
   or the alpha-only passes skipped, or the colour pass skipped, the blocks
   stay black. So the blocks' own draws come out black. Left to check: the
   lit colour as the shader computes it (inputs: register material 255,
   ambient 128, light 0 white, spot attenuation with (1,0,0) terms, normals
   present), and the alpha channel's material source, which is the vertex
   colour these vertices do not carry. The
   sea draws (I4 64x64 `B_indYURAYURA_s`) run a five-stage TEV with two colour
   channels and alpha blending, the place to look for the **sea speckles** (`seaindirect.bmd`, an
   indirect-texture sea: `B_indYURAYURA_s` I4 64x64 + `indirectdummy` I4 8x8).
2. Sound: reverb (the effects lines), oscillator voices, send delays; PCM16
   from main RAM.
3. A recorded route that replays exactly; then profile gameplay and start
   the hybrid core (THP decode first).

## Not verified

Audio against a real GameCube, gameplay beyond the airstrip, saves, controllers, the launcher path, any FPS
figure from gameplay.
