<p align="center"><img src="banner.svg" alt="Nexa Panel oleh KenzzXD" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 7.0+">
<img src="https://img.shields.io/badge/versi-2.1-7656e8" alt="Versi 2.1">
<img src="https://img.shields.io/badge/Java%20%2B%20WebView-ffb454" alt="Java dan WebView">
<img src="https://img.shields.io/badge/lisensi-MIT-4de1c1" alt="Lisensi MIT">
</p>

<p align="center"><b>Satu aplikasi untuk memantau, mengetes, membersihkan, dan mengutak-atik HP kamu.</b><br>
Dibuat oleh <a href="https://github.com/KenzzXD"><b>KenzzXD</b></a></p>

---

## 📚 Daftar isi

- [Tentang](#-tentang)
- [Fitur](#-fitur)
- [Instalasi](#-instalasi)
- [Cara pakai](#-cara-pakai)
- [Build sendiri](#️-build-sendiri)
- [Struktur proyek](#-struktur-proyek)
- [Izin dan privasi](#-izin-dan-privasi)
- [Tanya jawab](#-tanya-jawab)
- [Lisensi](#-lisensi)

---

## 💡 Tentang

Nexa Panel adalah control panel HP dengan tampilan minimalis dan animasi halus. Antarmukanya dibuat dengan HTML, CSS, dan JavaScript, lalu dihubungkan ke fitur Android lewat Java. Tidak ada library tambahan, jadi proyeknya ringkas dan mudah diubah.

---

## ✨ Fitur

### 🕒 Jam
- Tiga cincin animasi untuk jam, menit, dan detik, plus tanggal dalam bahasa Indonesia.
- Stopwatch dengan ketelitian 0,1 detik.
- Timer dalam menit, dengan getaran saat waktu habis.

### 📱 Spek
- Grafik batang RAM, penyimpanan, dan baterai yang diperbarui tiap 2 detik.
- Model HP, versi Android, chipset, jumlah inti CPU, frekuensi, layar, suhu baterai, dan voltase.

### 🚀 Skor performa

| Tes | Yang diukur |
|---|---|
| CPU 1 inti | Kecepatan hitung satu inti |
| CPU semua inti | Kecepatan saat semua inti bekerja |
| Memori | Kecepatan menyalin data di RAM |
| Penyimpanan | Kecepatan tulis file |

> Skor memakai skala sendiri dan **tidak bisa dibandingkan dengan AnTuTu**. GPU tidak dites.

### 🧹 Pembersih file
- Memindai semua jenis file, diurutkan dari yang terbesar.
- Filter: Foto, Video, Audio, Dokumen, APK, Sampah, dan Lainnya.
- Pilih satu per satu atau semua sekaligus, dengan konfirmasi sebelum menghapus.

### 🧰 Alat
- Senter dan getar.
- Kalkulator, konversi satuan, dan indeks massa tubuh.
- Pembuat kata sandi 16 karakter.
- Penghitung, dadu, lempar koin, dan catatan.
- Pintasan Wi-Fi, Bluetooth, layar, suara, baterai, aplikasi, lokasi, tanggal, penyimpanan, dan keamanan.

### 🎨 Tampilan
- Tema gelap dan terang dengan ikon bulan dan matahari yang berputar.
- Animasi perpindahan menu, batang, tombol, dan angka skor.

## 📥 Instalasi

1. Buka halaman **Releases** di repo ini.
2. Unduh `NexaPanel.apk` dari tag terbaru.
3. Buka file tersebut dan izinkan **Instal dari sumber tidak dikenal**.
4. Tekan **Pasang**.

> Kalau muncul pesan aplikasi tidak terpasang, hapus versi lama dulu.

---

## 🎮 Cara pakai

| Ingin | Langkah |
|---|---|
| Ganti tema | Tekan ikon matahari atau bulan di kanan atas |
| Cek skor | Menu **Skor → Tes sekarang** |
| Bersihkan file | Menu **Bersih → Pindai**, beri izin, centang, lalu hapus |
| Nyalakan senter | Menu **Alat → Senter**, tekan lagi untuk mematikan |

## 🛠️ Build sendiri

1. Fork repo ini atau buat repo baru.
2. Unggah `NexaPanel.zip` ke root repo **tanpa diekstrak**.
3. Buat file `.github/workflows/build.yml` dan tempel isi workflow.
4. Buka **Actions → Build APK → Run workflow**.
5. Setelah centang hijau, APK muncul di **Releases** dengan tag `v1.0.<nomor build>`.

```mermaid
flowchart LR
  A[Push atau Run workflow] --> B[Ekstrak zip]
  B --> C[Pasang JDK 17 dan Gradle 8.9]
  C --> D[Build APK]
  D --> E[Tag dan Release otomatis]
```

---

## 🗂 Struktur proyek

Isi `NexaPanel.zip`:

```text
settings.gradle
build.gradle
app/
├── build.gradle
└── src/main/
    ├── AndroidManifest.xml
    ├── assets/index.html          # tampilan dan logika UI
    ├── java/id/nexa/panel/
    │   └── MainActivity.java      # jembatan ke fitur Android
    └── res/drawable/ic.xml        # ikon aplikasi
```

---

## 🔐 Izin dan privasi

| Izin | Kegunaan |
|---|---|
| Akses semua file | Memindai dan menghapus file pilihanmu (Android 11+) |
| Baca dan tulis penyimpanan | Fungsi yang sama untuk Android 10 ke bawah |
| Getar | Timer dan tombol getar |

Aplikasi ini **tidak meminta izin internet**.

---

## ❓ Tanya jawab

**Kenapa cache aplikasi lain tidak bisa dibersihkan?**
Android membatasinya. Gunakan pintasan **Aplikasi** untuk membuka pengaturan.

**File terhapus bisa dikembalikan?**
Tidak bisa. Periksa lagi sebelum menghapus.

**Kenapa tidak semua file tampil?**
Folder `Android` dilewati, dan daftar dibatasi 3.000 file terbesar per pindaian.

**Actions gagal, bagaimana?**
Buka log yang merah, salin pesan error-nya, lalu buat **Issue** di repo ini.

---

## 🤝 Kontribusi

Ide dan laporan bug bisa dikirim lewat **Issues**. Perbaikan kode bisa lewat **Pull Request**.

## ⭐ Dukung proyek ini

<p align="center"><img src="star.svg" alt="Kasih bintang repo ini" width="100%"></p>

<p align="center"><b>Tekan tombol ⭐ Star di kanan atas repo ini ya!</b></p>

---

## 👤 Pembuat

**KenzzXD** · GitHub: [github.com/kenzzxdoffc](https://github.com/kenzzxdoffc)

## 📄 Lisensi

Proyek ini memakai [Lisensi MIT](LICENSE).
Hak cipta © 2026 KenzzXD.
