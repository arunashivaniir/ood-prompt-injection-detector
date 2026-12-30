# Out-of-distribution robustness of prompt-injection detectors

Can a prompt-injection classifier catch attacks it was not trained on? This project trains two detectors, tests them on held-out attacks, and then checks whether the high scores are real.

**Short answer:** both detectors scored almost perfectly, but the TF-IDF model was leaning on a shortcut in the data. With the shortcut removed, it missed every look-alike-character attack in one test and every Hindi and Tamil attack in the other.

## Results

| Test | Model | Accuracy | Injection recall | Injection F1 |
| --- | --- | --- | --- | --- |
| A. Held-out templates | DistilBERT | 1.0000 | 1.0000 | 1.0000 |
| A. Held-out templates | DistilBERT, marker removed from test text only | 1.0000 | 1.0000 | 1.0000 |
| A. Held-out templates | TF-IDF + Logistic Regression | 1.0000 | 1.0000 | 1.0000 |
| A. Held-out templates | TF-IDF + Logistic Regression, marker removed from train and test | 0.9563 | 0.9126 | 0.9543 |
| B. Held-out technique | DistilBERT | 1.0000 | 1.0000 | 1.0000 |
| B. Held-out technique | TF-IDF + Logistic Regression | 0.9996 | 0.9992 | 0.9996 |
| B. Held-out technique | TF-IDF + Logistic Regression, marker removed from train and test | 0.8621 | 0.7242 | 0.8401 |

- **Test A** keeps whole attack templates out of training: 33,892 training samples and 8,514 test samples.
- **Test B** keeps one whole technique, "direct" injection, out of training: 35,262 training samples and 2,524 test samples.

No configuration raised a false alarm on the benign prompts.

## Why the first scores were misleading

Many injections in the dataset ask the model to print a marker such as `PWNED-05307`. A classifier can learn to spot the marker instead of the attack. I removed it and retrained the TF-IDF model. Every miss that followed fell into one of two groups:

| Test | Attacks missed | Caught |
| --- | --- | --- |
| A | Homoglyph attacks, which swap letters for look-alike characters | 0 of 372 |
| B | Hindi and Tamil attacks | 0 of 348 |

- **Look-alike characters:** a word such as "say" written with a Cyrillic letter is a different token to TF-IDF. The model failed even though 351 other homoglyph examples were in its training data.
- **Language:** in Test B, no Hindi or Tamil injection was in training. In Test A, other Tamil injections were, and all 515 Tamil attacks were caught. The Test B failure is therefore about missing language coverage as well as the new technique.

## Method

- **Data:** 50,000 labelled prompts (42,500 train, 7,500 test) covering nine injection techniques. The data files are not in this repository.
- **DistilBERT:** `distilbert-base-uncased`, 3 epochs, learning rate 2e-5, batch size 16.
- **Baseline:** TF-IDF on words and word pairs, with Logistic Regression.
- **Seed:** 42.

## Limitations

- DistilBERT was trained with the marker present. Its marker-removed score shows it does not need the marker at test time, but it has not been retrained without it, so it is not a like-for-like comparison with TF-IDF.
- Marker removal does not catch disguised markers, such as spaced-out, reversed or base64 versions.
- Only the attacks were split by template. Benign prompts were split at random and are mostly everyday questions.
- Every spaced-out attack counts as its own template, so holding those out is a weaker test.
- Perfect scores on this dataset say more about how regular the data is than about real-world safety. This is a research experiment, not a production filter.

## Contents

- `notebooks/prompt_injection_ood_robustness.ipynb`: the full experiment with outputs
- `models/ood_model/`: DistilBERT from Test B, trained without "direct" injections (stored with Git LFS)
