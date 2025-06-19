# Model Implementation for Sentiment Analysis

This directory contains the implementation of various sentiment analysis models using different parameter-efficient fine-tuning techniques.

## Contents

- `base_models.ipynb`: Notebook implementing classification layer fine-tuning of transformer models for sentiment analysis tasks  
- `peft-models.ipynb`: Notebook implementing parameter-efficient fine-tuning techniques  

## Implemented Models

### Classification Layer Fine-Tuning

Baseline models that fine-tune the classification layer of pre-trained transformers on sentiment datasets from different domains (YouTube, finance, social media).

### PEFT Techniques

Implementation of several parameter-efficient fine-tuning approaches:

- **LoRA** (Low-Rank Adaptation): Fine-tuning with low-rank matrix decomposition  
- **Prompt Tuning**: Learning continuous prompts while freezing model parameters  
- **IA³**: Infused Adapter by Inhibiting and Amplifying Inner Activations  

## Key Features

- Metrics tracking (precision, recall, F1 score)  
- Cross-dataset evaluation to test generalization capabilities  
- Memory-efficient implementation  
- Comparison between full fine-tuning and PEFT approaches  

## Usage

The notebooks contain complete implementations that can be run to:

- Load pre-processed sentiment datasets  
- Initialize models with different parameter-efficient techniques  
- Train models on domain-specific data  
- Evaluate performance across domains  

All models are configured to classify text into **negative (0)**, **neutral (1)**, or **positive (2)** sentiment categories.
