# Code Structure Documentation

This document explains the purpose of each file and how they work together.

## Core Files

### 1. `data_prep.py` (16 KB)
**Purpose**: Load and preprocess ACLED data for model training.

**Key Functions**:
- `load_acled_data(filepath)` - Load ACLED CSV and create event indicators
- `create_monthly_aggregation_with_networks(df)` - Aggregate events to region-month level
- `compute_network_features(actors, events_df)` - Calculate 12 network structure metrics
- `create_temporal_sequences(monthly_df)` - Create 6-month sliding windows for LSTM
- `temporal_split(X, y, month_targets)` - Split by time (2018-2022 train, 2023-2024 test)
- `normalize_sequences(X_train, X_test)` - Standardize features (fit on train only)

**Input**: ACLED CSV file (202,347 events)
**Output**:
- `X_train`: [4,258 sequences, 6 months, 16 features]
- `X_test`: [2,035 sequences, 6 months, 16 features]
- `y_train`, `y_test`: Binary labels (disappearance next month?)

**Features Created**:
- Event features (4): arrests, violence, disappearances, fatalities
- Network features (12): density, centralization, clustering, etc.

---

### 2. `models.py` (10 KB)
**Purpose**: Define LSTM model architecture.

**Key Components**:
- `DisappearanceLSTM` class - Main model
  - 2-layer LSTM with 64 hidden units
  - Dropout (0.3) for regularization
  - Fully connected layer for binary classification
  - Sigmoid activation for probability output

**Model Architecture**:
```
Input: [batch_size, 6 months, features]
  ↓
LSTM Layer 1 (64 units, dropout=0.3)
  ↓
LSTM Layer 2 (64 units, dropout=0.3)
  ↓
Take last timestep
  ↓
Fully Connected (64 → 1)
  ↓
Sigmoid
  ↓
Output: [batch_size, 1] (probability)
```

**Training Configuration**:
- Loss: Binary cross-entropy with class weights (1.65:1 for imbalance)
- Optimizer: Adam (lr=0.001)
- Batch size: 32
- Max epochs: 100
- Early stopping: patience=15, monitor validation AUPRC

---

### 3. `train.py` (8.4 KB)
**Purpose**: Training script for single experiment.

**Usage**:
```bash
python train.py --config events_only --seed 42
```

**Command-line Arguments**:
- `--config`: Feature configuration (events_only, full, structure_only, etc.)
- `--seed`: Random seed for reproducibility
- `--epochs`: Maximum training epochs (default: 100)
- `--batch_size`: Batch size (default: 32)
- `--lr`: Learning rate (default: 0.001)
- `--save_model`: Path to save trained model

**What it does**:
1. Load and preprocess data
2. Initialize model with specified configuration
3. Train with early stopping
4. Evaluate on test set
5. Print results and save model (optional)

**Output**:
- Test AUPRC score
- Saved model checkpoint (if --save_model specified)
- Training logs

---

### 4. `run_ablations.py` (13 KB)
**Purpose**: Run all 9 feature configurations × 3 seeds = 27 experiments.

**Usage**:
```bash
python run_ablations.py
```

**Feature Configurations Tested**:
1. **Events Only** (4 features): arrests, violence, disappearances, fatalities
2. **Full Model** (16 features): all event + network features
3. **Events + Structure** (8 features): events + density, edges, actors, components
4. **Events + Centrality** (7 features): events + degree metrics
5. **Events + Clustering** (7 features): events + clustering coefficients
6. **Events + Weights** (6 features): events + edge weights
7. **Structure Only** (12 features): all network features, no events
8. **Network Only (no past disapp)** (15 features): all except past disappearances
9. **Events Only (no past disapp)** (3 features): events without past disappearances

**Seeds**: 42, 123, 456

**Output**:
- `results/ablation_results.txt` - Detailed results for all 27 experiments
- Mean and std of AUPRC for each configuration
- Comparison table matching paper Table 1

**Runtime**: ~2-3 hours for all experiments

---

### 5. `evaluate.py` (NEW - 9 KB)
**Purpose**: Evaluation metrics and visualization utilities.

**Key Functions**:
- `evaluate_model(model, X_test, y_test)` - Comprehensive evaluation
  - Returns: AUPRC, AUROC, accuracy, precision, recall, F1, confusion matrix
  - Computes improvement over baseline

- `plot_precision_recall_curve(y_true, y_pred)` - PR curve visualization
- `plot_roc_curve(y_true, y_pred)` - ROC curve visualization
- `plot_calibration_curve(y_true, y_pred)` - Probability calibration
- `compare_models(results)` - Side-by-side model comparison

