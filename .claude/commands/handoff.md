---
description: Tutup sesi: tulis serah terima, perbarui catatan, tawarkan pembersihan data
---
**A. Serah terima**
1. Jalankan `python3 tools/check.py --build`. Bila ada ERROR, perbaiki atau laporkan sebelum lanjut.
2. Tulis ulang `asisten/HANDOFF.md` (selesai, belum selesai, keputusan dan alasannya, file yang disentuh, next step berurutan, pertanyaan untuk pemilik).
3. Perbarui `asisten/STATUS.md` (Open items, tanggal update). Tambahkan fakta awet baru ke `asisten/MEMORY.md`. Pastikan foto baru tercatat di `asisten/INGEST_LOG.md`.
4. Commit `handoff YYYY-MM-DD` bersama pekerjaan sesi, push ke `main`.

**B. Pembersihan (opsional, selalu dengan konfirmasi)**
Tawarkan satu kali, jangan jalankan sendiri.
1. Cari yang benar-benar tidak terpakai: foto di `assets/img/` yang tidak dirujuk di mana pun (grep nama file di seluruh repo kecuali `.git`), catatan usang di `asisten/`, file sementara. Tampilkan tabel: file | alasan | bukti.
2. Pemilik menyetujui per baris. Tidak pernah menyentuh `CNAME`, `LICENSE`, `google1f7dc11973295fd2.html`, halaman tersembunyi (resources, deadlines, apply) dan data-nya, atau apa pun yang masih dirujuk.
3. Hapus yang disetujui dengan `git rm`, catat di `asisten/ARCHIVE_LOG.md`, jalankan build dan checker. Bila ada ERROR, batalkan dengan `git`.

**Pengingat riwayat (setelah B, satu kali per sesi)**
Tanyakan singkat: "Mau sekalian merapikan riwayat commit jadi satu 'Initial release'? Default: tidak." Sebutkan jumlah commit sekarang (`git rev-list --count HEAD`). Jawaban selain "ya" yang jelas, atau tidak ada jawaban, berarti tidak: lewati bagian C dan jangan menanyakannya lagi di sesi yang sama.

**C. Merapikan riwayat menjadi "Initial release" (hanya bila pemilik memintanya sesi ini)**
1. Tampilkan jumlah commit yang akan hilang dan hash HEAD sekarang.
2. Buat cadangan lokal di luar repo: `git bundle create <scratchpad>/backup-YYYY-MM-DD.bundle --all`. Jangan di-push dan jangan masuk repo.
3. Minta konfirmasi pemilik (konfirmasi pertama).
4. Buat commit tunggal "Initial release" dengan pohon file yang sama (`git commit-tree HEAD^{tree}`), lalu pastikan `git diff` terhadap HEAD lama kosong.
5. Minta konfirmasi kedua, terpisah, sebelum force-push (`--force-with-lease`) ke branch yang disebut pemilik. Tanpa konfirmasi itu, berhenti.
6. Laporkan hasil, lalu perbarui `asisten/ARCHIVE_LOG.md` dan `CLAUDE.md` bagian riwayat.
