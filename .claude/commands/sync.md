---
description: Audit bulanan website dan catatan asisten, dengan tabel usulan yang perlu disetujui
---
1. **Audit:** jalankan `python3 tools/check.py --build`. Periksa data kedaluwarsa (`usd_idr_fallback` di `_config.yml`, hibah, publikasi, anggota), tautan rusak, foto di `assets/img/` yang tidak dirujuk (cari dengan grep nama file di seluruh repo kecuali `.git`), serta catatan usang atau bertentangan di `asisten/`.
2. **Tampilkan tabel usulan:** item | masalah | tindakan | bukti. Minta persetujuan per baris. Jangan mengubah apa pun sebelum disetujui.
3. **Eksekusi:**
   - Catatan usang di `asisten/`: hapus dari file aktif, catat satu baris di `asisten/ARCHIVE_LOG.md`.
   - Penghapusan file situs: hanya yang disetujui. Tidak pernah menyentuh `CNAME`, `LICENSE`, `google1f7dc11973295fd2.html`, halaman tersembunyi (resources, deadlines, apply) dan data-nya.
   - Setelah itu jalankan build dan checker. Bila ada ERROR, batalkan dengan `git`.
4. Perbarui `asisten/STATUS.md` (tanggal sync) dan `asisten/MEMORY.md`, commit `sync YYYY-MM-DD`.
