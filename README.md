# UAS Kecerdasan Buatan — NLP Sentiment Analysis (2 Model)

Project UAS mata kuliah **TIF701 – Kecerdasan Buatan** (TA 2025/2026).

## Studi Kasus
**Natural Language Processing (NLP)**: Klasifikasi sentimen (positif/negatif) dari teks review.

## Dataset (Kaggle)
Gunakan dataset Kaggle: **IMDB Dataset of 50K Movie Reviews**
- Cari di Kaggle: *“IMDB Dataset of 50K Movie Reviews”*
- File yang umum: `IMDB Dataset.csv` (kolom: `review`, `sentiment`)

> Setelah diunduh, letakkan file CSV di root folder repo dan rename menjadi `dataset.csv` (atau ubah path di notebook).

## Metode / Model yang Dibandingkan
- Model 1: **Multinomial Naive Bayes** (TF-IDF)
- Model 2: **Logistic Regression** (TF-IDF)

## Tools
- Python
- Pandas, NumPy
- scikit-learn
- Matplotlib

## Cara Menjalankan
1. Buka `uas-praktek.ipynb` di Jupyter/Colab
2. Pastikan `dataset.csv` ada di folder yang sama
3. Jalankan semua cell

## Output
Notebook akan menampilkan:
- EDA singkat
- Pre-processing + Feature Engineering (TF-IDF)
- Training 2 model
- Evaluasi (Accuracy, Precision/Recall/F1, Confusion Matrix)
- Analisis perbandingan model
