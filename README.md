# Nobel Peace Prize Speeches — Decade-wise Text Analytics

## Project Overview

This project performs a comprehensive Natural Language Processing (NLP) analysis of Nobel Peace Prize acceptance speeches spanning ten decades, from the 1930s to the 2020s. The goal is to uncover the evolving values, ideologies, and moral priorities reflected by laureates over ninety years, and to connect those findings to the United Nations Sustainable Development Goals (SDGs).

The analysis is structured decade-wise, with a dedicated Jupyter notebook for each decade, all following the same systematic NLP pipeline.

---

## Repository Structure

```
├── data/
│   ├── 1930s.txt
│   ├── 1940s.txt
│   ├── 1950s.txt
│   ├── 1960s.txt
│   ├── 1970s.txt
│   ├── 1980s.txt
│   ├── 1990s.txt
│   ├── 2000s.txt
│   ├── 2010s.txt
│   └── 2020s.txt
├── notebooks/
│   ├── 1930s_Nobel_Analysis.ipynb
│   ├── 1940s_Nobel_Analysis.ipynb
│   ├── 1950s_Nobel_Analysis.ipynb
│   ├── 1960s_Nobel_Analysis.ipynb
│   ├── 1970s_Nobel_Analysis.ipynb
│   ├── 1980s_Nobel_Analysis.ipynb
│   ├── 1990s_Nobel_Analysis.ipynb
│   ├── 2000s_Nobel_Analysis.ipynb
│   ├── 2010s_Nobel_Analysis.ipynb
│   └── 2020s_Nobel_Analysis.ipynb
├── report/
│   └── Nobel_Peace_Prize_TextAnalytics_Report.docx
└── README.md
```

---

## Decades Covered

| Decade | Key Laureates / Context |
|--------|------------------------|
| 1930s | Nathan Söderblom, Nansen Office — Church, internationalism, refugees |
| 1940s | International Committee of the Red Cross — Humanitarian law, WWII |
| 1950s | Ralph Bunche, Lester Pearson — UN, Cold War, atomic age |
| 1960s | Albert Lutuli, Martin Luther King Jr. — Civil rights, decolonisation |
| 1970s | Norman Borlaug, Amnesty International — Green Revolution, human rights |
| 1980s | Lech Wałęsa — Solidarity, labour rights, resistance to authoritarianism |
| 1990s | Nelson Mandela, Aung San Suu Kyi — Apartheid, democracy, reconciliation |
| 2000s | Jimmy Carter, Wangari Maathai — Environment, diplomacy, global security |
| 2010s | Malala Yousafzai, ICAN — Education, women's rights, nuclear disarmament |
| 2020s | Maria Ressa, Dmitry Muratov — Press freedom, disinformation, democracy |

---

## NLP Pipeline

Every notebook follows the same structured pipeline, covering all three units of the course syllabus.

### Unit I — Text Preprocessing
- **Custom Stop Word Removal** — Standard NLTK stop words extended with 30+ domain-specific high-frequency but low-meaning words (e.g., *peace*, *world*, *nations*, *must*, *shall*), applied first so all downstream steps benefit from cleaner tokens
- **Sentence Tokenisation** — NLTK Punkt tokeniser
- **Word Tokenisation** — Alphabetic filtering
- **Stemming** — Porter Stemmer
- **Lemmatisation** — WordNet Lemmatiser
- **Word Frequency Analysis** — Top 20 terms with bar chart and word cloud

### Unit II — Text Mining & Sentiment Analysis
- **Bag of Words (BoW)** — CountVectorizer, 500 features
- **TF-IDF** — TfidfVectorizer, top 15 terms visualised
- **N-grams** — Bigrams (top 20) and Trigrams (top 15) with charts
- **Word2Vec Embeddings** — Gensim, vector size 100, window 5, 10 epochs
- **Sentiment Analysis** — TextBlob polarity and subjectivity scoring; pie chart and scatter plot
- **Naive Bayes Classifier** — MultinomialNB on TF-IDF features with 75/25 split
- **SVM Classifier** — LinearSVC on TF-IDF features for comparison

