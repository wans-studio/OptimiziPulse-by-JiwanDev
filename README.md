# OptimiziPulse — by JiwanDev (`v1.0.0`)

**Utilitas performa Windows lokal (100% offline) untuk optimasi FPS emulator Android, stabilitas ping jaringan, dan tuning sistem Windows — dirancang dengan antarmuka Gamer HUD gelap berpresisi tinggi.**

> **Status Rilis & Arsitektur**
> - **Rilis Aktif Saat Ini (`v1.0.0`):** Dibangun dengan **C# (.NET 8 WPF)** + modul native **C++ (`UncapEngine.dll`)**.
> - **Dalam Pengembangan:** **Versi Rust** sedang dalam proses pengerjaan (*in progress*) untuk efisiensi memori dan pemindaian proses yang lebih cepat.

---

## Tampilan Aplikasi

![Ringkasan OptimiziPulse](screenshots/overview.png)

| Emulator Boost | Fokus Jaringan |
|---|---|
| ![Emulator](screenshots/emulator.png) | ![Jaringan](screenshots/network.png) |
| **Emulator** — Boost Prioritas, Uncap FPS & Cache Cleaner | **Fokus Jaringan** — Prioritas Hingga 5 Aplikasi & Auto-Limit |

| Sistem & Timer | Diagnostik |
|---|---|
| ![Sistem](screenshots/system.png) | ![Diagnostik](screenshots/diagnostics.png) |
| **Sistem** — Power Plan, Timer 0.5 ms & Cadangan Otomatis | **Diagnostik** — Info PC, SHA-256 & Log Aktivitas |

| Pengaturan | Tentang Pengembang |
|---|---|
| ![Pengaturan](screenshots/settings.png) | ![Tentang](screenshots/about.png) |
| **Pengaturan** — Preferensi, Bahasa `EN \| ID` & Data | **Tentang** — Portofolio JiwanDev & Tautan Resmi |

---

## Unduh & Instal Aplikasi

