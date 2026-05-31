# Spam / Ham / Smishing Detector

A machine learning project for classifying SMS messages into three categories: legitimate messages (ham), commercial spam, and smishing (SMS phishing). Built with scikit-learn and presented through a desktop GUI.

---

## Overview

This project trains and evaluates multiple NLP classification models on a balanced dataset of SMS messages. The classifier distinguishes between three classes:

- **Ham** — legitimate, personal messages
- **Spam** — unsolicited commercial messages (e.g. ringtone promotions, subscription offers)
- **Smishing** — SMS phishing attempts, including prize fraud and bank/account impersonation

On first run, models are trained automatically and saved to disk. Subsequent runs load the saved models instantly and launch the graphical interface.

---

## Repository Structure

```
spam_detector_nlp/
├── spam_detector.py                              # Main script: training pipeline and GUI
├── Spam_Ham_Smishing_Detection.ipynb             # Exploratory notebook
├── spam_detector_documentation.pdf              # Full project documentation
├── tricky samples to try.txt                    # Edge-case test messages
├── A Balanced Dataset for Spam and Smishing Detection/
│   └── Dataset_10191.csv                        # Primary dataset (10,191 samples)
├── saved_models_final/                          # Persisted trained models (auto-generated)
└── Visualizations/                              # Output charts and confusion matrices
```

---

## Models

Six classifiers are trained and evaluated. Each is tested independently, and a majority vote determines the final verdict in the GUI:

- Logistic Regression
- Random Forest
- Support Vector Machine (LinearSVC with calibration)
- Naive Bayes (Multinomial)
- Decision Tree
- K-Nearest Neighbors

---

## Feature Engineering

Classification uses a hybrid feature representation combining:

**TF-IDF** — trigram-level bag-of-words with up to 6,000 features and sublinear TF scaling.

**Hand-crafted features (25 total)** — grouped into three categories:

- Raw signals: URL presence, email address, phone number, shortcode, bank brand names, keyword group membership (spam commercial, smishing prize, smishing bank, ham)
- Interaction features: prize-and-phone co-occurrence, bank brand with contact info, commercial offer with shortcode, and others
- Style signals: urgency word count, caps ratio, exclamation marks, word count, currency symbols, short URLs, casual tone markers

The hand-crafted features are scaled with `MaxAbsScaler` and horizontally stacked with the TF-IDF matrix before training.

---

## Requirements

- Python 3.8 or higher
- numpy
- scipy
- scikit-learn
- pandas
- tkinter (included with standard Python on most platforms)

Install dependencies:

```bash
pip install numpy scipy scikit-learn pandas
```

---

## Usage

```bash
python spam_detector.py
```

**First run:** trains all six models on the dataset (approximately 2 minutes), then opens the GUI.

**Subsequent runs:** loads saved models from `saved_models_final/` and opens the GUI immediately.

If predictions appear incorrect or models behave unexpectedly, delete the `saved_models_final/` directory and rerun to retrain from scratch.

---

## GUI

The desktop interface allows you to:

- Type or paste any SMS message for classification
- View the predicted label and confidence from each of the six models
- See a majority-vote verdict banner
- Load preset sample messages (ham, spam, prize smishing, bank smishing, tricky edge cases)
- Inspect which hand-crafted features fired for the input message

---

## Dataset

The dataset (`Dataset_10191.csv`) contains 10,191 balanced SMS samples labeled as ham, spam, or smishing. A set of manually authored hard samples is appended during training to improve performance on edge cases such as:

- Casual messages that contain words like "won" or "free" without being spam
- Earn-from-home spam that lacks typical SMS shortcodes
- Bank phishing messages with spoofed brand names and URLs

---

## Project Context

Developed as part of an NLP course project (Spring 2025-2026) under the supervision of Dr. Wafaa Samy.

---

## License

This repository does not currently include a license file. Please contact the repository owner before reusing or redistributing any part of this project.
