# INGEST_LOG

Catat foto atau file yang masuk ke repo. Nama file situs tidak diubah ke format tanggal agar tautan tidak putus. Foto mengikuti aturan WebP di `CLAUDE.md`.

| Tanggal | Nama asli | File di repo | Catatan |
|---|---|---|---|
| 2026-12-01 | Drive "Agromaterials Research Group Social Media" > 2026-11-30_website_bimtek-cushioning-jerami (artikel.md, img/*.webp, baca saja) | `_posts/2026-11-30-bimtek-icare-cushioning-jerami-soppeng.md`; foto `assets/img/blog/bimtek-cushioning-{hero-1100,pembukaan-1000,materi1-1000,materi3-5-1000,esf-800,alat-600,card}.webp` | Foto dikompres ulang (65 sampai 104 KB), kartu 640x360 dibuat dari hero. Teks ditulis ulang ke blok EN dan ID, titik dua dihapus. Aturan isi dari README paket: tanpa rincian per hari, tanpa jumlah peserta, praktik tidak disebut. Mitra CV NAF Trinergi Group |
| 2026-12-01 | foto materi 1 dari pemilik (chat), 1600x1200 | `assets/img/blog/bimtek-cushioning-materi1b-1000.webp` (57 KB) | Menggantikan `bimtek-cushioning-materi1-1000.webp` (dihapus). Nama baru agar cache browser tidak menahan foto lama |
| 2026-12-15 | infografis orisinal dibuat asisten (bukan foto), gaya sampul BPDP, memakai logo grup `assets/img/logo-360.webp`; tanpa logo Anthropic atau Claude | `assets/img/blog/claude-team-plan-cover-v3-{1100,card}.webp` (35 KB dan 18 KB); dipakai di `_posts/2026-12-15-claude-team-plan-for-scientists.md` | Dibuat dengan Pillow, biru dan kuning situs, font Inter (Poppins tidak tersedia). Versi pertama (grid 25 seat) diganti agar sesuai gaya artikel lain, lalu teks pil kuning diperbaiki menjadi ANTHROPIC PROGRAM 2026 (bukan nama karangan); nama baru agar cache tidak menahan gambar lama. Logo resmi Anthropic tidak dipakai karena butuh izin tertulis, sisi program ditulis sebagai teks |
