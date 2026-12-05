# BR Running Logo — V0.3.1 Beta

Source FFGL transparan untuk menjalankan beberapa logo seperti running text di
Resolume Arena/Avenue Windows. Original effect by **BELAJAR RESOLUME**.

## Fitur

- Memilih satu atau beberapa logo sekaligus melalui `Manage Logos`.
- Mendukung PNG transparan, JPG/JPEG, dan BMP.
- Mengatur urutan logo, menghapus logo, dan membersihkan seluruh daftar.
- `Original / Individual Size` mempertahankan perbedaan ukuran antarfoto.
- `Similar Height` menyamakan tinggi seluruh logo.
- `Similar Width` menyamakan lebar seluruh logo.
- Editor per-logo langsung di panel Resolume dengan pilihan logo dan nama file aktif.
- Width dan Height manual per logo dengan hasil yang langsung terlihat di output.
- Masking/crop per-logo untuk sisi Left, Right, Top, dan Bottom tanpa mengubah PNG asli.
- Alignment Top, Center, atau Bottom.
- `Logo Gap` untuk jarak antarlogo.
- `Loop End Gap` khusus untuk jarak logo terakhir menuju logo pertama.
- Static, Left, Right, Up, Down, Bounce X, dan Bounce Y.
- `Static X` mempertahankan logo dalam susunan horizontal dan `Static Y` dalam susunan vertikal.
- Animasi per-logo: Scale Sequence, Scale Random, Floating X, Floating Y, Wave, dan Fade Sequence.
- Logo Stroke yang mengikuti siluet/transparansi PNG, bukan kotak file.
- Logo Glow dengan pilihan Static, Breathing, Sequence, dan Random.
- Animasi logo, stroke, dan glow dapat digunakan pada mode Static maupun Running.
- Speed, Start, Pause, Resume, dan Restart.
- Animation In/Out Scroll X/Y, invert, dan Play Out.
- Box width/height, padding, opacity, rounded corner, warna, dan stroke.
- Position serta rotasi 0/90/180/270 derajat.
- Output alpha/transparan untuk digunakan pada layer tersendiri.

## Build melalui GitHub

1. Buat repository GitHub kosong atau gunakan repository khusus BR Running Logo.
2. Upload **semua isi folder ini**, termasuk folder `.github`.
3. Buka tab **Actions** lalu pilih **Build BR Running Logo**.
4. Klik **Run workflow**.
5. Setelah selesai, unduh artifact `BR-Running-Logo-Windows-v0.3.1-beta`.

GitHub Actions akan menghasilkan satu file plugin Windows x64 tanpa perlu
Visual Studio pada komputer Anda.

## Instalasi

1. Tutup Resolume.
2. Salin `BR Running Logo.dll` ke folder plugin FFGL Resolume.
3. Buka Resolume kembali.
4. Masuk ke panel **Sources**, cari **BR Running Logo**, lalu tarik ke clip.

Lokasi yang umum digunakan:

`Documents\\Resolume Arena\\Extra Effects`

## Cara menggunakan

1. Buka grup `Logo Setting`.
2. Klik `Manage Logos`.
3. Klik `Add Logos`, pilih satu atau banyak file.
4. Susun daftar menggunakan `Move Up` dan `Move Down`.
5. Klik `Apply Logos`, lalu tutup popup. Popup hanya dipakai untuk mengelola file dan urutannya.
6. Buka grup `Per Logo Editor — Live` pada panel Resolume.
7. Pilih nomor logo melalui `Edit Logo`; periksa nama file pada `Selected Logo Name`.
8. Gerakkan `Selected Width`, `Selected Height`, atau Crop Left/Right/Top/Bottom. Hasilnya diperbarui langsung pada output.
9. Gunakan `Reset Selected Logo` untuk mengembalikan logo terpilih ke ukuran dan crop awal.
10. Atur Direction, Speed, Logo Gap, Loop End Gap, ukuran global, alignment, dan box.

## Static Animated Logos

1. Pada grup `Animation`, pilih `Direction: Static X` untuk susunan horizontal atau `Static Y` untuk susunan vertikal.
2. Buka `Logo Animation — Static & Running`.
3. Pilih `Scale Sequence`, `Scale Random`, `Floating X`, `Floating Y`, `Wave`, atau `Fade Sequence`.
4. Atur `FX Speed`, `FX Amount`, `Logo Delay`, dan `Reverse Sequence`.
5. Animasi yang sama tetap dapat dipakai ketika Direction diubah menjadi Left, Right, Up, Down, atau Bounce.

