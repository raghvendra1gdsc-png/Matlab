# Multi-Channel Experimental Signal & Spectral Analyzer
**A Standalone Base-MATLAB Application for Time-Domain Visualization and Calibrated FFT Spectral Analysis**

A zero-toolbox MATLAB desktop/MATLAB Online workstation (`uifigure`) for ingesting multi-channel experimental datasets (`.mat`, `.xlsx`, `.csv`), inspecting dynamic time histories, and computing calibrated single-sided FFT, decibel, and Power Spectral Density (PSD) spectra.

![Verified Time-Domain and FFT Output on NonClassical_200Hz](demo/results/Sample1.png)
*Figure 1: Verified MATLAB Online export ([`demo/results/Sample1.png`](demo/results/Sample1.png)) for `NonClassical_200Hz` (Channels 2–4, Mean Subtraction + Hann Window + Coherent Gain scaling). Top: DC-removed dynamic time response. Bottom: Single-sided linear amplitude spectrum highlighting observed peaks at $14.90\text{ Hz}$ and $2.46\text{ Hz}$.*

---

## 1. Quickstart for Evaluators

Clone the repository and set `Matlab/` as your current folder in MATLAB (Desktop or MATLAB Online):

```bash
git clone https://github.com/raghvendra1gdsc-png/Matlab.git
```

From inside `Matlab/` in the MATLAB Command Window:

```matlab
% 1. Launch Interactive GUI Workstation (auto-loads NonClassical_200Hz sample)
launch_app

% 2. Run the 5/5 Automated Mathematical Verification Suite
run('tests/verify_accuracy.m')

% 3. Run Headless Batch Export (writes summary CSV and PNGs to results/)
batch_analyze_sample
```

**Environment:** Verified in **MATLAB Online** using pure base MATLAB constructs (`uifigure`, `fft`, `polyfit`, `readtable`, `exportgraphics`). **Zero external toolboxes required.**

---

## 2. Architecture & Code Map

The codebase separates file ingestion, numerical DSP, and interactive UI state into three independent classes so numerical algorithms can be unit-tested without launching a GUI:

```text
  .mat / .xlsx / .csv
          │
          ▼
  src/SignalDataLoader.m     ──▶ Parses matrices, tables, or named channel vectors;
          │                      detects uniform Column-1 time vector; estimates Fs = 1/dt
          ▼
  src/SignalProcessor.m      ──▶ Detrending (before windowing) -> Window w[n] ->
          │                      Next-Pow-2 FFT -> CG/S2 Scaling -> Sub-bin Peak Picking
          ▼
  SignalAnalyzerApp.m        ──▶ Interactive UIAxes overlays, channel selection, manual Fs
                                 override, linked legends, 300 DPI plot & CSV export
```

### Reviewer Navigation Guide

| Responsibility | File | Key Entry Points |
| :--- | :--- | :--- |
| **Interactive GUI** | [`SignalAnalyzerApp.m`](SignalAnalyzerApp.m) | `SignalAnalyzerApp`, `updateAnalysis`, `onExportPlot`, `onExportCSV` |
| **Multi-Format Ingestion** | [`src/SignalDataLoader.m`](src/SignalDataLoader.m) | `loadFile(filePath, firstColIsTimeOverride)`, `loadMatFile`, `naturalSort` |
| **DSP & FFT Engine** | [`src/SignalProcessor.m`](src/SignalProcessor.m) | `computeFFT`, `detrendSignal`, `generateWindow`, `findProminentPeaks` |
| **Verification Suite** | [`tests/verify_accuracy.m`](tests/verify_accuracy.m) | 5 automated tests (multi-tone accuracy, DC removal, CG invariance, I/O parity, override) |
| **Headless Batch Runner** | [`batch_analyze_sample.m`](batch_analyze_sample.m) | Generates standalone PNGs and peak summary CSV in `results/` |
| **Theory & Derivations** | [`docs/DSP_Theory_and_Validation.md`](docs/DSP_Theory_and_Validation.md) | Full equations, scaling proofs, and physical-interpretation caveats |

---

## 3. Capabilities & DSP Design Decisions

