# Website Desa Rambayan Lueng

Website ini adalah situs statis desa yang dibuat dengan HTML, CSS, dan JavaScript ringan. Situs ini terdiri dari halaman utama `index.html`, halaman pengaduan `pengaduan.html`, dan folder `images` untuk aset gambar.

## Struktur Proyek

- `index.html` — Halaman beranda dan informasi desa.
- `pengaduan.html` — Halaman layanan pengaduan masyarakat.
- `images/masjid.jpg` — Gambar yang digunakan di halaman utama.

## Siap Hosting

Situs ini siap dihosting di layanan hosting statis apa pun, termasuk:

- GitHub Pages
- Netlify
- Vercel
- Firebase Hosting
- Hosting Apache / Nginx biasa

### Cara Hosting

1. Salin seluruh folder `khairunnisa` ke direktori root hosting Anda.
2. Pastikan file berikut tersedia:
   - `index.html`
   - `pengaduan.html`
   - `images/masjid.jpg`
3. Jika hosting menggunakan Apache, pastikan `index.html` menjadi file default.
4. Akses situs melalui URL publik seperti `https://domain-anda.com/`.

## Pratinjau Lokal

Jika menggunakan XAMPP:

1. Tempatkan folder `khairunnisa` di dalam `htdocs`.
2. Jalankan Apache di XAMPP.
3. Buka browser dan akses `http://localhost/khairunnisa/`.

## Penyesuaian yang Disarankan

- Perbarui tautan Google Form di `pengaduan.html` jika Anda memiliki formulir resmi.
- Periksa dan sesuaikan informasi kontak di footer jika diperlukan.
- Pastikan semua tautan `href` relatif tetap benar jika struktur folder diubah.

## Catatan

- Situs ini sepenuhnya statis; tidak memerlukan server-side processing.
- Semua styling berada di dalam tag `<style>` di setiap halaman untuk kemudahan deployment.
- Jika ingin menambahkan form pengaduan internal di kemudian hari, Anda dapat mengganti tombol `Buat Laporan Sekarang` dengan formulir HTML atau integrasi backend.
