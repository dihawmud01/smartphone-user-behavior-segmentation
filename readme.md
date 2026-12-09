# Smartphone User Behavior Segmentation

## Gambaran Umum

Proyek ini menerapkan **Unsupervised Machine Learning menggunakan algoritma K-Means Clustering** untuk mengidentifikasi segmentasi pengguna smartphone berdasarkan pola penggunaan perangkat sehari-hari.

Analisis berfokus pada lima indikator perilaku penggunaan smartphone, yaitu durasi penggunaan aplikasi, waktu layar aktif, konsumsi baterai, jumlah aplikasi yang terpasang, dan penggunaan data.

Tujuan utama proyek ini adalah menemukan kelompok pengguna dengan karakteristik penggunaan yang serupa tanpa menggunakan label perilaku sebagai target pembelajaran. Hasil clustering kemudian diinterpretasikan untuk memahami perbedaan intensitas penggunaan smartphone.

Menggunakan K-Means dengan dua cluster, analisis menghasilkan dua segmen pengguna, yaitu **High Usage** dan **Low Usage**. Selain itu, Principal Component Analysis (PCA) diterapkan untuk mengurangi dimensi data dan membantu memvisualisasikan hasil clustering.

## Tujuan Proyek

1. Memahami karakteristik dan pola penggunaan smartphone melalui Exploratory Data Analysis (EDA).
2. Mengidentifikasi fitur numerik yang relevan untuk proses segmentasi.
3. Menerapkan algoritma K-Means Clustering untuk mengelompokkan pengguna berdasarkan intensitas penggunaan smartphone.
4. Menentukan jumlah cluster dan menganalisis hasil pengelompokan.
5. Menginterpretasikan karakteristik dari setiap segmen pengguna.
6. Menerapkan PCA untuk reduksi dimensi dan visualisasi hasil clustering.

## Dataset

Dataset yang digunakan terdiri dari **700 data pengguna smartphone dengan 11 kolom**, yang merepresentasikan informasi demografis, perangkat, dan perilaku penggunaan smartphone.

### Fitur untuk Clustering

Lima fitur numerik dipilih sebagai variabel utama dalam proses clustering:

| Fitur                    | Deskripsi                                           |
| ------------------------ | --------------------------------------------------- |
| App Usage Time           | Durasi penggunaan aplikasi setiap hari dalam menit. |
| Screen On Time           | Total durasi layar aktif setiap hari dalam jam.     |
| Battery Drain            | Jumlah konsumsi baterai setiap hari dalam mAh.      |
| Number of Apps Installed | Jumlah aplikasi yang terpasang pada perangkat.      |
| Data Usage               | Jumlah penggunaan data setiap hari dalam MB.        |

### Fitur yang Tidak Digunakan

Beberapa kolom tidak digunakan sebagai input clustering karena tidak secara langsung merepresentasikan intensitas penggunaan smartphone:

- **User ID:** Identitas unik pengguna.
- **Age:** Informasi demografis pengguna.
- **Gender:** Informasi demografis pengguna.
- **Device Model:** Informasi model perangkat.
- **Operating System:** Sistem operasi perangkat.
- **User Behavior Class:** Label klasifikasi perilaku yang sudah tersedia pada dataset.

Kolom User Behavior Class tidak digunakan sebagai input agar proses clustering dapat menemukan kelompok berdasarkan pola penggunaan secara mandiri, bukan mengikuti label yang telah ditentukan sebelumnya.

## Metodologi

Proyek ini mengikuti tahapan analisis data dan penerapan unsupervised learning sebagai berikut.

### 1. Data Understanding

- Memuat dan menginspeksi dataset.
- Memeriksa dimensi, tipe data, dan ringkasan statistik.
- Memahami karakteristik setiap variabel.
- Mengidentifikasi fitur numerik dan kategorikal.

### 2. Data Cleaning

- Memeriksa keberadaan missing values.
- Memeriksa data duplikat.
- Memvalidasi tipe data dan konsistensi fitur.
- Menyiapkan dataset untuk proses eksplorasi dan clustering.

### 3. Exploratory Data Analysis (EDA)

Melakukan eksplorasi untuk memahami karakteristik penggunaan smartphone, meliputi:

- Distribusi durasi penggunaan aplikasi.
- Distribusi waktu layar aktif.
- Pola konsumsi baterai harian.
- Jumlah aplikasi yang terpasang.
- Penggunaan data harian.
- Hubungan antarindikator penggunaan smartphone.

