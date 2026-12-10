# Portfolio Design Experiment

Template dari proyek **Portfolio Design Experiment** di galeri Depoizon. Halaman ini memakai desain aslinya, termasuk latar Canvas bernuansa neon, perjalanan yang muncul saat digulir, keahlian, dan kontak. Biodata di repositori ini memakai data contoh.

![Beranda template yang dijalankan di browser](docs/preview.webp)

[Lihat tampilan ponsel](docs/mobile.webp)

## Menjalankan template

1. Klon repositori dengan `git clone https://github.com/depoizon/portfolio-design-template.git`.
2. Masuk ke folder `portfolio-design-template`.
3. Jalankan `python -m http.server 4181 --bind 127.0.0.1` dengan Python 3.
4. Buka [http://127.0.0.1:4181](http://127.0.0.1:4181) dan gulir untuk melihat perjalanan dan keahlian. Kamu juga bisa membuka `index.html` langsung di browser.

## Mengganti isi

- Cari `window.PORTFOLIO_CONFIG` di `index.html`. Ubah nama, peran, teks pembuka, perjalanan, dan keahlian di sana.
- Isi GitHub, LinkedIn, dan TikTok dengan URL HTTPS milikmu. Untuk email, isi alamat saja. Untuk WhatsApp, gunakan angka dengan kode negara. Tautan kosong disembunyikan.
- Judul tab dan deskripsi hasil pencarian ada di bagian `<head>`.
- Browser memakai font cadangan bila Google Fonts gagal dimuat. Suara bisa dikontrol dari tombol di halaman.

## Publikasi

Unggah `index.html` ke hosting statis. Untuk GitHub Pages, buka **Settings → Pages**, pilih **Deploy from a branch**, lalu pilih branch utama dan folder **/(root)**.
