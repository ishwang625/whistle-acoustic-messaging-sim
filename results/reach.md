# Input SNR (dB) at which PER ≤ 0.1 is reached (95 % Clopper–Pearson upper bound, 3 dB grid)

'floor' = not reached even at 18 dB (lower CI bound > 0.1). 'undecided' = the point estimate of PER is ≤ 0.1 at some grid point, but the 95 % upper bound never is.

| Channel | B1 contour shape | B2 time delay | B3 whistle-carrier DPSK | B4 whistle-band OFDM |
|---|---|---|---|---|
| C1 single path | -12 | 3 | -15 | -3 |
| C2 weak multipath | -12 | floor | -15 | floor |
| C3 strong ISI | -9 | floor | -6 | floor |
| C4 wide delay spread | -9 | 6 | -12 | floor |
| C5 time-varying | -9 | floor | -12 | floor |
| C6 Doppler (approach) | -9 | floor | -15 | floor |
| C6r Doppler (recede) | -12 | floor | -15 | floor |
| C7 East Sea model 100 m | -9 | 6 | -12 | floor |
| C7 East Sea model 200 m | -9 | 6 | -15 | 3 |
| C7 East Sea model 300 m | -9 | 6 | -15 | -3 |
| C7 East Sea model 400 m | -9 | 6 | -15 | -3 |
| C3+TV (stress) | undecided | floor | floor | floor |
| **Channels reached** | **11 / 12** | **6 / 12** | **11 / 12** | **4 / 12** |

| | Net rate (bps) | Eb/N0 − input SNR (dB) | Eb/N0 at C1 reach (dB) |
|---|---|---|---|
| B1 contour shape | 11.2 | 31.5 | 19.5 |
| B2 time delay | 6.3 | 34.0 | 37.0 |
| B3 whistle-carrier DPSK | 55.2 | 24.6 | 9.6 |
| B4 whistle-band OFDM | 170.7 | 19.7 | 16.7 |
