# DM Exam Drill

Exam-style practice questions for the graduate **Data Mining** course (NTHU ISA 5810, Sessions 1–10), modelled on the Fall 2019 final.
**Live version:** https://pablolescabo.github.io/dm-exam-drill/

Short scenario questions, no calculations: you justify a choice, as in the real exam. Each question has hints, key points and an expected answer with the reasoning behind it.

**58 questions**:
- Data (9): attribute types, missing values, duplicates, similarity measures, curse of dimensionality, boxplots, sampling, multimodal embeddings
- Classification (11): choosing metrics, overfitting, decision trees, Random Forest, ROC/AUC, Naive Bayes, Bayesian networks, kNN / SVM, CNN, significance
- Text mining (16): TF-IDF, Word2Vec (CBOW / skip-gram), NER, bootstrapping, attention, multi-head attention, BERT, GPT, RLHF, RAG, BERTopic, GraphRAG, GNNs, TextRank
- Clustering (11): K-means limits, DBSCAN, SNN, linkages (MIN / MAX / Group Avg / Ward), K-medoids, choosing k, validity, outliers
- Association rules (9): FP-tree, Apriori, FP-growth, lift, closed / maximal itemsets, minsup, Simpson's paradox, multilevel rules
- Mixed (2): KDD process, end-to-end project design

Questions tagged **New this year** cover 2026 topics that were not in the 2019 exam.

## Use
Open `index.html` in any browser (single file, no build step; only Google Fonts load from outside).
- Filter by chapter, or show only the new topics.
- **Hint / Key points / Expected answer** buttons on every question.
- Rate yourself (Nailed it / Partly / Review again); progress is kept in your browser's localStorage, and **Drill only questions to review** replays the weak ones.
- Keyboard: N next, P previous, H hint, K key points, A answer.

## Develop
All questions live in the `Q` array inside the `<script>` of `index.html`. Each entry is `{id, ch, m, n?, echo?, fig?, q, h[], k[], a, w}`: chapter, marks, new-topic flag, matching sample-exam question, optional figure, question, hints, key points, answer, and why.
Figures are generated as SVG by the functions in `FIG`.

Found an error? Open an issue or a pull request.

## License
MIT
