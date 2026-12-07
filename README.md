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
