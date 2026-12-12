# Prediksi Terkait Diabetes dengan Random Forest

Tugas mata kuliah Big Data dan Data Mining.

## Yang dikerjakan
- Memuat dataset *Diabetes Prediction* (Kaggle: `iammustafatz/diabetes-prediction-dataset`) lewat `kagglehub`
- Pra-pemrosesan, penanganan *outlier*, dan *encoding*
- Penyeimbangan kelas dengan SMOTE
- Klasifikasi dengan Random Forest dan analisis fitur terpenting

## Hasil dan keterbatasannya
Akurasi pada 20.000 data uji adalah 100%, tetapi angka ini **tidak mencerminkan kemampuan prediksi yang nyata**. Target yang diprediksi (`high_glucose`) dibuat dari `blood_glucose_level > 140`, sementara kolom `blood_glucose_level` masih dipakai sebagai fitur (*data leakage*). Model hanya mempelajari kembali aturan tersebut.

Perbaikan yang disarankan: jadikan kolom `diabetes` sebagai target, atau buang `blood_glucose_level` dari fitur.

## Menjalankan
Buka notebook di Google Colab. Dataset diunduh otomatis dan tidak disertakan di sini.

> Untuk pembelajaran, **bukan alat diagnosis medis**.
