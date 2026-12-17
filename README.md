
# UAS Machine Learning: K-Means, PCA, dan Q-Learning

## Identitas Mahasiswa

| Keterangan | Isi |
|---|---|
| Nama | Akbar Fadil |
| NIM | 241011400573 |
| Kelas | Reg B |
| Random State | 73 |

## Tujuan

Tugas ini bertujuan menerapkan tiga algoritma Machine Learning pada dataset dan environment baru, yaitu:

1. K-Means Clustering untuk segmentasi pelanggan kedai kopi.
2. PCA + K-Means untuk segmentasi smartphone.
3. Q-Learning untuk mencari jalur terbaik pada lingkungan labirin.

Model dan metrik evaluasi diimplementasikan sendiri menggunakan NumPy. Library Pandas dan Matplotlib digunakan untuk pengolahan data dan visualisasi. Scikit-learn hanya digunakan pada bagian bonus sebagai pembanding.

## Dataset

| File | Kolom | Keterangan |
|---|---|---|
| Kopi_Data.csv | Kunjungan, Belanja | 120 data pelanggan kedai kopi tanpa label. |
| Smartphone_Data.csv | Harga, RAM, Storage, Kamera, Baterai, Berat, Layar | 120 data spesifikasi smartphone tanpa label. |
| Maze_Map.csv | Tanpa header | Peta labirin 7 × 9 untuk simulasi Q-Learning. |

## Bagian A: K-Means Clustering

Dataset yang digunakan adalah data pelanggan kedai kopi dengan dua fitur, yaitu jumlah kunjungan per bulan dan rata-rata belanja per kunjungan.

Data dilakukan scaling menggunakan StandardScaler agar kedua fitur memiliki skala yang sebanding.

Pemilihan jumlah cluster menggunakan Elbow Method dan Silhouette Score. Hasil terbaik menunjukkan K = 4 dengan Silhouette Score sebesar 0,6325.

### Hasil Clustering

| Cluster | Jumlah | Rata-rata Kunjungan | Rata-rata Belanja | Segmen |
|---|---:|---:|---:|---|
| 0 | 35 | 21,8 | Rp27,9 ribu | Rutin Hemat |
| 1 | 31 | 13,9 | Rp75,8 ribu | Reguler Menengah |
| 2 | 30 | 4,5 | Rp47,4 ribu | Sesekali |
| 3 | 24 | 10,3 | Rp121,8 ribu | Royal Premium |

Hasil menunjukkan terdapat empat kelompok pelanggan dengan karakteristik yang berbeda.

Prediksi lima pelanggan baru:
- P1: Rutin Hemat
- P2: Sesekali
- P3: Royal Premium
- P4: Reguler Menengah
- P5: Royal Premium

P5 memiliki hasil prediksi yang paling meragukan karena jaraknya terhadap dua centroid hampir sama.

## Bagian B: PCA + K-Means

Dataset yang digunakan adalah 120 data smartphone dengan tujuh fitur spesifikasi.

Sebelum melakukan PCA, data dilakukan scaling agar setiap fitur memiliki pengaruh yang seimbang.

### Hasil PCA

| Komponen | Explained Variance |
|---|---:|
| PC1 | 44,52% |
| PC2 | 34,43% |
| Total 2 Komponen | 78,95% |
| Total 3 Komponen | 85,81% |

Dua komponen utama mampu mempertahankan 78,95% informasi dari keseluruhan fitur.

K-Means pada hasil PCA menghasilkan K = 4 dengan Silhouette Score sebesar 0,7091.

### Hasil Segmentasi Smartphone

| Segmen | Jumlah Smartphone |
|---|---:|
| Flagship | 27 |
| Performa & Baterai Besar | 30 |
| Mid-range | 33 |
| Entry-level | 30 |
| Total | 120 |

Hasil perbandingan dengan K-Means pada tujuh fitur asli menunjukkan 117 dari 120 smartphone memiliki kelompok yang sama.

