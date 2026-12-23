# PRD: KartuRilis

## Masalah
Indie developer dan maintainer open source sering melewatkan pengumuman update karena menulis changelog dan membuat gambarnya adalah dua pekerjaan terpisah.

## Tujuan
- Satu file rilis menghasilkan halaman changelog dan gambar.
- Menjadi proyek portfolio yang online dan bisa didemokan dalam 1 menit.

## Pengguna
1. Pemilik proyek: menambah rilis lewat file MDX.
2. Pengunjung: membaca changelog, atau mencoba Studio tanpa login.

## Fitur MVP
| ID | Fitur | Selesai jika |
|----|-------|--------------|
| F1 | Changelog dari MDX | Daftar rilis urut dari terbaru, tiap rilis punya halaman sendiri |
| F2 | OG image otomatis | Meta tag tiap rilis menunjuk ke gambar 1200x630 yang benar |
| F3 | Studio | Form (nama produk, versi, judul, maks. 4 poin), pilih template dan ukuran, preview, unduh PNG |
| F4 | 3 template | Minimal, Terminal, Gradient |
| F5 | 3 ukuran | OG 1200x630, persegi 1080x1080, story 1080x1920 |
| F6 | Docs | Cara menambah rilis dan memakai endpoint gambar, bisa dicari |

## Alur utama
1. Buka Studio.
2. Isi form dan pilih template.
3. Preview diperbarui setelah berhenti mengetik.
4. Unduh PNG.

## Di luar cakupan
Login, database, pembayaran, editor drag-and-drop, upload gambar.

## Batasan
- Judul maks. 70 karakter, tiap poin maks. 60 karakter.
- Endpoint gambar bersifat publik, jadi hanya menerima parameter yang tervalidasi.

## Kriteria sukses
- Terdeploy dengan URL publik.
- Rilis baru terbit dalam kurang dari 5 menit.
- Preview link tampil benar saat dibagikan.
- README berisi screenshot dan alasan keputusan teknis.

## Setelah MVP
Impor GitHub Releases, animasi WebP, ekspor PDF.
