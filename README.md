# Segmentasi Pelanggan Online Retail II dengan RFM dan Clustering

Proyek ini mengelompokkan pelanggan pada dataset **Online Retail II** berdasarkan **RFM** (*Recency, Frequency, Monetary*), membandingkan lima algoritma clustering, lalu menguji apakah segmennya berguna pada periode berikutnya.

**Hasil singkat:**

- Pelanggan membentuk **satu sebaran menerus**, bukan kelompok yang terpisah alami. Silhouette pada `k = 2` adalah 0,438, sedangkan data pembanding tanpa kelompok menghasilkan 0,424.
- **K-Means** memberi pembagian paling rapi dan stabil di antara lima algoritma.
- **Empat segmen** lebih berguna daripada dua. Pelanggan inti (20% pelanggan) menyumbang 74% belanja, dan 72% sampai 84% dari mereka membeli lagi dalam 90 hari.
- Untuk sekadar mengurutkan pelanggan, **skor RFM sederhana lebih baik** daripada segmen hasil clustering.

## Daftar Isi

- [Ringkasan Proyek](#ringkasan-proyek)
- [Dataset dan Pembersihan](#dataset-dan-pembersihan)
- [Fitur RFM](#fitur-rfm)
- [Jumlah Cluster](#jumlah-cluster)
- [Perbandingan Algoritma](#perbandingan-algoritma)
- [Segmen Pelanggan](#segmen-pelanggan)
- [Uji pada Periode Berikutnya](#uji-pada-periode-berikutnya)
- [Keterbatasan](#keterbatasan)
- [Struktur File](#struktur-file)
- [Cara Menjalankan](#cara-menjalankan)
- [Output](#output)

## Ringkasan Proyek

| Komponen | Keterangan |
|---|---|
| Dataset | Online Retail II |
| Periode data | 1 Desember 2009 - 9 Desember 2011 |
| Unit analisis | Pelanggan |
| Data awal | 1.067.371 baris transaksi |
| Setelah pembersihan | 788.187 baris pembelian dan 17.641 baris pembatalan |
| Pelanggan yang dianalisis | 5.832 |
| Algoritma terpilih | K-Means |
| Jumlah cluster | `k = 2` untuk membandingkan algoritma, `k = 4` untuk segmentasi |

## Dataset dan Pembersihan

File `online_retail_II.xlsx` berisi dua sheet, yaitu `Year 2009-2010` dan `Year 2010-2011`. Sumber: [UCI Machine Learning Repository](https://archive.uci.edu/dataset/502/online+retail+ii).

Langkah pembersihan:

1. **Salinan antar-sheet dibuang.** Kedua sheet sama-sama memuat transaksi 1 sampai 9 Desember 2010, sebanyak 22.523 baris yang isinya sama persis.
2. **Baris tanpa `Customer ID` dibuang**, sekitar 23% data.
3. **Hanya baris produk yang dipakai.** Ongkos kirim, koreksi manual, biaya bank, dan data uji dikeluarkan.
4. **Pembatalan mengurangi nilai belanja.** Contohnya, pelanggan 16446 memesan senilai GBP 168.470 lalu membatalkannya 12 menit kemudian.

Dibanding pembersihan sederhana (membuang baris tanpa ID dan invoice berawalan `C` saja), total belanja turun dari GBP 17,74 juta menjadi GBP 16,41 juta. Pembagian segmen hampir tidak berubah (81 pelanggan pindah segmen pada `k = 4`).

## Fitur RFM

| Fitur | Deskripsi | Interpretasi |
|---|---|---|
| Recency | Hari sejak pembelian terakhir | Semakin kecil, semakin baru berbelanja |
| Frequency | Jumlah invoice pembelian unik | Semakin besar, semakin sering berbelanja |
| Monetary | Belanja produk dikurangi pembatalan (GBP) | Semakin besar, semakin bernilai |

Fitur ditransformasi dengan `log1p()` lalu distandarisasi dengan `scale()`.

## Jumlah Cluster

Silhouette dibandingkan dengan 20 data pembanding yang tidak memiliki kelompok, tetapi sebaran tiap fiturnya sama dan korelasinya mirip.

| k | Data asli | Pembanding (rata-rata) | Pembanding (tertinggi) |
|---:|---:|---:|---:|
| 2 | 0,438 | 0,424 | 0,428 |
| 3 | 0,348 | 0,334 | 0,341 |
| 4 | 0,366 | 0,354 | 0,360 |
| 5 | 0,346 | 0,335 | 0,340 |
| 6 | 0,333 | 0,312 | 0,320 |

Nilai tertinggi ada di `k = 2`, tetapi selisihnya dengan data pembanding sangat kecil. Clustering di sini memotong sebaran yang menerus, bukan menemukan kelompok alami.

## Perbandingan Algoritma

Semua algoritma dibandingkan pada `k = 2`.

| Metode | Noise | Cluster terkecil | Silhouette | Shadow | Davies-Bouldin | Calinski-Harabasz | Rank | Layak |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **K-Means** | 0 | 2.323 | 0,438 | 0,574 | 0,969 | 6.144 | 5 | Ya |
| PAM | 0 | 2.620 | 0,429 | 0,577 | 0,985 | 5.994 | 8 | Ya |
| GMM | 0 | 1.812 | 0,298 | 0,651 | 1,090 | 3.117 | 11 | Ya |
| DBSCAN | 57 | 1.594 | 0,276 | 0,688 | 1,139 | 2.840 | 14 | Ya |
| HClust Average | 0 | 1 | 0,556 | 0,465 | 0,371 | 7 | 7 | Tidak |

- Silhouette dan Calinski-Harabasz: lebih besar lebih baik. Shadow dan Davies-Bouldin: lebih kecil lebih baik.
- `Rank` adalah jumlah peringkat Silhouette, Davies-Bouldin, dan Calinski-Harabasz.
- HClust tidak layak karena hanya memisahkan satu pelanggan dari semua yang lain.
- DBSCAN hanya memisahkan pelanggan yang belanja satu kali dari yang belanja lebih dari sekali.

## Segmen Pelanggan

Angka RFM adalah median. Nama segmen ditentukan dari profilnya, bukan dari nomor cluster.

| Segmen | Pelanggan | Recency (hari) | Frequency | Monetary (GBP) | % pelanggan | % belanja | Usulan tindakan |
|---|---:|---:|---:|---:|---:|---:|---|
| Pelanggan inti | 1.189 | 17 | 13 | 4.814 | 20,4% | 73,6% | Jaga layanan dan stok, program loyalitas |
| Aktif, belanja kecil | 1.254 | 24 | 3 | 710 | 21,5% | 6,3% | Rekomendasi produk untuk pembelian berikutnya |
| Mulai menjauh | 1.442 | 184 | 4 | 1.439 | 24,7% | 16,4% | Prioritas kampanye reaktivasi |
| Lama tidak belanja | 1.947 | 402 | 1 | 268 | 33,4% | 3,7% | Pengingat berbiaya rendah |

Usulan tindakan belum diuji dan pengaruhnya perlu diukur, misalnya dengan uji A/B.

## Uji pada Periode Berikutnya

Segmen dibentuk hanya dari transaksi sebelum tanggal potong, lalu dicek siapa yang membeli lagi dalam 90 hari sesudahnya. AUC 0,5 setara tebakan acak dan 1 berarti sempurna.

| Tanggal potong | AUC `k = 2` | AUC `k = 4` | AUC skor RFM kuintil |
|---|---:|---:|---:|
| 9 Desember 2010 | 0,720 | 0,727 | 0,784 |
| 9 Maret 2011 | 0,715 | 0,746 | 0,779 |
| 9 Juni 2011 | 0,731 | 0,774 | 0,803 |
| 9 September 2011 | 0,704 | 0,749 | 0,782 |

Persentase pelanggan yang membeli lagi:

| Tanggal potong | Pelanggan inti | Aktif, belanja kecil | Mulai menjauh | Lama tidak belanja |
|---|---:|---:|---:|---:|
| 9 Desember 2010 | 72% | 25% | 35% | 11% |
| 9 Maret 2011 | 80% | 40% | 37% | 15% |
| 9 Juni 2011 | 81% | 44% | 33% | 12% |
| 9 September 2011 | 84% | 55% | 47% | 20% |

Dua segmen tengah tidak selalu berurutan sama, sehingga perbedaan di antara keduanya perlu dibaca dengan hati-hati.

## Keterbatasan

- Hasil hanya berlaku untuk pelanggan yang memiliki `Customer ID`.
- Sebagian pembatalan berasal dari pembelian sebelum Desember 2009 yang tidak ada di data.
- Pelanggan baru memiliki waktu lebih singkat untuk mengumpulkan Frequency dan Monetary.
- Penjualan ramai menjelang akhir tahun, sehingga Recency dan peluang membeli lagi dipengaruhi musim.
- Dataset tidak memiliki label asli, sehingga akurasi, purity, dan Rand Index terhadap label tidak dapat dihitung.
- Data berasal dari satu toko pada 2009 sampai 2011.

## Struktur File

```text
.
|-- LICENSE
|-- README.md
|-- online_retail_II.xlsx
|-- online_retail_II_SMLpraUAS.Rmd
|-- online_retail_II_SMLpraUAS.ipynb
`-- online_retail_II_SMLpraUAS.pdf
```

## Cara Menjalankan

Install package R yang dibutuhkan:

```r
install.packages(c(
  "readxl",
  "dplyr",
  "lubridate",
  "ggplot2",
  "factoextra",
  "cluster",
  "mclust",
  "fpc",
  "scales",
  "tidyr",
  "clusterSim",
  "dbscan",
  "knitr",
  "rmarkdown"
))
```

Render laporan dari R:

```r
rmarkdown::render("online_retail_II_SMLpraUAS.Rmd")
```

Atau jalankan notebook:

```text
online_retail_II_SMLpraUAS.ipynb
```

## Output

`online_retail_II_SMLpraUAS.pdf` adalah laporan lengkap hasil render Rmd. Notebook berisi analisis yang sama beserta kodenya.
