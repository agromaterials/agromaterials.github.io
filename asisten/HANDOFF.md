# HANDOFF

Ditulis ulang oleh `/handoff` di akhir setiap sesi.

## Sesi 2026-12-15
- **Sync dijalankan:** `usd_idr_fallback` 18434 (2026-12-15), catatan STATUS dan HANDOFF diringkas, catatan sandbox diperbarui. Hibah berstatus `active` dan catatan WhatsApp menunggu keputusan pemilik.
- **Selesai:** tidak ada perubahan situs di sesi ini selain catatan. Sejak handoff 2026-12-01, `main` hanya bertambah commit otomatis galeri Instagram (19 commit). Checker `--build` 0 error, 17 warning lama. Foto yatim 0 dari 59 file.
- **Pertanyaan terbuka:** catatan "tanpa kontak WhatsApp" di `asisten/MEMORY.md` (2026-12-01) ditulis sebelum pemilik memastikan. Pemilik hanya bertanya "perlu nggak sih" dan belum memilih mempertahankan atau membatalkan catatan itu. Situs tidak terpengaruh.
- **Riwayat:** 22 commit (1 "Initial release", 2 commit kerja, sisanya otomatis Instagram). Tidak dirapikan lagi, karena pemilik belum memintanya sesi ini.
- **Next step:** 1) `/sync` dan perbarui `usd_idr_fallback`, 2) hibah BPDP 2026 di `_data/grants.yml` (menunggu jumlah, status, periode dari pemilik), 3) bagian Industry Partners di Team (menunggu data dan foto asli), 4) putuskan soal catatan WhatsApp.
- **Perlu ditanyakan ke pemilik:** jumlah, status, periode hibah BPDP; nama, gelar, peran, foto asli mitra industri; apakah Bhabinkamtibmas boleh tetap disebut di berita Bimtek cushioning; mempertahankan atau membatalkan catatan WhatsApp.

## Sesi 2026-12-01
- **Selesai:** berita Bimtek Cushioning Jerami (Soppeng, 27 sampai 29 Nov 2026) terbit sebagai post bertanggal 2026-11-30 (`_posts/2026-11-30-bimtek-icare-cushioning-jerami-soppeng.md`) dan masuk 3 berita terbaru di Home. Bahan dari folder Drive medsos (baca saja). Foto materi 1 diganti dengan foto kiriman pemilik. Atas permintaan pemilik ditambah bagian "Latar dan tujuan program" dan "Sekilas isi tiap materi" (EN dan ID) dari caption Instagram seri #01 sampai #06 dan catatan program, setelah draf direview pemilik. Artikel kini sekitar 2.290 kata, 5 foto.
- **Aturan isi (dari paket medsos):** tanpa rincian per hari, praktik tidak disebut, tanpa jumlah peserta, nama koperasi, nama pejabat (selain jabatan), nominal, angka target, atau angka statistik BPS. Lini produksi "sedang disiapkan", klaim produk "dirancang". Mitra CV NAF Trinergi Group.
- **Keputusan:** kerja langsung di `main`, satu branch saja. Riwayat commit dirapikan menjadi "Initial release" dua kali atas permintaan pemilik (2026-11-30), dengan konfirmasi ganda. Cadangan riwayat lama hanya ada di sandbox sesi (bisa hilang).
- **File disentuh:** `_posts/2026-11-30-...md`, `_data/news.yml`, `assets/img/blog/bimtek-cushioning-*.webp`, `asisten/*`.
- **Hasil cek:** checker `--build` 0 error, 17 warning lama. Foto yatim 0 dari 59 file. Riwayat 6 commit sejak "Initial release", belum dirapikan lagi.
- **Next step:** 1) cek tab Actions untuk deploy Pages dan minta pemilik reload sekali di Safari, 2) isi hibah BPDP 2026 di `_data/grants.yml` setelah pemilik memberi jumlah, status, periode, 3) bagian Industry Partners di Team (data dan foto asli dua orang Gross Nusa Tech), 4) `/sync` akhir bulan (belum pernah dijalankan) dan perbarui `usd_idr_fallback`.
- **Perlu ditanyakan ke pemilik:** jumlah, status, periode hibah BPDP; nama, gelar, peran, foto asli mitra industri; apakah Bhabinkamtibmas boleh tetap disebut di berita Bimtek cushioning.

## Sesi 2026-11-30
- Setup asisten (folder `asisten/`, perintah di `.claude/commands/`, `exclude:` dan pemeriksaan di checker) digabung ke `main`. Detail lama dipindah ke arsip pada sync 2026-12-15.
