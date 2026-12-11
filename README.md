# CNC-simulator

Prototipe simulator CNC milling 3 sumbu yang berjalan di browser (satu file, `index.html`).

- Parser G-code untuk dialek **FANUC** dan **SIEMENS** (G0/G1/G2/G3, G4, G28, G54–G59, G81/G82/G83, G90/G91, G98/G99, M-code umum, `MCALL` dan `CYCLE81/82/83`).
- Simulasi pengikisan material dengan **Z-map** (heightmap, 192–448 sel per sisi), tampilan 3D Three.js dengan mesin gantry, ragum, serpihan, dan lintasan alat.
- Deteksi alarm: G0 menabrak material, memotong tanpa spindel, tabrakan pahat dengan ragum atau meja.
- Kontrol: putar/jeda, satu baris, reset, kecepatan, seek ke titik mana pun di program, mode warna kedalaman.

Buka `index.html` di browser (butuh internet untuk memuat Three.js dari CDN).

Belum didukung: kompensasi radius G41/G42, makro dan variabel, sumbu rotari (5-axis), bubut.
