# Pengaruh Kecepatan Penjemputan, Keamanan Perjalanan, Kepuasan Aplikasi, dan Tarif & Promo terhadap Loyalitas Pengguna Ojek Online

Laporan analisis statistika berbasis R Markdown menggunakan dataset survei pengguna layanan ojek online (`Data_Survei_Ojol_Rapi.xlsx`).

## Pertanyaan penelitian

Penelitian ini menguji faktor-faktor persepsi layanan yang memengaruhi **Loyalitas Penggunaan (Y)** layanan ojek online pada mahasiswa:

1. Seberapa besar pengaruh **Kecepatan Penjemputan (X1)** terhadap loyalitas.
2. Seberapa besar pengaruh **Keamanan Perjalanan (X2)** terhadap loyalitas.
3. Seberapa besar pengaruh **Kepuasan Aplikasi (X3)** terhadap loyalitas.
4. Seberapa besar pengaruh **Tarif & Promo (X4)** terhadap loyalitas.
5. Apakah keempatnya berpengaruh secara bersama-sama terhadap loyalitas, serta apakah terdapat perbedaan loyalitas antar jurusan.

Hipotesis yang diuji pada taraf signifikansi 5%:

| Kode | Hipotesis | Uji |
| ---- | --------- | --- |
| H1 | Kecepatan Penjemputan berpengaruh terhadap Loyalitas Penggunaan | uji t |
| H2 | Keamanan Perjalanan berpengaruh terhadap Loyalitas Penggunaan | uji t |
| H3 | Kepuasan Aplikasi berpengaruh terhadap Loyalitas Penggunaan | uji t |
| H4 | Tarif & Promo berpengaruh terhadap Loyalitas Penggunaan | uji t |
| H5 | Keempat variabel berpengaruh secara bersama-sama terhadap Loyalitas | uji F |
| H6 | Terdapat perbedaan Loyalitas Penggunaan antar jurusan | Kruskal-Wallis |

## Data

Data dikumpulkan melalui kuesioner online pada **26–30 November 2026** dengan total **50 responden** mahasiswa (`Data_Survei_Ojol_Rapi.xlsx`, sheet `Data` dan `Keterangan`). Tidak ada nilai kosong (`NA`). Terdapat 1 entri jurusan tidak standar (`Statis` pada responden No. 37) yang juga merupakan satu-satunya responden dengan skor loyalitas `Sangat Tidak Setuju` (1); data tetap dipertahankan pada analisis utama ($N = 50$) dan dievaluasi ulang pada analisis sensitivitas ($N = 49$).

Profil responden berdasarkan jurusan: **Informatika (64,0%)**, **Elektro (10,0%)**, **Kimia (10,0%)**, **Industri (8,0%)**, **Metalurgi (6,0%)**, dan **Statis (2,0%)**.

Kelima variabel diukur menggunakan skala Likert 5 poin (`1 = Sangat Tidak Setuju` sampai `5 = Sangat Setuju`):

| Variabel | Peran | Pertanyaan Kuesioner |
| -------- | ----- | -------------------- |
| X1 Kecepatan Penjemputan | Independen | Apakah pengemudi sampai ke titik jemput dengan tepat waktu dan sesuai waktu perkiraan di aplikasi? |
| X2 Keamanan Perjalanan | Independen | Apakah pelayanan selama perjalanan merasa aman dan nyaman? |
| X3 Kepuasan Aplikasi | Independen | Apakah layanan pada aplikasi sudah sesuai dan memuaskan? |
| X4 Tarif & Promo | Independen | Apakah tarif perjalanan dan promo yang diberikan oleh aplikasi sudah sesuai? |
| Y Loyalitas Penggunaan | Dependen | Apakah anda akan sering menggunakan aplikasi ojek online ke depannya dan merekomendasikan kepada orang lain? |

## Metode

Analisis dilakukan dengan **R (`4.6.1`)** dan **R Markdown** (`dplyr`, `tidyr`, `ggplot2`, `scales`, `MASS`, `knitr`, `kableExtra`, `xml2`). Urutannya:

