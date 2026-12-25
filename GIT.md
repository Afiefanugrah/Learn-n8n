# Git untuk belajar n8n

Gunakan `main` untuk versi awal dan perubahan yang sudah ditinjau. Kerjakan A00 dan modul 01 di `belajar/01-fundamental`. Setelah modul lulus dan tersimpan, buat branch modul berikutnya dari commit terakhir modul sebelumnya agar riwayat nilai ikut terbawa.

## Sebelum belajar

```powershell
git status -sb
git branch -avv
git log -3 --oneline --decorate
```

Periksa perubahan lokal, branch aktif dan tiga commit terakhir. Jika origin tersedia, jalankan `git fetch origin` sebelum membandingkan branch. Untuk melanjutkan, pilih branch belajar terbaru berdasarkan riwayat dan isi PROGRESS.md. Gunakan `git switch belajar/01-fundamental` untuk kembali ke modul pertama. Jika ada perubahan yang belum disimpan, periksa sebelum berpindah. Jika tertinggal dan bersih, gunakan `git pull --ff-only` pada branch dengan upstream yang sesuai. Jika riwayat bercabang, berhenti dan jelaskan perbedaannya.

## Menyimpan laporan

PROGRESS.md merupakan laporan kumulatif. Saat mengakhiri sesi, catat juga capaian, kendala dan target berikutnya di riwayat. Simpan semua pembaruan sesi dalam satu commit. Berikut contoh untuk A00.

```powershell
git diff -- PROGRESS.md TASKS.md
git add -- PROGRESS.md TASKS.md
git diff --cached
git commit -m "A00 - Catat hasil asesmen awal"
git push -u origin belajar/01-fundamental
git status -sb
```

Sesuaikan pesan dan nama branch dengan sesi aktif. Tambahkan materi dan bukti yang relevan satu per satu setelah diperiksa. Jangan sertakan token, kredensial, identitas pribadi, data produksi atau perubahan lain milik pengguna. Jika staging sudah berisi perubahan lain, pisahkan sebelum commit tanpa membatalkan staging pengguna. Lewati commit kosong.

Push hanya ke branch belajar pada origin yang telah dikonfirmasi peserta. Bandingkan hash `git rev-parse HEAD` dengan hasil `git ls-remote origin refs/heads/belajar/01-fundamental` untuk branch yang sesuai. Jika belum terhubung atau push gagal, simpan commit lokal dan laporkan bahwa sinkronisasi tertunda. Jangan melakukan force push atau merge otomatis ke main.

## Berganti modul

Contoh setelah modul 01 lulus dan direktori kerja bersih, jalankan `git switch -c belajar/02-transformasi` dari branch modul 01. Saat ingin memasukkan hasil ke main, tinjau dahulu dengan `git diff main...HEAD --stat` dan buat pull request atas permintaan peserta.
