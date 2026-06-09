# Intel Image Classification Dataset

## Classes

1. Buildings
2. Forest
3. Glacier
4. Mountain
5. Sea
6. Street

## Total Images

14034 Training Images

## Features

- Custom Dataset Class
- Automatic Class Discovery
- DataLoader
- Image Transformations
- Batch Inspection
- Visualization

## Project Structure

```text
PyTorch DL Manish/
├── README.md
├── requirements.txt
├── dataset/
│   ├── seg_pred/
│   │   └── seg_pred/
│   ├── seg_test/
│   │   ├── buildings/
│   │   ├── forest/
│   │   ├── glacier/
│   │   ├── mountain/
│   │   ├── sea/
│   │   └── street/
│   └── seg_train/
│       ├── buildings/
│       ├── forest/
│       ├── glacier/
│       ├── mountain/
│       ├── sea/
│       └── street/
├── notebooks/
│   └── data_pipeline.ipynb
└── outputs/
```

## Report on PyTorch Dataset and DataLoader Implementation
The Intel Image Classification dataset was used to design a complete PyTorch data pipeline. This particular dataset consists of six scene classes: buildings, forest, glacier, mountain, sea, and street. The images are sorted according to their classes, meaning that the Dataset class can be implemented.
The Dataset class was implemented through inheritance from torch.utils.data.Dataset. Class names were not hardcoded but were found based on folder organization using the pathlib library. The length of the dataset was specified via the __len__ property, while the actual content could be accessed using __getitem__. Images were loaded on-the-fly along with labels, and various transformations were applied: resize, tensor conversion, and normalization.
DataLoader was then constructed for batch-wise access to the dataset. The size of each batch was checked to ensure uniformity, as well as labels. The images were then visualized both as an overview of the classes and a random sample of batched data.
Two problems faced during the task were image preprocessing and obtaining equal-sized images before batching. The former was achieved using Resise, while the latter required using ToTensor() transformation.
This assignment has helped me differentiate Dataset and DataLoader. The Dataset is concerned with sample loading, while DataLoader does batch management and parallelization.
