# Kriteria File (K59-K63)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K59
**Kontrol:** Mengatur jumlah file untuk setiap pengguna dan kuota ukuran file yang diunggah

**Verifikasi efektivitas:** Dengan akun uji dan file benign kecil, uji batas jumlah dan ukuran di sekitar ambang yang disetujui.

**Hasil yang diharapkan dan batas uji:** Server menolak upload yang melampaui kuota; batas berlaku per pengguna dan tidak hanya di browser.

## K60
**Kontrol:** Melakukan validasi file sesuai dengan tipe konten yang diharapkan

**Verifikasi efektivitas:** Uji file benign dengan ekstensi dan MIME yang sesuai/tidak sesuai, termasuk mismatch nama file dan content signature pada batas aman.

**Hasil yang diharapkan dan batas uji:** Server memvalidasi konten aktual, bukan hanya ekstensi atau header dari klien.

## K61
**Kontrol:** Melakukan pelindungan terhadap metadata input dan metadata file

**Verifikasi efektivitas:** Unggah file benign dengan metadata uji yang tidak sensitif; periksa apakah metadata terekspos, dipertahankan, atau dibersihkan sesuai tujuan aplikasi.

**Hasil yang diharapkan dan batas uji:** Metadata tidak membocorkan informasi sensitif atau memengaruhi pemrosesan secara tidak aman.

## K62
**Kontrol:** Melakukan pemindaian file yang diperoleh dari sumber yang tidak dipercaya

**Verifikasi efektivitas:** Gunakan file uji aman/penanda EICAR hanya jika lingkungan dan pemilik sistem secara eksplisit mengizinkannya; jika tidak, verifikasi melalui file benign dan bukti hasil scanner. Jangan unggah malware nyata.

**Hasil yang diharapkan dan batas uji:** File tidak tepercaya dipindai sebelum digunakan/diunduh; file terdeteksi ditolak atau dikarantina.

## K63
**Kontrol:** Melakukan konfigurasi server untuk mengunduh file sesuai ekstensi yang ditentukan

**Verifikasi efektivitas:** Uji unduhan file benign dengan ekstensi yang diizinkan dan tidak diizinkan; amati Content-Type, Content-Disposition, dan apakah file diproses sebagai executable.

**Hasil yang diharapkan dan batas uji:** Server hanya menyajikan tipe file yang diizinkan dengan header aman dan tanpa eksekusi konten upload.
