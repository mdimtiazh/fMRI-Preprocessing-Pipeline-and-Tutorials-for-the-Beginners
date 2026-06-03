# MRI Processing Pipeline: DICOM/NIfTI → Transformer

A 7-notebook tutorial series for neuroscientists transitioning from FSL to Python/PyTorch.

## Notebooks

| # | Topic | FSL Equivalent | Key Library |
|---|-------|---------------|-------------|
| 01 | Load DICOM / NIfTI | `fslinfo`, `fslhd` | nibabel, pydicom, SimpleITK |
| 02 | Skull Stripping | `bet` | HD-BET, ANTsPy |
| 03 | Bias Field Correction | `fast -B` | SimpleITK (N4ITK), ANTsPy |
| 04 | Registration to MNI | `flirt`, `fnirt` | ANTsPy (SyN) |
| 05 | Intensity Normalization | `fslmaths` | TorchIO, scikit-image |
| 06 | Data Augmentation | — | TorchIO |
| 07 | Patchification → ViT | — | PyTorch, einops |

## Quick Start (Google Colab)

1. Open any notebook in Google Colab
2. Set runtime to GPU (Runtime → Change runtime type → T4 GPU)
3. Run cell by cell

## Install All Dependencies

```bash
pip install nibabel pydicom SimpleITK antspyx torchio \
            hd-bet torch einops matplotlib scipy scikit-image
```

## Pipeline Summary

```
DICOM (.dcm) ─┐
               ├─► NIfTI (.nii.gz)  →  Skull strip  →  N4 Bias correct
NIfTI (.nii) ─┘
                   →  Register to MNI152  →  Z-score normalize
                   →  Augment (train only)
                   →  Tensor [B, 1, 192, 192, 192]
                   →  Patchify → 1728 tokens [B, N, d_model]
                   →  3D ViT → Logits [B, num_classes]
```

## Recommended Order

Run notebooks 01 → 07 in order. Each notebook saves its output for the next.
