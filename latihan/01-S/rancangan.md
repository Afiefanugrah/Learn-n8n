# Rancangan peserta

Rancangan awal peserta — Siapkan data mahasiswa → pisahkan item → gabungkan NIM dan nama per mahasiswa dalam format label. Target transformasi 3 item masuk dan 3 item keluar.

Data awal berupa satu item dengan array mahasiswa berisi tiga objek. Split Out akan memisahkan array sebelum pembentukan label.

| Proses | Input | Tanggung jawab | Node pilihan dan alasan | Output dan tujuan berikutnya |
|---|---|---|---|---|
| Mulai | Klik | Jalankan saat diminta | Manual Trigger | Satu item kosong |
| Siapkan | Item kosong | Isi daftar mahasiswa | Edit Fields untuk menyusun data uji | Satu item berisi array mahasiswa |
| Pisahkan | Array mahasiswa | Pertahankan pasangan NIM dan nama | Split Out pada mahasiswa | Satu item per mahasiswa |
| Format | NIM dan nama tiap item | Gabungkan dengan pemisah | Edit Fields dengan ekspresi dinamis | Satu properti label per item |

| Skenario | Data uji | Harapan | Hasil aktual | Bukti |
|---|---|---|---|---|
| Data awal | Rina, Andi, Siti | NIM 001, 002, 010 | Satu item, NIM 001, 002, 003 | JSON peserta, NIM Siti perlu disesuaikan |
| Split Out | Array mahasiswa | Tiga item terpisah | Sesuai | JSON peserta memuat 001 Rina, 002 Andi, 010 Siti |
| Edit Fields | Tiga mahasiswa | Satu properti label per item | Nilai tepat, nama properti Label | 001 - Rina, 002 - Andi, 010 - Siti |
| Perubahan nama | Andi menjadi Bima | Nama pada label ikut berubah | Sesuai laporan peserta | Peserta mengonfirmasi Bima muncul di keluaran |
| Penambahan data | Dewi, NIM 011 | Empat item | Empat nilai tepat, key masih Label | Item terakhir `{"Label":"011 - Dewi"}` |
| Koreksi kapitalisasi | Item Dewi | Properti label | Sesuai | `{"label":"011 - Dewi"}` |

## Refleksi peserta

Split Out memisahkan setiap objek dalam array mahasiswa menjadi satu item. Karena aturan label tidak memakai indeks tetap, cukup tambahkan Dewi ke array sumber. Ekspresi yang sama memproses NIM dan nama pada setiap item.
