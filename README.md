# SIMUTEH — Sistem Pemantauan & Klasifikasi Mutu Daun Teh Berbasis Computer Vision

Sistem *end-to-end* pengolahan citra digital dan *deep learning* untuk analisis kesehatan serta mutu daun teh (**SIMUTEH**). Proyek ini mencakup seluruh *pipeline* visi komputer mulai dari praproses citra, segmentasi area daun dan bercak penyakit, ekstraksi fitur warna-tekstur-geometri, hingga perbandingan performa klasifikasi antara *Machine Learning* klasik (SVM) dan *Transfer Learning* CNN.

---

## Visualisasi Hasil Eksperimen

### 1. Segmentasi Citra Daun & Bercak (Otsu vs Region Growing)
Perbandingan hasil pemisahan objek daun dan area bercak penyakit menggunakan metode ambang Otsu dan *Region Growing* dengan evaluasi metrik **IoU** dan **Dice Score**.

![Overlay Segmentasi Daun Teh](hasil/p7_overlay_panel.png)

### 2. Ekstraksi Fitur Warna, Tekstur & Geometri
Analisis distribusi warna (*Hue*), deteksi titik kunci (*keypoints*), dan normalisasi fitur geometris untuk membedakan daun sehat dan berpenyakit.

![Deteksi Titik Kunci](hasil/p9_titik_kunci.png)

### 3. Evaluasi Klasifikasi (SVM vs CNN Transfer Learning)
Perbandingan kinerja klasifikasi berbasis fitur manual (*Support Vector Machine*) melawan pendekatan *Deep Learning* (*Convolutional Neural Network*) beserta analisis peta oklusi (*occlusion map*).

| Klasifikasi Klasik (SVM) | Deep Learning (CNN Transfer Learning) |
| :---: | :---: |
| ![Confusion Matrix SVM](hasil/p11_matriks_kekeliruan.png) | ![Confusion Matrix CNN](hasil/p12_matriks_kekeliruan.png) |

![Peta Oklusi CNN](hasil/p12_peta_oklusi.png)

---

## Struktur Repositori

```text
simuteh-2330511006/
├── data/                   # Dataset sintetis dan citra acuan daun teh
├── hasil/                  # Model terlatih (.joblib, .keras), metrik evaluasi (.csv), & grafik
├── laporan/                # Logbook eksperimen dan laporan perkembangan
├── notebook/               # Jupyter Notebook eksperimen berurutan
│   ├── B1_lingkungan.ipynb
│   ├── B2_citra_warna.ipynb
│   ├── B3_histogram.ipynb
│   ├── B4_penapisan.ipynb
│   ├── B5_praproses.ipynb
│   ├── Praktikum_P7_Segmentasi_SIMUTEH (1).ipynb
│   ├── Praktikum_P9_Fitur_SIMUTEH (1).ipynb
│   ├── Praktikum_P10_Geometri_SIMUTEH (1).ipynb
│   ├── Praktikum_P11_Klasifikasi_SIMUTEH (1).ipynb
│   └── Praktikum_P12_CNN_SIMUTEH (1).ipynb
├── src/                    # Modul Python modular (praproses, segmentasi, fitur, geometri, klasifikasi)
├── README.md
└── requirements.txt
