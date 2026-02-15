# Code Repository: Predicting Enforced Disappearances

This repository contains the code for the paper:

**"Enforced Disappearances are Institutionally-Driven: Evidence from Machine Learning as Theory Testing"**

Published in [Journal Name], 2026.

## Overview

This code predicts enforced disappearances in armed conflict using LSTM models with temporal sequences. The key finding is that network structure features provide no predictive value beyond simple event-based features, suggesting disappearances are institutionally-driven phenomena rather than actor network dynamics.

## Repository Structure

```
publication_code/
├── README.md                      # This file
├── requirements.txt               # Python dependencies
├── data_prep.py                   # Data loading and preprocessing
├── models.py                      # LSTM model architecture
├── train.py                       # Training script for experiments
├── evaluate.py                    # Evaluation metrics and analysis
├── run_ablations.py               # Reproduce all ablation studies
├── create_figures.py              # Generate paper figures
├── verify_statistics.py           # Verify paper statistics
└── example_usage.ipynb            # Jupyter notebook example

results/                           # Output directory (created automatically)
├── models/                        # Saved model checkpoints
├── figures/                       # Generated figures
└── ablation_results.txt           # Detailed ablation results
```

## Requirements

- Python 3.8+
- PyTorch 1.13+
- NumPy, Pandas, Scikit-learn
- NetworkX (for network feature computation)
- Matplotlib, Seaborn (for figures)

Install all dependencies:
```bash
pip install -r requirements.txt
```

## Data

**Note**: The ACLED conflict event data used in this paper is **not included** in this repository due to redistribution restrictions.

To reproduce the results:
1. Download ACLED data for Nigeria, Mexico, and Myanmar (2018-2024) from: https://acleddata.com/
2. Place the CSV file in: `../data/ACLED_Data_[date]_Nigeria_Mexico_Myanmar.csv`
3. Update the file path in `data_prep.py` if needed

## Quick Start

### 1. Verify Data Statistics

First, verify that your ACLED data matches the paper statistics:

```bash
python verify_statistics.py
```

Expected output:
- Total events: 202,347
- Disappearances: 5,959 (2.9%)
- Arrests: 6,913
- Admin1 regions: 87 (Nigeria: 37, Mexico: 32, Myanmar: 18)

### 2. Run Single Experiment

Train the recommended model (events-only, 4 features):

```bash
python train.py --config events_only --seed 42
```

### 3. Reproduce All Ablations

Run all 9 feature configurations × 3 seeds = 27 experiments:

```bash
python run_ablations.py
```

This will take several hours. Results saved to `results/ablation_results.txt`.

### 4. Generate Paper Figures

Create all figures from the paper:

```bash
python create_figures.py
```

Figures saved to `results/figures/`:
- `figure1_time_series.png` - Temporal distribution of disappearances
- `figure2_ablation_results.png` - AUPRC by feature configuration
- `figure3_pr_curves.png` - Precision-recall curves
- `figure4_feature_importance.png` - Feature importance analysis

## Reproducing Paper Results

### Main Results (Table 1)

Expected AUPRC scores on test set (2023-2024):

| Configuration | Features | AUPRC | Std |
|--------------|----------|-------|-----|
| **Events Only (Recommended)** | 4 | **0.745** | 0.006 |
| Full Model | 16 | 0.741 | 0.004 |
| Events + Structure | 8 | 0.738 | 0.003 |
| Events + Centrality | 7 | 0.742 | 0.005 |
| Events + Clustering | 7 | 0.743 | 0.004 |
| Events + Weights | 6 | 0.744 | 0.003 |
| Structure Only | 12 | 0.706 | 0.009 |
| Network Only (no past disapp) | 15 | 0.663 | 0.007 |
| Events Only (no past disapp) | 3 | **0.666** | 0.005 |

Random baseline: **0.483** (test set prevalence)

### Ablation Study Interpretation

1. **Network features add no value**: Full Model (16 features) gets 0.741 vs Events Only (4 features) gets 0.745
2. **Disappearances are predictable without history**: Removing past disappearances drops AUPRC from 0.745 to 0.666 (10.1% contribution)
3. **Network-only features fail**: Structure Only gets 0.706, barely above baseline

## Model Architecture

**LSTM Configuration:**
- Input: Sequences of 6 months × 16 features (or subset)
- LSTM: 64 hidden units, 2 layers, dropout=0.3
- Output: Binary prediction (disappearance next month?)
- Loss: Binary cross-entropy with class weights (1.65:1)
- Optimizer: Adam, lr=0.001
- Training: Max 100 epochs, early stopping (patience=15)

**Features:**

*Event features (4):*
1. `arrests` - Count of arrest events
2. `violence` - Count of battles, explosions, violence against civilians
3. `disappearances` - Count of past disappearances
4. `fatalities` - Total fatalities

*Network structure features (12):*
5. `num_actors` - Number of unique actors
6. `num_edges` - Co-occurrence network edges
7. `density` - Network density
8. `avg_degree` - Average node degree
9. `max_degree` - Maximum node degree
10. `num_components` - Connected components
11. `largest_component_size` - Largest component size
12. `avg_clustering` - Average clustering coefficient
13. `transitivity` - Global clustering coefficient
14. `avg_edge_weight` - Average co-occurrence count
15. `max_edge_weight` - Maximum co-occurrence count
16. `degree_centralization` - Degree centralization

## Temporal Split (Critical for Valid Results)

**Do NOT use random splits!** The paper uses strict temporal validation:

- **Train**: 2018-2022 (first 70% of time period)
- **Test**: 2023-2024 (last 30% of time period)
- **No temporal leakage**: Latest train month (2022-12) < Earliest test month (2023-01)

This ensures the model is evaluated on truly future data.

## Citation

If you use this code, please cite:

```bibtex
@article{christodoulou2026disappearances,
  title={Enforced Disappearances are Institutionally-Driven: Evidence from Machine Learning as Theory Testing},
  author={Christodoulou, Christos and [Co-authors]},
  journal={[Journal Name]},
  year={2026},
  volume={XX},
  pages={XXX--XXX}
}
```

## License

This code is released under the MIT License. See LICENSE file for details.

The ACLED data is subject to ACLED's terms of use: https://acleddata.com/terms-of-use/

## Contact

For questions about the code or paper:
- Email: [your email]
- GitHub Issues: [repository URL]

## Acknowledgments

This research uses data from the Armed Conflict Location & Event Data Project (ACLED): https://acleddata.com/

## Reproducibility Notes

**Random Seeds**: All experiments use seeds 42, 123, 456 for reproducibility.

**Hardware**: Experiments run on CPU (no GPU required). Each experiment takes ~5-10 minutes.

**Versions**: Tested with PyTorch 1.13.0, NumPy 1.23.0, Pandas 1.5.0

**Known Issues**:
- Small variance across seeds (<1 point AUPRC) is expected due to random initialization
- Very rare convergence failures (<1% of runs) - just re-run with different seed

## Additional Resources

- Paper preprint: [ArXiv URL]
- Supplementary materials: [URL]
- Extended results: See `results/ablation_results.txt` for detailed metrics
