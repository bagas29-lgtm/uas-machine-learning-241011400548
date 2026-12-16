# UAS Machine Learning

| | |
|---|---|
| **Nama** | Bagas Arief Pratama |
| **NIM** | 241011400548 |
| **Kelas** | Reg B |
| **random_state** | 48 (2 digit terakhir NIM) |

## Isi Repository

| File | Keterangan |
|---|---|
| `tugas_UAS.ipynb` | Notebook jawaban (sudah Run All, lengkap dengan output dan analisis) |
| `Kopi_Data.csv` | Data Bagian A (120 pelanggan) |
| `Smartphone_Data.csv` | Data Bagian B (120 smartphone) |
| `Maze_Map.csv` | Peta labirin Bagian C (7 x 9) |

## Cara Menjalankan

1. Taruh keempat file dalam satu folder.
2. Buka `tugas_UAS.ipynb` (Jupyter / VS Code), pilih kernel Python, lalu **Run All**.
3. Library: `numpy`, `pandas`, `matplotlib` (scikit-learn hanya untuk bonus). StandardScaler, KMeans, PCA, GridWorld, QLearning, `draw_grid`, dan `silhouette_score` ditulis sendiri dengan NumPy.

## Ringkasan Hasil

**A. K-Means Kopi**
- K terpilih = **4** (elbow dan silhouette sama-sama menunjuk K=4).
- Silhouette = **0.6325**, inertia = **23.69**.
- Segmen: Pengunjung jarang, Pelanggan harian hemat, Pelanggan rutin menengah, Pelanggan premium.
- Inertia antar `random_state` tidak selalu sama (local minimum), sehingga dipakai `kmeans_best` (n_init=10).

**B. PCA + K-Means Smartphone**
- Explained variance: PC1 44.52%, PC2 34.43%, kumulatif 2 komponen **78.95%**; 3 komponen untuk >= 80%.
- K terpilih = **4**, silhouette (ruang PCA) = **0.7091**.
- Segmen: Flagship, Mid-range ringkas, Baterai jumbo, Entry-level.
- Dibanding K-Means 7 fitur: 3 dari 120 smartphone (2.5%) berbeda cluster.

**C. Q-Learning Labirin (lumpur -10)**
- Jalur lumpur: 8 langkah, total reward 4. Jalur memutar: 10 langkah, total reward 11.
- Hasil training: agent memilih **jalur memutar** (10 langkah, reward 11), tanpa lewat lumpur.
- Reward lumpur -1 dan -2 memilih jalur lumpur; -5 dan -10 memilih jalur memutar (sesuai prediksi).

**D. Pertanyaan konsep** dan **Bonus** (perbandingan dengan scikit-learn: hasil identik) dijawab di notebook.

## Deadline
Reg B: **Jumat, 18 Desember 2026, 23:59 WIB** (commit terakhir sebelum deadline yang dinilai).
