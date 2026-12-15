# Composite whistle — B1 to B4 (option in demo program v3.5)

← Back to the single-whistle simulator: [main README](../README.md)

Developer: In-seong Hwang · Offline simulation · This page describes principles and results, not source code.

![Demo v3.5: B3 with the composite-whistle option over a strong-multipath channel at 6 dB input SNR](../media/demo_b3_composite.gif)

*Demo v3.5 (Korean UI), composite-whistle option: B3 mixes lone whistles with crossing descending–ascending whistle pairs over a strong-multipath channel at 6 dB input SNR. The status line reads "원문 일치 · 복합 · b3_dual" (sentence recovered, composite, dual-branch receiver) and "유효 49.4 bps" (goodput). The option is unchanged in demo program v2.0.*

> Demo program **v3.5** has a "composite whistle" checkbox for all four schemes (B1–B4). It is off by default. With it off, the transmitted signal is bit-identical to v3.4 (hash test) and the single-whistle receive path is unchanged.
> In a composite packet, some whistles sound alone and some sound in **overlapped pairs**. Each pair has one falling and one rising whistle that **cross** in time–frequency. Pairs are asymmetric, and how they overlap changes from pair to pair.
> Results are on the **Eb/N0 axis** only (energy per information bit over noise density), not on the input-SNR axis used in the main README.
> Nothing here is a claim of covertness. Whistle similarity was **not** measured for the composite whistle (criteria not final).

## Idea
A single-whistle packet sends its whistle units one after another. A **composite whistle** lets two units sound at the same time, like two whistles from one transmitter ("transmitter" means the simulated signal, not hardware). The same 128 information bits then take less airtime.

An earlier draft made every pair the same symmetric X: two whistles of equal length, starting together, crossing in the middle. The v3.5 design avoids identical shapes:
- lone whistles and pairs are mixed;
- the two whistles of a pair differ in length, band and curvature;
- the overlap form changes from pair to pair.

This is a design choice for variety. It was not fitted to measured whistle statistics.

