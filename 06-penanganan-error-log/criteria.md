# Kriteria Penanganan Error dan Log (K31-K37)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K31
**Kontrol:** Mengatur konten pesan yang ditampilkan ketika terjadi kesalahan

**Verifikasi efektivitas:** Picu kesalahan validasi dan kondisi gagal yang aman melalui input uji. Amati pesan yang diterima pengguna.

**Hasil yang diharapkan dan batas uji:** Pesan membantu pengguna tanpa membocorkan stack trace, query, path, rahasia, atau detail internal.

## K32
**Kontrol:** Menggunakan metode penanganan eror untuk mencegah kesalahan terprediksi dan tidak terduga serta menangani seluruh pengecualian yang tidak ditangani

**Verifikasi efektivitas:** Uji kondisi error yang dapat dipicu secara aman: input invalid, resource tidak tersedia, dan sesi kedaluwarsa. Amati apakah aplikasi tetap terkendali dan tidak menampilkan exception mentah.

**Hasil yang diharapkan dan batas uji:** Aplikasi gagal secara terkendali, tidak crash atau membocorkan detail sensitif; pengecualian ditangani.

## K33
**Kontrol:** Tidak mencantumkan informasi yang dikecualikan dalam pencatatan log

**Verifikasi efektivitas:** Gunakan akun/data sintetis dan minta pemilik sistem menunjukkan log terkait transaksi uji. Periksa apakah password, token, data pribadi/terbatas, atau rahasia tercatat.

**Hasil yang diharapkan dan batas uji:** Log tidak menyimpan informasi yang dikecualikan atau rahasia dalam bentuk yang dapat dibaca.

## K34
**Kontrol:** Mengatur cakupan log yang dicatat untuk mendukung upaya penyelidikan ketika terjadi insiden

**Verifikasi efektivitas:** Lakukan satu aktivitas uji yang dapat dilacak dan verifikasi log merekam aktor, waktu, aksi, objek, hasil, dan korelasi yang diperlukan.

**Hasil yang diharapkan dan batas uji:** Peristiwa penting dapat direkonstruksi dari log dengan konteks memadai tanpa mencatat data berlebihan.

## K35
**Kontrol:** Mengatur pelindungan log aplikasi dari akses dan modifikasi yang tidak sah

**Verifikasi efektivitas:** Dengan akun uji non-operator, coba akses antarmuka/log yang terekspos secara normal. Minta operator menunjukkan hasil uji akses dan integritas log; jangan mengubah log.

**Hasil yang diharapkan dan batas uji:** Pengguna tanpa hak tidak dapat membaca atau mengubah log; perubahan tidak sah dapat dideteksi.

## K36
**Kontrol:** Melakukan enkripsi pada data yang disimpan untuk mencegah injeksi log

**Verifikasi efektivitas:** Gunakan input log uji berupa karakter kontrol/newline dan penanda benign. Periksa apakah log tetap terstruktur dan data tidak dapat memalsukan entri lain; verifikasi enkripsi at-rest melalui bukti runtime/penyimpanan yang diizinkan.

**Hasil yang diharapkan dan batas uji:** Input tidak dapat menyisipkan entri log palsu; data log terlindungi saat disimpan. Catat terpisah jika enkripsi at-rest tidak dapat dibuktikan.

## K37
**Kontrol:** Melakukan sinkronisasi sumber waktu sesuai dengan zona waktu dan waktu yang benar

**Verifikasi efektivitas:** Lakukan aktivitas uji bertimestamp dan bandingkan waktu aplikasi, log, dan sumber waktu resmi yang digunakan organisasi.

**Hasil yang diharapkan dan batas uji:** Timestamp konsisten, zona waktu jelas, dan selisih berada dalam toleransi yang ditetapkan.
