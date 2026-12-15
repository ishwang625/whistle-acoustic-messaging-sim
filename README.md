# Whistle-Shaped Underwater Acoustic Text Messaging — Offline Simulator (Demo)


A Windows demo program that sends short text messages over **dolphin-whistle-shaped acoustic signals**
through simulated underwater channels. v1.0–v1.1 compare four schemes built from published principles; **v2.0** adds an integrated design by the developer, built from those schemes, and makes it the default.

Developer: **In-seong Hwang**

**⬇ Download the demo program (Windows):** [WhistleSimulator-v2.0.exe](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/download/v2.0/WhistleSimulator-v2.0.exe) · [Release notes v2.0](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v2.0) · earlier versions: [v1.1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1.1), [v1.0](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.0)

**📄 Project report (PDF, 6 pages):** [WhistleSimulator-Report.pdf](WhistleSimulator-Report.pdf) — v1.0–v1.1.1 (the v2.0 results are on [v2/](v2/README.md)).

Version names: the demo program now carries the same number as the release. Earlier demo builds were numbered separately (v3.4 = release v1.0, v3.5 = v1.1, v3.5.1 = v1.1.1). The random-gap work prepared as v1.2 was not released on its own; it is part of v2.0.

| Part | What | Where |
|---|---|---|
| **Single whistle (v1.0)** | Demo program v3.4 and the B1–B4 comparison | this page, [docs/](docs/METHODS.md), [results/](results/reach.md), [Releases v1.0](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.0) |
| **Composite whistle (v1.1, v1.1.1)** | Overlapped whistles for B1–B4; option in demo program v3.5 (v3.5.1: display fixes) | [composite/](composite/README.md), [Releases v1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1), [v1.1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1.1) |
| **Random whistle gaps (in v2.0)** | B1 and B2 only: gaps between whistles drawn from a shared key and the packet number; option in the demo program, on by default | [results/random_gap/](results/random_gap/README.md) |
| **v2.0 integrated design** | Integrated design by the developer: fewer fixed signal features per packet; default scheme of demo program v2.0; pre-registered confirmatory test | [v2/](v2/README.md), [Releases v2.0](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v2.0) |

![Demo v2.0: the v2.0 scheme over the East Sea model channel (200 m) at −6 dB input SNR](media/demo_v20_eastsea200.gif)

*Demo v2.0 (Korean UI): the v2.0 scheme sends a Korean sentence over the East Sea model channel (200 m, two paths) at −6 dB input SNR. Bands, lengths and contour shapes differ from whistle to whistle. The status line reads "원문 일치" (sentence recovered) and the goodput for this sentence. A single run, not a statistic. The random-gap demo for B1 is in [results/random_gap/](results/random_gap/README.md), the composite-whistle demo on the [composite/](composite/README.md) page.*

## v2.0 in short
- **What:** whistles in a packet now differ in modulation type, band, length and contour shape; some overlap; gaps vary. Both ends share a key. The contour shapes are synthetic.
- **Confirmatory test** (pre-registered, second attempt; East Sea model 200 m and 100 m, static; −9 to 0 dB; 3 keys × 201 packets): for every condition and key the 95 % upper bound of PER was ≤ 5 %. Against the v1.1 B3 single whistle on the same packets, the PER difference stayed within a pre-set 3-point margin at the same input SNR.
- **Cost:** about 0.79 × the goodput of v1.1 B3 (about 43 vs 55 bps); packets are about 27 % longer.
- **Trace check:** on the transmitted waveform, three modulation-trace features stayed within a pre-set 5-point margin of always guessing the larger class (1.6–4.0 points above it). Other whistle-level design features still separate the two modulation types (83–89 %).
- **Not covered:** time-varying and Doppler channels in the confirmatory test; whistle-similarity statistics. Details and limits: [v2/](v2/README.md).

## What it does
- Type a sentence (Korean or English). Pick a channel, an input SNR, and a scheme. Press send.
- You see the channel impulse response, the spectrograms of the transmitted and received signals, and whether the sentence was recovered.
- Everything is an **offline simulation**. Nothing is transmitted into the sea.

