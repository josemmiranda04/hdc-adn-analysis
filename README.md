# Head-Direction Cell Analysis in the Anterodorsal Thalamus (ADn)

Analysis of head-direction (HD) cell activity in the anterodorsal thalamus of freely moving mice, using [Pynapple](https://github.com/pynapple-org/pynapple) and [NeMoS](https://github.com/flatironinstitute/nemos). The project characterizes HD cell selectivity and representational stability, and investigates whether the HD representation persists during REM sleep.

---

## Biological Question

The anterodorsal thalamus is a core node of the head-direction system — a network that acts as an internal compass, encoding the animal's current heading in allocentric space. This analysis asks:

1. Are ADn neurons well-tuned for head direction, and how selective are they?
2. Is the preferred direction of each cell stable across a recording session?
3. Can a Poisson GLM predict spiking activity from head angle alone?
4. Does the HD representation persist during REM sleep, when no sensory input about head position is available?

---

## Dataset

**Mouse32-140822** — publicly available via the [Huszár et al. (2022)](https://dandiarchive.org/) dataset on DANDI Archive.

- Species: *Mus musculus*
- Recording region: Anterodorsal thalamus (ADn)
- Format: NWB (Neurodata Without Borders)
- Behavioral states: Wake, REM sleep, NREM sleep

The data file is **not included** in this repository due to size (~35 MB). It is downloaded automatically at runtime from the OSF mirror (see notebook cell 2).

---

## Methods

| Step | Method | Tool |
|------|--------|------|
| Data loading & epoch handling | NWB → Pynapple | `pynapple` |
| Tuning curves | Spike-rate vs. head angle (61 bins) | `nap.compute_tuning_curves` |
| Selectivity | Mutual information (bits/spike) | `pynapple` |
| Representational stability | Circular-circular correlation (Jammalamadaka-Sarma, 1988), permutation test | custom |
| Encoding model | Poisson GLM with raised cosine basis | `nemos` |
| Decoding | Bayesian decoding across behavioral states | `nap.decode_bayes` |
| Statistical controls | Circular time-shift shuffles for GLM and decoding | custom |

---

## Results

### 1. Tuning Curves
ADn neurons show clear directional selectivity, with unimodal tuning curves and high mutual information values (bits/spike).

![Tuning curves](figures/01_tuning_curves_adn.png)

### 2. Representational Stability
Preferred directions are stable across the recording session (first vs. second half of wake). Circular-circular correlation is high and significant against a permutation null.

![Stability scatter](figures/02_stability_scatter.png)

### 3. GLM Encoding Model (NeMoS)
A Poisson GLM with a raised cosine basis accurately predicts spiking activity from head angle alone. Pseudo-R² on held-out data is significantly above shuffle controls.

![GLM fit](figures/03_glm_fit.png)

### 4. Bayesian Decoding During REM Sleep
Bayesian decoding confidence during REM sleep is significantly above shuffle and above NREM, suggesting that the HD representation remains active during REM in the absence of head movement input.

![REM decoding](figures/04_rem_decoding.png)

### 5. State Comparison
Decoding confidence across behavioral states follows the expected hierarchy: Wake > REM > NREM ≈ Shuffle.

![State comparison](figures/05_state_comparison.png)

---

## Repository Structure

```
hdc-adn-analysis/
├── notebooks/
│   └── hd_workshop.ipynb       # Full analysis pipeline
├── figures/                    # Pre-generated result figures
│   ├── 01_tuning_curves_adn.png
│   ├── 02_stability_scatter.png
│   ├── 03_glm_fit.png
│   ├── 04_rem_decoding.png
│   └── 05_state_comparison.png
├── data/                       # Downloaded automatically at runtime
├── requirements.txt
├── environment.yml
└── README.md
```

---

## Setup & Usage

### Option A — pip

```bash
git clone https://github.com/josemmiranda04/hdc-adn-analysis.git
cd hdc-adn-analysis
pip install -r requirements.txt
jupyter notebook notebooks/hd_workshop.ipynb
```

### Option B — conda

```bash
git clone https://github.com/josemmiranda04/hdc-adn-analysis.git
cd hdc-adn-analysis
conda env create -f environment.yml
conda activate hdc-adn
jupyter notebook notebooks/hd_workshop.ipynb
```

The NWB data file (~35 MB) is downloaded automatically in the first notebook cell if not already present in `data/`.

---

## Dependencies

- [pynapple](https://github.com/pynapple-org/pynapple) >= 0.11.3 — time series and spike train analysis
- [nemos](https://github.com/flatiroininstitute/nemos) >= 0.2.9 — Poisson GLM with basis functions
- pynwb — NWB file I/O
- numpy, scipy, matplotlib

---

## References

- Huszár, R., et al. (2022). Preconfigured dynamics in the hippocampus are guided by embryonic birthdate and rate of neurogenesis. *Nature Neuroscience*.
- Jammalamadaka, S. R., & Sarma, Y. R. (1988). A correlation coefficient for angular variables. *Statistical Theory and Data Analysis II*.
- Viejo, G., et al. — Pynapple: a toolbox for data analysis in systems neuroscience. *eLife* (2023).
- Borrelli, L., et al. — NeMoS: Neural Modeling Software for systems neuroscience.

---

## Author

**José Miranda** — Biomedical Engineer & Neurotech Researcher  
[github.com/josemmiranda04](https://github.com/josemmiranda04) · [josemiguelmiranda.33@gmail.com](mailto:josemiguelmiranda.33@gmail.com)
