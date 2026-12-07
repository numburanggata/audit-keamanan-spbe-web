# Kriteria Kriptografi (K27-K30)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K27
**Kontrol:** Menggunakan algoritma kriptografi, modul kriptografi, protokol kriptografi, dan kunci kriptografi sesuai dengan ketentuan peraturan perundang-undangan

**Verifikasi efektivitas:** Amati koneksi/protokol dan operasi kriptografi yang dapat diuji dari sisi aplikasi. Untuk algoritma atau modul internal, gunakan hasil uji terkontrol dan bukti runtime yang disediakan; jangan menyimpulkan kepatuhan regulasi hanya dari cipher suite.

**Hasil yang diharapkan dan batas uji:** Operasi yang teramati menggunakan mekanisme yang sesuai ketentuan yang berlaku; bila algoritma internal tidak dapat diamati, tandai tidak dapat dinilai.

## K28
**Kontrol:** Melakukan autentikasi data yang dienkripsi

**Verifikasi efektivitas:** Dengan data uji, uji apakah perubahan/corruption pada ciphertext atau pesan terlindungi terdeteksi dan ditolak, menggunakan mekanisme uji yang disediakan. Jangan memodifikasi data produksi.

**Hasil yang diharapkan dan batas uji:** Perubahan tidak sah terdeteksi; integritas/autentisitas data diverifikasi sebelum digunakan.

## K29
**Kontrol:** Menerapkan manajemen kunci kriptografi

**Verifikasi efektivitas:** Verifikasi perilaku siklus kunci melalui lingkungan uji: rotasi, penonaktifan/pencabutan, pembatasan penggunaan, dan dampak terhadap data lama/baru. Gunakan prosedur operator yang disetujui.

**Hasil yang diharapkan dan batas uji:** Kunci dapat dikelola dan dicabut/dirotasi dengan hasil yang benar; kunci lama tidak terus diterima di luar kebutuhan yang sah.

## K30
**Kontrol:** Membuat angka acak yang menggunakan generator angka acak kriptografi

**Verifikasi efektivitas:** Amati token/nonce/identifier yang dihasilkan aplikasi melalui beberapa sesi uji. Evaluasi apakah nilai tampak berulang atau mudah ditebak; gunakan pengujian statistik hanya sebagai indikasi, bukan bukti tunggal CSPRNG.

**Hasil yang diharapkan dan batas uji:** Nilai acak yang sensitif tidak mudah diprediksi dan tidak berulang secara tidak semestinya; implementasi internal memerlukan bukti tambahan jika tak dapat dibuktikan black-box.
