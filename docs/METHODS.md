# Methods — how the four whistle schemes carry bits

Developer: In-seong Hwang · Offline simulator · This page describes principles, not source code.

## Common frame
- **Sampling rate:** 96 kHz.
- **Band:** 8–24 kHz.
- **Packet:** 128 information bits.
- **Frame:** a synthetic whistle preamble, then the data whistles. The preamble is used for detection and timing, Doppler search and channel estimation.
- **Contours:** in the public build every whistle contour is synthetic. B2 uses the falling sweep only; B3 and B4 alternate the two parametric power-law sweeps:
  - falling: 21 → 10 kHz over 0.50 s
  - rising: 10 → 18 kHz over 0.97 s
- **Input SNR:** the in-band (8–24 kHz) signal-to-noise power ratio measured after the channel, before the receiver.

## B1 — contour-shape coding (11.2 bps)
- **Idea:** each whistle is one of 16 synthetic contour shapes, so one whistle carries 4 bits.
- **Receiver:** compares the received whistle against the 16 candidate shapes and picks the best match.
- **Trade-off:** on the input-SNR axis it is very robust, because each decision looks at a whole 0.3 s whistle. It is slow for the same reason, and per bit of energy (Eb/N0) it is less efficient than B3.
- **Published principle:** selecting among whistle-contour classes (Ahn et al., *Sensors* 20(21):6166, 2020); analytic whistle-contour models (ElMoslimany et al., *Wirel. Commun. Mob. Comput.* 16(15):2194, 2016).

## B2 — time-delay coding (6.3 bps)
- **Idea:** one whistle shape is shifted inside a time slot. The shift (16 positions, 5 ms apart, Gray-coded) carries 4 bits.
- **Receiver:** finds the whistle position relative to the preamble timing.
- **Trade-off:** timing errors become bit errors directly, so multipath and Doppler hurt it.
- **Published principle:** time-shift whistle communication (Lee et al., *J. Acoust. Soc. Korea* 38(5):580, 2019); time–frequency shift modulation (Ahn et al., *Sensors* 21(6):2184, 2021).

## B3 — whistle-carrier DPSK (55.2 bps)
- **Idea:** a single carrier whose instantaneous frequency follows the whistle contour, with differential BPSK on top.
  - 200 baud, root-raised-cosine pulses (roll-off 0.5).
  - Rate-1/2 convolutional code (K = 7, generators 171/133 octal) with a soft Viterbi decoder.
- **Receiver (dual-branch, demo default):** decodes the packet twice, with and without a channel equalizer, and keeps the branch whose re-encoded decision correlates best with the received soft values (normalised correlation).
- **Trade-off:** good energy efficiency and robust on most channels. Strong multipath combined with a time-varying channel is still unsolved.
- **Published principle:** whistle-contour carrier with differential PSK (An et al., *J. Acoust. Soc. Am.* 159(6):5427–5444, 2026, and references therein).

## B4 — whistle-band OFDM (170.7 bps)
- **Idea:** short OFDM symbols (250 Hz subcarrier spacing, 1 ms cyclic prefix, 5 ms per symbol).
  - In each symbol only the 3 subcarriers nearest the contour are switched on, so the spectrogram follows the whistle.
  - Bits are differential BPSK across those subcarriers, 2 bits per OFDM symbol.
- **Receiver:** FFT per symbol, then a differential decision between neighbouring active subcarriers.
- **Trade-off:** fastest of the four, but it reaches an error floor on most multipath and Doppler channels with estimated channel and timing.
- **Published principle:** OFDM mimicking dolphin whistles (Lee et al., *J. Acoust. Soc. Korea* 40(3):219, 2021).

## Channels used in the comparison
| ID | Channel |
|---|---|
| C1 | single path |
| C2 / C3 / C4 | weak multipath / strong ISI / wide delay spread (synthetic tap models) |
| C5 | time-varying taps |
| C6 / C6r | Doppler, approaching / receding |
| C7 | East Sea model: four static BELLHOP impulse responses (1 km range; source and receiver at the same depth: 100, 200, 300, 400 m) of a modelled environment with assumed parameters, not measured data. Arrival amplitudes and phases are computed at a single frequency and applied across the whole band; frequency-dependent absorption and the frequency dependence of surface and bottom reflection are not modelled (bottom loss is computed at the single frequency only). |
| C3+TV | demo stress channel: strong ISI and time variation together |

Noise is white Gaussian, scaled to the requested input SNR.

## What this is not
- **Not sea-trial performance.** All results come from simulation.
- **Not a pure modulation comparison.** Each scheme runs with its demo coding and receiver.
- **Not a covertness claim.** The whistle-similarity numbers are offline statistics, and their criteria are provisional.
