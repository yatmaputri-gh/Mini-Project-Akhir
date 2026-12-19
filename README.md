<div align="center">

# Pengelompokan Kabupaten/Kota Berdasarkan Karakteristik Sosial Ekonomi

### Studi Kasus Provinsi Jawa Barat dengan *Hierarchical Clustering*

**Mini Project Pemrograman Statistik**  
**Yulia Atma Putri · M0501261027**

<img src="assets/cover-clustering.png" alt="Ilustrasi analisis clustering wilayah, dendrogram, scatterplot, dan heatmap" width="100%">

</div>

---

## Ringkasan Proyek

Penelitian mini ini bertujuan mengelompokkan kabupaten/kota di Provinsi Jawa Barat berdasarkan kemiripan karakteristik sosial ekonomi. Pengelompokan wilayah dapat membantu memperlihatkan bahwa kabupaten/kota tidak selalu memiliki kondisi dan tantangan pembangunan yang sama. Wilayah dengan karakteristik yang relatif mirip dapat ditempatkan dalam kelompok yang sama sehingga pola perbedaan antarkelompok lebih mudah dipelajari.

Analisis menggunakan pendekatan **Hierarchical Clustering** dengan jarak Euclidean dan empat metode *linkage*: **Single, Complete, Average**, dan **Ward (Ward.D2)**. Sebelum menghitung jarak, peubah numerik distandardisasi menggunakan Z-score agar perbedaan skala pengukuran—terutama pada jumlah penduduk—tidak mendominasi perhitungan jarak.

Evaluasi dilakukan dengan membandingkan nilai rata-rata *silhouette* serta mempertimbangkan bentuk dan keseimbangan kelompok. Untuk interpretasi karakteristik wilayah, hasil Ward dengan tiga cluster diringkas kembali menggunakan nilai rata-rata peubah pada skala aslinya.

> **Cakupan analisis:** 27 kabupaten/kota di Provinsi Jawa Barat yang masuk dalam data analisis setelah penanganan nilai hilang. Data awal yang ditampilkan pada tahap pemeriksaan berisi 514 kabupaten/kota.

## Tujuan

1. Mengelompokkan kabupaten/kota di Provinsi Jawa Barat berdasarkan karakteristik sosial ekonomi.
2. Membandingkan hasil pengelompokan menggunakan empat metode *linkage* pada *Hierarchical Clustering*.
3. Mengevaluasi hasil pengelompokan menggunakan *silhouette*.
4. Menggambarkan karakteristik sosial ekonomi setiap cluster yang terbentuk.

## Alur Analisis

1. Menyiapkan dan memeriksa data.
2. Mengubah variabel numerik yang masih bertipe karakter menjadi numerik.
3. Menangani nilai hilang dengan mengeluarkan observasi yang memiliki nilai hilang pada peubah analisis.
4. Melakukan standardisasi Z-score.
5. Menghitung jarak Euclidean antar kabupaten/kota dalam masing-masing provinsi.
6. Membentuk dendrogram menggunakan metode Single, Complete, Average, dan Ward.
7. Membentuk tiga cluster dan mengevaluasi hasilnya menggunakan *silhouette*.
8. Menginterpretasikan profil cluster Ward pada skala asli.

## Daftar Isi