### Core Functionalities
- **Universal Multi-Format Import:** Natively loads `.mat` (matrices, `table`, `timetable`, or naturally sorted separate channel vectors), `.xlsx`/`.xls`, and `.csv`/`.txt`/`.dat` files.
- **Automatic Time-Column Detection with User Override:** Checks Column 1 for time-related header keywords or strict monotonicity with $\text{CV} < 5\%$ spacing variation, computing $F_s = 1 / \operatorname{median}(\Delta t)$. Unchecking *"First column is Time vector"* treats all columns as sensor channels and unlocks manual $F_s$ input.
- **Multi-Channel Interactive Visualization:** Dual synchronized `uiaxes` with multi-select channel listboxes (`Select All` / `Clear All`), custom color cycling, linked legend click-to-hide across both domains, and editable frequency-axis limits.
- **Publication Export:** One-click 300 DPI `.png`/`.pdf`/`.eps` figure export (`exportgraphics`) and full tabular `.csv` spectral export (`Frequency_Hz`, `LinearAmp`, `dB`, `PSD`).

### Key Signal Processing Engineering Choices
1. **Detrending Prior to Windowing (`SignalProcessor.computeFFT`):**
   Experimental sensors often contain large static DC offsets (e.g., $-379.71\text{ units}$ on Channel 2 of `NonClassical_200Hz`). Subtracting the mean or linear trend *before* multiplying by the taper window $w[n]$ prevents the static offset from turning into a step-modulated window shape that leaks into low-frequency bins, suppressing $0\text{ Hz}$ bias to machine epsilon ($<10^{-14}$).
2. **Coherent Gain ($CG$) & Window Energy ($S_2$) Normalization:**
   Windowing attenuates signal edges and reduces raw DFT amplitudes. Each window $w[n]$ (Rectangular, Hann, Hamming, Blackman, Flat Top) is normalized by its own Coherent Gain $CG = \frac{1}{N}\sum_{n=0}^{N-1} w[n]$ so single-sided AC peaks equal true physical engineering amplitudes:
   $$A[k] = \frac{2}{N \cdot CG}|X[k]| \quad \left(0 < k < \frac{N_{\text{fft}}}{2}\right)$$
   Power Spectral Density (PSD, $\text{Units}^2/\text{Hz}$) independently normalizes by sampling rate and window energy sum $S_2 = \sum_{n=0}^{N-1} w[n]^2$:
   $$S_{xx}[k] = \frac{2}{F_s \cdot S_2}|X[k]|^2$$
3. **Sub-Bin Parabolic Interpolation with Flat-Top Guard:**
   For narrowband peaks under Hann, Hamming, and Blackman windows, 3-point parabolic interpolation estimates sub-bin peak frequencies and compensates scallop loss. When adjacent bins lie within $2\%$ of the peak amplitude (such as the Flat Top window passband, where scallop loss is already $<0.01\text{ dB}$), parabolic amplitude extrapolation is bypassed in `SignalProcessor.findProminentPeaks` to prevent artificial overshoot.
4. **Apparent Half-Power Bandwidth ($\zeta_{\text{eff}}$):**
   Estimates 3-dB peak width $\zeta_{\text{eff}} = \Delta f_{3\text{dB}} / (2 f_{\text{peak}})$ via linear crossing search around each peak. *Note: On output-only FFT spectra without an input force spectrum or FRF, this equals structural viscous damping only under flat broadband excitation near resonance.*

---

## 4. Experimental Dataset Analysis (`NonClassical_200Hz`)

The attached test dataset (`sample_data/NonClassical_200Hz.mat`, `.csv`, and `.xlsx`) contains $N = 13,336$ samples across 3 dynamic sensor channels plus a uniform time vector at $F_s = 200.0\text{ Hz}$ ($\Delta t = 0.005\text{ s}$, duration $T = 66.68\text{ s}$).

### Physical Frequency Scale vs. Zero-Padded Bin Spacing
- **Nominal Record-Limited Frequency Scale (Rayleigh Limit):**
  $$\Delta f_{\text{record}} = \frac{1}{T} = \frac{F_s}{N} = \frac{200.0\text{ Hz}}{13,336} \approx 0.0150\text{ Hz}$$
