# Semester-Learning-Plan-OBE
RPS OBE Simulator streamlines outcome-based education planning by integrating curriculum mapping, learning outcomes, assessment design, weekly lesson planning, validation, and automated academic document generation for higher education institutions.
# RPS OBE Simulator

**RPS OBE Simulator** adalah simulator penyusunan dokumen pembelajaran
berbasis *Outcome-Based Education* (OBE) dalam satu aplikasi HTML.
Aplikasi membantu dosen menyusun, memetakan, memeriksa konsistensi,
melihat pratinjau, dan mengekspor dokumen akademik.

Aplikasi dibuat sebagai satu file HTML sehingga dapat dijalankan melalui
peramban web modern tanpa instalasi server atau database.

## Fitur Utama

### 1. Identitas Mata Kuliah dan Institusi

-   Mengisi identitas institusi, fakultas, program studi, jenjang, mata
    kuliah, SKS, semester, tahun akademik, dosen pengampu, koordinator
    rumpun mata kuliah, dan ketua program studi.
-   Membuat kode mata kuliah dengan prefix yang dapat dipilih atau
    diketik sendiri dan nomor numerik.
-   Mengisi profil lulusan, deskripsi mata kuliah, mata kuliah
    prasyarat, serta informasi dokumen.
-   Mengatur jenis huruf dokumen: Arial, Times New Roman, atau Calibri.
-   Mengatur header/kop institusi melalui fitur unggah gambar yang
    tersedia pada aplikasi.

### 2. Capaian Pembelajaran OBE

-   Menambahkan dan mengedit Capaian Pembelajaran Lulusan (CPL).
-   Menambahkan Capaian Pembelajaran Mata Kuliah (CPMK).
-   Menurunkan CPMK menjadi Sub-CPMK.
-   Mengisi rumusan capaian dan indikator yang dapat diukur.
-   Menggunakan rumusan baseline sebagai contoh awal dan menyesuaikannya
    dengan kurikulum program studi.

### 3. Matriks Korelasi CPMK terhadap CPL

-   Memetakan kontribusi CPMK terhadap CPL.
-   Mengisi bobot kontribusi.
-   Menampilkan ringkasan bobot dan membantu memeriksa konsistensi
    pemetaan.

### 4. Komponen Penilaian

-   Menambahkan komponen asesmen.
-   Mengatur bobot dan teknik penilaian.
-   Memeriksa total bobot komponen penilaian agar mencapai 100%.

### 5. Distribusi Pembelajaran Semester

-   Menyusun rencana pembelajaran sampai 16 minggu.
-   Memetakan Sub-CPMK, indikator kinerja, teknik dan kriteria
    penilaian, metode luring/daring, materi, pustaka, dan bobot
    mingguan.
-   Mengatur distribusi bobot pembelajaran dan memeriksa konsistensinya.
-   Menyediakan baseline materi Matematika Teknik II yang dapat diedit.

### 6. Dokumen Akademik yang Dihasilkan

Aplikasi membentuk pratinjau dokumen berikut:

  ---------------------------------------------------------------------
  Dokumen                            Keterangan
  ---------------------------------- ----------------------------------
  RPS                                Rencana Pembelajaran Semester
                                     beserta identitas, CPL, CPMK,
                                     Sub-CPMK, pemetaan, asesmen, dan
                                     distribusi mingguan.

  Silabus                            Deskripsi mata kuliah, capaian
                                     pembelajaran, pokok bahasan,
                                     distribusi materi, penilaian, dan
                                     referensi.

  RPM                                Rencana Pembelajaran Mingguan yang
                                     merangkum tujuan, aktivitas,
                                     metode, asesmen, dan alokasi
                                     waktu.

  RPP Minggu 1--16                   Lembar Rencana Pertemuan
                                     Pembelajaran per minggu dengan
                                     identitas, tujuan, materi,
                                     aktivitas luring/daring, dan
                                     sumber belajar.
  ---------------------------------------------------------------------

### 7. Pratinjau dan Ekspor

-   Membuat atau memperbarui pratinjau dokumen.
-   Mengunduh dokumen terpilih dalam format DOCX.
-   Mengunduh paket dokumen Word terpisah dalam satu file ZIP.
-   Mencetak dokumen atau menyimpannya sebagai PDF melalui fitur cetak
    peramban.
-   Memilih RPP berdasarkan minggu untuk ekspor individual.

**Catatan format:** Ekspor PDF menggunakan fasilitas cetak (*Print /
Save as PDF*) pada browser. Ketersediaan pilihan printer atau
penyimpanan PDF mengikuti sistem operasi dan browser yang digunakan.

## Persyaratan

-   Browser modern seperti Google Chrome, Microsoft Edge, Firefox, atau
    Safari versi terkini.
-   JavaScript diaktifkan.
-   Aplikasi dibuka dari file HTML lokal.
-   Untuk menyimpan PDF, gunakan opsi **Save as PDF** pada dialog cetak
    browser.

