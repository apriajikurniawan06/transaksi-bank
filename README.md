<<<<<<< HEAD
# Segmentasi dan Klasifikasi Transaksi Perbankan

Proyek machine learning untuk menemukan kelompok pola transaksi nasabah dan
membangun model yang memprediksi kelompok tersebut. Proyek ini terdiri dari
dua tahap: **clustering** menggunakan K-Means dan **klasifikasi** menggunakan
beberapa algoritma supervised learning.

> Proyek ini merupakan proyek pembelajaran/eksperimen. Hasil klasifikasi saat
> ini belum cukup akurat untuk digunakan sebagai dasar keputusan operasional.

## Tujuan

- Mengelompokkan transaksi atau nasabah berdasarkan kemiripan karakteristik.
- Menghasilkan label cluster (`Target`) dari proses clustering.
- Membandingkan model untuk memprediksi label cluster dari fitur transaksi.
- Menyediakan analisis awal yang dapat membantu segmentasi dan pengambilan
  keputusan berbasis data.

## Dataset

Dataset berisi informasi transaksi dan nasabah, antara lain nominal dan jenis
transaksi, waktu, lokasi, kanal, usia, pekerjaan, durasi transaksi, percobaan
login, dan saldo akun.

| File | Keterangan |
| --- | --- |
| `bank_transactions_with_target.csv` | Dataset transaksi awal |
| `data_clustering.csv` | Dataset hasil clustering dalam bentuk terproses |
| `data_clustering_inverse.csv` | Dataset hasil clustering dengan nilai fitur yang dikembalikan agar lebih mudah diinterpretasikan; mencakup `Target` |

## Metode

### 1. Clustering

Notebook clustering melakukan pemeriksaan dan preprocessing data, encoding
fitur kategorikal, serta penskalaan fitur. K-Means digunakan untuk membentuk
cluster. Elbow Method dan Silhouette Score membantu mengevaluasi jumlah cluster,
sedangkan PCA digunakan untuk mereduksi dimensi dan memvisualisasikan hasil.

Notebook: [`[Clustering]_Submission_Akhir_BMLP_Apriaji_Kurniawan.ipynb`](%5BClustering%5D_Submission_Akhir_BMLP_Apriaji_Kurniawan.ipynb)

### 2. Klasifikasi

Dataset hasil clustering digunakan untuk memprediksi `Target`. Alur klasifikasi
mencakup encoding, penanganan nilai kosong, pembagian data latih dan uji, serta
evaluasi model. Model yang dieksplorasi meliputi:

- Decision Tree sebagai model baseline
- Random Forest
- Logistic Regression
- K-Nearest Neighbors (KNN)

GridSearchCV digunakan untuk tuning hyperparameter. Pembagian data pada
eksperimen yang tercatat adalah 80% data latih dan 20% data uji.

Notebook: [`[Klasifikasi]_Submission_Akhir_BMLP_Apriaji_Kurniawan.ipynb`](%5BKlasifikasi%5D_Submission_Akhir_BMLP_Apriaji_Kurniawan.ipynb)

## Hasil Evaluasi

Pada hasil eksperimen yang tersimpan di notebook, akurasi model setelah tuning
adalah sebagai berikut:

| Model | Akurasi |
| --- | ---: |
| K-Nearest Neighbors | 35,51% |
| Random Forest | 33,77% |
| Logistic Regression | 33,55% |

KNN memperoleh akurasi tertinggi pada eksperimen tersebut. Performa keseluruhan
masih rendah, sehingga hasil ini sebaiknya diperlakukan sebagai baseline dan
belum digunakan untuk prediksi produksi. Evaluasi dilakukan dengan confusion
matrix serta metrik accuracy, precision, recall, dan F1-score.

## Struktur Repository

```text
.
├── [Clustering]_Submission_Akhir_BMLP_Apriaji_Kurniawan.ipynb
├── [Klasifikasi]_Submission_Akhir_BMLP_Apriaji_Kurniawan.ipynb
├── bank_transactions_with_target.csv
├── data_clustering.csv
├── data_clustering_inverse.csv
├── PCA_model_clustering.h5
├── model_clustering.h5
├── decision_tree_model.h5
├── explore_logistic_regression_classification.h5
├── tuning_classification.h5
└── penjelasan_proyek.txt
```

## Menjalankan Notebook

Notebook dibuat untuk dijalankan menggunakan Python/Jupyter atau Google Colab.

1. Clone atau unduh repository ini.
2. Buka notebook yang ingin dijalankan.
3. Pastikan dataset berada di lokasi yang sesuai dengan path pada notebook.
4. Jalankan seluruh cell secara berurutan.

Library utama yang digunakan:

- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn
- yellowbrick (untuk visualisasi evaluasi cluster)
- joblib

Jika menjalankan secara lokal, instal library yang diperlukan dengan:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn yellowbrick joblib
```

Notebook saat ini memuat path Google Drive/Google Colab. Saat menjalankan di
lingkungan lokal, sesuaikan bagian pemuatan dataset agar menunjuk ke file CSV
di repository.

## File Model

Beberapa file model memiliki ekstensi `.h5`, tetapi notebook menyimpannya
menggunakan `joblib`. Ekstensi tersebut tidak menunjukkan bahwa file dibuat
dengan format model Keras/HDF5. Gunakan format pemuatan yang sesuai dengan
cara penyimpanannya dan lingkungan/library yang digunakan saat training.

## Batasan dan Pengembangan Selanjutnya

- Akurasi klasifikasi saat ini berkisar 33–36% dan perlu ditingkatkan.
- Makna bisnis setiap nomor cluster perlu divalidasi sebelum diberi nama segmen.
- Evaluasi dapat dikembangkan dengan preprocessing pipeline yang konsisten,
  analisis distribusi kelas, seleksi fitur, dan validasi silang yang lebih luas.
- File model tersimpan perlu diselaraskan dengan preprocessing yang dipakai
  ketika melakukan prediksi pada data baru.

## Penjelasan Lengkap

Ringkasan fungsi, tujuan, alur, dan artefak proyek tersedia di
[`penjelasan_proyek.txt`](penjelasan_proyek.txt).

## Lisensi

Lisensi belum ditentukan. Tambahkan file `LICENSE` sebelum distribusi ulang
atau penggunaan proyek oleh pihak lain.
=======
# transaksi-bank
Proyek ini membangun alur machine learning untuk menganalisis data transaksi perbankan atau transaksi nasabah. Dataset yang digunakan berisi 2.537 baris dan 16 kolom awal. Data mencakup informasi transaksi, waktu transaksi, jenis transaksi, lokasi, kanal, data nasabah, durasi transaksi, jumlah percobaan login, dan saldo akun.
>>>>>>> origin/main
