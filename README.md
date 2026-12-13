# Magnetic Tile Surface Defect Segmentation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-52677C?style=for-the-badge)
![Deep Learning](https://img.shields.io/badge/Deep_Learning-6741A5?style=for-the-badge)

![Publication](https://img.shields.io/badge/TELKOMNIKA-Accepted-success)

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


## Reproducibility

To ensure a fair and reproducible comparison of the four
U-Net architectures, all experiments were conducted under
a controlled experimental protocol with consistent data
partitioning, training configurations, and evaluation
procedures.

### Data Partitioning and Preprocessing

- Dataset: Magnetic Tile Surface Defects
- Total number of images: 1,126
- Training set: 786 images
- Validation set: 166 images
- Test set: 174 images
- Fixed stratified split seed: 1234
- Input image size: 256 × 256 × 3
- Pixel normalization: [0, 1]
- Identical data partitions across all architectures and runs

For ResNet34 U-Net, inputs were rescaled to [0, 255]
according to the adopted model configuration.

Data augmentation was applied exclusively to the training
subset using horizontal and vertical flips, rotations by
multiples of 90 degrees, and brightness scaling within
the range [0.8, 1.2].

### Experimental Configuration

| Parameter | Configuration |
|---|---|
| Random seeds | 42, 52, 62, 72, 82 |
| Number of architectures | 4 |
| Total training runs | 20 |
| Maximum epochs | 100 |
| Optimizer | Adam |
| Initial learning rate | 1e-4 |
| Loss function | Tversky Loss |
| Tversky alpha | 0.3 |
| Tversky beta | 0.7 |
| Batch size | 16 (8 for U-Net++) |
| Early stopping patience | 10 |
| Learning rate scheduler | ReduceLROnPlateau |
| LR reduction factor | 0.1 |
| LR scheduler patience | 5 |
| Minimum learning rate | 1e-7 |
| Segmentation threshold | 0.5 |
| Framework | TensorFlow 2.20 / Keras |
| GPU | NVIDIA Tesla T4 (16 GB) |

Python, NumPy, and TensorFlow random number generators
were initialized at the beginning of each training run.
The best model weights were restored according to the
validation loss.

### Evaluation Protocol

All architectures were evaluated using the same fixed
test set, consisting of:

- 30 defective images
- 144 defect-free images

Dice coefficient and Intersection over Union (IoU) were
calculated separately for defective images. The
correct-empty rate and its complementary false-alarm
rate were used to evaluate defect-free images.

Experimental results were reported as mean ± standard
deviation across five independent training runs,
together with 95% confidence intervals.

Statistical comparisons included:

- Paired sign-flip permutation tests
  (10,000 permutations; seed 12345)
- Paired t-tests
- Wilcoxon signed-rank tests
- Holm correction for multiple comparisons

Computational efficiency was evaluated using model
parameter counts, FLOPs, and forward-pass inference
latency. Inference measurements were performed on the
same GPU with a batch size of 1, using 50 warm-up
iterations followed by 300 repetitions.

## Visual Results and Model Architectures

The figures and tables below are supplied manuscript illustrations. Qualitative examples and training curves are presented as supplied; they are not newly generated benchmark results.

### Dataset Examples

![Dataset samples and ground-truth masks (Figure 1).](results/figures/dataset/dataset_samples.png)

*Dataset samples and ground-truth masks (Figure 1).*

### Model Architectures

![U-Net architecture (Figure 2; reference [22] in the manuscript).](results/figures/architectures/unet.png)

*U-Net architecture (Figure 2; reference [22] in the manuscript).*

![Attention U-Net architecture (Figure 3; reference [24]).](results/figures/architectures/attention_unet.png)

*Attention U-Net architecture (Figure 3; reference [24]).*

![ResNet34-based U-Net architecture (Figure 4; reference [25]).](results/figures/architectures/resnet34_unet.png)

*ResNet34-based U-Net architecture (Figure 4; reference [25]).*

![U-Net++ architecture (Figure 5; reference [28]).](results/figures/architectures/unet_plus_plus.png)

*U-Net++ architecture (Figure 5; reference [28]).*

Architecture reference numbers refer to the associated manuscript bibliography.

### Quantitative Test Results

![Defective and defect-free test results (Tables 4 and 5).](results/figures/tables/defective_and_defect_free_results.png)

*Defective and defect-free test results (Tables 4 and 5).*

![Results on all 174 test images (Table 6).](results/figures/tables/all_test_results.png)

*Results on all 174 test images (Table 6).*

### Qualitative Predictions and Training Curves

#### U-Net

![U-Net qualitative predictions (Figure 6; displayed threshold: 0.7).](results/figures/predictions/unet.png)

*U-Net qualitative predictions (Figure 6; displayed threshold: 0.7).*

![U-Net training and validation curves (Figure 7).](results/figures/curves/unet.png)

*U-Net training and validation curves (Figure 7).*

#### Attention U-Net

![Attention U-Net qualitative predictions (Figure 8).](results/figures/predictions/attention_unet.png)

*Attention U-Net qualitative predictions (Figure 8).*

![Attention U-Net training and validation curves (Figure 9).](results/figures/curves/attention_unet.png)

*Attention U-Net training and validation curves (Figure 9).*

#### ResNet34 U-Net

![ResNet34 U-Net qualitative predictions (Figure 10).](results/figures/predictions/resnet34_unet.png)

*ResNet34 U-Net qualitative predictions (Figure 10).*

![ResNet34 U-Net training and validation curves (Figure 11).](results/figures/curves/resnet34_unet.png)

*ResNet34 U-Net training and validation curves (Figure 11).*

#### U-Net++

![U-Net++ qualitative predictions (Figure 12).](results/figures/predictions/unet_plus_plus.png)

*U-Net++ qualitative predictions (Figure 12).*

![U-Net++ training and validation curves (Figure 13).](results/figures/curves/unet_plus_plus.png)

*U-Net++ training and validation curves (Figure 13).*

### Cross-model Qualitative Comparison

![Qualitative comparison of all four architectures (Figure 14).](results/figures/predictions/model_comparison.png)

*Qualitative comparison of all four architectures (Figure 14).*

### Computational Efficiency

![Computational cost comparison (Table 9).](results/figures/tables/computational_cost.png)

*Computational cost comparison (Table 9).*

### Interpretation Note

The displayed U-Net qualitative example uses a threshold of 0.7. This illustration should not be assumed to use the same threshold as the quantitative benchmark. The provenance of the supplied training curves has not been independently verified.

### Reproducibility Considerations

The experimental protocol was designed to support
consistent and transparent comparisons rather than
architecture-specific hyperparameter optimization.

ResNet34 U-Net used an ImageNet-pretrained encoder,
whereas the remaining architectures were trained from
scratch. U-Net++ used a smaller batch size due to
GPU memory constraints.

These differences should be considered when
interpreting the comparative results.

The original dataset is publicly available on Kaggle:

[Magnetic Tile Surface Defects Dataset](https://www.kaggle.com/datasets/alex000kim/magnetic-tile-surface-defects)

The original data split file lists and training
configurations are available from the corresponding
author upon reasonable request.

The reported results correspond to the experimental
findings presented in the associated research article.
Exact numerical reproduction may depend on software
versions, hardware configurations, and GPU operations.


## My Contributions

- Literature review on deep learning-based image segmentation.
- Dataset preparation and image preprocessing.
- Implementation of U-Net-based segmentation architectures.
- Model training and hyperparameter configuration.
- Evaluation using Dice coefficient and IoU metrics.
- Comparative analysis of segmentation performance.
- Visualization and interpretation of experimental results.
- Research manuscript preparation and revision.

## Research publication
Beyza Demirkoparan, Mustafa Yasin Erten, Hüseyin Aydilek. *Deep learning-based segmentation of magnetic tile surface defects: a controlled benchmark of U-Net variants*. TELKOMNIKA — accepted for publication (author-reported status). Final bibliographic details pending.

## Sharing and attribution
Research is co-authored. Keep this repository private until co-author and publisher sharing permissions are confirmed. No software license has been assigned. Dataset rights remain with the original provider.
