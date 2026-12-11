# ⚙️ Smart Predictive Maintenance Assistant

**Proyek Akhir Mata Kuliah TEE3153 Kecerdasan Buatan — Kelompok 1**  
Program Studi Teknik Elektro, Universitas Sumatera Utara

Sistem klasifikasi berbasis *Machine Learning* untuk memprediksi potensi kegagalan (*failure*) pada mesin industri secara dini berdasarkan parameter operasional sensor, lengkap dengan analisis *threshold*, evaluasi *error*, serta prototipe antarmuka interaktif berbasis **Gradio**.

---

## 📋 Deskripsi Proyek
Kegagalan mesin yang tidak terduga dapat menyebabkan *downtime* produksi dan kerugian biaya yang signifikan. Proyek ini membangun *pipeline* pemelajaran mesin ujung-ke-ujung (*end-to-end*) untuk memprediksi status operasi mesin (`0` = Normal, `1` = Failure) menggunakan data sensor suhu, kecepatan putaran, torsi, dan keausan pahat/alat (*tool wear*).

---

## 📊 Dataset & Rekayasa Fitur
Proyek ini menggunakan **AI4I 2020 Predictive Maintenance Dataset** (Matzka, 2020) dari [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset).

* **Dimensi Data:** 10.000 baris data operasional mesin (tanpa *missing value* maupun duplikat).
* **Distribusi Kelas Target (`Machine failure`):**
  * **Normal (`0`):** 9.661 sampel (96,61%)
  * **Failure (`1`):** 339 sampel (3,39%) — *Imbalanced Dataset*

### Fitur Input & Fitur Turunan (*Feature Engineering*)
| Nama Fitur | Tipe / Satuan | Keterangan |
| :--- | :--- | :--- |
| `Type` | Kategorikal (`L`, `M`, `H`) | Varian kualitas produk (*Low*, *Medium*, *High*) |
| `Air temperature` | Numerik `[K]` | Suhu udara lingkungan |
| `Process temperature` | Numerik `[K]` | Suhu proses operasi mesin |
| `Rotational speed` | Numerik `[rpm]` | Kecepatan putaran poros mesin |
| `Torque` | Numerik `[Nm]` | Torsi yang bekerja pada mesin |
| `Tool wear` | Numerik `[min]` | Akumulasi waktu keausan pahat/alat |
| **`Temp_Diff`** *(Fitur Turunan)* | Numerik `[K]` | Selisih suhu proses dan udara (`Process temperature - Air temperature`) |
| **`Mechanical_Power`** *(Fitur Turunan)* | Numerik `[W]` | Daya mekanik dari torsi dan kecepatan sudut ($\tau \times \omega$) |

> **Catatan Pencegahan *Data Leakage*:** Kolom indikator jenis kegagalan spesifik (`TWF`, `HDF`, `PWF`, `OSF`, `RNF`) tidak digunakan sebagai fitur latih dan hanya dimanfaatkan pada tahap analisis kesalahan (*error analysis*).

---

## 🔍 Alur Kerja Proyek (*Workflow*)
1. **Load Data & Pengecekan:** Memuat dataset AI4I 2020 dan memverifikasi integritas data.
2. **Exploratory Data Analysis (EDA):** Menganalisis ketimpangan kelas target, rasio kegagalan berdasarkan tipe produk (`L`, `M`, `H`), distribusi KDE setiap fitur, matriks korelasi, serta *failure rate* pada berbagai rentang nilai fitur.
3. **Preprocessing & Train-Test Split:** Membagi dataset secara terstratifikasi (`80%` latih, `20%` uji = 2.000 sampel) serta menerapkan `StandardScaler` pada fitur numerik dan `OneHotEncoder` pada fitur `Type` melalui `ColumnTransformer`.
4. **Pemodelan & Tuning Threshold:** Membandingkan beberapa algoritma klasifikasi (seperti *Logistic Regression*, *Decision Tree*, *Random Forest*, *Gradient Boosting*, dan *MLP*) menggunakan metrik **PR-AUC** karena sifat data yang tidak seimbang, lalu mengoptimalkan *threshold* probabilitas untuk menekan *false alarm* (*false positive*).
5. **Evaluasi Model pada Test Set:** Mengukur performa akhir menggunakan *Precision*, *Recall*, *F1-Score*, *PR-AUC*, *ROC-AUC*, dan *Confusion Matrix*.
6. **Analisis Error & Feature Importance:** Menginspeksi sampel *False Positive* dan *False Negative*, menghitung *Permutation Importance* pada data validasi, dan menyimpan model terbaik ke file `model_predictive_maintenance.pkl`.
7. **Prototype & Aplikasi Interaktif (Gradio):** Membangun fungsi prediksi yang dilengkapi identifikasi pemicu (*trigger*) dan rekomendasi tindakan pemeliharaan, serta antarmuka web interaktif berbasis **Gradio**.

