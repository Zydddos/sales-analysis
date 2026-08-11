# 🛒 Analisis Performa Penjualan

## Tentang Project

Project ini merupakan analisis data transaksi penjualan menggunakan Python untuk mengetahui performa penjualan dan profit berdasarkan kategori produk, sub-kategori, wilayah, metode pembayaran, dan waktu.

Analisis dilakukan menggunakan **Exploratory Data Analysis (EDA)** dan visualisasi data untuk menghasilkan insight serta rekomendasi berdasarkan data.

---

## Tujuan

- Mengetahui performa sales dan profit secara keseluruhan.
- Mengidentifikasi kategori dan sub-kategori dengan performa terbaik.
- Menganalisis performa berdasarkan wilayah.
- Menganalisis penggunaan dan performa metode pembayaran.
- Melihat tren sales dan profit dari waktu ke waktu.
- Menghasilkan insight dan rekomendasi berdasarkan hasil analisis.

---

## Dataset

Dataset terdiri dari **1.194 transaksi** dengan informasi mengenai:

- Tanggal transaksi
- Customer
- Kategori produk
- Sub-kategori produk
- Sales / Amount
- Quantity
- Profit
- Metode pembayaran
- State
- Kota

### Variabel Dataset

| Variabel | Deskripsi |
|---|---|
| `Order_ID` | ID transaksi |
| `Amount` | Nilai penjualan |
| `Profit` | Keuntungan |
| `Quantity` | Jumlah produk terjual |
| `Category` | Kategori produk |
| `Sub-Category` | Sub-kategori produk |
| `PaymentMode` | Metode pembayaran |
| `Order Date` | Tanggal transaksi |
| `CustomerName` | Nama customer |
| `State` | State/wilayah |
| `City` | Kota |
| `Year-Month` | Periode transaksi berdasarkan bulan |

---

## Tools & Teknologi

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

---

## Struktur Project

```text
sales-performance-analysis/
│
├── data/
│   └── sales.csv
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   └── 02_sales_analysis.ipynb
│
├── images/
│
├── README.md
└── requirements.txt
```

---

## Analisis

Project ini terdiri dari dua notebook utama.

### 01. Exploratory Data Analysis (EDA)

Tahapan EDA meliputi:

- Memahami struktur dataset.
- Mengecek jumlah baris dan kolom.
- Mengecek tipe data setiap variabel.
- Mengecek missing value.
- Mengecek data duplikat.
- Mengeksplorasi nilai unik pada variabel kategorikal.
- Mengidentifikasi kategori produk yang tersedia.
- Mengidentifikasi sub-kategori produk yang tersedia.
- Mengidentifikasi metode pembayaran yang digunakan.

### 02. Sales Performance Analysis

Analisis dilakukan berdasarkan beberapa aspek:

- Overall Sales Performance
- Category Analysis
- Sub-Category Analysis
- Geographic Analysis
- Payment Method Analysis
- Time Series Analysis

---

## Key Findings

### Category

- **Office Supplies** memiliki total profit tertinggi sebesar **551.575**.
- **Furniture** memiliki profit margin kategori tertinggi sebesar **26,51%**.
- Hal ini menunjukkan bahwa kategori dengan total profit terbesar tidak selalu memiliki profit margin tertinggi.

### Sub-Category

- **Markers** memiliki total profit tertinggi sebesar **174.749**.
- **Bookcases** memiliki profit margin tertinggi sebesar **28,56%**.
- Total profit dan profit margin memberikan perspektif yang berbeda dalam menilai performa produk.

### Geographic

- **Florida** memiliki total profit tertinggi sebesar **308.706**.
- Florida juga memiliki profit margin tertinggi sebesar **28,29%**.
- **New York** memiliki total sales tertinggi sebesar **1.130.048** dan quantity tertinggi sebanyak **2.479 unit**.
- Sales dan quantity yang tinggi tidak selalu menghasilkan profit tertinggi.

### Payment Method

- **Debit Card** memiliki jumlah transaksi, total sales, dan total profit tertinggi.
- **Credit Card** memiliki profit margin tertinggi sebesar **27,27%**.
- Metode pembayaran dengan total profit terbesar tidak selalu memiliki profit margin tertinggi.

### Time Series

Performa sales dan profit mengalami fluktuasi sepanjang periode pengamatan.

- **Sales tertinggi:** Desember 2022 sebesar **204.413**
- **Profit tertinggi:** Agustus 2022 sebesar **58.918**
- **Sales terendah:** Januari 2021 sebesar **22.187**
- **Profit terendah:** Maret 2020 sebesar **6.192**

Sales dan profit tidak selalu mencapai nilai tertinggi pada bulan yang sama.

---

## Rekomendasi

Berdasarkan hasil analisis, beberapa rekomendasi yang dapat diberikan adalah:

1. Mempertahankan dan mengembangkan kategori **Office Supplies** karena memberikan kontribusi total profit terbesar.

2. Melakukan evaluasi terhadap sub-kategori dengan profit margin rendah seperti **Phones** dan **Pens** untuk meningkatkan profitabilitas.

3. Mempertahankan performa penjualan di **Florida** karena memiliki total profit dan profit margin tertinggi.

4. Mengevaluasi penggunaan metode pembayaran **COD** karena memiliki profit margin terendah sebesar **22,40%**.

5. Menganalisis faktor yang menyebabkan tingginya performa sales dan profit pada tahun **2022** untuk menemukan strategi yang dapat diterapkan pada periode dengan performa lebih rendah.

---

## Kesimpulan

Hasil analisis menunjukkan bahwa performa penjualan tidak hanya dapat dilihat dari total sales atau quantity, tetapi juga perlu mempertimbangkan profit dan profit margin.

Setiap kategori, sub-kategori, wilayah, dan metode pembayaran memiliki karakteristik performa yang berbeda.

Selain itu, sales dan profit mengalami fluktuasi sepanjang periode pengamatan, dengan performa tertinggi terjadi pada tahun 2022.

Analisis ini memberikan gambaran mengenai area yang memiliki performa baik serta area yang masih dapat dievaluasi untuk meningkatkan profitabilitas.

---

## Cara Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/Zydddos/sales-performance-analysis.git
```

### 2. Masuk ke Folder Project

```bash
cd sales-performance-analysis
```

### 3. Install Library

```bash
pip install -r requirements.txt
```

### 4. Jalankan Notebook

Buka folder:

```text
notebooks/
```

Kemudian jalankan:

```text
01_EDA.ipynb
02_Analysis.ipynb
```

Notebook dapat dijalankan menggunakan **Jupyter Notebook** atau **Visual Studio Code**.

---

##  Author

**Muhammad Fathiy Zumar Yazid**