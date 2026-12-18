# LoanSight: Dashboard Skoring Risiko Gagal Bayar Pinjaman

Dashboard interaktif berbasis **Gradio** untuk menilai risiko gagal bayar peminjam (paylater/pinjol) dengan tiga model: **Random Forest, KNN, dan Logistic Regression**.

Proyek ini dibuat untuk UAS mata kuliah **Lab Teknologi Keuangan**, Departemen Manajemen, FEB Universitas Diponegoro (2026).

**Penulis:** Akeyla Keneisha Deann / 120101223140035

## Demo

- Notebook Colab: (https://colab.research.google.com/drive/1xZXD74Sis8Mj-GLXFlgw4SzcpAFRMU_0?usp=sharing)
- Demo Gradio (sementara, sekitar 1 minggu): https://dd84121616b5d4ffff.gradio.live

## Fitur

| Tab | Fungsi |
|---|---|
| Beranda | Ringkasan data: jumlah peminjam, tingkat gagal bayar, sebaran per grade pinjaman |
| Simulasi Risiko Peminjam | Isi profil peminjam dalam rupiah, lihat level risiko, meteran probabilitas, perbandingan tiga model, dan skenario jumlah pinjaman |
| Skoring Massal | Unggah CSV banyak peminjam, dapatkan probabilitas dan rekomendasi, lalu unduh hasilnya |
| Evaluasi Model | Akurasi, precision, recall, F1, ROC AUC, kurva ROC, confusion matrix, dan fitur paling berpengaruh |

## Data

[Credit Risk Dataset (Laotse, Kaggle)](https://www.kaggle.com/datasets/laotse/credit-risk-dataset): 32.574 peminjam setelah pembersihan, 11 fitur, tingkat gagal bayar 21,8%. Nominal asli dalam dolar AS dan dikonversi dari rupiah dengan asumsi paritas daya beli Rp5.000 per dolar (dapat diubah lewat `KONVERSI_IDR_PER_USD`).

## Hasil Evaluasi (data uji, ambang 0,5)

| Model | Akurasi | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| Random Forest | 0,9317 | 0,9729 | 0,7065 | 0,8186 | 0,9304 |
| KNN | 0,8961 | 0,9088 | 0,5820 | 0,7096 | 0,8743 |
| Logistic Regression | 0,8640 | 0,7688 | 0,5384 | 0,6333 | 0,8624 |

## Cara Menjalankan

1. Buka `dashboard_loansight_gradio.ipynb` di Google Colab atau Jupyter.
2. Jalankan sel dari atas ke bawah (library `gradio` dan `kagglehub` dipasang di sel pertama).
3. Data diunduh otomatis dari Kaggle. Jika gagal, unduh `credit_risk_dataset.csv` secara manual dan taruh di folder yang sama dengan notebook.
4. Sel terakhir menjalankan dashboard dan menampilkan tautan lokal serta tautan publik `*.gradio.live`.

Untuk uji Skoring Massal, gunakan `contoh_peminjam.csv` (20 peminjam).

## Struktur Repository

```
├── dashboard_loansight_gradio.ipynb   # kode utama
├── contoh_peminjam.csv                # contoh input skoring massal
└── README.md
```

## Teknologi

Python, Gradio, scikit-learn, Pandas, Matplotlib, Seaborn, kagglehub.

## Keterbatasan

Data statis (bukan real-time), konversi kurs berupa asumsi, model dilatih dari data peminjam luar negeri, dan belum ada autentikasi maupun basis data. Dashboard adalah prototipe pendukung keputusan, bukan pengganti keputusan kredit final.
