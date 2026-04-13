# Error Detection in Dependency Treebanks Using Parse Trees

This repository contains the implementation for the project **"Error Detection in Dependency Treebanks Using Parse Trees"**. The project aims to automatically detect annotation errors in dependency treebanks by comparing traditional rule-based and statistical anomaly detection techniques against an innovative hybrid approach based on graph theory and linguistic audits.

## Overview
Dependency treebanks represent sentences as trees of grammatical relations. However, large corpora often contain annotation errors. This project implements three different methods to identify these errors:

1. **Agarwal et al. (Paper 1)**: Identifies errors via root count inconsistencies (e.g., verifying that a sentence has exactly one root).
2. **Wagner (Paper 2)**: Detects statistical anomalies in dependency structures, specifically using arc distance thresholds.
3. **Our Hybrid Innovation**: Combines Graph Theory (Directed Acyclic Graph properties) with a Linguistic Audit. 
    *   **Structural Audit**: Detects cyclic dependencies using `NetworkX`.
    *   **Baseline Audit**: Incorporates classical root checks.
    *   **Linguistic Audit**: Uses POS-to-Dependency validation (e.g., punctuation marks acting as head nodes).

## Dataset
*   **Corpus**: Universal Dependencies Hindi-HDTB dataset (`hi_hdtb-ud-test.conllu`).

## Code Structure & Dependencies
The core implementation and evaluation are written in Python and provided in `nlp.ipynb`.

### Prerequisites
*   `pyconll`: For parsing CoNLL-U format data.
*   `networkx`: For graph-theoretic structural audits.
*   `spacy`: For linguistic features and POS tagging (uses the `xx_sent_ud_sm` model).
*   `scikit-learn`: For calculating evaluation metrics (`precision`, `recall`, `f1_score`).
*   `matplotlib`: For visualizing comparative evaluation results.

You can install all dependencies via:
```bash
pip install pyconll networkx spacy matplotlib scikit-learn
python -m spacy download xx_sent_ud_sm
```

## Methodology
The test setup injects specific errors (Root Violations and Structural Cycles) into the dataset to establish a ground truth. Precision, recall, and F1-score are calculated for each detection method.

### Evaluation Results (F1-score)
*   **Agarwal et al.**: ~0.72
*   **Wagner**: ~0.35
*   **Hybrid Innovation**: ~1.00

The visualization step generates a comparative evaluation matrix to clearly depict the precision, recall, and F1-scores across all three techniques.
