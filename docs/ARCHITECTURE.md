# Arsitektur

## Rute
| Path | Fungsi |
|------|--------|
| `/` | Landing |
| `/changelog` | Daftar rilis |
| `/changelog/$slug` | Detail rilis |
| `/studio` | Generator gambar |
| `/docs/$` | Dokumentasi Fumadocs |
| `/api/og` | Render PNG dari query parameter |
| `/api/search` | Pencarian Fumadocs |

## Struktur folder
```
content/docs/        halaman dokumentasi
content/changelog/   satu file MDX per rilis
src/routes/          rute
src/lib/             source.ts, og-schema.ts
src/og/              template gambar dan render
src/components/      komponen UI
```

## Frontmatter rilis
```yaml
title: Mode gelap sudah hadir
version: 1.2.0
date: 2026-12-23
highlights:
  - Tema gelap di semua halaman
template: minimal
```

## Kontrak /api/og
`?product=&version=&title=&h=&h=&template=minimal|terminal|gradient&size=og|square|story`

- Satu skema Zod di `og-schema.ts`, dipakai Studio dan server.
- Input tidak valid menghasilkan status 400.
- Respons PNG dengan header cache.

## Keputusan
- Tanpa database: konten ada di Git, deploy lebih sederhana.
- Preview Studio memakai `/api/og` yang sama, jadi hasilnya identik dengan unduhan.
- Render di server memakai `ImageResponse` dari `takumi-js/response`.

## Perlu dibuktikan di Tahap 1
Takumi memakai binary native di Node. Pastikan render jalan di build produksi dan di hosting tujuan sebelum membangun fitur lain.
