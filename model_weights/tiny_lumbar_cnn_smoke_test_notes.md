# TinyLumbarCNN Smoke Test Notes

## Purpose

Validate the end-to-end RSNA lumbar MRI training pipeline.

This model is not intended for diagnostic use. Its purpose is to confirm that the workflow can load DICOM images, preprocess slices, train a small CNN, save weights, reload those weights, run inference, and export validation outputs.

## Dataset

- Source: RSNA 2024 Lumbar Spine Degenerative Classification dataset
- Subset: 200 selected studies
- Target: binary spinal canal stenosis screening target
- Label rule:
  - Normal/Mild → 0
  - Moderate or Severe at any lumbar level → 1

## Model

- Model name: TinyLumbarCNN
- Artifact: tiny_lumbar_cnn_smoke_test.pth
- Input: individual grayscale DICOM slice resized to 224 × 224
- Output: one binary logit per slice
- Training purpose: smoke test / pipeline validation

## Result Summary

The model trained successfully, saved weights successfully, reloaded successfully, and produced validation inference outputs.

Initial inference showed limited learning behavior: the model predicted only the negative class, with mean positive probability around 0.41. This is expected for a tiny CNN trained briefly on noisy slice-level labels.

## Limitations

This model is not clinically meaningful and should not be interpreted as a diagnostic tool.

The current approach assigns study-level labels to individual slices, which introduces label noise because not every slice from a positive study visibly contains the relevant pathology.

## Conclusion

Pipeline verified. Ready for improved dataset construction, longer training runs, study-level aggregation, and stronger model architectures.