Tidak diperlukan instalasi Node.js, server web, atau database untuk
penggunaan dasar.

## Cara Menjalankan

1.  Unduh file `RPS OBE Simulator.html`.
2.  Simpan file pada komputer.
3.  Buka file dengan browser modern.
4.  Isi atau sesuaikan identitas institusi dan mata kuliah.
5.  Periksa CPL, CPMK, Sub-CPMK, matriks korelasi, komponen penilaian,
    dan distribusi 16 minggu.
6.  Buka bagian dokumen akademik.
7.  Klik **Buat / Perbarui Pratinjau**.
8.  Pilih dokumen yang ingin diekspor.
9.  Gunakan tombol DOCX untuk mengunduh Word atau tombol PDF/cetak untuk
    menyimpan dokumen sebagai PDF.

## Alur Kerja yang Disarankan

``` text
Identitas Institusi dan Mata Kuliah
                |
                v
       Profil Lulusan dan CPL
                |
                v
          CPMK dan Sub-CPMK
                |
                v
       Matriks CPMK terhadap CPL
                |
                v
       Komponen dan Bobot Asesmen
                |
                v
     Distribusi Pembelajaran 16 Minggu
                |
                v
       Pemeriksaan / Validasi OBE
                |
                v
         Pratinjau Dokumen
                |
                v
       Ekspor DOCX atau PDF
                |
                v
      RPS | Silabus | RPM | 16 RPP
```

## Petunjuk Pengisian

### CPL

Masukkan kode dan rumusan CPL sesuai dokumen kurikulum resmi program
studi. Jangan menggunakan rumusan baseline sebagai pengganti CPL resmi.

### CPMK dan Sub-CPMK

Pastikan setiap CPMK diturunkan menjadi Sub-CPMK yang spesifik, terukur,
dapat diamati, dan relevan dengan materi pembelajaran.

### Matriks Korelasi

Pilih CPL yang benar-benar didukung oleh setiap CPMK. Sesuaikan bobot
kontribusi dengan kebijakan dan metode pemetaan yang digunakan program
studi.

### Bobot Penilaian

Pastikan total bobot seluruh komponen asesmen adalah 100%. Periksa juga
kesesuaian teknik asesmen dengan indikator dan Sub-CPMK yang dinilai.

### Distribusi Mingguan

Pastikan materi, Sub-CPMK, indikator, aktivitas, asesmen, dan bobot pada
setiap minggu saling konsisten. Minggu UTS dan UAS dapat disesuaikan
dengan kalender akademik.

### Referensi

Lengkapi daftar pustaka utama dan pendukung. Pilih pustaka yang relevan
dengan materi per minggu agar referensi yang tampil pada RPS, Silabus,
RPM, dan RPP konsisten.

## Baseline Mata Kuliah

File aplikasi disiapkan dengan contoh awal **Matematika Teknik II**,
termasuk contoh CPL, CPMK, Sub-CPMK, komponen asesmen, dan distribusi
materi 16 minggu.

Baseline ini berfungsi sebagai titik awal demonstrasi. Pengguna perlu
menyesuaikan isi dengan: - Kurikulum dan profil lulusan program studi. -
Dokumen CPL yang telah ditetapkan. - Bobot dan metode penilaian yang
berlaku. - Kalender akademik. - Referensi yang digunakan dalam
perkuliahan.

## Batasan dan Catatan

1.  Aplikasi merupakan alat bantu penyusunan dan pemeriksaan konsistensi
    dokumen, bukan sistem pengesahan kurikulum atau pengganti kebijakan
    akademik institusi.
2.  Kesesuaian CPL, CPMK, Sub-CPMK, bobot asesmen, dan distribusi materi
    tetap harus ditinjau oleh dosen pengampu, koordinator rumpun mata
    kuliah, dan/atau program studi.
3.  Hasil DOCX perlu diperiksa kembali setelah dibuka di Microsoft Word
    atau aplikasi pengolah dokumen lain, terutama tata letak tabel,
    pemenggalan halaman, header, dan margin.
4.  Hasil PDF dibuat melalui dialog cetak browser; pengaturan skala,
    margin cetak, dan header/footer browser dapat memengaruhi hasil
    akhir.
5.  Simpan salinan file HTML sebelum melakukan perubahan source code
    agar konfigurasi yang berfungsi tetap tersedia.

## Struktur Berkas

``` text
rps-obe-simulator/
├── RPS OBE Simulator.html
└── README.md
```

## Lisensi dan Penggunaan

Gunakan dan sesuaikan aplikasi sesuai kebutuhan pembelajaran dan
kebijakan institusi. Sebelum distribusi atau penggunaan institusional,
lakukan pengujian fungsi, pemeriksaan hasil ekspor, serta peninjauan
akademik terhadap template dan baseline.

------------------------------------------------------------------------

**RPS OBE Simulator**\
*Simulator penyusunan dokumen akademik berbasis OBE*
