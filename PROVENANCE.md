# Provenance

Everything in this repository is GPL-3.0-only unless a file says otherwise.

## Started from

- **Beyblade VForce GameCube port** (same owner, GPL-3.0-only),
  https://github.com/thebabyhippo303/Beyblade-GC-Ember1.1-Template at
  `1574a8e`: the host (`host/`), scripts, launcher, tests and build files,
  renamed (`sms-gc`, `SMS_*` switches) and adapted to this game (one DOL, no
  REL modules, this disc's ID and `main.dol` digest, controls). That port's
  own provenance (Hashi components under MIT in `third_party/hashi`, the
  DejaVu font for the IPL ROM font, code adapted from the Nimbus host by the
  owner's permission, the VI interrupt rule following the public description
  of the GameCube VI) carries over with the files.

## Tools and components used, not bundled

- **Nimbus Lifter** (same owner), https://github.com/thebabyhippo303/Nimbus-Lifter,
  pinned in `scripts/make_core.sh` (`b481a6a2ebf35b8caa77c011d58ef439ba03f249`).
- **Eye of Providence** 0.1.2 Linux release (same owner),
  https://github.com/thebabyhippo303/eye-of-providence/releases/tag/v0.1.2,
  pinned by SHA-256 in `scripts/build_eop.sh`.

## Inputs read during intake (not in this repository)

- The player's own disc: `GMSE01`, revision 0, `main.dol` SHA-256
  `13934c863d649b1ddca1ca4d7748f49d28a571685cbee5fb1542545c32869955`.
- The symbol map of the Super Mario Sunshine decompilation,
  https://github.com/doldecomp/sms `config/GMSE01/symbols.txt` (CC0-1.0),
  used by `dgx_game.py` to find the GX library's functions. The map stays in
  the work folder.
- Beyblade VForce's `main.dol` (`GXBegin` at `0x80040BF0`) as the proven
  reference for the 2002 SDK build's `GXBegin`.

## Facts taken from other projects (no code)

The public Super Mario Sunshine recompilation that ran on the ModernGekko
runtime (SunPad's legacy engine, https://github.com/chrissotraidis/sunpad,
`docs/LEGACY-ENGINE.md`, GPL-3.0) records game facts this port will check
for itself before relying on them: the scheduler's idle loop near
`0x80348814`, a widescreen patch and a 60 FPS code. No code from SunPad,
ModernGekko, RecompCore, DolRecomp or Dolphin is used.
