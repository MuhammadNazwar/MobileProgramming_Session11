# Session 11 - Aplikasi Camera Timestamp, Weather, Location

## 1. Identitas Mahasiswa
**Muhammad Nazwar Abdillah Putra** - 41155050240029

## 2. Deskripsi Proyek
<p align="justify">
Aplikasi Camera Timestamp, Weather, Location merupakan proyek pengembangan aplikasi mobile menggunakan framework React Native dan Expo dengan bahasa pemrograman TypeScript. Praktikum ini bertujuan untuk mengintegrasikan fitur perangkat keras (kamera dan GPS), layanan cuaca gratis tanpa API key dari Open-Meteo, serta penyimpanan gambar ber-watermark langsung ke galeri perangkat.
</p>
<p align="justify">
Dalam aplikasi ini, pengguna dapat mengambil foto menggunakan kamera belakang maupun kamera depan dengan overlay informasi secara real-time. Aplikasi secara otomatis mengambil waktu dan tanggal saat ini, koordinat GPS serta nama lokasi (jalan, kecamatan, kota) melalui reverse geocoding, dan data suhu serta kondisi cuaca terkini dari Open-Meteo API. Setelah foto diambil, aplikasi membungkus hasil foto beserta kartu metadata dan watermark <strong>"Developed by Nazwar"</strong> ke dalam satu gambar utuh menggunakan <code>react-native-view-shot</code>, lalu menyimpannya langsung ke galeri perangkat melalui <code>expo-media-library</code>.
</p>

## 3. Fitur Utama
- **Live Camera & Switch Camera:** Mengambil foto menggunakan `CameraView` (`expo-camera`) dengan dukungan pergantian kamera belakang dan depan.
- **Real-Time Timestamp:** Menampilkan hari, tanggal, dan jam secara langsung dalam format lokal Indonesia (`id-ID`) yang diperbarui setiap detik.
- **GPS Coordinates & Reverse Geocoding:** Mengambil titik koordinat (`latitude`, `longitude`) dan menerjemahkannya menjadi nama jalan, kecamatan, dan kota menggunakan `expo-location`.
- **Current Weather & Temperature (Open-Meteo):** Mengambil suhu udara (`°C`) serta memetakan kode cuaca WMO ke label bahasa Indonesia (*Cerah*, *Cerah Berawan*, *Berawan*, *Berkabut*, *Gerimis*, *Hujan*, *Salju*, *Badai Petir*) tanpa API key.
- **Refresh Metadata:** Tombol *Refresh Info* untuk memperbarui lokasi dan cuaca secara manual kapan saja.
- **Photo Stamp & Custom Watermark:** Membungkus hasil foto bersama overlay informasi jam, lokasi, koordinat, cuaca, serta watermark **"Developed by Nazwar"** menggunakan `react-native-view-shot`.
- **Save to Gallery:** Menyimpan hasil foto yang sudah tertempel watermark menjadi satu file `.jpg` utuh ke galeri perangkat menggunakan `expo-media-library`.
- **Permission & Error Handling:** Penanganan izin kamera, lokasi, dan galeri serta notifikasi apabila terjadi kegagalan saat memuat lokasi/cuaca atau menyimpan foto.

## 4. Teknologi yang Digunakan
| Teknologi | Kegunaan |
|---|---|
| React Native | Framework untuk pengembangan aplikasi mobile |
| Expo | Platform dan tool untuk mempermudah pengembangan serta menjalankan aplikasi React Native |
| TypeScript (`.tsx`) | Bahasa pemrograman untuk implementasi logika dan komponen aplikasi |
| `expo-camera` | Mengakses kamera perangkat dan mengambil foto melalui `CameraView` |
| `expo-location` | Mengambil koordinat GPS dan melakukan reverse geocoding nama lokasi |
| `expo-media-library` | Menyimpan hasil foto ber-watermark ke galeri perangkat |
| `react-native-view-shot` | Melakukan capture gabungan foto dan overlay kartu metadata menjadi satu gambar utuh |
| Open-Meteo API | Layanan gratis tanpa API key untuk mengambil data suhu dan kondisi cuaca terkini |
| VS Code / VSCodium | Code editor untuk menulis dan mengelola kode program |
| Node.js & npm | Lingkungan runtime dan pengelolaan dependency proyek |

## 5. Cara Instalasi dan Menjalankan Aplikasi
**Persyaratan:**
- Node.js (LTS) dan npm.
- Expo CLI melalui `npx`.
- VS Code / VSCodium atau code editor lainnya.
- Aplikasi **Expo Go** pada perangkat Android/iOS (atau emulator Android).
**Langkah-langkah instalasi:**
1. Clone repository dari GitHub.
   ```bash
   git clone https://github.com/MuhammadNazwar/MobileProgramming_Session11.git
   ```
2. Masuk ke direktori proyek.
   ```bash
   cd MobileProgramming_Session11
   ```
