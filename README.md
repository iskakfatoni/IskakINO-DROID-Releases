# IskakINO-Droid

Lingkungan pengembangan terpadu (IDE) berbasis Android untuk mikrokontroler **Arduino (AVR)** dan **ESP32** dengan dukungan kompilasi langsung di perangkat (*on-device*) serta pengunggahan firmware melalui **USB OTG**.

## Fitur Utama

- **Editor Kode C++ / INO**
  - Pewarnaan sintaks C++/Arduino, penomoran baris, serta dukungan proyek multi-berkas (`.ino`, `.cpp`, `.c`, `.h`, `.hpp`).
  - Dilengkapi **Quick Symbol Bar**, riwayat **Undo / Redo**, dan fitur **Find & Replace** dengan indikator posisi kursor.
- **Sketch Manager & Pembaca Example Library**
  - Pengelolaan proyek sketch: membuat sketch baru, membuka, mengubah nama, menggandakan, menghapus, mengimpor (`.zip` / `.ino`), serta mengekspor sketch ke format `.zip`.
  - Pengelolaan berkas di dalam sketch aktif (tambah, ubah nama, dan hapus berkas).
  - Pemindaian dan pembacaan contoh kode (*Library Examples*) dari direktori `examples/` pada library yang terpasang, lengkap dengan pratinjau kode (*read-only*) dan opsi menyalin langsung ke workspace.
- **Library Manager**
  - Pencarian library Arduino menggunakan indeks bawaan maupun pembaruan indeks secara daring.
  - Instalasi library dari tautan URL atau berkas `.zip` lokal, serta penghapusan library terpasang.
- **Kompilasi Native AVR & ESP32**
  - Kompilasi native ARM64 langsung di perangkat Android menggunakan toolchain AVR (`avr-gcc` / `avr-g++`) dan ESP32 (`xtensa-esp-elf-gcc` / `g++`).
  - Mendukung pengunduhan ESP32 SDK maupun instalasi SDK luring melalui berkas `.zip`.
- **Manajemen Board & Port USB OTG**
  - Dukungan profil board Arduino (Uno, Nano, Mega) dan ESP32 (Dev Module, ESP32-S3).
  - Deteksi perangkat USB OTG secara otomatis (*hotplug* dan identifikasi *VID/PID* untuk chip CP210x, CH340/CH9102/CH343, FTDI, Prolific, serta Espressif Native USB).
- **USB OTG Flasher**
  - Pengunggahan firmware langsung melalui USB OTG menggunakan protokol **STK500** (AVR) dan **esptool ROM Bootloader** (ESP32), serta opsi *flash* berkas `.hex` / `.bin` lokal.
- **USB Serial Monitor & Serial Plotter**
  - Pemantauan komunikasi serial waktu nyata dengan pengaturan *baud rate*, *line buffering*, penanda waktu (*timestamp*), *auto-scroll*, pilihan *line ending* (`NL+CR`, `NL`, `CR`, `None`), serta fitur salin dan bagikan log.
  - Mode **Serial Plotter** untuk memvisualisasikan grafik data numerik multi-channel (hingga 6 channel) secara langsung.
- **Console Output & Pembaruan Aplikasi**
  - Panel konsol yang dapat disesuaikan tingginya (*draggable*) disertai tombol **Copy** dan **Share** untuk membagikan log kompilasi/unggah ke aplikasi lain.
  - Pemeriksaan dan pemasangan pembaruan aplikasi melalui GitHub Releases.

## Struktur Proyek

```text
app/src/main/java/com/iskakfatoni/iskakino_droid/
├── compiler/   # Layanan kompilasi native AVR & ESP32 serta manajemen SDK
├── data/       # Pengelolaan workspace sketch, library, profil board, dan pembaruan aplikasi
├── flasher/    # Implementasi protokol flashing AVR STK500, ESP32 esptool, dan parser HEX/ELF
├── hardware/   # Manajemen koneksi dan driver USB OTG serial
└── ui/         # Antarmuka Jetpack Compose (Editor, Sketch Manager, Library Manager, Serial Monitor/Plotter, Console)
```

## Ketentuan Pengembangan

Lihat [PROJECT_RULES.md](PROJECT_RULES.md) untuk pedoman lengkap alur kerja dan versi rilis:
- Perubahan kode di-commit dan di-push ke cabang `main` secara berkala tanpa membuat GitHub Release secara otomatis.
- Pembuatan GitHub Release beserta aset APK hanya dilakukan apabila diminta secara eksplisit oleh pengguna.
