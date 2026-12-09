# UAS Teknik Optimasi — Kelompok 12

## Optimasi Penugasan Armada serta Penjadwalan Penggantian dan Pengisian Baterai EV

**Skenario 2: Lonjakan Tarif Listrik dan Harga Suku Cadang**

Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya (2026)

| Nama | NIM |
|---|---|
| Gatari Dwi Panefi | 23031554110 |
| Danisa Ariatna Putri | 23031554048 |
| Thea Bayu Revalina | 23031554035 |

**Dosen Pengampu:** Dr. Belgis Ainatul Iza, S.Si., M.Mat. dan Moh. Khoridatul Huda, S.Pd., M.Si., Ph.D.

## Deskripsi Proyek

Proyek ini terdiri atas dua tahap optimasi:

1. **Tahap 1 (penugasan armada):** memasangkan 4 baterai ke 4 rute pengiriman dengan biaya operasional minimum.
2. **Tahap 2 (Integer Linear Programming):** menentukan waktu penggantian Baterai 4 dan mode pengisian (normal atau fast charging) selama 150 siklus.

## Skenario

| Parameter | A (normal) | B (Skenario 2) |
|---|---|---|
| Biaya penugasan Rute C dan D | Sesuai data | Naik 25% |
| Biaya fast charging, siklus > 80 | Sesuai data | Naik 40% |
| Biaya penggantian baterai, siklus > 80 | Sesuai data | Naik 20% |

## Batasan Model Tahap 2

- Kapasitas baterai minimal 70%.
- Penggantian baterai maksimal 2 kali.
- Fast charging maksimal 40% dari total siklus (60 siklus).
- Setiap fast charging menambah degradasi 0,15%.
- Kapasitas kembali tepat 100% saat baterai diganti.

## Hasil Utama

Biaya dalam ribu rupiah.

| Indikator | A (normal) | B (Skenario 2) |
|---|---|---|
| Total biaya Tahap 1 | 750,00 | 863,75 |
| Total biaya Tahap 2 | 7.780,94 | 7.829,05 |
| Siklus penggantian | 75 | 75 |
| Fast charging pada siklus ≤ 80 | 19 | 60 |
| Fast charging pada siklus > 80 | 41 | 0 |
| Kapasitas minimum | 70,12% | 73,70% |

- Tahap 1 memiliki 4 solusi optimal dengan biaya yang sama, baik pada kondisi A maupun B.
- Tanpa penjadwalan ulang, Skenario 2 menaikkan biaya Tahap 2 sebesar 524,70. Dengan optimasi ulang, kenaikannya hanya 48,11.

## Struktur Repository

```text
UAS-Optimasi/
├── Dataset_Optimasi_EV.xlsx   # Dataset (Matriks_Penugasan, Data_1 s.d. Data_4)
├── uas_kelompok12.ipynb       # Model, verifikasi, dan analisis sensitivitas
├── grafik_kapasitas.png       # Profil kapasitas baterai
├── grafik_sensitivitas.png    # Biaya terhadap siklus penggantian
└── README.md
```

Kelompok 12 memakai sheet `Matriks_Penugasan` untuk Tahap 1 dan `Data_4` untuk Tahap 2.

## Cara Menjalankan

Membutuhkan Python 3.10 atau lebih baru.

```bash
git clone https://github.com/nyxrtea/UAS-Optimasi.git
cd UAS-Optimasi
pip install numpy pandas scipy matplotlib openpyxl pulp==2.9.0 notebook
jupyter notebook uas_kelompok12.ipynb
```

Pilih **Restart & Run All**. Proses penyelesaian ILP dapat memakan waktu beberapa menit, tergantung perangkat.

## Metode dan Verifikasi

- **Tahap 1:** `linear_sum_assignment` (SciPy), diperiksa dengan langkah metode Hungarian dan enumerasi 24 permutasi.
- **Tahap 2:** PuLP dengan solver CBC, diperiksa dengan metode eksak berbasis enumerasi dan simulasi ulang kapasitas.
- **Sensitivitas:** dekomposisi dampak harga, waktu penggantian, dan kuota fast charging.

---

*Proyek ini disusun untuk memenuhi tugas Ujian Akhir Semester (UAS) dengan topik optimasi pengisian daya dan penggantian baterai kendaraan listrik menggunakan Integer Linear Programming (ILP).* 
