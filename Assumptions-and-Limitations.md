# Assumptions, Approximation Choices, and Limitations

**Read this page before citing BER curves or drawing scientific conclusions.** These limitations are established from the supplied MATLAB source; they are not criticisms of FTN signaling in general.

## Channel model

1. **Equivalent discrete-time channel, not a full waveform simulation.** The BER loop generates an FIR equivalent channel from a minimum-phase factor of SRRC FTN-spaced autocorrelation samples. It does not model DAC/ADC hardware, pulse timing recovery, oscillator impairments, fading, nonlinear amplifiers, or a sampled physical matched filter.
2. **White Gaussian noise is added directly to the equivalent channel output.** The script does not explicitly simulate the correlated noise that appears at a conventionally sampled matched-filter output before whitening. Hence any interpretation as a physically exact Forney receiver depends on validating the normalization and factorization assumptions.
3. **Reduced-memory detector.** `h_full` generates the channel; `h_det` (default 4 taps) determines detector branches. Even if `h_full` accurately represents the intended equivalent channel, the BCJR detector deliberately ignores part of the memory.
4. **Residual energy is approximated as extra noise.** `noiseVarEff=N0+EsTx*residualEnergy` approximates symbol-dependent ISI interference as Gaussian uncertainty. This is a practical model mismatch, not a proven exact likelihood model.
5. **Finite SRRC filter.** An FIR approximation of an ideal SRRC pulse (default span 16 symbols) affects both frequency-domain metrics and correlation taps.

## Coding, boundaries, and iteration

6. **Convolutional code, not turbo-coded transmitter.** “Turbo” refers to iterative exchange between ISI equalization and convolutional decoding. The channel code is a single systematic rate-1/2 feedforward code.
7. **Initial/terminal trellis assumptions.** Encoder starts with zero memory but appends no termination bits; SISO decoder starts in zero and sums over all terminal states. The equalizer begins with uniform detector-state probabilities after a random warm-up prefix.
8. **Finite iterations and LLR saturation.** The receiver performs `Imax` exchanges (default 5), with output LLRs clipped to $[-50,50]$; neither unlimited-iteration convergence nor optimality is guaranteed.
9. **`poly2trellis` must match direct parity encoding.** The code uses `poly2trellis(3,[4 7])` and explicit parity generation. MATLAB interprets the generator polynomials as octal. Validate the encoded bit-pairs against the trellis outputs when changing the code or preparing a benchmark.
10. **Modulation choices require care.** The script supports Gray-indexed M-QAM or M-PSK for power-of-two `M`; an arbitrary choice may alter constellation geometry, labeling behavior, computational load, and codeword grouping.

## Metrics and statistics

11. **Spectral efficiency is a definition chosen by the code.** The ratio of nominal coded information bit rate to numerically computed 99% occupied pulse bandwidth is **not** Shannon capacity, achievable information rate, nor guaranteed net goodput.
12. **Finite Monte Carlo evidence.** BER uncertainty depends on error counts and trial counts. `minErrsFinal` applies only to the final turbo iteration. Zero-error points shown as $3/N$ are *upper bounds*, not observed BER estimates.
13. **No independent validation supplied.** The provided `.m` files do not include automated tests, a known benchmark curve, or a MATLAB-run validation report. Validate your own MATLAB environment and parameters before publication.
14. **Computational complexity.** The M-ary BCJR detector has $M^{L_{\mathrm{ch}}}$ states; increasing modulation order or detector memory quickly increases CPU and memory cost.

## Minimum suggested scientific checklist

- [ ] Record a specific code revision / Git commit and MATLAB/toolbox versions.
- [ ] Verify the encoder and trellis against each other, and verify LLR signs on known bits.
- [ ] Test the SISO decoder using a noiseless/easy synthetic input before running BER.
- [ ] Compare `h_full` and `h_det` energy capture for each parameter set.
- [ ] Report final error counts and total tested information bits, including zero-error upper bounds.
- [ ] Describe exactly how $E_b/N_0$, RRC pulse normalization, and occupied bandwidth are defined.
- [ ] Avoid claims of optimal detection, channel capacity, or experimentally validated radio performance solely from these plots.

**Next:** [References and Citation](References-and-Citation) · [Implementation Guide](Implementation-Guide)
