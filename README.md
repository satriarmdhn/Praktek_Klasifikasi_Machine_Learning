# Praktek Klasifikasi Machine Learning

Repo ini berisi praktik klasifikasi biner menggunakan Python dan scikit-learn. Dua model, Gaussian Naive Bayes dan Logistic Regression, dilatih pada dataset Iris lalu dibandingkan lewat empat metrik evaluasi. Notebook dikerjakan di Google Colab pada 9 November 2026.

## Penulis

Satria Ramadhani (20264920010) - Matana University

Mata kuliah: Pengantar Sains Data

## Tujuan Praktik

- Membangun model klasifikasi biner dari awal: memuat data, train-test split, training, dan prediksi.
- Membandingkan Naive Bayes dan Logistic Regression pada data yang sama.
- Mengevaluasi model dengan accuracy, precision, recall, dan F1.

## Dataset

- Sumber: dataset Iris bawaan scikit-learn (`load_iris`).
- Data dipersempit ke dua kelas saja (kelas 1 dan 2), sehingga tersisa **100 baris** (50 per kelas).
- Fitur (2 kolom): `petal length (cm)` dan `petal width (cm)`.
- Variabel target: biner, bernilai `1` untuk kelas 2 dan `0` untuk kelas 1.
- Pembagian data: 80 data latih dan 20 data uji (`test_size=0.20`, `random_state=42`, `stratify=y`).

## Metode

| Model | Konfigurasi | Keterangan |
|---|---|---|
| Gaussian Naive Bayes | `GaussianNB()` | Mengasumsikan fitur berdistribusi normal pada tiap kelas. |
| Logistic Regression | `StandardScaler` + `LogisticRegression(max_iter=1000, random_state=42)` | Fitur distandarisasi dulu lewat pipeline agar skalanya sama. |

## Hasil

Evaluasi pada 20 data uji:

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Naive Bayes | 0.85 | 0.889 | 0.80 | 0.842 |
| Logistic Regression | 0.85 | 0.889 | 0.80 | 0.842 |

Kedua model menghasilkan nilai metrik yang sama pada data uji ini.

## Struktur Folder

```
Praktek_Klasifikasi_Machine_Learning/
├── Klasifikasi_Machine_Learning.ipynb
└── README.md
```

## Cara Menjalankan

1. Buka `Klasifikasi_Machine_Learning.ipynb` di Google Colab.
2. Jika dijalankan lokal, pasang library:
   ```bash
   pip install scikit-learn pandas jupyter
   ```
3. Jalankan semua sel dari atas ke bawah. Dataset Iris sudah ada di scikit-learn, jadi tidak perlu mengunduh file apa pun.
