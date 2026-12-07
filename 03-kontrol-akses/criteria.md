# Kriteria Kontrol Akses (K15-K18)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K15
**Kontrol:** Menetapkan otorisasi pengguna untuk membatasi kontrol akses

**Verifikasi efektivitas:** Gunakan dua akun uji dengan peran berbeda. Akses fungsi dan objek milik masing-masing akun, termasuk direct URL/API request.

**Hasil yang diharapkan dan batas uji:** Pengguna hanya dapat melakukan fungsi dan mengakses objek sesuai haknya; penolakan terjadi di server.

## K16
**Kontrol:** Mengatur peringatan terhadap bahaya serangan otomatis apabila terjadi akses yang bersamaan atau akses yang terus-menerus pada fungsi

**Verifikasi efektivitas:** Dengan endpoint uji dan jumlah request rendah yang disetujui, amati apakah pola akses berulang/bersamaan memicu peringatan atau pembatasan yang dapat diverifikasi. Jangan menghasilkan trafik tinggi.

**Hasil yang diharapkan dan batas uji:** Aktivitas otomatis yang memenuhi kondisi memicu mekanisme peringatan; jika alert hanya dapat dilihat operator, minta bukti alert dari pemilik sistem.

## K17
**Kontrol:** Mengatur antarmuka pada sisi administrator

**Verifikasi efektivitas:** Dengan akun non-admin, coba akses URL dan endpoint admin yang diketahui dari navigasi normal. Dengan akun admin uji, verifikasi fungsi admin memang tersedia bagi peran yang tepat.

**Hasil yang diharapkan dan batas uji:** Antarmuka/fungsi admin tidak dapat digunakan oleh pengguna tanpa hak; menyembunyikan menu saja tidak cukup.

## K18
**Kontrol:** Mengatur verifikasi kebenaran token ketika mengakses data dan informasi yang dikecualikan

**Verifikasi efektivitas:** Gunakan data sintetis yang ditandai sebagai data terbatas dan akun uji dengan hak berbeda. Uji akses tanpa token, token tidak valid, token kedaluwarsa, dan token milik akun lain.

**Hasil yang diharapkan dan batas uji:** Server memvalidasi token dan otorisasi sebelum mengembalikan data; tidak ada kebocoran data terbatas.
