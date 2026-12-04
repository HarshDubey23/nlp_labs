# NLP labs

Four notebooks on text preprocessing, sentiment analysis, and language modelling. The last notebook builds a GPT-2 decoder in PyTorch and loads pretrained weights into it.

| Notebook | What you can try |
| --- | --- |
| [1 · Clean film reviews](NLP_lab_1.ipynb) | Follow one review through lowercasing, contraction expansion, and punctuation removal. Start with three built-in examples or supply an `IMDB_dataset.csv` with a `review` column. |
| [2 · Process the Brown corpus](NLP_lab_2.ipynb) | Compare tokenisation, stop-word removal, stemming, and lemmatisation on the first 10,000 sentences. |
| [3 · Compare whole-review and aspect sentiment](BERT_Sentiment_ABSA_lab_3.ipynb) | Give a restaurant review with praise for the food and criticism of the service. Compare a pretrained sentiment classifier's overall label with a prediction for each aspect. |
| [4 · Build a GPT-2 decoder](lab_4.ipynb) | Implement causal attention, residual blocks, and weight tying. Generate text with the randomly initialised model, load pretrained GPT-2 weights, then compare decoding strategies on the same prompt. |

## Running the notebooks

Open a notebook in Jupyter or Google Colab and run the cells in order. Use a fresh Colab runtime for lab 3 and follow its install and restart instructions. Labs 2–4 download corpora or model files on first use.

Lab 2 needs the spaCy English model. Install it in the notebook environment with `%pip install spacy` and `!python -m spacy download en_core_web_sm` if needed. For lab 4, install `torch`, `transformers`, `huggingface_hub`, and `safetensors`.

[License](LICENSE)
