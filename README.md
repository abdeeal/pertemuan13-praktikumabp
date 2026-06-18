# LAPORAN PRAKTIKUM ABP
## PERTEMUAN 13: STATE MANAGEMENT (PROVIDER) & LOCAL NOTIFICATION FLUTTER

---

### **Identitas Mahasiswa**
* **Nama** : Abdee Alamsyah Noer Siyam
* **NIM** : 2311102247
* **Kelas/Praktikum** : Praktikum ABP
* **Program Studi** : S1 Informatika
* **Perguruan Tinggi** : TELKOM UNIVERSITY PURWOKERTO

---

## **1. Deskripsi Proyek**
Proyek Flutter pada Pertemuan 13 ini berfokus pada implementasi konsep **State Management** menggunakan library **Provider** dan integrasi **Local Notification** menggunakan library **Flutter Local Notifications**.

Aplikasi ini memiliki fitur utama berupa sebuah counter (penghitung angka) yang nilainya dikelola secara global menggunakan `ChangeNotifierProvider`. Setiap kali pengguna menekan tombol **Tambah (+)**:
1. Nilai counter akan bertambah secara dinamis menggunakan pola *reactivity* dari Provider.
2. Aplikasi akan memicu pengiriman notifikasi lokal (push notification) ke perangkat pengguna yang menampilkan nilai counter saat ini.
3. Aplikasi juga menyediakan tombol **Reset** untuk mengembalikan nilai counter ke `0`.

---

## **2. Struktur Folder Proyek**
Proyek ini mengadopsi pola arsitektur modular yang rapi untuk memisahkan logika bisnis, antarmuka pengguna (UI), dan layanan eksternal:

```text
lib/
│
├── main.dart                      # Entry point aplikasi & inisialisasi Provider/NotificationService
│
├── providers/
│   └── counter_provider.dart      # Mengelola state counter menggunakan ChangeNotifier
│
├── screens/
│   └── home_screen.dart           # Tampilan utama aplikasi (UI)
│
├── services/
│   └── notification_service.dart  # Konfigurasi & pemicu notifikasi lokal
│
└── widgets/
    └── info_card.dart             # Widget kartu kustom untuk menampilkan status modul aplikasi
```

---

## **3. Penjelasan Komponen Utama & Kode Program**

### **A. State Management (Provider)**
Pengelolaan state counter dilakukan secara terpusat pada file `lib/providers/counter_provider.dart`. Widget UI akan mendengarkan (*listen*) perubahan data dan melakukan *rebuild* secara otomatis jika ada perubahan.

```dart
class CounterProvider extends ChangeNotifier {
  int _counter = 0;

  int get counter => _counter;

  void tambah() {
    _counter++;
    notifyListeners(); // Memberi tahu semua widget pendengar untuk merender ulang UI
  }

  void reset() {
    _counter = 0;
    notifyListeners(); // Memberi tahu semua widget pendengar untuk merender ulang UI
  }
}
```

### **B. Local Notification Service**
File `lib/services/notification_service.dart` bertugas mengonfigurasi notifikasi lokal baik untuk platform Android, iOS, maupun Web menggunakan package `flutter_local_notifications`.

* **Inisialisasi Saluran (Channel):**
  Untuk Android, diperlukan konfigurasi kanal agar notifikasi memiliki prioritas tinggi, getaran, serta suara.
* **Fungsi Menampilkan Notifikasi:**
  ```dart
  Future<void> showCounterUpdate(int value) async {
    // Detail konfigurasi notifikasi Android & iOS
    const androidDetails = AndroidNotificationDetails(
      'counter_update_channel',
      'Counter Update',
      channelDescription: 'Notifikasi saat nilai counter bertambah',
      importance: Importance.high,
      priority: Priority.high,
      playSound: true,
      enableVibration: true,
    );

    const notificationDetails = NotificationDetails(
      android: androidDetails,
      iOS: DarwinNotificationDetails(),
    );

    // Menampilkan notifikasi push ke layar perangkat
    await _plugin.show(
      id: 1,
      title: 'Counter Update',
      body: 'Nilai counter saat ini: $value',
      notificationDetails: notificationDetails,
    );
  }
  ```

### **C. Inisialisasi di `main.dart`**
Di file `main.dart`, `NotificationService` diinisialisasi terlebih dahulu sebelum aplikasi dijalankan. Aplikasi dibungkus dengan `MultiProvider` sehingga state `CounterProvider` dan instansi `NotificationService` dapat diakses di seluruh hierarki widget.

```dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  final notificationService = NotificationService();
  await notificationService.init();

  runApp(
    MultiProvider(
      providers: [
        Provider<NotificationService>.value(value: notificationService),
        ChangeNotifierProvider(create: (_) => CounterProvider()),
      ],
      child: const MyApp(),
    ),
  );
}
```

---

## **4. Dependensi Proyek**
Berikut adalah daftar library eksternal yang ditambahkan ke dalam file `pubspec.yaml` untuk mendukung fungsionalitas aplikasi ini:

* **`provider`** (`^6.1.5+1`): Digunakan sebagai state manager untuk memisahkan UI dan logika counter.
* **`flutter_local_notifications`** (`^22.0.1`): Digunakan untuk menampilkan notifikasi pop-up lokal di perangkat android maupun iOS.
* **`flutter_web_plugins`** (`sdk: flutter`): Digunakan oleh compiler Flutter untuk meregistrasi plugin lokal saat dijalankan di platform Web (seperti Chrome/Edge).

---

## **5. Cara Menjalankan Proyek**

1. **Prasyarat:**
   Pastikan Anda sudah menginstal Flutter SDK dan menyiapkannya di environment device Anda.

2. **Klon / Salin File Proyek:**
   Buka direktori proyek melalui terminal Anda.

3. **Unduh Dependensi:**
   Jalankan perintah berikut untuk mengunduh semua library yang diperlukan:
   ```bash
   flutter pub get
   ```

4. **Jalankan Aplikasi:**
   Koneksikan emulator atau perangkat fisik (Android/iOS), lalu jalankan perintah:
   ```bash
   flutter run
   ```

---

## **6. Kesimpulan**
Pada praktikum ini, telah berhasil dipelajari cara memisahkan urusan status data (*state*) dengan komponen visual (*view*) menggunakan metode **ChangeNotifierProvider**. Selain itu, integrasi **Flutter Local Notifications** menunjukkan bagaimana aplikasi mobile Flutter berinteraksi dengan API bawaan sistem operasi (native channel) untuk mengirimkan pemberitahuan instan di latar depan (foreground). Kombinasi keduanya menghasilkan aplikasi counter interaktif yang dinamis dan responsif.
