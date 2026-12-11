# Rencana pengembangan: fokus CNC milling

Status sekarang (sudah jalan): parser FANUC 0i dan SIEMENS, Custom Macro B, G41/G42, tabel pahat dan WCS (G43, G54–G59, G10), siklus bor (G81–G89, G76, CYCLE81–85), bidang G18/G19, laporan verifikasi, impor pahat dan stok dari komentar, stok persegi panjang dengan ragum menyesuaikan.

Urutan di bawah mengikuti nilai terbesar untuk pemakaian sehari-hari (program dari SolidWorks CAM, mesin FANUC 0i dan SIEMENS). Ukuran usaha: S kecil (sekitar satu sesi), M sedang (beberapa sesi), L besar.

## Tahap 1. Kompatibilitas dengan G-code asli (paling penting)
1. **Uji dengan output post SolidWorks CAM sungguhan** (Fanuc dan Siemens). Perbaiki semua kode dan format yang belum terbaca. [S, butuh file `.nc` dari Anda]
2. **Kode yang sering keluar dari post tetapi belum ada:** `G54.1 Pn`, `G52`, `G92`, `G73` (bor peck cepat), `G87`/`G88` bor belakang, `G68`/`G69` rotasi koordinat, `G51`/`G50` skala, `G66`/`G67` panggil makro modal, `M01` stop opsional, `/` block delete, `G43.4`/`G05.1 Q1` (mode kecepatan tinggi, cukup dianggap valid). [M]
3. **SIEMENS:** `CR=` untuk radius busur, `TRANS`/`ATRANS`, subprogram `L...`/nama program dan `RET`, R-parameter dan variabel `DEF REAL`, `IF/ELSE/ENDIF`, `WHILE/ENDWHILE`, `POCKET3`, `CYCLE72`, `CYCLE84` dengan parameter lengkap. [M-L]
4. **Pemeriksa gaya post (linter):** peringatan bila pola berbahaya muncul, misalnya `G43` hilang setelah ganti pahat, `G40` belum dibatalkan sebelum `M6`, `G90`/`G91` tidak jelas, spindel belum hidup saat memotong, rapid ke Z di bawah bidang aman, feed belum diisi. Berguna juga untuk memperbaiki post processor SolidWorks CAM. [S-M]

## Tahap 2. Ketelitian simulasi milling
5. **Stok bulat (silinder/batang)** dan stok dari pemotongan sebelumnya (multi-setup: balik benda, setup kedua dengan WCS lain). [M]
6. **Holder dan panjang pahat nyata:** tabel pahat dengan jumlah flute, panjang flute, panjang keluar dari holder, diameter holder. Deteksi holder menabrak stok atau ragum, dan peringatan bila pahat terlalu pendek untuk kedalaman potong. [M]
7. **Bandingkan dengan model target:** muat model sederhana (profil, kantong, lubang) lalu warnai sisa material (belum terpotong) dan potong berlebih (gouge). Tahap awal cukup dari daftar fitur, STL menyusul. [L]
8. **Sumbu keempat dan kelima (rotari):** `A`/`B`/`C`, `G68.2`, TCP, tabel rotari. Hanya kalau mesin Anda punya sumbu rotari. [L]
9. **Beban potong dan parameter:** chip load, MRR, daya spindel perkiraan, peringatan bila RPM atau feed di luar rentang pahat dan bahan. [M]

## Tahap 3. Emulasi kontroler
10. **Alarm bernomor** seperti kontroler asli (FANUC P/S alarm, SIEMENS alarm), batas langkah mesin (soft limit), RPM dan feed maksimum mesin. [M]
11. **Kontrol operator:** single block, optional stop, dry run, feed override, rapid override, restart dari baris tertentu, MDI. [M]
12. **Estimasi waktu realistis:** akselerasi dan deselerasi, look-ahead, waktu ganti pahat per mesin. [M]

## Tahap 4. Alur kerja dan kualitas
13. **Simpan dan muat proyek** (stok, pahat, WCS, program) sebagai satu file JSON, dan bagikan lewat tautan. [S]
14. **Bandingkan dua program** (mis. sebelum dan sesudah ubah post): selisih waktu, jalur, dan alarm. [M]
15. **Laporan PDF** dengan gambar hasil pemotongan dan tabel pahat. [S-M]
16. **Tes otomatis:** kumpulan program contoh sebagai uji regresi (gerakan, waktu, alarm) yang jalan sebelum tiap perubahan. File `index.html` yang sudah besar dipecah menjadi modul. [M]

## Yang saya butuhkan dari Anda untuk tahap 1
- 2–3 file `.nc` dari SolidWorks CAM (Fanuc dan Siemens): satu kontur 2D, satu kantong, satu bor, kalau ada satu 3D.
- File post processor yang dipakai (kalau boleh dibagikan), untuk dicek langsung.
- Daftar pahat yang biasa dipakai (diameter, jenis, panjang) dan ukuran stok yang paling sering.
- Mesin: merek dan model, jangkauan sumbu X/Y/Z, RPM maksimum, apakah ada sumbu rotari, versi kontrol Siemens (808D, 828D, 840D sl).
- Dari tahap 2 sampai 4, pilih tiga yang paling berguna untuk pekerjaan Anda; sisanya bisa menunggu.

## Usulan urutan kerja
Tahap 1 butir 1 dan 4, lalu butir 2, lalu 5 dan 6, lalu 13, lalu 3. Sisanya menyesuaikan kebutuhan mesin Anda.
