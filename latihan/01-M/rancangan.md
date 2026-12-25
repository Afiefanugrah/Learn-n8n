# Rancangan peserta

## Ide peserta

Isi nama Rina dan jurusan Informatika. Buat NIM otomatis dari nomor terakhir dengan tiga digit. Target satu item untuk Rina dengan NIM "001".

## Saran mentor untuk 01-M

Mulai manual → isi tiga properti dalam satu langkah → periksa satu item keluaran. Gunakan NIM teks tetap. Jika nol awal hilang, periksa tipe data. Simpan ide penomoran otomatis untuk latihan penyimpanan data dan keunikan nomor.

| Proses | Input | Tanggung jawab | Node pilihan dan alasan | Output dan tujuan berikutnya |
|---|---|---|---|---|
| Mulai | Klik manual | Memulai workflow | Manual Trigger | Satu item kosong ke Edit Fields |
| Isi kartu | Satu item kosong | Menetapkan tiga properti teks | Edit Fields | Satu kartu mahasiswa |

| Skenario | Data uji | Harapan | Hasil aktual | Bukti |
|---|---|---|---|---|
| Normal | NIM 001 | Tiga properti teks, satu item | Sesuai | Output peserta `[{"nim":"001","nama":"Rina","jurusan":"Informatika"}]` |
| Nol di depan | NIM 010 | Tiga digit tetap utuh, data lain tetap | Sesuai | Output peserta `[{"nim":"010","nama":"Rina","jurusan":"Informatika"}]` |

## Refleksi peserta

Manual Trigger menghasilkan satu item kosong. Edit Fields mengisi tiga properti sehingga keluarannya tetap satu item. Peserta mengenali NIM sebagai pengenal dan membedakannya dari angka untuk perhitungan.

Catatan mentor — Number("010") menghasilkan 10. String mempertahankan tiga digit. Keunikan NIM perlu diperiksa terpisah.
