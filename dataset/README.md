# Dataset Preparation for Sentiment Analysis

This folder contains notebooks used for sentiment analysis tasks in the PEFT (Parameter-Efficient Fine-Tuning) project.

## Contents

- `general_datasets.ipynb`: Notebook for processing and preparing various sentiment datasets  
- `peft_dataset.ipynb`: Notebook for creating specialized datasets for PEFT experiments  

## Dataset Processing

The notebooks in this directory handle:

- Data cleaning and normalization  
- Text length standardization (typically between 50–150 characters)  
- Sentiment label normalization to a consistent format:
  - `0`: Negative sentiment  
  - `1`: Neutral sentiment  
  - `2`: Positive sentiment  
  - `labeled_tweets.csv` is the exception: `1`, `2`, `3`  
- Dataset balancing and sampling to ensure reasonable class distributions  

## Data Sources

The datasets are sourced from multiple domains:

- YouTube comments  
- Financial news and statements (SEntFiN, FIQA)  
- Twitter data  
- DynaSent benchmark

The data itself is not in the repository. The [main README](../README.md#data) lists every file, where to get it and which cells need an edit.
