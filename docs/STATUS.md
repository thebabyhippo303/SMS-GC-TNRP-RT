# Status — 2026-12-18 (intake and skeleton)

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

## Next

1. Lift on the gaming desktop (`scripts/make_core.sh`, `-O2`).
2. First boot: find the first host service the core needs and the first
   loud stop; the DSP mailbox protocol of the EAD microcode.
3. First picture through EoP, then gameplay; then the recorded route.

## Not verified

Everything past intake: no lift, no boot, no picture, no audio.
