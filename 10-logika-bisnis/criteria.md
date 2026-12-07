# Kriteria Logika Bisnis (K54-K58)

> Teks kontrol dipertahankan sesuai daftar kriteria yang diberikan auditor. Penjelasan di bawahnya adalah skenario evaluasi efektivitas, bukan penilaian desain/implementasi.

## K54
**Kontrol:** Memproses alur logika bisnis dalam urutan langkah dan waktu yang realistis

**Verifikasi efektivitas:** Dengan akun dan data sintetis, coba menjalankan langkah proses dalam urutan tidak wajar atau terlalu cepat melalui UI/API normal.

**Hasil yang diharapkan dan batas uji:** Server menegakkan urutan dan kondisi proses; langkah yang belum memenuhi prasyarat ditolak.

## K55
**Kontrol:** Memastikan logika bisnis memiliki batasan dan validasi

**Verifikasi efektivitas:** Uji batas nilai, kuantitas, status, dan transisi pada data uji di sekitar nilai batas yang ditetapkan.

**Hasil yang diharapkan dan batas uji:** Batas bisnis divalidasi server-side dan tidak dapat dilewati melalui request langsung.

## K56
**Kontrol:** Memonitor aktivitas yang tidak biasa

**Verifikasi efektivitas:** Lakukan satu skenario anomali berintensitas rendah yang disetujui dan minta operator menunjukkan apakah peristiwa terdeteksi/tercatat.

**Hasil yang diharapkan dan batas uji:** Aktivitas yang memenuhi indikator anomali dapat dideteksi dan ditinjau; ketiadaan akses monitoring harus dicatat.

## K57
**Kontrol:** Membantu dalam kontrol anti otomatisasi

**Verifikasi efektivitas:** Uji kontrol anti-bot pada alur yang memang ditujukan untuk melindungi dari otomatisasi, dengan beberapa request uji saja. Jangan melakukan scraping atau beban tinggi.

**Hasil yang diharapkan dan batas uji:** Otomatisasi yang tidak sah dibatasi tanpa menghalangi penggunaan normal secara tidak proporsional.

## K58
**Kontrol:** Memberikan peringatan ketika terjadi serangan otomatis atau aktivitas yang tidak biasa

**Verifikasi efektivitas:** Picu indikator uji yang rendah risiko dan verifikasi alert sampai ke kanal/operator yang bertanggung jawab.

**Hasil yang diharapkan dan batas uji:** Peringatan dihasilkan, dikirim, dan dapat ditindaklanjuti; hanya log tanpa notifikasi bukan bukti alert terkirim.