Unduh dari tab **[Releases](https://github.com/wans-studio/OptimiziPulse-by-JiwanDev/releases)** di repositori ini:

- **Installer Windows (Direkomendasikan):** **`OptimiziPulse-Setup-v1.0.0.exe`** — sekali instal, otomatis membuat shortcut di **Desktop** & **Windows Start Menu**, sudah termasuk runtime mandiri (tidak perlu instal `.NET 8 Runtime`), serta mendukung *uninstall* bersih lewat **Apps & Features**.
- **Opsi Portable (Tanpa Instal):** **`OptimiziPulse-v1.0.0-win-x64.exe`** *(jika tersedia di aset rilis)* — langsung klik-jalan tanpa proses instalasi.

**Persyaratan Sistem:**
- Windows 10 / Windows 11 (64-bit)
- Hak akses **Administrator** disarankan agar fitur *Power Plan*, *QoS Network Limiter*, dan *Emulator Boost* berjalan penuh

---

## Fitur Utama

### 1. Ringkasan (`Overview`) & 4 Mode Optimasi
- **Boost Cepat (`Mulai optimasi` / `Pulihkan`):** Menjalankan atau mengembalikan 5 tahap optimasi sekaligus dalam satu klik.
- **4 Mode Optimasi:**
  - **Hemat (`Saver`)** — Mengaktifkan *Power Saver* Windows dan melepas kunci timer cepat agar baterai awet & PC lebih adem.
  - **Seimbang (`Balanced`)** — Mode harian stabil dengan timer respons `1.0 ms`.
  - **Performa (`Performance`)** — *Ultimate Performance* power plan, timer `0.5 ms`, prioritas emulator `AboveNormal`, dan Windows Game Mode aktif.
  - **Mode AI (`AI Mode`)** — Memantau status emulator serta beban `CPU` & `GPU` tiap ~5 detik lalu menyesuaikan mode secara otomatis.
- **Beban Sistem Live:** Menampilkan metrik real-time `CPU`, `GPU`, `RAM`, `DISK`, `PING (ms)`, `NET (↓ Down / ↑ Up)`, serta grafik aktivitas 60 detik.

### 2. Emulator (`BlueStacks 5` & `MSI App Player 5`)
- **Deteksi Otomatis:** Mendeteksi proses `HD-Player.exe` dan direktori instalasi BlueStacks 5 / MSI App Player 5.
- **Jalankan Boosted:** Meluncurkan emulator langsung pada prioritas CPU `AboveNormal`.
- **Boost Prioritas & Uncap FPS:** Meningkatkan prioritas proses, mengaktifkan konfigurasi high-FPS (`max_fps=240`, `vsync=0` pada `bluestacks.conf` dengan cadangan `.bak`), memuat `UncapEngine.dll`, serta mengaktifkan skema daya maksimal.
- **Bersihkan Cache:** Menghapus folder `qmlcache` sementara tanpa menghapus game atau data akun.
- **Cek Driver (Read-Only):** Memverifikasi versi, SHA-256, dan tanda tangan digital driver resmi emulator tanpa memodifikasi driver bawaan.

### 3. Fokus Jaringan (`Network` — Prioritas Hingga 5 Aplikasi)
- **Fokus Hingga 5 Aplikasi (`DSCP 46`):** Memberi prioritas paket jaringan hingga **5 game/aplikasi sekaligus** (misalnya `HD-Player.exe`, Discord, OBS, dll.) lewat Windows QoS `ActiveStore`.
- **Batas Kecepatan Latar Belakang + Auto-Update:** Membatasi kecepatan upload aplikasi lain (`64 kbps` – `10 Mbps` dengan preset `128k`, `512k`, `1M`, `2M`, `5M`). Saat Fokus Jaringan aktif, menggeser slider atau memilih preset otomatis memperbarui aturan QoS tanpa klik ulang. Proses inti sistem Windows otomatis dilindungi, dan aplikasi tertentu dapat dikecualikan.
- **Pulihkan Instan:** Satu klik `Pulihkan semua` menghapus seluruh aturan pembatasan QoS.

### 4. Sistem (`System Tuning`)
- **Mode Daya:** Aktivasi *Ultimate Performance* power plan dengan pemulihan ke GUID awal.
- **Timer Respons (`NtSetTimerResolution`):** Mengatur resolusi timer Windows (`0.5 – 2.0 ms`) selama aplikasi berjalan dan otomatis reset saat aplikasi ditutup.
- **Mode Gaming Windows:** Menonaktifkan perekaman latar Game Bar / DVR dan mengaktifkan Windows Game Mode (`HKCU`) dengan cadangan otomatis yang bisa dikembalikan kapan saja.

### 5. Visual (`Live Low-End GPU Color Filter`)
- **Filter Warna GPU DWM (0% Beban FPS):** Mengubah warna **MSI App Player 5** & **BlueStacks 5** secara langsung lewat matriks warna GPU 5×5 Windows (`Magnification.dll`) tanpa injeksi DLL berat — ramah PC *low-end*.
- **6 Slider Live & 4 Preset:** Atur `Brightness`, `Contrast`, `Vibrance / Saturation`, `Warmth`, `HDR Clarity`, dan `Shadow Lift`, atau pilih preset siap pakai (`Vivid (Low-End)`, `Competitive`, `Cinema`, `Clean`).
- **Mode Fokus Emulator:** Opsi *Hanya saat emulator fokus* agar filter otomatis aktif saat MSI App Player / BlueStacks dibuka dan otomatis kembali normal saat `Alt+Tab` atau saat aplikasi ditutup.

### 6. Diagnostik, Pengaturan, Bahasa `EN | ID` & Panduan
- **Bahasa Ganda Live (`EN | ID`):** Beralih antara Bahasa Inggris dan Bahasa Indonesia secara instan tanpa restart.
- **Diagnostik:** Spesifikasi perangkat, verifikasi integritas SHA-256, pemindaian proses read-only, log aktivitas harian, dan salin laporan.
- **Tab `Tentang` & `Panduan`:** Informasi portofolio pengembang dan panduan lengkap langkah demi langkah untuk pemula.

---

## Model Keamanan & Privasi

- **100% Lokal & Offline:** Tidak ada akun, tidak ada pelacakan/telemetri, dan tidak ada kunci lisensi.
- **Aman & Dapat Dikembalikan (*Reversible*):** Nilai awal Windows dicadangkan sebelum diubah; aturan QoS jaringan hanya aktif selama sesi berjalan dan otomatis bersih saat PC restart.
- **Tanpa Modifikasi Driver Kernel:** Driver resmi BlueStacks/MSI dibiarkan asli (hanya diperiksa secara *read-only*).

---

## Pengembang & Dukungan

Dikembangkan oleh **JiwanDev** (`@jiwandev21`).

- **Website & Portofolio:** [jiwandev.my.id](https://jiwandev.my.id)
- **Dukung Pengembangan (SociaBuzz):** [sociabuzz.com/jiwanff/tribe](https://sociabuzz.com/jiwanff/tribe)
- **GitHub:** [github.com/wans-studio](https://github.com/wans-studio)
- **Instagram:** [@jiwanff0921](https://www.instagram.com/jiwanff0921?avpt=NjRlNW9lOWE5azdq)

---

## Lisensi

Dirilis di bawah lisensi **MIT License** — Copyright (c) 2026 **JiwanDev**.
Edisi komunitas gratis. *BlueStacks dan MSI App Player adalah merek dagang milik pemiliknya masing-masing.*
