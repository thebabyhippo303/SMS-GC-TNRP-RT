# Super Mario Sunshine · GameCube to Linux (TNRP runtime)

A native static-recompilation port of **Super Mario Sunshine** (GameCube,
`GMSE01`, revision 0) on the TNRP GameCube stack: the game's PowerPC code is
lifted ahead of time to C by the **Nimbus Lifter** and compiled to one native
module; a fresh GPLv3 host supplies guest RAM, the Flipper device registers,
timing and interrupts, pads, memory card, disc and the audio DSP's work; all
graphics go through **Eye of Providence (EoP)** as typed Direct GX records.
There is no emulator, no interpreter, no FIFO path and no fallback: an
unlifted address, an unknown device register or an unrecognised DSP command is
a loud stop that names itself.

It is the second game on this stack after
[Beyblade VForce](https://github.com/thebabyhippo303/Beyblade-GC-Ember1.1-Template),
whose host, scripts and launcher it starts from.

## Status

**Early bring-up, playable.** Mario walks and jumps on Delfino Airstrip at the
game's 30 FPS, natively, through Eye of Providence; the memory card saves.
It has sound: the host mixes the game's JAudio voices as its own DSP program
does (no reverb yet). Some picture effects are still wrong (docs/STATUS.md).
Done so far:

- Disc intake: `GMSE01` rev 0, `main.dol` SHA-256 `13934c86…9955`; one DOL,
  no REL modules; audio is JAudio on Nintendo EAD's own DSP microcode (not
  AX), so the host needs a new DSP handler; 21 THP movies (decoded by the
  game's own lifted code).
- Direct GX profile (`lift/dgx.json`) made by the Nimbus Lifter's
  `dgx_game.py`, which proved this game's `GXBegin` word for word against
  Beyblade VForce's (the same 2002 SDK build).
- The host, scripts and launcher adapted from Beyblade VForce; the host
  builds.

`docs/STATUS.md` has the exact state and the next steps.

## The plan

1. A plain lifted core first: Sunshine boots and plays on generated code
   alone, on a recorded route that replays exactly (deterministic GPU sync).
   That core is the reference for everything after it.
2. Profile real gameplay per guest function.
3. A hybrid core: the hottest functions are replaced by matched C from the
   Super Mario Sunshine decompilation (`doldecomp/sms`, CC0) through adapters
   (32-bit guest pointers, guest-memory helpers, register conversion), each
   registered at dispatch, tested against the lifted body and the recorded
   route, and sent back to generated code on any mismatch. Fast native
   kernels where the profile shows math-heavy work.
4. PGO and BOLT last, trained on real play.
5. Measured against the public Super Mario Sunshine recompilation on the
   ModernGekko (Dolphin-derived) runtime, built on the same machine, on the
   same route: uncapped FPS, steady FPS, 1% lows and frame times.

## No game code or assets are in this repository

You need your own Super Mario Sunshine disc (USA, revision 0). The disc, the
lifted C, the compiled core, saves and RAM dumps stay in a private work folder
next to this checkout (`../work`), never in the tree.

## Changes made to Eye of Providence

Eye of Providence is changed in its own repository and released; this port
pins the release by SHA-256 in `scripts/build_eop.sh`.

- **0.1.3** (for this game): `sagas_gx_efb_peek_z`, `GXPeekZ` for hosts with
  no FIFO path. Sunshine reads the depth under the sun every frame to decide
  its glare; the export answers from the renderer's depth snapshot.

## License and provenance

GPL-3.0-only (`LICENSE`). Sources and borrowed components: `PROVENANCE.md`.
