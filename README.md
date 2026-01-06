# Eksperimen Sistem Machine Learning  
## Nearest Earth Objects (1910–2024)

Repository ini berisi eksperimen Sistem Machine Learning (SML) yang berfokus pada proses **otomatisasi preprocessing data** menggunakan dataset **Nearest Earth Objects (NEO) NASA** periode 1910–2024.  
Proyek ini bertujuan sebagai latihan penerapan pipeline data sebelum tahap pemodelan machine learning.

---

## 📌 Deskripsi Proyek

Proyek ini mengimplementasikan tahapan awal dalam sistem machine learning, yaitu:

- Pengambilan dataset mentah (raw data)
- Pembersihan dan transformasi data
- Pembagian data latih dan uji
- Standarisasi fitur numerik
- Penyimpanan hasil preprocessing secara terstruktur

Eksperimen dilakukan untuk mempersiapkan data klasifikasi **objek dekat bumi berbahaya (hazardous)** dan **tidak berbahaya**.

---

## 📂 Struktur Direktori

Eksperimen_SML_Fadia_Zahran_Zain/
│
├── dataset_raw/
│ └── nearest-earth-objects(1910-2024).csv
│
├── preprocessing/
│ └── nearest_earth_object_preprocessing/
│ ├── X_train.csv
│ └── y_train.csv
│
├── Eksperimen_Fadia_Zahran_Zain_MSML.ipynb
├── automate_fadia_zahran_zain.py
└── README.md


---

## 📊 Dataset

Dataset yang digunakan adalah **Nearest Earth Objects (1910–2024)** yang berisi informasi objek dekat bumi, antara lain:

- Diameter minimum dan maksimum
- Kecepatan relatif
- Jarak ke bumi
- Status objek berbahaya (`is_hazardous`)

Target klasifikasi:
- `0` → Tidak berbahaya  
- `1` → Berbahaya  

---

## ⚙️ Proses Otomatisasi (Preprocessing)

Script `automate_fadia_zahran_zain.py` melakukan tahapan berikut:

1. Membaca dataset mentah dari folder `dataset_raw`
2. Menghapus kolom yang tidak relevan:
   - `neo_id`
   - `name`
   - `orbiting_body`
3. Menghapus data kosong (missing values)
4. Mengonversi target `is_hazardous` menjadi numerik
5. Membagi data menjadi:
   - 80% data latih
   - 20% data uji
6. Melakukan standarisasi fitur menggunakan **StandardScaler**
7. Menyimpan hasil preprocessing ke folder `preprocessing`

---

## 🧪 Notebook Eksperimen

File Eksperimen_Fadia_Zahran_Zain_MSML.ipynb berisi:
- Eksplorasi dataset
- Validasi preprocessing
- Analisis awal sebelum tahap pemodelan machine learning
- Notebook ini digunakan sebagai pendukung eksperimen dan dokumentasi proses.

---

## 🎯 Tujuan Pembelajaran

- Memahami alur kerja preprocessing dalam sistem machine learning
- Menerapkan otomatisasi pipeline data
- Menyiapkan dataset yang siap digunakan untuk tahap modelling
- Menerapkan praktik dasar MLOps pada level eksperimen

---

## 👤 Author

Fadia Zahran Zain
Eksperimen Sistem Machine Learning

## ▶️ Cara Menjalankan Otomatisasi

Pastikan struktur folder sudah sesuai, lalu jalankan perintah berikut:

```bash
python automate_fadia_zahran_zain.py

Jika berhasil, sistem akan menghasilkan file:
X_train.csv
y_train.csv
dan menampilkan pesan: Otomatisasi Berhasil!

