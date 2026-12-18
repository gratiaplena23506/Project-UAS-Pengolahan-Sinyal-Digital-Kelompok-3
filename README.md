# Analisis Perbandingan Teknik Vokal pada Tiga Finalis Indonesian Idol 2020

Analisis perbandingan teknik vokal Lyodra Ginting, Tiara Andini, dan Ziva Magnolya pada bagian **bridge** lagu *Terlanjur Mencinta* menggunakan **filter digital, autokorelasi, dan Fast Fourier Transform (FFT)**. Proyek UAS mata kuliah Pengolahan Sinyal Digital.

**Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya, 2026**

**Dosen pengampu:** Dr. Atik Wintarti, M.Kom. dan Yuni Rosita Dewi, M.Si.

**Anggota kelompok:**
1. Sulisa Dermawati Br Sinulingga (25031554012)
2. Denielson Javier Latuparissa (25031554065)
3. Sonnya Gratia Plena Leo (25031554138)

## Latar Belakang Singkat
Setiap penyanyi mengolah nada dengan cara berbeda, yang tampak pada teknik seperti vibrato, straight tone, portamento, scooping, drop, dan melisma. Teknik tersebut dapat dikaji lewat perubahan frekuensi fundamental (F0) dan karakteristik spektral sinyal suara. Ketiga penyanyi membawakan lagu yang sama, sehingga bagian yang sebanding dapat dibandingkan secara langsung.

## Rumusan Masalah
1. Bagaimana penerapan filter digital, autokorelasi, dan FFT dalam pengolahan sinyal audio vokal pada lagu *Terlanjur Mencinta*?
2. Bagaimana karakteristik F0 dan spektral ketiga penyanyi pada bagian lagu yang dianalisis?
3. Bagaimana perbedaan teknik vokal (vibrato, straight tone, portamento, scooping, drop, melisma) pada ketiga penyanyi?

## Data
Bagian **bridge** dari tiap rekaman (22 detik untuk Lyodra, 23 detik untuk Tiara dan Ziva), mono, 22.050 Hz. File audio **tidak disertakan** di repositori ini.

## Metode

| Tahap | Teknik |
|---|---|
| Pemisahan vokal | **Demucs** `htdemucs_ft` (`--two-stems=vocals`) |
| Filter digital tahap 1 | **Butterworth band-pass** orde 4, **80–8000 Hz**, zero-phase (`sosfiltfilt`), pada vokal hasil Demucs |
| Filter digital tahap 2 | Butterworth band-pass **80–1200 Hz**, khusus jalur estimasi F0 sebelum autokorelasi |
| Estimasi F0 | **Autokorelasi** per frame (1024 sampel, hop 220 sampel), jendela Hann, dihitung lewat FFT, interpolasi parabola, ambang kekuatan puncak 0,5 dan energi -40 dB |
| Pembersihan kontur | Buang frame dengan kekuatan puncak di bawah 0,7, konversi ke cent, koreksi lompatan oktaf, median filter, interpolasi celah pendek |
| Analisis spektral | **STFT/FFT** (2048 titik, hop 220): spectral centroid, **SPR** (2–4 kHz terhadap 80–2000 Hz), **H1-H2**, energi 4 pita (80–1000, 1000–2000, 2000–4000, 4000–8000 Hz) |
| Deteksi teknik vokal | Aturan berbasis kontur F0 (tabel di bawah). Hasil FFT hanya pendukung |
| Evaluasi | Uji sensitivitas ambang, panel validasi visual, tabel sumber ambang |

### Aturan Deteksi Teknik Vokal
Semua ambang ada di `CFG_T` dan sama untuk ketiga penyanyi.