3. Instal seluruh dependency yang dibutuhkan.
   ```bash
   npm install
   ```
4. *(Opsional)* Verifikasi tipe TypeScript.
   ```bash
   npm run typecheck
   ```
5. Jalankan aplikasi menggunakan Expo.
   ```bash
   npx expo start
   ```
   *(Jika HP dan komputer berada di jaringan berbeda, gunakan `npx expo start --tunnel`)*
6. Setelah Expo berhasil dijalankan, scan QR Code menggunakan aplikasi **Expo Go** pada perangkat Android/iOS Anda.
7. Berikan izin **Kamera**, **Lokasi**, dan **Galeri** ketika diminta, lalu ambil foto dan tekan **Simpan ke Galeri**.

## 6. Repository
**File utama:**
| Nama File | Keterangan |
|---|---|
| `App.tsx` | File utama aplikasi yang berisi implementasi kamera, overlay timestamp, lokasi, cuaca Open-Meteo, watermark, preview foto, dan simpan ke galeri |
| `index.ts` | Entry point aplikasi yang mendaftarkan root component Expo |
| `app.json` | File konfigurasi aplikasi Expo beserta izin plugin `expo-camera`, `expo-location`, dan `expo-media-library` |
| `package.json` | File yang berisi informasi proyek, dependency, dan script perintah aplikasi |
| `tsconfig.json` | File konfigurasi TypeScript |
| `README.md` | Dokumentasi lengkap proyek |

## 7. Download Aplikasi
Anda dapat mengunduh source code proyek atau file installer aplikasi melalui tautan di bawah ini:

- **Download Source Code (ZIP):**  
  [![Download Source Code](https://img.shields.io/badge/Download-Source%20Code%20(.zip)-0284c7?style=for-the-badge&logo=github)](https://github.com/MuhammadNazwar/MobileProgramming_Session11/archive/refs/heads/main.zip)
- **Download APK Android (GitHub Releases):**  
  [![Download APK](https://img.shields.io/badge/Download-APK%20Android-16a34a?style=for-the-badge&logo=android)](https://github.com/MuhammadNazwar/MobileProgramming_Session11/releases/latest)

**Catatan cara penggunaan file unduhan:**
1. **Via APK (Releases):** Unduh file `.apk` dari halaman [Releases](https://github.com/MuhammadNazwar/MobileProgramming_Session11/releases), aktifkan izin *Install from Unknown Sources* di perangkat Android Anda, lalu instal aplikasi.
2. **Via Source Code + Expo Go:** Ekstrak file `.zip`, jalankan `npm install` dan `npx expo start`, lalu scan QR Code menggunakan aplikasi **Expo Go**.

## 8. Dokumentasi dan Demo
### A. Tampilan
<img width="350" height="1600" alt="image" src="https://github.com/user-attachments/assets/5be7bea1-6413-4e8b-91b5-1e87b3517281" />
<img width="350" height="1600" alt="image" src="https://github.com/user-attachments/assets/46211a8c-691c-4faf-bc3a-967bdfa07b38" />
<img width="350" height="1600" alt="image" src="https://github.com/user-attachments/assets/b2098014-2170-44dd-aed4-37bc6f88d8d1" />

### B. Hasil
<img width="350" height="1599" alt="image" src="https://github.com/user-attachments/assets/df97460a-2360-45a2-bb4a-9264df7f0c98" />
<img width="350" height="1599" alt="image" src="https://github.com/user-attachments/assets/d804c3ad-a0c3-44c7-a174-b17cfd42b032" />
<img width="350" height="1599" alt="image" src="https://github.com/user-attachments/assets/20bfb8fa-50b6-4fb3-a009-0c609dff0a84" />

---

## Kesimpulan
<p align="justify">
Melalui praktikum Session 11 ini, mahasiswa dapat memahami integrasi berbagai modul native perangkat mobile dengan layanan API eksternal menggunakan React Native, Expo, dan TypeScript. Pengembangan aplikasi Camera Timestamp, Weather, Location memberikan pemahaman praktis mengenai penggunaan <code>expo-camera</code> untuk pengambilan gambar, <code>expo-location</code> untuk mendapatkan koordinat GPS dan nama alamat melalui reverse geocoding, serta pemanfaatan Open-Meteo API untuk menampilkan suhu dan kondisi cuaca secara dinamis tanpa API key.
</p>
<p align="justify">
Selain itu, praktikum ini juga melatih teknik penggabungan antarmuka overlay informasi dan gambar menjadi satu file foto utuh menggunakan <code>react-native-view-shot</code> serta penyimpanannya ke galeri perangkat dengan <code>expo-media-library</code>. Proyek ini menunjukkan bagaimana fitur perangkat keras dan layanan cloud dapat dipadukan menjadi aplikasi dokumentasi lapangan yang fungsional dan informatif.
</p>
