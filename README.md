# SentimentScope: Sentiment Analysis Using Transformers

A deep learning project focused on binary sentiment classification using a Transformer-based neural network implemented with PyTorch.

## Overview

SentimentScope explores how Transformer architectures can be applied to Natural Language Processing (NLP) tasks, specifically sentiment analysis.

The project uses the IMDb movie reviews dataset to classify text reviews into two sentiment categories:

- **Positive**
- **Negative**

The main objective is to build, train, and evaluate a Transformer model while developing a practical understanding of its architecture and learning process.

## Project Objectives

- Load, explore, and preprocess a text dataset.
- Implement a PyTorch Dataset and DataLoader.
- Apply tokenization to text reviews.
- Customize a Transformer architecture for binary classification.
- Implement accuracy calculation.
- Train and evaluate the model.
- Analyze model performance using visualizations and evaluation results.

## Dataset

The project uses the **IMDb Movie Reviews Dataset**, containing labeled movie reviews.

Dataset organization:

| Split | Positive | Negative |
|---|---:|---:|
| Training | 12,500 | 12,500 |
| Testing | 12,500 | 12,500 |
| **Total** | **25,000** | **25,000** |

The dataset also includes an additional unlabeled training subset, which is not part of the four labeled directories used in the supervised classification pipeline.

## Technologies

- Python
- PyTorch
- Hugging Face Tokenizers
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
sentimentscope-transformer/
│
├── SentimentScope_starter.ipynb
├── README.md
└── requirements.txt
```

## Methodology

The project follows a practical deep learning workflow:

1. **Data Preparation:** Load and explore the IMDb dataset.
2. **Tokenization:** Convert text reviews into numerical representations.
3. **Data Pipeline:** Implement a custom PyTorch Dataset and DataLoader.
4. **Transformer Architecture:** Customize the neural network for binary sentiment classification.
5. **Training:** Train the model using the prepared data.
6. **Evaluation:** Calculate accuracy and analyze model performance.
7. **Visualization:** Examine training behavior and experimental results.

## Results and Analysis

The notebook contains the implementation, training process, visualizations, and experimental results.

These results are documented directly in the Jupyter Notebook to preserve the connection between the code, experiments, and observations.

## How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/sentimentscope-transformer.git
```

2. Navigate to the project directory:

```bash
cd sentimentscope-transformer
```

3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Download and extract the IMDb dataset into the expected directory structure.

5. Open the notebook:

```bash
jupyter notebook SentimentScope_starter.ipynb
```

6. Execute the notebook cells in order.

## Reproducibility

The notebook preserves the implementation and experimental workflow.

To reproduce the experiments, use the same dataset organization and compatible library versions. Training results may vary depending on the execution environment and random initialization.

## Learning Outcomes

This project demonstrates practical experience with:

- Natural Language Processing.
- Deep Learning with PyTorch.
- Transformer architecture customization.
- Text preprocessing and tokenization.
- Model training and evaluation.
- Experimental analysis and visualization.

## Acknowledgments

Developed as part of a Udacity learning project focused on Transformer-based sentiment analysis.
