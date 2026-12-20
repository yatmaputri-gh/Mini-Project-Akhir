<a id="top"></a>
 
<div align="center">
 
<br>
 
<img src="assets/banner.svg" alt="Mini Project Pemrograman Statistik" width="100%">
 
# Pengelompokan Kabupaten/Kota Berdasarkan Karakteristik Sosial Ekonomi
 
### Studi Kasus Provinsi Jawa Barat dengan *Hierarchical Clustering*

<br>
 
![R](https://img.shields.io/badge/Bahasa-R-276DC3?style=flat-square&logo=r&logoColor=white)
![Metode](https://img.shields.io/badge/Metode-Hierarchical%20Clustering-6f42c1?style=flat-square)
![Jarak](https://img.shields.io/badge/Jarak-Euclidean-0a7ea4?style=flat-square)
![Linkage](https://img.shields.io/badge/Linkage-Single%20%7C%20Complete%20%7C%20Average%20%7C%20Ward.D2-0f766e?style=flat-square)
![Evaluasi](https://img.shields.io/badge/Evaluasi-Silhouette-d97706?style=flat-square)
 
<br>

**Disusun oleh**
 
**Yulia Atma Putri** &nbsp;·&nbsp; M0501261027<br>
**Rifdah Apriliani** &nbsp;·&nbsp; M0501261030<br>
**Nurul Hikmah Usmanah** &nbsp;·&nbsp; M050126108

<img src="assets/cover-clustering.png" alt="Ilustrasi analisis clustering wilayah, dendrogram, scatterplot, dan heatmap" width="100%">
<br>
 
[Ringkasan](#ringkasan) &nbsp;•&nbsp; [Tujuan](#tujuan) &nbsp;•&nbsp; [Alur](#alur) &nbsp;•&nbsp; [Data](#data) &nbsp;•&nbsp; [Jarak](#jarak) &nbsp;•&nbsp; [Linkage](#linkage) &nbsp;•&nbsp; [Cluster](#cluster) &nbsp;•&nbsp; [Silhouette](#silhouette) &nbsp;•&nbsp; [Profil](#profil) &nbsp;•&nbsp; [Kesimpulan](#kesimpulan)
 
<br>
<img src="assets/stats.svg" alt="27 kabupaten/kota, 6 indikator, 4 metode linkage, 3 cluster" width="100%">
 
</div>
 
<img src="assets/divider.svg" alt="" width="100%">
 
<a id="ringkasan"></a>

## Ringkasan Proyek

Penelitian mini ini bertujuan mengelompokkan kabupaten/kota di Provinsi Jawa Barat berdasarkan kemiripan karakteristik sosial ekonomi. Pengelompokan wilayah dapat membantu memperlihatkan bahwa kabupaten/kota tidak selalu memiliki kondisi dan tantangan pembangunan yang sama. Wilayah dengan karakteristik yang relatif mirip dapat ditempatkan dalam kelompok yang sama sehingga pola perbedaan antarkelompok lebih mudah dipelajari.

Analisis menggunakan pendekatan **Hierarchical Clustering** dengan jarak Euclidean dan empat metode *linkage*: **Single, Complete, Average**, dan **Ward (Ward.D2)**. Sebelum menghitung jarak, peubah numerik distandardisasi menggunakan Z-score agar perbedaan skala pengukuran—terutama pada jumlah penduduk—tidak mendominasi perhitungan jarak.

Evaluasi dilakukan dengan membandingkan nilai rata-rata *silhouette* serta mempertimbangkan bentuk dan keseimbangan kelompok. Untuk interpretasi karakteristik wilayah, hasil Ward dengan tiga cluster diringkas kembali menggunakan nilai rata-rata peubah pada skala aslinya.

> [!NOTE]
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

<img src="assets/flow.svg" alt="Alur analisis dalam delapan langkah" width="100%">

## Data

Data yang digunakan merupakan hasil pengumpulan dan penggabungan sejumlah variabel dari berbagai publikasi statistik BPS yang merepresentasikan karakteristik sosial ekonomi wilayah.

| Peubah | Keterangan | Sumber data |
| --- | --- | --- |
| `stunt24` | Persentase penduduk stunting kab/kota, bersumber dari hasil survei SSGI 2024. | Publikasi SSGI 2024 |
| `po2026` | Persentase penduduk miskin per kab/kota hasil Susenas maret 2026 | bps.go.id |
| `tpt` | Tingkat pengangguran terbuka, hasil Sakernas Agustus 2025, | bps.go.id |
| `jumlah penduduk` | Jumlah Penduduk tahun 2026 | bps.go.id |
| `Rata rata lama sekolah` | Rata rata lama sekolah | bps.go.id |
| `PDRB` | Produk Domestik Bruto Kab/Kota | bps.go.id |

### Standardisasi data

Peubah `jumlah penduduk` memiliki rentang nilai yang relatif besar dibandingkan peubah lain. Jika jarak dihitung langsung dari data asli, peubah dengan skala besar dapat mendominasi perhitungan jarak.

Setelah standardisasi dengan Z-score, setiap peubah memiliki rata-rata mendekati 0 dan simpangan baku 1. Nilai positif menunjukkan observasi berada di atas rata-rata peubah tersebut, sedangkan nilai negatif menunjukkan nilai di bawah rata-rata.

### Membandingkan skala sebelum dan sesudah standardisasi

Rata-rata hasil standardisasi mendekati nol dan simpangan bakunya satu. Urutan nilai dalam satu peubah tetap sama, tetapi urutan kedekatan antarnegara bagian dapat berubah karena jarak menggabungkan informasi dari seluruh peubah.

## 2. Menghitung jarak antar kab/kota

Setelah data distandardisasi, langkah berikutnya adalah menghitung jarak antarobservasi. Jarak dihitung dengan menggunakan **jarak Euclidean**, yaitu jarak garis lurus antara dua titik dalam ruang empat peubah.

Semakin kecil jarak, semakin mirip kedua observasi berdasarkan empat peubah yang digunakan. Sebaliknya, jarak yang besar menunjukkan keduanya relatif berbeda.

Karena karakteristik tiap wilayah juga bergantung pada tiap provinsi masing masing, maka pembentukan jarak dilakukan pada tiap provinsi.

### Menghitung jarak Euclidean

Simplifikasi tambilan, yang akan di lihat lebih lanjut adalah hasil pembentukan jarak dan kluster pada provinsi jawa barat.

> [!TIP]
> Matriks jarak merupakan **masukan utama dalam proses pembentukan dendrogram** pada *Hierarchical Clustering*. Matriks ini memberikan informasi mengenai seberapa dekat atau jauh setiap pasangan observasi. Selanjutnya, algoritma menggunakan informasi tersebut untuk menentukan observasi atau cluster mana yang akan digabungkan terlebih dahulu.

## 3. Empat metode linkage (cara mengukur kedekatan cluster)

Jarak *Euclidean* mengukur kedekatan antarnegara bagian. Namun, setelah beberapa negara bagian bergabung, kita membutuhkan aturan untuk mengukur jarak antara dua cluster. Aturan tersebut disebut **linkage**.

### Ringkasan perbedaan metode

| Metode | Kriteria penggabungan | Hal yang perlu diamati |
| --- | --- | --- |
| **Single** | Jarak minimum pasangan lintas cluster | Dapat mengalami *chaining* |
| **Complete** | Jarak maksimum pasangan lintas cluster | Cenderung membentuk cluster kompak |
| **Average** | Rata-rata jarak seluruh pasangan lintas cluster | Mempertimbangkan seluruh pasangan |
| **Ward** | Kenaikan WSS terkecil | Mengutamakan kekompakan cluster |

### Membangun Hierarchical Clustering

### Membuat dendrogram masing-masing metode contoh
<details open>
<summary><b>Dendrogram keempat metode (klik untuk lipat/buka)</b></summary>
 
<table>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-SINGLE-64748b?style=flat-square"><br><img src="assets/figure_01.png" alt="Dendrogram metode Single"></td>
    <td align="center"><img src="https://img.shields.io/badge/-COMPLETE-0a7ea4?style=flat-square"><br><img src="assets/figure_02.png" alt="Dendrogram metode Complete"></td>
  </tr>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-AVERAGE-d97706?style=flat-square"><br><img src="assets/figure_03.png" alt="Dendrogram metode Average"></td>
    <td align="center"><img src="https://img.shields.io/badge/-WARD-6f42c1?style=flat-square"><br><img src="assets/figure_04.png" alt="Dendrogram metode Ward"></td>
  </tr>
</table>
 
</details>

### Keterangan

- **Daun di bagian bawah** mewakili negara bagian.
- **Cabang** menunjukkan observasi atau cluster yang digabungkan.
- **Titik temu cabang** menunjukkan proses penggabungan.
- **Height** menunjukkan tingkat ketidakmiripan pada saat dua cluster digabungkan.

## 4. Membaca dendogram dan membentuk cluster

Dendrogram menunjukkan struktur penggabungan secara bertingkat. Untuk memperoleh kelompok akhir, kita perlu menentukan jumlah cluster, yaitu (k).

dicoba beberapa nilai k, hasil percobaan menunjukkan dengan k=3 tidak ada cluster yang hanya berisi 1 unit pada metode ward.

### Memotong tigacluster

### Menyusun keanggotaan cluster

### Menampilkan potongan dendrogram Ward

<div align="center">
 
<img src="assets/figure_05.png" alt="Dendrogram Ward dengan tiga cluster" width="75%">
 
</div>
 
Perbedaan hasil pengelompokan dengan keempat metode adalah sebagai berikut:

## 5. Evaluasi cluster menggunakan Silhouette

Ukuran cluster saja belum cukup untuk menilai kualitas hasil pengelompokan. Kita juga perlu memeriksa apakah setiap observasi memang lebih dekat dengan cluster tempatnya berada dibandingkan cluster lain. Interpretasi umum:

- Mendekati **1**: observasi relatif cocok dengan clusternya.
- Mendekati **0**: observasi berada di sekitar batas dua cluster.
- Bernilai **negatif**: secara rata-rata observasi lebih dekat ke cluster lain daripada cluster tempatnya berada.

> [!NOTE]
> Dalam implementasi R, observasi yang menjadi satu-satunya anggota cluster memperoleh nilai silhouette 0.

### Menghitung silhouette untuk empat metode

### Visualisasi silhouette plot

<details open>
<summary><b>Silhouette plot keempat metode (klik untuk lipat/buka)</b></summary>
 
<table>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-SINGLE-64748b?style=flat-square"><br><img src="assets/figure_06.png" alt="Silhouette metode Single"></td>
    <td align="center"><img src="https://img.shields.io/badge/-COMPLETE-0a7ea4?style=flat-square"><br><img src="assets/figure_07.png" alt="Silhouette metode Complete"></td>
  </tr>
  <tr>
    <td align="center"><img src="https://img.shields.io/badge/-AVERAGE-d97706?style=flat-square"><br><img src="assets/figure_08.png" alt="Silhouette metode Average"></td>
    <td align="center"><img src="https://img.shields.io/badge/-WARD-6f42c1?style=flat-square"><br><img src="assets/figure_09.png" alt="Silhouette metode Ward"></td>
  </tr>
</table>
 
</details>

### Membandingkan rata-rata silhouette

<div align="center">
 
<img src="assets/figure_10.png" alt="Perbandingan rata-rata silhouette" width="70%">
 
</div>

**Apakah skor silhouette tertinggi otomatis menjadi metode terbaik?** Tidak selalu. Pemilihan metode perlu mempertimbangkan beberapa aspek secara bersamaan, seperti:

- nilai rata-rata silhouette;
- banyaknya observasi dengan silhouette negatif;
- keberadaan cluster yang hanya berisi satu observasi;
- ukuran dan keseimbangan cluster; serta
- tujuan substantif analisis.

> [!IMPORTANT]
> Dengan pertimbangan tersebut, **Ward** dapat dipilih sebagai solusi yang lebih seimbang untuk contoh ini, meskipun skor silhouette tertinggi diperoleh Average.

# 6. Profil cluster *Ward* pada skala asli

Dendrogram dibangun menggunakan data yang sudah distandardisasi. Namun, untuk menjelaskan karakteristik setiap cluster, nilai rata-rata pada skala asli lebih mudah dipahami.

Kita menggunakan Ward dengan `k = 3`sebagai contoh interpretasi.

# Kesimpulan

Berdasarkan hasil analisis *Hierarchical Clustering*, sebanyak 27 kabupaten/kota di Provinsi Jawa Barat dikelompokkan menjadi **3 cluster**. Metode *linkage* yang dipilih adalah **Ward (Ward.D2)** karena dinilai memberikan hasil pengelompokan yang paling optimal dan seimbang dibandingkan metode lainnya. Pemilihan Ward juga mempertimbangkan hasil evaluasi *silhouette* dan karakteristik kelompok yang terbentuk.

Hasil pengelompokan kabupaten/kota adalah sebagai berikut:
<div align="center">
 
<img src="assets/cluster-size.svg" alt="Jumlah kabupaten/kota per cluster: 6, 15, 6" width="90%">
</div>
 
| 🔵 Cluster 1 | 🟢 Cluster 2 | 🟠 Cluster 3 |
| :--- | :--- | :--- |
| Kabupaten Bogor | Kabupaten Sukabumi | Kota Bogor |
| Kabupaten Bandung | Kabupaten Cianjur | Kota Sukabumi |
| Kabupaten Bekasi | Kabupaten Garut | Kota Cirebon |
| Kota Bandung | Kabupaten Tasikmalaya | Kota Cimahi |
| Kota Bekasi | Kabupaten Ciamis | Kota Tasikmalaya |
| Kota Depok | Kabupaten Kuningan | Kota Banjar |
| | Kabupaten Cirebon | |
| | Kabupaten Majalengka | |
| | Kabupaten Sumedang | |
| | Kabupaten Indramayu | |
| | Kabupaten Subang | |
| | Kabupaten Purwakarta | |
| | Kabupaten Karawang | |
| | Kabupaten Bandung Barat | |
| | Kabupaten Pangandaran | |
 
### Karakteristik masing-masing cluster
 
Berdasarkan nilai rata-rata variabel pada skala asli, diperoleh gambaran berikut:
<img src="assets/cluster-cards.svg" alt="Profil rata-rata tiga cluster" width="100%">
 
| Variabel | 🔵 Cluster 1 | 🟢 Cluster 2 | 🟠 Cluster 3 |
| :--- | :---: | :---: | :---: |
| Jumlah anggota | 6 | 15 | 6 |
| Stunting (%) | 15,70 | 16,36 | 18,94 |
| Kemiskinan (%) | 4,17 | 8,51 | 6,47 |
| TPT (%) | 7,37 | 5,92 | 7,16 |
| Jumlah penduduk | 3.383.343 | 1.830.203 | 568.464 |
| Rata-rata lama sekolah | 10,79 | 8,07 | 10,32 |
| PDRB | 5,73 | 5,91 | 5,95 |
 
Dari profil tersebut, dapat dijelaskan bahwa:
 
- 🔵 **Cluster 1** memiliki rata-rata jumlah penduduk paling besar, tingkat kemiskinan dan stunting paling rendah, serta rata-rata lama sekolah paling tinggi.
- 🟢 **Cluster 2** merupakan kelompok dengan anggota terbanyak. Kelompok ini memiliki tingkat kemiskinan paling tinggi, tetapi tingkat pengangguran terbuka paling rendah.
- 🟠 **Cluster 3** memiliki rata-rata jumlah penduduk paling kecil, tetapi tingkat stunting paling tinggi dibandingkan dua cluster lainnya.
 
> [!IMPORTANT]
> Dengan demikian, hasil pengelompokan memperlihatkan adanya perbedaan karakteristik sosial ekonomi antarwilayah di Jawa Barat. Cluster 1 cenderung memiliki kondisi yang relatif lebih baik pada beberapa indikator sosial, sedangkan Cluster 2 menghadapi tantangan kemiskinan dan Cluster 3 memiliki persoalan relatif lebih tinggi pada indikator stunting. Hasil ini dapat menjadi gambaran awal untuk mengidentifikasi karakteristik wilayah dan mendukung penyusunan kebijakan pembangunan yang lebih sesuai dengan kondisi masing-masing kelompok. Pengelompokan ini dapat menjadi dasar untuk memahami perbedaan kondisi sosial ekonomi serta mendukung perumusan kebijakan pembangunan wilayah yang lebih terarah.
 
<br>

---

<div align="center">
 
*Mini Project Pemrograman Statistik*
 
</div>

