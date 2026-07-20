# Tutorial: Membangun Aplikasi Heart Rate Monitor untuk Wear OS

Selamat datang! Panduan ini dirancang untuk membantu siapa pun, bahkan jika Anda baru mengenal pengembangan Android, untuk memahami cara kerja aplikasi pemantau detak jantung ini. Kita akan membedah setiap bagian penting agar Anda bisa membangunnya dari nol.

## Apa yang Kita Bangun?
Kita akan membuat aplikasi sederhana untuk jam tangan pintar (Wear OS) yang bisa:
1. Meminta izin pengguna untuk mengakses sensor tubuh.
2. Membaca detak jantung secara *real-time*.
3. Menampilkannya dengan antarmuka yang bersih dan sesuai standar desain Wear OS (latar belakang gelap agar hemat baterai dan teks mudah dibaca).

---

## Langkah 1: Persiapan Proyek (Android Studio)

Sebelum menulis kode, kita harus mengatur "pondasi" aplikasi di file **build.gradle.kts (Module: app)**.

### Mengapa Versi SDK itu Penting?
Di Android, ada `targetSdk`. Ini memberi tahu sistem operasi bagaimana aplikasi harus berperilaku.
*   **Target SDK 35 (Android 15):** Kita gunakan ini karena sistem perizinan sensornya stabil dan mudah digunakan.
*   **Compile SDK 36:** Kita gunakan ini agar bisa menggunakan alat-alat (library) terbaru dari Google.

> [!TIP]
> Jika Anda menggunakan API 36 sebagai target, sistem perizinannya jauh lebih rumit (menggunakan Health Connect). Untuk pemula, API 35 adalah pilihan terbaik.

---

## Langkah 2: Memberi Tahu Sistem Jam Tangan

Buka file **AndroidManifest.xml**. File ini adalah "KTP" aplikasi Anda. Kita harus mendaftarkan dua hal:
1.  **Hardware Watch**: Memberitahu Google Play bahwa aplikasi ini hanya untuk jam tangan.
2.  **Permission**: Meminta izin untuk menggunakan `BODY_SENSORS`.

```xml
<uses-feature android:name="android.hardware.type.watch" />
<uses-permission android:name="android.permission.BODY_SENSORS" />
```

---

## Langkah 3: Membuat Tampilan yang Nyaman (UI)

Di jam tangan, layar sangat kecil dan biasanya bulat. Jika Anda salah membuat tampilan, teks bisa terpotong atau layar menjadi putih silau.

### Mengapa Layar Harus Hitam?
Jam tangan pintar biasanya menggunakan layar OLED. Warna hitam tidak memakan daya baterai sama sekali. Di file `MainActivity.kt`, kita menggunakan struktur **Scaffold**:

1.  **AppScaffold**: Seperti bingkai foto, menjaga agar elemen jam (seperti indikator waktu) tetap pada tempatnya.
2.  **Box & Background**: Kita memberi warna hitam (`MaterialTheme.colorScheme.background`) agar teks putih terlihat jelas.
3.  **ScreenScaffold**: Memastikan teks berada di tengah dan tidak terpotong oleh lengkungan layar jam.

---

## Langkah 4: Menangani Izin (Permission)

Aplikasi tidak bisa langsung mengintip sensor detak jantung Anda tanpa izin. Ini adalah masalah keamanan.

### Alur Izin Kita:
1.  **Cek Otomatis**: Saat aplikasi dibuka, ia mengecek "Apakah saya sudah punya izin?".
2.  **Popup Sistem**: Jika belum, aplikasi akan memunculkan dialog bawaan jam tangan yang bertanya "Izinkan aplikasi mengakses sensor?".
3.  **Tombol Cadangan**: Jika popup tidak muncul, kita menyediakan tombol **"Grant Permission"** secara manual.

---

## Langkah 5: Membaca Sensor Detak Jantung

Ini adalah bagian "mesin" aplikasi. Kita menggunakan `SensorManager`.

*   **Daftar (Register)**: Saat layar aktif, aplikasi mulai mendengarkan sensor.
*   **Update**: Setiap kali jantung berdetak, sensor mengirim angka, dan layar aplikasi akan langsung berubah.
*   **Lepas (Unregister)**: Saat aplikasi ditutup, aplikasi berhenti mendengarkan sensor. **Ini sangat penting agar baterai jam tidak boros!**

---

## Cara Menjalankan Aplikasi
1. Hubungkan jam tangan Wear OS ke komputer atau jalankan Emulator Wear OS di Android Studio.
2. Klik tombol **Run** (segitiga hijau) di Android Studio.
3. Saat muncul di jam, izinkan akses sensor.
4. Tempelkan jam ke pergelangan tangan (atau gunakan simulator sensor di emulator) untuk melihat detak jantung Anda.

## Troubleshooting
*   **Layar Putih?** Pastikan Anda membungkus kode dengan `Box(modifier = Modifier.background(MaterialTheme.colorScheme.background))`.
*   **Izin Tidak Muncul?** Coba klik tombol "Grant Permission" manual di layar aplikasi, atau hapus data aplikasi di pengaturan jam dan buka kembali.

---
*Dibuat dengan ❤️ untuk para pengembang Wear OS masa depan.*
