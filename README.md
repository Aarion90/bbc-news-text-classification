# News topic classification (NLP essentials)

Automatically assigning BBC news articles to five topics: business, entertainment, politics, sport, tech.

**Dataset:** BBC News (D. Greene & P. Cunningham, *Practical Solutions to the Problem of Diagonal Dominance in Kernel Document Clustering*, ICML 2006). 2,127 articles after removing 98 duplicates. The data is downloaded at run time and not redistributed here.

**Topics:** text cleaning · stop words · light lemmatization · bag-of-words vs TF-IDF · n-grams · Multinomial Naive Bayes · logistic regression · linear SVM · stratified CV · confusion matrix & error analysis · model interpretation (most informative words).

## Results

| Model | CV macro-F1 | Test accuracy | Test macro-F1 |
|---|---|---|---|
| TF-IDF + Logistic Regression | 0.975 | 0.988 | 0.988 |
| TF-IDF (1-2 grams) + Linear SVM | 0.975 | 0.986 | 0.986 |
| TF-IDF (1-2 grams) + Logistic Regression | 0.973 | 0.986 | 0.986 |
| BoW + Naive Bayes | 0.972 | 0.984 | 0.983 |
| TF-IDF + Naive Bayes | 0.961 | 0.977 | 0.976 |

Best model: **TF-IDF + Logistic Regression**.

![Confusion matrix](images/confusion_matrix.png)

## Most informative words per topic (logistic regression weights)
- **business:** firm, bank, company, economic, market, price, share, investment
- **entertainment:** film, star, music, singer, album, band, award, actor
- **politics:** minister, party, labour, tory, government, blair, secretary, election
- **sport:** club, match, cup, player, coach, season, play, win
- **tech:** computer, user, technology, software, online, game, website, people

## Key findings
- A TF-IDF plus linear model baseline is fast, explainable and very strong, about 98–99% accuracy. It is worth building before trying deep learning.
- Bigrams did not help on this dataset. With TF-IDF features, linear models beat Naive Bayes.
- The few errors are genuinely ambiguous articles, e.g. business vs politics (economic policy) or tech vs entertainment (games, music streaming).

## Repository structure
```
notebooks/bbc_news_classification.ipynb  full analysis (executed, with outputs)
images/                                  figures used in this README
results/metrics.json                     metrics and top words
data/raw/                                dataset is downloaded here at run time (git-ignored)
```

## Run it

```bash
git clone https://github.com/Aarion90/bbc-news-text-classification.git
cd bbc-news-text-classification
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/bbc_news_classification.ipynb
```

---
*Built while attending the AI Engineering Bootcamp at Big Blue Data Academy — an independent practice project on a public dataset.*
*Author: Angelos Stavrakoglou · [LinkedIn](https://www.linkedin.com/in/angelos-stavrakoglou-768286411) · [GitHub](https://github.com/Aarion90) · License: MIT*