**Usage**:
```python
from evaluate import evaluate_model, plot_precision_recall_curve

metrics = evaluate_model(model, X_test, y_test, verbose=True)
plot_precision_recall_curve(y_test, predictions, save_path='pr_curve.png')
```

---

### 6. `create_figures.py` (24 KB)
**Purpose**: Generate all figures from the paper.

**Usage**:
```bash
python create_figures.py
```

**Figures Created**:
1. **Figure 1**: Time series of disappearances by country (2018-2024)
2. **Figure 2**: Ablation study results (AUPRC by configuration)
3. **Figure 3**: Precision-recall curves for main models
4. **Figure 4**: Feature importance analysis
5. **Pipeline diagram**: End-to-end methodology flowchart

**Output Directory**: `results/figures/`

**Requirements**:
- Trained models (or uses pre-saved predictions)
- ACLED data for time series
- Ablation results from `run_ablations.py`

---

### 7. `verify_statistics.py` (9.8 KB)
**Purpose**: Verify all numerical claims in the paper against actual data.

**Usage**:
```bash
python verify_statistics.py
```

**What it checks**:
1. Data timeframe (2018-2024)
2. Total events (202,347)
3. Disappearances (5,959 = 2.9%)
4. Arrests (6,913)
5. Admin1 regions (87: Nigeria 37, Mexico 32, Myanmar 18)
6. Random baseline AUPRC (should be 0.483, not 0.354!)
7. Total fatalities (197,817)

**Output**:
- ✅ or ❌ for each statistic
- Detailed breakdown by country
- Warnings if paper claims don't match data

**Use Case**: Run before submission to ensure all numbers are accurate!

---

## Supporting Files

### `requirements.txt`
Lists all Python package dependencies with versions.

### `README.md`
Main documentation:
- Installation instructions
- Quick start guide
- Expected results
- Citation information

### `STRUCTURE.md` (this file)
Detailed documentation of code organization.

---

## Data Flow

```
ACLED CSV (202,347 events)
  ↓
[data_prep.py: load_acled_data]
  ↓
Event-level indicators
  ↓
[data_prep.py: create_monthly_aggregation_with_networks]
  ↓
Region-month aggregation (6,815 region-months)
  + network features
  ↓
[data_prep.py: create_temporal_sequences]
  ↓
Temporal sequences (6,293 sequences)
[6 months × 16 features → predict month 7]
  ↓
[data_prep.py: temporal_split]
  ↓
Train: 4,258 sequences (2018-2022, 37.3% positive)
Test:  2,035 sequences (2023-2024, 48.3% positive)
  ↓
[data_prep.py: normalize_sequences]
  ↓
Normalized train/test sets
  ↓
[train.py or run_ablations.py]
  ↓
Trained models
  ↓
[evaluate.py]
  ↓
Performance metrics & figures
```

---

## Typical Workflow

### 1. First-Time Setup
```bash
# Install dependencies
pip install -r requirements.txt

# Verify data
python verify_statistics.py

# Should show all ✅
```

### 2. Run Single Experiment
```bash
# Train recommended model (Events Only)
python train.py --config events_only --seed 42 --save_model models/events_only.pt

# Expected: AUPRC ~0.745
```

### 3. Reproduce All Results
```bash
# Run all ablations (takes 2-3 hours)
python run_ablations.py

# Expected output: results/ablation_results.txt
```

### 4. Generate Figures
```bash
# Create all paper figures
python create_figures.py

# Output: results/figures/*.png
```

### 5. Custom Analysis
```python
# Interactive exploration
from data_prep import *
from models import DisappearanceLSTM
from evaluate import *

# Load data
df = load_acled_data('../data/ACLED_Data.csv')
monthly = create_monthly_aggregation_with_networks(df)
X, y, region_ids, regions, months = create_temporal_sequences(monthly)

# Train custom model
model = DisappearanceLSTM(input_size=4)  # Events only
# ... training code ...

# Evaluate
metrics = evaluate_model(model, X_test, y_test)
plot_precision_recall_curve(y_test, predictions)
```

---

## Feature Configurations (Detailed)

### Config 1: Events Only (Recommended) ✅
**Features (4)**: arrests, violence, disappearances, fatalities
**AUPRC**: 0.745 ± 0.006
**Why best**: Maximum predictive power with minimal complexity

### Config 2: Full Model
**Features (16)**: All event + network features
**AUPRC**: 0.741 ± 0.004
**Finding**: Adding 12 network features provides NO improvement (-0.4 points)

