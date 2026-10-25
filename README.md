<div align="center">

# 🧠 Applied NLP & Transformer Laboratories
### Foundational Text Representations, Word Embeddings, BERT & Aspect-Based Sentiment Analysis

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?logo=pytorch)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-Transformers-FFD21E?logo=huggingface)](https://huggingface.co/)
[![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-F37626?logo=jupyter)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#)

*A progressive curriculum of Natural Language Processing implementations from classical lexical representations to fine-tuned transformer architectures.*

---

</div>

## 📚 Curriculum & Lab Breakdown

### 🔬 Lab 1: Text Normalization & Classical Feature Engineering
* **Notebook:** `NLP_lab_1.ipynb`
* **Core Topics:**
  * Deterministic text cleaning, tokenization pipelines, stop-word filtering, and morphological lemmatization.
  * N-Gram language modeling and vocabulary construction.
  * Term Frequency–Inverse Document Frequency (TF-IDF) feature weighting and sparse vector space representations.
  * Evaluation on text classification tasks using linear baselines.

### 🔬 Lab 2: Dense Distributed Representations & Vector Semantics
* **Notebook:** `NLP_lab_2.ipynb`
* **Core Topics:**
  * Continuous Bag of Words (CBOW) and Skip-Gram Word2Vec training mechanics.
  * Pretrained GloVe (Global Vectors for Word Representation) loading and space alignment.
  * Vector arithmetic (e.g., `King - Man + Woman = Queen`) and geometric cosine distance evaluation.
  * Dimension reduction and semantic clustering visualization (t-SNE / PCA).

### 🔬 Lab 3: Modern Transformers & Aspect-Based Sentiment Analysis (ABSA)
* **Notebook:** `BERT_Sentiment_ABSA_lab_3.ipynb`
* **Core Topics:**
  * Bidirectional Encoder Representations from Transformers (BERT) architecture and contextual embeddings.
  * Subword WordPiece tokenization and attention mask handling.
  * Fine-tuning `bert-base-uncased` for fine-grained sentiment classification.
  * **Aspect-Based Sentiment Analysis (ABSA):** Multi-task classification identifying both target entities/aspects and their contextual polarity within complex sentences.

### 🔬 Lab 4: Sequence Modeling & Fine-Tuning
* **Notebook:** `lab_4.ipynb`
* **Core Topics:**
  * Recurrent and sequence-to-sequence neural network baselines (LSTM / GRU).
  * Sequence classification with Hugging Face Trainer API and PyTorch Lightning.
  * Performance benchmarking: Accuracy, Precision, Recall, Macro-F1, and Confusion Matrices.

---

## 🛠️ Tech Stack & Libraries

- **Deep Learning Framework:** PyTorch
- **Transformers & Tokenization:** Hugging Face `transformers`, `tokenizers`, `datasets`
- **Classical NLP & Tokenization:** NLTK, spaCy
- **Scientific Computing & ML:** NumPy, Scikit-Learn, SciPy
- **Visualization:** Matplotlib, Seaborn

---

## 🚀 How to Run Locally

### 1. Clone & Set Up Environment

```bash
git clone https://github.com/HarshDubey23/nlp_labs.git
cd nlp_labs
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install torch transformers datasets scikit-learn nltk jupyter matplotlib seaborn
```

### 2. Launch Jupyter Notebooks

```bash
jupyter notebook
```
*Open any notebook (`.ipynb`) and run cells interactively.*

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.
