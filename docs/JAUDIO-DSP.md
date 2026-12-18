<!-- Reading notes on the JAudio DSP microcode of Super Mario Sunshine (jdsp[] in main.dol), made with gcdsptool (tool mirror tools/gc-dsp). A description of behaviour in our own words; no microcode or emulator code is reproduced. -->

# JAudio DSP microcode (Super Mario Sunshine jdsp[], 7,392 bytes) — reading notes

Disassembled with `gcdsptool -n -r` (tools/gc-dsp). Addresses are DSP IMEM word addresses; @0xNNNN = DMEM word.

## Commands (CPU mail: count, then words; 0x002b)
- command word -> @0x0356; top byte & 0x7F, *2 + 0x0071 = jump table:
  0x80 nop, **0x81 setup -> 0x0091**, **0x82 sync frame -> 0x0247**, 0x83 -> 0x006f (nop),
  0x84 -> 0x0552, 0x85 -> 0x0564, 0x86 -> 0x0499, 0x87 -> 0x044d, 0x88 -> 0x04b5, 0x89 -> 0x047d.
- 0x0063: copy ACC0.M pairs of words from @0x0358.. (the mailed words) to @AR0.

## Setup (0x0091)
- 4 word pairs -> @0x0380.. : @0x0380/81 voice buffer (hi/lo), @0x0382/83 render tables, @0x0384/85
  ADPCM filters, @0x0386/87 effects buffer.
- DMA render tables (0x280 words?) to DMEM 0x0000? (0x04f0 with AR0 0x0280 / ACC1.M 0x0000) and ADPCM filters
  (0x20 words) to DMEM 0x0300.

## Sync frame (0x0247)
- @0x0388.. <- 2 word pairs (left / right output addresses).
- @0x0341 sub-frame count (from @0x0344 = command bits 16..23); @0x038e <- @0x0345 (mixer level).
- per sub-frame (BLOOP @0x0341): CALL 0x00ef, 0x0172, 0x090e, 0x0240; @0x0355 = sub-frame index.
- per voice i (BLOOP @0x0342 = voice count):
  - enable map: word @(0x04fc + i>>4), bit (15 - i&15) (the release-halt map) -> skip when clear (0x03d7).
  - DMA voice i: main address = @0x0380:0381 + i * 0x180 -> DMEM 0x0400, 0xC0 words (0x00ae).
  - skip when @0x0400 (enabled) == 0 or @0x0401 (done) != 0.
  - @0x03f8 <- @0x0433 (byte 0x66 constantSample).
  - @0x0406 (byte 0x0C useConstantSample) != 0 -> 0x0e5e.
  - source @0x0480 (byte 0x100): 9 / 5 AFC -> 0x02bf; 8 PCM8 ARAM -> 0x093e; 0x10 PCM16 ARAM -> 0x09c5;
    0x20 PCM16 MRAM direct -> 0x0a4d; 0x21 resampled -> 0x0a55; else oscillators -> 0x082b.
- Sub-frame = **80 samples** (0x50). Samples to fetch = (pitch @0x0402 * 80 + phaseFraction @0x0430) >> 12:
  pitch is 4.12 fixed point (0x1000 = 1.0).

## Per sub-frame helpers
- 0x00ef (downmix, after the voices? called first in the loop): rear-left bus 0x0f40 (80 samples) into front left
  0x0d00 at gain 0x7fff and into front right 0x0d60 at gain 0xb820 (negative, ~-0.56: surround matrix); the
  centre bus 0x0cc8 (0x28 = 40 words) into 0x0d00 at 0xb820 and 0x0d60 at 0x7fff; then clears 0x0ca0, 0x0f40,
  0x0fa0, 0x0a00, 0x09a0 (80 words each). 0x00e7 / 0x00d8: "bus += src * gain" kernels (ACC1.M = count,
  AR0 = source, AR3 = destination, ACX0.L = gain).