### 4. Feature Selection

Memilih lima variabel numerik sebagai fitur utama clustering:

- App Usage Time
- Screen On Time
- Battery Drain
- Number of Apps Installed
- Data Usage

Pemilihan ini bertujuan agar proses pengelompokan berfokus pada intensitas penggunaan smartphone, bukan informasi demografis atau spesifikasi perangkat.

### 5. Feature Scaling

Melakukan penskalaan fitur sebelum menerapkan K-Means agar perbedaan rentang nilai antarvariabel tidak menyebabkan fitur dengan skala lebih besar mendominasi perhitungan jarak.

### 6. K-Means Clustering

Menerapkan algoritma K-Means untuk mengelompokkan pengguna berdasarkan kemiripan pola penggunaan smartphone.

Konfigurasi clustering akhir:

- Algoritma: K-Means
- Jumlah cluster: 2
- Jumlah fitur: 5 indikator penggunaan smartphone

Hasil clustering kemudian dianalisis berdasarkan karakteristik setiap kelompok dan diberikan interpretasi berupa High Usage dan Low Usage.

### 7. Cluster Interpretation

Menganalisis karakteristik setiap cluster menggunakan statistik deskriptif, khususnya nilai median dari kelima fitur yang digunakan.

Median digunakan untuk menggambarkan karakteristik penggunaan yang mewakili masing-masing segmen.

### 8. Principal Component Analysis (PCA)

Menerapkan PCA untuk mentransformasikan lima fitur clustering menjadi dua komponen utama agar hasil pengelompokan dapat divisualisasikan dalam ruang dua dimensi.

Dua komponen utama mempertahankan **97,29% total explained variance**, sehingga dapat digunakan untuk merepresentasikan sebagian besar variasi data dalam visualisasi dua dimensi.

## Hasil Clustering

Algoritma K-Means menghasilkan dua segmen pengguna smartphone dari total 700 data.

### Distribusi Cluster

| Segmen Pengguna | Jumlah Pengguna | Persentase |
| --------------- | --------------: | ---------: |
| High Usage      |             275 |      39,3% |
| Low Usage       |             425 |      60,7% |
| **Total**       |         **700** |   **100%** |

### Karakteristik Setiap Cluster

Berikut merupakan perbandingan nilai median dari masing-masing fitur pada kedua cluster.

| Indikator Penggunaan     |  High Usage |   Low Usage |
| ------------------------ | ----------: | ----------: |
| App Usage Time           |   474 menit |   132 menit |
| Screen On Time           |     7,9 jam |     3,1 jam |
| Battery Drain            |   2.397 mAh |     917 mAh |
| Number of Apps Installed | 79 aplikasi | 32 aplikasi |
| Data Usage               |    1.493 MB |      457 MB |

### 1. High Usage

Segmen ini terdiri dari **275 pengguna atau 39,3%** dari keseluruhan dataset.

Karakteristiknya meliputi:

- Durasi penggunaan aplikasi harian lebih tinggi.
- Waktu layar aktif lebih lama.
- Konsumsi baterai harian lebih besar.
- Jumlah aplikasi terpasang lebih banyak.
- Penggunaan data harian lebih tinggi.

Karakteristik tersebut menunjukkan kelompok pengguna dengan intensitas penggunaan smartphone yang relatif tinggi.

### 2. Low Usage

Segmen ini terdiri dari **425 pengguna atau 60,7%** dari keseluruhan dataset.

Karakteristiknya meliputi:

- Durasi penggunaan aplikasi harian lebih rendah.
- Waktu layar aktif lebih singkat.
- Konsumsi baterai harian lebih sedikit.
- Jumlah aplikasi terpasang lebih sedikit.
- Penggunaan data harian lebih rendah.

Karakteristik tersebut menunjukkan kelompok pengguna dengan intensitas penggunaan smartphone yang relatif rendah.

## Principal Component Analysis (PCA)

PCA diterapkan untuk mengurangi lima dimensi fitur clustering menjadi dua komponen utama sehingga hasil pengelompokan dapat divisualisasikan dalam ruang dua dimensi.

| Komponen Utama | Explained Variance |
| -------------- | -----------------: |
| PC1            |             95,77% |
| PC2            |              1,53% |
| **Total**      |         **97,29%** |

