<<<<<<< HEAD
# audit-keamanan-spbe-web

Paket skill OpenCode untuk **evaluasi efektivitas keamanan aplikasi web SPBE** berdasarkan kriteria K1-K75.

## Prinsip utama
- Scope hanya efektivitas: memverifikasi apakah hasil keamanan benar-benar tercapai pada aplikasi berjalan.
- Tidak melakukan penilaian desain atau implementasi.
- Source code hanya boleh membantu menemukan alur uji atau menjelaskan hasil; bukan bukti efektivitas.
- Tiap kriteria memiliki skenario uji spesifik dan expected outcome pada `criteria.md`.
- Satu subkluster per eksekusi; berhenti dan menunggu `continue`/`lanjut`.

## Struktur
- `SKILL.md`: skill utama `audit-keamanan-spbe-web` dan aturan orkestrasi.
- `01-...` sampai `13-...`: skill per subkluster, masing-masing berisi `SKILL.md` dan `criteria.md`.

## Instalasi
Salin folder `audit-keamanan-spbe-web` ke direktori skills OpenCode yang digunakan, misalnya `.opencode/skills/` atau lokasi skills global sesuai konfigurasi OpenCode. Pastikan folder akhirnya bernama `audit-keamanan-spbe-web` dan file utamanya berada di `audit-keamanan-spbe-web/SKILL.md`.

## Pemakaian
Prompt awal contoh:

```text
Gunakan skill audit-keamanan-spbe-web. Evaluasi efektivitas saja untuk aplikasi pada target yang saya izinkan. Mulai dari subkluster Autentikasi (K1-K7). Jangan menilai desain atau implementasi. Selesaikan satu subkluster, laporkan bukti dan status tiap kriteria, lalu berhenti menunggu instruksi continue.
```

Sebelum pengujian dinamis, berikan target/host yang diizinkan, environment, akun uji, data uji, dan batas aktivitas. Target demo publik/shared hanya untuk pemeriksaan pasif, read-only, dan low-volume.
=======
# Audit Keamanan SPBE Web

Kumpulan *AI Agent Skills* untuk membantu mengevaluasi **efektivitas keamanan aplikasi web** berdasarkan 75 kriteria (K1–K75).

Fokusnya bukan sekadar memeriksa keberadaan kontrol keamanan, tetapi menguji apakah tujuan keamanan benar-benar tercapai pada aplikasi yang berjalan.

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
>>>>>>> 905c30db758f50789576689e2ce94db3e03976e7
