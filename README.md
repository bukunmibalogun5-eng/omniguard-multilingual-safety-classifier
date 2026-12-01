# OmniGuard Multilingual Safety Classifier

A research project exploring text safety classification using frozen **Qwen2.5-1.5B-Instruct** representations and lightweight MLP classifiers. The project progresses from an English baseline to a multilingual experiment, inspired by the OmniGuard approach.

## Notebooks

- **English Text Safety Classifier:** Trains and evaluates an English safety classifier using the [BeaverTails dataset](https://huggingface.co/datasets/PKU-Alignment/BeaverTails).
- **Multilingual Text Safety Classifier:** Extracts representations from different transformer layers, trains layer-specific classifiers, and compares their development performance.

## Methodology

1. Load and freeze the pretrained Qwen2.5-1.5B-Instruct backbone.
2. Extract hidden-state representations from transformer layers.
3. Apply attention-mask-aware mean pooling to obtain 1,536-dimensional feature vectors.
4. Train an MLP classifier to distinguish between Safe and Unsafe text.
5. Evaluate performance and compare representations across layers.

## Results

### English baseline

Evaluated on a held-out test set of 2,719 examples.

| Metric | Result |
|---|---:|
| Test Accuracy | **82.49%** |
| Macro F1 | 81.92% |
| Safe F1 | 78.71% |
| Unsafe F1 | 85.13% |

### Multilingual experiment

Layer 16 achieved the best development-set performance.

| Metric | Result |
|---|---:|
| Selected Layer | 16 |
| Development Accuracy | **80.54%** |
| Development Macro F1 | **80.53%** |
| Unsafe Recall | 82.18% |

**Evaluation note:** The multilingual results are development-set metrics, not independent test results. The additional unlabelled devtest split was used for exploratory inference; its predictions cannot establish model accuracy.

## Reproducibility

The notebooks document dataset preparation, feature extraction, classifier training and evaluation. Raw datasets and large intermediate feature arrays are not included in this repository. Consult the original dataset sources and licenses before redistribution.

## Limitations

- The English result is based on a held-out test split.
- The multilingual result is based on development-set evaluation.
- Independent evaluation on a labelled multilingual test set is still required.
- Prediction confidence should not be interpreted as model accuracy.

