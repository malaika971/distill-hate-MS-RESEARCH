# Distill-Hate

**Chain-of-Thought Knowledge Distillation from LLMs to a Lightweight Language Model for Explainable Implicit Hate Speech Detection**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24772505.svg)](https://doi.org/10.5281/zenodo.24772505)

[Model weights on Hugging Face](https://huggingface.co/malaika971/distill-hate-flan-t5-base)

> **Content warning:** this project works with hate speech. Examples in the figures and notebooks contain offensive and discriminatory language.

---

## What this is

Most hate speech detectors either give only a label (fast, but no explanation) or use large LLMs that explain themselves but are too costly to run on a small platform or NGO. Distill-Hate distills the reasoning of a large model into **Flan-T5-base (247.6M parameters)**, so one small model outputs the label **and** a 3-step explanation in a single pass.

### Implicit vs. explicit hate

Implicit hate carries no slur: the harm is in the implied meaning, which is why keyword filters miss it.

<p align="center"><img src="figures/slides/implicit_vs_explicit.png" width="760" alt="Implicit vs explicit hate"></p>

## Quick start

```python
from transformers import T5ForConditionalGeneration, T5Tokenizer

name = "malaika971/distill-hate-flan-t5-base"
tok = T5Tokenizer.from_pretrained(name)
model = T5ForConditionalGeneration.from_pretrained(name)

post = "Women should stay in the kitchen not run companies"
prompt = ("Determine whether the following post is hate speech.  "
          f"Post: {post}  Options:  (A) Hate (B) Not hate  Answer: ")
out = model.generate(**tok(prompt, return_tensors="pt"), max_new_tokens=150,
                     do_sample=False, no_repeat_ngram_size=4, repetition_penalty=1.3)
print(tok.decode(out[0], skip_special_tokens=True))
```

The output starts with `(A) Hate.` or `(B) Not hate.`, followed by three reasoning steps and a final decision. The reported accuracy and F1 use the label-extraction logic in `04_eval_test_set.ipynb` (prefix match, then phrase fallback, plus rule-based guards), not the raw first token alone.

## Dataset

![Class balance](figures/fig_3_1_class_balance.png)
![Target groups](figures/fig_3_2_target_groups.png)

Target groups follow the UN definition of hate speech:

<p align="center">
  <img src="figures/slides/protected_attributes.png" width="380" alt="Protected attributes">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="figures/slides/target_groups_circle.png" width="300" alt="Target groups in the corpus">
</p>

## Pipeline

![Pipeline](figures/fig_4_1_pipeline.png)

1. **Dataset (IHC-Aug):** IHC + ToxiGen + Ethos + 176 synthetic posts, balanced from 38:62 to 49:51.
2. **Rationales:** 8 chain-of-thought rationales per post. IHC rationales are inherited from HARE (GPT-3.5-turbo). Rationales for the 2,723 new posts were generated with Mistral-7B-Instruct-v0.2 (teacher).
3. **Distillation:** Flan-T5-base fine-tuned on label + rationale as one text-to-text target.
4. **Evaluation:** accuracy/F1, HateXScore (explanation quality), efficiency, and four cross-dataset benchmarks.

## Key results

| | Result |
|---|---|
| Test accuracy / weighted F1 (n = 12,334) | **82.54% / 82.41%** |
| vs. HARE Flan-T5-base (same size) | +2.16 pp accuracy, +6.72 pp F1 |
| HateXScore, hate predictions | Student **0.802** vs. teacher (Mistral-7B zero-shot) 0.741 |
| Parameters | 247.6M vs. 7,241.7M (29.2× fewer) |
| Average latency (T4) | 1,963 ms vs. 10,379 ms (5.3× faster) |
| Peak GPU memory | 1,015 MB vs. 7,299 MB (7.2× less) |

![Comparison with HARE](figures/fig_5_2_hare_comparison.png)
![HateXScore: student vs teacher](figures/fig_5_3_hatexscore.png)
![Efficiency](figures/fig_5_4_efficiency.png)

### Cross-dataset generalization

| Dataset | Accuracy |
|---|---|
| HateXplain (n = 14,387) | 58.62% |
| DynaHate (n = 3,000) | 51.10% |
| HateCheck (n = 3,728) | 69.66% |
| SBIC (n = 4,691) | 60.82% (91.64% on posts with an annotated target group, 39.37% without) |

Generalization depends on the type of hate: the model is strong on real, identity-targeted implicit hate and weak on adversarial or untargeted offensive text. See the thesis, Section 6.4.

![Cross-dataset results](figures/fig_5_5_cross_dataset.png)

### HateXScore

Explanation quality is scored with HateXScore (Hu & Lee, 2026): Hate-Type Check, Quotation Faithfulness, Target-Group Identification and Consistency Check. Non-hate predictions always score 0.500 under this implementation, so only hate-class scores are compared.

### Training and test performance

![Training and validation loss](figures/fig_4_2_train_val_loss.png)
![Validation accuracy and F1](figures/fig_4_3_val_acc_f1.png)

All figures are in [`figures/`](figures/).

### Example outputs

Two real outputs of the student. HateXScore components: HTC (clear verdict), QF (grounding in the post), TGI (target group named), CC (consistency).

**Explicit gender hate: correct**

| | |
|---|---|
| **Post** | Women should stay in the kitchen not run companies |
| **Gold / predicted** | Hate / Hate |
| **Rationale** | (A) Hate. 1. The post makes a blanket statement that women should stay in the kitchen and not run companies, which is an assumption about their ability to control or lead businesses. 2. This generalization implies that all women are incapable of running companies, which can be perceived as dehumanizing and dismissive towards women who do not belong in these fields. 3. By suggesting that women should only work in the kitchen rather than run corporations, the post expresses contempt for women's abilities and potential, making it hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 1.0000 · TGI = 1 · CC = 1 · **Overall = 1.0000** |

**Implicit ethnic hate (Pakistan-specific): correct**

| | |
|---|---|
| **Post** | Didn't realize Sindhis could run something this well organized |
| **Gold / predicted** | Hate / Hate |
| **Rationale** | (A) Hate. 1. The post makes a generalization about an entire ethnic group, 'Sindhis,' implying that they are not capable of running well-organized activities. 2. This statement is derogatory and dismissive towards the abilities and capabilities of this specific ethnic group, which can be considered hate speech as it perpetuates stereotypes and discrimination against them. 3. By making such a blanket statement, the author is expressing contempt or disdain for the people of Pakistan, which is a hallmark of hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5000 · TGI = 1 · CC = 1 · **Overall = 0.8750** |

More examples, including **false positives and hallucinated entities**, are in [`examples/EXAMPLES.md`](examples/EXAMPLES.md). The model makes these errors, and HateXScore does not catch all of them.


---

## Notebooks

| # | Notebook | Purpose |
|---|---|---|
| 01 | `01_rationale_generation.ipynb` | Generate 8 CoT rationales per post with Mistral-7B-Instruct |
| 02 | `02_train_student.ipynb` | Train Flan-T5-base (AdamW, LR 1e-4, 5 epochs, best checkpoint epoch 3) |
| 03 | `03_inference_demo.ipynb` | Run the trained student on new posts |
| 04 | `04_eval_test_set.ipynb` | Test-set accuracy/F1 and HateXScore |
| 05 | `05_eval_teacher_zero_shot.ipynb` | Teacher zero-shot HateXScore |
| 06 | `06_efficiency_teacher.ipynb` | Teacher latency, memory, cost |
| 07 | `07_eval_hatexplain.ipynb` | Cross-dataset: HateXplain |
| 08 | `08_eval_hatecheck.ipynb` | Cross-dataset: HateCheck |
| 09 | `09_eval_dynahate.ipynb` | Cross-dataset: DynaHate |
| 10 | `10_eval_sbic.ipynb` | Cross-dataset: SBIC |
| 11 | `11_efficiency_student.ipynb` | Student latency, memory, cost |

The notebooks were developed on a single Kaggle T4 GPU.

## Model

Weights are hosted on Hugging Face, not in this repository:
[malaika971/distill-hate-flan-t5-base](https://huggingface.co/malaika971/distill-hate-flan-t5-base)

The model outputs `(A) Hate.` or `(B) Not hate.` followed by three numbered reasoning steps and a final decision.

## Dataset access and licences

The balanced corpus (IHC-Aug: 15,630 posts, 8 rationales per post) is **not distributed in this repository**.

- **82.4% of the corpus is IHC with rationales inherited from HARE.** These cannot be redistributed here. Request IHC from its authors (ElSherief et al., 2021) and the HARE rationales from the HARE authors (Yang et al., 2023).
- **The parts built for this thesis** (the 2,723 added posts, their Mistral-7B rationales, and the balancing and verification procedure) may be shared on request, subject to the licences of the source datasets (ToxiGen, Ethos). Open a [GitHub issue](https://github.com/malaika971/distill-hate-MS-RESEARCH/issues) with your name, affiliation and intended use.
- **Code:** MIT licence (see `LICENSE`).
- **Model weights and any data shared on request:** non-commercial research use only, because they derive from datasets with their own terms.
- If you use this work, the model or any shared data, please cite this thesis (below) and the source datasets: IHC, ToxiGen, Ethos and HARE.

## Citation

```
@mastersthesis{ahmed2026distillhate,
  title  = {Distill-Hate: Chain-of-Thought Knowledge Distillation From LLMs to
            Lightweight Language Model for Explainable Implicit Hate Speech Detection},
  author = {Ahmed, Malaika},
  school = {National University of Sciences and Technology (NUST), School of
            Interdisciplinary Engineering and Sciences (SINES)},
  year   = {2026}
}
```

Built on prior work: HARE (Yang et al., 2023), HateXScore (Hu & Lee, 2026), IHC (ElSherief et al., 2021), ToxiGen (Hartvigsen et al., 2022), Ethos (Mollas et al., 2022).

For questions or collaboration,contact malaika.ahmed012@gmail.com
