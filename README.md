# Evaluasi Metode Imputasi Data Hilang terhadap Kinerja Prediksi pada Data Deret Waktu Sensor

## Deskripsi

Pada data sensor Internet of Things, nilai yang hilang sering muncul akibat gangguan perangkat atau komunikasi. Eksperimen ini membandingkan tiga metode imputasi pada data latih yang sengaja dibuat berlubang, lalu menilai dampaknya dengan dua cara:

1. **Rekonstruksi**: seberapa dekat nilai hasil imputasi dengan nilai asli pada posisi yang dihilangkan (RMSE dan MAE, satuan asli).
2. **Prediksi**: seberapa baik model Random Forest yang dilatih dengan data hasil imputasi memprediksi konsumsi energi pada data uji yang lengkap (RMSE, MAE, R², dan ΔRMSE terhadap baseline).

Kedua jalur lalu dibandingkan dengan korelasi peringkat Spearman dan *top-1 agreement*.

## Sumber Dataset

**Appliances Energy Prediction**, UCI Machine Learning Repository.

- Tautan: https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction
- Sitasi: Candanedo, L. M., Feldheim, V., & Deramaix, D. (2017). Data driven prediction models of energy use of appliances in a low-energy house. *Energy and Buildings, 140*, 81–97.
- Isi: 19.735 pengamatan, interval 10 menit, 11 Januari sampai 27 Mei 2016, 29 kolom.
- Target: `Appliances` (konsumsi energi peralatan, Wh).
- Berkas yang dipakai: `energydata_complete.csv` (sudah disertakan di repositori ini).

## Alur Eksperimen

Seluruh alur ada di satu notebook, `eksperimen.ipynb`, dengan enam tahap:

| No | Tahap | Ringkasan |
|----|-------|-----------|
| 1 | Pengumpulan Data | Membaca CSV dan mengonversi `date` menjadi datetime. |
| 2 | Pra-Pemrosesan Data | Cek nilai kosong dan duplikat, urutkan waktu, hapus `rv1` dan `rv2`, bagi data kronologis 80% latih (15.788 baris) dan 20% uji (3.947 baris), tanpa pengacakan dan tanpa normalisasi. |
| 3 | Simulasi Kehilangan Data | Hanya pada data latih dan hanya pada 18 kanal sensor (`T1`–`T9`, `RH_1`–`RH_9`). Pola *scattered* (titik tersebar, MCAR) dan *block* (rentang berurutan 6–144 langkah) pada tingkat 10%, 20%, 30%, 40% sehingga terbentuk 8 kondisi. |
| 4 | Imputasi Data | Forward Fill, Interpolasi Linear, dan KNN (k = 5, metrik `nan_euclidean`). Data uji tidak disentuh. |
| 5 | Prediksi Konsumsi Energi | Random Forest (`n_estimators=100`, `min_samples_leaf=5`, `random_state=42`) dengan selisih orde pertama kanal sensor, lag {1, 2, 3, 6} langkah (10–60 menit), dan lag `Appliances`. Total 129 fitur, 3.940 baris uji. Dilatih pada 24 skenario (8 kondisi × 3 metode) plus 1 baseline data latih lengkap. |
| 6 | Evaluasi | Metrik rekonstruksi dan prediksi, korelasi Spearman per kondisi, *top-1 agreement*, serta grafik batang berkelompok. |

## Struktur Repositori

```
.
├── eksperimen_revisi.ipynb        # notebook eksperimen (tahap 1–6)
├── energydata_complete.csv        # dataset Appliances Energy Prediction
├── README.md
└── (dihasilkan saat notebook dijalankan)
    ├── hasil_evaluasi_lengkap.csv
    ├── tabel_hasil_evaluasi.csv
    └── tabel_konsistensi_spearman.csv
```

## Dependensi

- Python 3.11 (notebook dijalankan dengan 3.11.8)
- numpy
- pandas
- matplotlib
- scikit-learn
- scipy
- jupyter (atau JupyterLab / Google Colab)


## Cara Menjalankan

1. Clone repositori dan masuk ke folder proyek.

   ```bash
   git clone <url-repositori-anda>
   cd <nama-folder>
   ```

2. (Opsional) Buat lingkungan virtual, lalu pasang dependensi.

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Pastikan `energydata_complete.csv` berada satu folder dengan notebook.

4. Buka notebook dan jalankan semua sel secara berurutan (*Run All*).

   ```bash
   jupyter notebook eksperimen_revisi.ipynb
   ```

   Jika memakai Google Colab, unggah `eksperimen.ipynb` dan `energydata_complete.csv` ke sesi Colab terlebih dahulu.

5. Setelah tahap 6 selesai, tiga berkas CSV hasil evaluasi tersimpan di folder yang sama.