## Four schemes of v1.0–v1.1 (implemented from published principles)
| | Scheme | Where the bits go | Net rate |
|---|---|---|---|
| B1 | Contour-shape coding | which of 16 synthetic contours is sent (4 bits/whistle) | 11.2 bps |
| B2 | Time-delay coding | the start position of a whistle inside a slot | 6.3 bps |
| B3 | Whistle-carrier DPSK | phase differences along a whistle-shaped carrier (rate-1/2 convolutional code, dual-branch receiver) | 55.2 bps |
| B4 | Whistle-band OFDM | differential phase across subcarriers that follow the contour | 170.7 bps |

All whistle contours in the public build are **synthetic** (parametric power-law sweeps). No recordings are included.

## Key result (white noise, 12 simulated channels, input SNR −30 … 18 dB)
![BER vs input SNR](results/ber_vs_snr.png)

| | Channels where PER ≤ 0.1 was reached (of 12) | Input SNR at reach, single-path channel (dB) |
|---|---|---|
| B1 | 11 | −12 |
| B2 | 6 | +3 |
| B3 | 11 | −15 |
| B4 | 4 | −3 |

"Reached" = the 95 % Clopper–Pearson upper bound of PER is ≤ 0.1 at that grid point (3 dB grid).

- On the input-SNR axis, **B1** and **B3** reach the target on 11 of 12 channels. Per bit of energy (Eb/N0), B3 is the most efficient.
- **B1** is slow (11.2 bps). Its robustness advantage holds on the input-SNR axis only.
- **B4** is fast, but it hits an error floor on most multipath or Doppler channels.
- Strong multipath combined with a time-varying channel: further development is in progress.

**Random whistle gaps (B1 and B2 only; prepared as v1.2, released in v2.0).** Rerun of the same experiment with random gaps (same design mean gap, 50 ms). Kept = reach SNR within 3 dB (one grid step) of v1.0. Shift counts = number of reached channels whose reach SNR moved up / did not move / moved down.
- B1: of 12 channels, kept 11, better 0, worse 0, neither reached 0, borderline 1 (listed separately); shift counts: up 0, unchanged 10, down 1 (C6 Doppler approach: 3 dB lower SNR needed).
- B2: of 12 channels, kept 6, better 0, worse 0, neither reached 6; shift counts: up 0, unchanged 6, down 0.
- Net rate: B1 11.20 bps, B2 6.33 bps. Not a paired comparison; details and limits: [results/random_gap/](results/random_gap/README.md).

Full tables: [results/reach.md](results/reach.md) · all 816 conditions: [results/all_conditions.csv](results/all_conditions.csv) · report: [WhistleSimulator-Results.pdf](WhistleSimulator-Results.pdf) · methods: [docs/METHODS.md](docs/METHODS.md)

Input SNR is the in-band (8–24 kHz) signal-to-noise power ratio after the channel. On this axis, slow schemes get more energy per bit, so read the rate column together with robustness.

## Whistle similarity (offline statistics — criteria not final)
> The similarity criteria below are **provisional**. The reference set, metrics and aggregation may change.

| | Contour corr. ↑ | Contour DTW (kHz) ↓ | Spectrogram corr. ↑ | Classifier AUC (0.5 = indistinguishable) |
|---|---|---|---|---|
| B1 | 0.843 | 0.572 | 0.227 | 0.997 |
| B2 | 0.997 | 0.113 | 0.267 | 0.995 |
| B3 | 0.997 | 0.124 | 0.265 | 0.981 |
| B4 | 0.996 | 0.131 | 0.302 | 0.996 |

How these were computed:
- **Signals:** transmitted waveforms (no channel), 5 packets, analysed whistle unit by whistle unit (units: B1 165, B2 165, B3 15, B4 10).
- **Reference:** 61 recorded whistles of four delphinid species (common, bottlenose, false killer whale, Pacific white-sided), curated from public archives (Watkins Marine Mammal Sound Database / DOSITS). Per-file provenance has not been fully verified. The reference set is not redistributed. Four further files (96 kHz) of unknown origin are excluded; adding them back (65 references) leaves the three contour/spectrogram metrics unchanged to three decimals and changes AUC by at most 0.006.
- **Contour correlation:** Pearson correlation of time-normalised contours (100 points).
- **Contour DTW:** DTW distance on a 5 ms grid, divided by the path length.
- **Spectrogram correlation:** 2-D correlation of the 8–24 kHz log spectrograms.
- **Aggregation:** for each unit, the best-matching reference is kept. The table shows the median over units.
- **Classifier AUC:** logistic regression on 23 contour features, stratified 5-fold, averaged over 3 seeds. It uses 40 whistle units per scheme (taken from as many packets as needed), not the 5-packet unit counts above.

