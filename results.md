# Results

Test set: 584 messages (55 scam). Stratified 80/10/10 split, seed 42, after removing 140 duplicate messages.

| Model | Scam precision | Scam recall | Scam F1 |
|---|---|---|---|
| TF-IDF + Logistic Regression (balanced) | 0.722 | 0.945 | 0.819 |
| DistilBERT | – | – | – |

## Baseline details
- Caught 52 of 55 scams; 20 false alarms.
- Confusion matrix: [[509, 20], [3, 52]] (rows = true, columns = predicted; not-scam first).
- False alarms: 18 spam, 2 normal messages. 18 of 52 spam (35%) were flagged as scam, vs 2 of 477 normal messages (0.4%). The main confusion is scam vs ordinary spam.
- - Top scam words: `call`, `claim`, `your`, `prize`, `won`, `free`, `you have`, `to claim`, `http`, `www`. Top not-scam words: `me`, `my`, `ok`, `sorry`, `later`.

## Data notes
- 140 duplicates removed before splitting; 95 were scams (68% of duplicates vs 10.7% of the data), which suggests scams are mass-sent as identical text.
- The data includes some Indian content (e.g. "paytm"), so the later Indian-style test is not fully out of domain.

## DistilBERT setup (in progress)
- Model: `distilbert-base-uncased` (WordPiece tokeniser, 30,522-piece vocabulary).
- Same train/val/test split as the baseline, loaded from the saved files.
- Max length 256 tokens: the longest message is 238 tokens (train), 101 (val) and 221 (test), so no message is cut.
