# Skills Audit Keamanan SPBE Aplikasi Berbasis Web

Kumpulan *AI Agent Skills* untuk membantu mengevaluasi **efektivitas keamanan aplikasi web** pada HPT Fungsionalitas dan Kinerja Keamanan berdasarkan 75 kriteria (K1–K75) pada Peraturan BSSN No. 4 tahun 2021 dan Keputusan Kepala BSSN No. 60 Tahun 2026.

Fokusnya bukan sekadar memeriksa keberadaan kontrol keamanan, tetapi menguji apakah tujuan keamanan benar-benar tercapai pada aplikasi yang berjalan.

<img width="1282" height="912" alt="image" src="https://github.com/user-attachments/assets/fc0b5ce3-b42c-49d4-9f35-862323fff4ac" />

## Cakupan

Terdiri dari 13 subklaster keamanan:

1. Autentikasi (K1–K7)
2. Manajemen Sesi (K8–K14)
3. Kontrol Akses (K15–K18)
4. Validasi Input (K19–K26)
5. Kriptografi (K27–K30)
6. Penanganan Error dan Log (K31–K37)
7. Proteksi Data (K38–K44)
8. Keamanan Komunikasi (K45–K48)
9. Kode Berbahaya (K49–K53)
10. Logika Bisnis (K54–K58)
11. Keamanan File (K59–K63)
12. Keamanan API dan Web (K64–K70)
13. Keamanan Konfigurasi (K71–K75)

## Instalasi

Pastikan Node.js sudah terpasang, kemudian jalankan:

```bash
npx skills add numburanggata/audit-keamanan-spbe-web -a opencode
```

Untuk instalasi global:

```bash
npx skills add numburanggata/audit-keamanan-spbe-web -a opencode -g
```

## Penggunaan
Siapkan source code aplikasi pada direktori lokal yg sama dengan AI Agent, agar ia dapat mempelajari dan menganalisis source code aplikasi.

Kemudian berikan instruksi kepada AI Agent:

```
Gunakan skill audit-keamanan-spbe-web untuk mengevaluasi efektivitas aplikasi.

Source code lokal: ./SourceCode_AltoroJ
URL staging: https://staging.example.go.id

Mulai evaluasi dari subklaster Autentikasi (K1–K7).
Gunakan source code untuk memahami aplikasi dan menentukan skenario pengujian. Lakukan pengujian efektivitas terhadap aplikasi pada URL staging.

Selesaikan satu subklaster, buat laporan hasil pengujian, lalu berhenti dan tunggu instruksi untuk melanjutkan.
```
## Prinsip Evaluasi

- Fokus pada efektivitas, bukan penilaian desain atau implementasi.
- Pengujian berdasarkan perilaku aplikasi yang sebenarnya.
- Setiap kesimpulan harus didukung bukti pengujian.
- Hasil dikategorikan sebagai Efektif, Tidak Efektif, atau Belum Dapat Disimpulkan.
- Pengujian harus dilakukan pada sistem yang memiliki izin untuk diuji.

## Kompatibilitas

Dirancang untuk OpenCode dan dapat digunakan dengan model AI lokal maupun cloud, termasuk model berbasis Qwen.

## Disclaimer

Skill ini merupakan alat bantu evaluasi keamanan untuk efisiensi waktu dan second opinion. Hasilnya tetap memerlukan validasi dan pertimbangan auditor. Gunakan hanya pada aplikasi dan lingkungan yang telah mendapatkan otorisasi pengujian.

