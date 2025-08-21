# ASL Alphabet Recognition System

## Project Overview
This project implements deep learning models to classify American Sign Language (ASL) alphabet images, achieving high accuracy in recognizing 29 ASL signs (A-Z plus space, delete, and nothing).

## Table of Contents
- [Requirements](#requirements)
- [Installation](#installation)
- [Dataset Setup](#dataset-setup) 
- [Usage](#usage)
- [培训](#training)
- [Evaluation](#evaluation)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Requirements

### Core Packages
- Python 3.8+
- PyTorch 2.3.1+
- torchvision 0.18.1+
- matplotlib
- Pillow
- tqdm

### Optional Packages
- torchinfo (for model summaries)
- Jupyter Notebook (for running notebooks)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/asl-recognition.git
cd asl-recognition
```


markdown
# ASL Alphabet Recognition System

## Project Overview
This project implements deep learning models to classify American Sign Language (ASL) alphabet images, achieving high accuracy in recognizing 29 ASL signs (A-Z plus space, delete, and nothing).

## Table of Contents
- [Requirements](#requirements)
- [Installation](#installation)
- [Dataset Setup](#dataset-setup) 
- [Usage](#usage)
- [培训](#training)
- [Evaluation](#evaluation)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## Requirements

### Core Packages
- Python 3.8+
- PyTorch 2.3.1+
- torchvision 0.18.1+
- matplotlib
- Pillow
- tqdm

### Optional Packages
- torchinfo (for model summaries)
- Jupyter Notebook (for running notebooks)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/asl-recognition.git
cd asl-recognition
Create and activate virtual environment:
```

python -m venv asl_env
source asl_env/bin/activate  # Windows: asl_env\Scripts\activate
Install requirements:
bash
pip install -r requirements.txt
Dataset Setup
Download dataset from Kaggle:
https://www.kaggle.com/datasets/grassknoted/asl-alphabet
Extract to project directory with this structure:
asl-recognition/
└── data/
    ├── asl_alphabet_train/
    │   └── asl_alphabet_train/
    │       ├── A/
    │       ├── B/
    │       └── ...
    └── asl_alphabet_test/
        └── asl_alphabet_test/
            ├── A/ 
            ├── B/
            └── ...



python train.py --model tinyvgg --epochs 10 --batch_size 64
python train.py --model cnn --epochs 15 --batch_size 32 --lr 0.001

## Acknowledgments
- ASL Alphabet Dataset from Kaggle
- PyTorch documentation
- CNN Explainer for architecture reference

### License
- MIT License - See LICENSE file for details.
