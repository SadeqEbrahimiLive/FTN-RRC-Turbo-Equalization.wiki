# Running Simulations: Quick Tutorial

## 1. Requirements

- **MATLAB** with the **Communications Toolbox** (used for `rcosdesign`, `poly2trellis`, `qammod`/`pskmod`, and `de2bi`).
- The three project `.m` source files in the same MATLAB working folder or on the path.
- Sufficient memory and computation time: with default 8-QAM and `Lch=3`, the equalizer has **512 states**, and runs per symbol for each frame/SNR/iteration.

The project has **not** been verified in Octave, nor is a particular MATLAB release formally certified by this Wiki.

## 2. Run the default experiment

Download/clone the **main code repository** (not the separate Wiki repository), set MATLAB's Current Folder to the folder containing the three `.m` files, and run:

```matlab
FTN_Mary_Turbo_RRC_main
```

The script clears the workspace, prints pulse/ISI/spectral-factor diagnostics, plots a normalized PSD and folded spectrum, runs the BER Monte Carlo sweep, and plots **final-iteration BER versus $E_b/N_0$**.

## 3. Start with a small smoke test

The stock defaults can be slow, especially at higher SNR. To check that installation and function calls work, temporarily change the main script's configuration to:

```matlab
EbN0dB_vec       = 0:4:8;
Imax             = 2;
infoBitsPerFrame = 300;   % 2*300 is divisible by log2(8) = 3
minErrsFinal     = 10;
maxInfoBits      = 600;
```

These settings are **for basic operation checks only**. They do not produce statistically robust publishable BER curves. Restore the intended experiment settings afterward and report those settings in any publication.

## 4. Default experiment settings

| MATLAB variable | Default | Meaning |
| --- | ---: | --- |
| `modType` | `'qam'` | Modulation family (`'qam'` or `'psk'`) |
| `M` | `8` | Constellation size, must be a power of 2 |
| `Rc` | `1/2` | Rate of the hard-coded systematic encoder |
| `Rs` | `1e6` | Nominal symbol rate, symbols/second |
| `SPS` | `10` | Samples per **nominal** symbol in pulse design |
| `tau` | `0.7` | Requested FTN packing factor |
| `beta` | `0.15` | RRC excess-bandwidth roll-off |
| `spanSRRC` | `16` | Finite pulse duration in nominal symbols |
| `Lch` | `3` | Number of previous symbols in BCJR state |
| `Imax` | `5` | Number of equalizer/decoder iterations |
| `EbN0dB_vec` | `0:2:14` | SNR sweep (dB) |
| `infoBitsPerFrame` | `3000` | Information bits per frame |
| `minErrsFinal` | `200` | Stop when final-iteration errors reach this count |
| `maxInfoBits` | `1e6` | Maximum information bits per SNR |
| `feedbackDamping` | `1.0` | Multiplier on decoder-to-equalizer feedback |

`tauEff = round(tau*SPS)/SPS`; report **realized** spacing in experiments. `k=log2(M)` and `Rc` must match the implemented encoder/decoder; the current code is not a generic rate-control framework.

## 5. A practical parameter change

Try changing `tau` **one value at a time** (e.g., `0.8` or `0.9` with `SPS=10`) while holding modulation, roll-off, decoding iterations, and simulation budget fixed. Then compare the changed ISI diagnostic, detector energy capture, folded-spectrum conditioning, and BER. This is an *experiment to run*, not a claim that a particular curve will improve.

For a faster test with fewer states, use `M=4` with `modType='psk'` and adjust `infoBitsPerFrame` to keep `2*Kinfo` divisible by `log2(M)`. Changing the modulation changes both coded-bit labeling and BCJR complexity, so it is **not** a controlled FTN-only comparison.

## 6. Recording and reproducing a result

The script reseeds MATLAB's Mersenne Twister at each SNR with `rng(10000+iSNR,'twister')`, so a fixed configuration should generate repeatable pseudorandom realizations in a given MATLAB environment. For paper-quality records, save the source commit hash, MATLAB version, toolbox version, complete parameter block, BER error counts (`NerrBER`), tested bit counts (`NbitsBER`), and the resulting plots.

Because the source uses `clear; clc; close all;`, it does **not** automatically export data files or figures. To persist results, add explicit `save(...)` and `exportgraphics(...)` commands after the simulation as needed.

## 7. Troubleshooting

| Symptom | Check |
| --- | --- |
| `Undefined function 'FTN_Mary_BCJR_Equalizer'` | Put all `.m` files in the current directory or MATLAB path |
| `Undefined function 'rcosdesign'` | Install/enable MATLAB Communications Toolbox |
| `2*infoBitsPerFrame must be divisible by log2(M)` | Use a compatible number of frame information bits |
| Unexpected BER or SNR behavior | Verify coding/trellis consistency, LLR sign convention, detector truncation, and energy/noise definition |
| Simulation very slow | Reduce `M`, `Lch`, `Imax`, SNR points, or Monte Carlo budget for testing |
| Zero bit errors at a point | Do not interpret as BER=0; see [Metrics and Results](Metrics-and-Results) |

**Next:** [Metrics and Results](Metrics-and-Results) · [Assumptions and Limitations](Assumptions-and-Limitations)
