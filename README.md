## Identitas Mahasiswa

| Keterangan | Data |
|---|---|<img width="720" height="1520" alt="WhatsApp Image 2026-12-19 at 01 16 05" src="https://github.com/user-attachments/assets/5c8bcbb1-c5a5-4786-ae04-047a4670bfc2" />
<img width="720" height="1520" alt="WhatsApp Image 2026-12-19 at 01 16 05" src="https://github.com/user-attachments/assets/c4374ac5-4127-4fee-875d-9fa2b71b5a17" />
<img width="720" height="1520" alt="WhatsApp Image 2026-12-19 at 01 16 05" src="https://github.com/user-attachments/assets/2e871855-6a0a-4d88-8ed3-b3cd7f6539d6" />
<img width="720" height="1520" alt="WhatsApp Image 2026-12-19 at 01 16 05" src="https://github.com/user-attachments/assets/2531eb15-9e03-4e09-bb6e-1918f9558647" />

| Nama | Angger Santiko |
| NIM | 1124160099 |
| Program Studi | Teknik Informatika |
| Kelas | TISE24 Malam |

# Flutter Firebase Authentication & Cloud Messaging

Project ini merupakan aplikasi Flutter untuk mempelajari implementasi Firebase, khususnya Firebase Authentication dan Firebase Cloud Messaging (FCM). Aplikasi dikembangkan untuk memahami proses autentikasi pengguna, pengelolaan FCM Token, serta pengiriman dan penerimaan push notification pada perangkat Android.

## Fitur Aplikasi

- **Firebase Authentication** – Login dan autentikasi pengguna menggunakan akun Firebase.
- **User Dashboard** – Menampilkan informasi profil pengguna setelah berhasil login.
- **FCM Token** – Mendapatkan, menampilkan, dan menyalin FCM Token perangkat.
- **Push Notification** – Menerima notifikasi menggunakan Firebase Cloud Messaging.
- **Data Notification** – Menerima data tambahan dengan kategori `promo` dan menampilkan ikon sesuai kategori.
- **Notification Testing** – Menguji pengiriman notifikasi menggunakan Postman melalui FCM HTTP v1 API.

## Tahapan Pengerjaan

1. Membuat project Flutter dan menghubungkannya dengan Firebase.
2. Mengonfigurasi Firebase Authentication untuk proses login pengguna.
3. Membuat halaman dashboard untuk menampilkan informasi pengguna.
4. Mengintegrasikan Firebase Cloud Messaging pada aplikasi.
5. Mengambil dan menampilkan FCM Token perangkat.
6. Menambahkan fitur salin FCM Token.
7. Mengimplementasikan penerimaan push notification dan penanganan notifikasi.
8. Membuat halaman detail notifikasi dengan data kategori `promo`.
9. Melakukan pengujian pengiriman notifikasi menggunakan Postman.

## Teknologi yang Digunakan

- Flutter
- Dart
- Firebase Core
- Firebase Authentication
- Firebase Cloud Messaging (FCM)
- Flutter Local Notifications
- Postman
- Firebase Cloud Messaging HTTP v1 API

## Cara Menjalankan Project

Pastikan Flutter SDK dan konfigurasi Firebase sudah tersedia.

**1. Clone repository**

```bash
git clone https://github.com/Santiko1908/latihan_firebase2.git
```

**2. Masuk ke folder project**

```bash
cd latihan_firebase_auth
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Jalankan aplikasi**

```bash
flutter run
```

<img width="720" height="1520" alt="image" src="https://github.com/user-attachments/assets/cc5e5cde-750a-4987-9b38-ab74432e51d8" />
<img width="720" height="1520" alt="image" src="https://github.com/user-attachments/assets/8f4e2c45-4cbc-4565-8268-61cb127b6efd" />
<img width="720" height="1520" alt="image" src="https://github.com/user-attachments/assets/4c7c2de4-4308-4e94-b198-ebb5de0f30c8" />


$teks = @'

### 4. Pengiriman Push Notification melalui Web Admin

Admin dapat memilih pengguna tujuan dan mengirim notifikasi melalui halaman Web Admin. Pengujian dilakukan untuk memastikan backend memproses permintaan dan mengirimkan notifikasi kepada perangkat yang sesuai.

<p align="center">
  <img src="docs/screenshots/notifikasi-di-perangkat.jpeg" width="350" alt="Tiga notifikasi diterima di perangkat Android">
</p>

Pengujian pada 10 Desember 2026: tiga notifikasi ("Cogan Global", "Info loker", "Info Nongki bosss") berhasil diterima di perangkat melalui aplikasi flutter_firebase_auth.
'@
Add-Content -Path README.md -Value $teks -Encoding utf8
git --no-pager diff --stat


## Kesimpulan

Melalui project ini, Firebase Authentication dan Firebase Cloud Messaging berhasil diintegrasikan ke dalam aplikasi Flutter. Aplikasi dapat melakukan autentikasi pengguna, memperoleh FCM Token, menerima push notification, memproses data notifikasi. Pengujian pengiriman notifikasi dilakukan menggunakan Postman melalui Firebase Cloud Messaging HTTP v1 API.
