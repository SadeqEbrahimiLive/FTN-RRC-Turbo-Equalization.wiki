# Metrics and Results: How to Read the Output

This page explains metrics calculated by the **source code**. No BER values or plot shapes are claimed here without actually running the simulation.

## 1. Transmit-pulse power spectrum and 99% occupied bandwidth

The script computes $P(f)\propto |H_{\mathrm{RRC}}(f)|^2$ using `freqz(h_tx,1,NfftMetrics,'whole')`, recenters the discrete frequency grid, and normalizes the integrated numerical PSD to one. `BW99` is the width between cumulative spectral-power quantiles at **0.5%** and **99.5%**. It is a full, two-sided occupied bandwidth metric for the sampled finite-duration pulse.

The display overlays two independently normalized curves: (a) the pulse power spectrum and (b) the FTN folded power spectrum. Their frequency domains differ. Do not interpret the overlay as a direct point-by-point physical equality.

## 2. Spectral efficiency

The code defines

$$\mathrm{SE}_{\mathrm{gross}}=\frac{kR_s}{\tau_{\mathrm{eff}}B_{99}},\qquad
\mathrm{SE}_{\mathrm{net}}=\frac{R_ckR_s}{\tau_{\mathrm{eff}}B_{99}}.$$

Units: **bit/s/Hz**. `BW99` is the *numerical* occupied width, and $R_c$ is the nominal code rate. These are useful bookkeeping metrics, **not capacity**, not achievable information rate, and not throughput measured under a protocol.

The script also prints “Nyq” comparison values obtained by dividing the *nominal* $\tau=1$ gross/net bit rates by the **same** FTN pulse bandwidth. It does **not** simulate a separately coded Nyquist baseline BER curve.

## 3. FTN folded-spectrum quantities

For the chosen integer shift `L_FTN`, the script uses an alias period $f_{\mathrm{alias}}=f_s/L_{\mathrm{FTN}}$. It sums `L_FTN` periodically wrapped/interpolated PSD copies over a centered FTN cell and normalizes them by the alias count.

Let $S_{\mathrm{fold}}(f)$ denote that calculated curve. The code reports:

- `Arel = min(Sfold)/mean(Sfold)`.
- `Brel = max(Sfold)/mean(Sfold)`.
- `kappa_spec = max(Sfold)/min(Sfold)` if the minimum is positive; otherwise infinity.
- `DynRange_dB = 10*log10(kappa_spec)`.
- `RipplePA_dB = 10*log10(max(Sfold)/mean(Sfold))`.
- `OCAER_dB = 10*log10(Eout/Ein)` for spectral energy outside versus inside the FTN Nyquist cell, based on the sampled spectrum.

These are **engineering diagnostics for spectral spread and conditioning**, not formal error probability or capacity estimates. A large condition ratio can indicate a troublesome spectral near-null for inversion/equalization.

## 4. The Forney factor and detector truncation

`minphase_factor_from_gpos` builds the sampled correlation spectrum

$$S(\omega)=g[0]+2\operatorname{Re}\left\{\sum_{k=1}^{K}g[k]e^{-j\omega k}\right\}.$$

It floors small/negative values numerically, computes a minimum-phase spectral factor by a real-cepstrum procedure, and obtains `h_full` by truncating the resulting sequence. `h_det` keeps only `Lch+1` taps for the detector. Reported capture and residual-tail fractions quantify how much of the **retained factor energy** is modeled by the reduced-memory detector.

The printed difference between a folded-spectrum condition ratio and the factor spectrum ratio is a **consistency diagnostic**; the two numerical constructions may differ due to interpolation, finite FFT resolution, and numerical regularization.

## 5. BER versus $E_b/N_0$

For each tested SNR and turbo iteration $i$,

$$\widehat{\mathrm{BER}}_i=\frac{N_{\mathrm{bit\ errors},i}}{N_{\mathrm{tested\ info\ bits}}}.$$

The plot displays the **last iteration only**, at each SNR. `BER_turbo` retains all iterations in memory while the script runs. Simulation at an SNR ends when either the final-iteration error count reaches `minErrsFinal` or tested information bits reach `maxInfoBits`.

**Zero-error samples:** A measurement of zero observed errors is not proof that true BER is zero. The plot substitutes the approximate **95% upper confidence bound** $3/N$ (“rule of three”) and marks those points with downward triangles.

## 6. Comparing runs fairly

For FTN packing comparisons, keep $M$, $R_c$, $R_s$, $\beta$, pulse length, decoder settings, statistical stopping targets, and the definition of $E_b/N_0$ under control. Changing $\tau$ also changes pulse-autocorrelation ISI and the estimated equivalent channel; the reduced-memory truncation error may therefore vary.

**Next:** [Running Simulations](Running-Simulations) · [Assumptions and Limitations](Assumptions-and-Limitations)
