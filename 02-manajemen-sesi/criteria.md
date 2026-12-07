# Kriteria Manajemen Sesi (K8-K14)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K8
**Kontrol:** Menggunakan pengendali sesi untuk proses manajemen sesi

**Verifikasi efektivitas:** Amati siklus sesi sebelum login, setelah login, saat aktivitas, logout, dan akses ulang. Pastikan status sesi konsisten dan tidak dibuat hanya oleh state sisi klien.

**Hasil yang diharapkan dan batas uji:** Server mengelola siklus hidup sesi; logout atau invalidasi benar-benar mengakhiri sesi.

## K9
**Kontrol:** Menggunakan pengendali sesi yang disediakan oleh kerangka kerja aplikasi

**Verifikasi efektivitas:** Uji perilaku sesi pada siklus autentikasi dan logout. Fokus pada hasil: sesi tidak dapat dipalsukan atau dipertahankan setelah invalidasi. Bila perilaku tidak dapat dibedakan secara black-box, nyatakan tidak dapat dipastikan.

**Hasil yang diharapkan dan batas uji:** Pengelolaan sesi berperilaku aman; jangan menyimpulkan penggunaan framework tertentu hanya dari respons eksternal.

## K10
**Kontrol:** Mengatur pembuatan dan keacakan token sesi yang dihasilkan oleh pengendali sesi

**Verifikasi efektivitas:** Buat beberapa sesi uji secara normal dan amati token secara terbatas. Periksa apakah token berubah saat autentikasi/privilege berubah dan tidak tampak berurutan atau mudah ditebak. Jangan mengumpulkan token pengguna lain.

**Hasil yang diharapkan dan batas uji:** Token tidak mudah diprediksi dan diperbarui pada transisi yang memerlukan regenerasi.

## K11
**Kontrol:** Mengatur kondisi dan jangka waktu habis sesi

**Verifikasi efektivitas:** Dengan sesi uji, amati timeout setelah periode tidak aktif yang disetujui dan perilaku saat aktivitas normal. Uji apakah polling/background request memperpanjang sesi tanpa interaksi pengguna bila hal itu relevan.

**Hasil yang diharapkan dan batas uji:** Sesi berakhir sesuai batas idle/absolute yang ditetapkan; request latar belakang tidak menggagalkan tujuan timeout tanpa alasan.

## K12
**Kontrol:** Validasi dan pencantuman session id

**Verifikasi efektivitas:** Uji permintaan tanpa session ID, dengan ID tidak valid, ID kedaluwarsa, dan ID yang dimodifikasi secara terbatas. Pastikan server menolak atau meminta autentikasi ulang.

**Hasil yang diharapkan dan batas uji:** Hanya session ID valid yang diterima; ID tidak valid tidak memberi akses.

## K13
**Kontrol:** Pelindungan terhadap lokasi dan pengiriman token untuk sesi terautentikasi

**Verifikasi efektivitas:** Amati apakah token sesi muncul pada URL, referrer, body/log yang dapat diakses, atau kanal tanpa enkripsi. Periksa atribut cookie dan pengiriman token pada HTTPS.

**Hasil yang diharapkan dan batas uji:** Token tidak bocor melalui URL atau kanal yang tidak aman; cookie dan transmisi melindungi token.

## K14
**Kontrol:** Pelindungan terhadap duplikasi dan mekanisme persetujuan pengguna

**Verifikasi efektivitas:** Dengan akun uji, amati perilaku sesi paralel, login ulang, dan tindakan sensitif yang memerlukan persetujuan. Verifikasi bahwa duplikasi/aksi tidak sah ditangani sesuai tujuan kontrol.

**Hasil yang diharapkan dan batas uji:** Sesi atau tindakan sensitif tidak dapat diduplikasi/disetujui tanpa mekanisme yang semestinya; bila kebijakan perilakunya tidak tersedia, tandai inconclusive.
