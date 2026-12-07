# Kriteria Keamanan Komunikasi (K45-K48)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K45
**Kontrol:** Menggunakan komunikasi terenkripsi

**Verifikasi efektivitas:** Periksa koneksi dari klien ke layanan melalui TLS, redirect, sertifikat, dan endpoint yang dapat dijangkau.

**Hasil yang diharapkan dan batas uji:** Data komunikasi sensitif dikirim melalui kanal terenkripsi dengan konfigurasi TLS yang layak.

## K46
**Kontrol:** Mengatur koneksi masuk dan keluar yang aman dan terenkripsi dari sisi pengguna

**Verifikasi efektivitas:** Amati alur koneksi masuk/keluar yang digunakan fitur aplikasi (mis. integrasi eksternal) melalui request, redirect, dan bukti koneksi yang disediakan.

**Hasil yang diharapkan dan batas uji:** Koneksi yang membawa data sensitif menggunakan kanal aman; tidak ada downgrade atau endpoint plaintext yang relevan.

## K47
**Kontrol:** Mengatur jenis algoritma yang digunakan dan alat pengujiannya

**Verifikasi efektivitas:** Uji konfigurasi protokol/algoritma yang terlihat dari sisi layanan dan minta hasil pengujian resmi untuk komponen internal.

**Hasil yang diharapkan dan batas uji:** Algoritma/protokol yang aktif sesuai ketentuan yang berlaku; cipher lemah tidak dinegosiasikan.

## K48
**Kontrol:** Mengatur aktivasi dan konfigurasi sertifikat elektronik yang diterbitkan oleh penyelenggara sertifikasi elektronik

**Verifikasi efektivitas:** Periksa sertifikat layanan: rantai kepercayaan, masa berlaku, nama domain, status validasi, dan perilaku saat sertifikat tidak valid pada klien uji.

**Hasil yang diharapkan dan batas uji:** Sertifikat yang digunakan valid, sesuai identitas layanan, dan dipercaya; koneksi gagal aman jika sertifikat tidak valid.
