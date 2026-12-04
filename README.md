## Identitas Mahasiswa

| Keterangan | Data |
|---|---|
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




## Kesimpulan

Melalui project ini, Firebase Authentication dan Firebase Cloud Messaging berhasil diintegrasikan ke dalam aplikasi Flutter. Aplikasi dapat melakukan autentikasi pengguna, memperoleh FCM Token, menerima push notification, memproses data notifikasi. Pengujian pengiriman notifikasi dilakukan menggunakan Postman melalui Firebase Cloud Messaging HTTP v1 API.