- **Zero-Padded Discrete Bin Spacing:**
  $$\Delta f_{\text{bin}} = \frac{F_s}{N_{\text{fft}}} = \frac{200.0\text{ Hz}}{16,384} \approx 0.012207\text{ Hz}$$
  Zero-padding to $N_{\text{fft}} = 16,384$ interpolates the DTFT on a finer visual and peak-picking grid; it does **not** improve fundamental physical frequency resolution beyond $\Delta f_{\text{record}}$.

### Sensor Statistical Summary (Preliminary Note vs. Measured Data)

| Channel | Role | Preliminary Note Mean | Actual Measured Mean | Actual Std Dev | Actual RMS | Peak-to-Peak |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Channel 1** | Time Vector ($t$) | $33.34\text{ s}$ | **$33.3375\text{ s}$** | $19.2489\text{ s}$ | $38.4956\text{ s}$ | $66.6750\text{ s}$ |
| **Channel 2** | Dynamic Sensor 1 | $-375.42$ | **$-379.7095$** | $6.3448$ | $379.7625$ | $44.9959$ |
| **Channel 3** | Dynamic Sensor 2 | $-98.24$ | **$-97.3884$** | $3.7375$ | $97.4601$ | $27.0979$ |
| **Channel 4** | Dynamic Sensor 3 | $-94.71$ | **$-90.8335$** | $4.1724$ | $90.9293$ | $31.8885$ |

*Data Integrity Note:* Actual channel means in the provided `.mat`, `.csv`, and `.xlsx` files differ slightly from the preliminary note (`-379.71` vs. `-375.42` on Ch2). All offsets and statistics are computed dynamically at runtime.

### Observed Spectral Peaks (Mean Detrending + Hann Window)

| Observed Spectral Feature | Peak Frequency ($f$) | Channel 2 Amp | Channel 3 Amp | Channel 4 Amp | Apparent 3-dB Ratio ($\zeta_{\text{eff}}$) | Notes |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Dominant Peak** | $\mathbf{\approx 14.90\text{ Hz}}$ | $\mathbf{2.89 - 2.99}$ | $\mathbf{1.73 - 1.79}$ | $\mathbf{2.35 - 2.44}$ | $\approx 0.8\% - 1.2\%$ | Largest observed response peak across all 3 sensors (bin: $14.893\text{ Hz}$) |
| **Prominent Peak** | $\mathbf{\approx 2.46\text{ Hz}}$ | $\mathbf{2.35 - 2.40}$ | $\mathbf{1.28 - 1.31}$ | $\mathbf{0.46 - 0.48}$ | $\approx 1.8\% - 2.4\%$ | Major low-frequency peak (bin: $2.466\text{ Hz}$) |
| **Secondary Peak** | $\mathbf{\approx 13.93\text{ Hz}}$ | $0.40 - 0.60$ | $0.25 - 0.36$ | $0.35 - 0.43$ | $\approx 1.0\% - 1.5\%$ | Adjacent spectral component |
| **Shoulder Feature** | $\mathbf{\approx 15.47\text{ Hz}}$ | $0.23 - 0.39$ | $0.15 - 0.23$ | $0.20 - 0.36$ | $\approx 0.9\% - 1.3\%$ | High-frequency shoulder component |
| **Low-Frequency Feature** | $\mathbf{\approx 0.19\text{ Hz}}$ | $0.74$ | $0.08$ | $0.01$ | — | Near-DC spectral feature |

> **Scientific Integrity & Discrepancy Reporting:**
> 1. Peaks above are reported strictly as **observed spectral peaks** in the single-sided response spectrum. Identifying true structural mode shapes (e.g., bending vs. torsion) or confirming non-classical damping independently of the filename label (`NonClassical_200Hz`) requires structural geometry, spatial phase coherence, or input excitation / FRF measurements not present in these sensor channels.
> 2. While the preliminary task notes mentioned approximate modes at $2.45\text{ Hz}$, $5.82\text{ Hz}$, and $11.64\text{ Hz}$ with lower amplitudes ($0.1 - 0.5$), the actual experimental file exhibits its largest spectral concentration near **$14.90\text{ Hz}$** ($A \approx 2.90 - 2.99$ on Channel 2). This tool reports the true measured spectrum without hard-coding expected frequencies.