Tanpa scaling, seluruh data cenderung masuk ke satu cluster sehingga scaling sangat penting dalam proses pengelompokan.

## Bagian C: Q-Learning

Q-Learning diterapkan pada lingkungan GridWorld berupa labirin berukuran 7 × 9.

Environment dimodifikasi dengan menambahkan sel lumpur yang memiliki reward -10 dan tidak mengakhiri episode.

### Hasil Pengujian

| Pengujian | Hasil |
|---|---|
| Random Agent mencapai goal | 4,9% |
| Random Agent jatuh ke lubang | 93,4% |
| Rata-rata reward Random Agent | -54,43 |
| Reward 50 episode pertama Q-Learning | -47,44 |
| Reward 50 episode terakhir Q-Learning | +10,34 |
| Jalur yang dipelajari | 10 langkah |
| Total reward jalur | 11 |
| Melewati lumpur | Tidak |

Hasil menunjukkan Q-Learning mampu mempelajari jalur yang memberikan reward lebih baik dibandingkan Random Agent.

### Eksperimen Reward Lumpur

| Reward Lumpur | Keputusan Jalur |
|---|---|
| -1 | Melewati lumpur |
| -2 | Melewati lumpur |
| -5 | Menghindari lumpur |
| -10 | Menghindari lumpur |

Titik impas total reward adalah -3. Hasil eksperimen menunjukkan keputusan agent juga dipengaruhi oleh proses eksplorasi dan nilai Q yang dipelajari.

### Eksperimen Hyperparameter

| Parameter | Hasil |
|---|---|
| Alpha = 0,01 | Gagal menemukan jalur, timeout |
| Alpha = 0,1 | Berhasil |
| Alpha = 0,5 | Berhasil |
| Epsilon Decay = 0,999 | Reward training rendah |

Pengujian menunjukkan bahwa pemilihan hyperparameter memengaruhi keberhasilan proses pembelajaran Q-Learning.

## Bonus: Perbandingan dengan Scikit-Learn

Hasil implementasi sendiri dibandingkan dengan Scikit-Learn.

- Scaling dan PCA menghasilkan nilai yang identik.
- K-Means data kopi menghasilkan inertia dan silhouette yang identik untuk K = 1 sampai K = 5.
- Pada K = 6 sampai K = 8 terdapat perbedaan akibat inisialisasi centroid.
- K-Means pada PCA smartphone menghasilkan inertia 57,985 pada implementasi sendiri dan 57,962 pada Scikit-Learn.
- Terdapat satu smartphone yang memiliki perbedaan cluster dari total 120 data.

Perbedaan hasil dapat terjadi karena metode inisialisasi centroid yang digunakan berbeda.

## Kesimpulan

Berdasarkan hasil pengerjaan, algoritma K-Means berhasil mengelompokkan pelanggan kedai kopi menjadi empat segmen dengan karakteristik berbeda.

Penerapan PCA mampu mempertahankan 78,95% informasi menggunakan dua komponen utama dan menghasilkan empat kelompok smartphone.

Pada bagian Q-Learning, agent berhasil mempelajari jalur dengan total reward 11 tanpa melewati lumpur. Hasil ini menunjukkan bahwa Q-Learning dapat mempelajari strategi berdasarkan reward yang diberikan.

Secara keseluruhan, ketiga algoritma berhasil diterapkan pada dataset dan environment baru. Hasil pengujian juga menunjukkan bahwa scaling, pemilihan parameter, dan desain reward berpengaruh terhadap performa algoritma.

## Struktur Repository

```text
uas-machine-learning-241011400573/
│
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Cara Menjalankan

1. Buka repository GitHub.
2. Pilih file tugas_UAS.ipynb.
3. Klik Open in Colab.
4. Hubungkan Google Colab.
5. Pastikan seluruh dataset tersedia.
6. Jalankan notebook menggunakan Run All.

Library yang digunakan:
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn (khusus bagian bonus)
