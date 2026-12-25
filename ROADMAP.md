# Roadmap n8n

Kerjakan setiap modul berurutan. T berarti teori dan cek pemahaman, M mudah, S sedang, H sulit dan P mini project. Setiap proyek dimulai dari kebutuhan pengguna dan kanvas kosong.

## 01 Fundamental — Editor dan eksekusi

- **01-T** Pemicu, node, item, execution dan inspeksi data
- **01-M** Buat kartu satu mahasiswa dari data fiktif
- **01-S** Bentuk label dari dua kolom untuk tiga mahasiswa
- **01-H** Temukan penyebab label kosong pada satu item
- **01-P** Buat daftar peserta lokakarya dengan format seragam dan bukti tiap langkah

## 02 Fundamental — Transformasi data

- **02-T** JSON bertingkat, expression, pemetaan dan Code node dengan JavaScript
- **02-M** Ambil kota dari alamat bertingkat
- **02-S** Hitung subtotal per barang
- **02-H** Tangani angka berbentuk teks dan harga kosong
- **02-P** Ubah data transaksi mentah menjadi ringkasan belanja yang bisa diperiksa

## 03 Dasar — Desain alur

- **03-T** Dekomposisi, kondisi, percabangan, penggabungan dan tanggung jawab node
- **03-M** Pisahkan tiket valid dan tidak valid
- **03-S** Kelompokkan tiket menurut prioritas
- **03-H** Gabungkan hasil tanpa kehilangan ID atau menggandakan tiket
- **03-P** Rancang layanan penyortiran tiket bantuan kampus dari nol

## 04 Menengah — Integrasi HTTP

- **04-T** REST, webhook, autentikasi, status HTTP dan pagination
- **04-M** Baca satu produk dari API uji
- **04-S** Terima permintaan lewat webhook uji
- **04-H** Ambil beberapa halaman dan tangani respons kosong
- **04-P** Bangun layanan pencarian katalog dengan respons untuk produk tak ditemukan

## 05 Menengah — Penyimpanan data

- **05-T** SQL, kunci unik, parameter kueri, upsert dan idempotensi
- **05-M** Simpan satu kontak uji
- **05-S** Perbarui kontak berdasarkan ID
- **05-H** Uji pengiriman ulang tanpa duplikasi
- **05-P** Sinkronkan data pendaftaran seminar ke database uji

## 06 Menengah — Proses bisnis

- **06-T** Jadwal, zona waktu, batch, sub-workflow dan kontrak data
- **06-M** Jalankan rekap sesuai waktu WIB
- **06-S** Pisahkan validasi yang digunakan dua alur
- **06-H** Proses batch dengan sebagian data gagal
- **06-P** Rancang pengingat tagihan simulasi dengan rekap dan daftar pengecualian

## 07 Lanjut — Keandalan

- **07-T** Debugging, batas permintaan, retry terbatas, error workflow dan log
- **07-M** Telusuri satu kegagalan dari riwayat
- **07-S** Bedakan kesalahan permanen dan sementara
- **07-H** Pulihkan proses yang putus tanpa efek ganda
- **07-P** Bangun pemrosesan pesanan tahan gangguan dengan laporan kegagalan

## 08 Lanjut — AI dan keluaran terstruktur

- **08-T** LLM, prompt, skema keluaran, biaya dan evaluasi
- **08-M** Klasifikasikan satu pesan sintetis
- **08-S** Validasi format hasil klasifikasi
- **08-H** Tangani hasil ambigu dengan tinjauan manusia
- **08-P** Buat penyortir email simulasi dan ukur ketepatan pada contoh berlabel

## 09 Lanjut — Agent dan RAG

- **09-T** Tool, memori sesi, embedding, retrieval, sumber dan batas akses
- **09-M** Cari potongan dokumen relevan
- **09-S** Susun jawaban dengan rujukan
- **09-H** Uji pertanyaan tanpa sumber dan isolasi dua pengguna
- **09-P** Bangun asisten SOP dengan akses baca terbatas dan eskalasi ke manusia

## 10 Profesional — Operasional

- **10-T** Deployment uji, Docker, kredensial, monitoring, backup, pemulihan dan kapasitas
- **10-M** Periksa konfigurasi lingkungan uji
- **10-S** Pantau durasi dan kegagalan
- **10-H** Buktikan pemulihan cadangan di lingkungan terisolasi
- **10-P** Siapkan layanan rekap terpantau dengan panduan operasi dan rollback

## 11 Profesional — Portofolio

- **11-T** Analisis kebutuhan klien, batas sistem, biaya, risiko dan serah terima
- **11-M** Tulis kriteria penerimaan dari brief
- **11-S** Bandingkan dua rancangan dengan batas biaya sama
- **11-H** Rancang uji penerimaan dan simulasi gangguan
- **11-P** Proyek akhir mandiri untuk distributor yang perlu menerima pesanan multikanal, mencegah duplikasi dan melacak kegagalan. Serahkan demo, diagram, bukti uji dan panduan operasi
