# Analisis Faktor Penting dalam Klasifikasi Tipe Properti Menggunakan Random Forest

Proyek klasifikasi multikelas untuk mengidentifikasi faktor-faktor utama yang memengaruhi penentuan tipe properti (*Type of Property*) menggunakan algoritma **Random Forest**, teknik penanganan *imbalanced data*, serta analisis *Feature Importance* berbasis **One-vs-Rest**.

Proyek ini disusun untuk memenuhi tugas mata kuliah **Kecerdasan Artificial** — Program Studi S1 Sains Data (Angkatan 2024), Universitas Negeri Surabaya.

---

## Deskripsi Proyek

Dataset properti memiliki karakteristik fitur campuran (numerik dan fasilitas/amenities) serta distribusi kelas target yang tidak seimbang (*imbalanced*). Proyek ini membandingkan pendekatan **seleksi fitur manual** dan **seleksi fitur otomatis (Cumulative Importance 90%)**, mengevaluasi tiga strategi penanganan ketidakseimbangan kelas, serta memetakan 10 fitur paling berpengaruh untuk masing-masing kategori properti.

---

## Alur Metodologi

1. **Eksplorasi & Pembersihan Data (*Data Cleaning*):**
   * Menghapus baris duplikat serta kolom dengan tingkat *missing value* di atas 70%.
   * Pembersihan string pada kolom numerik menggunakan *Regular Expression* (`re`) dan imputasi nilai kosong menggunakan **median**.
   * Imputasi nilai kosong pada kolom kategorikal menggunakan **modus**.
2. **Eksperimen Seleksi Fitur (*Feature Selection*):**
   * **Pendekatan Manual:** Memilih fitur numerik utama (`Price`, `sqft Price`, `Carpet Area`, `Covered Area`) serta daftar fasilitas (*amenities*) biner yang relevan.
   * **Pendekatan Otomatis:** Melakukan *One-Hot Encoding* dan memilih **Top-54 fitur** berdasarkan ambang batas *Cumulative Feature Importance* sebesar **90%**.
3. **Penanganan *Imbalanced Data* & Pemodelan:**
   Melatih dan membandingkan tiga variasi model `RandomForestClassifier` (`n_estimators=300`):
   * **Random Forest + Class Weight (`balanced`)**
   * **Random Forest + Random Oversampling (`RandomOverSampler`)**
   * **Balanced Random Forest (`BalancedRandomForestClassifier`)**
4. **Evaluasi Model:**
   Mengukur performa setiap skenario menggunakan metrik **Accuracy**, **F1-Score (Macro & Weighted)**, *Classification Report*, dan *Confusion Matrix*.
5. **Analisis Faktor Penting (*One-vs-Rest Feature Importance*):**
   Menggunakan `OneVsRestClassifier` untuk mengekstrak dan memvisualisasikan **Top-10 fitur paling berpengaruh** pada setiap tipe properti dalam bentuk grafik batang horizontal dan *heatmap*.

---

## Teknologi yang Digunakan

* **Bahasa Pemrograman:** Python 3.x
* **Manipulasi Data:** `pandas`, `numpy`, `re`
* **Machine Learning & Preprocessing:** `scikit-learn` (`RandomForestClassifier`, `OneVsRestClassifier`, `ColumnTransformer`, `OneHotEncoder`, `LabelEncoder`)
* **Penanganan Imbalanced Data:** `imbalanced-learn` (`RandomOverSampler`, `BalancedRandomForestClassifier`)
* **Visualisasi Data:** `matplotlib`, `seaborn`

---

## Struktur Direktori

```text
property-type-classification-rf/
├── analisis_klasifikasi_properti.ipynb   # Notebook utama eksperimen dan visualisasi
├── properties.csv                        # Dataset mentah properti (opsional / sesuai ukuran file)
└── README.md                             # Dokumentasi proyek
