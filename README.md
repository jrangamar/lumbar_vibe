# Lumbar Vibe

## Overview

Lumbar Vibe is a research-oriented machine learning project built around the RSNA 2024 Lumbar Spine Degenerative Classification dataset.

The project explores the complete workflow required to move from raw lumbar MRI DICOM images to machine-learning experiments, model training, inference, validation, artifact management, and reproducible documentation.

The long-term goal is to develop a series of increasingly capable lumbar MRI research pipelines while documenting the engineering decisions, limitations, and lessons learned at each stage.

---

## Repository Structure

```text
lumbar_vibe/
├── metadata/
├── model_weights/
├── notebooks/
├── notes/
├── outputs/
├── personal_scan/      (gitignored)
└── scripts/
```

### Directory Purpose

| Directory | Purpose |
|------------|------------|
| metadata | Dataset metadata, training indices, manifests, and experiment configuration artifacts |
| model_weights | Saved model checkpoints and associated notes |
| notebooks | Kaggle notebooks and exported notebook versions |
| notes | Project notes, planning documents, and experiment logs |
| outputs | Validation metrics, inference outputs, summaries, and milestone reports |
| personal_scan | Local-only personal MRI case-study data (excluded from Git) |
| scripts | Future standalone utilities and helper scripts |

---

## Current Status

### LV 01 Complete: 200-Study Smoke Test Pipeline

The first completed notebook establishes a fully functioning end-to-end machine learning workflow.

Pipeline stages:

```text
DICOM images
→ preprocessing
→ dataset construction
→ training target creation
→ train/validation split
→ CNN training
→ model serialization
→ inference
→ validation metrics
→ experiment tracking
```

Completed artifacts include:

- Dataset inspection workflow
- Study-level metadata generation
- Reproducible 200-study subset creation
- Binary spinal canal stenosis target engineering
- Train/validation split generation
- Baseline CNN smoke-test training
- Model checkpoint saving
- Inference validation
- Experiment summary generation
- Milestone verification workflow

---

## Development Notes

The LV 01 pipeline was executed successfully on Kaggle and produced the metadata, model weights, inference outputs, validation metrics, and experiment summaries included in this repository.

Following the successful execution, the notebook underwent a documentation and cleanup pass to improve readability, workflow explanations, runtime guidance, and project organization.

Minor documentation revisions made after the successful run have not yet been revalidated through a complete end-to-end execution. A future validation pass is planned during subsequent project development.

---

## Planned Roadmap

### LV 01
**200-Study Smoke Test Pipeline**  
Status: Complete

### LV 02
**Extended Spinal Canal Stenosis Baseline**

Goals:

- Longer training runs
- Improved validation methodology
- Checkpoint comparison
- Training curve analysis
- Better baseline performance

### LV 03
**L5-S1 Focused Classification Experiments**

Goals:

- Level-specific targets
- L5-S1 degeneration analysis
- Target-specific model evaluation

### LV 04
**Left-Sided Narrowing and Stenosis Experiments**

Goals:

- Side-specific prediction targets
- Foraminal narrowing experiments
- Subarticular stenosis experiments

### LV 05
**Personal MRI Case-Study Workflow**

Goals:

- Local-only de-identified MRI processing
- External-case inference workflow
- Comparison against existing radiology findings
- Research and educational analysis only

No outputs from this stage are intended for clinical decision-making.

---

## Important Disclaimer

This repository is intended for educational, research, and portfolio purposes.

Nothing contained within this project should be interpreted as medical advice, medical diagnosis, or a substitute for evaluation by a qualified healthcare professional.

Any personal MRI case studies included in future project stages are intended solely as research exercises and engineering demonstrations.

---

## Dataset

Primary dataset:

RSNA 2024 Lumbar Spine Degenerative Classification Dataset

Dataset ownership, licensing, and usage remain subject to the original competition and dataset terms.