# Aturan untuk AI Agent

Baca `docs/PRD.md` dan `docs/ARCHITECTURE.md` sebelum menulis kode.

## Cara kerja
- Kerjakan satu tahap dari `docs/TASKS.md` setiap kali, lalu berhenti.
- Sebelum coding, jelaskan rencana singkat dan file yang akan diubah.
- Cek dokumentasi resmi sebelum memakai API TanStack Start, Fumadocs, atau Takumi. Jangan menebak.
  - https://fumadocs.dev/docs
  - https://tanstack.com/start
  - https://takumi.kane.tw/docs
- Jangan menambah dependency atau fitur di luar PRD tanpa bertanya.
- Selesai satu tahap: jalankan typecheck dan build, centang di TASKS.md, lalu commit.

## Kode
- TypeScript strict, tanpa `any`.
- Validasi semua input dari URL dan form dengan Zod.
- Kode khusus server (render Takumi) tidak boleh masuk bundle client.
- Template gambar hanya memakai CSS yang didukung Takumi.
- Teks antarmuka dalam bahasa Indonesia, nama variabel dalam bahasa Inggris.
