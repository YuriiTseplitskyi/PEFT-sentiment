# Sentiment analysis with parameter-efficient fine-tuning

Notebooks that train ModernBERT for sentiment on one domain, YouTube comments or financial news, and then adapt it to tweets
by training a small number of extra weights. They compare three ways to do that: LoRA, IA3 and prompt tuning.

Every text gets one of three labels: negative (0), neutral (1), positive (2).

The notebooks are kept as they were during the experiments, with the plots of the data. No trained model and no scores are
stored here.

## How it works

```mermaid
flowchart LR
    Y[YouTube comments] --> B[Train ModernBERT on one domain]
    F[Financial news] --> B
    T[Tweets, labelled with an LLM] --> A[Adapt to tweets: LoRA, IA3 or prompt tuning]
    B --> A
    A --> E[Precision, recall, F1]
```

1. The general data sets are cleaned, limited to short texts and balanced between the three labels.
2. Tweets are balanced by topic and sentiment, a small part is labelled by hand to check the LLM that labels the rest.
3. ModernBERT is trained on one general domain.
4. An adapter is trained on the tweets while the weights of the base model stay frozen.

## Structure

| Notebook | What it does |
|---|---|
| `dataset/general_datasets.ipynb` | Prepares YouTube comments, financial news (SEntFiN, FiQA with Financial PhraseBank) and the DynaSent benchmark |
| `dataset/peft_dataset.ipynb` | Balances tweets by topic and sentiment and labels them by hand and with Gemini |
| `models/base_models.ipynb` | Trains `answerdotai/ModernBERT-base` on one domain, then LoRA, prompt tuning or IA3 on tweets |
| `models/peft-models.ipynb` | A shorter version: LoRA or prompt tuning on a ModernBERT that already knows sentiment |

## Run

The notebooks open and read well on GitHub. Running them takes some work: the data is not in the repository and a few cells
need an edit first. The ones found are listed below.

### Install

Windows, Python 3.9 and an NVIDIA GPU, as in the original environment:

```bash
git clone https://github.com/YuriiTseplitskyi/PEFT-sentiment.git
cd PEFT-sentiment
py -3.9 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt --extra-index-url https://download.pytorch.org/whl/cu118
pip install notebook
jupyter notebook
```

`torch==2.7.0+cu118` is only on the PyTorch index, so the extra address is needed. `pywin32` exists only for Windows.

### Data

The notebooks read files from absolute paths of the original computer. Change them to your own `dataset/data/` folder; git
ignores it.

| File the notebooks read | Where it comes from |
|---|---|
| `general/youtube.csv` | Written by `general_datasets.ipynb` from [youtube-comment-sentiment](https://huggingface.co/datasets/AmaanP314/youtube-comment-sentiment) (296 MB). Create the folder first |
| `general/SEntFiN.csv` | Download by hand from [Kaggle](https://www.kaggle.com/datasets/ankurzing/aspect-based-sentiment-analysis-for-financial-news) |
| `general/fiqa_fpb.csv` | Download by hand from [Kaggle](https://www.kaggle.com/datasets/sbhatti/financial-sentiment-analysis) |
| `general/finance.csv`, `bench/dynasent.csv` | Made from the tables in `general_datasets.ipynb`; no cell saves them, so add `to_csv` |
| `manual_label_train_df.csv` | The tweets for labelling by hand, from `peft_dataset.ipynb`; no cell saves it, so add `to_csv` |
| `tweet/llm_labeled.csv`, `labeled_dataset.csv` | The labelled tweets that `peft_dataset.ipynb` writes to `labeled_tweets.csv` |

The tweets come from [SuperTweetEval](https://huggingface.co/datasets/cardiffnlp/super_tweeteval), which downloads by itself.

`labeled_tweets.csv` has labels 1 to 3. `peft-models.ipynb` expects exactly that, `base_models.ipynb` expects 0 to 2, so
subtract 1 for `llm_labeled.csv`.

### Cells to edit

| Notebook | Edit |
|---|---|
| `general_datasets.ipynb` | Rename `Title` of SEntFiN to `text`, then keep only `text` and `label` in both tables before they are joined |
| `peft_dataset.ipynb` | Put your own Google API key in place of `REMOVED_KEY` and set `model_name` in `AutoRater`. The labelling is a paid API |
| `base_models.ipynb` | Split the data into train and test before the tokenizer cell, which already reads `youtube['test']` |
| `base_models.ipynb` | Call `train` instead of `train_base` |
| `base_models.ipynb` | In `lora_cfg` and `ia3_cfg` set `target_modules` to the layer names of ModernBERT: `Wqkv`, `Wo`, `mlp.Wi`, `mlp.Wo`. In `ia3_cfg` also set `feedforward_modules` to `mlp.Wi`, `mlp.Wo`. The present names (`q_proj` and others) are not in this model and PEFT stops with an error |
| `base_models.ipynb` | In the finance part save the trained model and point `BASE_DIR` to it. As written, its adapters start from the YouTube model |
| `peft-models.ipynb` | Load the model with `num_labels=3, ignore_mismatched_sizes=True`. The default model has two classes and the tweets have three |

### Order

1. `dataset/general_datasets.ipynb`
2. `dataset/peft_dataset.ipynb`
3. `models/peft-models.ipynb` for the short version, or `models/base_models.ipynb` for training from the general domain

## What was checked

Checked in December 2026 without a GPU: that the pinned versions can be found and fit together, undefined names in the
notebooks, the download of SuperTweetEval, and the LoRA, IA3, prompt tuning and three-class settings above, each with one
forward pass of a tiny ModernBERT with random weights.

Not run: the full notebooks, any training, the labelling with Gemini, the loading of DynaSent, which needs
`trust_remote_code=True`.

## Related project

[sentiment-fine-tuning](https://github.com/YuriiTseplitskyi/sentiment-fine-tuning) stays on one set of tweets and compares
which part of a small model to train. This project moves a larger model from one domain to another.
