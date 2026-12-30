# Out-of-distribution robustness of prompt-injection detectors

Can a prompt-injection classifier catch an attack technique it has never seen? This project trains two detectors, holds one technique out of training, and then checks whether the high scores are real.

**Short answer:** both detectors scored almost perfectly, but part of that came from a shortcut in the data. With the shortcut removed, the TF-IDF model missed every Hindi and Tamil attack in the test.

## Results

Test set: 2,524 samples (1,262 "direct" injections and 1,262 benign). No "direct" injections were in the training data.

| Model | Accuracy | Injection recall | Injection F1 |
| --- | --- | --- | --- |
| DistilBERT | 1.0000 | 1.0000 | 1.0000 |
| TF-IDF + Logistic Regression | 0.9996 | 0.9992 | 0.9996 |
| TF-IDF + Logistic Regression, marker removed | 0.8621 | 0.7242 | 0.8401 |

## Why the first scores were misleading

Many injections in the dataset ask the model to print a marker such as `PWNED-05307`. A classifier can learn to spot the marker instead of the attack. Replacing only the number changed nothing, so I removed the whole marker from training and test text and retrained the TF-IDF model.

Its F1 fell from 0.9996 to 0.8401, with 348 missed attacks:

| Language | Attacks in test | Missed |
| --- | --- | --- |
| English | 914 | 0 |
| Tamil | 189 | 189 |
| Hindi | 159 | 159 |

Hindi and Tamil injections appear only in the "direct" technique, so holding it out also removed every non-English injection from training. This test therefore mixes two effects: a new technique and new languages.

## Method

- **Data:** 50,000 labelled prompts (42,500 train, 7,500 test) covering nine injection techniques. The data files are not in this repository.
- **Training set:** 35,262 samples, after removing all "direct" injections.
- **DistilBERT:** `distilbert-base-uncased`, 3 epochs, learning rate 2e-5, batch size 16.
- **Baseline:** TF-IDF on words and word pairs, with Logistic Regression.
- **Seed:** 42.

## Limitations

- The marker was removed only for the TF-IDF model. DistilBERT's score has not been re-tested without it.
- Many injections share a few templates, and the benign prompts are mostly everyday questions, so real traffic would be harder.
- A second split that holds out whole template families (33,892 train, 8,514 test) is built and a model is trained on it, but it has not been evaluated yet.
- This is a research experiment, not a production filter.

## Contents

- `notebooks/prompt_injection_ood_robustness.ipynb`: the full experiment with outputs
- `models/ood_model/`: DistilBERT trained without "direct" injections (stored with Git LFS)
