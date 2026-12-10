# Latin-America-Transactions---Submission-ID-11270

# Single-Layer Dual-Band Dual-Pattern Patch Antenna with Mode-Selective Tuning and Flexible Frequency Ratio

This repository provides the full-wave simulation models, Characteristic Mode Analysis (CMA) projects, and numerical datasets supporting the manuscript:

> **Single-Layer Dual-Band Dual-Pattern Patch Antenna with Mode-Selective Tuning and Flexible Frequency Ratio**  
> Dat Tran-Huy, Tan Dao-Duc, Hung Tran-Huy, Arvind Kumar, and Truong Khang Nguyen  
> *Submitted to IEEE Latin America Transactions*

## Overview

The proposed antenna achieves dual-band, pattern-diverse operation in a single-layer, single-feed square patch printed on a 1.52-mm-thick Taconic RF-35 substrate ($\varepsilon_r = 3.5$, $\tan\delta = 0.0018$):

- **Lower band (broadside radiation):** Excited by the fundamental $\text{TM}_{10}/\text{TM}_{01}$ modes, operating over a measured $-10\text{-dB}$ impedance bandwidth of 3.44–3.48 GHz (center frequency 3.45 GHz) with a measured peak realized gain of 7.0 dBi.
- **Upper band (conical radiation):** Excited by the higher-order $\text{TM}_{11}$ mode, operating over a measured $-10\text{-dB}$ impedance bandwidth of 4.25–4.28 GHz (center frequency 4.27 GHz) with a measured peak realized gain of 3.0 dBi.
- **Mode-selective tuning:** Four symmetric edge slots ($l_s$) primarily control the upper $\text{TM}_{11}$ resonance, while four interior shorting vias ($d_v$) selectively tune the lower $\text{TM}_{10}/\text{TM}_{01}$ resonance, yielding a flexible frequency ratio $f_H / f_L$ of 1.13–1.41.
- **Optimized dimensions:** $W = 24\text{ mm}$, $d = 3.4\text{ mm}$, $l_s = 3.3\text{ mm}$, $w_s = 1\text{ mm}$, $d_v = 5.6\text{ mm}$, $r_v = 0.2\text{ mm}$, and $W_s = 60\text{ mm}$.

## Authors

| Author | Affiliation | ORCID |
| :--- | :--- | :--- |
| Dat Tran-Huy | PHENIKAA University, Hanoi, Vietnam | [0009-0001-0124-2074](https://orcid.org/0009-0001-0124-2074) |
| Tan Dao-Duc | PHENIKAA University, Hanoi, Vietnam | [0009-0004-2708-5806](https://orcid.org/0009-0004-2708-5806) |
| Hung Tran-Huy (Corresponding) | PHENIKAA University, Hanoi, Vietnam | [0000-0003-0652-2232](https://orcid.org/0000-0003-0652-2232) |
| Arvind Kumar | Visvesvaraya National Institute of Technology, Nagpur, India | [0000-0002-9695-4399](https://orcid.org/0000-0002-9695-4399) |
| Truong Khang Nguyen | Van Lang University, Ho Chi Minh City, Vietnam | [0000-0001-9654-4392](https://orcid.org/0000-0001-9654-4392) |

*Corresponding author e-mail: `hung.tranhuy@phenikaa-uni.edu.vn`*

## Repository Contents

### 1. Simulation Models

| File | Tool | Description |
| :--- | :--- | :--- |
| `Square patch.cst` | CST Studio Suite | Source-free CMA model of the conventional square patch (supports Fig. 1) |
| `Square patch + Edged Slots + Vias.cst` | CST Studio Suite | Source-free CMA model of the perturbed square patch with four edge slots and four shorting vias (supports Fig. 3) |
| `HFSS Simulation file.aedt` | ANSYS HFSS | Full-wave FEM simulation project (`Design-1`) containing the optimized antenna geometry, S-parameters, 3D gain patterns, and surface-current distributions (supports Figs. 4–11) |

### 2. Figure Datasets and Notes

| File | Paper Figure | Contents |
| :--- | :--- | :--- |
| `Fig. 1.txt` | Fig. 1 | Reference note directing to `Square patch.cst` |
| `Fig. 3.txt` | Fig. 3 | Reference note directing to `Square patch + Edged Slots + Vias.cst` |
| `Fig. 5 - S11.csv` | Fig. 5 | Reflection coefficient (`dB(S(1,1))`) across 3.0–4.4 GHz |
| `Fig. 5 - Gain.csv` | Fig. 5 | Peak realized gain (`dB(PeakRealizedGain)`) across 3.0–4.4 GHz |
| `Figs. 6 + 7.txt` | Figs. 6 & 7 | Reference note directing to `Design-1` inside `HFSS Simulation file.aedt` |
| `Fig. 8.csv` | Fig. 8 | Parametric sweep of feed offset `feed_x` (3.0, 3.4, 3.8 mm) over 3.0–4.4 GHz |
| `Fig. 9.csv` | Fig. 9 | Parametric sweep of edge-slot length `lcut` (2.8, 3.3, 3.8 mm) over 3.0–4.4 GHz |
| `Fig. 10.csv` | Fig. 10 | Parametric sweep of shorting-via offset `via_off` (3.6, 5.6, 7.6 mm) over 3.0–4.4 GHz |
| `Fig. 11.csv` | Fig. 11 | Simulated reflection coefficient for minimum (`lcut = 0.5 mm`) and maximum frequency-ratio configurations over 3.0–5.0 GHz |
| `Fig. 12.csv` | Fig. 12 | Simulated and measured reflection coefficient comparison across 3.0–4.4 GHz |
| `Fig. 13.csv` | Fig. 13 | Simulated and measured peak realized gain comparison across 3.0–4.4 GHz |
| `Fig. 14 - 3.45 GHz.csv` | Fig. 14 | Radiation pattern gain components (`dB(GainPhi)`, `dB(GainTheta)`) vs. `Phi` and `Theta` at 3.45 GHz |
| `Fig. 14 - 4.27 GHz.csv` | Fig. 14 | Radiation pattern gain components (`dB(GainPhi)`, `dB(GainTheta)`) vs. `Phi` and `Theta` at 4.268 GHz (4.27 GHz band) |

## Software Requirements

- **ANSYS Electronics Desktop (HFSS)** to open and re-simulate `HFSS Simulation file.aedt`.
- **CST Studio Suite** to open and inspect `Square patch.cst` and `Square patch + Edged Slots + Vias.cst`.
- Any CSV-compatible tool (Python/pandas, MATLAB, OriginPro, or Excel) to plot the `.csv` datasets.

## Citation

If you find these simulation files or datasets useful in your research, please cite the accompanying manuscript:

```bibtex
@article{TranHuy2026DualPattern,
  author  = {Tran-Huy, Dat and Dao-Duc, Tan and Tran-Huy, Hung and Kumar, Arvind and Nguyen, Truong Khang},
  title   = {Single-Layer Dual-Band Dual-Pattern Patch Antenna with Mode-Selective Tuning and Flexible Frequency Ratio},
  journal = {IEEE Latin America Transactions},
  year    = {2026},
  note    = {Manuscript under review}
}
```
