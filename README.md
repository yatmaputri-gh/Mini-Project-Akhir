# Pengelompokan Kabupaten/Kota di Provinsi Jawa Barat Menggunakan Hierarchical Clustering

## Ringkasan
Mini project ini menerapkan **hierarchical clustering agglomerative** untuk mengelompokkan 27 kabupaten/kota di Provinsi Jawa Barat berdasarkan karakteristik sosial ekonomi. Analisis membandingkan empat metode linkage dan mengevaluasi hasil pengelompokan menggunakan silhouette coefficient.

## Tujuan
- Mengelompokkan kabupaten/kota di Jawa Barat berdasarkan kemiripan karakteristik sosial ekonomi.
- Membandingkan hasil metode *single*, *complete*, *average*, dan *Ward.D2*.
- Menentukan jumlah dan metode cluster yang paling sesuai serta menginterpretasikan karakteristik setiap cluster.

## Data dan Variabel
Data mencakup 27 kabupaten/kota di Provinsi Jawa Barat. Enam indikator yang digunakan adalah:

| Indikator | Keterangan |
|---|---|
| Stunting | Prevalensi stunting |
| Kemiskinan | Persentase penduduk miskin |
| TPT | Tingkat Pengangguran Terbuka |
| Jumlah penduduk | Jumlah penduduk kabupaten/kota |
| RLS | Rata-rata lama sekolah |
| PDRB | Pertumbuhan PDRB |

Data dihimpun dari publikasi/tabel Badan Pusat Statistik dan sumber statistik terkait sebagaimana dirinci dalam laporan akhir. Periode referensi antarindikator mengikuti ketersediaan data pada masing-masing sumber.

## Metodologi
1. Menggabungkan data indikator sosial ekonomi kabupaten/kota.
2. Melakukan standardisasi variabel menggunakan **Z-score**.
3. Menghitung jarak antarwilayah menggunakan **Euclidean distance**.
4. Membangun hierarchical clustering agglomerative dengan metode *single*, *complete*, *average*, dan *Ward.D2*.
5. Membandingkan hasil pengelompokan menggunakan rata-rata silhouette.
6. Membentuk tiga cluster dengan metode terpilih.
7. Menyusun profil cluster berdasarkan rata-rata indikator pada skala asli.

## Visualisasi Analisis

### Standardisasi variabel
![Standardisasi variabel](assets/01_standardisasi_variabel.png)

### Dendrogram empat metode linkage
| Single | Complete |
|---|---|
| ![Dendrogram Single](assets/02_dendrogram_single.png) | ![Dendrogram Complete](assets/03_dendrogram_complete.png) |

| Average | Ward.D2 |
|---|---|
| ![Dendrogram Average](assets/04_dendrogram_average.png) | ![Dendrogram Ward](assets/05_dendrogram_ward.png) |

### Silhouette plot
| Single | Complete |
|---|---|
| ![Silhouette Single](assets/06_silhouette_single.png) | ![Silhouette Complete](assets/07_silhouette_complete.png) |

| Average | Ward.D2 |
|---|---|
| ![Silhouette Average](assets/08_silhouette_average.png) | ![Silhouette Ward](assets/09_silhouette_ward.png) |

## Hasil Evaluasi Metode
Rata-rata silhouette untuk tiga cluster (k = 3):

| Metode linkage | Rata-rata silhouette |
|---|---:|
| Average | 0,2972 |
| Ward.D2 | 0,2848 |
| Complete | 0,1950 |
| Single | 0,1785 |

Metode *Average* memiliki nilai silhouette tertinggi, tetapi menghasilkan satu cluster beranggotakan satu wilayah dan ukuran cluster yang sangat tidak seimbang. Metode **Ward.D2** dipilih karena menghasilkan pembagian cluster yang lebih seimbang (6, 15, dan 6 wilayah), tanpa cluster tunggal, dengan nilai silhouette yang hanya sedikit lebih rendah.

## Hasil Pengelompokan Ward.D2 (k = 3)

**Cluster 1 — 6 wilayah**
- Kabupaten Bogor
- Kabupaten Bandung
- Kabupaten Bekasi
- Kota Bandung
- Kota Bekasi
- Kota Depok

**Cluster 2 — 15 wilayah**
- Kabupaten Sukabumi
- Kabupaten Cianjur
- Kabupaten Garut
- Kabupaten Tasikmalaya
- Kabupaten Ciamis
- Kabupaten Kuningan
- Kabupaten Cirebon
- Kabupaten Majalengka
- Kabupaten Sumedang
- Kabupaten Indramayu
- Kabupaten Subang
- Kabupaten Purwakarta
- Kabupaten Karawang
- Kabupaten Bandung Barat
- Kabupaten Pangandaran

**Cluster 3 — 6 wilayah**
- Kota Bogor
- Kota Sukabumi
- Kota Cirebon
- Kota Cimahi
- Kota Tasikmalaya
- Kota Banjar

## Profil Cluster
Rata-rata indikator pada skala asli:

| Indikator | Cluster 1 | Cluster 2 | Cluster 3 |
|---|---:|---:|---:|
| Stunting (%) | 15,70 | 16,36 | 18,94 |
| Kemiskinan (%) | 4,17 | 8,51 | 6,47 |
| TPT (%) | 7,37 | 5,92 | 7,16 |
| Jumlah penduduk (jiwa) | 3.383.343 | 1.830.203 | 568.464 |
| RLS (tahun) | 10,79 | 8,07 | 10,32 |
| Pertumbuhan PDRB (%) | 5,73 | 5,91 | 5,95 |

**Interpretasi singkat:**
- **Cluster 1** memiliki rata-rata jumlah penduduk terbesar, kemiskinan dan stunting terendah, serta RLS tertinggi. Namun, TPT-nya juga paling tinggi.
- **Cluster 2** memiliki tingkat kemiskinan tertinggi dan RLS terendah, tetapi TPT paling rendah.
- **Cluster 3** memiliki rata-rata jumlah penduduk terkecil dan prevalensi stunting tertinggi di antara ketiga cluster.

## Kesimpulan
Hierarchical clustering menghasilkan tiga kelompok kabupaten/kota dengan karakteristik sosial ekonomi yang berbeda. Berdasarkan pertimbangan nilai silhouette dan keseimbangan ukuran cluster, Ward.D2 dipilih sebagai metode yang paling sesuai untuk interpretasi hasil pada analisis ini. Hasil cluster dapat menjadi gambaran awal untuk memahami variasi kondisi sosial ekonomi antarwilayah di Jawa Barat.

## Tools
- R
- RStudio
- Hierarchical clustering
- Euclidean distance
- Silhouette analysis

---
**Mata Kuliah:** Pemrograman Statistik  
**Program Studi:** Statistika dan Sains Data  
**Institusi:** IPB University
