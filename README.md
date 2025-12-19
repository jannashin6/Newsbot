# NewsBot – Keyword-Based News Article Search (ML)

## Description

**NewsBot** is a machine learning–based news search system implemented in a single Google Colab notebook. It retrieves relevant news articles based on a user-provided keyword by applying Natural Language Processing (NLP) and similarity matching techniques.

## Objective

To build a lightweight keyword-based news article search system using NLP without a full backend or deployment setup.

## Approach

* Text preprocessing (lowercasing, stopword removal, tokenization)
* Feature extraction using **TF-IDF**
* Similarity calculation using **cosine similarity**
* Ranking articles based on relevance to the input keyword

## 🛠️ Tools & Libraries

* Python
* Google Colab
* Scikit-learn
* Pandas
* NumPy
* NLTK

## Project Files

```
newsbot.ipynb   # Google Colab notebook containing the entire project
```

## How to Use

1. Open the `newsbot.ipynb` file in **Google Colab**
2. Run all cells sequentially
3. Enter a keyword when prompted
4. View the most relevant news articles returned by the model

## Dataset

* Uses a preloaded news dataset / API response inside the notebook
* Can be easily replaced with any news dataset

## Future Scope

* Real-time news fetching using APIs
* Semantic search using transformer models
* Web-based UI integration

## Author

**Jannashin**