## Stroke dan Glow Logo

- Aktifkan `Logo Stroke`, lalu atur Width, Color, dan Opacity.
- Aktifkan `Logo Glow`, lalu pilih Static, Breathing, Sequence, atau Random.
- `Glow Size` mengatur sebaran cahaya dan `Glow Intensity` mengatur kekuatannya.
- Stroke dan glow membaca alpha logo PNG sehingga mengikuti bentuk logo.

## Perbedaan pengaturan ukuran

- **Original / Individual:** ukuran relatif setiap file dipertahankan. Logo
  beresolusi besar tetap lebih besar dari logo beresolusi kecil.
- **Similar Height:** semua logo menggunakan tinggi dasar yang sama.
- **Similar Width:** semua logo menggunakan lebar dasar yang sama.
- **Per-logo Width/Height:** koreksi manual setelah normalisasi untuk menyamakan
  bobot visual logo yang bentuknya sangat berbeda.
- **Crop Left/Right/Top/Bottom:** memangkas area transparan atau ruang kosong
  pada setiap logo tanpa menyunting file sumber.
- **Global Logo Scale:** memperbesar atau memperkecil seluruh rangkaian tanpa
  mengubah perbandingan ukuran antarlogo.

## Penyimpanan file

Plugin menyimpan alamat file logo ke composition/preset. Jangan memindahkan atau
menghapus file setelah digunakan. File yang hilang akan dilewati agar source
tidak membuat Resolume crash. Untuk memindahkan project ke komputer lain,
salin logo dan pilih ulang file melalui `Manage Logos`.

## Catatan Beta

- Target awal: Windows 10/11 x64 dan Resolume 7.23.2 atau lebih baru.
- Maksimum atlas internal 8192 px; rangkaian yang terlalu panjang akan
  diperkecil otomatis agar tetap aman untuk GPU.
- Popup Logo Manager berjalan pada UI thread terpisah agar tidak memblokir
  antarmuka dan render Resolume.
- Uji terlebih dahulu dengan GPU, resolusi composition, serta jumlah logo yang
  biasa digunakan sebelum dipakai pada live show penting.

## Credit

**Effect by Belajar Resolume**

## Changelog

### V0.3.1 Beta

- Memisahkan mode diam menjadi `Static X` horizontal dan `Static Y` vertikal.
- Memisahkan animasi floating menjadi `Floating X` kiri–kanan dan `Floating Y` atas–bawah.
- Mempertahankan nilai parameter v0.3.0 agar preset lama tidak berubah perilakunya.

### V0.3.0 Beta

- Menambahkan Static Animated Logos.
- Menambahkan Scale Sequence, Scale Random, Floating, Wave, dan Fade Sequence.
- Menambahkan pengaturan speed, amount, delay, serta reverse sequence.
- Menambahkan stroke logo berbasis alpha.
- Menambahkan glow logo Static, Breathing, Sequence, dan Random.
- Efek baru bekerja pada logo diam maupun logo yang sedang running.
- Mempertahankan indeks parameter versi sebelumnya agar preset lama tetap kompatibel.

### V0.2.1 Beta

- Memindahkan pemilihan, resize, dan crop per-logo ke panel parameter Resolume.
- Membuat perubahan Width, Height, Crop Left, Right, Top, dan Bottom tampil secara live.
- Menampilkan nama file logo yang sedang diedit.
- Menambahkan tombol `Reset Selected Logo`.
- Menyederhanakan popup `Manage Logos` agar fokus pada tambah, hapus, dan urutan file.

### V0.2.0 Beta

- Menambahkan mode `Similar Width`.
- Menambahkan dropdown pemilihan logo di Logo Manager.
- Menampilkan resolusi asli logo terpilih.
- Menambahkan Width dan Height manual per logo.
- Menambahkan masking/crop Left, Right, Top, dan Bottom per logo.
- Menyimpan seluruh koreksi per-logo ke composition/preset.

### V0.1.1 Beta

- Memperbaiki konflik nama fungsi `clamp01` dengan FFGL SDK yang menyebabkan
  Build Release gagal.
- Membersihkan warning konversi ID kontrol Windows ke `HMENU` pada Logo Manager.
