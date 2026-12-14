# Klasifikasi Keaslian Uang Kertas (Banknote Authentication) — Tugas UTS Supervised Learning

Repositori ini berisi implementasi *pipeline* *supervised learning* untuk mengklasifikasikan keaslian uang kertas menggunakan **Banknote Authentication Dataset** dengan acuan metodologi dari paper rujukan IEEE [2].

## Anggota Kelompok
| Peran | Nama | NIM | Fokus Tugas |
| :--- | :--- | :--- | :--- |
| **Orang 1** | Abdul Kadir Al Attas | 251552010033 | Riset paper, validasi dataset, narasi analisis, dan sitasi IEEE |
| **Orang 2** | Muhammad Alviansyah | 251552010026 | Pipeline preprocessing, EDA, pemodelan di Jupyter Notebook, dan GitHub |

## Ringkasan Dataset
* **Nama Dataset:** Banknote Authentication Dataset [1]
* **Dimensi:** 1.372 baris × 5 kolom (4 fitur numerik hasil *Wavelet Transform* + 1 target biner `class`)
* **Target:** `0` = Uang Asli (*Authentic*), `1` = Uang Palsu (*Fake*)
* **Lisensi:** CC0: Public Domain / CC BY 4.0

## Struktur Repositori
```text
uts-pembelajaran-mesin-supervised-learning/
├── BankNote_Authentication.csv        # Dataset utama (Kaggle / UCI)
├── UTS_Banknote_Authentication.ipynb  # Notebook lengkap (Narasi + EDA + Model)
├── requirements.txt                   # Daftar library Python yang dibutuhkan
└── README.md                          # Dokumentasi proyek
```

## Cara Menjalankan Proyek
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/dhanfathur/uts-pembelajaran-mesin-supervised-learning.git](https://github.com/dhanfathur/uts-pembelajaran-mesin-supervised-learning.git)
   cd uts-pembelajaran-mesin-supervised-learning
   ```
2. Install library yang dibutuhkan:
   ```bash
   pip install -r requirements.txt
   ```
3. Buka dan jalankan seluruh *cell* pada Jupyter Notebook:
   ```bash
   jupyter notebook UTS_Banknote_Authentication.ipynb
   ```

## Ringkasan Hasil Evaluasi (Test Set 20% / 270 Data)
| Model | Accuracy (%) | Precision (%) | Recall (%) | F1-Score (%) | Acuan Paper [2] |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Logistic Regression | 98.52 | 96.83 | 100.00 | 98.39 | 98.5% |
| **Random Forest** | **100.00** | **100.00** | **100.00** | **100.00** | 99.3% |
| Support Vector Machine (SVM) | 99.63 | 99.19 | 100.00 | 99.59 | 100.0% |

## Referensi (Format IEEE)
[1] V. Lohweg, "Banknote Authentication Data Set," UCI Machine Learning Repository / Kaggle, 2013. [Online]. Tersedia: https://www.kaggle.com/datasets/ritesaluja/banknote-authentication-uci. [Diakses: 15-Des-2026].

[2] G. Anand, V. S. S. K. Chaitanya, dan S. K. Sahoo, "Authentication of Banknotes Using Machine Learning Techniques," dalam *2020 IEEE International Conference for Innovation in Technology (INOCON)*, Bengaluru, India, 2020, pp. 1–5, doi: 10.1109/INOCON50539.2020.9298296.
