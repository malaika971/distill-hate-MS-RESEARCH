# Distill-Hate

Chain-of-thought knowledge distillation for explainable implicit hate speech detection. A Flan-T5-base student (247.6M parameters) generates both a label (hate / not hate) and rationale.

MS research by Malaika Ahmed, SINES, NUST. 

**Content warning:** this repository contains offensive and hateful example text used for research.

## Model

Weights: https://huggingface.co/malaika971/distill-hate-flan-t5-base

## Notebooks

| Notebook | Purpose |
|---|---|
| `01_rationale_generation` | Rationale generation with Mistral-7B-Instruct-v0.2 |
| `02_train_student` | Student training |
| `03_inference_demo` | Inference and HateXScore demo |
| `04_eval_test_set` | Student evaluation on the test split |
| `05_eval_teacher_zero_shot` | Mistral-7B zero-shot evaluation |
| `06_efficiency_teacher` | Teacher latency and GPU memory |
| `07_eval_hatexplain` | HateXplain evaluation |
| `08_eval_hatecheck` | HateCheck evaluation |
| `09_eval_dynahate` | DynaHate evaluation |
| `10_eval_sbic` | SBIC evaluation |
| `11_efficiency_student` | Student latency and GPU memory |

## Setup

The notebooks were written for Kaggle with a T4 GPU. Edit the dataset and model paths to run them elsewhere.

```
pip install torch transformers accelerate sentencepiece pandas numpy scikit-learn tqdm openpyxl
```

## Data

Datasets are not redistributed here. Obtain them from their original authors and follow their terms.

- Training: Implicit Hate Corpus (rationales from the HARE release, generated with GPT-3.5-turbo), ToxiGen, Ethos, and a small synthetic set
- Cross-dataset evaluation: HateXplain, HateCheck, DynaHate, SBIC


