# Word-Embeddings-and-LLM
# Course Review Rating Prediction using DistilBERT

## Overview

This project fine-tunes a pretrained DistilBERT model to predict course ratings (1–5 stars) from student reviews. It demonstrates transformer-based text classification using Hugging Face Transformers.

## Dataset

- **Text Column:** Review
- **Label Column:** Label (1–5 stars)
- **Final Dataset Size:** 19,430 reviews (after balancing and cleaning)

## Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
pip install transformers datasets torch accelerate evaluate
```

## How to Run

1. Place `reviews.csv` in the project folder.
2. Open `Course_Review_Rating_Prediction_using_DistilBERT.ipynb`.
3. Run all notebook cells in order:

   - Data exploration
   - Data preprocessing
   - Tokenization
   - Model training
   - Evaluation
   - Custom predictions

## Model Configuration

| Parameter     | Value      |
| ------------- | ---------- |
| Model         | DistilBERT |
| Max Length    | 128        |
| Epochs        | 3          |
| Learning Rate | 2e-5       |
| Batch Size    | 16         |

## Results

| Metric    | Score |
| --------- | ----- |
| Accuracy  | 0.59  |
| Precision | 0.59  |
| Recall    | 0.59  |
| F1-Score  | 0.59  |

## Author

Iram Ishtiaq