- [Data dan Variabel](#data)
- [Standardisasi Data](#standardisasi-data)
- [Menghitung Jarak Antar Kabupaten/Kota](#2-menghitung-jarak-antar-kabkota)
- [Empat Metode Linkage](#3-empat-metode-linkage-cara-mengukur-kedekatan-cluster)
- [Membaca Dendrogram dan Membentuk Cluster](#4-membaca-dendogram-dan-membentuk-cluster)
- [Evaluasi Cluster dengan Silhouette](#5-evaluasi-cluster-menggunakan-silhouette)
- [Profil Cluster Ward](#6-profil-cluster-ward-pada-skala-asli)
- [Kesimpulan](#kesimpulan)

---

# Data

Data yang digunakan merupakan hasil pengumpulan dan penggabungan sejumlah variabel dari berbagai publikasi statistik BPS yang merepresentasikan karakteristik sosial ekonomi wilayah.

| Peubah | Keterangan | Sumber data |
| --- | --- | --- |
| `stunt24` | Persentase stunting kab/kota, bersumber dari hasil survei ssgi 2024. | Publikasi ssgi 2024 |
| `po2026` | persentase penduduk minskin per kab/kota hasil susenas maret 2026 | bps.go.id |
| `tpt` | Tingkat pengangguran terbuka, sakernas agustus 2025, | bps.go.id |
| jumlah penduduk | jumlah penduduk 2026 | bps.go.id |
| Rata rata lama sekolah | Rata rata lama sekolah | bps.go.id |
| PDRB | Produk Domestik Bruto Kab/Kota | bps.go.id |

```
library(cluster)

#Data
library(readxl)
data_sosek<- read_excel("data/data_sosek.xlsx", 
                                 sheet = "Data untuk Pemro (2)")


# Melihat beberapa baris pertama
head(data_sosek)
```

```
# A tibble: 6 × 9
  kdprov kdkab nmkab         stunt24 po2026 tpt   `jumlah penduduk`
  <chr>  <dbl> <chr>           <dbl>  <dbl> <chr> <chr>            
1 11      1101 Simeulue         25.5  15.1  5.31  101604           
2 11      1102 Aceh Singkil     34.2  16.8  6.55  140432           
3 11      1103 Aceh Selatan     34.2   9.63 4.39  246901           
4 11      1104 Aceh Tenggara    30.9   9.71 4.72  241328           
5 11      1105 Aceh Timur       36.6  11.7  7.74  454431           
6 11      1106 Aceh Tengah      31.4  12.5  4.03  232425           
# ℹ 2 more variables: `Rata rata lama sekolah` <chr>, PDRB <chr>
```

```
# Memeriksa struktur data
str(data_sosek)
```

```
tibble [514 × 9] (S3: tbl_df/tbl/data.frame)
 $ kdprov                : chr [1:514] "11" "11" "11" "11" ...
 $ kdkab                 : num [1:514] 1101 1102 1103 1104 1105 ...
 $ nmkab                 : chr [1:514] "Simeulue" "Aceh Singkil" "Aceh Selatan" "Aceh Tenggara" ...
 $ stunt24               : num [1:514] 25.5 34.2 34.2 30.9 36.6 ...
 $ po2026                : num [1:514] 15.12 16.8 9.63 9.71 11.66 ...
 $ tpt                   : chr [1:514] "5.31" "6.55" "4.39" "4.72" ...
 $ jumlah penduduk       : chr [1:514] "101604" "140432" "246901" "241328" ...
 $ Rata rata lama sekolah: chr [1:514] "10.42" "9.09" "9.39" "10.54" ...
 $ PDRB                  : chr [1:514] "4.66" "4.37" "4.5" "4.73" ...
```

```
# Mengubah menjadi Numeric
data_sosek$tpt <- as.numeric(data_sosek$tpt)
data_sosek$`jumlah penduduk` <- as.numeric(data_sosek$`jumlah penduduk`)
data_sosek$`Rata rata lama sekolah` <- as.numeric(data_sosek$`Rata rata lama sekolah`)
data_sosek$PDRB <- as.numeric(data_sosek$PDRB)

# Statistik deskriptif
summary(data_sosek)
```

```
       kdprov        kdkab            nmkab        stunt24       
 Length   :514   Min.   :1101   Length   :514   Min.   : 0.7714  
 N.unique : 38   1st Qu.:1804   N.unique :514   1st Qu.:16.3955  
 N.blank  :  0   Median :3572   N.blank  :  0   Median :22.0265  
 Min.nchar:  2   Mean   :4583   Min.nchar:  4   Mean   :22.3833  
 Max.nchar:  2   3rd Qu.:7194   Max.nchar: 26   3rd Qu.:27.8091  
                 Max.   :9708                   Max.   :62.0729  
                                                NAs    :4        
     po2026            tpt         jumlah penduduk   Rata rata lama sekolah
 Min.   : 1.730   Min.   : 0.140   Min.   :  25524   Min.   : 5.200        
 1st Qu.: 5.685   1st Qu.: 2.840   1st Qu.: 166949   1st Qu.: 8.160        
 Median : 8.400   Median : 3.850   Median : 309493   Median : 8.940        
 Mean   :10.110   Mean   : 4.183   Mean   : 560384   Mean   : 9.146        
 3rd Qu.:12.143   3rd Qu.: 5.287   3rd Qu.: 685717   3rd Qu.: 9.943        
 Max.   :43.740   Max.   :11.370   Max.   :5760944   Max.   :13.450        
                                                     NAs    :26            
      PDRB        
 Min.   :-15.690  
 1st Qu.:  4.500  
 Median :  5.190  
 Mean   :  5.199  
 3rd Qu.:  5.820  
 Max.   : 38.310
```

```
# Jumlah baris dan kolom
dim(data_sosek)
```

```
[1] 514   9
```

```
# Memeriksa missing value
colSums(is.na(data_sosek))
```

```
                kdprov                  kdkab                  nmkab 
                     0                      0                      0 
               stunt24                 po2026                    tpt 
                     4                      0                      0 
       jumlah penduduk Rata rata lama sekolah                   PDRB 
                     0                     26                      0
```

### Standardisasi data

`jumlah penduduk`memiliki rentang nilai yang relatif besar dibandingkan peubah lain. Jika jarak dihitung langsung dari data asli, peubah dengan skala besar dapat mendominasi perhitungan jarak.

Setelah standardisasi dengan Z-score, setiap peubah memiliki rata-rata mendekati 0 dan simpangan baku 1. Nilai positif menunjukkan observasi berada di atas rata-rata peubah tersebut, sedangkan nilai negatif menunjukkan nilai di bawah rata-rata.

```
data_sosek <- as.data.frame(data_sosek)

#buat var id kab
data_sosek$kabupaten <- paste(
  data_sosek$kdkab,
  data_sosek$nmkab,
  sep = " - "
)
#membuat row names
rownames(data_sosek) <- data_sosek$kabupaten
#data_sosek$kabupaten <- NULL
data_sosek <- subset(data_sosek, select = -c(kabupaten, kdprov, kdkab, nmkab))
data_sosek <- na.omit(data_sosek)

#standarisasi
data_scaled <- scale(data_sosek)

# Melihat hasil standardisasi
head(round(data_scaled, 3))
```

```
                     stunt24 po2026    tpt jumlah penduduk
1101 - Simeulue        0.431  1.089  0.584          -0.718
1102 - Aceh Singkil    1.459  1.401  1.252          -0.660
1103 - Aceh Selatan    1.460  0.070  0.089          -0.500
1104 - Aceh Tenggara   1.065  0.085  0.267          -0.509
1105 - Aceh Timur      1.743  0.447  1.893          -0.190
1106 - Aceh Tengah     1.127  0.603 -0.105          -0.522
                     Rata rata lama sekolah   PDRB
1101 - Simeulue                       0.930 -0.266
1102 - Aceh Singkil                  -0.041 -0.383
1103 - Aceh Selatan                   0.178 -0.331
1104 - Aceh Tenggara                  1.018 -0.238
1105 - Aceh Timur                    -0.005 -0.102
1106 - Aceh Tengah                    1.112 -0.130
```

```
# Memeriksa rata-rata setiap peubah
round(colMeans(data_scaled), 10)
```

```
               stunt24                 po2026                    tpt 
                     0                      0                      0 
       jumlah penduduk Rata rata lama sekolah                   PDRB 
                     0                      0                      0
```

```
# Memeriksa simpangan baku setiap peubah
apply(data_scaled, 2, sd)
```

```
               stunt24                 po2026                    tpt 
                     1                      1                      1 
       jumlah penduduk Rata rata lama sekolah                   PDRB 
                     1                      1                      1
```

### Membandingkan skala sebelum dan sesudah standardisasi

```
ringkasan_skala <- data.frame(
  Peubah = names(data_sosek),
  Rerata_asli = colMeans(data_sosek),
  SD_asli = apply(data_sosek, 2, sd),
  Rerata_zscore = colMeans(data_scaled),
  SD_zscore = apply(data_scaled, 2, sd)
)
ringkasan_skala
```

```
                                       Peubah  Rerata_asli      SD_asli
stunt24                               stunt24 2.185012e+01 8.478932e+00
po2026                                 po2026 9.250205e+00 5.390538e+00
tpt                                       tpt 4.224877e+00 1.857195e+00
jumlah penduduk               jumlah penduduk 5.816019e+05 6.689055e+05
Rata rata lama sekolah Rata rata lama sekolah 9.146291e+00 1.369643e+00
PDRB                                     PDRB 5.324160e+00 2.493327e+00
                       Rerata_zscore SD_zscore
stunt24                -9.159731e-17         1
po2026                 -1.487099e-16         1
tpt                     1.495452e-16         1
jumlah penduduk         9.266552e-17         1
Rata rata lama sekolah  5.264175e-16         1
PDRB                   -7.532895e-17         1
```

Rata-rata hasil standardisasi mendekati nol dan simpangan bakunya satu. Urutan nilai dalam satu peubah tetap sama, tetapi urutan kedekatan antarnegara bagian dapat berubah karena jarak menggabungkan informasi dari seluruh peubah.

# 2. Menghitung jarak antar kab/kota

Setelah data distandardisasi, langkah berikutnya adalah menghitung jarak antarobservasi. Jarak dihitung dengan menggunakan **jarak Euclidean**, yaitu jarak garis lurus antara dua titik dalam ruang empat peubah.

Semakin kecil jarak, semakin mirip kedua observasi berdasarkan empat peubah yang digunakan. Sebaliknya, jarak yang besar menunjukkan keduanya relatif berbeda.

Karena karakteristik tiap wilayah juga bergantung pada tiap provinsi masing masing, maka pembentukan jarak dilakukan pada tiap provinsi.

### Menghitung jarak Euclidean

```
#tambah 1 variabel untuk grouping 
data_scaled <- as.data.frame(data_scaled)  
data_scaled$kode_prov <- substr(   rownames(data_scaled), 1, 2 )  

#grouping dilakukan pada tiap provinsi 

library(dplyr)  
# Memisahkan data berdasarkan kode provinsi 
data_per_prov <- split(data_scaled, data_scaled$kode_prov)  

# Menghitung jarak Euclidean setiap provinsi 
jarak_per_prov <- lapply(data_per_prov, function(df) {      
  df_num <- df %>% select(where(is.numeric))      
  dist(df_num, method = "euclidean") })  

#lihat jarak prov 32 
mat_jarak_32 <- as.matrix(jarak_per_prov[["32"]])  

round(mat_jarak_32, 3)
```

```
                        3201 - Bogor 3202 - Sukabumi 3203 - Cianjur
3201 - Bogor                   0.000           4.590          4.885
3202 - Sukabumi                4.590           0.000          1.817
3203 - Cianjur                 4.885           1.817          0.000
3204 - Bandung                 3.433           2.079          3.086
3205 - Garut                   4.630           1.088          0.902
3206 - Tasikmalaya             6.225           2.511          2.106
3207 - Ciamis                  7.028           3.055          2.551
3208 - Kuningan                6.999           2.616          2.903
3209 - Cirebon                 5.130           1.495          0.641
3210 - Majalengka              7.072           3.129          2.695
3211 - Sumedang                6.932           2.807          2.609
3212 - Indramayu               6.022           2.381          1.667
3213 - Subang                  6.186           2.112          1.599
3214 - Purwakarta              7.044           2.856          2.663
3215 - Karawang                4.816           0.942          1.730
3216 - Bekasi                  3.847           2.420          2.848
3217 - Bandung Barat           6.292           2.090          3.042
3218 - Pangandaran             8.616           4.685          4.196
3271 - Kota Bogor              7.231           3.519          3.788
3272 - Kota Sukabumi           8.170           4.304          4.241
3273 - Kota Bandung            5.396           2.967          3.588
3274 - Kota Cirebon            8.237           4.427          4.124
3275 - Kota Bekasi             5.225           3.470          3.480
3276 - Kota Depok              5.947           3.679          3.643
3277 - Kota Cimahi             8.088           4.511          4.790
3278 - Kota Tasikmalaya        7.634           3.593          3.485
3279 - Kota Banjar             8.465           4.232          4.060
                        3204 - Bandung 3205 - Garut 3206 - Tasikmalaya
3201 - Bogor                     3.433        4.630              6.225
3202 - Sukabumi                  2.079        1.088              2.511
3203 - Cianjur                   3.086        0.902              2.106
3204 - Bandung                   0.000        2.380              3.603
3205 - Garut                     2.380        0.000              2.102
3206 - Tasikmalaya               3.603        2.102              0.000
3207 - Ciamis                    4.322        2.659              1.197
3208 - Kuningan                  4.126        2.621              2.462
3209 - Cirebon                   2.924        0.602              1.867
3210 - Majalengka                4.323        2.678              1.201
3211 - Sumedang                  4.058        2.525              1.858
3212 - Indramayu                 3.974        2.019              1.993
3213 - Subang                    3.736        1.699              1.826
3214 - Purwakarta                4.377        2.655              2.518
3215 - Karawang                  2.245        1.094              2.611
3216 - Bekasi                    1.955        2.449              3.978
3217 - Bandung Barat             3.104        2.402              2.294
3218 - Pangandaran               5.831        4.320              2.518
3271 - Kota Bogor                4.221        3.492              3.422
3272 - Kota Sukabumi             5.307        4.149              3.840
3273 - Kota Bandung              2.406        3.049              3.610
3274 - Kota Cirebon              5.349        4.118              3.403
3275 - Kota Bekasi               2.952        3.230              3.944
3276 - Kota Depok                3.432        3.446              3.725
3277 - Kota Cimahi               5.119        4.518              4.417
3278 - Kota Tasikmalaya          4.637        3.345              2.670
3279 - Kota Banjar               5.496        4.047              2.945
                        3207 - Ciamis 3208 - Kuningan 3209 - Cirebon
3201 - Bogor                    7.028           6.999          5.130
3202 - Sukabumi                 3.055           2.616          1.495
3203 - Cianjur                  2.551           2.903          0.641
3204 - Bandung                  4.322           4.126          2.924
3205 - Garut                    2.659           2.621          0.602
3206 - Tasikmalaya              1.197           2.462          1.867
3207 - Ciamis                   0.000           2.194          2.253
3208 - Kuningan                 2.194           0.000          2.347
3209 - Cirebon                  2.253           2.347          0.000
3210 - Majalengka               0.885           2.296          2.334
3211 - Sumedang                 1.247           1.272          2.147
3212 - Indramayu                2.275           2.291          1.640
3213 - Subang                   1.667           1.488          1.208
3214 - Purwakarta               1.892           1.122          2.231
3215 - Karawang                 2.928           2.256          1.321
3216 - Bekasi                   4.301           3.923          2.764
3217 - Bandung Barat            2.574           1.546          2.456
3218 - Pangandaran              1.753           3.384          3.924
3271 - Kota Bogor               2.898           2.147          3.306
3272 - Kota Sukabumi            3.042           2.343          3.808
3273 - Kota Bandung             3.735           3.467          3.239
3274 - Kota Cirebon             2.529           2.547          3.733
3275 - Kota Bekasi              3.979           4.032          3.321
3276 - Kota Depok               3.558           3.854          3.435
3277 - Kota Cimahi              3.768           2.979          4.322
3278 - Kota Tasikmalaya         1.973           1.588          3.000
3279 - Kota Banjar              1.879           2.302          3.642
                        3210 - Majalengka 3211 - Sumedang 3212 - Indramayu
3201 - Bogor                        7.072           6.932            6.022
3202 - Sukabumi                     3.129           2.807            2.381
3203 - Cianjur                      2.695           2.609            1.667
3204 - Bandung                      4.323           4.058            3.974
3205 - Garut                        2.678           2.525            2.019
3206 - Tasikmalaya                  1.201           1.858            1.993
3207 - Ciamis                       0.885           1.247            2.275
3208 - Kuningan                     2.296           1.272            2.291
3209 - Cirebon                      2.334           2.147            1.640
3210 - Majalengka                   0.000           1.634            2.629
3211 - Sumedang                     1.634           0.000            2.220
3212 - Indramayu                    2.629           2.220            0.000
3213 - Subang                       2.002           1.261            1.265
3214 - Purwakarta                   2.314           0.959            2.129
3215 - Karawang                     3.092           2.374            2.275
3216 - Bekasi                       4.562           3.746            3.708
3217 - Bandung Barat                2.452           2.003            2.852
3218 - Pangandaran                  1.749           2.594            3.776
3271 - Kota Bogor                   3.239           1.806            3.615
3272 - Kota Sukabumi                3.444           2.010            3.788
3273 - Kota Bandung                 3.937           3.082            4.110
3274 - Kota Cirebon                 2.923           1.778            3.710
3275 - Kota Bekasi                  4.300           3.411            4.180
3276 - Kota Depok                   3.945           3.052            4.183
3277 - Kota Cimahi                  4.115           2.726            4.563
3278 - Kota Tasikmalaya             2.204           0.981            3.069
3279 - Kota Banjar                  2.223           1.658            3.530
                        3213 - Subang 3214 - Purwakarta 3215 - Karawang
3201 - Bogor                    6.186             7.044           4.816
3202 - Sukabumi                 2.112             2.856           0.942
3203 - Cianjur                  1.599             2.663           1.730
3204 - Bandung                  3.736             4.377           2.245
3205 - Garut                    1.699             2.655           1.094
3206 - Tasikmalaya              1.826             2.518           2.611
3207 - Ciamis                   1.667             1.892           2.928
3208 - Kuningan                 1.488             1.122           2.256
3209 - Cirebon                  1.208             2.231           1.321
3210 - Majalengka               2.002             2.314           3.092
3211 - Sumedang                 1.261             0.959           2.374
3212 - Indramayu                1.265             2.129           2.275
3213 - Subang                   0.000             1.119           1.743
3214 - Purwakarta               1.119             0.000           2.338
3215 - Karawang                 1.743             2.338           0.000
3216 - Bekasi                   3.329             3.774           1.909
3217 - Bandung Barat            2.255             2.379           2.054
3218 - Pangandaran              3.301             3.205           4.620
3271 - Kota Bogor               2.644             1.936           2.834
3272 - Kota Sukabumi            2.867             1.866           3.615
3273 - Kota Bandung             3.406             3.465           2.448
3274 - Kota Cirebon             2.837             2.027           3.810
3275 - Kota Bekasi              3.555             3.692           2.808
3276 - Kota Depok               3.450             3.423           3.050
3277 - Kota Cimahi              3.601             2.731           3.808
3278 - Kota Tasikmalaya         2.133             1.424           3.058
3279 - Kota Banjar              2.676             1.944           3.894
                        3216 - Bekasi 3217 - Bandung Barat 3218 - Pangandaran
3201 - Bogor                    3.847                6.292              8.616
3202 - Sukabumi                 2.420                2.090              4.685
3203 - Cianjur                  2.848                3.042              4.196
3204 - Bandung                  1.955                3.104              5.831
3205 - Garut                    2.449                2.402              4.320
3206 - Tasikmalaya              3.978                2.294              2.518
3207 - Ciamis                   4.301                2.574              1.753
3208 - Kuningan                 3.923                1.546              3.384
3209 - Cirebon                  2.764                2.456              3.924
3210 - Majalengka               4.562                2.452              1.749
3211 - Sumedang                 3.746                2.003              2.594
3212 - Indramayu                3.708                2.852              3.776
3213 - Subang                   3.329                2.255              3.301
3214 - Purwakarta               3.774                2.379              3.205
3215 - Karawang                 1.909                2.054              4.620
3216 - Bekasi                   0.000                3.572              5.968
3217 - Bandung Barat            3.572                0.000              3.756
3218 - Pangandaran              5.968                3.756              0.000
3271 - Kota Bogor               3.536                2.558              3.931
3272 - Kota Sukabumi            4.480                3.314              3.766
3273 - Kota Bandung             2.058                2.840              5.062
3274 - Kota Cirebon             4.695                3.382              3.012
3275 - Kota Bekasi              1.850                3.793              5.365
3276 - Kota Depok               2.544                3.701              4.779
3277 - Kota Cimahi              4.303                3.471              4.528
3278 - Kota Tasikmalaya         4.246                2.371              2.765
3279 - Kota Banjar              5.192                3.120              1.973
                        3271 - Kota Bogor 3272 - Kota Sukabumi
3201 - Bogor                        7.231                8.170
3202 - Sukabumi                     3.519                4.304
3203 - Cianjur                      3.788                4.241
3204 - Bandung                      4.221                5.307
3205 - Garut                        3.492                4.149
3206 - Tasikmalaya                  3.422                3.840
3207 - Ciamis                       2.898                3.042
3208 - Kuningan                     2.147                2.343
3209 - Cirebon                      3.306                3.808
3210 - Majalengka                   3.239                3.444
3211 - Sumedang                     1.806                2.010
3212 - Indramayu                    3.615                3.788
3213 - Subang                       2.644                2.867
3214 - Purwakarta                   1.936                1.866
3215 - Karawang                     2.834                3.615
3216 - Bekasi                       3.536                4.480
3217 - Bandung Barat                2.558                3.314
3218 - Pangandaran                  3.931                3.766
3271 - Kota Bogor                   0.000                1.242
3272 - Kota Sukabumi                1.242                0.000
3273 - Kota Bandung                 2.366                3.555
3274 - Kota Cirebon                 1.629                1.009
3275 - Kota Bekasi                  2.819                3.749
3276 - Kota Depok                   2.398                3.275
3277 - Kota Cimahi                  1.059                1.259
3278 - Kota Tasikmalaya             1.414                1.351
3279 - Kota Banjar                  2.379                1.972
                        3273 - Kota Bandung 3274 - Kota Cirebon
3201 - Bogor                          5.396               8.237
3202 - Sukabumi                       2.967               4.427
3203 - Cianjur                        3.588               4.124
3204 - Bandung                        2.406               5.349
3205 - Garut                          3.049               4.118
3206 - Tasikmalaya                    3.610               3.403
3207 - Ciamis                         3.735               2.529
3208 - Kuningan                       3.467               2.547
3209 - Cirebon                        3.239               3.733
3210 - Majalengka                     3.937               2.923
3211 - Sumedang                       3.082               1.778
3212 - Indramayu                      4.110               3.710
3213 - Subang                         3.406               2.837
3214 - Purwakarta                     3.465               2.027
3215 - Karawang                       2.448               3.810
3216 - Bekasi                         2.058               4.695
3217 - Bandung Barat                  2.840               3.382
3218 - Pangandaran                    5.062               3.012
3271 - Kota Bogor                     2.366               1.629
3272 - Kota Sukabumi                  3.555               1.009
3273 - Kota Bandung                   0.000               3.635
3274 - Kota Cirebon                   3.635               0.000
3275 - Kota Bekasi                    1.376               3.752
3276 - Kota Depok                     1.498               3.164
3277 - Kota Cimahi                    3.040               1.863
3278 - Kota Tasikmalaya               3.247               1.074
3279 - Kota Banjar                    4.206               1.525
                        3275 - Kota Bekasi 3276 - Kota Depok 3277 - Kota Cimahi
3201 - Bogor                         5.225             5.947              8.088
3202 - Sukabumi                      3.470             3.679              4.511
3203 - Cianjur                       3.480             3.643              4.790
3204 - Bandung                       2.952             3.432              5.119
3205 - Garut                         3.230             3.446              4.518
3206 - Tasikmalaya                   3.944             3.725              4.417
3207 - Ciamis                        3.979             3.558              3.768
3208 - Kuningan                      4.032             3.854              2.979
3209 - Cirebon                       3.321             3.435              4.322
3210 - Majalengka                    4.300             3.945              4.115
3211 - Sumedang                      3.411             3.052              2.726
3212 - Indramayu                     4.180             4.183              4.563
3213 - Subang                        3.555             3.450              3.601
3214 - Purwakarta                    3.692             3.423              2.731
3215 - Karawang                      2.808             3.050              3.808
3216 - Bekasi                        1.850             2.544              4.303
3217 - Bandung Barat                 3.793             3.701              3.471
3218 - Pangandaran                   5.365             4.779              4.528
3271 - Kota Bogor                    2.819             2.398              1.059
3272 - Kota Sukabumi                 3.749             3.275              1.259
3273 - Kota Bandung                  1.376             1.498              3.040
3274 - Kota Cirebon                  3.752             3.164              1.863
3275 - Kota Bekasi                   0.000             0.906              3.410
3276 - Kota Depok                    0.906             0.000              2.927
3277 - Kota Cimahi                   3.410             2.927              0.000
3278 - Kota Tasikmalaya              3.625             3.177              2.095
3279 - Kota Banjar                   4.564             3.952              2.787
                        3278 - Kota Tasikmalaya 3279 - Kota Banjar
3201 - Bogor                              7.634              8.465
3202 - Sukabumi                           3.593              4.232
3203 - Cianjur                            3.485              4.060
3204 - Bandung                            4.637              5.496
3205 - Garut                              3.345              4.047
3206 - Tasikmalaya                        2.670              2.945
3207 - Ciamis                             1.973              1.879
3208 - Kuningan                           1.588              2.302
3209 - Cirebon                            3.000              3.642
3210 - Majalengka                         2.204              2.223
3211 - Sumedang                           0.981              1.658
3212 - Indramayu                          3.069              3.530
3213 - Subang                             2.133              2.676
3214 - Purwakarta                         1.424              1.944
3215 - Karawang                           3.058              3.894
3216 - Bekasi                             4.246              5.192
3217 - Bandung Barat                      2.371              3.120
3218 - Pangandaran                        2.765              1.973
3271 - Kota Bogor                         1.414              2.379
3272 - Kota Sukabumi                      1.351              1.972
3273 - Kota Bandung                       3.247              4.206
3274 - Kota Cirebon                       1.074              1.525
3275 - Kota Bekasi                        3.625              4.564
3276 - Kota Depok                         3.177              3.952
3277 - Kota Cimahi                        2.095              2.787
3278 - Kota Tasikmalaya                   0.000              1.407
3279 - Kota Banjar                        1.407              0.000
```

Simplifikasi tambilan, yang akan di lihat lebih lanjut adalah hasil pembentukan jarak dan kluster pada provinsi jawa barat.

```
mat_jarak_32 <- data.frame(mat_jarak_32)

#pasangan negara yang relatif dekat
which(mat_jarak_32 == min(mat_jarak_32[mat_jarak_32 != 0], na.rm = TRUE), arr.ind = TRUE)
```

```
               row col
3209 - Cirebon   9   5
3205 - Garut     5   9
```

```
#pasangan negara yang relatif jauh
which(mat_jarak_32 == max(mat_jarak_32[mat_jarak_32 != 0], na.rm = TRUE), arr.ind = TRUE)
```

```
                   row col
3218 - Pangandaran  18   1
3201 - Bogor         1  18
```

Matriks jarak merupakan **masukan utama dalam proses pembentukan dendrogram** pada *Hierarchical Clustering*. Matriks ini memberikan informasi mengenai seberapa dekat atau jauh setiap pasangan observasi. Selanjutnya, algoritma menggunakan informasi tersebut untuk menentukan observasi atau cluster mana yang akan digabungkan terlebih dahulu.

# 3. Empat metode linkage (cara mengukur kedekatan cluster)

Jarak *Euclidean* mengukur kedekatan antarnegara bagian. Namun, setelah beberapa negara bagian bergabung, kita membutuhkan aturan untuk mengukur jarak antara dua cluster. Aturan tersebut disebut **linkage**.

### Ringkasan perbedaan metode

| Metode | Kriteria penggabungan | Hal yang perlu diamati |
| --- | --- | --- |
| Single | Jarak minimum pasangan lintas cluster | Dapat mengalami *chaining* |
| Complete | Jarak maksimum pasangan lintas cluster | Cenderung membentuk cluster kompak |
| Average | Rata-rata jarak seluruh pasangan lintas cluster | Mempertimbangkan seluruh pasangan |
| Ward | Kenaikan WSS terkecil | Mengutamakan kekompakan cluster |

### Membangun Hierarchical Clustering

```
# Menghitung hierarchical clustering per provinsi
hc_per_prov <- lapply(jarak_per_prov, function(d) {
  list(
    Single   = hclust(d, method = "single"),
    Complete = hclust(d, method = "complete"),
    Average  = hclust(d, method = "average"),
    Ward     = hclust(d, method = "ward.D2")
  )
})
```

### Membuat dendrogram masing-masing metode contoh

```
for (m in names(hc_per_prov[["32"]])) {
  plot(
    hc_per_prov[["32"]][[m]],
    hang = -1,
    cex = 0.65,
    main = paste("Dendrogram", m, "- Provinsi 32"),
    xlab = "Kabupaten/Kota",
    sub = ""
  )
}
```

![Dendrogram metode Single](assets/figure_01.png)

![Dendrogram metode Complete](assets/figure_02.png)

![Dendrogram metode Average](assets/figure_03.png)

![Dendrogram metode Ward](assets/figure_04.png)

### Keterangan

- **Daun di bagian bawah** mewakili negara bagian.
- **Cabang** menunjukkan observasi atau cluster yang digabungkan.
- **Titik temu cabang** menunjukkan proses penggabungan.
- **Height** menunjukkan tingkat ketidakmiripan pada saat dua cluster digabungkan.

# 4. Membaca dendogram dan membentuk cluster

Dendrogram menunjukkan struktur penggabungan secara bertingkat. Untuk memperoleh kelompok akhir, kita perlu menentukan jumlah cluster, yaitu (k).

dicoba beberapa nilai k, hasil percobaan menunjukkan dengan k=3 tidak ada cluster yang hanya berisi 1 unit pada metode wald.

### Memotong tigacluster

```
k <-3L

anggota_32 <- lapply(hc_per_prov[["32"]], cutree, k = k)

# Menghitung ukuran cluster setiap metode
ukuran <- sapply(
  anggota_32,
  function(x) table(factor(x, levels = seq_len(k)))
)

ukuran
```

```
  Single Complete Average Ward
1      1        1       1    6
2     25       16      21   15
3      1       10       5    6
```

### Menyusun keanggotaan cluster

```
tab_anggota_32 <- data.frame(
  kabupaten = names(anggota_32$Ward),
  anggota_32
)

head(tab_anggota_32)
```

```
                            kabupaten Single Complete Average Ward
3201 - Bogor             3201 - Bogor      1        1       1    1
3202 - Sukabumi       3202 - Sukabumi      2        2       2    2
3203 - Cianjur         3203 - Cianjur      2        2       2    2
3204 - Bandung         3204 - Bandung      3        2       3    1
3205 - Garut             3205 - Garut      2        2       2    2
3206 - Tasikmalaya 3206 - Tasikmalaya      2        3       2    2
```

```
# Contoh: daftar kab dg ward metod
tab_anggota_32[
  order(tab_anggota_32$Ward),
  c("kabupaten", "Ward")
]
```

```
                                      kabupaten Ward
3201 - Bogor                       3201 - Bogor    1
3204 - Bandung                   3204 - Bandung    1
3216 - Bekasi                     3216 - Bekasi    1
3273 - Kota Bandung         3273 - Kota Bandung    1
3275 - Kota Bekasi           3275 - Kota Bekasi    1
3276 - Kota Depok             3276 - Kota Depok    1
3202 - Sukabumi                 3202 - Sukabumi    2
3203 - Cianjur                   3203 - Cianjur    2
3205 - Garut                       3205 - Garut    2
3206 - Tasikmalaya           3206 - Tasikmalaya    2
3207 - Ciamis                     3207 - Ciamis    2
3208 - Kuningan                 3208 - Kuningan    2
3209 - Cirebon                   3209 - Cirebon    2
3210 - Majalengka             3210 - Majalengka    2
3211 - Sumedang                 3211 - Sumedang    2
3212 - Indramayu               3212 - Indramayu    2
3213 - Subang                     3213 - Subang    2
3214 - Purwakarta             3214 - Purwakarta    2
3215 - Karawang                 3215 - Karawang    2
3217 - Bandung Barat       3217 - Bandung Barat    2
3218 - Pangandaran           3218 - Pangandaran    2
3271 - Kota Bogor             3271 - Kota Bogor    3
3272 - Kota Sukabumi       3272 - Kota Sukabumi    3
3274 - Kota Cirebon         3274 - Kota Cirebon    3
3277 - Kota Cimahi           3277 - Kota Cimahi    3
3278 - Kota Tasikmalaya 3278 - Kota Tasikmalaya    3
3279 - Kota Banjar           3279 - Kota Banjar    3
```

### Menampilkan potongan dendrogram Ward

```
plot(
  hc_per_prov[["32"]][["Ward"]],
  hang = -1,
  cex = 0.65,
  main = "Ward.D2: 3 cluster",
  xlab = "",
  sub = ""
)

rect.hclust(
  hc_per_prov[["32"]][["Ward"]],
  k = k,
  border = c(2, 3, 4, 5)
)
```

![Dendrogram Ward dengan tiga cluster](assets/figure_05.png)

perbedaan hasil pengelompokan dengan keempat metode adalah sebagai berikut:

```
tab_anggota_32
```

```
                                      kabupaten Single Complete Average Ward
3201 - Bogor                       3201 - Bogor      1        1       1    1
3202 - Sukabumi                 3202 - Sukabumi      2        2       2    2
3203 - Cianjur                   3203 - Cianjur      2        2       2    2
3204 - Bandung                   3204 - Bandung      3        2       3    1
3205 - Garut                       3205 - Garut      2        2       2    2
3206 - Tasikmalaya           3206 - Tasikmalaya      2        3       2    2
3207 - Ciamis                     3207 - Ciamis      2        3       2    2
3208 - Kuningan                 3208 - Kuningan      2        2       2    2
3209 - Cirebon                   3209 - Cirebon      2        2       2    2
3210 - Majalengka             3210 - Majalengka      2        3       2    2
3211 - Sumedang                 3211 - Sumedang      2        2       2    2
3212 - Indramayu               3212 - Indramayu      2        2       2    2
3213 - Subang                     3213 - Subang      2        2       2    2
3214 - Purwakarta             3214 - Purwakarta      2        2       2    2
3215 - Karawang                 3215 - Karawang      2        2       2    2
3216 - Bekasi                     3216 - Bekasi      2        2       3    1
3217 - Bandung Barat       3217 - Bandung Barat      2        2       2    2
3218 - Pangandaran           3218 - Pangandaran      2        3       2    2
3271 - Kota Bogor             3271 - Kota Bogor      2        3       2    3
3272 - Kota Sukabumi       3272 - Kota Sukabumi      2        3       2    3
3273 - Kota Bandung         3273 - Kota Bandung      2        2       3    1
3274 - Kota Cirebon         3274 - Kota Cirebon      2        3       2    3
3275 - Kota Bekasi           3275 - Kota Bekasi      2        2       3    1
3276 - Kota Depok             3276 - Kota Depok      2        2       3    1
3277 - Kota Cimahi           3277 - Kota Cimahi      2        3       2    3
3278 - Kota Tasikmalaya 3278 - Kota Tasikmalaya      2        3       2    3
3279 - Kota Banjar           3279 - Kota Banjar      2        3       2    3
```

# 5. Evaluasi cluster menggunakan Silhouette

Ukuran cluster saja belum cukup untuk menilai kualitas hasil pengelompokan. Kita juga perlu memeriksa apakah setiap observasi memang lebih dekat dengan cluster tempatnya berada dibandingkan cluster lain. Interpretasi umum:

- Mendekati **1**: observasi relatif cocok dengan clusternya.
- Mendekati **0**: observasi berada di sekitar batas dua cluster.
- Bernilai **negatif**: secara rata-rata observasi lebih dekat ke cluster lain daripada cluster tempatnya berada.

Dalam implementasi R, observasi yang menjadi satu-satunya anggota cluster memperoleh nilai silhouette 0.

### Menghitung silhouette untuk empat metode

```
# Menghitung silhouette setiap metode linkage
sil_32 <- lapply(
  anggota_32,
  cluster::silhouette,
  dist = jarak_per_prov[["32"]]
)

# Menghitung rata-rata silhouette setiap metode
skor_32 <- vapply(
  sil_32,
  function(s) mean(s[, "sil_width"]),
  numeric(1)
)

comparison_32 <- data.frame(
  Linkage = names(skor_32),
  Silhouette = unname(skor_32)
)

# Mengurutkan dari silhouette tertinggi
comparison_32[order(-comparison_32$Silhouette), ]
```

```
   Linkage Silhouette
3  Average  0.2972322
4     Ward  0.2847636
2 Complete  0.1950075
1   Single  0.1784734
```

### Visualisasi silhouette plot

```
for (m in names(sil_32)) {
  plot(
    sil_32[[m]],
    main = paste("Silhouette", m, "· k =", k),
    do.n.k = FALSE,
    do.clus.stat = TRUE,
    col = 2:5
  )
}
```

![Silhouette metode Single](assets/figure_06.png)

![Silhouette metode Complete](assets/figure_07.png)

![Silhouette metode Average](assets/figure_08.png)

![Silhouette metode Ward](assets/figure_09.png)

### Membandingkan rata-rata silhouette

```
barplot(
  skor_32,
  main = "Rata-rata Silhouette: k = 3",
  ylab = "Average silhouette width",
  col = "steelblue"
)
```

![Perbandingan rata-rata silhouette](assets/figure_10.png)

**Apakah skor silhouette tertinggi otomatis menjadi metode terbaik?** Tidak selalu. Pemilihan metode perlu mempertimbangkan beberapa aspek secara bersamaan, seperti:

- nilai rata-rata silhouette;
- banyaknya observasi dengan silhouette negatif;
- keberadaan cluster yang hanya berisi satu observasi;
- ukuran dan keseimbangan cluster; serta
- tujuan substantif analisis.

Dengan pertimbangan tersebut, **Ward** dapat dipilih sebagai solusi yang lebih seimbang untuk contoh ini, meskipun skor silhouette tertinggi diperoleh Average.

# 6. Profil cluster *Ward* pada skala asli

Dendrogram dibangun menggunakan data yang sudah distandardisasi. Namun, untuk menjelaskan karakteristik setiap cluster, nilai rata-rata pada skala asli lebih mudah dipahami.

Kita menggunakan Ward dengan `k = 3`sebagai contoh interpretasi.

```
dat_asli_32 <- data_sosek[
  substr(rownames(data_sosek), 1, 2) == "32",
]

# Membentuk 3 cluster Ward
ward3_32 <- cutree(hc_per_prov[["32"]]$Ward, k = 3L)

# Menghitung profil cluster
profil_ward_32 <- aggregate(
  dat_asli_32,
  by = list(Cluster = ward3_32),
  FUN = mean
)

# Menambahkan jumlah anggota cluster
profil_ward_32$n <- as.integer(
  table(ward3_32)[as.character(profil_ward_32$Cluster)]
)

# Mengatur urutan kolom
profil_ward_32 <- profil_ward_32[
  ,
  c("Cluster", "n", names(dat_asli_32))
]

# Menampilkan hasil
round(profil_ward_32, 2)
```

```
  Cluster  n stunt24 po2026  tpt jumlah penduduk Rata rata lama sekolah PDRB
1       1  6   15.70   4.17 7.37       3383343.0                  10.79 5.73
2       2 15   16.36   8.51 5.92       1830203.0                   8.07 5.91
3       3  6   18.94   6.47 7.16        568464.2                  10.32 5.95
```

# Kesimpulan

Berdasarkan hasil analisis *Hierarchical Clustering*, sebanyak 27 kabupaten/kota di Provinsi Jawa Barat dikelompokkan menjadi **3 cluster**. Metode *linkage* yang dipilih adalah **Ward (Ward.D2)** karena dinilai memberikan hasil pengelompokan yang paling optimal dan seimbang dibandingkan metode lainnya. Pemilihan Ward juga mempertimbangkan hasil evaluasi *silhouette* dan karakteristik kelompok yang terbentuk.

Hasil pengelompokan kabupaten/kota adalah sebagai berikut:

**Cluster 1 (6 kabupaten/kota):**

- Kabupaten Bogor
- Kabupaten Bandung
- Kabupaten Bekasi
- Kota Bandung
- Kota Bekasi
- Kota Depok

**Cluster 2 (15 kabupaten/kota):**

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

**Cluster 3 (6 kabupaten/kota):**

- Kota Bogor
- Kota Sukabumi
- Kota Cirebon
- Kota Cimahi
- Kota Tasikmalaya
- Kota Banjar

### **Karakteristik masing-masing cluster**

Berdasarkan nilai rata-rata variabel pada skala asli, diperoleh gambaran berikut:

| Variabel | Cluster 1 | Cluster 2 | Cluster 3 |
| --- | --- | --- | --- |
| Jumlah anggota | 6 | 15 | 6 |
| Stunting (%) | 15,70 | 16,36 | 18,94 |
| Kemiskinan (%) | 4,17 | 8,51 | 6,47 |
| TPT (%) | 7,37 | 5,92 | 7,16 |
| Jumlah penduduk | 3.383.343 | 1.830.203 | 568.464 |
| Rata-rata lama sekolah | 10,79 | 8,07 | 10,32 |
| PDRB | 5,73 | 5,91 | 5,95 |

Dari profil tersebut, dapat dijelaskan bahwa:

- **Cluster 1** memiliki rata-rata jumlah penduduk paling besar, tingkat kemiskinan dan stunting paling rendah, serta rata-rata lama sekolah paling tinggi.
- **Cluster 2** merupakan kelompok dengan anggota terbanyak. Kelompok ini memiliki tingkat kemiskinan paling tinggi, tetapi tingkat pengangguran terbuka paling rendah.
- **Cluster 3** memiliki rata-rata jumlah penduduk paling kecil, tetapi tingkat stunting paling tinggi dibandingkan dua cluster lainnya.

Dengan demikian, hasil pengelompokan memperlihatkan adanya perbedaan karakteristik sosial ekonomi antarwilayah di Jawa Barat. Cluster 1 cenderung memiliki kondisi yang relatif lebih baik pada beberapa indikator sosial, sedangkan Cluster 2 menghadapi tantangan kemiskinan dan Cluster 3 memiliki persoalan relatif lebih tinggi pada indikator stunting. Hasil ini dapat menjadi gambaran awal untuk mengidentifikasi karakteristik wilayah dan mendukung penyusunan kebijakan pembangunan yang lebih sesuai dengan kondisi masing-masing kelompok. Pengelompokan ini dapat menjadi dasar untuk memahami perbedaan kondisi sosial ekonomi serta mendukung perumusan kebijakan pembangunan wilayah yang lebih terarah.

---

## Catatan Reproduksibilitas

- Kode analisis menggunakan bahasa **R**.
- Paket yang digunakan dalam analisis antara lain `cluster` dan `dplyr` (serta paket untuk membaca Excel).
- Pada contoh pemanggilan data, lokasi file telah dibuat relatif menjadi `data/data_sosek.xlsx`. Agar kode dapat dijalankan, letakkan file Excel pada folder `data/` dengan nama tersebut, atau sesuaikan argumen `read_excel()` dengan lokasi file yang tersedia.
- Gambar dendrogram dan *silhouette plot* yang ditampilkan di README merupakan visualisasi yang diekstrak dari dokumen HTML hasil analisis.

## Identitas

| Keterangan | Informasi |
| --- | --- |
| Nama | Yulia Atma Putri |
| NIM | M0501261027 |
| Mata kuliah | Pemrograman Statistik |
| Topik | Hierarchical Clustering kabupaten/kota |
| Wilayah studi | Provinsi Jawa Barat |

