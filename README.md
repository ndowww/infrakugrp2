# INFRAKU

INFRAKU adalah website pusat informasi fasilitas dan infrastruktur digital kampus Universitas Sumatera Utara (USU). Pengunjung dapat melihat fasilitas kampus, layanan Wi-Fi, laboratorium, perpustakaan digital, peta dan sejarah gedung, serta melaporkan fasilitas yang bermasalah.

Proyek ini adalah proyek akhir D3 Teknik Informatika, Fakultas Vokasi, Universitas Sumatera Utara.

## Teknologi

- HTML
- CSS (satu file: `style.css`)
- Font Plus Jakarta Sans dari Google Fonts

Website ini tidak memakai JavaScript. Menu di layar kecil, dropdown, dan tombol "Selengkapnya" bekerja dengan HTML dan CSS saja.

## Cara menjalankan

1. Ekstrak file zip proyek.
2. Buka `index.html` di browser (klik dua kali).

Tidak perlu instalasi apa pun. Koneksi internet hanya dibutuhkan untuk font, peta Google Maps, dan formulir laporan.

## Bahasa

Website tersedia dalam dua bahasa:

- Indonesia: file di folder utama
- Inggris: file dengan nama yang sama di folder `en/`

Tombol **ID / EN** di pojok kanan atas header berpindah ke halaman yang sama pada bahasa lain.

## Daftar halaman

| Halaman | File | Isi |
| --- | --- | --- |
| Beranda | `index.html` | Pencarian di usu.ac.id, pintasan info, jelajah fasilitas, status dan jam operasional fasilitas umum |
| Fasilitas umum | `fasilitas-umum.html` | Galeri 10 fasilitas umum dan peta halte bus Linus |
| Fasilitas kesehatan | `fasilitas-kesehatan.html` | Poliklinik, Rumah Sakit Gigi dan Mulut, Rumah Sakit Prof. Dr. Chairuddin P. Lubis |
| Fasilitas olahraga | `fasilitas-olahraga.html` | Lapangan sepak bola, basket, futsal, tenis, dan voli |
| Fasilitas kerohanian | `fasilitas-kerohanian.html` | Sarana kegiatan kerohanian |
| Laboratorium | `lab.html` | Jam operasional lab, tata tertib, dan unduhan peraturan (PDF) |
| Wi-Fi | `wifi.html` | Tutorial menyambung (video dan PDF), pengaturan per perangkat, area akses, kontak bantuan |
| Perpustakaan digital | `perpustakaan.html` | Akses cepat ke Perpustakaan digital, Kelas USU, dan Database akademik, serta fasilitas DLC (Digital Learning Centre) |
| Peta dan sejarah | `kampus.html` | Peta area kampus, peta halte Linus, sejarah gedung, dan unduhan PDF sejarah |
| Penilaian | `penilaian.html` | Formulir penilaian dan masukan |
| Lapor masalah | `lapor.html` | Formulir Google Form untuk melaporkan fasilitas yang rusak |
| Terima kasih | `terima-kasih.html` | Halaman setelah formulir penilaian dikirim |

## Struktur folder

```
infraku-web/
├── index.html
├── lab.html
├── wifi.html
├── perpustakaan.html
├── kampus.html
├── penilaian.html
├── lapor.html
├── terima-kasih.html
├── fasilitas-umum.html
├── fasilitas-kesehatan.html
├── fasilitas-olahraga.html
├── fasilitas-kerohanian.html
├── style.css
├── README.md
├── en/                  versi bahasa Inggris (nama file sama)
├── img/                 logo dan ikon
├── asset/               foto fasilitas, peta, dan poster
│   ├── umum/
│   ├── kesehatan/
│   ├── olahraga/
│   ├── kerohanian/
│   ├── sejarah/
│   ├── perpustakaan/
│   └── peta/
├── pdf/                 peraturan lab, tutorial Wi-Fi, sejarah gedung
└── video/               video tutorial Wi-Fi
```

## Cara mengedit

**Mengganti foto fasilitas.** Timpa file di folder `asset/` dengan foto baru yang bernama sama, misalnya `asset/umum/umum-01.jpg`. Foto yang disarankan berukuran sekitar 1600 x 900 piksel.

**Foto yang masih perlu ditambahkan:**
- `asset/sejarah/induk-fk.jpg` (Gedung Induk Fakultas Kedokteran)

**Mengganti teks atau link.** Buka file HTML halaman yang bersangkutan, cari teksnya, lalu ubah. Setiap perubahan perlu dilakukan di dua file: versi Indonesia dan versi Inggris di folder `en/`.

**Memakai foto di versi Inggris.** Alamat file di folder `en/` diawali `../`, misalnya `../asset/umum/umum-01.jpg`.

**Mengubah status fasilitas di Beranda.** Pada bagian "Status fasilitas hari ini", ganti class `s-ok` menjadi `s-use` (sedang digunakan) atau `s-fix` (dalam perbaikan), lalu ubah teks di dalam badge.

**Mengganti warna website.** Ubah nilai variabel warna di bagian `:root` pada `style.css`.

## Catatan

- Formulir **Penilaian** mengarah ke halaman terima kasih, tetapi isinya tidak disimpan karena website tidak memiliki server atau database. Untuk menyimpan masukan pengunjung, gunakan layanan seperti Google Form.
- Formulir **Lapor masalah** ditampilkan dari Google Form.
- Tautan WhatsApp di halaman Lapor masalah (`wa.me/62XXXXXXXXXXX`) masih berupa contoh dan perlu diganti dengan nomor yang benar.
- Beberapa kartu galeri masih berisi teks pengisi seperti "isi keterangan singkat" dan perlu diganti dengan data resmi.
- Jam operasional dan status fasilitas dapat berubah. Pengunjung disarankan memeriksa ulang ke pengelola fasilitas.