Dua komponen utama mempertahankan 97,29% total variasi data. Hasil tersebut menunjukkan bahwa representasi dua dimensi masih mampu mempertahankan sebagian besar informasi variasi dari fitur yang digunakan.

PCA dalam proyek ini digunakan untuk reduksi dimensi dan visualisasi, bukan sebagai metode penentuan label perilaku pengguna.

## Temuan Utama

1. **Teridentifikasi dua segmen pengguna.** K-Means berhasil mengelompokkan 700 pengguna smartphone menjadi High Usage dan Low Usage.
2. **Segmen Low Usage memiliki jumlah pengguna lebih besar.** Sebanyak 60,7% pengguna berada pada segmen Low Usage, sedangkan 39,3% lainnya berada pada segmen High Usage.
3. **Terdapat perbedaan intensitas penggunaan pada kelima indikator.** Segmen High Usage memiliki nilai median lebih tinggi pada durasi penggunaan aplikasi, waktu layar aktif, konsumsi baterai, jumlah aplikasi, dan penggunaan data.
4. **PCA mempertahankan sebagian besar variasi data.** Dua komponen utama menjelaskan 97,29% total variasi sehingga dapat digunakan untuk membantu visualisasi hasil clustering.

## Tools & Teknologi

| Kategori                | Teknologi                          |
| ----------------------- | ---------------------------------- |
| Bahasa Pemrograman      | Python                             |
| Manipulasi Data         | Pandas, NumPy                      |
| Visualisasi Data        | Matplotlib, Seaborn                |
| Machine Learning        | Scikit-learn                       |
| Algoritma Clustering    | K-Means                            |
| Reduksi Dimensi         | Principal Component Analysis (PCA) |
| Lingkungan Pengembangan | Jupyter Notebook                   |

## Struktur Repository

```text
smartphone-user-behavior-segmentation/
│
├── Dataset/
│   └── smartphone_user_behavior.csv
│
├── Smartphone User Behavior Segmentation.ipynb
│
└── README.md
```

_Catatan: Sesuaikan nama folder dan file dengan struktur repository yang sebenarnya._

## Cara Menjalankan Proyek

1. Clone repository:

   ```bash
   git clone https://github.com/username/smartphone-user-behavior-segmentation.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd smartphone-user-behavior-segmentation
   ```

3. Instal library yang dibutuhkan:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Buka file `Smartphone User Behavior Segmentation.ipynb` dan jalankan setiap sel secara berurutan.

## Keterbatasan Analisis

- Hasil segmentasi merepresentasikan pola yang ditemukan pada dataset ini dan tidak secara otomatis dapat digeneralisasikan ke seluruh pengguna smartphone.
- Label High Usage dan Low Usage merupakan interpretasi terhadap karakteristik setiap cluster, bukan kategori perilaku yang telah ditentukan sebelumnya.
- K-Means menggunakan perhitungan jarak sehingga hasil pengelompokan dapat dipengaruhi oleh penskalaan fitur dan pemilihan jumlah cluster.
- PCA digunakan untuk visualisasi dalam dua dimensi dan tidak secara langsung mengukur kualitas hasil clustering.

## Kesimpulan

Proyek ini menunjukkan penerapan unsupervised machine learning untuk mengidentifikasi segmentasi pengguna smartphone berdasarkan pola penggunaan sehari-hari.

Melalui algoritma K-Means, sebanyak 700 pengguna berhasil dikelompokkan menjadi dua segmen, yaitu High Usage sebanyak 275 pengguna dan Low Usage sebanyak 425 pengguna. Kedua kelompok menunjukkan perbedaan karakteristik pada durasi penggunaan aplikasi, waktu layar aktif, konsumsi baterai, jumlah aplikasi terpasang, dan penggunaan data.

Selain itu, penerapan PCA mampu mempertahankan 97,29% total explained variance dalam dua komponen utama sehingga membantu merepresentasikan hasil clustering dalam visualisasi dua dimensi.

Secara keseluruhan, proyek ini menerapkan tahapan data preprocessing, exploratory data analysis, feature selection, K-Means clustering, interpretasi cluster, dan dimensionality reduction dalam sebuah alur kerja unsupervised machine learning.

---

**Penulis:** Muhammad Makhdum Wahid  
**Proyek:** Smartphone User Behavior Segmentation  
**Kategori:** Unsupervised Machine Learning – Clustering