1. **Statistika deskriptif** (mean, SD, median, IQR, dan proporsi sentimen positif *Setuju* + *Sangat Setuju*).
2. **Uji instrumen**: *Cronbach's alpha* (batas 0,70) dan *Corrected Item-Total Correlation* (batas 0,30).
3. **Korelasi & Uji Beda**: Korelasi Spearman ($\rho$) sebagai metode utama data ordinal (dengan Pearson sebagai pembanding), serta Kruskal-Wallis dan Mann-Whitney U untuk uji beda antar jurusan.
4. **Regresi linear berganda (OLS)** dengan uji F, uji t, $R^2$, Adjusted $R^2$, RMSE, MAE, AIC, dan BIC.
5. **Uji asumsi klasik OLS**: Shapiro-Wilk (normalitas residual), Breusch-Pagan (homoskedastisitas), VIF (multikolinearitas), Durbin-Watson (autokorelasi), dan Cook's Distance (titik berpengaruh).
6. **Model pembanding (*robustness check*)**: OLS tanpa outlier No. 37 ($N = 49$) dan *Ordinal Logistic Regression* (`MASS::polr`).

## Hasil

- **Kualitas kuesioner & deskriptif**: Seluruh dimensi memiliki proporsi sentimen positif (*Setuju* + *Sangat Setuju*) antara **62% hingga 82%** dengan rata-rata skor di atas **3,9** dari skala 5,0.
- **Model regresi OLS ($N = 50$)**: Model signifikan secara simultan ($R^2 = 0,463$; Adjusted $R^2 = 0,416$; $p = 9{,}46 \times 10^{-6}$). Keempat prediktor menjelaskan **46,3%** variasi Loyalitas Penggunaan.
- **Determinan utama**: **Keamanan Perjalanan ($X_2$)** merupakan prediktor paling kuat dan signifikan secara parsial ($\beta = 0,4994$; Beta terstandarisasi $= 0,3949$; $p = 0,0154$). Pada *Ordinal Logistic Regression* (`polr`), arah pengaruh seluruh prediktor konsisten positif (`OR > 1`).
- **Uji beda antar jurusan**: Tidak ditemukan perbedaan loyalitas yang signifikan antar jurusan (Kruskal-Wallis $p = 0,1068$; Mann-Whitney U Informatika vs Non-Informatika $p = 0,0956$).
- **Asumsi klasik**:
  - Multikolinearitas aman ($\text{VIF}$ maksimum `2,06`, seluruhnya $< 5$).
  - Homoskedastisitas terpenuhi (Breusch-Pagan $p = 0,8098$).
  - Autokorelasi aman ($DW = 1,802$).
  - Normalitas residual menyimpang (Shapiro-Wilk $p \approx 0$) akibat sifat diskret skala Likert dan outlier No. 37, sehingga hasil dikonfirmasi dengan *Ordinal Logistic Regression*.

## Keterbatasan

- Ukuran sampel terbatas ($N = 50$) dan didominasi jurusan Informatika (64%), sehingga generalisasi lintas jurusan perlu hati-hati.
- Terjadi *ceiling effect* pada skala Likert (jawaban terkonsentrasi pada skor 4 dan 5, sangat sedikit skor 1 dan 2).
- Setiap variabel hanya diukur dengan 1 butir pertanyaan (*single-item construct*).
- Desain survei bersifat *cross-sectional* (satu waktu), sehingga hanya menangkap hubungan asosiatif, bukan kausalitas.
- Terdapat 1 entri jurusan tidak standar (`Statis` pada responden No. 37) yang menunjukkan perlunya validasi input *dropdown* pada kuesioner.

## Isi repositori

```text
.
├── README.md                                       dokumentasi ringkas proyek
├── Kuisioner Pengaruh Tarif_Promo, ... Online_.pdf instrumen kuesioner survei
├── Data_Survei_Ojol_Rapi.xlsx                      dataset survei (50 responden)
├── Analisis_Survei_Ojol.Rmd                        kode sumber R Markdown
└── Analisis_Survei_Ojol.html                       laporan hasil render HTML                                                                              
```

## Anggota Kelompok 3

| Nama                   | NIM          |
|------------------------|--------------|
| WIBI WICAKSANA         | 3337260131   |
| FAZLURRAHMAN ALFARD    | 3337260010   |
| MULLAH MUHAMMAD UMAR   | 3337260062   |
| MUHAMMAD GIAN PRATAMA  | 3337260092   |
| NEHAN ALINSKIE         | 3337260130   |

Hasil laporan lengkap akan dihasilkan sebagai `Analisis_Survei_Ojol.html` dan bisa di akses pada https://rpubs.com/Wiiii/1480690.