### Verified Export Artifacts ([`demo/results/`](demo/results/))
* [`demo/results/Sample1.png`](demo/results/Sample1.png): 300 DPI dual-domain export shown in Figure 1.
* [`demo/results/sample1.csv`](demo/results/sample1.csv): 8,193-bin spectral table ($0 - 100\text{ Hz}$, `LinearAmp`, `dB`, `PSD` per channel). At $0\text{ Hz}$, post-detrending DC residuals are $5.52 \times 10^{-15}$ (Ch2), $1.98 \times 10^{-14}$ (Ch3), and $3.41 \times 10^{-15}$ (Ch4).

---

## 5. Mathematical Verification Benchmark (`tests/verify_accuracy.m`)

All 5 automated benchmark tests pass (`5 / 5`, `100.0%`) in MATLAB Online:

| Test | What It Verifies | Logged Measured Outcome | Status |
| :--- | :--- | :--- | :---: |
| **1. Multi-Tone Accuracy** | 3 known sinusoids ($12.50, 35.00, 80.00\text{ Hz}$, amps $1.00, 2.50, 0.80$) + $+45.2$ DC, Flat Top window ($F_s = 1000\text{ Hz}$, $N = 4000$) | Max freq error $\mathbf{0.0335\text{ Hz}}$ ($<0.05\text{ Hz}$); max amp error $\mathbf{0.02\%}$ ($<1.0\%$) | **PASS** |
| **2. DC Suppression** | Post-detrending $0\text{ Hz}$ residual under $+45.2$ static offset (pass threshold $<10^{-10}$, i.e., $>160\text{ dB}$) | Residual at $0\text{ Hz}$: $\mathbf{7.77 \times 10^{-15}}$ ($>300\text{ dB}$ suppression) | **PASS** |
| **3. Window CG Invariance** | Amplitude recovery of $50.0\text{ Hz}$, $A = 2.000$ integer-bin tone across all 5 windows | Measured $\mathbf{2.0000}$ ($\mathbf{0.00\%}$ error) on Rectangular, Hann, Hamming, Blackman, Flat Top | **PASS** |
| **4. Multi-Format I/O Parity** | Cross-format loading of `NonClassical_200Hz` (`.mat`, `.csv`, `.xlsx`) | All $13,336 \times 3$ at $200.0\text{ Hz}$; max abs diff MAT vs. CSV & XLSX: $\mathbf{0.00 \times 10^0}$ | **PASS** |
| **5. Time-Column Override** | `firstColIsTimeOverride` (`true`, `false`, auto `[]`) and numerical equality | `true`/`[]` $\to 3$ ch @ $200\text{ Hz}$; `false` $\to 4$ ch, $F_s = \text{NaN}$; diff $\mathbf{0.00 \times 10^0}$ | **PASS** |

<details>
<summary>Full MATLAB Online Benchmark Transcript (5 / 5 PASS)</summary>

