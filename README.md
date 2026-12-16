### 1. Problem Definition

Banyak calon nasabah dengan riwayat kredit terbatas atau tidak tercatat di biro kredit sering ditolak atau mendapat pinjaman yang tidak sesuai kemampuan bayarnya. Jika penilaian risiko kurang akurat, Home Credit menghadapi tiga masalah:

* **Menolak nasabah layak (`TARGET = 0`):** Kehilangan pendapatan bunga dan menurunkan inklusi keuangan.
* **Menyetujui nasabah berisiko gagal bayar (`TARGET = 1`):** Meningkatkan kredit macet dan kerugian pokok pinjaman.
* **Struktur pinjaman tidak sesuai kapasitas bayar:** *Principal*, tenor, dan jadwal cicilan yang tidak realistis meningkatkan peluang gagal bayar, meskipun nasabahnya layak.

### 2. Goal

Memastikan nasabah yang mampu melunasi tidak ditolak, serta pinjaman diberikan dengan *principal*, *maturity*, dan *repayment calendar* yang sesuai kapasitas bayar sehingga mendorong nasabah berhasil melunasi.

### 3. Objectives

1. Membangun dan membandingkan model prediksi risiko gagal bayar (`TARGET = 1`) menggunakan minimal dua model, yaitu **Logistic Regression** (*baseline* yang *interpretable*) dan satu model lain (misalnya **Random Forest** atau **XGBoost/LightGBM**).
2. Menggali *insight* dari data (profil nasabah, kapasitas bayar, struktur pinjaman) untuk mengidentifikasi karakteristik nasabah berisiko dan menyusun rekomendasi *principal*, *maturity*, dan *repayment calendar*.

### 4. Success Metrics

**A. Metrik Model (Objective 1)**
* **ROC-AUC & Gini ($2 \times \text{AUC} - 1$):** Kemampuan model memeringkat risiko nasabah.
* **PR-AUC:** Kualitas deteksi kelas `TARGET = 1` pada data *imbalanced*.
* **Precision & Recall (pada *threshold* terpilih):** Keseimbangan antara ketepatan prediksi dan cakupan deteksi nasabah berisiko.
* **Log-Loss:** Kualitas kalibrasi probabilitas prediksi.

**B. Metrik Bisnis (Objective 1 dan 2)**
* **Good Borrower Approval Rate:** Persentase nasabah layak yang disetujui (target naik dibanding *baseline*).
* **Approved Portfolio Default Rate:** Persentase gagal bayar pada pinjaman yang disetujui (target di bawah batas toleransi risiko).
* **Default Rate per Segmen:** Tingkat gagal bayar per kelompok (misalnya rasio kredit/pendapatan, tenor, atau usia) sebagai dasar rekomendasi *principal*, *maturity*, dan *repayment calendar*.