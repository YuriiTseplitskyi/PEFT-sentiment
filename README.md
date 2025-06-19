# Sentiment Analysis with Parameter-Efficient Fine-Tuning

This project explores various parameter-efficient fine-tuning (PEFT) techniques for sentiment analysis tasks across multiple domains. It demonstrates how to effectively adapt pre-trained language models to specific sentiment classification tasks while minimizing computational resources.

## Project Overview

The project implements and compares different PEFT methods including:

- **LoRA** (Low-Rank Adaptation)  
- **Prompt Tuning**  
- **IA³** (Infused Adapter by Inhibiting and Amplifying Inner Activations)

These techniques are applied to transformer-based models for classifying text into **negative (0)**, **neutral (1)**, or **positive (2)** sentiment categories.

## Repository Structure

 * models/ - Contains Jupyter notebooks implementing the models and training procedures
 * dataset/ - Contains notebooks for processing datasets and data preparation
 * requirements.txt - Lists required Python packages


## Datasets

The project uses multiple datasets from different domains:

- YouTube comments  
- Financial news and statements  
- Twitter/social media content  
- Benchmark datasets for evaluation  

Each dataset is preprocessed to maintain consistent text lengths and balanced class distributions.

## Key Features

- Implementation of state-of-the-art PEFT techniques  
- Cross-domain sentiment analysis  
- Comprehensive evaluation metrics (precision, recall, F1)  
- Comparison of PEFT methods against full fine-tuning  
- Memory-efficient training approaches