```text
=================================================================
       SIGNAL ANALYZER MATHEMATICAL VERIFICATION BENCHMARK       
=================================================================

[TEST 1] Synthetic Multi-Tone Frequency & Amplitude Accuracy:
  Target Frequencies : [12.50, 35.00, 80.00] Hz
  Target Amplitudes  : [1.00, 2.50, 0.80]
  Mode 1 -> Detected:  12.533 Hz (Err: 0.0335 Hz) | Amp:  1.000 (Err: 0.02%)
  Mode 2 -> Detected:  35.024 Hz (Err: 0.0240 Hz) | Amp:  2.500 (Err: 0.02%)
  Mode 3 -> Detected:  79.971 Hz (Err: 0.0288 Hz) | Amp:  0.800 (Err: 0.02%)
  >> RESULT: PASS (Frequency error < 0.05 Hz, Amplitude error < 1.0%)

[TEST 2] DC Offset Suppression & 0 Hz Spike Removal:
  Injected DC Offset : +45.2
  Residual Amp at 0Hz: 7.77e-15
  >> RESULT: PASS (DC bias suppressed by > 160 dB)

[TEST 3] Window Coherent Gain Normalization Invariance:
  Input Sinusoid Amplitude: 2.000
  Window: rectangular  | Measured Amp: 2.0000 | Error:  0.00%
  Window: hann         | Measured Amp: 2.0000 | Error:  0.00%
  Window: hamming      | Measured Amp: 2.0000 | Error:  0.00%
  Window: blackman     | Measured Amp: 2.0000 | Error:  0.00%
  Window: flattop      | Measured Amp: 2.0000 | Error:  0.00%
  >> RESULT: PASS (Coherent gain compensation accurate across all windowing functions)

[TEST 4] Multi-Format Experimental Data Ingestion Consistency:
  MAT File  : 13336 samples, 3 channels, Fs = 200.0 Hz
  CSV File  : 13336 samples, 3 channels, Fs = 200.0 Hz
  Max Absolute Diff (MAT vs CSV): 0.00e+00
  XLSX File : 13336 samples, 3 channels, Fs = 200.0 Hz
  Max Absolute Diff (MAT vs XLSX): 0.00e+00
  >> RESULT: PASS (All formats ingested with cross-platform numeric identity)

[TEST 5] firstColIsTimeOverride (time-column override) Behaviour:
  5a override=true  : 13336 samples, 3 channels, Fs=200.00 Hz, hasTimeVec=1  PASS
  5b override=false : 4 channels, timeVec=[], Fs=NaN  PASS
  5c auto-detect    : 13336 samples, 3 channels, Fs=200.00 Hz  PASS
  5d data identity  : override=true vs auto-detect, max diff = 0.00e+00  PASS
  >> RESULT: PASS (Time-column override paths behave correctly)

=================================================================
  TEST SUMMARY: 5 / 5 TESTS PASSED (100.0%)
  STATUS: ALL SYSTEM TESTS PASSED. READY FOR SUBMISSION.
=================================================================
```

</details>

---

## 6. Scope, Assumptions & Known Limitations

- **Uniform Sampling Assumption:** Time-domain FFT assumes uniform sample spacing; `SignalDataLoader` computes $F_s = 1 / \operatorname{median}(\Delta t)$ and auto-flags Column 1 as time when spacing variation is $<5\%$ ($\text{CV} < 0.05$). Irregularly sampled records are not resampled prior to FFT.
- **Output-Only Single-Block FFT:** Computes a single global FFT block rather than averaged Welch overlapping periodograms; best suited for stationary or full-record transient characterization.
- **Output Spectrum vs. System Identification:** Peak frequencies and apparent 3-dB widths reflect the measured output signals only, not calibrated Frequency Response Functions (FRFs) or spatial mode shapes.
- **Verified Environment:** Tested end-to-end (GUI, export, and 5/5 benchmark) in **MATLAB Online** without external toolboxes. Desktop MATLAB execution depends on `uifigure`, `table`, `writetable`, and `exportgraphics` support.

---

## 7. Repository Structure

```text
Matlab/
├── launch_app.m                       # One-click GUI launcher
├── SignalAnalyzerApp.m                # Main interactive MATLAB uifigure application
├── batch_analyze_sample.m             # Headless batch processing & plot export script
├── src/
│   ├── SignalDataLoader.m             # Universal ingestion engine (.mat, .xlsx, .csv)
│   └── SignalProcessor.m              # DSP engine (FFT, detrending, windowing, peaks)
├── tests/
│   └── verify_accuracy.m              # 5-test mathematical & I/O verification suite
├── demo/results/
│   ├── Sample1.png                    # Verified MATLAB Online dual-domain figure export
│   └── sample1.csv                    # Verified spectral export table (8,193 frequency bins)
├── sample_data/
│   ├── NonClassical_200Hz.mat         # Sample experimental dataset (MATLAB v5 binary)
│   ├── NonClassical_200Hz.csv         # Sample experimental dataset (CSV format)
│   ├── NonClassical_200Hz.xlsx        # Sample experimental dataset (Excel format)
│   └── Synthetic_MultiTone_1000Hz.csv # Synthetic multi-tone validation reference
├── docs/
│   └── DSP_Theory_and_Validation.md   # Full mathematical derivations & proofs
├── .gitignore                         # Ignores MATLAB autosaves & transient batch outputs
└── README.md                          # Project overview and evaluator guide
```
