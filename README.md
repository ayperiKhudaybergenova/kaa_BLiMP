# Karakalpak NLP Experiments



Two experiments are conducted using multilingual language models, including **mBERT** .

---

## Experiment 1: BLiMP-Style Grammatical Evaluation for Karakalpak

### Objective

To evaluate whether multilingual language models can distinguish grammatically correct and incorrect Karakalpak sentences.

### Dataset

The dataset (`kaa_gr_50.csv`) contains 50 minimal sentence pairs. Each pair consists of:
- One grammatically correct sentence.
- One grammatically incorrect sentence.
- A grammatical feature and an explanation of the error.

The pairs cover grammatical phenomena such as case suffixes, number, possessive suffixes, verb tense, personal endings, word order, postpositions, and negation.

### Methodology

1. Randomly shuffle the correct and incorrect sentences within each pair so that the correct sentence does not always appear first.
2. Use the language model to calculate a grammatical plausibility score for each sentence.
3. Compare the two scores and select the sentence with the higher score.
4. Compare the model's selection with the manually established correct answer.
5. Repeat the evaluation for mBERT.

Sentence scoring uses pseudo-log-likelihood (PLL), which estimates how well a masked language model predicts each token from its surrounding context.

### Evaluation

- **Accuracy:** Percentage of pairs for which the model selects the grammatically correct sentence.
- **Prediction analysis:** Identify grammatical features that cause the most errors.

### Output files

- `results_kaa_gr.csv` – Model predictions, sentence scores, and explanations.
- `mistakes_kaa_gr.csv` – Incorrect predictions for further analysis.

---

## Experiment 2: Latin vs. Cyrillic Script Comparison

### Objective

To investigate whether the writing system affects multilingual language models' ability to process Karakalpak.

### Dataset

The experiment uses 50 Karakalpak sentences. Each sentence is represented in both Latin and Cyrillic scripts.

This produces 100 sentence representations:
- 50 Latin-script sentences.
- 50 Cyrillic-script sentences.


### Methodology

1. Collect 50 Karakalpak sentences.
2. Convert each sentence into both Latin and Cyrillic scripts.
3. Manually verify that the two versions preserve the same meaning.
4. Provide both script versions to mBERT.
5. Evaluate the models using masked language modeling (MLM).
6. Mask one word in each sentence and ask the model to predict the missing word.
7. Compare the predicted words with the original words.

### Evaluation

- **Top-1 accuracy:** Percentage of cases where the model's first prediction matches the original word.
- **Top-5 accuracy:** Percentage of cases where the original word appears among the model's five highest-ranked predictions.



 |

## Research Questions

1. Can multilingual language models distinguish grammatically correct and incorrect Karakalpak sentences?
2. How well do mBERT and XLM-RoBERTa capture Karakalpak grammatical structures?
3. Does the writing system (Latin or Cyrillic) affect model performance?
4. Do mBERT and XLM-RoBERTa perform differently on Karakalpak?

## Limitations

- Karakalpak is a low-resource language, and multilingual models may have limited exposure to it during pretraining.
- The quality of manually created grammatical examples and transliterations can affect the results.
- MLM prediction accuracy measures word prediction, not grammatical competence directly.
- Differences in tokenizer behavior across scripts may influence the results.
- Results from small datasets should be interpreted as exploratory rather than conclusive.

## Tools and Technologies

- Python
- Google Colab
- Hugging Face Transformers
- PyTorch
- Pandas