Reading: B2–B4 contours correlate highly with recorded whistles, but smooth synthetic sweeps saturate this metric, so a higher value does not mean "more whistle-like" in a stronger sense. A simple classifier still separates all four schemes from real whistles (AUC ≈ 1). This is not evidence of covertness.

## Composite whistle (B1–B4, option in the v3.5 program)
Some whistle units sound alone and some sound in overlapped pairs. Each pair is one falling and one rising whistle that **cross**, with different lengths and bands. The overlap form (where and when they cross) changes from pair to pair, chosen from a shared key and the packet number.

On white noise and the Eb/N0 axis (60 packets per point), the composite reached PER ≤ 0.1 here:
- B3 on all four channels tested (8–20 dB);
- B1, B2 and B4 on the single-path channel (22, 36 and 16 dB).

That is within one 2 dB grid step of an earlier symmetric-crossing design on the same packets. Rate relative to the single whistle: B1 ×1.35, B2 ×1.49, B3 ×1.10, B4 ×1.20. B1 composite did not reach on the Doppler, time-varying or strong-ISI channels. The peak-to-average power ratio rises by 3.1–4.8 dB, so at equal peak power every composite costs more. Details and limits: [composite/](composite/README.md).

Mimicking several overlapping dolphin whistles is not new (Kim et al., *Electronics* 12(19):3999, 2023). What this project adds is described under [Prior work](composite/README.md#prior-work).

## Limits
- This is a simulator, not sea-trial performance. It uses white noise and synthetic or precomputed (BELLHOP) channels.
- The East Sea channels (C7) come from a modelled environment with assumed parameters, not measured data. Their BELLHOP arrivals are computed at one frequency and applied across 8–24 kHz. Frequency-dependent absorption (Thorp formula: about 0.8 dB/km at 8 kHz vs 5.7 dB/km at 24 kHz) and the frequency dependence of surface and bottom reflection are not modelled (bottom reflection loss enters only at the single computation frequency). A band-wise (frequency-dependent) BELLHOP channel is future work.
- v2.0 was confirmed on two static channels only; see [v2/](v2/README.md#limits).
- Each scheme runs with its own demo configuration (coding and receiver). This is a link-level comparison, not a pure modulation comparison.
- Statistical similarity to whistles is an offline metric. It is **not** a claim of covertness.

## Run
Download [`WhistleSimulator-v2.0.exe`](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/download/v2.0/WhistleSimulator-v2.0.exe) (Windows) from [Releases v2.0](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v2.0) → run → type a sentence → choose channel, SNR, scheme → Send.

The default scheme is "v2.0 · 휘슬별 혼합" (v2.0 integrated design). It runs with its own settings, so the composite, clipping and receiver options are greyed out for it. B1–B4 remain selectable for comparison.

"Random whistle gaps (B1·B2)" is ticked by default. It applies to B1 and B2 with the single whistle; with the composite option or for B3/B4 it is greyed out. Untick it to send with the fixed v1.0 gaps.

The program takes the in-band input SNR. Since v3.5.1 it also shows the equivalent Eb/N0 for the chosen scheme (input SNR + 10·log10(16 kHz / bit rate); for B3, +24.6 dB), because the composite reach figures (on this page and in [composite/](composite/README.md)) are on the Eb/N0 axis. The single-whistle comparison table above uses input SNR, the same axis as the program. The shown Eb/N0 uses the scheme's bit rate (45.4 bps for the B3 receiver tr_mid). For the composite option it is approximate, within about ±0.7 dB, because layouts vary per packet. The B3 peak clipper and the adaptive mode are marked as not evaluated for the current design.

The executable is not code-signed, so Windows SmartScreen may warn on first launch ("More info" → "Run anyway").
Check the SHA-256 listed on the Releases page before running.

## License
Documents and figures: CC BY-NC 4.0. Demo program: personal, educational and evaluation use only; no redistribution. See [LICENSE.md](LICENSE.md).


## Contact
Questions or feedback: open a [Discussion](https://github.com/ishwang625/whistle-acoustic-messaging-sim/discussions), or email insung539 [at] gmail [dot] com
