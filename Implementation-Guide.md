# Implementation Guide: Follow the MATLAB Signal Path

This page maps theory to functions and variable names in the three `.m` files. It describes what the supplied scripts **actually implement**, not an end-to-end SDR modem.

## 1. Source tree

```text
FTN-RRC-Turbo-Equalization/
├── FTN_Mary_Turbo_RRC_main.m   # main entry point and support functions
├── FTN_Mary_BCJR_Equalizer.m  # M-ary SISO ISI equalizer
└── Siso_Conv_Decoder_r12.m    # SISO convolutional decoder
```

Additional files such as `README.md`, `CITATION.cff`, and `LICENSE` document distribution and citation but are not required to execute the signal-processing code.

## 2. Processing stages

```mermaid
flowchart TD
    RRC[SRRC filter: rcosdesign] --> AC[FTN-spaced pulse autocorrelation g[k]]
    AC --> SF[Minimum-phase spectral factor h_full]
    SF --> DET[Truncate to h_det: Lch+1 taps]
    MSG[Random information bits] --> ENC[Rate-1/2 systematic convolutional encoder]
    ENC --> INT[Random bit interleaver]
    INT --> MAP[Gray-labeled M-QAM or M-PSK mapper]
    MAP --> CH[Filter through h_full + complex AWGN]
    SF --> CH
    CH --> EQ[M-ary log-domain BCJR equalizer: h_det]
    DET --> EQ
    EQ --> DEINT[Deinterleave equalizer extrinsic LLRs]
    DEINT --> DEC[Rate-1/2 convolutional BCJR decoder]
    DEC --> BER[Hard decisions and per-iteration BER]
    DEC --> FB[Reinterleave both coded-bit extrinsic streams]
    FB --> EQ
```

## 3. Pulse and ISI analysis (main script)

- `h_tx` is a finite, energy-normalized SRRC transmit pulse.
- `sampled_autocorr(h_tx,L_FTN,Kmax)` forms nonnegative FTN-spaced matched-filter correlation taps `gpos`.
- `evaluate_pulse_metrics(...)` estimates 99% bandwidth, approximate spectral efficiency, out-of-cell alias energy, folded spectrum, ripple, and conditioning statistics.
- `minphase_factor_from_gpos(...)` calculates a cepstral minimum-phase factor from the correlation spectrum, so that its magnitude-squared frequency response approximately corresponds to the sampled autocorrelation spectrum.
- `truncate_factor_energy(...)` retains a finite prefix `h_full`; `h_det` keeps only its first `Lch+1` taps. The omitted tap energy is estimated by `residualEnergy`.

**Important:** `h_full` is the channel actually used to generate the noisy synthetic observations. `h_det` is the *shorter model used by the detector*. The script does **not** directly convolve information symbols with the oversampled RRC filter and sample a matched filter in the BER loop.

## 4. Encoder, interleaver, and constellation

The simulated encoder uses two zero initial memory bits and emits pairs `[u[n], v[n]]`, where

```matlab
uPad = [0;0;u];
v = mod(uPad(3:end) + uPad(2:end-1) + uPad(1:end-2), 2);
```

The coded bits are randomly interleaved (`piBits`), grouped in `k=log2(M)` bits per symbol, and mapped using a lookup table built from `qammod` or `pskmod` with Gray symbol indices (`de2bi(...,'left-msb')`). This repo uses an **uncoded-bit interleaver after convolutional encoding**, not symbol interleaving before coding.

## 5. Channel observation and noise

For each frame, the script generates a random prefix of constellation symbols (`preSym`) to warm up the causal filter. Then it filters `[preSym; symTx]` through `h_full`, retains the block corresponding to `symTx`, and adds i.i.d. complex Gaussian noise with variance

$$N_0=\frac{E_s}{R_c\log_2 M}\,10^{-E_b/N_0\,(\mathrm{dB})/10}.$$

The detector uses the **approximate** effective variance

$$N_{0,\mathrm{eff}}=N_0+E_s\sum_{\ell\,\in\,\mathrm{omitted}} |h_{\mathrm{full}}[\ell]|^2.$$

Omitted ISI is signal-dependent and not generally Gaussian; treating its energy as additional noise is a reduced-complexity approximation.

## 6. SISO interfaces

### FTN_Mary_BCJR_Equalizer

```matlab
L_e_bits_int = FTN_Mary_BCJR_Equalizer( ...
    y, h_det, noiseVarEff, mapping, L_a_int, iter);
```

`y` is `Ns×1`, `h_det` is `(Lch+1)×1`, `mapping` stores bit labels and constellation, `L_a_int` is `Ns×k`. Output `L_e_bits_int` is `Ns×k` in **interleaved bit order**, using `log(P0/P1)` and containing **extrinsic** equalizer information.

The initial detector state is treated as equiprobable/unknown, motivated by the random channel warm-up sequence. The terminal state is also not forced.

### Siso_Conv_Decoder_r12

```matlab
[L_sys_ext, L_par_ext, L_sys_post] = ...
    Siso_Conv_Decoder_r12( ...
       L_eq_sys, L_eq_par, zeros(Kinfo,1), trellis, iter);
```

All LLR inputs are `Kinfo×1` column vectors, separated by systematic and parity position in **deinterleaved** order. The decoder assumes an **initial zero code state** and **unknown terminal code state** (the main code does not append termination bits). The parity and systematic extrinsic LLRs are returned to the equalizer.

## 7. Turbo feedback and BER

The main script repeats equalizer → deinterleaver → convolutional SISO decoder → interleaver up to `Imax` times. After each iteration, it hard-decides `L_dec_post<0` and increments bit-error counters. The number of bits used at a given SNR is shared across all iteration curves; the **stop condition** monitors the **final-iteration** error count.

## 8. Before modifying the implementation

- Keep the **sign of LLRs** consistent across all modules.
- Preserve the **bit positions and interleaver permutations** carefully.
- Check that `2*Kinfo` is divisible by `log2(M)`.
- If `Lch` increases, expect **exponential** BCJR complexity $M^{L_{\mathrm{ch}}}$.
- If `SPS` or `tau` changes, check `tauEff`; note the integer-FTN-sample constraint.
- If changing the encoder, change and **unit-test the decoder trellis** at the same time.

**Next:** [Running Simulations](Running-Simulations) · [Assumptions and Limitations](Assumptions-and-Limitations)
