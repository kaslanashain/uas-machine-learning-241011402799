# UAS Machine Learning – K-Means, PCA, & Q-Learning

Repositori pengumpulan Tugas UAS Mata Kuliah **Machine Learning** (`uas-machine-learning-241011402799`).

## Identitas Mahasiswa
- **Nama:** MUHAMMAD FADHLI AL AKHBAR
- **NIM:** 241011402799
- **Kelas:** 05TPLM003 (Reg B)
- **Random State:** `99` (2 digit terakhir NIM)

## Struktur Repositori
```text
uas-machine-learning-241011402799/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Ringkasan Hasil

### Bagian A – K-Means Clustering (`Kopi_Data.csv`)
- **Scaling:** `StandardScaler` mandiri (`Kunjungan`: mean = 13,125, std = 6,994; `Belanja`: mean = 63,925, std = 35,101).
- **Sensitivitas Inisialisasi (K=4, `random_state` 99–108):** Inertia terkecil = **23,6910** (rs 99–107), inertia terbesar = **45,7919** (rs 108, terjebak *local minimum*).
- **K Terpilih:** **K = 4** (Elbow jelas di K=4; Silhouette Score tertinggi = **0,6325**).
- **Segmen Pelanggan:**
  - C0 – *Pelanggan Premium (Big Spender)* (24 orang, rata-rata 10,33 kunjungan, Rp121,79 ribu)
  - C1 – *Pelanggan Reguler Menengah* (31 orang, rata-rata 13,87 kunjungan, Rp75,81 ribu)
  - C2 – *Pelanggan Sesekali / Kasual* (30 orang, rata-rata 4,47 kunjungan, Rp47,37 ribu)
  - C3 – *Pelanggan Harian Hemat* (35 orang, rata-rata 21,80 kunjungan, Rp27,91 ribu)
- **Pelanggan Baru Paling Meragukan:** **P5 (8, 95)** di perbatasan C0 (jarak 0,8330) dan C1 (jarak 1,0019), selisih hanya 0,1689.

### Bagian B – PCA + K-Means (`Smartphone_Data.csv`)
- **Explained Variance:** PC1 = **44,52%**, PC2 = **34,43%** (kumulatif 2 komponen = **78,95%**); minimal 80% dicapai pada **3 komponen (85,81%)**.
- **Interpretasi Komponen:** PC1 merepresentasikan kelas performa/spesifikasi & harga (`Harga`, `RAM`, `Storage`, `Kamera`); PC2 merepresentasikan ukuran fisik & kapasitas daya (`Berat`, `Baterai`, `Layar`).
- **K Terpilih pada `X_pca`:** **K = 4** (Inertia = **57,9853**, Silhouette Score tertinggi = **0,7091**).
- **PCA vs 7 Fitur Asli:** **117/120 (97,5%)** smartphone dikelompokkan konsisten; hanya **3 smartphone** berbeda di perbatasan segmen.
- **Prediksi Smartphone Baru:** H1 → *Entry-Level*, H2 → *Flagship Premium*, H3 → *Gaming / Power-User*, H4 → *Mid-Range Ringkas & Kamera Baik*.

### Bagian C – Q-Learning (`Maze_Map.csv`)
- **Jalur Manual Optimal:** Jalur memutar tidak melewati lumpur = **10 langkah, reward +11** (lebih baik dari lewat lumpur = 8 langkah, reward +4).
- **Random Agent (1000 episode):** 57 goal (5,7%), 913 hole (91,3%), 30 time out (3,0%).
- **Training Q-Learning (500 episode):** Rata-rata reward meningkat dari **-47,80** (50 episode awal) menjadi **+8,10** (50 episode akhir); mulai episode **201–250** agent mencapai `G` ≥ 94% secara konsisten.
- **Jalur yang Dipelajari (`agent.play`):** **10 langkah**, total reward **+11**, **tidak melewati lumpur** (100% sesuai perhitungan manual).
- **Eksperimen Reward Lumpur:** Melewati lumpur saat `mud = -1` (R=+13) dan `-2` (R=+12); memutar saat `mud = -5` dan `-10` (R=+11). Titik impas reward terjadi pada **`mud = -3`** (kedua jalur R=+11).
- **Eksperimen Hyperparameter:** `alpha = 0,01` gagal konvergen dalam 500 episode; `epsilon_decay = 0,999` tetap rendah saat training (avg -20,70) namun Q-table sudah mempelajari jalur optimal (+11).

### Bonus – Perbandingan dengan scikit-learn
- **Bagian A:** Inertia (23,6910), Silhouette (0,6325), dan pembagian cluster 100% identik.
- **Bagian B:** `explained_variance_ratio_` dan loading PCA identik; K-Means `scikit-learn` (`k-means++`) sedikit lebih rendah inertianya (57,9624 vs 57,9853) dengan hanya 1 data berbeda label.
