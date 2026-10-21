# Faster-than-Nyquist (FTN) Signaling

## 1. Why is it called “faster than Nyquist”?

Conventional Nyquist signaling chooses pulses and symbol spacing to eliminate intersymbol interference (ISI) at the decision instants. With a nominal symbol interval $T$, an ideal Nyquist combined pulse response $q(t)$ obeys

$$
q(kT)=\begin{cases}1,&k=0,\\0,&k\ne 0.\end{cases}
$$

FTN signaling intentionally reduces the transmitted-symbol spacing to

$$T_{\mathrm{FTN}}=\tau T,\qquad 0<\tau<1.$$

For the **same** pulse shape, more symbols are transmitted per second, but sampled pulses now overlap. This deliberate ISI must be handled at the receiver.

> The absence of ISI at $T$ does **not** imply its absence at $\tau T$. FTN is not “free capacity”: any gains depend on coding, pulse shape, receiver, power normalization, and error-rate target.

## 2. Baseband waveform model

A useful idealized complex-baseband model is

$$s(t)=\sum_n a_n\,p(t-n\tau T),$$

where $a_n$ are constellation symbols and $p(t)$ is the transmit pulse. With a matched filter and white Gaussian noise, the symbol-rate samples contain contributions from neighboring pulses. If $g[k]$ is the autocorrelation of the transmit pulse at FTN offsets, the sampled ISI relationship is

$$r[n]=\sum_k g[k]a_{n-k}+\eta[n],$$

with $g[k]=\langle p(t),p(t-k\tau T)\rangle$. In general, **matched-filter noise $\eta[n]$ is colored**, with covariance tied to pulse correlations. This repository uses spectral factorization to construct a *separate*, convenient causal channel model with white-noise samples.

## 3. What does the packing factor change?

The script uses:

```matlab
Rs = 1e6;
SPS = 10;
tau = 0.7;
L_FTN = round(tau*SPS);
tauEff = L_FTN/SPS;
```

The nominal symbol duration is $T=1/R_s=1\ \mu\mathrm{s}$. For these settings,

$$T_{\mathrm{FTN}}=0.7\ \mu\mathrm{s},\qquad
R_{\mathrm{FTN}}=R_s/0.7\approx1.4286\ \mathrm{Msymbol/s}.$$

The code uses an **integer sample displacement**, so the realized factor is $\tau_{\mathrm{eff}}=\operatorname{round}(\tau\,\mathrm{SPS})/\mathrm{SPS}$. With `SPS=10`, only multiples of 0.1 are realizable without changing the discrete-time construction.

## 4. ISI in this implementation

After generating a finite-length SRRC pulse `h_tx`, the script computes, for nonnegative lags,

$$g[k]=\sum_m h_{\mathrm{tx}}[m+kL_{\mathrm{FTN}}]h_{\mathrm{tx}}^*[m],$$

where sums only include valid overlapping samples. Negative-lag values are implicit through conjugate symmetry. A simple diagnostic is the **main-to-ISI-power ratio**:

$$\mathrm{Main/ISI}_{\mathrm{dB}}=
10\log_{10}\!\left(\frac{|g[0]|^2}{2\sum_{k=1}^{K}|g[k]|^2}\right).$$

This diagnostic measures the sampled correlation structure. It is **not** the post-decoder BER and is not a complete measure of achievable information rate.

## 5. Rate and spectral-efficiency bookkeeping

For constellation size $M$ and code rate $R_c$, with $k=\log_2 M$ bits per coded symbol:

$$R_{b,\mathrm{gross}}=\frac{kR_s}{\tau_{\mathrm{eff}}},\qquad
R_{b,\mathrm{information}}=\frac{R_ckR_s}{\tau_{\mathrm{eff}}}.$$

For the default 8-QAM, $R_c=1/2$, and $\tau=0.7$ these **nominal** rates are approximately **4.286 Mbit/s gross** and **2.143 Mbit/s information**, before any framing or protocol overhead. The script divides these rates by the numerically measured **99% occupied bandwidth** when reporting spectral efficiency; this is a chosen engineering metric, not channel capacity.

## 6. Historical context

Mazo's seminal 1975 FTN paper studied minimum Euclidean distance under faster-than-conventional pulse timing. Its specific observations rely on particular pulse and signaling assumptions; do **not** generalize them automatically to this 8-QAM, $\beta=0.15$, coded, finite-memory receiver. See [References and Citation](References-and-Citation).

**Next:** [RRC Pulse Shaping](RRC-Pulse-Shaping) · [Implementation Guide](Implementation-Guide)
