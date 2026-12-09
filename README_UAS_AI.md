# Prototipe Skrining Awal Indikasi Penyakit Jantung

Proyek UAS Praktikum Kecerdasan Buatan.

- **Dataset:** UCI Heart Disease (empat *cohort*: Cleveland, Hungary, Switzerland, VA Long Beach)
- **Model skenario skrining:** Random Forest (*tuned*)
- **Threshold operasional dari training:** `0.4539`

## Hasil Test Set
- **Recall:** `0.8235`
- **Precision:** `0.8000`
- **F1:** `0.8116`
- **ROC-AUC:** `0.8659`
- **PR-AUC:** `0.8777`
- **Brier score:** `0.1438`

## Jalankan Aplikasi

Disarankan menggunakan *virtual environment* (`.venv`) agar dependensi proyek terisolasi:

### Windows (PowerShell)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Batasan: prototipe akademik, bukan diagnosis dan belum divalidasi untuk populasi Indonesia. Skor adalah probabilitas model terhadap label UCI, bukan risiko klinis individual.
