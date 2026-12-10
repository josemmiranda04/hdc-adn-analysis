# Head-Direction Cell Analysis in the Anterodorsal Thalamus (ADn)

Analysis of head-direction (HD) cell activity in the anterodorsal thalamus of freely moving mice, using [Pynapple](https://github.com/pynapple-org/pynapple) and [NeMoS](https://github.com/flatironinstitute/nemos). The project characterizes HD cell selectivity and representational stability, and tests Bayesian decoding across behavioral states.

---

## Biological Question

The anterodorsal thalamus is a core node of the head-direction system — a network that acts as an internal compass, encoding the animal's current heading in allocentric space. This analysis asks:

1. Are ADn neurons well-tuned for head direction, and how selective are they?
2. Is the preferred direction of each cell stable across a recording session?
3. Can a Poisson GLM predict spiking activity from head angle alone?
4. Does the HD representation persist during REM sleep, when no sensory input about head position is available?

---

## Dataset

**Mouse32-140822** — publicly available via the [Peyrache, Lacroix, Petersen & Buzsáki (2015), Nature Neuroscience](https://dandiarchive.org/) dataset on DANDI Archive.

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
| Encoding model | Poisson GLM, cos(HD)/sin(HD) features (NeMoS) | `nemos` |
| Decoding | Bayesian decoding across behavioral states | `nap.decode_bayes` |
| Statistical controls | Circular time-shift shuffles for GLM and decoding | custom |

---

## Results

### 1. Tuning Curves
Of the 31 ADn units recorded, the 15 with the highest mutual information with head direction (up to 34.5 bits/s) were selected. Their tuning curves show clear, narrow peaks at a single preferred angle, the classical signature of head-direction cells.

![Tuning curves](figures/01_tuning_curves_adn.png)

### 2. Representational Stability
Preferred directions are stable across the session: the circular-circular correlation between the first and second halves of wake is r = 0.995 (p < 0.0002, 5000 permutations).

![Stability scatter](figures/02_stability_scatter.png)

### 3. GLM Encoding Model (NeMoS)
A Poisson GLM fitted with NeMoS predicts the spiking of the most informative unit (unit 24) from head direction alone. On held-out data (last 20% of the session), McFadden pseudo-R² = 0.558, compared with -0.012 ± 0.040 under a circular time-shift control (z = 14.4, 50 shifts, p < 0.02).

![GLM fit](figures/03_glm_fit.png)

### 4. Bayesian decoding across behavioral states
*Analysis in progress.*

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
- [nemos](https://github.com/flatironinstitute/nemos) >= 0.2.9 — Poisson GLM with basis functions
- pynwb — NWB file I/O
- numpy, scipy, matplotlib

---

## References

- Peyrache, A., Lacroix, M. M., Petersen, P. C., & Buzsáki, G. (2015). Internally organized mechanisms of the head direction sense. *Nature Neuroscience*.
- Viejo, G., et al. (2023). Pynapple, a toolbox for data analysis in neuroscience. *eLife*, 12, e85786.
- NeMoS: cite via its software DOI, [10.5281/zenodo.17553286](https://doi.org/10.5281/zenodo.17553286).

---

## Author

**José Miranda** — Biomedical Engineer & Neurotech Researcher  
[github.com/josemmiranda04](https://github.com/josemmiranda04) · [josemiguelmiranda.33@gmail.com](mailto:josemiguelmiranda.33@gmail.com)
