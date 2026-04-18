# KD-SAM: Keep-Awake and Detail-Enhanced Segment Anything Model for Multimodal Medical Image Segmentation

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

