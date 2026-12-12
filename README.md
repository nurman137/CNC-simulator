# CNC-simulator

Prototipe simulator CNC milling 3 sumbu yang berjalan di browser (satu file, `index.html`).

- Parser G-code untuk dialek **FANUC** dan **SIEMENS** (G0/G1/G2/G3, G4, G28, G54–G59, G81/G82/G83, G90/G91, G98/G99, M-code umum, `MCALL` dan `CYCLE81/82/83`).
- Simulasi pengikisan material dengan **Z-map** (heightmap, 192–448 sel per sisi), tampilan 3D Three.js dengan mesin gantry, ragum, serpihan, dan lintasan alat.
- Deteksi alarm: G0 menabrak material, memotong tanpa spindel, tabrakan pahat dengan ragum atau meja.
- Kontrol: putar/jeda, satu baris, reset, kecepatan, seek ke titik mana pun di program, mode warna kedalaman.

Buka `index.html` di browser (butuh internet untuk memuat Three.js dari CDN).

**Custom Macro B (FANUC):** variabel lokal `#1–#33`, umum `#100–#199` dan `#500–#999`, variabel sistem `#5001–#5003` (posisi) dan `#3000` (alarm); ekspresi dengan `[ ]`, operator `+ - * / MOD AND OR XOR`, pembanding `EQ NE GT LT GE LE`, fungsi `SIN COS TAN ASIN ACOS ATAN SQRT ABS ROUND FIX FUP LN EXP`; `IF [..] GOTO n`, `IF [..] THEN #n=..`, `WHILE [..] DO m` / `END m`, `GOTO n`, subprogram `M98 P.. L..` / `M99` dan `G65 P.. A.. B..` dengan subprogram `O....` di file yang sama.

**Kompensasi radius pahat (FANUC):** `G41` (kiri) / `G42` (kanan) dengan `D..` (radius dari pahat, atau `G10 L12 P.. R..` untuk geometri dan `G10 L13 P.. R..` untuk aus), `G40` untuk batal. Startup/cancel tipe A, sudut dalam dipangkas (perpotongan garis/busur), sudut luar diberi busur radius pahat, peringatan bila terjadi gouge atau G40 hilang. Kontur terprogram ditampilkan sebagai garis kuning terang di samping lintasan pusat pahat. Batasan: bidang XY (G17), tanpa lead-in/out otomatis, siklus G81–G83 dan M6 membatalkan kompensasi.

**Tabel offset (tab Pahat):** diameter, panjang sebenarnya (L), offset H di kontroler, dan aus radius per pahat, bisa ditambah sampai T24, plus offset benda kerja G54–G59. `G43 Hn` / `G49` (FANUC; di SIEMENS panjang aktif otomatis), `G53` (koordinat mesin), `G10 L2 Pn` (set offset benda kerja), `G10 L10` (geometri H). Bila H ≠ L, ujung pahat bergeser sebesar selisihnya, jadi salah offset kelihatan sebagai tabrakan atau udara. Contoh program bergaya post CAM (nomor N, `G91.1`, `G41` dengan busur `R`, `G83`) dan uji offset G55/G53 tersedia di menu contoh.

**Siklus dan bidang tambahan:** FANUC `G84`/`G74` (tapping, bisa dengan `G95` feed per putaran), `G85`, `G86`, `G88`, `G89` (boring) dan `G76` (fine boring dengan geser `Q`); SIEMENS `CYCLE84` (tapping, pitch dari `PIT` atau `MPIT`) dan `CYCLE85` (boring dengan `FFR`/`RFF`). Bidang `G18` (ZX) dan `G19` (YZ) untuk busur `G2/G3` dengan `I/J/K` atau `R`. Kompensasi radius tetap hanya di G17. Spindel terbalik saat tapping dan orientasi spindel G76/G87 tidak dimodelkan, dan `G87` belum didukung.

**Laporan verifikasi (tab Ringkasan):** tombol *Buat laporan verifikasi* menjalankan seluruh program tanpa animasi, lalu menampilkan hasil LULUS/PERLU DICEK/GAGAL, waktu siklus, jarak feed dan rapid, material terambil, rincian per pahat (waktu, Z terdalam, RPM, feed maksimum, selisih H dan L), semua alarm (rapid ke material, potong tanpa spindel, tabrakan ragum/meja) dan peringatan parser. Bisa disalin atau diunduh sebagai `.txt`.

**Impor pahat dari komentar:** tombol di tab Pahat (dan otomatis saat membuka file `.nc`) membaca komentar header seperti `(T1 D=10. ENDMILL / T3 D=6. BOR)` atau `; T2 BALL D6` untuk mengisi diameter dan jenis pahat. Ukuran stok di komentar (mis. `(STOK 120X80X25)`) ikut diterapkan bila dalam batas simulator.

