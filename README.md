# UAS Teknik Optimasi
## Optimasi Penugasan Armada serta Penjadwalan Penggantian dan Pengisian Baterai EV

**Kelompok 12 | Skenario 2**

### 1. Deskripsi Proyek

Proyek ini membahas optimasi strategi pengisian daya (*battery charging*) dan penggantian baterai (*battery replacement*) pada kendaraan listrik (*Electric Vehicle/EV*) menggunakan metode **Integer Linear Programming (ILP)**.

Proyek ini menggunakan dataset `Data_4` sesuai pembagian tugas Ujian Akhir Semester (UAS) untuk Kelompok 12. Skenario eksperimen yang diterapkan adalah **Skenario 2: Lonjakan Tarif Listrik dan Harga Suku Cadang**.

Model optimasi dikembangkan menggunakan bahasa pemrograman Python dengan pustaka PuLP dan solver CBC. Model bertujuan meminimalkan total biaya operasional dengan mempertimbangkan biaya pengisian daya normal, fast charging, biaya penggantian baterai, degradasi kapasitas baterai, serta berbagai batasan operasional.

### 2. Identitas dan Pembagian Tugas

| Komponen | Keterangan |
|---|---|
| Data Tahap 1 | Matriks_Penugasan |
| Data Tahap 2 | Data_4 |
| Skenario Eksperimen Bagian B | Skenario 2 |
| Tema Skenario | Lonjakan tarif listrik dan harga suku cadang |
| Metode Optimasi | Integer Linear Programming (ILP) |

Skenario eksperimen tersebut digunakan sebagai dasar analisis pada Tahap 1B dan Tahap 2B.

### 3. Tujuan Proyek

Tujuan dari proyek ini adalah:

- Menentukan strategi pengisian daya baterai kendaraan listrik yang optimal.
- Menentukan keputusan penggantian baterai berdasarkan kondisi degradasi kapasitas.
- Meminimalkan total biaya pengisian daya dan penggantian baterai.
- Mempertahankan kapasitas baterai agar tidak berada di bawah batas minimum.
- Menganalisis pengaruh lonjakan tarif listrik dan harga suku cadang terhadap hasil optimasi.
- Membandingkan hasil optimasi pada kondisi dasar dan kondisi eksperimen.

### 4. Metode Optimasi

Metode yang digunakan adalah **Integer Linear Programming (ILP)**. Model ini menggabungkan variabel keputusan biner dan variabel kontinu untuk menentukan strategi operasional baterai.

Komponen utama model meliputi:

| Komponen | Keterangan |
|---|---|
| Fungsi tujuan | Meminimalkan total biaya operasional |
| Variabel penggantian | Menentukan siklus penggantian baterai |
| Variabel pengisian | Menentukan penggunaan fast charging |
| Variabel kapasitas | Merepresentasikan kapasitas baterai setiap siklus |
| Degradasi baterai | Memperhitungkan penurunan kapasitas baterai |
| Batas kapasitas minimum | 70% |
| Maksimum penggantian | 2 kali |
| Batas fast charging | Maksimal 40% dari jumlah siklus |
| Solver | CBC melalui PuLP |

### 5. Skenario Eksperimen

Eksperimen dilakukan dengan membandingkan dua kondisi:

**Skenario A: Kondisi Dasar**

Menggunakan parameter biaya awal yang tersedia dalam dataset `Data_4`, meliputi biaya normal charging, fast charging, dan penggantian baterai.

**Skenario B: Lonjakan Tarif Listrik dan Harga Suku Cadang**

Menerapkan penyesuaian biaya untuk merepresentasikan kondisi kenaikan tarif listrik dan harga suku cadang. Perubahan parameter biaya digunakan untuk menganalisis dampaknya terhadap keputusan pengisian daya, penggantian baterai, dan total biaya operasional.

Dalam implementasi kode saat ini, penyesuaian biaya dilakukan dengan parameter kenaikan biaya fast charging sebesar 40% dan biaya penggantian baterai sebesar 20% pada siklus setelah siklus ke-80. Nilai tersebut merupakan parameter eksperimen dalam implementasi model dan perlu disesuaikan apabila terdapat ketentuan persentase resmi dari dosen.

### 6. Struktur Repository

```text
UAS-Optimasi/
│
├── Dataset_Optimasi_EV.xlsx
│
├── uas_kelompok12.ipynb
│
├── grafik_kapasitas.png
│
├── grafik_sensitivitas.png
│
└── README.md
```

**Keterangan file:**

- `Dataset_Optimasi_EV.xlsx`: Dataset sumber yang digunakan dalam proses optimasi, termasuk data `Data_4`.
- `uas_kelompok12.ipynb`: Notebook Python yang berisi proses pengolahan data, pembentukan model ILP, penyelesaian optimasi, dan evaluasi hasil.
- `grafik_kapasitas.png`: Visualisasi perubahan kapasitas baterai selama siklus penggunaan.
- `grafik_sensitivitas.png`: Visualisasi hasil analisis sensitivitas.
- `README.md`: Dokumentasi proyek.

### 7. Teknologi dan Library

Proyek ini menggunakan beberapa teknologi dan pustaka Python berikut:

| Teknologi / Library | Fungsi |
|---|---|
| Python | Bahasa pemrograman utama |
| Jupyter Notebook | Lingkungan pengembangan dan eksekusi program |
| NumPy | Operasi numerik |
| Pandas | Pengolahan dan analisis data |
| PuLP | Pemodelan Integer Linear Programming |
| CBC Solver | Penyelesaian model optimasi |
| Matplotlib | Visualisasi hasil optimasi |
| SciPy | Mendukung perhitungan dan analisis |
| OpenPyXL | Membaca file Excel |

### 8. Instalasi dan Cara Menjalankan

**Persyaratan:**
- Python 3.10 atau lebih baru.
- Visual Studio Code atau Jupyter Notebook.
- Dataset `Dataset_Optimasi_EV.xlsx`.

**Langkah 1. Clone repository**

```bash
git clone https://github.com/nyxrtea/UAS-Optimasi.git
```

**Langkah 2. Masuk ke direktori proyek**

```bash
cd UAS-Optimasi
```

**Langkah 3. Instal library yang diperlukan**

```bash
pip install numpy pandas pulp==2.9.0 matplotlib scipy openpyxl
```

**Langkah 4. Jalankan Jupyter Notebook**

```bash
jupyter notebook
```

**Langkah 5. Jalankan program**

Buka file `uas_kelompok12.ipynb`, kemudian jalankan setiap cell secara berurutan.

Pastikan file dataset berada pada direktori yang sama dengan notebook dan nama sheet yang digunakan sesuai dengan `Data_4`.

### 9. Hasil yang Diharapkan

Melalui proses optimasi, proyek ini menghasilkan:

- Keputusan penggunaan normal charging dan fast charging.
- Jadwal penggantian baterai yang optimal.
- Informasi kapasitas baterai pada setiap siklus.
- Total biaya pengisian daya.
- Total biaya penggantian baterai.
- Total biaya operasional minimum.
- Perbandingan hasil antara kondisi dasar dan skenario eksperimen.
- Grafik kapasitas baterai dan analisis sensitivitas.

---

*Proyek ini disusun untuk memenuhi tugas Ujian Akhir Semester (UAS) dengan topik optimasi pengisian daya dan penggantian baterai kendaraan listrik menggunakan Integer Linear Programming (ILP).* 