| Teknik | Aturan |
|---|---|
| **Nada tahan** | Perubahan nada kurang dari 60 cent selama minimal 0,4 detik |
| **Vibrato** | Nada tahan yang tren liniernya dihilangkan, lalu dianalisis dengan FFT 1024 titik (Hann). Laju 4–8 Hz, vibrato extent (persentil 95 dikurangi persentil 5) minimal 30 cent, minimal 2 siklus, rasio energi minimal 0,3 |
| **Straight tone** | Bukan vibrato dan simpangan baku robust (1,4826 x MAD) paling besar 12 cent |
| **Nada tahan tak beraturan** | Memenuhi syarat nada tahan tetapi bukan vibrato maupun straight tone |
| **Portamento** | Perpindahan antar nada tahan, selisih minimal 100 cent, durasi 80–600 ms. Dicatat arah, interval (cent), dan kecepatan (cent/detik) |
| **Scoop dan drop** | Scoop: gerak naik di awal frasa (minimal 50 cent, paling lama 0,3 detik). Drop: gerak turun di akhir frasa (minimal 50 cent, paling lama 0,3 detik). Keduanya disimpan sebagai portamento dengan keterangan arah dan lokasi |
| **Melisma** | Minimal 4 nada pendek berurutan dalam 1,5 detik, tiap nada paling lama 0,5 detik dan dekat dengan semitone terdekat (setelah penyesuaian tuning). Hasil yang sebagian besar menimpa vibrato dibuang |

Deteksi melisma hanya melihat perubahan pitch dan belum memeriksa kesesuaian dengan suku kata lirik, sehingga hasilnya berupa **indikasi melisma**.

## Struktur Notebook
1. **Persiapan**: pustaka, parameter, folder kerja.
2. **Pengumpulan data dan preprocessing**: unduh audio (`yt-dlp`), potong bridge.
3. **Pemisahan vokal dan filter digital**: Demucs, band-pass filter, audio dan spektrogram.
4. **Analisis pitch (autokorelasi)**: fungsi autokorelasi, ekstraksi F0, pembersihan kontur.
5. **Analisis timbre (FFT)**: centroid, SPR, H1-H2, energi per pita.
6. **Deteksi teknik vokal**: pengaturan ambang, fungsi deteksi, ringkasan per penyanyi.
7. **Visualisasi**: ilustrasi metode, kontur F0, ringkasan teknik, lokasi teknik, jumlah teknik.
8. **Evaluasi hasil deteksi**: sensitivitas ambang, panel validasi, sumber ambang.

## Hasil pada Laporan

> Angka di bawah adalah hasil yang dilaporkan. Notebook ini memakai pemisahan vokal Demucs yang kemungkinan tidak deterministik, jadi hasil dapat **sedikit berbeda** saat dijalankan ulang.

**Frekuensi fundamental (F0)**

| Parameter | Lyodra | Tiara | Ziva |
|---|---|---|---|
| Frame bersuara (%) | 91,5 | 90,4 | 92,1 |
| F0 median (Hz) | 417,9 | 395,4 | 420,7 |
| F0 persentil 2 (Hz) | 233,0 | 157,9 | 215,7 |
| F0 persentil 98 (Hz) | 934,0 | 522,6 | 579,9 |
| Rentang F0 (cent) | 2.403,9 | 2.072,4 | 1.711,8 |
| Simpangan baku kontur (cent) | 557,6 | 418,0 | 419,9 |

**Karakteristik spektral (FFT)**

| Parameter | Lyodra | Tiara | Ziva |
|---|---|---|---|
| Spectral centroid (Hz) | 1.895,23 | 1.512,90 | 2.121,10 |
| SPR (dB) | -14,73 | -19,63 | -12,04 |
| H1-H2 (dB) | 5,48 | 9,60 | 3,67 |
| Energi 80–1000 Hz (%) | 79,31 | 81,68 | 60,37 |
| Energi 1000–2000 Hz (%) | 17,09 | 16,95 | 30,87 |
| Energi 2000–4000 Hz (%) | 3,08 | 1,26 | 6,47 |
| Energi 4000–8000 Hz (%) | 0,52 | 0,11 | 2,29 |

**Jumlah teknik vokal yang terdeteksi**

| Teknik | Lyodra | Tiara | Ziva |
|---|---|---|---|
| Vibrato | 4 | 6 | 4 |
| Straight tone | 4 | 3 | 2 |
| Nada tahan tak beraturan | 4 | 3 | 4 |
| Portamento (termasuk scoop dan drop) | 6 | 8 | 3 |
| Melisma | 0 | 1 | 4 |

**Ukuran tambahan**

| | Lyodra | Tiara | Ziva |
|---|---|---|---|
| Laju vibrato, median (Hz) | 5,71 | 5,47 | 5,96 |
| Kedalaman vibrato, median (cent) | 153,42 | 84,20 | 122,88 |
| Interval portamento, median (cent) | 197,12 | 213,53 | 190,34 |
| Kecepatan portamento, median (cent/detik) | 1.654,67 | 1.529,84 | 1.001,79 |

