# Kriteria Proteksi Data (K38-K44)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K38
**Kontrol:** Melakukan identifikasi dan penyimpanan salinan informasi yang dikecualikan

**Verifikasi efektivitas:** Gunakan data sintetis berlabel dan telusuri salinan/ekspor/cache yang dihasilkan melalui fungsi normal. Verifikasi salinan hanya berada di lokasi yang diizinkan dan tetap terlindungi.

**Hasil yang diharapkan dan batas uji:** Salinan data terbatas teridentifikasi dan tidak muncul di lokasi/fitur yang tidak berhak.

## K39
**Kontrol:** Melakukan pelindungan dari akses yang tidak sah terhadap informasi yang dikecualikan yang disimpan sementara dalam aplikasi

**Verifikasi efektivitas:** Dengan akun uji berhak dan tidak berhak, uji akses data terbatas yang berada di cache, draft, session state, atau penyimpanan sementara.

**Hasil yang diharapkan dan batas uji:** Data sementara tidak dapat diakses oleh pengguna/sesi yang tidak berwenang dan dibersihkan sesuai siklusnya.

## K40
**Kontrol:** Melakukan Pertukaran, Penghapusan dan audit informasi yang dikecualikan

**Verifikasi efektivitas:** Pada data sintetis, jalankan pertukaran/penghapusan melalui fitur yang disediakan dan verifikasi hasilnya. Periksa jejak audit tanpa membuka data nyata.

**Hasil yang diharapkan dan batas uji:** Pertukaran/penghapusan mengikuti otorisasi dan tercatat; data yang dihapus tidak lagi tersedia melalui jalur aplikasi yang relevan.

## K41
**Kontrol:** Melakukan penentuan jumlah parameter

**Verifikasi efektivitas:** Amati parameter yang dikirim pada fungsi yang menangani data terbatas dan uji apakah jumlah/jenis parameter berlebihan atau tidak sah ditolak.

**Hasil yang diharapkan dan batas uji:** Hanya parameter yang diperlukan dan diizinkan diproses; parameter tambahan tidak membuka jalur akses atau pengungkapan data.

## K42
**Kontrol:** Memastikan data disimpan dengan aman

**Verifikasi efektivitas:** Gunakan data uji dan bukti penyimpanan yang diizinkan untuk memeriksa akses, enkripsi, pemisahan, dan perilaku setelah logout/penghapusan.

**Hasil yang diharapkan dan batas uji:** Data tersimpan terlindungi dari akses tidak sah dan tidak terekspos melalui backup/cache/endpoint yang tidak semestinya.

## K43
**Kontrol:** Menentukan metode untuk menghapus dan mengekspor data sesuai permintaan pengguna

**Verifikasi efektivitas:** Dengan akun uji, ajukan ekspor dan penghapusan data. Verifikasi cakupan hasil ekspor, autentikasi/otorisasi, penyelesaian penghapusan, serta penanganan salinan yang relevan.

**Hasil yang diharapkan dan batas uji:** Pengguna dapat memperoleh dan menghapus data sesuai haknya; ekspor tidak melampaui data yang berhak diakses.

## K44
**Kontrol:** Membersihkan memori setelah tidak diperlukan

**Verifikasi efektivitas:** Uji siklus penggunaan data sensitif sementara melalui fungsi normal dan minta bukti runtime yang dapat diamati untuk pembersihan memori. Jika tidak mungkin diverifikasi black-box, jangan mengklaim berhasil.

**Hasil yang diharapkan dan batas uji:** Data sensitif tidak tertinggal setelah tidak diperlukan; tandai inconclusive jika membutuhkan instrumentasi internal.
