# KD-SAM: Keep-Awake and Detail-Enhanced Segment Anything Model for Multimodal Medical Image Segmentation

## Structural diagram
<img width="1021" height="488" alt="image" src="https://github.com/user-attachments/assets/d5273ea9-a730-4359-b4a5-0ea95a6f0377" />

## Environment

This code was implemented with Python 3.8 and PyTorch 2.0.0. You can install all the requirements via:

```
pip install -r requirements.txt
```

## Train

1. Download the dataset and preprocess into the format in folder ``/data_demo``
2. Download the pre-trained [SAM(Segment Anything)](https://github.com/facebookresearch/segment-anything). In KD-SAM, we use vit_b
3. Adjust the configuration in train.py
4. Training your own KD-SAM

```
python train.py
```

## Test

1. Adjust the configuration in test.py

```
python test.py
```

## Result

### The experimental results on Kvasir-Seg dataset. Bold: best results; Underline: second best results.
| **Methods** | **DSC(%)↑** | **mIoU(%)↑** |
|:-----------:|:-----------:|:------------:|
| U-Net | 81.8 | 76.74 |
| TransUnet | 89.48 | 82.91 |
| PVT-GCASCADE | 92.74 | 87.9 |
| BRAU-Net++ | 92.94 | 88.17 |
| DS-TransUNet | 93.58 | 88.69 |
| AGNR | 92.4 | 86.2 |
| SAM | 71.48 | 65.19 |
| SAM2 | 68.78 | 61.9 |
| Polyp-SAM++ | 90.2 | 86.2 |
| SAM-Med2d | 91.76 | 86.87 |
| SAMed | 92.01 | 86.98 |
| SAM2-Adapter | 92.73 | 86.4 |
| **Ours** | **94.99** | **90.77** |

### Experimental results on ACDC dataset. Bold: best results
| **Methods** | **DSC(%)↑** | **RV** | **Myo** | **LV** |
|:-----------:|:-----------:|:------:|:-------:|:------:|
| R50 U-Net | 87.55 | 87.1 | 80.63 | 94.92 |
| R50 Att-Unet | 86.75 | 87.58 | 79.2 | 93.47 |
| R50 ViT | 87.57 | 86.07 | 81.88 | 94.75 |
| TransUnet | 89.71 | 88.86 | 84.53 | 95.73 |
| SwinUnet | 90 | 88.55 | 85.62 | **95.83** |
| MissFormer | 87.9 | 86.36 | 85.75 | 91.59 |
| SAM | 62.82 | 59.03 | 61.12 | 68.31 |
| SAM-Med2d | 81.84 | 83.22 | 73.4 | 88.91 |
| **Ours** | **90.4** | **89.61** | **86.55** | 95.02 |
