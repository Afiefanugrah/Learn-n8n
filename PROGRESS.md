# Progres belajar

## Posisi terakhir

- ID berikutnya — 01-H
- Langkah berikutnya — Verifikasi sinkronisasi branch belajar sebelum latihan 01-H.
- Pertanyaan tertunda — Apa hasil git status -sb setelah push?
- Materi dikuasai — Filter dan map, risiko pesanan ganda saat retry setelah timeout, pasangan NIM dan ID seminar sebagai kunci duplikasi.
- Kelemahan — Perlu membedakan duplikasi data dari kerusakan database dan memahami batas retry.
- Nilai dan bukti — A00 selesai dengan bantuan. [01-M](latihan/01-M/rancangan.md) lulus 85/100. [01-S](latihan/01-S/rancangan.md) lulus 100/100 dengan pendampingan pada Split Out.
- Petunjuk terakhir — Gunakan nim dan nama langsung dari $json tanpa indeks. Keluarkan hanya label.

## Pengulangan

| Konsep | Jatuh tempo WIB | Hasil terakhir | Jadwal berikutnya |
|---|---|---|---|

## Riwayat kronologis

| Tanggal WIB | ID dan upaya | Materi, respons dan bukti | Nilai per aspek dan total | Umpan balik, petunjuk dan tindak lanjut |
|---|---|---|---|---|
| 2026-12-25 | A00 soal 1 | Seleksi ID pengguna aktif, menunggu jawaban | Belum dinilai | Belum ada petunjuk |
| 2026-12-25 | A00 soal 1 upaya 1 | users.map(user => user.id) menghasilkan [1, 2] | Perlu ulasan | Cek status sebelum mengambil ID. Tunggu revisi. |
| 2026-12-25 | A00 soal 1 upaya 2 | semuaIdAktif berisi [1], console.log(idAktif) memicu ReferenceError | Dengan bantuan | Tunggu koreksi baris terakhir. |
| 2026-12-25 | A00 soal 1 upaya 3 | console.log(semuaIdAktif) mencetak [1] tanpa error | Selesai dengan bantuan | Lanjut soal 2 tentang timeout API. |
| 2026-12-25 | A00 soal 2 upaya 1 | Usul cek penyebab, retry saat gangguan jaringan dan beri tahu pelanggan saat server mati | Perlu ulasan | Pertimbangkan respons hilang setelah pesanan tersimpan. |
| 2026-12-25 | A00 soal 2 upaya 2 | Mengenali duplikasi, risiko tagihan atau pengiriman berlebih dan kerugian toko | Selesai dengan bantuan | Luruskan dampak duplikasi dan batas retry. Lanjut soal 3. |
| 2026-12-25 | A00 soal 3 upaya 1 | Memilih NIM sebagai pengenal, nama teks, jurusan enum dan tanggal date | Sebagian benar | Belum menyusun urutan proses. Uji aturan NIM berulang lintas hari. |
| 2026-12-25 | A00 soal 3 upaya 2 | Mempertahankan pendaftaran pertama, mengusulkan cek tiga kolom dan formulir tanpa NIM | Sebagian benar | Perjelas sumber NIM dan gunakan NIM sebagai kunci rekap tanpa menghapus data asli. |
| 2026-12-25 | A00 soal 3 upaya 3 | Memilih NIM saja dan mempertahankan entri pertama meski nama atau jurusan berbeda | Aturan duplikasi benar dengan bantuan | Usul menghapus entri baru. Disarankan mengecualikannya dari laporan saja. Tunggu alur lengkap. |
| 2026-12-25 | A00 soal 3 upaya 4 | Menghubungkan siswa dan seminar lewat tabel kehadiran | Relasi tepat, alur belum lengkap | Bedakan pendaftaran dan kehadiran. Minta proses pertama sebelum rekap dan pengiriman ke Telegram. |
| 2026-12-25 | A00 soal 3 upaya 5 | Jadwal 17.00 WIB memicu pembacaan Google Sheets | Pemicu dan sumber tepat | Lanjut menentukan kondisi penyaringan seminar. |
| 2026-12-25 | A00 soal 3 upaya 6 | Memilih ID seminar 1 | Kondisi tepat | Baris yang lolos milik Budi, Andi dan Rina. Lanjut urutan pemeriksaan NIM dan tanggal. |
| 2026-12-25 | A00 soal 3 upaya 7 | Memilih A lalu B tanpa alasan | Perlu ulasan | Periksa apakah riwayat Budi masih tersedia untuk B. |
| 2026-12-25 | A00 soal 3 upaya 8 | Membedakan seminar dengan ID, tetapi mensyaratkan tanggal sama untuk duplikasi | Perlu ulasan | Uji B lalu A dengan pendaftaran lintas hari. |
| 2026-12-25 | A00 soal 3 upaya 9 | Mengoreksi asumsi pendaftaran satu hari dan memilih pasangan NIM dan ID seminar | Kunci tepat | Tunggu daftar pendaftar baru 25 Desember. |
| 2026-12-25 | A00 soal 3 refleksi | Menjelaskan pemecahan proses, pengujian dan perbaikan alur data | Prinsip dipahami, simulasi belum dijawab | Pisahkan tugas sampai input, tanggung jawab dan output jelas. Tunggu nama dan jumlah pendaftar baru. |
| 2026-12-25 | A00 soal 3 upaya 10 | Input 4, setelah deduplikasi 1 (Budi), setelah filter 2 (Andi dan Rina) | Hasil akhir benar, output antara perlu koreksi | Bedakan baris yang dikeluarkan dan yang diteruskan. |
| 2026-12-25 | A00 soal 3 klarifikasi | Peserta menjelaskan total setelah deduplikasi 3 item, satu item adalah duplikat | Simulasi benar, 4 → 3 → 2 | Lanjut rekap per jurusan. |
| 2026-12-25 | A00 soal 3 rekap | Memilih data A karena sudah unik dan mencakup semua tanggal pendaftaran | Benar secara mandiri | Lanjut pembagian tugas cabang. |
| 2026-12-25 | A00 soal 3 percabangan | A seluruh pendaftar dan per jurusan, B hari ini dengan rincian jurusan opsional | Pembagian tepat | Perjelas agregasi, lalu susun satu pesan Telegram. |
| 2026-12-25 | A00 soal 3 akhir | Usul menggabungkan dua hasil ke array dan memilih data laporan | Dengan bantuan | Mentor menjelaskan satu item pesan Telegram. Rancangan konseptual, belum diuji. |
| 2026-12-25 | 01-T | Teori trigger, node, execution dan item dengan contoh inventaris | Belum dinilai | Tunggu contoh peserta. |
| 2026-12-25 | 01-T upaya 1 | Memahami satu kali eksekusi dan pemeriksaan seluruh input filter stok | Sebagian benar | Perjelas satuan data dan prediksi keluaran pada contoh absensi. |
| 2026-12-25 | 01-T absensi | 1 execution, 7 masuk dan diperiksa, 3 tidak lolos, 4 keluar | 5 dari 5 angka tepat | Penjelasan satu item belum diberikan. Lanjut contoh JSON. |
| 2026-12-25 | 01-T JSON | Menghubungkan tiga properti dengan satu record dan NIM lintas tabel | Analogi record tepat, alasan teknis perlu diperjelas | Uji dua baris dengan NIM sama. |
| 2026-12-25 | 01-T.4 | Menjawab 2 item dan mengusulkan tabel mahasiswa, seminar, kehadiran | Jumlah benar, masih mengelompokkan kolom sebagai item | Latih membaca baris kedua dari tabel kehadiran. |
| 2026-12-25 | 01-T.4 JSON | Mengisi nim "002", id_seminar 1, hadir true | Struktur dan tipe benar, ketiga nilai belum sesuai | Tunggu revisi item kedua. |
| 2026-12-25 | 01-T.4 klarifikasi | Peserta mengira boleh membuat contoh bebas | Contoh JSON valid. Pemetaan dari sumber belum diuji | Tampilkan baris sumber langsung di soal. |
| 2026-12-25 | 01-T.4 data terikat | JSON sama persis dengan sumber, termasuk tipe dan nol awal | Teori selesai | Lanjut praktik 01-M. |
| 2026-12-25 | 01-M | Kartu mahasiswa, satu item dengan tiga kolom. Uji juga NIM "010". | Belum dinilai | Tunggu rancangan sebelum membuka editor. |
| 2026-12-25 | 01-M rancangan | Peserta mengusulkan NIM otomatis dan langkah terpisah untuk nama dan jurusan | Target keluaran benar, praktik belum diuji | Pisahkan pemicu dari pengisian data. Tunda penomoran otomatis. |
| 2026-12-25 | 01-M editor | Peserta mengonfirmasi dashboard terbuka | Menunggu hasil uji | Buat workflow 01-M Kartu Mahasiswa dan uji Manual Trigger saja. |
| 2026-12-25 | 01-M pemicu | Peserta melaporkan output Manual Trigger berupa [{}] | Sesuai, satu item kosong | Lanjut Edit Fields, uji NIM "001". |
| 2026-12-25 | 01-M uji 1 | JSON peserta cocok dengan satu kartu Rina, NIM "001", Informatika | Fungsi 30/30, total tertunda | Uji "010" lalu refleksi. |
| 2026-12-25 | 01-M uji 2 | Satu item, hanya NIM berubah menjadi "010". Kedua output tercatat di latihan/01-M/rancangan.md | Fungsi 30/30, pengujian 20/20 | Tunggu refleksi sebelum nilai akhir. |
| 2026-12-25 | 01-M refleksi | Menjelaskan satu item kosong menjadi satu item dengan tiga properti | Alur benar, rancangan 20/20 | Tunggu alasan penggunaan String untuk NIM. |
| 2026-12-25 | 01-M akhir | NIM dikenali sebagai identitas. Belum memprediksi hilangnya nol awal atau menjelaskan hasil perubahan 001 ke 010. | Pemahaman 10/20, rancangan 20/20, fungsi 30/30, pengujian 20/20, refleksi 5/10. Lulus 85/100 | Mentor memverifikasi Number("010") menghasilkan 10. Bedakan format dan keunikan. Lanjut 01-S. |
| 2026-12-25 | Git 01-M | Peserta menjalankan git status. Ekspor workflow.json belum dilacak dan .gitignore berubah | Praktik berjalan | Tunggu hasil staging selektif. |
| 2026-12-25 | Git 01-M staging | git diff --cached --name-status menunjukkan hanya latihan/01-M/workflow.json | Staging selektif berhasil | Tunggu commit peserta. |
| 2026-12-25 | Git 01-M commit | ebd2f3d menambahkan workflow.json saja. Hash HEAD dan branch GitHub cocok | Terverifikasi | Baca git log dan bedakan perubahan lokal dari commit. |
| 2026-12-25 | Git 01-M log | Peserta menampilkan tiga commit. Branch belajar dua commit di depan main. | Perintah berhasil | Prediksi posisi penanda setelah commit lokal tanpa push. |
| 2026-12-25 | Git 01-M | Branch sempat ahead 1 lalu sejajar dengan origin di 698a217. Commit mencakup PROGRESS.md dan .gitignore. | Sinkron menurut referensi lokal | Cek git diff --cached --stat sebelum commit. |
| 2026-12-25 | 01-S | Label dari 001 Rina, 002 Andi dan 010 Siti. Satu label per item. | Menunggu rancangan | Jaga nol awal dan jumlah item. |
| 2026-12-26 | 01-S rancangan | Siapkan, pisahkan, bentuk label. Prediksi 3 → 3 tepat untuk transformasi. | Belum diuji | Perjelas bentuk awal dan sertakan pemicu manual. |
| 2026-12-26 | 01-S persiapan | Peserta melaporkan sudah memasukkan nama di 01-S | Output belum diperiksa | Cek jumlah item sebelum memilih Split Out. |
| 2026-12-26 | 01-S data awal | Satu item berisi array tiga mahasiswa | Struktur benar, NIM Siti 003 seharusnya 010 | Tunggu output Split Out. |
| 2026-12-26 | 01-S Split Out | Mencoba membuat Label memakai indeks 0 hingga 2 di Split Out | Belum sesuai, output belum diperiksa | Pisahkan tugas pemecahan array dan pemformatan label. |
| 2026-12-26 | 01-S indeks | Peserta menanyakan akses indeks 1 dan 2 | Klarifikasi | Indeks memilih satu mahasiswa sebelum pemisahan. Split Out memproses seluruh array dan menjaga pasangan NIM dan nama. Tunggu output. |
| 2026-12-26 | 01-S uji Split Out | Node mencari field bernama 001 Rina | Belum berhasil | Ganti isi Fields To Split Out ke teks tetap mahasiswa dan jalankan ulang. Tunggu output. |
| 2026-12-26 | 01-S uji kedua | Ekspresi dibaca utuh sebagai nama field | Belum berhasil | Hapus seluruh isi kotak, ketik mahasiswa saja, lalu uji ulang. |
| 2026-12-26 | 01-S Split Out berhasil | JSON peserta berisi 001 Rina, 002 Andi, 010 Siti | Tiga item sesuai | Lanjut Edit Fields untuk label. |
| 2026-12-26 | 01-S label | Peserta menjelaskan Name dan Value. Tiga nilai label tepat. | Kapitalisasi perlu koreksi, sifat dinamis belum diuji | Uji perubahan data sumber. |
| 2026-12-26 | 01-S uji dinamis | Peserta melaporkan perubahan Andi menjadi Bima diteruskan ke hasil akhir | Uji nama berhasil menurut peserta | Konfirmasi nama properti huruf kecil. |
| 2026-12-26 | 01-S empat item | JSON menunjukkan 001 Rina, 002 Bima, 010 Siti, 011 Dewi | Empat nilai benar, key masih Label | Periksa Name pada node terakhir dan uji ulang. |
| 2026-12-26 | 01-S refleksi | Menjelaskan Split Out dan pemrosesan tanpa indeks tetap dengan benar | Pemahaman 20/20, rancangan 20/20, pengujian 20/20, refleksi 10/10. Fungsi dan total menunggu hasil terbaru. | Pendampingan saat konfigurasi Split Out. Minta item Dewi saja. |
| 2026-12-26 | 01-S akhir | Peserta mengirim {"label":"011 - Dewi"} sesuai spesifikasi | Pemahaman 20, rancangan 20, fungsi 30, pengujian 20, refleksi 10. Lulus 100/100 | Kuat pada transformasi dinamis. Periksa kapitalisasi sejak uji pertama. Ekspor dan Git tertunda. |
| 2026-12-26 | 01-S ekspor | workflow.json valid, empat node terhubung, empat mahasiswa dan ekspresi label sesuai | Pemeriksaan berkas tanpa eksekusi ulang | Ada baris pemetaan kosong tambahan. Lanjut git diff. |
| 2026-12-26 | Git 01-S | Peserta mengirim diff TASKS.md dan ringkasan dua file terlacak | Sesuai | Bandingkan perubahan lokal dan staging. |
| 2026-12-26 | Git 01-S staging | Empat file siap di-commit. Diff biasa kosong sebelum catatan ini ditambahkan. | Staging terverifikasi | Jalankan git add PROGRESS.md lagi agar catatan terbaru ikut tersimpan. |
| 2026-12-26 | Git 01-S commit | Commit 86e9d3c memuat empat berkas. Status ahead 1 dan PROGRESS.md masih berubah. | Commit lokal berhasil | Simpan catatan tersisa dalam commit dokumentasi, lalu push kedua commit. |