- 0x0172 (effects lines): 4 lines, records of 0x10 words at @0x03a8.. (DMA'd from the effects buffer); buses
  0x0dc0 + 0x60 k; a line with flags runs 0x012d: its delay buffer (main memory) is fetched / stored 0x50 words
  per sub-frame, FIR 8 taps (0x0bd7) when flags bit 0 / bit 1, sends 0/1: bus address @0x0394 / 0x0396 with
  gains @0x0395 / 0x0397 (0x00d8). Then 0x0c00 / 0x0c78 into the effect buses 0x0e80 / 0x0ee0 with the same
  0x7fff / 0xb820 matrix, and 0x0c00, 0x0c50 cleared.

- 0x0240: wait while @0x034e != 0 (the halt flag; the CPU's release-halt clears it) - one wait per sub-frame.
- 0x090e: oscillator wave tables (0x0180.., 0x01c0..) rebuilt each sub-frame.

## End of each sub-frame (0x03dc..0x0447)
- @0x034e = 1 (halt); mail via 0x0642 (4: DCD10004 / DSP_SYNC) then 0x064c (0xFF00 | sub-frame index @0x0355,
  prefixed F355): F355FFxx.
- 0x0c6b, 0x0c7d, 0x0cd2 (to read).
- aux centre bus 0x09a0 into front L 0x0d00 and front R 0x0d60 at 0x5a82 (0.707); rear bus 0x0ca0 (40 words)
  into 0x0d28 at 0xb820 and 0x0d88 at 0x7fff.
- 0x0d22 on 0x0d00 (likely the mixer level @0x038e and clamp), then DMA 0x50 words 0x0d00 -> main memory @0x0388
  (left output); 0x0fa0 (aux right subtract) into 0x0d60 at 0x8000 (-1.0), 0x0d22, DMA 0x50 words -> @0x038a
  (right output); both output pointers += 0xa0 bytes. 0x01f0 (to read).
- Output: 80 s16 samples per channel per sub-frame; a frame of N sub-frames fills 80 N samples of the left and
  the right buffer (DSPBuf's two halves). After the last sub-frame: 0x05db with AR0 = 0x0029.

## The voice chain (after the source switch; voice record at DMEM 0x0400 = byte offset * 1/2)
1. Decode the source into 0x0580 (AFC: 0x0768 when source 5, else 0x0ae1).
2. Resample 0x0580 -> 80 samples at 0x0520 (0x0dde, render tables; ACX1.L = 0).
3. Distance filter when @0x04a8 (byte 0x150) != 0 (0x0ce5).
4. FIR when @0x0484 (byte 0x108 filterMode) & 0x1f = taps != 0: history @0x0440 (byte 0x80), coefficients
   @0x0490 (byte 0x120), 0x0bf6; IIR when filterMode & 0x20: coefficients @0x04a4.. (byte 0x148), history
   @0x0454 (byte 0xa8), skipped when the coefficients are 0,0,0,0x7fff (0x0c11).
5. Auto-mixer when @0x042c (byte 0x58) != 0 (copied to @0x042d): 0x0d32, then to write-back.
6. Mixer delay history when @0x0407 (byte 0x0e) != 0: samples kept at 0x0477.. (byte 0xd0 mixerDelayHistory).
7. stopRequested @0x0485 (byte 0x10a): every send's current volume (word 0x040a + 4k) >>= 1; all zero ->
   @0x0401 (done) = 1.
8. Six sends, records at 0x0408 + 4k (byte 0x10 + 8k): address, target, current, packed (delay low byte, ...).
   Address 0 -> skipped (status flag). Per-sample step = (target - current) >> 5 (40-bit). Delay = packed & 0xff;
   when (src - delay) >= 0: 0x0d0a adds 80 samples from src - delay into the bus at the address with the
   ramping volume; the new current volume is stored back.
9. When useConstantSample @0x0406 == 0: resetRequested @0x0404 = 0. Write the record back to main memory (0x00b7).

## Resampler (0x0dde)
- Source pointer - 4: the 4 history samples @0x043c..0x043f (byte 0x78 resampleHistory) are put before it.
- Step = pitch @0x0402 (4.12) split into integer (ACX1.H) and 16-bit fraction (ACX1.L); position fraction =
  phaseFraction @0x0430 << 4.
- Integer step >= 4: no filter, 80 times out = src[pos >> 16] (0x0e52).
- Else 80 outputs, each sum of 4 consecutive source samples * 4 coefficients (40-bit multiply-add, rounded),
  the coefficient set chosen by the top bits of the position fraction (((frac >> 8) & 0xfc) words: 64 sets of
  4 taps) inside the render table DMA'd at setup (ACX1.L / @0x0361 selects the table, 0 for voices).
- Afterwards: phaseFraction = (position fraction >> 4) & 0xfff; @0x0433 (byte 0x66) = last output; history =
  the last 4 source samples consumed.

## Send kernel (0x0d0a): bus[i] += src[i] * volume
- AR0 source (80 samples), AR3 bus, ACC1.M volume (Q15 with MULC), ACX0 step (40-bit).
- Returns at once when volume and step are 0. 64 samples at the current volume, then volume += step, then 16
  samples: the volume moves once per sub-frame by (target - current) >> 5.

## AFC decode (0x0768 / 0x07b1..)
- Reads ARAM through the DSP accelerator (@0xffd3, CONFIG 4); position bookkeeping in 0x06f8 / 0x0716 / 0x06df /
  0x06d1 (block counts, end and loop: to read).
- Block header byte: coefficient index = low nibble -> pair at DMEM 0x0300 + 2 * index (the ADPCM table loaded
  at setup); shift from the high nibble (0x11 - ...); 16 nibbles per 9-byte block (source 9, HQ), 5-byte blocks
  for source 5 (LQ). Decoded into 0x0370.. then the voice's decoded-sample cache.

## What the CPU reads back (JASDSPChannel.cpp)
- enabled, done (isFinish), updateCount and stopRequested (the last two written by the CPU). The microcode's
  essential result for the game's logic is **done**: set when a stopped voice's send volumes have halved to 0, and
  when a non-looping sample ends. Without it voices are never released.

## To read next
AFC decode 0x0768 / 0x0ae1 (and 0x02bf..0x02e7 setup), PCM8 0x093e, PCM16 0x09c5 / 0x0a4d / 0x0a55,
oscillators 0x082b, constant 0x0e5e, resampler 0x0dde, filters 0x0ce5 / 0x0bf6 / 0x0c11, the send kernel 0x0d0a,
auto-mixer 0x0d32, write-back 0x00b7, 0x0d22,
0x0c6b / 0x0c7d / 0x0cd2 / 0x01f0, end of frame 0x05db, the mail routines 0x0642 / 0x064c.
