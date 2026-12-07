---
name: 06-penanganan-error-log
description: Evaluasi efektivitas subkluster Penanganan Error dan Log (K31-K37); hanya verifikasi hasil aktual aplikasi.
---

# Evaluasi Efektivitas — Penanganan Error dan Log (K31-K37)

Baca `criteria.md`. Jalankan pengujian terhadap aplikasi yang berjalan untuk memverifikasi hasil keamanan tiap kriteria. **Jangan menilai desain atau implementasi.** Source code hanya boleh digunakan untuk menemukan alur/endpoint atau menjelaskan hasil; jangan memberi skor atas keberadaan kode/konfigurasi.

Untuk setiap kriteria:
1. Tentukan hasil keamanan yang harus tercapai.
2. Pastikan skenario uji aman, berada dalam scope, dan menggunakan akun/data uji.
3. Jalankan skenario dan bandingkan hasil aktual dengan expected outcome di `criteria.md`.
4. Catat langkah, kondisi, request/response atau bukti lain yang disanitasi.
5. Beri status `Efektif`, `Tidak Efektif`, atau `Inconclusive / Belum Dapat Dinilai`. `Tidak Relevan` hanya jika auditor menyatakan demikian.

Jangan melakukan uji destruktif, brute force, spraying, DoS, fuzzing agresif, eksploitasi, ekstraksi data, atau akses data pihak lain. Untuk target publik/shared, hanya pemeriksaan pasif, read-only, low-volume. Jika perlu akun, data, izin, atau instrumentasi yang belum tersedia, tandai inconclusive dan jelaskan prasyaratnya.

Laporan hanya memuat status efektivitas, skenario uji, expected vs actual, bukti, dampak, rekomendasi, dan batasan. Setelah subkluster selesai, berhenti dan tunggu `continue`/`lanjut`.
