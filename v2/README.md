# v2.0 — one integrated whistle design

Developer: In-seong Hwang · Offline simulator · Results only; the source code and the construction method are not published (the released program necessarily contains the shapes and settings it runs).

v1.0–v1.1 implemented four schemes from published principles (B1–B4) and compared them under the same conditions.
v2.0 is an integrated design by the developer, built on what that comparison showed. Its building blocks are the published-principle schemes of v1.x; what is added is how they are combined and varied per packet (not described here). It is the default scheme in demo program v2.0.

## What changed from v1.1
In v1.1 every packet of a scheme looked alike: the same two contours, the same band, the same whistle length and the same spacing.
In v2.0 these change from packet to packet. Both ends share a key, so the receiver rebuilds the same frame.

| Signal feature | v1.1 B3 (single whistle) | v2.0 |
|---|---|---|
| Whistle modulation type | one | two types, mixed within a packet |
| Contour shape | 2 fixed sweeps | drawn from a set of synthetic shapes (no recordings) |
| Band, whistle length | fixed | vary per whistle |
| Overlapped whistles | none | some whistle pairs overlap |
| Gaps between whistles | fixed | vary per packet |
| Receiver | dual-branch | dual-branch (one hydrophone; two demodulation paths, one is kept) |
| Coding | rate-1/2 convolutional code | same |

## Confirmatory test (pre-registered)
The design, the pass rules and the analysis script were fixed and committed before the run, and the plan was reviewed. Packets, keys and seeds were not used during development.

This is the second confirmatory attempt. The first attempt missed the reliability rule on the 100 m channel at −9 dB. One overlap rule was then added, and the test was repeated with new keys and seeds. Both attempts are kept on record.

- **Channels:** East Sea model 200 m and 100 m (static BELLHOP impulse responses, see [Limits](#limits)).
- **Noise:** white. In-band input SNR −9, −6 and 0 dB.
- **Packets:** 128 information bits. 201 packets per condition for each of 3 keys. The v1.1 B3 single whistle ran on the same 201 packets as the reference.

![Observed PER and goodput](per_goodput.png)

| Check (pre-registered rule) | Result |
|---|---|
| Reliability: for every condition and key, the 95 % upper bound of PER ≤ 5 % | **18 / 18 passed.** Packet errors: 3 of 3,618 v2.0 packets (all on the 100 m channel at −9 dB) |
| Against v1.1 B3 at the same input SNR: the PER difference stays within a pre-set 3-percentage-point margin | **6 / 6 passed.** With 201 packets the margin test cannot resolve differences smaller than about 1.5 points. This is not a claim that the two are equal |
| Goodput (reported, not judged) | v2.0 about **43 bps** (2.95 s per packet), v1.1 B3 55.2 bps (2.32 s). Ratio about **0.79** (0.783–0.787 across conditions) |
| Trace check on the transmitted waveform (see below) | **6 / 6 passed** (3 keys × 2 paths; only the transmitted-waveform path is quoted below) |

**Read these together.** At the same input SNR, v2.0 packets are about 27 % longer, so each bit gets about 1.1 dB more energy (median; it varies from packet to packet). The reliability result is a same-power comparison. It does not say v2.0 is as energy-efficient per bit as v1.1 B3, and that was not tested.

**What 3 of 3,618 means.** Zero errors in 201 packets is not "error-free". The claim is the upper bound above.

### How long a short message takes
A short text line (about 40 bytes, 3 packets) takes about 8.8 s of airtime with v2.0 and about 7 s with v1.1 B3 (3 × the mean packet time).

## Trace check
Question: can the two whistle modulation types inside a v2.0 packet be told apart from the transmitted waveform?
A logistic-regression classifier was trained on three modulation-trace features of each whistle (envelope variation, instantaneous-frequency residual, frequency spikes), with packets kept apart in 5-fold cross-validation.

![Trace check](trace_check.png)

- With the three trace features the accuracy stayed within the pre-set 5-point margin of always guessing the larger class (68.0–69.4 % against 65.5–66.5 %), but it was 1.6–4.0 points above it for all three keys.
- **Other whistle-level design features (not the trace features) still separate the two types (83–89 %).** That remains.
- After the channel the trace features are buried in noise, so the after-channel result is not used as evidence.
- This check covers these features only. It is not a covertness or whistle-similarity claim. Position in the packet was not checked.

## Twelve-channel comparison
This is a supplementary exploration, not part of the confirmatory test. v2.0 was run against twelve channels and compared to the v1.x single-whistle B3 scheme, using the same channel seeds (1700–1704) and the same −18 … 6 dB input-SNR grid. This is not a strict paired comparison: the packet counts per point differ and a single key was used. A channel counts as *reached* when the packet-error rate's 95 % upper confidence bound falls to 0.1 or below somewhere in that grid; the number shown is the lowest input SNR (dB) where that happens. *undecided* = the 0.1 bound was not settled within the grid; *floor* = the error rate plateaus above 0.1.

![Twelve-channel reach](reach12.png)

| Channel | v2.0 | v1.x B3 single whistle |
|---|---|---|
| C1 single path | -15 | -15 |
| C2 weak multipath | -12 | -15 |
| C3 strong ISI | undecided | -6 |
| C4 wide delay spread | -9 | -12 |
| C5 time-varying | -12 | -12 |
| C6 Doppler (approach) | -12 | -15 |
| C6r Doppler (recede) | -12 | -15 |
| C7 East Sea model 100 m | -9 | -12 |
| C7 East Sea model 200 m | -12 | -15 |
| C7 East Sea model 300 m | -12 | -15 |
| C7 East Sea model 400 m | -12 | -15 |
| C3 + time-varying (stress) | floor | floor |
| **Channels reached** | **10 / 12** | **11 / 12** |

- v2.0 reaches ten of the twelve channels within the grid; the single-whistle B3 reaches eleven. On strong ISI (C3) v2.0 is undecided inside the grid — its error rate was still near 0.08 at +6 dB — where B3 reaches 0.1 at −6 dB. Neither scheme reaches the combined strong-ISI + time-varying stress channel.
- On the channels both reach, v2.0 usually needs about 3 dB more input SNR than the single-whistle B3 (for example the East Sea models at 200–400 m: −12 dB for v2.0 against −15 dB for B3).
- The comparison is at equal input SNR. Because a v2.0 packet is about 27 % longer, the gap in energy per information bit is larger than the input-SNR gap alone suggests.
- v2.0 trades some robustness for the integrated design. The ~3 dB gap and the lower goodput (about 0.79 of B3; see above) are consistent with that trade-off, but the specific cause was not isolated in a controlled test.
- Reach uses a 95 % confidence bound, so a *reached* SNR is conservative. The two stress channels are kept in as worst cases, not as representative conditions.

## Limits
- Simulation only. White noise; synthetic or precomputed (BELLHOP) channels. Not sea-trial performance.
- The confirmatory test covers two static channels at −9 to 0 dB. Time-varying and Doppler channels, coloured or impulsive noise and SNR below −9 dB are outside it.
- The receiver knows the shared key and the packet number.
- Some key and packet-number combinations may fail regardless of SNR. One such case was found with an earlier build outside the confirmatory test. It does not occur with the released settings, and none was seen among the confirmatory packets. The rate was not measured.
- Whistle-similarity statistics were not measured for v2.0.
