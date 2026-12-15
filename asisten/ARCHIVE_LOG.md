# ARCHIVE_LOG

Catat satu baris untuk setiap hal yang dihapus atau diarsipkan, setelah disetujui pemilik.

| Tanggal | Yang dihapus | Alasan | Bukti tidak terpakai |
|---|---|---|---|
| 2026-11-30 | Riwayat 18 commit, digabung jadi satu commit "Initial release" (`4278d2d`) | Permintaan pemilik lewat `/handoff`, dua konfirmasi | Isi file identik (git diff kosong). Cadangan lokal di sandbox sesi, tidak di-push |
| 2026-12-01 | Post `2026-11-05-welcome-to-atim-arg.md` ("Welcome to the Agromaterials Research Group") dan item berita peluncuran situs di `_data/news.yml` | Permintaan pemilik | Satu-satunya rujukan ke post itu adalah item berita tersebut (sudah dihapus); checker 0 error. Tidak ada foto yang ikut hilang (sampul memakai logo) |
| 2026-12-15 | `STATUS.md` "Data updated 2026-11-10" dan butir 3, 3a, 3b, 3d dalam bentuk panjang | Sync, sudah selesai atau dobel dengan catatan lain | Diringkas, aturan yang masih berlaku dipertahankan (foto, caption, lisensi kartu ke-3, ranking dari pemilik, urutan ikon profil) |
| 2026-12-15 | `HANDOFF.md` sesi 2026-11-30 (6 butir rinci) | Sync, sudah usang | Diringkas jadi satu baris, `INGEST_LOG`, `MEMORY`, dan `STATUS` memuat sisanya |
| 2026-12-15 | `_config.yml` `usd_idr_fallback` 18100 (2026-11-06) | Diganti 18434 (2026-12-15, open.er-api) | Kurs diambil dari open.er-api pada 2026-12-15 |
