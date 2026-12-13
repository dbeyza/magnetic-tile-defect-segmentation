# Magnetic Tile Surface Defect Segmentation

**Controlled benchmark of four U-Net variants for industrial visual inspection.**

Python · TensorFlow / Keras · Computer Vision · Semantic Segmentation

## Overview
This research compares U-Net, Attention U-Net, ImageNet-pretrained ResNet34 U-Net and U-Net++ on magnetic tile surface images. The objective is pixel-level localization of cracks, breaks and fray defects while minimizing false alarms on defect-free tiles.

## Dataset and protocol
- [Magnetic Tile Surface Defects (Kaggle)](https://www.kaggle.com/datasets/alex000kim/magnetic-tile-surface-defects)
- 1,126 images; 786 training, 166 validation, 174 test (30 defective, 144 defect-free).
- Fixed class-stratified split (seed 1234); 256 × 256 × 3 inputs.
- Five training seeds: 42, 52, 62, 72, 82; Adam, learning rate 1e-4; maximum 100 epochs.
- Tversky loss (alpha 0.3, beta 0.7); batch size 16, except U-Net++ (8); threshold 0.5.
- Training-only flips, 90-degree rotations and brightness augmentation.

## Reported research results
Mean ± SD across five seeds, transcribed from the accepted manuscript (Tables 4 and 7); not newly reproduced by this repository.

| Model | Defective Dice | Defective IoU | Correct-empty rate | Inference (ms/image) |
|---|---:|---:|---:|---:|
| U-Net | 0.533 ± 0.132 | 0.420 ± 0.120 | 82.9% | 8.62 |
| Attention U-Net | 0.542 ± 0.117 | 0.426 ± 0.114 | 84.7% | 9.20 |
| ResNet34 U-Net | **0.673 ± 0.058** | **0.556 ± 0.052** | **99.0%** | 10.10 |
| U-Net++ | 0.593 ± 0.042 | 0.471 ± 0.044 | 87.5% | 20.23 |

Latency is forward-pass only, measured on an NVIDIA Tesla T4. ResNet34 U-Net performed best under the evaluated protocol; encoder, pretraining and decoder effects cannot be separated. Seed-level evidence is limited. This is not a validated production inspection system.

## Repository structure
- `notebooks/benchmark.ipynb`: cleaned research workflow, including models, training, evaluation and statistical tests.
- `results/manuscript_summary.csv`: manuscript summary, not raw run records.
- `requirements.txt`: initial dependency specification.

## Getting started
1. Download and extract the dataset from Kaggle into `data/magnetic-tile-surface-defects/` (or set `MT_DATA_PATH`). Keep the original MT_* folders and paired JPG/PNG files.
2. Create a Python environment and install dependencies: `python -m pip install -r requirements.txt`.
3. Start Jupyter from the repository root (`jupyter notebook`) and open the notebook. Set `MT_DATA_PATH` and `MT_OUT_DIR` to absolute paths in the first configuration cell or environment before running. The default relative paths are resolved from the kernel working directory.
4. For a diagnostic run, set `os.environ["MT_SMOKE_TEST"] = "1"` before the configuration cell. For the full benchmark leave it unset. Run cells in order. GPU recommended; full training is 20 runs.

## Reproducibility status
The notebook is a curated version of the supplied research code, with outputs and exploratory cells removed. It has been syntax-checked, not executed end-to-end. TensorFlow 2.20 and segmentation-models 1.0.1 are reported in the manuscript; legacy Keras compatibility and exact dependency versions need validation in the original Kaggle environment. The code uses Tversky smoothing 1.0; the manuscript does not specify its numeric loss smoothing value. The original split manifest, weights and raw run records were not supplied. Exact numerical reproduction is therefore not established. The dataset and generated artifacts are excluded from version control.

## Research publication
Beyza Demirkoparan, Mustafa Yasin Erten, Hüseyin Aydilek. *Deep learning-based segmentation of magnetic tile surface defects: a controlled benchmark of U-Net variants*. TELKOMNIKA — accepted for publication (author-reported status). Final bibliographic details pending.

## Sharing and attribution
Research is co-authored. Keep this repository private until co-author and publisher sharing permissions are confirmed. No software license has been assigned. Dataset rights remain with the original provider.