### Config 3: Events + Structure
**Features (8)**: events + density, num_edges, num_actors, num_components
**AUPRC**: 0.738 ± 0.003

### Config 4: Events + Centrality
**Features (7)**: events + avg_degree, max_degree, degree_centralization
**AUPRC**: 0.742 ± 0.005

### Config 5: Events + Clustering
**Features (7)**: events + avg_clustering, transitivity, largest_component_size
**AUPRC**: 0.743 ± 0.004

### Config 6: Events + Weights
**Features (6)**: events + avg_edge_weight, max_edge_weight
**AUPRC**: 0.744 ± 0.003

### Config 7: Structure Only
**Features (12)**: All network features, NO event features
**AUPRC**: 0.706 ± 0.009
**Finding**: Network features alone perform poorly (barely above baseline 0.483)

### Config 8: Network Only (no past disappearances)
**Features (15)**: All features except past disappearances
**AUPRC**: 0.663 ± 0.007

### Config 9: Events Only (no past disappearances)
**Features (3)**: arrests, violence, fatalities
**AUPRC**: 0.666 ± 0.005
**Finding**: Can predict NEW outbreaks! (10.1% drop from 0.745)

---

## Key Implementation Details

### Temporal Validation (Critical!)
- **Train**: 2018-01 to 2022-12 (first 70% of time period)
- **Test**: 2023-01 to 2024-12 (last 30% of time period)
- **NO random split** - would cause data leakage!
- **Strict ordering**: Latest train month < Earliest test month

### Class Imbalance Handling
- Test set: 48.3% positive (983/2035 sequences)
- Class weights: 1.65:1 ratio (more weight on rare positives)
- Metric: AUPRC (not accuracy!) - appropriate for imbalanced data
- Random baseline: 0.483 (not 0.5!)

### Sequence Construction
- **Lookback**: 6 months of history
- **Target**: Binary (disappearance in month 7?)
- **Sliding window**: Each region contributes multiple sequences
- **Example**: Nigeria-Lagos has sequences for 2018-07, 2018-08, ..., 2024-06

### Network Features
- **Nodes**: Actors appearing in region-month
- **Edges**: Co-occurrence in same event
- **Weights**: Number of co-occurrences
- **Metrics**: 12 graph-theoretic measures
- **Finding**: All 12 provide ZERO predictive value!

---

## Reproducibility Checklist

Before claiming results are reproduced, verify:

- [ ] Data loaded correctly (202,347 events)
- [ ] Disappearances count = 5,959 (2.9%)
- [ ] Train/test split is temporal (not random!)
- [ ] Test set has 2,035 sequences (48.3% positive)
- [ ] Random baseline = 0.483 (not 0.354!)
- [ ] Events Only AUPRC ≈ 0.745 (within ±0.01)
- [ ] Full Model AUPRC ≈ 0.741 (NOT better than Events Only)
- [ ] Structure Only AUPRC ≈ 0.706 (network features alone fail)
- [ ] All 3 seeds run (42, 123, 456)
- [ ] Standard deviation across seeds < 0.01

---

## Common Issues & Debugging

### Issue 1: "AUPRC much lower than expected"
**Check**:
- Are you using temporal split? (not random split)
- Is test set 2023-2024? (should be 2,035 sequences)
- Did you normalize features? (fit on train, apply to test)
- Correct class weights? (1.65:1 ratio)

### Issue 2: "Network features improve performance"
**Check**:
- Are you using the correct feature indices?
- Did you accidentally include past disappearances in "Structure Only"?
- Run with multiple seeds - single seed might be lucky

### Issue 3: "Can't reproduce exact numbers"
**Expected**:
- Small variance (< 1 AUPRC point) is normal across seeds
- PyTorch versions might differ slightly
- Hardware (CPU vs GPU) can cause minor differences
- As long as results are within ±0.01, it's fine!

### Issue 4: "Code runs too slowly"
**Solutions**:
- Use smaller batch size (16 instead of 32)
- Reduce max epochs (50 instead of 100)
- Run on GPU if available (add `.cuda()` calls)
- Network feature computation is slowest - disable for quick tests

---

## Contact & Support

**Issues**: Open GitHub issue with:
1. Python version
2. Package versions (`pip freeze`)
3. Command you ran
4. Error message or unexpected output
5. Expected vs actual AUPRC scores

**Questions**: Email [your email] or open discussion on GitHub

**Contributions**: Pull requests welcome! Please include tests and documentation.

---

Last updated: 2026-02-12
