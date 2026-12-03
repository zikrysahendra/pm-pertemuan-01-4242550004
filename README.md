# Flutter Hello World - Pertemuan 01

## 1. Identitas

| Keterangan | Informasi |
|---|---|
| Nama | M. Zikry Sahendra Chan |
| NIM | 4242550004 |
| Kelas | PSIK - 24C |
| Mata Kuliah | Pemrograman Mobile |


## 2. Fitur Aplikasi

Aplikasi Hello World memiliki beberapa komponen:

- Menampilkan tulisan Hello, World!
- Menampilkan nama, NIM, dan kelas mahasiswa.
- Menggunakan widget Icon dan CircleAvatar.
- Menggunakan ElevatedButton sebagai tombol interaktif.
- Menampilkan pesan SnackBar ketika tombol ditekan.

## 3. Tampilan Aplikasi

![Aplikasi Hello World](screenshots/aplikasi-hello-world.png)

## 4. Lingkungan Pengembangan

### Flutter Version

Hasil perintah `flutter --version`:

```text
Flutter 3.50.1 • channel stable
Framework • revision ae9b586f34
Engine • revision 4d35714800
Tools • Dart 3.14.0 • DevTools 2.61.0
```

### Flutter Doctor

`flutter doctor`.

![Flutter Doctor](screenshots/flutter-doctor.png)

## 5. Kendala dan Solusi

Selama proses pengembangan aplikasi, terdapat beberapa kendala yang ditemukan:

### Kendala 1: Download Android Emulator Gagal

**Masalah:** Proses pengunduhan Android System Image melalui Android Studio mengalami kegagalan dengan pesan `Read timed out`. Hal ini menyebabkan instalasi emulator tidak berhasil diselesaikan.

**Solusi:** Menggunakan smartphone Android melalui USB Debugging sebagai alternatif pengujian. Selanjutnya, proses instalasi Android Emulator dicoba kembali hingga berhasil dijalankan.

### Kendala 2: Android NDK Tidak Ditemukan

**Masalah:** Ketika menjalankan aplikasi Flutter, proses build gagal karena Android SDK belum memiliki NDK versi `28.2.13676358`. Pesan error yang muncul adalah `Package ndk not found`.

**Solusi:** Menginstal Android NDK versi `28.2.13676358` melalui SDK Manager pada Android Studio. Setelah instalasi selesai, menjalankan `flutter clean`, `flutter pub get`, dan `flutter run` kembali hingga aplikasi berhasil dijalankan.

## 6. Perbandingan Native, Hybrid, dan Cross-platform

Pengembangan aplikasi mobile dapat dilakukan melalui pendekatan Native, Hybrid, dan Cross-platform. Ketiganya memiliki perbedaan dalam teknologi, proses pengembangan, serta hasil aplikasi yang dihasilkan.

Native merupakan pendekatan pengembangan aplikasi menggunakan bahasa dan tools khusus untuk sistem operasi tertentu. Android umumnya menggunakan Kotlin atau Java, sedangkan iOS menggunakan Swift. Pendekatan ini cocok untuk aplikasi perbankan yang membutuhkan performa tinggi, keamanan, dan integrasi mendalam dengan fitur perangkat.

Hybrid merupakan pendekatan yang menggabungkan teknologi web seperti HTML, CSS, dan JavaScript ke dalam sebuah aplikasi yang dijalankan melalui WebView atau wadah native. Contoh penggunaannya adalah aplikasi katalog produk sederhana yang sebagian besar menampilkan konten web dan tidak membutuhkan banyak interaksi dengan perangkat.

Cross-platform memungkinkan pengembang membuat aplikasi untuk beberapa sistem operasi menggunakan satu basis kode. Flutter dan React Native merupakan contoh teknologi yang menggunakan pendekatan ini. Pendekatan tersebut cocok untuk aplikasi pemesanan makanan yang perlu tersedia di Android dan iOS dengan fitur serta tampilan yang relatif konsisten.

Dengan demikian, pemilihan pendekatan pengembangan perlu disesuaikan dengan kebutuhan aplikasi, target platform, performa, dan sumber daya pengembangan yang tersedia.

## 7. Riwayat Pengembangan

Proses pengerjaan proyek didokumentasikan menggunakan Git dengan beberapa tahapan commit.

| Commit | Keterangan |
|---|---|
| Initial Flutter project and Hello World app | Inisialisasi proyek dan pembuatan aplikasi |
| Add project documentation and environment details | Penambahan dokumentasi proyek |
| Complete README with comparison essay and troubleshooting | Penyelesaian dokumentasi, kendala, dan esai |

## 8. Cara Menjalankan Aplikasi

1. Pastikan Flutter SDK sudah terinstal.
2. Buka folder proyek melalui Visual Studio Code.
3. Hubungkan perangkat Android atau jalankan Android Emulator.
4. Jalankan perintah berikut:

```bash
flutter pub get
flutter run
```
## 9. Penggunaan AI

Membantu dalam error installasi android studio serta penulisan source code