# Turbo Equalization: Iterative Detection and Decoding

## 1. Problem

At FTN packing $\tau<1$, each received sample depends on more than one transmitted symbol. A symbol-by-symbol detector generally fails to account for this structured ISI. Turbo equalization uses two **soft-input/soft-output (SISO)** components:

1. A detector/equalizer that considers an ISI trellis and the received symbols.
2. A channel decoder that uses the convolutional-code trellis.

The two modules exchange **extrinsic log-likelihood ratios (LLRs)** over multiple iterations.

## 2. The LLR convention matters

Both supplied helper functions use

$$L(b)=\ln\!\frac{P(b=0)}{P(b=1)}.$$

A **positive** LLR favors zero; a **negative** LLR favors one. The main script hard-decides using `uHat = double(L_dec_post < 0)`.

The information exchange is **extrinsic** rather than simply reusing the same incoming belief:

$$L_{\mathrm{eq,ext}}(b)=L_{\mathrm{eq,post}}(b)-L_{\mathrm{eq,prior}}(b).$$

Similarly, each decoder output removes its own coded-bit channel input (and, for systematic bits, any separate prior). Reusing the posterior as a fresh prior without removing the self-contribution would double-count evidence.

## 3. Equivalent ISI model and branch metric

After pulse autocorrelation and spectral factorization, the main script simulates

$$y[n]=\sum_{\ell=0}^{L_{\mathrm{full}}-1}h_{\mathrm{full}}[\ell]a[n-\ell]+w[n],$$

where $w[n]$ is i.i.d. circular complex Gaussian noise in the *equivalent simulation model*. The detector uses only $L_{\mathrm{ch}}+1$ coefficients (`h_det`, 4 at defaults). For a state representing $L_{\mathrm{ch}}$ previous symbols and candidate current symbol $a$, the predicted sample is

$$\widehat y[n]=\sum_{\ell=0}^{L_{\mathrm{ch}}}h_{\mathrm{det}}[\ell]a[n-\ell].$$

Its (log) branch weight, omitting additive constants, is

$$\gamma_n(s,a)=-\frac{|y[n]-\widehat y[n]|^2}{N_{0,\mathrm{eff}}}
+\frac12\sum_{i=1}^{k}L_{a,i}[n](1-2b_i(a)).$$

Here `L_a_bits_int` contains the bitwise priors and `noiseVarEff` includes the actual AWGN variance plus a **heuristic** extra term for the omitted channel tail.

## 4. BCJR forward/backward recursions

The equalizer calls the log-domain BCJR algorithm. In outline, with $s$ and $s'$ representing adjacent trellis states:

$$\alpha_{n+1}(s')=\operatorname{logsumexp}_{s\to s'}\{\alpha_n(s)+\gamma_n(s,s')\},$$

$$\beta_n(s)=\operatorname{logsumexp}_{s\to s'}\{\gamma_n(s,s')+\beta_{n+1}(s')\}.$$

The detector combines branch posterior weights for `bit=0` and `bit=1` to calculate bitwise APP LLRs, then subtracts the bitwise a-priori LLRs. `logsumexp` and per-step normalization improve numerical stability.

At the defaults, $M=8$ and $L_{\mathrm{ch}}=3$ imply

$$N_{\mathrm{states}}=M^{L_{\mathrm{ch}}}=8^3=512,$$

with up to $M N_{\mathrm{states}}=4096$ branches per trellis stage. This is computationally demanding in MATLAB for many frames/iterations.

## 5. The convolutional-code decoder

`Siso_Conv_Decoder_r12.m` runs a separate log-domain BCJR recursion over a **four-state, rate-1/2 feedforward convolutional code**. The corresponding encoder directly emits systematic bits $u[n]$ and parity bits

$$v[n]=u[n]\oplus u[n-1]\oplus u[n-2],$$

with initial previous bits set to zero. The main script sets `trellis = poly2trellis(3,[4 7])` (octal polynomials). The decoder accepts extrinsic systematic/parity bit LLRs and returns **both** corresponding extrinsic streams plus posterior information-bit LLRs.

For correctness, the direct encoder and decoder trellis should be **verified against each other before publication of new BER results** (for example, with a noiseless encode/decode test).

## 6. One full iteration

```mermaid
flowchart LR
    Y[Equivalent ISI samples y] --> EQ[BCJR ISI Equalizer]
    P[Interleaved a-priori bit LLRs] --> EQ
    EQ --> DI[Deinterleave extrinsic bit LLRs]
    DI --> DEC[SISO convolutional decoder]
    DEC --> OUT[Posterior information-bit LLRs]
    DEC --> IN[Interleave systematic and parity extrinsics]
    IN --> P
```

The main script initializes all decoder-to-equalizer feedback to zero, calls the equalizer, deinterleaves its output, calls the SISO decoder, and returns **both** systematic and parity extrinsic LLRs through the original interleaver. It performs `Imax=5` iterations and reports BER for each iteration.

> This is **turbo equalization**, not a conventional two-constituent turbo code: the iterative components are the *ISI equalizer* and the *convolutional-code decoder*.

**Next:** [Implementation Guide](Implementation-Guide) · [Assumptions and Limitations](Assumptions-and-Limitations)
