# Whistle-Shaped Underwater Acoustic Text Messaging — Offline Simulator (Demo)


A Windows demo program that sends short text messages over **dolphin-whistle-shaped acoustic signals**
through simulated underwater channels and compares four biomimetic modulation schemes.

Developer: **In-seong Hwang**

**📄 Project report (PDF, 6 pages):** [WhistleSimulator-Report.pdf](WhistleSimulator-Report.pdf) — overview, design, results and demo in one document.

**⬇ Download the demo program (Windows):** [WhistleSimulator-v3.5.1.exe](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/download/v1.1.1/WhistleSimulator-v3.5.1.exe) · [Release notes v1.1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1.1) · previous single-whistle-only version: [v1.0 (v3.4)](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.0)

| Part | What | Where |
|---|---|---|
| **Single whistle (v1.0)** | Demo program v3.4 and the B1–B4 comparison | this page, [docs/](docs/METHODS.md), [results/](results/reach.md), [Releases v1.0](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.0) |
| **Composite whistle (v1.1, v1.1.1)** | Overlapped whistles for B1–B4; option in demo program v3.5 (v3.5.1: display fixes) | [composite/](composite/README.md), [Releases v1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1), [v1.1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1.1) |

![Demo: B3 over a strong-multipath channel at 0 dB input SNR](media/demo_b3_multipath.gif)

*Demo (Korean UI): B3 sends a Korean sentence over a strong-multipath channel at 0 dB input SNR. The status line reads "원문 일치" (sentence recovered) and "유효 44.8 bps" (goodput: recovered text bits ÷ total airtime for this sentence, including headers and padding). The 55.2 bps in the table below is the net rate of one 128-bit packet.*

![Demo v3.5: B3 with the composite-whistle option over a strong-multipath channel at 6 dB input SNR](media/demo_b3_composite.gif)

*Demo v3.5 (Korean UI), composite-whistle option: B3 mixes lone whistles with crossing descending–ascending whistle pairs over the same strong-multipath channel at 6 dB input SNR. The status line reads "원문 일치 · 복합 · b3_dual" (sentence recovered, composite, dual-branch receiver) and "유효 49.4 bps" (goodput). See [composite/](composite/README.md).*

## What it does
- Type a sentence (Korean or English). Pick a channel, an input SNR, and a scheme. Press send.
- You see the channel impulse response, the spectrograms of the transmitted and received signals, and whether the sentence was recovered.
- Everything is an **offline simulation**. Nothing is transmitted into the sea.

## Four schemes (implemented from published principles)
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
- No scheme handles the combined strong-multipath + time-varying stress channel. That is the next topic.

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
- Each scheme runs with its own demo configuration (coding and receiver). This is a link-level comparison, not a pure modulation comparison.
- Statistical similarity to whistles is an offline metric. It is **not** a claim of covertness.

## Run
Download [`WhistleSimulator-v3.5.1.exe`](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/download/v1.1.1/WhistleSimulator-v3.5.1.exe) (Windows) from [Releases v1.1.1](https://github.com/ishwang625/whistle-acoustic-messaging-sim/releases/tag/v1.1.1) → run → type a sentence → choose channel, SNR, scheme (optionally tick "composite whistle") → Send.

The program takes the in-band input SNR. Since v3.5.1 it also shows the equivalent Eb/N0 for the chosen scheme (input SNR + 10·log10(16 kHz / bit rate); for B3, +24.6 dB), because the composite reach figures (on this page and in [composite/](composite/README.md)) are on the Eb/N0 axis. The single-whistle comparison table above uses input SNR, the same axis as the program. The shown Eb/N0 uses the scheme's bit rate (45.4 bps for the B3 receiver tr_mid). For the composite option it is approximate, within about ±0.7 dB, because layouts vary per packet. The B3 peak clipper and the adaptive mode are marked as not evaluated for the current design.

The executable is not code-signed, so Windows SmartScreen may warn on first launch ("More info" → "Run anyway").
Check the SHA-256 listed on the Releases page before running.

## License
Documents and figures: CC BY-NC 4.0. Demo program: personal, educational and evaluation use only; no redistribution. See [LICENSE.md](LICENSE.md).


## Contact
Questions or feedback: open a [Discussion](https://github.com/ishwang625/whistle-acoustic-messaging-sim/discussions), or email insung539 [at] gmail [dot] com
