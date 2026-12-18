# Status — 2026-12-18 (playable on Delfino Airstrip; silent)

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

1. JAudio voice mixing (AFC ADPCM, PCM from ARAM and main RAM, sends,
   auto-mixer) into the sync frame's output buffers. The microcode is
   being read (`docs/JAUDIO-DSP.md`): command table, sync frame, sub-frames
   of 80 samples, pitch in 4.12, the buses and their surround matrix, the
   effects lines, the output stage, the per-voice chain, the resampler,
   the send kernel and the AFC decode are mapped. First in the mixer: the
   `done` flag (the only voice result the CPU reads; without it stopped
   voices are never released), then decode, resample, sends, output.
2. The picture gaps above (file-select previews, sea speckles), EFB depth
   peek through Eye of Providence.
3. A recorded route that replays exactly; then profile gameplay and start
   the hybrid core (THP decode first).

## Not verified

Gameplay, audio output, saves, controllers, the launcher path, any FPS
figure from gameplay.
