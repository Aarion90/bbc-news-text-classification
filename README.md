<p align="center"><img src="images/header.svg" alt="News topic classification (NLP essentials)" width="100%"></p>

<p align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-3DA639?style=for-the-badge) [![nbviewer](https://img.shields.io/badge/view-notebook-E66581?style=for-the-badge&logo=jupyter&logoColor=white)](https://nbviewer.org/github/Aarion90/bbc-news-text-classification/blob/main/notebooks/bbc_news_classification.ipynb)

</p>

<h3 align="center">News topic classification (NLP essentials)</h3>

Automatically assigning BBC news articles to five topics: business, entertainment, politics, sport, tech.

<table align="center"><tr>
<td align="center" width="25%"><h2>🎯<br>98.8%</h2><sub>test accuracy</sub></td>
<td align="center" width="25%"><h2>📰<br>2,127</h2><sub>articles</sub></td>
<td align="center" width="25%"><h2>🏷️<br>5</h2><sub>topics</sub></td>
<td align="center" width="25%"><h2>🔁<br>0.975</h2><sub>CV macro-F1</sub></td>
</tr></table>

**Dataset:** BBC News (D. Greene & P. Cunningham, *Practical Solutions to the Problem of Diagonal Dominance in Kernel Document Clustering*, ICML 2006). 2,127 articles after removing 98 duplicates. The data is downloaded at run time and not redistributed here.

**Topics:** text cleaning · stop words · light lemmatization · bag-of-words vs TF-IDF · n-grams · Multinomial Naive Bayes · logistic regression · linear SVM · stratified CV · confusion matrix & error analysis · model interpretation (most informative words).

## 📊 Results

| Model | CV macro-F1 | Test accuracy | Test macro-F1 |
|---|---|---|---|
| TF-IDF + Logistic Regression | 0.975 | 0.988 | 0.988 |
| TF-IDF (1-2 grams) + Linear SVM | 0.975 | 0.986 | 0.986 |
| TF-IDF (1-2 grams) + Logistic Regression | 0.973 | 0.986 | 0.986 |
| BoW + Naive Bayes | 0.972 | 0.984 | 0.983 |
| TF-IDF + Naive Bayes | 0.961 | 0.977 | 0.976 |

Best model: **TF-IDF + Logistic Regression**.

<p align="center"><img src="images/confusion_matrix.png" alt="Confusion matrix" width="85%"></p>
## 🔤 Most informative words per topic (logistic regression weights)
- **business:** firm, bank, company, economic, market, price, share, investment
- **entertainment:** film, star, music, singer, album, band, award, actor
- **politics:** minister, party, labour, tory, government, blair, secretary, election
- **sport:** club, match, cup, player, coach, season, play, win
- **tech:** computer, user, technology, software, online, game, website, people

## 💡 Key findings
- A TF-IDF plus linear model baseline is fast, explainable and very strong, about 98–99% accuracy. It is worth building before trying deep learning.
- Bigrams did not help on this dataset. With TF-IDF features, linear models beat Naive Bayes.
- The few errors are genuinely ambiguous articles, e.g. business vs politics (economic policy) or tech vs entertainment (games, music streaming).

## 🗂️ Repository structure
```
notebooks/bbc_news_classification.ipynb  full analysis (executed, with outputs)
images/                                  figures used in this README
results/metrics.json                     metrics and top words
data/raw/                                dataset is downloaded here at run time (git-ignored)
```

## ▶️ Run it

```bash
git clone https://github.com/Aarion90/bbc-news-text-classification.git
cd bbc-news-text-classification
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/bbc_news_classification.ipynb
```

<p align="center"><img src="images/footer.svg" width="100%"></p>

<p align="center"><sub>Built while attending the <b>AI Engineering Bootcamp at Big Blue Data Academy</b> — an independent practice project on a public dataset.<br>
Made by <b>Angelos Stavrakoglou</b> · <a href="https://www.linkedin.com/in/angelos-stavrakoglou-768286411">LinkedIn</a> · <a href="https://github.com/Aarion90">more projects</a> · MIT License</sub></p>
