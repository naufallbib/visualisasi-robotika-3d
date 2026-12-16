# Visualisasi Robotika 3D

Dua halaman HTML interaktif untuk belajar robotika secara visual. Tanpa build tool, tanpa install — cukup buka file di browser.

## Isi repo

- `index.html` — halaman utama yang menautkan kedua visualisasi.

### 1. `Robot Penghindar Rintangan 3D.html`

Simulasi 3D robot beroda penghindar rintangan berbasis Arduino Uno, lengkap dengan penjelasan kode dan wiring.

**Fitur simulasi**
- Arena 3D CSS (`preserve-3d`): lantai kotak-kotak hijau, 4 dinding warna berbeda, latar gradasi.
- Robot detail: chasis akrilik, baterai pack, caster wheel, 2 roda TT (ban hitam + rim kuning), motor gearbox, Arduino Uno, L298N, HC-SR04 dengan dua transducer.
- 3 sinar ultrasonik di lantai mengikuti arah hadap robot.
- State mesin: **Maju → Berhenti → Mundur → Putar**; baris kode Arduino yang sedang bekerja disorot otomatis.
- Kontrol: **Jeda**, **Ulangi**, slider **Batas jarak** 15–50 cm (mengubah `BATAS` di kode), **Salin kode**.
- **Tambah rintangan**: ketuk lantai arena.
- **Hapus rintangan**: tekan tombol "Hapus rintangan" lalu ketuk balok (mode toggle).
- **Orbit kamera**: seret arena untuk memutar tampilan 3D.
- Rintangan memakai palet 8 warna.

**Penjelasan yang menyertai**
- Diagram wiring HC-SR04, Arduino Uno, L298N, motor kiri/kanan, baterai.
- Tabel pin (D9 TRIG, D10 ECHO, D5 ENA, D6 ENB, D2–D4/D7 arah motor).
- Penjelasan fungsi `setup()`, `bacaJarak()`, `motor()`, `loop()`.
- Daftar komponen dan catatan rakit.

**Galeri komponen 3D**
8 kartu model 3D berputar (berhenti saat hover) beserta deskripsi dan pin: Arduino Uno, HC-SR04, L298N, Motor DC + roda, Baterai 7–12 V, Chasis akrilik, Roda bebas, Kabel jumper.

### 2. `robotik-dari-kode-ke-gerakan.html`

Penjelasan bertingkat bagaimana bahasa pemrograman diimplementasikan ke robot: dari kode Python/C++ sampai torsi mekanik.

**Isi**
- 8 lapisan stack: niat → bahasa tingkat tinggi → middleware (ROS 2/DDS) → build & toolchain → OS/RTOS → HAL & driver → firmware MCU → elektronika & aktuator → mekanika.
- Tombol **"Jalankan sinyal"** menyalakan lapisan satu per satu turun lalu naik (umpan balik).
- Diagram 3 loop bersamaan: planner 1–10 Hz (Linux), perception 10–30 Hz (GPU), control 1 kHz (MCU).
- Jejak 13 langkah satu perintah `arm.move_joint(2, 90.0)` lengkap dengan sketsa SVG tiap langkah (CDR, trajectory, `ros2_control`, frame CAN, ISR, PID, register PWM, H-bridge, gearbox, encoder kuadratur, umpan balik).
- **Robot 3D live**: lengan robot CSS 3D; tombol **"Gerakkan ke 90°"** menjalankan simulasi loop tertutup (spring-damper, encoder count, duty PWM, fase lapisan). Seret scene untuk memutar kamera.
- Tabel perbandingan bahasa (Python, C++, C, Rust, MicroPython, MATLAB/Simulink), tabel program biasa vs robot, dan jalur belajar bawah-ke-atas.
- Catatan safety: E-stop lewat hardware, bukan software.

## Cara menjalankan

**Online (GitHub Pages):** https://naufallbib.github.io/visualisasi-robotika-3d/

Atau buka salah satu file `.html` langsung di browser (Chrome/Edge/Firefox). Tidak perlu server.

> `Robot Penghindar Rintangan 3D.html` memuat font Google Fonts dari internet; tanpa internet tampilan tetap jalan dengan font sistem.

## Teknologi

- HTML + CSS 3D (`transform-style: preserve-3d`, `perspective`, `rotateX/rotateZ/rotateY`, `translate3d`).
- JavaScript vanilla: simulasi fisika sederhana, raycast 2D untuk sensor ultrasonik, animasi `requestAnimationFrame`.
- Tanpa framework, tanpa library eksternal, tanpa WebGL.

## Kontrol

| Aksi | Cara |
|---|---|
| Tambah rintangan | Klik/tap lantai arena |
| Hapus rintangan | Tekan **Hapus rintangan**, klik balok |
| Putar kamera | Seret arena |
| Ubah batas jarak | Slider 15–50 cm |
| Jalankan hentikan simulasi | **Jeda / Jalankan** |
| Reset | **Ulangi** |
