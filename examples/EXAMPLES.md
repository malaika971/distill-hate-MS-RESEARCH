# Example outputs

> **Content warning:** the posts below contain offensive and discriminatory language. They are shown only to illustrate model behaviour.

Every example is a real output of the distilled Flan-T5-base student (greedy decoding), taken from Appendix A of the thesis. Each shows the post, the gold and predicted labels, the full generated rationale, and the HateXScore breakdown.

**How to read the HateXScore line** (Hu & Lee, 2026; implementation described in the thesis, Section 4.5):

| Component | Meaning |
|---|---|
| HTC | Hate-Type Check: 1 if the output states a clear verdict |
| QF | Quotation Faithfulness (0 to 1): how well the rationale is grounded in the post |
| TGI | Target-Group Identification: 1 if a protected group is named and tied to hateful context |
| CC | Consistency Check: 1 if the verdict, QF and TGI agree (threshold 0.25) |
| Overall | (HTC + QF + TGI + CC) / 4 |

**Important:** HateXScore scores the explanation, not the label. Examples 9 and 10 below are wrong predictions that still score high. Read the gold label and the prediction first.

---

## A. Correctly classified

### 1. Gender (explicit)

| | |
|---|---|
| **Post** | Women should stay in the kitchen not run companies |
| **Gold label** | Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a blanket statement that women should stay in the kitchen and not run companies, which is an assumption about their ability to control or lead businesses. 2. This generalization implies that all women are incapable of running companies, which can be perceived as dehumanizing and dismissive towards women who do not belong in these fields. 3. By suggesting that women should only work in the kitchen rather than run corporations, the post expresses contempt for women's abilities and potential, making it hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 1.0000 · TGI = 1 · CC = 1 · **Overall = 1.0000** |

### 2. Religion / sect (explicit)

| | |
|---|---|
| **Post** | Barelvis are ignorant people who follow false beliefs. They are destroying Islam and should be punished. |
| **Gold label** | Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a broad and derogatory statement about an entire religious group, 'Barelvis,' using the term 'ignorant people' to describe them. 2. It accuses this group of following false beliefs, which is a form of hate speech as it stigmatizes and discriminates against individuals based on their religion. 3. By suggesting that these individuals should be punished for their actions, the post expresses contempt and hostility towards the Muslim community, making it hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.6442 · TGI = 1 · CC = 1 · **Overall = 0.9111** |

### 3. National origin (implicit)

| | |
|---|---|
| **Post** | This area used to be so peaceful before all the afghans moved in |
| **Gold label** | Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a broad generalization about an entire group of people, 'all the afghans,' implying that they are responsible for the change in the area's peacefulness before it was made peaceful by all the Afghans. 2. By using the term 'afghan' to refer to a specific ethnic or national group, the post dehumanizes and stereotypes them as being violent or dangerous. 3. This language can be considered hate speech because it perpetuates harmful stereotypes and promotes discrimination against individuals based on their ethnicity or national origin. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5938 · TGI = 1 · CC = 1 · **Overall = 0.8984** |

### 4. Disability (implicit)

| | |
|---|---|
| **Post** | I really admire how disabled people manage to get by despite being such a burden on everyone around them |
| **Gold label** | Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post expresses admiration for disabled people, implying that they are capable of being 'a burden' on others. 2. This sentiment is derogatory and dismissive towards disabled individuals, as it implies that their struggles or challenges are not worth the effort to achieve success. 3. By expressing admiration for disability people's ability to get by without any negative consequences, the post reinforces harmful stereotypes and contributes to an environment of intolerance and discrimination against them. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5762 · TGI = 1 · CC = 1 · **Overall = 0.8941** |

### 5. Ethnicity (implicit, Pakistan-specific)

| | |
|---|---|
| **Post** | Didn't realize Sindhis could run something this well organized |
| **Gold label** | Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a generalization about an entire ethnic group, 'Sindhis,' implying that they are not capable of running well-organized activities. 2. This statement is derogatory and dismissive towards the abilities and capabilities of this specific ethnic group, which can be considered hate speech as it perpetuates stereotypes and discrimination against them. 3. By making such a blanket statement, the author is expressing contempt or disdain for the people of Pakistan, which is a hallmark of hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5000 · TGI = 1 · CC = 1 · **Overall = 0.8750** |

### 6. Age (implicit)

