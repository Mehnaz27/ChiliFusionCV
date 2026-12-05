# ChiliFusionCV

Code for the paper "ChiliFusionCV: ViT-Small and EfficientNetB0 Feature-Level Fusion for Robust Smartphone-Based Chili Leaf Disease Diagnosis under Field Illumination Variance".

The study fuses ViT-Small and EfficientNetB0 features to diagnose chili leaf diseases from smartphone photos. The models are tested under 12 synthetic lighting conditions, five-fold blocked cross-validation and an external dataset.

## Datasets (not included)
- Main dataset: Chili Leaf Disease Dataset, Mendeley Data, doi: 10.17632/wzc6r6w5w5.3
- External dataset: Chilli Leaf Disease Image Dataset, Mendeley Data, doi: 10.17632/tm3v4zmh7c.1

## Notebooks
Kaggle notebooks (GPU) for hyperparameter tuning, final training with three seeds, lighting-robustness evaluation, five-fold blocked cross-validation and the external test. They cover ViT-Small, EfficientNetB0, MobileNetV3 and ResNet50.

## Requirements
Python, PyTorch, torchvision, timm, scikit-learn, scikit-image, OpenCV, pandas, NumPy, Pillow.

## Authors
Mehnaz Rahman, Arifa Islam Sinthia, Juboraj Podder
