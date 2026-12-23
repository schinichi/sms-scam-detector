# sms-scam-detector

Learning project (Dec 2026 – Jan 2027): can a model tell SMS scams (smishing) apart from ordinary spam and normal messages? Work in progress.

## Data
mishra, sandhya; Soni, Devpriya (2022), “SMS PHISHING DATASET FOR MACHINE LEARNING AND PATTERN RECOGNITION”, Mendeley Data, V1, doi: 10.17632/f45bkkt8pr.1
- 5,971 messages: 4,844 ham, 489 spam, 638 smishing
- Task: scam (smishing = 1) vs not-scam (spam + ham = 0). 10.7% scam.

## Notes so far
- Observation: smishing uses second-person words ("you", "your") more than spam (6.7% vs 3.9% of words), close to normal messages (5.4%). Scams may imitate personal messages.

## Plan
1. TF-IDF + Logistic Regression baseline
2. Fine-tune DistilBERT
3. Error analysis + test on Indian-style scam texts
