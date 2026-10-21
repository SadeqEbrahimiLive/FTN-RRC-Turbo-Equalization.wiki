# Root-Raised-Cosine (RRC / SRRC) Pulse Shaping

## 1. Why SRRC?

A square-root raised-cosine (SRRC, commonly called RRC) pulse is designed such that cascading identical transmit and matched-receive filters gives a **raised-cosine** overall response (in the ideal infinite-duration, properly normalized setting). That combined response has the Nyquist zero-ISI property at **nominal** symbol spacing $T$. In FTN, spacing shrinks to $\tau T$, so intentional ISI reappears.

For a continuous-time raised-cosine response with roll-off $\beta$ and nominal symbol period $T$, one common frequency-domain definition is

$$
H_{\mathrm{RC}}(f)=
\begin{cases}
T,& |f|\le (1-\beta)/(2T),\\
\frac{T}{2}\left[1+\cos\left(\frac{\pi T}{\beta}(|f|-(1-\beta)/(2T))\right)\right],& (1-\beta)/(2T)<|f|\le (1+\beta)/(2T),\\
0,&\text{otherwise}.
\end{cases}
$$

The root filter satisfies $|H_{\mathrm{RRC}}(f)|^2=H_{\mathrm{RC}}(f)$ (up to the chosen scaling convention).

## 2. Actual MATLAB pulse

In `FTN_Mary_Turbo_RRC_main.m`:

```matlab
SPS      = 10;
spanSRRC = 16;
beta     = 0.15;
h_tx = rcosdesign(beta,spanSRRC,SPS,'sqrt').';
h_tx = h_tx(:);
h_tx = h_tx/sqrt(sum(abs(h_tx).^2));
```

- `beta`: roll-off factor, here **0.15**. Smaller roll-off generally gives a sharper spectral edge, but finite-length implementation matters.
- `spanSRRC`: FIR pulse duration in **nominal symbols** (here 16).
- `SPS`: samples per nominal symbol (here 10).
- `h_tx`: a 161-tap discrete-time, unit-energy pulse (for these default arguments).

The matched-filter autocorrelation is computed **numerically**, rather than assuming an infinite-duration analytical response. Therefore truncation affects residual nominal-timing ISI and spectral measurements.

## 3. Why does autocorrelation enter the receiver?

A matched filter correlates incoming waveforms with the pulse. In the no-distortion idealization, symbols interact through the pulse's sampled autocorrelation. The function `sampled_autocorr` evaluates the FTN-spaced taps $g[k]$; the spacing is `L_FTN=round(tau*SPS)` input samples.

At $\tau=1$, Nyquist-spaced matched-filter samples should have small off-center values for a sufficiently long SRRC pulse. At $\tau<1$, they are generally **not** zero and hence contribute ISI.

## 4. PSD and occupied bandwidth

The MATLAB script estimates pulse power versus frequency from `freqz(h_tx,...)`, normalizes its discrete integral, then estimates **full, two-sided 99% occupied bandwidth** from the 0.5th and 99.5th percentile frequency points of its cumulative power distribution.

The ideal, infinite-duration raised-cosine support is approximately $(1+\beta)R_s$ **full bandwidth**. The code, however, reports **numerical 99% occupied bandwidth of the finite FIR RRC pulse**, so expect the numbers to differ from a theoretical support-width calculation.

## 5. What the displayed folded spectrum means

The script folds the computed discrete-time pulse spectrum into the FTN alias interval using periodic frequency wrapping. This helps characterize spectral conditioning and alias overlap at FTN spacing. It is **not** a second modulation waveform or an independently simulated receiver output.

**Next:** [FTN Signaling](FTN-Signaling) · [Metrics and Results](Metrics-and-Results)
