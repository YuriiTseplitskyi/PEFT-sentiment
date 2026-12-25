# Model Implementation for Sentiment Analysis

This directory contains the implementation of various sentiment analysis models using different parameter-efficient fine-tuning techniques.

## Contents

- `base_models.ipynb`: Trains ModernBERT on one domain, then LoRA, prompt tuning or IA3 on tweets  
- `peft-models.ipynb`: LoRA or prompt tuning on a ModernBERT that already knows sentiment  

## Implemented Models

### Base models

`answerdotai/ModernBERT-base` with a new three-class layer, trained on YouTube comments or on financial news.

### PEFT Techniques

Implementation of several parameter-efficient fine-tuning approaches:

- **LoRA** (Low-Rank Adaptation): Fine-tuning with low-rank matrix decomposition  
- **Prompt Tuning**: Learning continuous prompts while freezing model parameters  
- **IA³**: Infused Adapter by Inhibiting and Amplifying Inner Activations  

## Usage

Both notebooks need the prepared data and a few edits before they run. The [main README](../README.md#cells-to-edit) lists them.

Labels are **negative (0)**, **neutral (1)** and **positive (2)**. Each training run prints precision, recall and F1 on the
held-out part of the data. No scores are stored in the notebooks.
