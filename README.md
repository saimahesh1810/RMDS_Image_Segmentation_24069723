# RMDS_Image_Segmentation_24069723
# Semantic Segmentation Using Deep Learning

## Overview
This project explores semantic segmentation using deep learning to identify four object classes: **Person, Car, Chair and Clock**, alongside Background.

The project compares SegFormer and U-Net architectures and investigates the impact of class weighting and data augmentation on segmentation performance.

## Models & Experiments
- **Experiment 1:** SegFormer MiT-B0 baseline.
- **Experiment 2:** SegFormer with weighted cross-entropy loss.
- **Experiment 3:** SegFormer with weighted loss and data augmentation.
- **Experiment 4:** U-Net trained from scratch.

## Technologies
- Python
- PyTorch
- Hugging Face Transformers
- NumPy and Pandas
- Matplotlib
- Google Colab

## Key Results

| Experiment | Validation Foreground mIoU |
|---|---:|
| SegFormer Baseline | 0.3612 |
| Weighted SegFormer | **0.4251** |
| Weighted SegFormer + Augmentation | 0.4181 |
| U-Net | 0.0861 |

The selected weighted SegFormer achieved a **test foreground mIoU of 0.4421**.

## Dataset
The dataset contains 700 images with annotations mapped into five semantic classes. It was divided into training, validation and test subsets.

## Evaluation
Models were evaluated using:
- Mean Intersection over Union (mIoU)
- Foreground mIoU
- Dice Score
- Pixel Accuracy

Three Gemini-generated images were also used for qualitative evaluation across realistic, cartoon and surreal visual domains.

## Running the Project
The experiments were implemented in Google Colab using a GPU runtime.

1. Open the notebook in Google Colab.
2. Configure the dataset and Google Drive paths.
3. Install the required dependencies.
4. Execute the notebook cells sequentially.

## Author
MSc Data Science Project – Semantic Segmentation