## Ringkasan Temuan
- **Ziva**: F0 median dan SPR tertinggi, centroid tertinggi, energi spektral lebih banyak di frekuensi menengah-tinggi, laju vibrato dan deteksi melisma tertinggi.
- **Tiara**: deteksi vibrato dan portamento terbanyak, energi paling terkonsentrasi di 80–1000 Hz, H1-H2 tertinggi.
- **Lyodra**: rentang F0 terbesar, deteksi straight tone terbanyak, kedalaman vibrato dan kecepatan portamento tertinggi.

Perbedaan ini menggambarkan bagian bridge yang dianalisis dan tidak mewakili keseluruhan kemampuan vokal masing-masing penyanyi.

## Keterbatasan
- Hanya bagian bridge (22–23 detik per penyanyi), sehingga jumlah kejadian kecil dan mudah berubah.
- Hasil deteksi otomatis bergantung pada parameter dan ambang, dan diperlakukan sebagai **indikasi awal**, bukan penentuan mutlak. Perlu pemeriksaan visual dan pendengaran.
- Pemisahan vokal belum tentu sepenuhnya bersih dari instrumen atau suara latar, yang dapat memengaruhi F0 dan analisis spektral.
- Melisma dideteksi dari pitch saja tanpa memeriksa lirik.
- Scoop dan drop dihitung sebagai portamento.
- SPR, centroid, dan H1-H2 adalah ukuran kuantitatif, bukan penilaian kualitas suara.

## Saran Pengembangan
Gunakan bagian lagu yang lebih panjang atau seluruh lagu, tambah jumlah penyanyi dan lagu, kombinasikan deteksi otomatis dengan penilaian pendengaran atau ahli vokal, kembangkan algoritma deteksi yang lebih akurat, dan coba metode pemisahan sumber audio lain.

## Cara Menjalankan
1. Buka notebook di [Google Colab](https://colab.research.google.com/).
2. Pilih **Runtime → Run all**. Proses Demucs paling lama.
3. Jika pengunduhan YouTube diblokir, unggah `lyodra.wav`, `tiara.wav`, dan `ziva.wav` ke `/content/audio`.

Waktu bridge diatur di `SEGMEN`. Jika diubah, hapus folder `/content/psd_bridge` lalu jalankan ulang. Pustaka: `numpy`, `pandas`, `scipy`, `matplotlib`, `librosa`, `soundfile`, `yt-dlp`, `demucs`.

## Referensi Utama
- Rabiner, L. R. (1977). On the use of autocorrelation analysis for pitch detection. *IEEE Transactions on Acoustics, Speech, and Signal Processing*, 25(1), 24–33.
- Cooley, J. W., & Tukey, J. W. (1965). An algorithm for the machine calculation of complex Fourier series. *Mathematics of Computation*, 19(90), 297–301.
- Oppenheim, A. V., & Schafer, R. W. (2010). *Discrete-Time Signal Processing* (3rd ed.). Pearson.
- Humphrey, E. J., et al. (2019). An introduction to signal processing for singing-voice analysis. *IEEE Signal Processing Magazine*, 36(1), 82–94.
- Yang, L., Rajab, K. Z., & Chew, E. (2016). AVA: An interactive system for visual and quantitative analyses of vibrato and portamento performance styles. *ISMIR 2016*, 108–114.
- Yamamoto, Y., Nam, J., & Terasawa, H. (2022). Analysis and detection of singing techniques in repertoires of J-POP solo singers. *ISMIR 2022*, 384–391.
- Schubert, E., & Wolfe, J. (2014). The rise of fixed pitch systems and the slide of continuous pitch. *Journal of Interdisciplinary Music Studies*, 7(1–2), 1–28.
- Nakano, T., Goto, M., & Hiraga, Y. (2006). An automatic singing skill evaluation method for unknown melodies using pitch interval accuracy and vibrato features. *INTERSPEECH 2006*, 1706–1709.

Daftar pustaka lengkap ada di laporan.

## Catatan Hak Cipta
File audio tidak disertakan. Lagu dan rekaman adalah milik pemegang hak cipta masing-masing, dan proyek ini dibuat untuk tujuan pendidikan.
