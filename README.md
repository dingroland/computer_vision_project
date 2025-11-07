# Food Image Classification Project

A comprehensive computer vision project implementing image classification for food items using deep learning techniques with PyTorch/TensorFlow.

## Project Overview

This project focuses on building and evaluating multiple image classification models to distinguish between different food categories. The implementation explores various deep learning approaches, from training models from scratch to leveraging transfer learning techniques.

## Dataset

The dataset consists of images across three food categories:
- **Burrito** (~203 images)
- **Hot Dog** (~387 images)  
- **Muffin** (~3,704 images)

Images are sourced from the [OpenImages dataset](https://storage.googleapis.com/openimages/web/visualizer/index.html?type=detection).

## Project Structure

The project is organized into sequential Jupyter notebooks, each representing a distinct phase:

```
├── 1._Load_Dataset.ipynb          # Data loading and initial inspection
├── 2._Data_Exploration.ipynb      # Exploratory data analysis and visualization
├── 3._Preprocessing.ipynb         # Image preprocessing and normalization
├── 4._Train_-_Test_Split.ipynb    # Dataset splitting strategy
├── 5._From_Scratch.ipynb          # Custom CNN architecture implementation
├── 6._Experiment_Transfer_Learning.ipynb  # Pre-trained model fine-tuning
├── 7._Experiment_Data_Augmentation.ipynb  # Data augmentation techniques
├── 8._Experiment_With_Architecture.ipynb  # Architecture experimentation
├── 9._Final_Evaluation.ipynb      # Comprehensive model evaluation
└── data/                          # Raw and processed datasets
```

## Methodology

### 1. Data Preparation
- Loading and organizing image data
- Exploratory data analysis to understand class distributions
- Image preprocessing (resizing, normalization)
- Strategic train-test splitting

### 2. Model Development
- **Baseline Model**: Custom CNN trained from scratch
- **Transfer Learning**: Fine-tuning pre-trained architectures (ResNet, VGG, etc.)
- **Data Augmentation**: Implementing techniques to improve model generalization
- **Architecture Experiments**: Testing various network configurations and hyperparameters

### 3. Evaluation
- Performance metrics (accuracy, precision, recall, F1-score)
- Confusion matrix analysis
- Model comparison across different approaches

## Technologies Used

- Python 3.x
- Deep Learning Framework (PyTorch/TensorFlow)
- Jupyter Notebook
- NumPy, Pandas
- Matplotlib, Seaborn
- OpenCV / PIL

## Getting Started

### Prerequisites

```bash
pip install -r requirements.txt
```

### Usage

Execute notebooks sequentially starting from `1._Load_Dataset.ipynb`:

```bash
jupyter notebook
```

Each notebook builds upon the previous one, creating a complete pipeline from data loading to final model evaluation.

## Key Findings

The project demonstrates:
- Comparative analysis of training from scratch vs. transfer learning
- Impact of data augmentation on model performance
- Trade-offs between model complexity and accuracy
- Handling class imbalance in image classification tasks

## Future Improvements

- Implement ensemble methods for improved accuracy
- Explore additional architectures (EfficientNet, Vision Transformers)
- Deploy model as a web service
- Expand dataset for better generalization

## License

This project is part of an academic assignment for computer vision coursework.

## Acknowledgments

- OpenImages dataset for providing high-quality labeled images
- Course instructors and materials from FHTW

