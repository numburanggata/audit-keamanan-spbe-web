# Kriteria Keamanan Konfigurasi (K71-K75)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K71
**Kontrol:** Mengonfigurasi server sesuai rekomendasi server aplikasi dan kerangka kerja aplikasi yang digunakan

**Verifikasi efektivitas:** Uji perilaku layanan berjalan terhadap konfigurasi yang tampak dari luar: versi/banner yang terekspos, metode tak perlu, directory listing, default page, dan endpoint diagnostik.

**Hasil yang diharapkan dan batas uji:** Konfigurasi runtime tidak mengekspos fungsi/fitur yang tidak diperlukan; konfigurasi internal yang tidak terlihat memerlukan bukti tambahan.

## K72
**Kontrol:** Mendokumentasi, menyalin konfigurasi, dan semua dependensi

**Verifikasi efektivitas:** Verifikasi hasil operasional yang dapat diuji: pemulihan konfigurasi/backup pada lingkungan uji dan kemampuan aplikasi berjalan dengan dependensi yang diketahui. Jangan menganggap dokumen ada sebagai efektivitas.

**Hasil yang diharapkan dan batas uji:** Konfigurasi dan dependensi dapat dipulihkan/dioperasikan secara konsisten; dokumentasi saja tidak membuktikan hasil.

## K73
**Kontrol:** Menghapus fitur, dokumentasi, sampel, dan konfigurasi yang tidak diperlukan

**Verifikasi efektivitas:** Lakukan enumerasi pasif/rendah terhadap halaman default, sample app, dokumentasi, endpoint debug, dan fitur yang terekspos.

**Hasil yang diharapkan dan batas uji:** Fitur/sampel/konfigurasi tak diperlukan tidak tersedia pada layanan berjalan.

## K74
**Kontrol:** Memvalidasi integritas aset jika aset aplikasi diakses secara eksternal

**Verifikasi efektivitas:** Periksa pemuatan aset eksternal dan mekanisme integritas (misalnya SRI atau verifikasi setara). Uji kegagalan integritas hanya pada lingkungan uji yang disetujui.

**Hasil yang diharapkan dan batas uji:** Aset eksternal diverifikasi integritasnya dan aset yang berubah/tidak valid tidak digunakan.

## K75
**Kontrol:** Menggunakan respons aplikasi dan konten yang aman

**Verifikasi efektivitas:** Amati respons pada kondisi normal dan error: header, tipe konten, cache, informasi internal, encoding, dan konten yang dirender.

**Hasil yang diharapkan dan batas uji:** Respons dan konten tidak membocorkan informasi sensitif atau membuka interpretasi konten yang tidak aman.
