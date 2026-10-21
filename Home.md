# FTN-RRC-Turbo-Equalization — Technical Wiki

Welcome to the technical documentation for **FTN-RRC-Turbo-Equalization**, a MATLAB research/teaching simulation for faster-than-Nyquist (FTN) signaling with square-root raised-cosine (SRRC, also called RRC) pulse shaping and iterative turbo equalization.

This Wiki explains **why FTN creates intersymbol interference (ISI)**, how the simulation constructs a **finite-memory equivalent discrete-time channel**, how **BCJR equalization and convolutional decoding exchange soft information**, and how to run and interpret the supplied MATLAB code.

> **Scope:** This implementation is a simulation of an *equivalent* ISI channel derived from the SRRC pulse autocorrelation; it is **not** a complete time-domain RF/transmit-filter/matched-filter hardware model. The M-ary detector is *reduced-memory*, so its BER results should not be identified with full-complexity optimal detection.

## Where should I start?

| Goal | Page |
| --- | --- |
| Understand why signaling faster than Nyquist creates ISI | [FTN Signaling](FTN-Signaling) |
| Understand SRRC pulses, roll-off, and matched-filter autocorrelation | [RRC Pulse Shaping](RRC-Pulse-Shaping) |
| Learn what turbo equalization and BCJR mean | [Turbo Equalization](Turbo-Equalization) |
| Follow the transmitter-to-receiver processing chain in the source | [Implementation Guide](Implementation-Guide) |
| Run the simulation and adjust parameters | [Running Simulations](Running-Simulations) |
| Interpret PSD, folded spectrum, condition ratios, and BER | [Metrics and Results](Metrics-and-Results) |
| Understand practical and statistical caveats | [Assumptions and Limitations](Assumptions-and-Limitations) |
| Credit the source code and foundational research | [References and Citation](References-and-Citation) |

## Project at a glance

| Component | Default in the main script |
| --- | --- |
| Pulse | `rcosdesign(beta, spanSRRC, SPS, 'sqrt')` |
| Modulation | Gray-labeled 8-QAM (`M=8`, `modType='qam'`) |
| Nominal symbol rate | `Rs=1e6` symbols/s |
| Packing factor | `tau=0.7`, implemented as `tauEff=0.7` at `SPS=10` |
| SRRC roll-off / span | `beta=0.15`; `spanSRRC=16` nominal symbols |
| Channel code | Rate-1/2 systematic feedforward convolutional code |
| Detector | Log-domain symbol-trellis BCJR; `Lch=3`, hence `M^Lch=512` states |
| Turbo iterations | `Imax=5` |
| Nominal SNR sweep | `EbN0dB_vec=0:2:14` dB |

## Files in the code repository

- **`FTN_Mary_Turbo_RRC_main.m`** — configuration, pulse/channel analysis, equivalent-channel Monte Carlo simulation, plots, and helper functions.
- **`FTN_Mary_BCJR_Equalizer.m`** — soft-input/soft-output M-ary BCJR detector for the truncated ISI response.
- **`Siso_Conv_Decoder_r12.m`** — soft-input/soft-output BCJR decoder for the rate-1/2 convolutional code.

The three `.m` files belong in the **same MATLAB folder** (or on the MATLAB path). See [Running Simulations](Running-Simulations).

## Research use

This code is best used for **educational experiments, comparative studies, and reproducible demonstrations**. Before using numerical curves in a paper, validate the code against a consistent encoder/decoder trellis, test the receiver on a known channel, quantify the detector-memory approximation, and report the exact code commit and simulation configuration. See [Assumptions and Limitations](Assumptions-and-Limitations) and [References and Citation](References-and-Citation).
