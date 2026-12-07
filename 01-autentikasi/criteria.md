# Kriteria Autentikasi (K1-K7)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K1
**Kontrol:** Menggunakan manajemen kata sandi untuk proses autentikasi

**Verifikasi efektivitas:** Gunakan akun uji untuk mengubah kata sandi melalui seluruh jalur yang tersedia. Buktikan kata sandi baru dapat digunakan dan kata sandi lama ditolak; ulangi pada jalur login relevan (misalnya web dan API) bila keduanya tersedia.

**Hasil yang diharapkan dan batas uji:** Perubahan kredensial berlaku konsisten; kredensial lama tidak lagi mengautentikasi setelah perubahan sukses. Jangan mengubah akun pihak lain.

## K2
**Kontrol:** Menerapkan verifikasi kata sandi pada sisi server

**Verifikasi efektivitas:** Amati alur login dengan akun uji. Ubah atau hilangkan parameter yang dikirim klien secara aman; pastikan respons klien atau manipulasi field tidak dapat membuat sesi terautentikasi tanpa keputusan server.

**Hasil yang diharapkan dan batas uji:** Hanya server yang dapat menetapkan status autentikasi; manipulasi sisi klien tidak menghasilkan sesi valid.

## K3
**Kontrol:** Mengatur jumlah karakter, kombinasi jenis karakter, dan masa berlaku dari kata sandi

**Verifikasi efektivitas:** Dengan akun uji, uji batas kebijakan kata sandi pada nilai yang disepakati: di bawah batas, tepat pada batas, dan di atas batas. Verifikasi kebijakan kedaluwarsa melalui akun uji yang disiapkan untuk pengujian, bukan dengan menunggu atau mengubah jam produksi.

**Hasil yang diharapkan dan batas uji:** Server menolak kata sandi yang melanggar kebijakan dan menerima yang sesuai; kata sandi kedaluwarsa memicu tindakan yang ditetapkan.

## K4
**Kontrol:** Mengatur jumlah maksimum kesalahan dalam pemasukan kata sandi

**Verifikasi efektivitas:** Dengan satu akun uji dan ambang kecil yang disetujui, lakukan percobaan gagal secara terbatas. Amati apakah percobaan selanjutnya dibatasi dan apakah pembatasan tetap berlaku pada jalur login lain yang termasuk scope.

**Hasil yang diharapkan dan batas uji:** Pembatasan benar-benar aktif setelah ambang; jangan melakukan brute force, spraying, atau pengujian lintas akun.

## K5
**Kontrol:** Mengatur mekanisme pemulihan kata sandi

**Verifikasi efektivitas:** Pada akun uji, jalankan pemulihan end-to-end. Verifikasi bukti kepemilikan kanal/identitas, token atau kode, kedaluwarsa, sekali pakai, invalidasi setelah digunakan, respons untuk akun yang tidak dikenal, dan dampak reset pada kata sandi/sesi lama.

**Hasil yang diharapkan dan batas uji:** Hanya pemohon yang terverifikasi dapat mereset; token terbatas dan sekali pakai; reset benar-benar mengubah kredensial.

## K6
**Kontrol:** Menjaga kerahasiaan kata sandi yang disimpan melalui mekanisme kriptografi.

**Verifikasi efektivitas:** Gunakan hanya database/fixture/akun uji yang secara eksplisit diizinkan. Periksa representasi kredensial dan log terkait untuk memastikan tidak ada plaintext; bila dapat diamati, pastikan penyimpanan berupa password hash dengan salt.

**Hasil yang diharapkan dan batas uji:** Kata sandi tidak dapat dibaca sebagai plaintext dari penyimpanan atau log. Jangan mengekspor data nyata atau mencoba memecahkan hash.

## K7
**Kontrol:** Menggunakan jalur komunikasi yang diamankan untuk proses autentikasi

**Verifikasi efektivitas:** Periksa halaman login, form action, endpoint autentikasi, redirect HTTP→HTTPS, TLS, cookie autentikasi, dan mixed content. Jangan pernah mengirim kredensial nyata melalui HTTP.

**Hasil yang diharapkan dan batas uji:** Kredensial hanya dikirim melalui HTTPS dengan sertifikat valid; sesi dilindungi atribut cookie yang sesuai.
