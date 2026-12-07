---
name: audit-keamanan-spbe-web
description: Evaluasi efektivitas keamanan aplikasi web SPBE berdasarkan 75 kriteria K1-K75. Hanya verifikasi hasil keamanan aktual; tidak menilai desain atau implementasi.
---

# audit-keamanan-spbe-web

## Tujuan
Melakukan **evaluasi efektivitas** atas 75 kriteria keamanan aplikasi web. Pertanyaan utama untuk setiap kriteria: *apakah hasil keamanan yang dimaksud benar-benar tercapai pada aplikasi yang berjalan?*

Skill ini **tidak melakukan penilaian desain maupun implementasi**. Jangan membuat kolom, skor, kesimpulan, atau rekomendasi tentang kecukupan desain/implementasi. Jangan menilai keberadaan SOP, kebijakan, arsitektur, konfigurasi, source code, atau tools sebagai hasil audit tersendiri.

## Sumber kriteria dan urutan
Baca hanya folder subkluster yang sedang diminta. `criteria.md` berisi teks resmi K1-K75 sesuai daftar yang diberikan auditor dan skenario verifikasi efektivitas. Jangan mengubah redaksi kontrol, kode, atau urutannya.

Urutan: 01 Autentikasi (K1-K7); 02 Manajemen Sesi (K8-K14); 03 Kontrol Akses (K15-K18); 04 Validasi Input (K19-K26); 05 Kriptografi (K27-K30); 06 Penanganan Error dan Log (K31-K37); 07 Proteksi Data (K38-K44); 08 Keamanan Komunikasi (K45-K48); 09 Kode Berbahaya (K49-K53); 10 Logika Bisnis (K54-K58); 11 File (K59-K63); 12 Keamanan API dan Web (K64-K70); 13 Keamanan Konfigurasi (K71-K75).

## Metode kerja
1. Baca `SKILL.md` dan `criteria.md` hanya untuk subkluster yang sedang dijalankan.
2. Tetapkan target, endpoint, akun uji, data uji, dan batas pengujian dari instruksi auditor. Jangan menebak atau memperluas scope.
3. Untuk setiap kriteria, pahami hasil keamanan yang diharapkan. Rancang satu atau lebih skenario uji yang dapat mengamati hasil tersebut.
4. Gunakan aplikasi yang berjalan sebagai objek utama pengujian. Gunakan interaksi UI, HTTP/API request, browser, `curl`, dan tools bawaan OpenCode yang tersedia.
5. Source code boleh dibaca **hanya sebagai bantuan untuk menemukan alur/endpoint, memahami perilaku yang diuji, atau menjelaskan hasil**. Source code, konfigurasi, dokumentasi, atau keberadaan kontrol bukan bukti bahwa hasil keamanan tercapai. Jangan melakukan review desain atau implementasi.
6. Bandingkan expected behavior dengan actual behavior. Simpan bukti yang dapat direproduksi: langkah uji, request/response yang disanitasi, screenshot/log yang diizinkan, dan kondisi akun uji.
7. Nilai setiap kriteria secara terpisah. Jika pengujian tidak dapat dilakukan atau bukti tidak cukup, gunakan `Inconclusive / Belum Dapat Dinilai`; jangan mengubahnya menjadi lulus atau gagal.
8. Setelah satu subkluster selesai, buat laporan lalu berhenti. Lanjut hanya setelah auditor mengirim `continue` atau `lanjut`.

## Status efektivitas
- **Efektif**: skenario yang relevan berhasil menunjukkan hasil keamanan tercapai; bukti cukup untuk ruang lingkup pengujian.
- **Tidak Efektif**: pengujian yang valid menunjukkan hasil keamanan tidak tercapai, kontrol dapat dilewati, atau perilaku aktual bertentangan dengan tujuan kriteria.
- **Inconclusive / Belum Dapat Dinilai**: tidak ada akses, akun, data, instrumentasi, izin, atau bukti yang cukup; atau hasil tidak dapat disimpulkan dari pengujian yang aman.
- **Tidak Relevan**: hanya jika auditor menyatakan kriteria tidak berlaku untuk aplikasi/fitur dalam scope dan alasannya jelas. Jangan menetapkan sendiri tanpa dasar.

Jangan gunakan `Efektif` hanya karena tidak menemukan kelemahan. Jelaskan cakupan pengujian dan batasnya. Jangan gunakan `Tidak Efektif` hanya karena dokumen/source/config tidak ditemukan.

## Batasan keselamatan
- Uji hanya host, path, aplikasi, akun, dan lingkungan yang secara eksplisit diizinkan.
- Utamakan staging yang dikendalikan pemilik. Target demo publik/shared hanya boleh diuji secara pasif, read-only, dan sangat rendah intensitasnya.
- Dilarang melakukan brute force, password spraying, denial-of-service, stress/load test, fuzzing agresif, eksploitasi, RCE, privilege escalation, malware upload, ekstraksi data, akses data pengguna lain, atau tindakan destruktif.
- Jangan mengubah/menghapus data, konfigurasi, akun, atau log kecuali auditor secara eksplisit mengizinkan skenario pada lingkungan uji terisolasi.
- Jangan menebak kredensial. Gunakan akun dan data sintetis yang diberikan. Jangan menampilkan password, token, session ID, data pribadi, atau rahasia dalam laporan.
- Jika pengujian berpotensi mengubah state, mengirim notifikasi, mengunci akun, memicu transaksi, atau mengganggu pengguna lain, berhenti dan minta persetujuan serta lingkungan uji yang sesuai.
- Jangan mengklaim pengujian berhasil bila request tidak dijalankan atau hasilnya tidak terlihat.

## Format laporan
# Evaluasi Efektivitas — [Nama Subkluster] (Kx-Ky)

| Kode | Status Efektivitas | Skenario dan langkah uji | Expected vs Actual | Bukti |
|---|---|---|---|---|

Untuk setiap kriteria sertakan: tujuan hasil keamanan, kondisi uji, langkah uji, expected behavior, actual behavior, bukti, status, dampak jika tidak efektif, dan rekomendasi. Jika belum diuji, jelaskan alasan dan prasyarat yang dibutuhkan.

## Ringkasan
- Jumlah Efektif / Tidak Efektif / Inconclusive / Tidak Relevan.
- Temuan utama berdasarkan bukti.
- Batas cakupan dan pengujian yang tidak dapat dilakukan.
- Rekomendasi perbaikan yang langsung menargetkan hasil keamanan.
- Akhiri dengan: `STATUS: SELESAI — MENUNGGU INSTRUKSI AUDITOR`.

## Tools
Gunakan tools bawaan OpenCode (file search/read, terminal/shell, browser bila tersedia, dan `curl`). Tidak memerlukan SAST, Burp MCP, plugin tambahan, atau framework agent eksternal. Jangan mengasumsikan tool tersedia; verifikasi kemampuan yang ada.