**Ukuran stok bisa diatur (tab Ringkasan):** P (X) dan L (Y) 20–140 mm, T (Z) 5–35 mm. Stok berpusat di X0 Y0 dengan sisi atas di Z0, dan program tetap lewat offset G54–G59. Ragum, rahang, paralel, dan deteksi tabrakan menyesuaikan ukuran stok. Z-map memakai grid persegi pada sisi terpanjang.

**Pemeriksa gaya post (tab Ringkasan):** setiap program diperiksa untuk pola yang sering bermasalah pada keluaran post processor, dengan tingkat tinggi/sedang/rendah dan lompat ke baris saat diklik. Tinggi: potong tanpa spindel, potong pertama setelah ganti pahat tanpa `G43`, titik akhir busur tidak tepat di lingkaran (FANUC biasanya alarm P/S 20). Sedang: baris pengaman awal tidak lengkap (`G17 G40 G49 G80 G90 G21`), `M6` tidak di Z home, `M3` tanpa `S`, `G0` turun ke Z negatif atau bergerak di XY pada Z rendah. Rendah: `M6` atau `M30` tanpa `M5`, tanpa `M30`, `G43 H` tidak sama dengan nomor T. Hasilnya ikut di laporan verifikasi.

**SIEMENS lanjutan:** R-parameter (`R1=10`, `R2=R1*2+5`), variabel `DEF REAL/INT/BOOL`, ekspresi di alamat (`X=R1+LEN`, `CR=..`), operator `+ - * / MOD DIV`, perbandingan, `AND OR XOR NOT`, fungsi `SIN COS TAN ASIN ACOS ATAN2 SQRT ABS TRUNC ROUND POT EXP LN`. Alur program: `IF/ELSE/ENDIF`, `WHILE/ENDWHILE`, `FOR..TO/ENDFOR`, `GOTOF/GOTOB/GOTO`, `IF cond GOTOF label`, label `NAMA:`. Subprogram: `PROC nama(REAL a,REAL b)` ... `RET`/`M17` di file yang sama, dipanggil `nama(1,2)` dengan pengulangan `P`. `TRANS`/`ATRANS` (geser), `ROT`/`AROT RPL=` (putar di G17; tanpa argumen membatalkan). Siklus: `POCKET3` (kantong persegi panjang), `POCKET4` (kantong bulat) dengan kasar konsentris dan finishing tepi, `HOLES1` (baris) dan `HOLES2` (lingkaran) bersama `MCALL`. Belum didukung: `CYCLE72`, `SCALE`/`MIRROR`, sudut `STA` pada `POCKET3`.

**MAZAK:** pilih kontroler "MAZAK (mode EIA/ISO)". Mode ISO Mazak (Matrix, Nexus, SmoothX/G) dibaca dengan aturan yang sama seperti FANUC (G43 H, G41/G42, G81-G89, Macro B, G54.1, dan seterusnya), dengan contoh `MAZAK · Mode ISO`. Program MAZATROL (percakapan) tidak bisa disimulasikan, dan simulator memberi peringatan bila file terlihat seperti MAZATROL. Perbedaan khusus Mazak di luar subset FANUC belum dimodelkan.

**Gaya penulisan CAM:** FANUC `G00/G01/M03`, nol di depan, tanpa spasi (`G01X10.Y10.F800.`), blok skip `/`, komentar `(MSG,..)`. SIEMENS `T="NAMA"` (dipetakan ke nomor sesuai urutan), `CR=` radius busur, `X=AC(..)`/`X=IC(..)`, `I=AC(..) J=AC(..)` (pusat busur absolut). Prosedur Siemens yang belum didukung (mis. `CYCLE72`, `CYCLE800`) dilewati dengan peringatan jelas.

**Kode lanjutan FANUC:** `G54.1 Pn` (offset benda kerja tambahan 1–48, diisi lewat `G10 L20 Pn X Y Z`), `G52` (geser koordinat lokal), `G92`/`G92.1` (set dan batalkan nol program di titik sekarang), `G68`/`G69` (rotasi koordinat di G17 dengan pusat `X Y` dan sudut `R`, termasuk pusat busur), `G73` (bor peck cepat), `G66`/`G67` (panggil makro modal setelah tiap gerakan, argumen dari blok G66 dan blok gerakan), `G43.4/G43.5` (diperlakukan seperti `G43`, ada catatan), `G05`/`G05.1`/`G08` (diterima, tidak berpengaruh pada geometri), blok skip `/` dan `/1` (dianggap mati sehingga baris dijalankan). Belum didukung: `G87` (bor belakang, karena Z-map tidak bisa memodelkan pemotongan dari bawah) dan `G51`/`G50` (skala).

Belum didukung: kompensasi radius G41/G42, sumbu rotari (5-axis), bubut. Variabel kosong (vacant) dianggap 0.
