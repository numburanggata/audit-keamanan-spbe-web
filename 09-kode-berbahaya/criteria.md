# Kriteria Kode Berbahaya (K49-K53)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K49
**Kontrol:** Menggunakan analisis kode dalam kontrol kode berbahaya

**Verifikasi efektivitas:** Verifikasi hasil analisis kode melalui artefak/rekaman pengujian yang dapat ditautkan ke versi aplikasi berjalan. Bila ada pipeline, pastikan hasilnya benar-benar mencakup build yang diuji.

**Hasil yang diharapkan dan batas uji:** Analisis menghasilkan temuan yang ditangani sebelum rilis; keberadaan tool tanpa bukti eksekusi/hasil bukan bukti efektivitas.

## K50
**Kontrol:** Memastikan kode sumber aplikasi dan pustaka tidak mengandung kode berbahaya dan fungsionalitas lain yang tidak diinginkan

**Verifikasi efektivitas:** Uji fungsi aplikasi yang relevan dan periksa bukti review/analisis versi rilis untuk fungsi tersembunyi atau tak diinginkan. Jangan menjalankan payload berbahaya.

**Hasil yang diharapkan dan batas uji:** Versi berjalan tidak menunjukkan fungsi tersembunyi/tidak diinginkan; keterbatasan pemeriksaan black-box dinyatakan.

## K51
**Kontrol:** Mengatur izin terkait fitur atau sensor terkait privasi

**Verifikasi efektivitas:** Dengan akun/perangkat uji, periksa prompt izin dan perilaku fitur kamera, mikrofon, lokasi, atau sensor lain yang relevan. Uji penolakan izin dan perubahan izin.

**Hasil yang diharapkan dan batas uji:** Aplikasi hanya mengakses sensor sesuai izin dan kebutuhan; penolakan izin dihormati.

## K52
**Kontrol:** Mengatur pelindungan integritas

**Verifikasi efektivitas:** Uji apakah perubahan tidak sah terhadap aset/komponen yang dapat diuji terdeteksi atau ditolak melalui mekanisme integritas yang tersedia. Gunakan salinan/lingkungan uji; jangan mengubah sistem produksi.

**Hasil yang diharapkan dan batas uji:** Perubahan tidak sah dideteksi/ditolak dan aplikasi tidak menggunakan komponen yang integritasnya gagal.

## K53
**Kontrol:** Mengatur mekanisme fitur pembaruan

**Verifikasi efektivitas:** Pada lingkungan uji, amati proses update normal, verifikasi sumber dan integritas paket, serta perilaku ketika paket uji tidak valid/ditandatangani salah jika disediakan.

**Hasil yang diharapkan dan batas uji:** Hanya pembaruan autentik dan utuh yang diterapkan; kegagalan verifikasi menghentikan update.