### Unit III — Advanced Text Analytics
- **LDA Topic Modelling** — 5 topics, 20 iterations, visualised as per-topic bar charts
- **LSA Topic Modelling** — TruncatedSVD, 5 components
- **K-Means Clustering** — 4 clusters on SVD-reduced TF-IDF vectors, 2D scatter plot
- **Hierarchical Clustering** — Agglomerative, 4 clusters, side-by-side comparison with K-Means
- **Named Entity Recognition (NER)** — NLTK MaxEnt chunker (PERSON, ORGANISATION, LOCATION, GPE)
- **Extractive Summarisation** — LSA Summariser and LexRank Summariser (Sumy), 5 sentences each

---

## SDG Connections

The findings are mapped to the UN Sustainable Development Goals (2030 Agenda):

| Decade | Primary SDGs |
|--------|-------------|
| 1930s | SDG 10 (Reduced Inequalities), SDG 16 (Peace & Justice) |
| 1940s | SDG 16 (Peace & Justice), SDG 3 (Good Health) |
| 1950s | SDG 16, SDG 17 (Partnerships for the Goals) |
| 1960s | SDG 10 (Reduced Inequalities), SDG 16 |
| 1970s | SDG 2 (Zero Hunger), SDG 10, SDG 16 |
| 1980s | SDG 8 (Decent Work & Economic Growth), SDG 10, SDG 16 |
| 1990s | SDG 10 (Reduced Inequalities), SDG 16 |
| 2000s | SDG 13 (Climate Action), SDG 16, SDG 17 |
| 2010s | SDG 4 (Quality Education), SDG 5 (Gender Equality) |
| 2020s | SDG 16 (Peace & Justice), SDG 10, SDG 17 |

---

## Requirements

All notebooks are designed to run on **Google Colab** with no manual setup. The first cell of each notebook installs all required libraries automatically:

```
nltk
gensim
textblob
sumy
scikit-learn
matplotlib
wordcloud
```

---

## How to Run

1. Upload the relevant `.txt` data file to your Google Drive under the path:
   ```
   /content/24030302036_Final_Project/<decade>s.txt
   ```
2. Open the corresponding `.ipynb` file in Google Colab.
3. Run all cells from top to bottom — libraries install automatically in the first cell.
4. Each notebook is fully self-contained and produces all visualisations inline.

---

## Key Findings

- **SDG 16** (Peace, Justice and Strong Institutions) is the most consistently linked SDG across all ten decades, present in every laureate's discourse regardless of era.
- **Sentiment polarity** peaked in the 1990s (+0.27), driven by post-apartheid optimism, and was lowest in the 2020s (+0.08), reflecting the crisis in global press freedom.
- **Thematic evolution** moves from ecclesiastical and institutional internationalism (1930s–1950s) → rights-based liberation (1960s–1970s) → democratic transitions (1980s–1990s) → planetary and digital-era threats (2000s–2020s).
- The words **justice, freedom, dignity**, and **rights** appear in the top TF-IDF terms across all ten decades — the enduring moral vocabulary of Nobel Peace Prize discourse.
- **NER analysis** reveals a geographical expansion from a European institutional nexus in early decades to a genuinely global entity landscape by the 2020s.

---

## Report

A full written report (14 pages) is included in the `report/` folder covering:
1. Project Objective
2. Methods Incorporated
3. Decade-wise Analysis & Findings
4. Insights, SDG Connections & Conclusion
5. Visualisation Descriptions
6. References

---

## Course Information

**Course:** Text Analytics
**Enrolment No:** 24030302036
**Academic Year:** 2025–26
**Platform:** Google Colab (Python 3.10)

---

## References

- Nobel Prize Outreach AB. Nobel Peace Prize Laureates – Acceptance Speeches. https://www.nobelprize.org
- Bird, Klein & Loper (2009). *Natural Language Processing with Python.* O'Reilly Media.
- Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python. *JMLR*, 12, 2825–2830.
- Blei, Ng & Jordan (2003). Latent Dirichlet Allocation. *JMLR*, 3, 993–1022.
- Mikolov et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
- United Nations (2015). Transforming Our World: The 2030 Agenda for Sustainable Development. A/RES/70/1.
- Erkan & Radev (2004). LexRank: Graph-based Lexical Centrality as Salience in Text Summarization. *JAIR*, 22, 457–479.
