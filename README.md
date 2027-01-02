# sms-scam-detector

Learning project (Dec 2026 – Jan 2027): can a model tell SMS scams (smishing) apart from ordinary spam and normal messages? Work in progress.

## Motivation
Scam text messages (smishing) try to get people to click a link, call a number or share details. The best-known SMS dataset labels scams and ordinary adverts alike as "spam", yet a scam does far more harm than an advert. This project asks whether a model can tell scams apart from ordinary spam, and where it fails. It also tests the model on hand-written Indian-style scams (KYC updates, parcel and electricity-bill alerts) to see how well it carries over. It builds on my MTech thesis on social-engineering scams.

## Data
mishra, sandhya; Soni, Devpriya (2022), “SMS PHISHING DATASET FOR MACHINE LEARNING AND PATTERN RECOGNITION”, Mendeley Data, V1, doi: 10.17632/f45bkkt8pr.1
- 5,971 messages: 4,844 ham, 489 spam, 638 smishing
- Task: scam (smishing = 1) vs not-scam (spam + ham = 0). 10.7% scam.

## Results so far
Baseline (TF-IDF + Logistic Regression): scam F1 0.819 (precision 0.722, recall 0.945) on a 584-message test set. Details in [results.md](results.md).

## Notes so far
- Smishing uses second-person words ("you", "your") more than spam (6.7% vs 3.9% of words), close to normal messages (5.4%). Scams may imitate personal messages.
- 140 duplicate messages removed before splitting; 95 were scams, which suggests scams are mass-sent as identical text.
- The baseline's main confusion is scam vs ordinary spam: 35% of spam was flagged as scam, vs 0.4% of normal messages.
- The baseline missed 3 of 55 test scams: two "missed call" lures that ask you to ring a number (no link or prize), and one premium-rate chat message with its number split by dots. That last one reads like ordinary spam, so the scam/spam line is fuzzy even in the human labels.
- DistilBERT's tokeniser has no whole-word entry for Indian terms: "paytm" becomes pay + ##tm and "kyc" becomes ky + ##c, so the model must learn their meaning from the training data.

## How to run
1. Download the dataset from [Mendeley Data](https://data.mendeley.com/datasets/f45bkkt8pr/1) (CC BY 4.0) and save the CSV in Google Drive as `MyDrive/sms-scam/sms_phishing.csv`.
2. Open the notebooks in Google Colab, in order:
   - `01_data.ipynb`: load the data, add scam labels, explore
   - `02_baseline.ipynb`: remove duplicates, split 80/10/10, TF-IDF + Logistic Regression baseline (saves `train/val/test.csv` to Drive)
   - `03_distilbert.ipynb`: DistilBERT (in progress)
3. Libraries are listed in `requirements.txt` (all preinstalled in Colab).

## Limitations 
- Small test set: 55 scams, so each missed scam moves recall by about 2 points.
- Labels: the scam/spam line is fuzzy even in the human labels (e.g. a premium-rate chat message labelled smishing).
- English only. Some Indian content is in the training data (e.g. "paytm"), so the later Indian-style test is not fully out of domain.
- The dataset was published in 2022; scam styles change quickly.
  
## Plan
1. ~~TF-IDF + Logistic Regression baseline~~ (done)
2. Fine-tune DistilBERT
3. Error analysis + test on Indian-style scam texts

## References
- Sanh, V., Debut, L., Chaumond, J. & Wolf, T. (2019). DistilBERT, a distilled version of BERT: smaller, faster, cheaper and lighter. arXiv:1910.01108.
- Dataset: see the Data section above (Mishra & Soni, 2022, CC BY 4.0).
