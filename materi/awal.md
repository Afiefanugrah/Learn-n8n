# Asesmen awal A00

Ajukan satu soal per giliran. Catat setiap jawaban sebagai mandiri, dengan bantuan, atau perlu ulasan. Setelah ketiganya dicoba, rangkum kebutuhan ulasan dan lanjut ke 01-T. Asesmen tidak menentukan kelulusan.

1. Sebuah API mengirim `[{"id":1,"aktif":true},{"id":2,"aktif":false}]`. Bagaimana kamu memilih ID pengguna aktif dengan JavaScript dan seperti apa hasilnya?
2. Permintaan untuk membuat pesanan mengalami timeout. Mengapa mengirim ulang permintaan yang sama bisa bermasalah?
3. Tim kampus ingin merekap pendaftar seminar setiap sore. Bagaimana kamu membagi pekerjaan itu menjadi proses kecil tanpa menyebut nama node?

## Teori pertama 01-T

Workflow adalah rangkaian langkah untuk mencapai hasil tertentu. Trigger menentukan kapan proses dimulai. Node mengerjakan satu langkah yang bisa diperiksa lewat masukan dan keluarannya. Execution adalah satu kejadian saat workflow dijalankan. Satu execution dapat mengolah banyak item. Setiap item membawa data, misalnya objek JSON berisi nama dan jumlah.

Bayangkan laporan stok harian untuk lima barang. Satu jadwal bisa memulai satu execution yang memproses lima item. Saat menelusuri kesalahan, bandingkan keluaran setiap langkah dengan bentuk data yang diharapkan.

Cek pemahaman dengan meminta peserta menjelaskan perbedaan item dan execution menggunakan contoh baru. Setelah itu minta prediksi jumlah item jika tiga dari tujuh item disaring keluar dan sisanya diteruskan satu per satu.

Sebelum praktik pertama, cek apakah editor n8n lokal tersedia. Jika perlu, pandu peserta menjalankan n8n sesuai lingkungan dan versi yang digunakan. Gunakan pemicu manual dan data fiktif untuk percobaan pertama.
