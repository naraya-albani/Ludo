# Ludo

Saya bikin game ini karena lagi gabut, soalnya biasanya memang main bareng teman.

Main di Android, maksimal 6 orang, dari HP masing-masing. Tidak perlu akun atau server pusat: satu HP jadi host, yang lain masuk pakai kode room. Kalau lagi sendirian, bisa lawan NPC. (Pengennya)

> **Note:** versi multiplayer belum bisa dan masih dalam tahap pengembangan. Untuk sekarang, mainnya lawan NPC dulu.

## Cara main

1. Isi nama, lalu ketuk **Buat room**.
2. Kirim kode room ke teman, atau ketuk **+ NPC** di kursi kosong.
3. Ketuk **Mulai**. Host jalan duluan.

Teman tinggal mengisi nama dan kode room, lalu ketuk **Gabung**. Versi aplikasinya harus sama.

Aturan yang dipakai:

- Setiap pemain punya 4 pion, dan keluar dari markas harus dapat 6.
- Dapat 6, makan pion lawan, atau masuk finish berarti lempar sekali lagi.
- Petak berbintang aman. Di petak lain, pion yang bertumpuk pun bisa dimakan semua.
- Masuk finish harus dengan angka yang pas.
- Kalau cuma satu pion yang bisa jalan, pion itu jalan otomatis.
- Waktunya 30 detik. Kalau habis, dadu dan pion jalan otomatis.

## Menjalankan

Butuh Flutter 3.50.4 atau lebih baru, Android SDK, dan HP Android dengan USB debugging aktif.

```
flutter pub get
flutter test
flutter run --release
```

Membuat APK:

```
flutter build apk --release --target-platform android-arm64
```

## Isi kodenya

- `lib/game` berisi aturan main, pilihan pion NPC, dan perhitungan bentuk papan. Tidak ada kode tampilan atau jaringan di sini.
- `lib/net` berisi sambungan antar-HP. `RoomHost` berjalan di HP host, dan semua pemain terhubung lewat `RoomClient`.
- `lib/ui` berisi tampilan: halaman di `screens`, komponennya di `components`. Kerangka halaman yang dipakai bersama ada di `components/sheet_page.dart`. Papan, pion, dan dadunya digambar di `board_painters.dart`, bukan dari file gambar.

HP pemain cuma mengirim permintaan, misalnya "lempar dadu". Hasilnya ditentukan `RoomHost`, lalu dikirim ke semua HP, jadi angka dadu tidak bisa diakali dari HP pemain. Bentuk pesannya ada di `lib/net/protocol.dart`.

## Yang belum ada

- Pemain yang terputus belum bisa masuk lagi, jadi gilirannya jalan otomatis.
- Semua HP harus di WiFi yang sama, atau di Tailscale yang sama kalau beda lokasi.
- Room tertutup kalau host keluar.

## Lisensi

Kode di repo ini berlisensi MIT, © 2026 DelfanZRN and Naraya Albani [MIT](LICENSE).

Bagian berikut punya lisensi sendiri:

- Font Fredoka, © 2016 The Fredoka Project Authors, berlisensi SIL Open Font License 1.1 [OFL](fonts/OFL.txt).
- Agent skill di `.claude/skills/flutter-*` dari [flutter/skills](https://github.com/flutter/skills), © 2026 The Flutter Authors, berlisensi BSD-3-Clause [BSD](.claude/skills/LICENSE-flutter).
