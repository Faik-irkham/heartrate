# Heart Rate Monitor (Wear OS)

Aplikasi pemantau detak jantung sederhana untuk Wear OS yang menggunakan Jetpack Compose dan Sensor Manager.

## Panduan Pembangunan (Building Guide)

### 1. Konfigurasi Proyek (Build Setup)
Gunakan `compileSdk 36` untuk mendukung library terbaru, namun kunci `targetSdk` di **35** (Android 15) agar popup izin `BODY_SENSORS` tetap muncul secara standar.

**build.gradle.kts (app):**
```kotlin
android {
    compileSdk = 36 // Mendukung library terbaru
    defaultConfig {
        minSdk = 30
        targetSdk = 35 // Stabilitas perizinan sensor
        // ...
    }
}
```

### 2. Manifest & Perizinan
Aplikasi Wear OS harus mendeklarasikan fitur hardware watch agar bisa diinstal di jam tangan, serta izin sensor tubuh.

**AndroidManifest.xml:**
```xml
<uses-feature android:name="android.hardware.type.watch" />
<uses-permission android:name="android.permission.BODY_SENSORS" />
```

### 3. Arsitektur UI (Scaffolding)
Untuk menghindari masalah "layar putih", aplikasi menggunakan wadah (container) yang mengatur skema warna Wear OS (latar belakang hitam).

**Hierarki di MainActivity.kt:**
1.  **HeartRateTheme**: Mengatur palet warna.
2.  **AppScaffold**: Menyediakan infrastruktur dasar.
3.  **Box / Surface**: Memberikan warna latar belakang sesuai tema.
4.  **ScreenScaffold**: Memastikan konten aman di dalam layar bulat.

### 4. Logika Perizinan yang Tangguh
Aplikasi memeriksa status izin setiap kali dimulai dan menyediakan tombol cadangan jika dialog sistem tidak muncul otomatis.

```kotlin
LaunchedEffect(permissionGranted) {
    if (!permissionGranted) {
        launcher.launch(Manifest.permission.BODY_SENSORS)
    }
}
```

### 5. Integrasi Sensor Detak Jantung
Menggunakan `SensorManager` di dalam `DisposableEffect` untuk mengelola siklus hidup sensor (daftar saat aktif, lepas saat hancur).

---
**Catatan Penting:** Jika ingin menaikkan `targetSdk` ke 36, izin `BODY_SENSORS` harus diganti menjadi izin granular Health Connect seperti `READ_HEART_RATE`.
