# NLP Assignment — Text Preprocessing & Word Cloud

A beginner-friendly Natural Language Processing (NLP) notebook demonstrating text cleaning, tokenization, stopword removal, word cloud generation, and word-frequency visualization on sample app reviews.

## What This Notebook Does

1. **Loads a sample dataset** of user reviews for an online learning app (including URLs, numbers, and punctuation).
2. **Preprocesses text** using regex and `nltk`:
   - Converts text to lowercase
   - Removes URLs, numbers, and punctuation
   - Tokenizes sentences into words (`word_tokenize`)
   - Filters out English stopwords
3. **Generates a Word Cloud** using `wordcloud` and `matplotlib`.
4. **Visualizes the Top 10 most frequent words** in a horizontal bar chart.

## Project Files

- `Text_Preprocessing_WordCloud.ipynb` — Main Jupyter / Google Colab notebook
- `requirements.txt` — Python dependencies
- `.gitignore` — Ignores temporary notebook/Python files

## How to Run

### Option 1: Google Colab (Recommended)
1. Upload `Text_Preprocessing_WordCloud.ipynb` to Google Colab (or open it directly from your GitHub repo via Colab).
2. Run each cell in order from top to bottom.

### Option 2: Local Jupyter Notebook
```bash
pip install -r requirements.txt
jupyter notebook Text_Preprocessing_WordCloud.ipynb
```

## Tools Used

- Python
- Pandas
- NLTK
- WordCloud
- Matplotlib
