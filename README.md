# IskakINO-Droid Releases

Repositori resmi distribusi APK dan aset SDK untuk **IskakINO-Droid** — IDE Arduino (AVR) & ESP32 berbasis Android dengan kompilasi langsung di perangkat (*on-device*) dan pengunggahan firmware melalui **USB OTG**.

## Unduhan Terbaru (`v1.0.0`)

- **APK Android**: [IskakINO-DROID.v1.0.0.apk](https://github.com/iskakfatoni/IskakINO-DROID-Releases/releases/download/v1.0.0/IskakINO-DROID.v1.0.0.apk)
- **ESP32 SDK (Luring)**: [esp32_sdk.zip](https://github.com/iskakfatoni/IskakINO-DROID-Releases/releases/download/v1.0.0/esp32_sdk.zip)
- **Halaman Rilis**: [Releases v1.0.0](https://github.com/iskakfatoni/IskakINO-DROID-Releases/releases/tag/v1.0.0)

## Daftar Fitur Versi Awal (`v1.0.0`)

- **Editor Kode C++ / INO**: Pewarnaan sintaks C++/Arduino, penomoran baris, proyek multi-berkas (`.ino`, `.cpp`, `.c`, `.h`, `.hpp`), *Quick Symbol Bar*, *Undo/Redo*, dan *Find & Replace*.
- **Sketch Manager & Library Examples**: Buat, buka, ubah nama, gandakan, hapus, impor/ekspor `.zip` & `.ino`, serta telusuri contoh kode dari library terpasang.
- **Library Manager**: Pencarian library dari indeks bawaan/daring serta instalasi library via URL atau berkas `.zip` lokal.
- **Kompilasi Native AVR & ESP32**: Kompilasi langsung di perangkat Android ARM64 menggunakan `avr-gcc`/`g++` dan `xtensa-esp-elf-gcc`/`g++` (mendukung unduhan maupun instalasi `esp32_sdk.zip` luring).
- **Manajemen Board & Port USB OTG**: Profil board Arduino (Uno, Nano, Mega) dan ESP32 (Dev Module, ESP32-S3) dengan deteksi *hotplug* (CP210x, CH340/CH9102/CH343, FTDI, Prolific, Espressif Native USB).
- **USB OTG Flasher**: Pengunggahan firmware melalui USB OTG (protokol STK500 & esptool ROM Bootloader) serta *flash* file `.hex`/`.bin` lokal.
- **USB Serial Monitor & Serial Plotter**: Pemantauan serial waktu nyata (*baud rate*, *timestamp*, *auto-scroll*, *line ending*, salin/bagikan log) serta grafik **Serial Plotter** hingga 6 channel.
- **Console Output & In-App Update**: Panel konsol *draggable* (salin/bagikan log) dan pembaruan aplikasi otomatis melalui halaman rilis ini.

## Kode Sumber

Repositori pengembangan utama: [iskakfatoni/IskakINO-DROID](https://github.com/iskakfatoni/IskakINO-DROID)
