# Seed and key rules (one page)

How every random choice in the simulator and in demo program v3.5 is derived, so that a run can be reproduced and a receiver can rebuild the transmitter's layout.

## 1. Per-packet seed (simulation and demo)
| What | Rule | Note |
|---|---|---|
| Packet seed `ps` | `ps = s × 100000 + p` | `s` = seed group, `p` = packet number 1–400 |
| Information bits | `numpy.random.default_rng(ps).integers(0, 2, 128)` | Same `(s, p)` gives the same bits for every scheme and code |
| Transmitter seed | `ps` | Padding bits and other transmitter-side random choices |
| Channel realization (tap delay/gain jitter, Doppler factor) | `default_rng(ps + 1 000 000 000)` | |
| Time-varying fading (per-tap AR(1) multipliers) | `default_rng(ps + 1 000 000 000 + 500 000 000)` | Separate stream from the tap realization |
| Noise | seed `ps + 2 000 000 000` | Noise power follows from the received signal energy and the set Eb/N0 |

Consequences:
- The same `(s, p)` gives the same bits and the same channel realization for every scheme, receiver and Eb/N0, so results can be compared packet by packet.
- The static strong-multipath channel and its time-varying version share the same taps; the time-varying one only multiplies them by the fading process.
- Results at different Eb/N0 for the same `(s, p)` use the same channel realization; they are not independent samples.

## 2. Composite-whistle layout from a shared key
One uniform number per decision:

```
u = int.from_bytes(SHA-256(f"{key}|{packet}|{unit}|{tag}")[0:8], "little") / 2**64     # 0 <= u < 1
```

`packet` is the packet seed `ps`, `unit` the unit index, `tag` the purpose. Different tags give independent numbers for the same unit. The layout is never transmitted; the receiver recomputes it from the key and the packet number.

| Scheme | Decided by the key (tag) |
|---|---|
| B1, B2 | Does unit *i* overlap the previous unit (`ov`, probability 0.5; not if the previous unit already overlaps) |
| B1 | Rising whistle first (`dir`); band shift −1/0/+1 kHz for each whistle (`sa`, `sb`); delay class (`dcls`: 5–30 ms 35 %, 30–120 ms 45 %, 120–200 ms 20 %); delay within the class (`d`, 1 ms steps) |
| B2 | Rising partner contour, one of 8 shapes (`b2v`); delay (`d`) |
| B3 | Unit role solo / lead / partner (`mix`, lead if u < 0.5); the two contours, delay and shape of each pair |
| B4 | One pair per packet: the two contours, the delay of the second whistle (in 5 ms OFDM symbols) and the shape |

**Redraw rule (B3, B4).** One random generator (seeded by key, packet and lead unit) draws candidate pairs until one meets all of:
1. the two contours cross exactly once;
2. the crossing lies inside the range allowed for that shape;
3. overlap ≥ 0.2 s (0.15 s for late joins, 0.08 s for B4);
4. slope difference at the crossing ≥ 8 kHz/s.

The receiver repeats the same draws, rejects the same candidates and reaches the same pair.

B3 composite contour pool: U, D, convex, concave, S shapes.

## 3. Demo program v3.5
| What | Rule |
|---|---|
| Each send | `run_seed` = 100000 + random(0–899999), shown on the status line as "seed …" and written to the log |
| Frame *f* (1, 2, …) | `ps = run_seed × 100000 + f`; bits, channel and noise then follow Section 1 |
| Composite layout | `packet = ps`, key `demo-v3.5` |

With the seed from the status line, the same transmission (composite layout, channel and noise) can be reproduced. A real link would need a way for transmitter and receiver to agree on the packet number (for example a shared counter); this is not implemented.