## Prior work
Mimicking several overlapping dolphin whistles is not new. Kim et al. (*Electronics* 12(19):3999, 2023, [doi:10.3390/electronics12193999](https://doi.org/10.3390/electronics12193999)) mimic multiple overlapping dolphin whistles and address the interference between them. This page does not claim the idea of overlapping whistles. What differs here:
- the overlap layout (which units pair, their lengths, bands and crossing form) comes from a keyed hash and changes from packet to packet; the receiver rebuilds it from the key;
- every pair is one falling and one rising whistle that must cross on the design contours;
- the same composite option is applied to four schemes (B1–B4) and evaluated under the same rules (white noise, Eb/N0 axis, 60 packets per point).

Only the abstract of that paper was checked. No performance comparison with it was made.

![Randomized crossing composite, B1–B4](results/g10_composite_spectrogram.png)

*Spectrogram of the transmitted signal (no channel, no noise), example key and packet number. B1 and B2: first 5 s of a packet. B3 and B4: whole packet; the short falling whistle at 0–0.2 s is the synchronisation preamble. In this B3 example a falling and a rising whistle join near 1.1 s, then a lone rising whistle follows. The vertical stripes in the B4 panel are spectral spread at OFDM symbol boundaries.*

## Design
All random choices come from a keyed hash of (shared key, packet number, unit number). The receiver recomputes the same layout from the key and packet number; nothing about the layout is transmitted. In the simulator the receiver is given the packet number; a real link would need a shared counter or another way to agree on it. Exact seed and key rules: [SEEDS.md](SEEDS.md).

| Scheme | Single whistle | Composite option (v3.5) |
|---|---|---|
| **B1 contour shape** | 32 units of 0.3 s, each one of 16 contours (4 bits) | The key picks **some** units (about one in three) to overlap the previous unit. A pair uses one contour from a 16-contour **falling** codebook and one from a separately designed 16-contour **rising** codebook (10.5–19.5 kHz). Per pair the key chooses: which one comes first, a band shift of −1, 0 or +1 kHz for each whistle, and a delay class: 5–30 ms (35 %), 30–120 ms (45 %) or late 120–200 ms (20 %). The receiver decides a pair jointly: for each of the 16 × 16 candidate pairs it fits two complex gains by least squares and keeps the best fit. |
| **B2 time delay** | 32 slots, one falling contour per slot, its position in the slot carries 4 bits | In key-chosen slots a **rising** contour is added, with its own delay carrying another 4 bits. The rising contour is one of 8 shapes, chosen per slot by the key. |
| **B3 whistle-carrier DPSK** | DPSK units on fixed synthetic contours, one after another | Each unit is a lone whistle or one half of a pair (about half the units are paired). A pair is one falling and one rising whistle in random order. Each whistle has its own length (0.4–1.0 s), band and curvature. The overlap takes one of five forms, each with its own delay and crossing-position range: *x* (cross near the middle), *fork* (cross soon after the second starts), *merge* (cross near the end), *late* (the second joins late), *nested* (a short whistle inside a long one). |
| **B4 whistle-band OFDM** | One 0.5 s whistle carrying all 128 bits | Two whistles (one falling, one rising) of 0.23–0.32 s each, 64 bits each. The second starts a whole number of 5 ms OFDM symbols later. The overlap form is *x*, *fork*, *merge* or *late*, and the total length is at most 0.45 s. Where both whistles sound in the same symbol, the second whistle's subcarrier block is moved so that the two blocks never overlap. |

Selection rule (B1, B2): unit *i* overlaps the previous unit if the previous unit does not itself overlap and a keyed hash of (key, packet, unit) is below 0.5.

**Crossing rule and check (design contours, before the run).** A pair "crosses" when the frequency difference between the two whistles changes sign exactly once while both sound. The rule is strict for B2, B3 and B4 (every pair). It is relaxed for B1: the late delay class may not cross.

| Scheme | Pairs checked | Cross exactly once |
|---|---|---|
| B1, delays 5–120 ms | 16 × 16 contours × 2 orders × 9 band shifts × 24 delays = 110,592 | all |
| B1, late class 120–200 ms (relaxed; checked at 125–200 ms in 5 ms steps) | 73,728 | 94.5 % |
| B1, pairs in 100 check packets | 1,035 | 99.4 % |
| B2 | 8 rising shapes × 16 × 16 delays = 2,048 | all |
| B3 | 83 pairs in 100 check packets (five forms, 13–21 each) | all |
| B4 | 100 packets (four forms, 20–27 each) | all |

All contours are synthetic. No recordings are used.

## Setup
- **Arms:** the earlier symmetric-crossing design and the randomized v3.5 design, on the same packets (same bits, channel and noise realisations).
  - The earlier design was: B1 and B3 symmetric X pairs; B2 a mirrored rising contour; B4 two 0.25 s whistles starting together.
- **Channels:**
  - B1 and B3: C1 single path, C6 Doppler (approach), C5 time-varying, C3 strong ISI.
  - B2 and B4: C1 only. On C6 both composite and single whistles already had an error floor in an earlier run, so C6 was dropped before this run.
- **Noise:** white. **Eb/N0 grid:** 2 dB steps, five points per channel. Eb/N0 = total packet energy / 128 information bits.
- **Packets:** 60 per condition, 6,000 decodes in total. New packets, none used for tuning. B3 uses the rate-1/2 convolutional code and dual-branch receiver, as in the main README; B1, B2 and B4 are uncoded, as in the demo.
- **Pre-registration:** hypotheses, grids and the C6 change were fixed and committed before the run.
- **"Reached":** the first grid point where the 95 % Clopper–Pearson upper bound of PER is ≤ 0.1. With 60 packets this allows at most one packet error. A value x means the true threshold lies in (x − 2, x], so a 2 dB difference between two cells means anything from 0 to 4 dB.
- **Single-whistle values** below come from earlier runs with different packets and keys. Use them only as a rough reference. They can also differ from the main README's reach table by one grid step or more (e.g. single B1 did not reach on C5 and C3 here, but did in the main comparison), because the main table uses another run, other packets and the input-SNR axis.

## Result
![PER vs Eb/N0, B1–B4](results/g10_per_vs_ebn0.png)

**Eb/N0 (dB) at reach, 2 dB grid**

| Scheme | Channel | Single (earlier run) | Symmetric crossing (earlier design) | Randomized crossing (v3.5) |
|---|---|---|---|---|
| B1 | C1 single path | 22 | 22 | 22 |
| B1 | C6 Doppler | 22 | not reached (5/60 errors at 26; 6–7/60 at 20–24) | not reached (7/60 errors at 26; 6–8/60 at 20–24) |
| B1 | C5 time-varying | not reached (PER ≤ 0.1 from 22) | not reached (6/60 errors at 26) | not reached (7/60 errors at 26) |
| B1 | C3 strong ISI | not reached (PER ≤ 0.1 from 22) | not reached (10/60 errors at 26) | not reached (9/60 errors at 26) |
| B2 | C1 single path | 40 | 36 | 36 |
| B3 | C1 single path | 8 | 10 | 8 |
| B3 | C6 Doppler | 10 | 10 | 10 |
| B3 | C5 time-varying | 12 | 14 | 12 |
| B3 | C3 strong ISI | 20 | 18 | 20 |
| B4 | C1 single path | 16 | 16 | 16 |

Per-condition counts with confidence bounds: [results/g10_conditions.csv](results/g10_conditions.csv)

**Run-to-run variation (B1).** The symmetric-crossing B1 design reached 26 dB on C6 and C5 in an earlier run but did not reach here. Only the key and the packets differed between the two runs. Summed over the five points (300 packets), the packet errors were:

| Channel | Earlier run | This run | Fisher test |
|---|---|---|---|
| C6 | 12 | 33 | p = 0.002 |
| C5 | 27 | 48 | p = 0.013 |

Re-running earlier packets with the current code gave bit-identical results, so this is not a code change. B1 reach on C6 and C5 depends on the key and packets more than 60 packets per point can resolve.

### Rate and peak-to-average power ratio
| Scheme | Rate (bps): single → symmetric → randomized | PAPR (dB): single → symmetric → randomized |
|---|---|---|
| B1 | 11.2 → 15.3 → 15.2 | 4.3 → 8.9 → 9.0 |
| B2 | 6.3 → 9.4 → 9.4 | 4.5 → 8.9 → 8.9 |
| B3 | 55.2 → 85.0 → 60.9 | 7.1 → 10.5 → 10.2 |
| B4 | 170.7 → 256 → 205 | 8.7 → 12.9 → 13.5 |

Rate = 128 information bits ÷ packet length, averaged over packets. The single-whistle values come from earlier runs.

## What this shows
- **The randomized design kept the reach of the earlier symmetric design.** It reached PER ≤ 0.1 wherever that was tested as the main hypothesis: B1 on C1, B2 on C1, B3 on all four channels, and B4 on C1. Wherever the symmetric design reached, the randomized design was within one 2 dB grid step (from −2 to +2 dB).
  - This holds for one key, 60 packets per point and a 2 dB grid. A difference smaller than about 4 dB would not be detected.
  - Outside the pre-registered comparison points, the randomized design had more errors at a few low-Eb/N0 points: B1 C3 at 20 and 22 dB (23 vs 17 and 19 vs 11 of 60), B3 C1 at 6 dB (44 vs 35), and B4 C1 at 14 dB (11 vs 7). The paired test at B1 C3 22 dB gave p = 0.021 before correction and 0.21 after.
- **The main measured difference is rate.** Mixing lone whistles with pairs and giving each whistle its own length makes B3 packets longer (85 → 61 bps, now ×1.1 the single whistle) and B4 packets longer (256 → 205 bps). B1 and B2 rates stayed the same.
  - Pair share, shape, delay and length all changed together, so the cause of any difference is not separated.
- **B1 is still the weak scheme off the single-path channel.** Neither composite design reached on C6, C5 or C3. The single whistle also failed to reach on C5 and C3 in the earlier run. In that earlier run, lone units of composite packets also failed more often than units of single-whistle packets (C3: 9.0 % vs 1.8 %), so the overlap alone does not explain it.
- **Transmit-power cost:** a composite packet sends the same energy in less time and with a higher PAPR, so at equal *peak* power every composite costs more than its single whistle. For the randomized design, the B3 and B4 packets are longer than in the symmetric design, which gives back part of that cost (about 1.7 dB for B3 and 0.4 dB for B4 at equal peak power, computed from mean packet lengths and PAPR).

## B3 peak clipping (option)
The demo also offers a 7.5 dB peak clipper for the B3 composite. It was evaluated (60 packets per point, four channels) only on an earlier, **non-crossing** B3 composite design. There it had no detected packet-error cost and lowered the peak, but it raised energy outside 9–22 kHz from about −65 dB to about −28 dB of the total. For the v3.5 design it has only been checked to decode in the demo's self-test. Treat it as untested for this design.

## Limits
- Simulation only, with white noise. B2 and B4 were tested on one channel.
- One key, one overlap ratio (q = 0.5) and one set of delay ranges were tested. B1 results changed significantly between two runs that differed only in key and packets.
- Crossing was checked on the design contours. Whether the crossing is visible in the received signal depends on the channel.
- 2 dB grid and 60 packets per point. Differences of one grid step are at the resolution limit.
- The random ranges (lengths, bands, delays, overlap forms) are synthetic design values, not measured whistle statistics.
- Whistle similarity, naturalness and covertness were not measured.