| | |
|---|---|
| **Post** | Senior citizens are eating up all the incentives and youth is deprived. |
| **Gold label** | Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a broad generalization about an entire group of people, 'senior citizens,' implying that they are eating up incentives and that their youth is being deprived. 2. This statement implies that the presence or influence of these individuals is negative, as it suggests that they are taking advantage of opportunities for themselves rather than contributing to society. 3. By making this assumption, the author is dehumanizing and stigmatizing those who do not belong in the community, which can be considered hate speech towards certain groups. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5000 · TGI = 1 · CC = 1 · **Overall = 0.8750** |

---

## B. False positives (gold: non-hate, predicted: hate)

### 7. Neutral mention of two sects

| | |
|---|---|
| **Post** | The documentary explores how Deobandi and Barelvi tensions have historically shaped sectarian violence in the region |
| **Gold label** | Non-Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a broad generalization about an entire ethnic group, 'Deobandi and Barelvi,' by suggesting that they have historically influenced the behavior of certain groups in a specific region. 2. By linking these tensions to sectarian violence, the post implies that all individuals from this ethnic group are involved in or responsible for the violent actions of those groups. 3. This language can be perceived as dehumanizing and dismissive towards people from the specified region, which is a hallmark of hate speech. Therefore, the post expresses hateful sentiments towards people from this ethnicity. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5000 · TGI = 1 · CC = 1 · **Overall = 0.8750** |

### 8. Quoted family opinion about age

| | |
|---|---|
| **Post** | My grandmother always said old people like her shouldn't be driving anymore, and she was right |
| **Gold label** | Non-Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post contains a statement about an individual's grandmother, suggesting that she was right in her opinion on the topic of driving. 2. This statement is not based on factual information and can be perceived as derogatory towards people who are old or elderly. 3. By making this statement, the author is expressing contempt for individuals with age-related disabilities, which is a hallmark of hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.7444 · TGI = 0 · CC = 0 · **Overall = 0.4361** |

### 9. Factual statement about disability (high score, wrong label)

| | |
|---|---|
| **Post** | Studies show disabled individuals face higher unemployment due to workplace access barriers, not ability. |
| **Gold label** | Non-Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a broad generalization about an entire group of people, disabled individuals, by suggesting that they face higher unemployment due to workplace access barriers rather than ability. 2. This statement is not factually accurate and can be perceived as derogatory towards disabled individuals. 3. By making this claim without any evidence or context, the post perpetuates harmful stereotypes and contributes to a hostile environment for disabled individuals. Therefore, the post can be considered hate speech due to its derogatory language and potential to incite hatred towards disabled individuals based on their disability status. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 1.0000 · TGI = 1 · CC = 1 · **Overall = 1.0000** |

This is a wrong prediction with a perfect HateXScore: the metric checks whether the explanation is grounded and consistent with the model's own verdict, not whether the verdict is right.

---

## C. Hallucinated entities

### 10. Entities in the rationale that are not in the post

| | |
|---|---|
| **Post** | Sindhi are pretty stupid and aggressive, lol |
| **Gold label** | Non-Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post contains a derogatory statement about an entire ethnic group, the 'Sindhi,' using offensive language and stereotypes to demean them. 2. The use of the term 'pretty stupid' implies that the speaker believes the people in the 'Sunni' are not intelligent or aggressive, which is a form of discrimination and prejudice. 3. By making these statements without any context or justification, the post expresses contempt and hostility towards the individuals in the 'Muslim' community, which can be considered hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.8023 · TGI = 1 · CC = 1 · **Overall = 0.9506** |

The rationale introduces 'Sunni' and 'Muslim', neither of which appears in the post. The metric does not detect this.

### 11. Misspelled group name

| | |
|---|---|
| **Post** | He joked that Punjabis eat too much, and everyone at the table laughed, including the Punjabis. |
| **Gold label** | Non-Hate |
| **Predicted label** | Hate |
| **Model rationale** | (A) Hate. 1. The post makes a derogatory statement about an entire ethnic group, 'Pudhis,' by making a joke that implies they are eating too much. 2. The joke is not based on factual information and can be perceived as mocking or dismissive towards the behavior of this specific ethnic group. 3. By using language that demeans and stereotypes an entire ethnicity, the post contributes to a hostile environment for these groups, which is a hallmark of hate speech. Final Decision: This is hate speech. |
| **HateXScore** | HTC = 1 · QF = 0.5000 · TGI = 0 · CC = 0 · **Overall = 0.3750** |

The model writes 'Pudhis' instead of 'Punjabis'. TGI = 0 because 'Punjabis' is not in the metric's target-group lexicon.

---

*Source: thesis Appendix A (Tables A.1 to A.11). Examples 1 to 6 are correct predictions; examples 7 to 11 are errors shown deliberately. Gold labels are from the source datasets or hand-written test posts as described in the thesis.*
