# Kriteria Keamanan API dan Web (K64-K70)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K64
**Kontrol:** Melakukan konfigurasi layanan web

**Verifikasi efektivitas:** Uji perilaku layanan web yang terlihat: metode HTTP, header keamanan, error handling, directory listing, dan endpoint yang tidak semestinya terekspos.

**Hasil yang diharapkan dan batas uji:** Layanan web hanya mengekspos fungsi yang diperlukan dan merespons dengan konfigurasi aman.

## K65
**Kontrol:** Memverifikasi uniform resource identifier Application programming interface tidak menampilkan informasi yang berpotensi sebagai celah keamanan

**Verifikasi efektivitas:** Periksa URI, query string, path, redirect, dan error response untuk token, kredensial, identifier sensitif, atau detail internal.

**Hasil yang diharapkan dan batas uji:** URI dan respons tidak membocorkan rahasia atau informasi internal yang memudahkan serangan.

## K66
**Kontrol:** Membuat keputusan otorisasi

**Verifikasi efektivitas:** Uji endpoint API dengan akun/peran uji berbeda, termasuk akses objek milik akun lain yang disiapkan khusus.

**Hasil yang diharapkan dan batas uji:** Keputusan otorisasi ditegakkan server pada setiap endpoint dan objek; tidak ada akses lintas hak.

## K67
**Kontrol:** Menampilkan metode RESTful hypertext transfer protocol apabila input pengguna dinyatakan valid

**Verifikasi efektivitas:** Uji metode HTTP yang relevan dengan input valid dan tidak valid pada endpoint uji. Periksa apakah metode/aksi hanya tersedia saat prasyarat input terpenuhi.

**Hasil yang diharapkan dan batas uji:** Metode yang mengubah state tidak berjalan ketika input invalid; metode tak didukung ditolak.

## K68
**Kontrol:** Menggunakan validasi skema dan verifikasi sebelum menerima input

**Verifikasi efektivitas:** Kirim body API dengan skema valid, field hilang, tipe salah, field tambahan, dan nilai batas pada data uji.

**Hasil yang diharapkan dan batas uji:** Server memvalidasi skema dan menolak payload yang tidak sesuai sebelum memprosesnya.

## K69
**Kontrol:** Menggunakan metode pelindungan layanan berbasis web

**Verifikasi efektivitas:** Verifikasi kontrol web yang relevan melalui perilaku: security headers, proteksi CSRF/CORS, rate limiting yang aman, dan penanganan request lintas origin sesuai fungsi.

**Hasil yang diharapkan dan batas uji:** Kontrol web memberikan perlindungan nyata pada jalur yang diuji; catat tiap mekanisme dan batas cakupan.

## K70
**Kontrol:** Menerapkan kontrol anti otomatisasi

**Verifikasi efektivitas:** Uji secara terbatas apakah endpoint sensitif membatasi otomatisasi yang tidak sah, menggunakan beberapa request uji berjarak.

**Hasil yang diharapkan dan batas uji:** Kontrol membedakan pola otomatis yang tidak sah dan penggunaan normal; tidak perlu menghasilkan beban tinggi.
