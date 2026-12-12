# SMS Review Assistant model bundle

Trained artifacts for an English SMS screening course prototype. The application compares a Neural Bag-of-Words network with TF-IDF plus Multinomial Naive Bayes. It supports a human review workflow; it does not verify scams or automatically delete messages.

## Download

Download `SMSReview_model_bundle.zip` from the **v1.0** release:

https://github.com/Ragnaroos/sms-review-model/releases/download/v1.0/SMSReview_model_bundle.zip

SHA-256: `81b408db96b0759cc30f3f4ca864060f6e72fd37499e8b2149743cd85e2e019a`

The archive contains `nbow.pt`, `naive_bayes.joblib`, `vocab.json`, `config.json`, `summary.json`, and `validation_thresholds.json`. Extract these files into the `artifacts/` directory of the separately supplied course project. Run the application from that project's root with:

```bash
python -m uvicorn application.main:app --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000 for the interface or http://127.0.0.1:8000/docs for the API. This repository distributes models only; the application source is submitted separately. Use Python 3.13, PyTorch 2.8.0 and scikit-learn 1.6.1, matching the recorded training environment. Load serialized models only from trusted sources and verify the checksum before loading.

## Data and evaluation

Source: Almeida, T. and Hidalgo, J. (2011), *SMS Spam Collection*, UCI Machine Learning Repository, https://doi.org/10.24432/C5CC84. UCI lists the dataset under CC BY 4.0. The archive's original readme and attribution are retained in the course project. No raw messages or lecture materials are hosted here.

The raw download contains 5,574 labeled messages. Token normalization, removal of two records with no usable tokens, and representation-based deduplication leave 5,098 messages. A stratified split with seed 42 gives 3,568 training, 765 validation and 765 test messages. Vocabulary and TF-IDF fitting use training data only. The NBoW checkpoint and both thresholds are selected with validation data.

| Model | Threshold | Test accuracy | Spam precision | Spam recall | Spam F1 | ROC AUC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| NBoW | 0.81 | 0.9739 | 0.8876 | 0.8876 | 0.8876 | 0.9876 |
| TF-IDF + Naive Bayes | 0.21 | 0.9830 | 0.9318 | 0.9213 | 0.9266 | 0.9886 |

NBoW has 2,928 vocabulary entries, 64-dimensional embeddings, two 64-unit hidden layers, ReLU activations, dropout 0.3 and padding-aware mean pooling. It was trained from scratch. The lowest validation loss occurred at epoch 3 of 30. Scores are not calibrated probabilities. This is one split of an older English SMS corpus, not evidence of performance on current messages or other languages.

AI assistance: OpenAI Codex assisted with implementation, debugging, testing and documentation. Evaluation values come from the saved executed experiment.
