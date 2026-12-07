# Kriteria Validasi Input (K19-K26)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K19
**Kontrol:** Menerapkan fungsi validasi input pada sisi server

**Verifikasi efektivitas:** Kirim input valid dan tidak valid ke endpoint uji, termasuk melewati validasi browser dengan request langsung.

**Hasil yang diharapkan dan batas uji:** Server tetap memvalidasi input; validasi klien tidak menjadi satu-satunya pengaman.

## K20
**Kontrol:** Menerapkan mekanisme penolakan input jika terjadi kesalahan validasi

**Verifikasi efektivitas:** Kirim nilai yang melanggar format/rentang yang diketahui pada akun dan data uji. Amati respons, perubahan state, dan efek samping.

**Hasil yang diharapkan dan batas uji:** Input invalid ditolak dengan aman dan tidak mengubah data atau memicu proses tak semestinya.

## K21
**Kontrol:** Memastikan runtime evironment aplikasi tidak rentan terhadap serangan validasi input

**Verifikasi efektivitas:** Gunakan kasus uji non-destruktif yang relevan terhadap runtime (encoding, tipe, batas, parser) pada endpoint yang diizinkan. Hindari payload eksploitasi atau crash test.

**Hasil yang diharapkan dan batas uji:** Runtime menangani input tak terduga tanpa crash, bypass validasi, atau eksekusi tak diinginkan; cakupan terbatas harus dinyatakan.

## K22
**Kontrol:** Melakukan validasi positif pada seluruh input

**Verifikasi efektivitas:** Untuk field yang diuji, bandingkan nilai yang termasuk allowlist dengan nilai di luar allowlist, termasuk karakter/format yang tidak diharapkan.

**Hasil yang diharapkan dan batas uji:** Hanya bentuk input yang secara eksplisit diizinkan yang diterima; validasi berlaku pada semua jalur relevan.

## K23
**Kontrol:** Melakukan filter terhadap data yang tidak dipercaya

**Verifikasi efektivitas:** Masukkan string uji berpenanda pada titik yang menerima data eksternal dan amati keluaran/penyimpanan. Verifikasi encoding/filtering sesuai konteks saat data ditampilkan atau diproses.

**Hasil yang diharapkan dan batas uji:** Data tak dipercaya tidak ditafsirkan sebagai instruksi/kode dan ditangani sesuai konteks.

## K24
**Kontrol:** Menggunakan fitur kode dinamis

**Verifikasi efektivitas:** Identifikasi fitur yang menerima ekspresi/template/kode dinamis melalui penggunaan aplikasi yang normal. Uji input tidak berbahaya untuk memastikan data diperlakukan sebagai data, bukan dieksekusi.

**Hasil yang diharapkan dan batas uji:** Input pengguna tidak dapat mengubah alur eksekusi atau menjalankan kode di luar fungsi yang sah. Jangan mencoba RCE.

## K25
**Kontrol:** Melakukan pelindungan terhadap akses yang mengandung konten skrip

**Verifikasi efektivitas:** Gunakan payload XSS inert/penanda yang tidak mengeksekusi aksi berbahaya pada field uji. Amati apakah output di-encode dan browser memperlakukannya sebagai teks.

**Hasil yang diharapkan dan batas uji:** Konten skrip tidak dieksekusi pada konteks browser; gunakan bukti tampilan/response, bukan payload pencuri sesi.

## K26
**Kontrol:** .Melakukan pelindungan dari serangan injeksi basis data

**Verifikasi efektivitas:** Gunakan input uji benign untuk memeriksa apakah karakter khusus mengubah struktur query atau memunculkan error database. Jangan mengekstrak data, mengubah data, atau menggunakan payload destruktif.

**Hasil yang diharapkan dan batas uji:** Input tidak mengubah logika query dan error internal tidak bocor; tidak ada ekstraksi data.