---

## 📈 Ringkasan Hasil Evaluasi
Pada pengujian menggunakan *test set* (2.000 sampel), model terpilih (**Gradient Boosting** dengan *threshold* terkalibrasi $\approx 0,61$) menghasilkan performa sebagai berikut:

* **PR-AUC:** `0.883`
* **ROC-AUC:** `0.990`
* **Confusion Matrix:**
  * *True Negative (TN):* `1931`
  * *False Positive (FP):* `2`
  * *False Negative (FN):* `11`
  * *True Positive (TP):* `56`

Berdasarkan *Permutation Importance*, fitur paling berpengaruh terhadap prediksi kegagalan secara berurutan adalah `Temp_Diff`, `Rotational speed [rpm]`, `Mechanical_Power`, `Torque [Nm]`, dan `Tool wear [min]`.

---

## 🛠️ Teknologi & Pustaka
* **Bahasa Pemrograman:** Python 3
* **Komputasi & Manipulasi Data:** `numpy`, `pandas`, `joblib`
* **Machine Learning:** `scikit-learn`
* **Visualisasi Data:** `matplotlib`, `seaborn`
* **Antarmuka Web Interaktif:** `gradio`

---

## 🚀 Cara Menjalankan Proyek

### 1. Instalasi Dependensi
Pastikan Python 3 sudah terpasang, kemudian instal seluruh pustaka yang diperlukan:
```bash
pip install numpy pandas scikit-learn matplotlib seaborn joblib gradio
```

### 2. Menjalankan Notebook
1. Buka file notebook (`Projek_Akhir_AI.ipynb`) menggunakan **Google Colab** atau **Jupyter Notebook**.
2. Jalankan seluruh sel secara berurutan dari bagian **1. Load data dan pengecekan** hingga **9. Prototype dan pengujian**.
3. Model terlatih akan otomatis tersimpan sebagai `model_predictive_maintenance.pkl` dan grafik evaluasi akan tersimpan di dalam folder `figs/`.

### 3. Menjalankan Antarmuka Gradio
Jalankan sel pada bagian **Jalankan aplikasi Gradio** untuk membuka antarmuka web interaktif. Anda dapat memasukkan nilai sensor mesin, mengatur *threshold* keputusan, serta mencoba beberapa skenario contoh (*Normal*, *Tool wear tinggi*, dan *Selisih suhu & daya tinggi*).

---

## ⚠️ Keterbatasan & Pengembangan Lanjutan

### Keterbatasan
* Dataset memiliki rasio kegagalan yang rendah (~3,39%), sehingga performa pada kondisi mesin nyata di lapangan tetap memerlukan kalibrasi ulang.
* Data bersifat *snapshot* per kondisi operasi, bukan *time-series* per unit mesin, sehingga pola degradasi bertahap belum tertangkap sepenuhnya.
* *Test set* hanya memiliki 67 kasus *failure*, sehingga interval ketidakpastian (*variance*) pada metrik *recall* cukup sensitif.
* Aturan indikasi penyebab kegagalan pada prototipe masih berbasis aturan sederhana (*rule-based*), belum berbasis penjelasan model seperti SHAP.

### Pengembangan Lanjutan
* Menggunakan data sensor berbasis *time-series* per mesin untuk pemodelan *Remaining Useful Life* (RUL).
* Melakukan kalibrasi probabilitas dan *cost-sensitive learning* dengan memperhitungkan biaya *downtime* vs biaya inspeksi.
* Menambahkan pencatatan riwayat prediksi (*logging*) dan integrasi *explainability* (SHAP) pada antarmuka aplikasi.

---

## 📚 Referensi
* Matzka, S. (2020). *AI4I 2020 Predictive Maintenance Dataset*. UCI Machine Learning Repository. https://doi.org/10.24432/C5HS5C