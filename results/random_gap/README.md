# Random whistle gaps — B1 and B2 (prepared as v1.2, released in v2.0)

*"v1.2" below is the name of this experiment. It was not released on its own; the option is in demo program v2.0.*

![Demo: B1 with random whistle gaps over a strong-multipath channel at 0 dB input SNR](../../media/demo_b1_randomgap.gif)

*Demo (Korean UI, build v3.6 before the version renaming): B1 sends a Korean sentence with the random-gap option over a strong-multipath channel at 0 dB input SNR. In the transmitted spectrogram the gaps between whistles are irregular. The status line reads "원문 일치 · 랜덤 간격" (sentence recovered, random gaps) and "유효 9.1 bps" (goodput).*

← Back to the main page: [main README](../../README.md)

Developer: In-seong Hwang · Offline simulation · This page describes principles and results, not source code.

> **Random gaps apply to B1 and B2 only.** B3 and B4 are unchanged (their waveforms are identical with the option on or off), so their v1.0 results stand.
> Nothing here is a claim of covertness.

## Idea
In v1.0, B1 and B2 send their whistle units with the same 50 ms gap every time, so the rhythm is perfectly regular.
In v1.2 the **design mean gap is the same as in v1.0 (50 ms), and each gap is drawn at random from a shared key and the packet number.** The receiver knows the key and the packet number, so it rebuilds the same gap sequence and finds every whistle unit. Nothing extra is sent.

![Gap distribution and layout examples](gap_distribution.png)

*Left: the gaps used in this evaluation (400 packets × 31 gaps; design values, not measurements). Right: three example layouts against the fixed v1.0 layout.*

- Mean gap 50.9 ms (design mean 50 ms), median 35.7 ms, range 10–477 ms.
- The first gap after the preamble stays fixed.
- Packet length changes a little from packet to packet, so the net rate per packet varies slightly.

## Evaluation
The same experiment as the public v1.0 comparison, rerun with random gaps:
- B1 and B2, 12 simulated channels, white noise, input SNR −30 … 18 dB on a 3 dB grid, the same seeds as v1.0, up to 400 packets per condition.
- Criterion: input SNR at which PER ≤ 0.1 is **reached** (95 % Clopper–Pearson upper bound ≤ 0.1, first grid point).
- The plan, the labels and the sentence format below were fixed before the run (internal pre-registration and review).

**Labels per channel (v1.0 vs v1.2):** *kept* = both reached and the reach SNR differs by 3 dB (one grid step) or less; *better* / *worse* = it moved by more than 3 dB, or only one of the two reached; *neither reached* = both did not reach.

- **B1: of 12 channels, kept 11, better 0, worse 0, neither reached 0, borderline 1 (listed separately).** Signed shift of the reach SNR on reached channels: positive 0, zero 10, negative 1 (C6 Doppler approach, −3 dB).
- **B2: of 12 channels, kept 6, better 0, worse 0, neither reached 6.** Signed shift: positive 0, zero 6, negative 0.

| Channel | B1 v1.0 | B1 v1.2 | B2 v1.0 | B2 v1.2 |
|---|---|---|---|---|
| C1 single path | −12 | −12 | 3 | 3 |
| C2 weak multipath | −12 | −12 | floor | floor |
| C3 strong ISI | −9 | −9 | floor | floor |
| C4 wide delay spread | −9 | −9 | 6 | 6 |
| C5 time-varying | −9 | −9 | floor | floor |
| C6 Doppler (approach) | −9 | −12 | floor | floor |
| C6r Doppler (recede) | −12 | −12 | floor | floor |
| C7 East Sea model 100 m | −9 | −9 | 6 | 6 |
| C7 East Sea model 200 m | −9 | −9 | 6 | 6 |
| C7 East Sea model 300 m | −9 | −9 | 6 | 6 |
| C7 East Sea model 400 m | −9 | −9 | 6 | 6 |
| C3 + time-varying (demo) | undecided | undecided | floor | floor |

Values are reach input SNR in dB. 'floor' = not reached even at 18 dB. 'undecided' = the point estimate of PER is ≤ 0.1 at some grid point, but the 95 % upper bound never is.

**Borderline channel (B1, C3 + time-varying):** listed separately and left out of the counts, because v1.0 already sat on the threshold there. Packet errors out of 400, from −3 to 18 dB:
- v1.0: 47, 41, 40, 35, 38, 42, 42, 42
- v1.2: 48, 47, 43, 40, 42, 44, 42, 43

At 18 dB: v1.0 PER 42/400 = 0.105 [0.077, 0.139]; v1.2 PER 43/400 = 0.107 [0.079, 0.142].

**B2 channels where neither reached, at 18 dB (packet errors / packets, PER with 95 % CI):**

| Channel | v1.0 | v1.2 |
|---|---|---|
| C2 weak multipath | 43/60 = 0.717 [0.586, 0.825] | 43/60 = 0.717 [0.586, 0.825] |
| C3 strong ISI | 48/60 = 0.800 [0.677, 0.892] | 48/60 = 0.800 [0.677, 0.892] |
| C5 time-varying | 47/60 = 0.783 [0.658, 0.879] | 47/60 = 0.783 [0.658, 0.879] |
| C6 Doppler (approach) | 50/60 = 0.833 [0.715, 0.917] | 49/60 = 0.817 [0.696, 0.905] |
| C6r Doppler (recede) | 50/60 = 0.833 [0.715, 0.917] | 50/60 = 0.833 [0.715, 0.917] |
| C3 + time-varying (demo) | 53/60 = 0.883 [0.774, 0.952] | 53/60 = 0.883 [0.774, 0.952] |

**Net rate (mean over 400 packets):** B1 11.20 bps (v1.0 11.23), B2 6.33 bps (v1.0 6.34).

![B1: PER vs input SNR, fixed vs random gaps](per_B1_fixed_vs_random.png)
![B2: PER vs input SNR, fixed vs random gaps](per_B2_fixed_vs_random.png)

## Limits
- **Not a paired comparison.** Random gaps change the packet length and where each unit sits, so the overlap with the noise and channel realisations differs from v1.0. These are "results of the random-gap version", not the isolated effect of random gaps.
- **Not an independent re-check either.** Both runs share the same seeds, so most packets see very similar channel and noise realisations. The close agreement of the two tables is partly due to this.
- Channels and labels are not independent: every channel and both schemes share the same gap sequences. The counts are not a statistical test.
- White noise and simulated channels only, demo configuration. Not sea-trial performance.
- Packet-number synchronisation is automatic inside the simulator. Real-world packet-number synchronisation is not covered.
- Statistical similarity to whistles was not re-measured for this option.
