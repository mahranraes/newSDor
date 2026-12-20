# PJOK Guru SD – proyek APK

Isi: folder `www` (aplikasi), konfigurasi Capacitor, ikon logo PJOK SD, dan workflow GitHub Actions.

## Cara membuat APK lewat GitHub (tanpa Android Studio)
1. Buat repositori baru di GitHub (boleh privat).
2. Unggah **seluruh isi** folder ini (termasuk folder `.github`, `www`, `assets`) ke cabang `main`.
3. Buka tab **Actions** → pilih **Build APK PJOK Guru SD** → **Run workflow**. (Workflow juga jalan otomatis setiap ada push.)
4. Tunggu sekitar 5–10 menit. Setelah hijau, buka run tersebut dan unduh artefak **PJOK-Guru-SD-apk** (berisi `app-debug.apk`).
5. Pasang `app-debug.apk` di HP (izinkan "pasang dari sumber tidak dikenal").

## Catatan
- `appId` ada di `capacitor.config.json` (`id.mhrnki.pjoksd`); sengaja berbeda dari aplikasi SMP dan SMA/SMK.
- APK bertanda tangan debug, cukup untuk dipasang langsung. Untuk Play Store diperlukan APK/AAB rilis bertanda tangan sendiri.
- Memperbarui isi aplikasi: ganti file di `www`, push ulang, jalankan workflow lagi.

## Fitur pengingat
Menu "Jadwal & Pengingat": input kelas, hari, dan jam ke-; beranda menampilkan jadwal hari ini dan pengingat sebelum mengajar (1 JP = 35 menit sebagai nilai awal, dapat diubah). Notifikasi HP memakai plugin @capacitor/local-notifications.

## Isi v1.0
- Bahan: *MASTER PJOK SD/MI Kelas I–VI (MHRN_KI) – 50 modul, CP, TP terintegrasi*: ATP final, Prota, Promes, kalender distribusi, matriks TP–modul–asesmen, landasan dan desain pembelajaran, asesmen dan rubrik, diferensiasi, keselamatan, perangkat administrasi, CP resmi Fase A–C, serta 50 modul ajar (38 utama + 12 tambahan) lengkap dengan skenario alternatif.
- Kelas I–VI (Fase A, B, C): katalog materi per kelas yang terhubung ke modul master, dengan TP, ATP, Prota, dan Promes mingguan.
- Generator modul ajar (otomatis atau manual), LKPD rinci, jurnal, skenario pembelajaran alternatif, presensi, nilai, KKG, peran tambahan, pustaka olahraga, ekspor PDF/Word/Excel.
- Prota/Promes memakai asumsi 36 minggu efektif (kelas VI: 32 minggu), 3 JP per minggu yang dapat diubah, 1 JP = 35 menit.

## Pembaruan v1.1
- Ikon aplikasi memakai logo baru "Guru PJOK SD".
- Beranda: sapaan "Selamat datang," terpisah dari nama profil; nama panjang tampil penuh (membungkus ke beberapa baris) dan ukuran huruf mengecil otomatis, sedangkan nama pendek tampil besar.
- Kutipan penyemangat berganti otomatis setiap hari (di atas jadwal mengajar); bisa memilih kutipan lain atau menulis kutipan sendiri, dan dikembalikan ke otomatis kapan saja.
- Tombol tutup aplikasi berbentuk X (✕).

## Pembaruan v1.2 – Kesehatan & IMT (menggantikan Pustaka Olahraga)
- Menu baru **Kesehatan & IMT** (juga ringkasannya di Beranda):
  - **IMT & Target Guru**: IMT dari BB, TB, dan usia; rentang BB normal; kebutuhan energi; target naik/turun BB dengan jangka waktu dan strategi; grafik riwayat BB.
  - **IMT Murid**: hitung cepat atau satu kelas sekaligus (JK, tanggal lahir, BB, TB), memakai IMT menurut umur WHO 2007 (5–19 tahun) dengan kategori Permenkes 2/2020, grafik sebaran status gizi, dan cetak rekap kelas.
  - **Saran Latihan**: aktivitas ringan, sedang, dan berat untuk berbagai keluhan guru (punggung, lutut, leher/bahu, kaki, stamina, stres, tekanan darah, gula darah, asma, jantung, berat badan berlebih/kurang).
  - **Air Minum**: target harian dari berat badan, penghitung gelas, dan grafik 7 hari.
- Fitur Pustaka Olahraga (ebook singkat) dihapus.
- Seluruh hasil bersifat skrining/edukasi, bukan diagnosis.

## Pembaruan v1.3 – Yoga & Workout 3 Level (tab Saran Latihan)
Ditambahkan di bawah saran latihan pada menu **Kesehatan & IMT → Saran Latihan** (berkas baru `www/latihan.js`):
- **Gerakan Yoga**: 27 gerakan dengan langkah, durasi, manfaat, dan peringatan; 3 level (Ringan/Sedang/Berat), filter tujuan (relaksasi, punggung & postur, kelenturan, kekuatan & keseimbangan, pernapasan), serta rangkaian siap pakai ±15–40 menit.
- **Program Workout**: 5 tujuan (kebugaran umum, turun berat badan, menambah otot, stamina, core & postur) × 3 level, lengkap dengan pemanasan, latihan inti, pendinginan, dan cara naik level; ketuk nama gerakan untuk melihat caranya.
- **Level otomatis (★)** mengikuti kondisi/keluhan dan tingkat kebugaran yang dipilih; kondisi medis (hipertensi, diabetes, asma, jantung) membatasi saran ke level aman disertai peringatan. Tersedia penyesuaian gerakan per keluhan.
- **Timer interval** (kerja/istirahat/putaran, bunyi dan getar) serta **catatan latihan** 7 hari terakhir (tersimpan di perangkat, bekerja offline).
- Cache offline diperbarui (`pjok-sd-v4`).
