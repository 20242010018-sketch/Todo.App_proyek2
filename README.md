<img width="300" alt="WhatsApp Image 2026-12-17 at 14 37 17" src="https://github.com/user-attachments/assets/6d570157-917d-4794-9b82-1cdb0c30db0a" />

# Todo.App_proyek2
# My Tasks (`TodoApp`)

Aplikasi To-Do List berbasis **React Native (Expo)** dengan tampilan **Burgundy Premium Theme** yang minimalis, modern, dan responsif, serta penyimpanan data lokal persisten menggunakan `AsyncStorage`.

## Fitur Utama

- **Tambah Tugas**: Tambahkan tugas baru melalui kolom input dan tombol plus (`+`) atau langsung melalui tombol *submit* pada keyboard.
- **Tandai Selesai**: Ketuk kartu tugas untuk mengubah status antara belum selesai dan selesai, lengkap dengan animasi checkbox dan teks dicoret.
- **Edit Judul Tugas (Tekan Lama)**: Tekan lama (*long press*) pada kartu tugas untuk membuka dialog edit judul dengan tombol **Simpan** dan **Batal**, serta validasi agar judul tidak kosong.
- **Konfirmasi Hapus Tugas**: Menghapus tugas menampilkan dialog konfirmasi `Alert.alert` dengan opsi **Batal** dan **Hapus**.
- **Filter Tugas Dinamis**: Saring daftar tugas berdasarkan kategori **Semua**, **Belum Selesai**, atau **Selesai** dengan indikator visual pada filter aktif.
- **Hapus yang Selesai**: Bersihkan seluruh tugas berstatus selesai sekaligus dengan konfirmasi `Alert.alert` (dan menampilkan pemberitahuan jika belum ada tugas yang selesai).
- **Dashboard Ringkasan & Progress Indicator**: Menampilkan jumlah **Total Tugas**, **Belum Selesai**, dan **Selesai**, serta *progress bar* teranimasi yang menghitung persentase penyelesaian secara otomatis.
- **Empty State Kontekstual**: Menampilkan ilustrasi dan pesan ramah ketika daftar tugas kosong atau tidak ada tugas yang cocok dengan filter aktif.
- **Penyimpanan Lokal Persisten**: Data tugas otomatis dimuat dan disimpan ke perangkat menggunakan `@react-native-async-storage/async-storage` dengan kunci `daftar-tugas`.

## Tema Warna (Burgundy Premium)

| Peran | Kode Hex |
| --- | --- |
| Burgundy Utama | `#800020` |
| Deep Burgundy | `#4A001F` |
| Burgundy Soft | `#A63D57` |
| Background | `#F8F4F5` |
| Card | `#FFFFFF` |
| Teks Utama | `#2D1820` |
| Teks Sekunder | `#8C7880` |
| Success | `#3D8063` |
| Danger | `#C0394B` |

## Teknologi yang Digunakan

- **Expo** (`~58.1.3`)
- **React** (`19.3.0`)
- **React Native** (`0.88.2`)
- **AsyncStorage** (`@react-native-async-storage/async-storage` `2.2.0`)
- **Expo Status Bar** (`~58.0.6`)

## Struktur Proyek

```text
TodoApp/
├── assets/          # Ikon aplikasi dan aset gambar
├── App.js           # Komponen utama, logika tugas, penyimpanan, dan UI
├── app.json         # Konfigurasi Expo
├── index.js         # Entry point aplikasi
└── package.json     # Dependensi dan skrip npm
```

## Cara Menjalankan

1. Masuk ke direktori proyek:

   ```bash
   cd TodoApp
   ```

2. Pasang dependensi (jika belum):

   ```bash
   npm install
   ```

3. Jalankan server pengembangan Expo:

   ```bash
   npx expo start
   ```

   Atau jalankan langsung ke target platform:

   ```bash
   npm run android   # Jalankan di Android
   npm run ios       # Jalankan di iOS
   npm run web       # Jalankan di Web
   ```

## Panduan Penggunaan Singkat

- **Menambah tugas**: Ketik judul tugas pada kolom *"Tulis tugas baru..."*, lalu tekan tombol `+`.
- **Menyelesaikan tugas**: Ketuk kartu tugas satu kali.
- **Mengedit judul tugas**: Tekan dan tahan (*long press*) kartu tugas, ubah judul, lalu tekan **Simpan**.
- **Menghapus satu tugas**: Tekan ikon tempat sampah di sebelah kanan kartu tugas, lalu konfirmasi **Hapus**.
- **Menghapus semua tugas selesai**: Tekan tombol **Hapus yang Selesai** di atas daftar tugas.
