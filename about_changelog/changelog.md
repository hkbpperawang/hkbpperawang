# 📜 Changelog / Catatan Rilis

Lihat riwayat pembaruan dan penambahan fitur pada aplikasi di bawah ini.

---

## 🚀 Rilis Publik

<details markdown="1">
<summary><strong>Cek Detail </strong>(Klik disini)</summary>

<br/>

<details markdown="1">
<summary><strong>Versi 2.26.3 - ✨ (Terbaru)</strong></summary>

### ✨ Yang Baru & Ditingkatkan
- **Pembaca Warta & Dokumen PDF Lebih Lancar:** Membuka, menggulir, dan memperbesar Warta Jemaat serta Dokumen PDF kini terasa lebih halus, tidak membuat layar macet, dan tetap rapi saat layar diputar.
- **Konten Gereja Tersinkronisasi Otomatis:** Postingan, Warta Acara, dan Dokumen yang terbit di situs web gereja kini muncul lebih cepat dan akurat di aplikasi.
- **Lebih Stabil di Semua Perangkat Android:** Peningkatan pengelolaan memori membantu mencegah aplikasi keluar sendiri secara mendadak, khususnya di HP dengan kapasitas RAM terbatas.

### 🛡️ Perbaikan & Keamanan
- **Unduhan & Penyimpanan Lebih Aman:** Peningkatan keamanan saat mengunduh dokumen dan menyimpan gambar nyanyian ke perangkat.
- **Pemuatan Halaman & Video Lebih Andal:** Mengurangi gangguan saat membuka tautan bacaan atau pratinjau video ketika koneksi internet kurang stabil.
- **Pembaruan Sistem Aplikasi:** Pembaruan komponen Android terbaru agar aplikasi tetap kompatibel, ringan, dan responsif.

</details>

<details markdown="1">
<summary><strong>Versi 2.25.2</strong></summary>

## Versi 2.25.2+140 - 2026-December-06

### 🛠 Perbaikan / Patch
- **Mode offline lebih ramah (`HKBP_PERAWANG-91`):** saat aplikasi dibuka tanpa internet dan belum ada data tersimpan, kini tampil pesan status yang ramah, bukan error.
- **Data tim saat offline (`TeamProvider`):** daftar tim memakai data tersimpan tanpa memuat ulang ganda.
- **Log kesalahan jaringan lebih akurat (`HKBP_PERAWANG-8V`):** diagnosa galat HTTP 4xx/5xx lebih jelas tanpa menyertakan data sensitif.
- **Crash grafis di Android 10 (`HKBP_PERAWANG-8W`, `90`, `92`):** rilis berikutnya dibangun dengan engine **Flutter 3.50.2** untuk memantau perbaikan bawaan engine.

### 🔒 Peningkatan dan Keamanan
- **Pemberitahuan pembaruan di dalam aplikasi (`UpdateChecker`):** aplikasi kini memberi tahu bila ada versi baru, termasuk bagi pengguna yang memasang di luar Play Store (*sideload*), tanpa dua popup bertumpuk.
- **Pembaruan wajib (*Force Update*):** bila versi terpasang sudah tidak didukung, dialog pembaruan tidak dapat ditutup sampai aplikasi diperbarui.
- **Dialog pembaruan lebih andal:** tombol `Coba Lagi`, `Buka Situs` / `Buka Play Store`, `Salin Tautan`, dan `Periksa Ulang` bila tautan pembaruan gagal dibuka.
- **Tautan pembaruan tervalidasi:** hanya tautan resmi Play Store dan `hkbpperawang.org` yang dapat dibuka dari dialog pembaruan.
- **Urutan dialog saat aplikasi dibuka:** prompt pembaruan diprioritaskan dan tidak bertumpuk dengan dialog selamat datang.
- **Penyensoran log:** token dan data sensitif tidak lagi ikut tercatat di log kesalahan.
- **Higienitas build rilis:** berkas konfigurasi lokal tidak diakses pada build produksi.
- **Dukungan `security.txt` (RFC 9116):** tersedia kontak resmi untuk pelaporan celah keamanan secara bertanggung jawab (*Responsible Disclosure*).
- Seluruh temuan review kode pada PR #246 diselesaikan, dengan pengujian regresi baru (total `116/116` lulus).
- **Proses sensitif dipindahkan ke server (Firebase Cloud Functions v2):** pengiriman notifikasi, pengelolaan media, dan pengambilan data nyanyian kini berjalan di sisi server, bukan di dalam aplikasi.
- **Pengiriman notifikasi lebih andal (`FCMService`):** notifikasi tidak terkirim ganda, dan kiriman yang gagal permanen tidak diulang terus-menerus.
- **Unggah foto profil lebih aman (`ImageKitService`):** berkas diperiksa benar-benar gambar (JPEG/PNG/WebP/GIF) sebelum disimpan.
- **Kompresi otomatis foto profil:** foto berukuran besar otomatis diperkecil (maks `1024px`) saat diunggah dari `EditProfileScreen` dan `EditUserInfoScreen`.
- **Foto profil lama tetap aman:** unggahan yang gagal tidak lagi mengosongkan foto profil yang sudah ada.
- **Penghapusan media konsisten:** berkas yang dihapus ikut dibersihkan dari CDN di Web maupun Mobile.
- **Kidung Nyanyian:** data lagu diambil melalui server dengan cache, sehingga lebih stabil saat banyak pengguna.
- Seluruh temuan review kode pada PR #241 diselesaikan, dengan pengujian regresi baru.

</details>

<details markdown="1">
<summary><strong>Versi 2.25.0</strong></summary>

## Versi 2.25.0+138

Gabungan perubahan dari versi `2.22.1+131` sampai `2.25.0+138`.

### ✨ Fitur Baru
- **Mode Gelap & Terang menyeluruh (`ThemeProvider`, `ThemeModeSwitcher`, `CircularThemeReveal`):** 3 mode (`Sistem / Terang / Gelap`) dengan animasi sapuan melingkar, dipasang di `Sidebar`, `DashboardSidebar`, dan `SettingsScreen`. Seluruh layar Jemaat, penampil PDF, dan Admin Dashboard menyesuaikan kedua mode.
- **Popup pemutar video YouTube dalam aplikasi (`YouTubeVideoPopup`, `YouTubeHelper`):** untuk postingan `format: video`, dengan mode layar penuh, rotasi otomatis, aksi Bagikan & Buka di YouTube, antrean *Sebelumnya / Berikutnya*, dan *Resume Playback*.
- **Seksi "Video Terbaru" di Beranda & tab "Video" di Blog (`LatestVideosSection`)**, ditambah **Video Tersimpan** (`BookmarkedVideosSheet`) dan **Mode Hemat Kuota Video YouTube** (`settings_video_data_saver`).
- **Warta Acara offline otomatis (`PDFViewerService`, `PDFCacheService`):** Warta yang dibuka via WebView otomatis diunduh ke cache lokal, 2 Warta terbaru di-prefetch saat Wi-Fi, dan ada preferensi `"Simpan cache PDF otomatis di jaringan seluler"` (default aktif).
- **Indikator status 3-simbol Warta Acara (`WartaPdfStatusIcon`):** hijau = `Tersedia offline`, oren = `Belum diunduh`, merah = `Link tidak tersedia`, dengan ikon berputar selama berkas diunduh.
- **Bar kontrol bawah di kedua penampil PDF (`PdfBottomControlBar`, `PdfJumpToPageDialog`):** navigasi halaman, lompat ke halaman, dan zoom (`-`, `100%`, `+`) di `DrivePdfViewerScreen` maupun `PDFViewerScreen`, termasuk zoom native Android WebView (`WebViewZoomPlugin.kt`).
- **Pindah dua arah WebView dan Pembaca Bawaan**, dengan halaman baca terakhir yang tersinkron di kedua mode (`PdfReadingProgressService`).
- **Popup berbagi file PDF (`PdfShareSheet`, `PdfShareService`):** bagikan ke **WhatsApp**, **Telegram**, **Gmail**, dan **Lainnya**, ditambah **"Unduh ke folder download"**.
- **Revalidasi otomatis cache PDF:** banner *"Versi terbaru dokumen tersedia — [Muat Ulang]"* dan tombol `Muat Ulang` di `PDFHeader`.
- **Kategori tim dinamis via Firestore & Dashboard Admin (`TeamCategoryProvider`, `CategoriesTeamScreen`, `DynamicTeamPageSections`):** tambah, pindah, urutkan (drag-and-drop), ganti gaya `Kartu`/`Badge`, dan sembunyikan kategori tanpa mengubah kode aplikasi.
- **Redesain daftar tim selaras web `hkbpperawang.org` (`TeamSectionHeaderCard`, `TeamSubCategoryBadge`, `TeamMemberWrapGrid`):** kartu judul bergradien, badge sub-kategori, dan potret bundar responsif untuk Fungsionaris, Info Huria, dan Tim Multimedia.
- **Menu Pengaturan Tim (`Dashboard > Teams > Settings`):** foto profil default tim diatur global (`Periksa URL`, `Upload Foto`, `Media Library`, `Default Bawaan`), dengan utilitas **Bersihkan URL Default Lama** dan **Audit Foto Profil Kustom Tim**.
- **Data real & aksi cepat Admin Dashboard (`HomeDashboard`):** seksi `"Ringkasan Data Pelayanan"` dan `"Aksi Cepat Parhalado"` dengan `RefreshIndicator`.
- Efek suara notifikasi baru (`notification_sound.mp3`).

### 🛠 Perbaikan / Patch
- **`HKBP_PERAWANG-8M`:** notifikasi kini tampil saat aplikasi di *foreground* pada build rilis, dengan fallback suara default sistem.
- **`HKBP_PERAWANG-8R`:** kegagalan jaringan sementara di `AuthService.getCurrentUser()` tidak lagi dikirim sebagai error.
- **`HKBP_PERAWANG-8S`:** `NetworkImageLoadException` 403/410 pada foto profil diatasi dengan `SafeAvatarImage`.
- **`HKBP_PERAWANG-8T`, `-8K`, `-8P`, `-8Q`:** error izin, attestasi App Check, dan jaringan transien pada stream publik serta WebView dicatat sebagai info, bukan tiket Sentry palsu.
- **`HKBP_PERAWANG-6H`:** crash sintetis `SIGSEGV` dari Google Play Robo Test disaring.
- **Loop shimmer bagian tim `InfoHuriaScreen`** dan **double shimmer `MainPage`** diperbaiki.
- **`RenderFlex` overflow header `BlogScreen`** pada layar `320px-360px` maupun skala font besar diperbaiki.
- Tombol zoom `DrivePdfViewerScreen` yang hanya menambah jarak antar halaman diganti jalur native.
- Muat ulang dokumen tidak lagi melompat kembali ke halaman lama (Sentry `21104559/0`).
- `WartaAcaraScreen` memeriksa status cache seluruh URL, bukan hanya 20 item pertama; kategori preload lama `'13'` diselaraskan dengan `'15'`.
- Konten GitHub di menu Tentang (`WebContentScreen`) tampil bersih, gambar dan tautan relatif terbuka dengan benar.
- Error assertion `ListTile` saat mengganti tema diperbaiki.

### 🔒 Peningkatan dan Keamanan
- **Eviksi cache PDF berbasis LRU (`DataCacheManager`):** maksimal 50 MB atau 50 file tanpa menghapus berkas gambar non-PDF, dengan deduplikasi unduhan paralel.
- Validasi *magic header* `%PDF-` dan refresh non-destruktif atomik, sehingga cache lama tetap aman bila unduhan pengganti gagal.
- `firestore.rules`: validasi `/config/team_settings` (baca publik, tulis oleh `admin`/`editor`) dan otorisasi *fail-closed* pada pengelolaan kategori tim.
- Tautan `.md` dari host tak tepercaya dialihkan ke browser eksternal; injeksi skrip zoom hanya untuk URL tepercaya Google Drive/Docs.
- **Tema *edge-to-edge* Android 15/16 (`values-v35/styles.xml`)** tanpa atribut terdepresiasi.
- **Sentralisasi arsitektur tema (`lib/core/theme/`)** dengan token warna berkontras WCAG 2.2 AA.
- **Lebar konten responsif (`ResponsiveContentConstraint`):** `maxWidth: 960px` untuk tablet/desktop/web.
- Beranda lebih cepat: delay simulasi 2 detik di `HomeScreen` dihapus dan skeleton menyerupai tata letak nyata.
- Preferensi `"Buka langsung Pembaca Bawaan jika sudah di-cache"` kini default aktif; kartu skor sintetis di dashboard dan pengaturan dihapus.
- Kategori **`Pegawai Gereja`** dipindah dari `InfoHuriaScreen` ke bagian bawah `FungsionarisScreen`.
- Regression tests baru di setiap versi; pembaruan aturan kerja di `AGENTS.md`.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.17</strong></summary>

### 🔒 Peningkatan Keamanan & Privasi
- Perlindungan Jaringan Lebih Ketat: Membatasi izin koneksi jaringan hanya ke sumber resmi untuk mencegah akses tidak sah dari luar.
- Keamanan Layanan Data: Meningkatkan metode penyimpanan kunci akses internal (khususnya pada layanan data Nyanyian) agar lebih terlindungi.
- Dukungan Perangkat Lebih Luas: Menyesuaikan sistem verifikasi keamanan (App Check) agar aplikasi tetap berjalan lancar di berbagai jenis perangkat Android dan emulator.

### 🚀 Peningkatan Kecepatan & Performa
- Pembersihan Cache PDF Lebih Cepat: Mengoptimalkan proses penghapusan file PDF sementara dan data pengaturan secara paralel, sehingga tidak membuat aplikasi melambat.
- Perhitungan Penyimpanan Instan: Mempercepat proses pengecekan ukuran cache saat Anda membuka menu manajemen penyimpanan.
- Proses Login Lebih Responsif: Mengoptimalkan pencarian akun dan pembuatan identitas unik sistem agar waktu tunggu saat masuk ke aplikasi menjadi lebih singkat.

### 🛠 Perbaikan Masalah & Stabilitas (Anti-Crash)
- Perbaikan Layar Pembaca PDF: Mengatasi masalah aplikasi yang terkadang keluar sendiri (force close) jika pengguna menekan tombol kembali (back) terlalu cepat saat dokumen PDF Warta/aturan sedang dimuat.
- Sinkronisasi Latar Belakang Lebih Stabil: Memperbaiki kendala izin akses saat aplikasi memperbarui data di latar belakang, serta meningkatkan stabilitas halaman Jadwal Ibadah, Jadwal PA, dan Sermon.
- Manajemen File Anti-Bentrok: Mencegah error ketika beberapa fitur aplikasi membersihkan atau memperbarui file cache yang sama secara bersamaan.
- Tangguh Saat Sinyal Lemah: Meningkatkan cara aplikasi menangani unduhan file dan PDF yang terputus akibat koneksi internet tidak stabil atau saat offline.
- Optimalisasi Notifikasi & Sistem: Menyempurnakan proses pendaftaran notifikasi saat aplikasi baru dibuka serta meningkatkan akurasi pencatatan sistem diagnostik aplikasi.

</details/>

<details markdown="1">
<summary><strong>Versi 2.14.15</strong></summary>

### 🚀 Peningkatan Kinerja & Mode Offline
- Tetap Lancar Tanpa Internet: Saat sinyal tidak stabil atau tanpa kuota, halaman Jadwal Ibadah, daftar Tim, dan Stiker akan otomatis menampilkan data yang sudah tersimpan tanpa memunculkan pesan error.
- Buka Menu Lebih Cepat: Halaman Warta Acara kini terbuka lebih cepat. Mengubah urutan Jadwal Ibadah dan susunan Tim juga langsung tersimpan tanpa jeda.
- Aplikasi Lebih Ringan: Pembersihan file sementara (seperti bekas bacaan PDF dan Warta) serta pemrosesan notifikasi dan data statistik kini bekerja lebih ringkas di latar belakang, sehingga aplikasi tidak membebani memori HP.
- Hapus Banyak Data Sekaligus: Menghapus riwayat notifikasi atau kategori dokumen dalam jumlah banyak kini selesai seketika tanpa perlu menunggu lama.
- Hemat Kuota di Versi Web: Menghentikan pemuatan data otomatis yang tidak diperlukan saat membuka aplikasi lewat browser komputer, sehingga lebih hemat kuota dan ringan.

### 🔒 Keamanan & Perlindungan Privasi
- Cegah Link & Unduhan Berbahaya: Aplikasi otomatis memblokir tautan (link) mencurigakan dan mencegah pengunduhan file dari sumber internet yang tidak aman.
- Data Pribadi Lebih Terlindungi: Keamanan sistem ditingkatkan untuk memastikan data pribadi pengguna tetap tertutup dari akses luar dan hanya bisa dibuka melalui aplikasi resmi.
- Hapus Akun Secara Bersih: Jika akun dihapus, seluruh data yang berkaitan dengan akun tersebut kini dipastikan terhapus sepenuhnya dari sistem.

### 🛠 Perbaikan Kendala (Bug Fixes)
- Tidak Keluar Sendiri Saat Dibuka: Memperbaiki masalah aplikasi (baik di HP maupun versi Web) yang terkadang tertutup sendiri (crash) saat baru pertama kali dibuka.
- Buka Kidung Nyanyian Lebih Stabil: Memperbaiki kendala yang terkadang membuat layar macet saat membuka daftar Kidung Nyanyian.
- Perbaikan Data Kategori Tim: Memastikan daftar Kategori Tim selalu menampilkan data terbaru dan akurat.
- Pesan Pemberitahuan Lebih Rapi: Menghilangkan pesan error yang sesekali muncul saat Anda berpindah halaman dengan cepat.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.9</strong></summary>

**🚀 Peningkatan Kecepatan & Performa**
- Warta & Nyanyian Lebih Cepat: Menu Warta dan daftar Nyanyian kini dapat dimuat dan dibuka jauh lebih cepat dari sebelumnya.
- Mode Offline Lebih Lancar: Proses sinkronisasi data saat Anda menggunakan aplikasi tanpa koneksi internet telah dioptimalkan agar tidak memakan waktu lama.
- Pemuatan Dokumen: Membuka dan membaca dokumen PDF di dalam aplikasi kini berjalan lebih mulus dan ringan.
- Kinerja Keseluruhan: Aplikasi kini bekerja lebih cerdas dalam memproses data di latar belakang sehingga secara umum terasa lebih cepat dan responsif.

**🔒 Peningkatan Keamanan**
- Penampil Web & PDF yang Aman: Celah keamanan yang ada saat Anda membuka halaman web atau dokumen PDF langsung dari dalam aplikasi telah ditutup.
- Perlindungan Data: Standar enkripsi dan keamanan data internal aplikasi telah ditingkatkan ke sistem yang lebih modern dan tangguh.

**🛠 Perbaikan Kendala (Bug Fixes)**
- Memperbaiki masalah koneksi lambat (timeout) yang terkadang terjadi saat pengguna menyimpan perubahan di halaman Edit Profil.
- Memperbaiki kestabilan sistem dalam memuat gambar agar tidak terjadi error.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.6</strong></summary>

<br/>

**Perbaikan & Peningkatan**
- Perbaikan beberapa bug.
- Perbaikan sistem analisis.
- Kompatibillitas dengan android 16
- Pembersihan sistem kadaluarsa

</details>

<details markdown="1">
<summary><strong>Versi 2.14.1</strong></summary>

<br/>

**Perbaikan & Peningkatan**
- Fitur Kunci Warta Jemaat (Admin)
- Hapus fungsi webview pada artikel
- Integrasi Markdown dan Sumber Github
- Migrasi koleksi postingan
- Optimasi postingan terkait dalam artikel
- Perbaikan bug

</details>

<details markdown="1">
<summary><strong>Versi 2.12.0</strong></summary>

<br/>

**Perbaikan & Peningkatan**
- Migrasi Notifikasi menggunakan Firebase
- Perbaikan mengikuti Kebijakan Google Play
- Mencabut ijin pembacaan Gambar/Video pada perangkat pengguna
- Perbaikan waktu sinkronasi interval aplikasi
- Update depedensi dan versi framework
- Perbaikan beberapa Bug
- Menyimpan riwayat notifikasi langsung ke koleksi di Cloud Firestore dari sisi client
- Menghapus ketergantungan pada Cloudflare Workers dan Cloud Functions.

</details>

<details markdown="1">
<summary><strong>Versi 2.11.4</strong></summary>

<br/>

**Fitur Baru**
- **Modul Kidung Nyanyian:** Fitur lengkap untuk akses kidung digital, unduhan offline, navigasi keypad, pencarian lirik, zoom gesture, dan bagikan gambar lirik
- **Sistem Notifikasi:** Penjadwalan otomatis, in-app messaging, histori lengkap (akses admin)
- **Stiker & Pengumuman:** Teks berjalan multi-item dengan pengaturan warna dan kecepatan
- **Mode Offline-First:** Cache pintar dengan sinkronisasi otomatis di latar belakang
- **Postingan:** Penambahan beberapa kategori Postingan
- **Sentry:** Integrasi layanan sentry untuk memantau kerusakan pada user

**Perbaikan & Peningkatan**
- Perbaikan carousel artikel unggulan, filter kategori, dan sistem cache offline
- Optimisasi performa dan startup aplikasi
- Perbaikan stabilitas (crash PDF, koneksi internet, splash screen)
- Peningkatan antarmuka pengguna dengan desain modern
- Perbaikan warta & PDF dengan prefetch otomatis
- Peningkatan sistem tim dan notifikasi

**Keamanan & Kompatibilitas**
- Firebase App Check untuk proteksi API
- Kompatibilitas penuh Android 15 (API Level 35)
- Migrasi ke Play Integrity API

**Bug Yang Diketahui**
- Notifikasi tidak berkerja (sedang dalam pengerjaan)

</details>

<details markdown="1">
<summary><strong>Versi 2.10.10</strong></summary>

<br/>

**Fitur Baru**
- **Modul Kidung Nyanyian:** Fitur lengkap untuk akses kidung digital, unduhan offline, navigasi keypad, pencarian lirik, zoom gesture, dan bagikan gambar lirik
- **Sistem Notifikasi:** Penjadwalan otomatis, in-app messaging, histori lengkap (akses admin)
- **Stiker & Pengumuman:** Teks berjalan multi-item dengan pengaturan warna dan kecepatan
- **Mode Offline-First:** Cache pintar dengan sinkronisasi otomatis di latar belakang
- **Postingan:** Penambahan beberapa kategori Postingan
- **Sentry:** Integrasi layanan sentry untuk memantau kerusakan pada user

**Perbaikan & Peningkatan**
- Perbaikan carousel artikel unggulan, filter kategori, dan sistem cache offline
- Optimisasi performa dan startup aplikasi
- Perbaikan stabilitas (crash PDF, koneksi internet, splash screen)
- Peningkatan antarmuka pengguna dengan desain modern
- Perbaikan warta & PDF dengan prefetch otomatis
- Peningkatan sistem tim dan notifikasi

**Keamanan & Kompatibilitas**
- Firebase App Check untuk proteksi API
- Kompatibilitas penuh Android 15 (API Level 35)
- Migrasi ke Play Integrity API

**Bug Yang Diketahui**
- Notifikasi tidak berkerja (sedang dalam pengerjaan)

</details>

<details markdown="1">
<summary><strong>Versi 2.7.0</strong></summary>

<br/>

- Ekstensi offline-first ke semua tabel jadwal & Partangiangan
- Konsistensi jadwal & cache offline untuk tabel
- Jadwal Mingguan & Sermon Parhalado: Dukungan cache instan dan update latar belakang
- Info Banner Partangiangan render cache sinkron lebih awal
- Jadwal Ibadah & Jadwal PA/PHD: Caching offline (ambil instan dari Manajemen lalu update di latar belakang)
- Fallback offline pakai cache
- Konversi widget jadwal untuk manajemen cache & pembaharuan instan
- Halaman Home & Jadwal: Pemanggilan diperbarui
- Perubahan konstruktor Jadwal Ibadah bersifat breaking minor
- Masa kedaluwarsa cache jadwal: 7 hari

</details>

<details markdown="1">
<summary><strong>Versi 2.5.1</strong></summary>

<br/>

- Perbaikan lag pada saat kali pertama install aplikasi
- Perbaikan postingan blog yang menampilkan simbol-simbol
- Blokir kode iklan web pada tampilan postingan android
- Perbaikan fitur stiker teks berjalan
- Perubahan indikator offline
- Perubahan struktur penampil stiker teks berjalan

</details>

<details markdown="1">
<summary><strong>Versi 2.4.17</strong></summary>

<br/>

- Perbaikan pengolahan cache yang menyebabkan aplikasi terhenti tiba-tiba
- Peningkatan peforma
- Penyegaran banner informasi
- Penambahan banner untuk keterangan halaman
- Penambahan Stiker informasi teks berjalan dibawah header
- Optimasi pengolahan cache
- Perbaikan beberapa bug
- Pengolahan Stiker dan Banner informasi untuk Admin
- Monitor crash pada user
- Optimasi pengolahan tim untuk jenis devisi
- Optimasi pengolahan pembaca PDF bawaan dan webview

</details>

<details markdown="1">
<summary><strong>Versi 2.4.11</strong></summary>

<br/>

- Peningkatan keamanan dan logging
- Optimasi kinerja aplikasi
- Penambahan fitur layar tetap menyala saat membaca warta di pengaturan
- Penambahan penampil PDF webview di pengaturan aplikasi
- Penyederhanaan tampilan
- Penjadwalan notifikasi (untuk Admin)
- Optimasi pengelolaan tim dan kategori tim
- Peningkatan stabilitas
- Perubahan UI halaman warta-acara
- Perbaikan widget team yang tiba-tiba berpindah acak
- Cache hanya pada alur internal untuk keamanan

</details>

<details markdown="1">
<summary><strong>Versi 2.4.10</strong></summary>

<br/>

- Tambah guard ekstra agar tidak ada akses ke controller sebelum siap saat frame awal
- Optimasi pembaca pdf lokal
- Penambahan fitur membuka pdf secara eksternal
- Redesain halaman warta acara
- Otomasi ikon warta acara sesuai jenis file
- Validasi url pdf untuk webview
- Memisahkan cache domain ke box khusus
- Menambah migrasi ringan
- Perbaikan beberapa bug

</details>

<details markdown="1">
<summary><strong>Versi 2.4.9</strong></summary>

<br/>

- Redesign UI Pengaturan
- Otomasi Penghapus cache lebih dari 2 minggu
- Perbaikan beberapa bug dan crash
- Konfigurasi Ulang Team agar konsisten
- Hindari rebuild team jika sudah di kunci oleh Admin
- Perbaikan kategori team yang tiba-tiba hilang
- Penambahan opsi check box untuk tim (admin)
- Redesain pengaturan tim di admin dashboard
- Ganti pemanggilan API usang
- Penghapusan pencatatan log yang tidak diperlukan
- Konsistensi cache untuk semua halaman
- Optimasi pengkompres data untuk sinkronisasi latar belakang
- Redesign indikator offline
- Otomatisasi pengiriman informassi crash pada user
- Perbaikan strukrur penyimpanan tim

</details>

<details markdown="1">
<summary><strong>Versi 2.4.0</strong></summary>

<br/>

- Integrasi dropbox dan google drive untuk penyimpanan online
- Perubahan metode pengambilan postingan
- Fitur edit post khusus mobile
- Fitur pendeteksi perubahan postingan
- Redesign Sidebar Global dan Admin dashboard
- Pemecahan beberapa file menjadi bagian-bagian kecil
- Penguraian kinerja berat menjadi beberapa tahap
- Mengurangi definisi animasi untuk mengurangi beban GPU/CPU
- Optimasi cache, pembersihan PDF, Remote Config fetch, dan priming data awal

</details>

<details markdown="1">
<summary><strong>Versi 2.2.1</strong></summary>

<br/>

- Integrasi crashlytic untuk non-fatal crash

</details>

<details markdown="1">
<summary><strong>Versi 2.2.0</strong></summary>

<br/>

- Perubahan struktur metode implementasi Admin
- Sleksi User (untuk Admin)
- Penambahan role contributor untuk admin
- Redesign Profil Admin
- Peningkatan keamanan admin
- Integrasi keamanan google admin

</details>

<details markdown="1">
<summary><strong>Versi 2.1.0</strong></summary>

<br/>

- Perubahan arsitektur pengiriman notifikasi
- Penjadwalan notifikasi
- Optimasi dan konsistensi cache setiap halaman
- Menambahkan kompibilitas edge-to-edge
- Mengganti depedensi usang
- Perbaikan bug
- Perubahan struktur header
- Menghapus entri cache korup saat gagal dekompresi
- Redesign layar login
- Perbaikan izin FCM
- Integrasi dengan Github action

</details>

<details markdown="1">
<summary><strong>Versi 1.0.58</strong></summary>

<br/>

- Perbaikan force close pada versi 1.0.57
- Perbaikan fitur pencarian pada halaman blog
- Optimasi Edge-to-edge
- Penghapusan metode usang
- Perbaikan bug

</details>

<details markdown="1">
<summary><strong>Versi 1.0.57</strong></summary>

<br/>

- Perbaikan tombol "kembali ke atas"
- Perubahan halaman Tentang aplikasi
- Desain ulang header Aplikasi
- Perbaikan beberapa bug
- Pengoptimalan kode aplikasi
- Penanganan Admin dashboard
- Penambahan fitur ubah password untuk Admin
- Penambahan fitur sinkronisasi Google untuk Admin

</details>

<details markdown="1">
<summary><strong>Versi 1.0.56</strong></summary>

<br/>

- Perbaikan bug dan peningkatan performa
- Penambahan metode scrap PDF dari web dan GDrive
- Perubahan UI Blog
- Penambahan Fitur Postingan Unggulan
- Optimasi pembuka PDF
- Optimasi metode unduh PDF
- Perbaikan Cache Info Partangiangan
- Perbaikan beberapa bug

</details>

<details markdown="1">
<summary><strong>Versi 1.0.55</strong></summary>

<br/>

- Perbaikan bug dan peningkatan performa
- Penambahan kemampuan memuat gambar pada notifikasi
- Pengoptimalan metode cache
- Penambahan Jadwal Partangiangan Weyk
- Penghapusan sisi samping Penampil PDF
- Pengoptimalan Pembacaan PDF
- Meringankan halaman utama aplikasi
- Penambahan keamanan AppCheck
- Perbaikan Bug
- Perbaikan tombol aksi notifikasi
- Pembaharuan bahasa pendukung

</details>

<details markdown="1">
<summary><strong>Versi 1.0.50</strong></summary>

<br/>

- Perbaikan bug dan peningkatan performa
- Perbaikan edge-to-edge
- Integrasi Play Integrity
- Dan banyak lagi

</details>

<details markdown="1">
<summary><strong>Versi 1.0.43</strong></summary>

<br/>

- Fetch Warta Acara dengan Metode Baru mengikuti struktur web
- Penambahan Sistem notifikasi dengan fitur Tombol
- Perbaikan direct sistem notifikasi
- Perbaikan Bug
- Penyimpanan Dokumen tersendiri
- Pengoptimalan Pembuka Pdf

</details>

<details markdown="1">
<summary><strong>Versi 1.0.38</strong></summary>

<br/>

- Perbaikan Bug
- Perbaikan cache lokal
- Perbaikan sinkronasi Jadwal
- Penambahan metode refresh di halaman warta
- Fitur Pengurutan kategori team
- Perbaikan logika halaman info huria
- Fitur Perbaikan sinkronasi Jadwal dan Team dengan firebase

</details>

<details markdown="1">
<summary><strong>Versi 1.0.37</strong></summary>

<br/>

- Perbaikan Bug
- Memperbaiki fitur cache
- Menutup akses pendaftaran user
- Sinkronasi data team dengan firebase

</details>

<details markdown="1">
<summary><strong>Versi 1.0.36</strong></summary>

<br/>

- Perbaikan bug
- Migrasi penyimpanan dari hive ke hive_ce
- Perbaikan Halaman Dokumen
- Integrasi Dokumen di Halaman Dokumen Dengan ImageKit
- Menetapkan sidebar hanya untuk warta-acara
- Memperbaiki gambar terbalik pada sidebar

</details>

<details markdown="1">
<summary><strong>Versi 1.0.35</strong></summary>

<br/>

- Perbaikan bug
- Integrasi ImageKit sebagai media utama penyimpanan file
- Perbaikan fitur Analystik
- Perbaikan integrasi firebase

</details>

<details markdown="1">
<summary><strong>Versi 1.0.34</strong></summary>

<br/>

- Meningkatkan stabilitas
- Mengubah metode fetch dokumen dan warta hanya oleh admin
- Pembaharuan otomatis dokumen
- Perbaikan bug
- Penambahan fitur agar dapat di akses dalam mode offline
- Sinkronasi otomatis jika koneksi terdeteksi
- Menambah perijinan perangkat agar dapat mengunduh warta atau dokumen
- Perbaikan halaman blog untuk mengambil dari web
- Merapikan detail isi post pada blog
- Menambahkan Imagekit sebagai penyimpanan online
- Penambahan database warta untuk menangkap dari web
- Memperbaiki metode dokumen
- Filter postingan yang di tangkap dari web pada data dokumen

</details>

<details markdown="1">
<summary><strong>Versi 1.0.30</strong></summary>

<br/>

- Penambahan fitur popup pada foto info huria, fungsionaris, dan tim digital
- Penambahan menu Dokumen pada Sidebar
- Menghapus metode Signup
- Menambah fitur penambahan user hanya oleh Admin
- Perbaikan splash screen terpotong pada Android 14
- Perbaikan bug

</details>

<details markdown="1">
<summary><strong>Versi 1.0.25</strong></summary>

<br/>

- Perbaikan bug
- Pengelompokan halaman warta-acara berdasarkan kegiatan acara
- Metode fetch warta agar dapat mendeteksi postingan terbaru di website

</details>

<details markdown="1">
<summary><strong>Versi 1.0.1</strong></summary>

<br/>

- Penambahan fitur analistik
- Perbaikan beberapa bug
- Optimisasi halaman warta acara setiap kali dibuka
- Penambahan tabel "hari" dalam jadwal kegiatan
- Peningkatan keamanan
- Penambahan sosial media facebook, youtube, dan instagram di halaman kontak

</details>

<details markdown="1">
<summary><strong>Versi 1.0.0</strong> <em>(Rilis Awal)</em></summary>

<br/>

- Penambahan Halaman: Info Huria, Warta Jemaat, Jadwal Kegiatan, Blog, Info Aplikasi, Kebijakan Privasi, Fungsionaris, Tim Digital
- Pemuatan Warta Jemaat menggunakan web_view ke situs https://www.hkbpperawang.org
- Penanganan Notifikasi agar dapat dikirim dan diterima secara real time
- Penambahan fungsi jadwal kegiatan agar dapat di ubah tanpa pembaharuan
- Penambahan fungsi jadwal ibadah
- Penambahan fitur user
- Penambahan fitur statistik huria untuk memunculkan di halaman info huria

</details>

</details>

---


## 🧪 Rilis Beta

<details markdown="1">
<summary><strong>Cek Detail </strong>(Klik disini)</summary>

<br/>

<details markdown="1">
<summary><strong>Versi 2.14.11 ✨ (Terbaru)</strong></summary>

<br/>

### 🚀 Peningkatan Kecepatan & Performa

- Warta Acara Lebih Gesit: Proses memuat dan menampilkan kategori pada halaman Warta Acara kini berjalan jauh lebih cepat.
- Manajemen Penyimpanan (Cache) Lebih Cerdas: Sistem penghitungan ukuran dan pembersihan data sementara (seperti cache dokumen PDF dan Warta) telah dioptimalkan agar diproses secara bersamaan, sehingga aplikasi terasa lebih ringan.
- Sinkronisasi & Pembaruan Instan: Proses sinkronisasi data yang tertunda dan pembaruan data statistik kini bekerja lebih efisien di latar belakang tanpa membebani aplikasi.
- Pengaturan Jadwal & Tim Tanpa Jeda: Menyusun ulang urutan Jadwal Ibadah dan daftar Tim kini berjalan seketika (responsif) tanpa waktu tunggu.
- Penghapusan Data Cepat: Menghapus banyak data sekaligus (seperti riwayat notifikasi atau kategori dokumen) kini dieksekusi lebih cepat dari sebelumnya.

### 🔒 Keamanan & Perlindungan Privasi

- Perlindungan Tautan (Link) & Unduhan: Aplikasi kini secara otomatis mendeteksi dan mencegah Anda membuka tautan berbahaya dari konten teks, serta memblokir unduhan file dari koneksi yang tidak aman.
- Privasi Data Pengguna Lebih Ketat: Menutup celah akses publik sehingga data pribadi Anda mendapatkan perlindungan privasi yang maksimal.
- Penghapusan Akun Tuntas: Memperbaiki sistem agar saat akun dihapus, seluruh data yang terkait benar-benar terhapus bersih dari server.
- Verifikasi Sistem Internal: Peningkatan keamanan sistem belakang (backend) untuk memastikan hanya aplikasi resmi dan aman yang dapat mengakses database.

### 🛠 Stabilitas & Perbaikan Kendala (Bug Fixes)
- Anti-Crash Saat Aplikasi Dibuka: Memperbaiki masalah yang terkadang menyebabkan aplikasi keluar dengan sendirinya (crash) saat baru dibuka, terutama ketika sistem sedang memuat data jaringan di latar belakang.
- Tampilan Pesan (Notifikasi) Lebih Aman: Memperbaiki error sistem yang sesekali muncul ketika aplikasi mencoba menampilkan pesan pemberitahuan di layar pada halaman yang keburu ditutup oleh pengguna.
- Tampilan Jadwal Mode Offline: Memperbaiki masalah sistem pembacaan data yang terkadang membuat Jadwal Ibadah gagal ditampilkan saat aplikasi dibuka tanpa koneksi internet (offline).

</details>

<details markdown="1">
<summary><strong>Versi 2.14.10</summary>

<br/>

### 🚀 Peningkatan Kecepatan & Performa
- Jadwal & Tim Lebih Responsif: Mengatur ulang urutan Jadwal Ibadah dan susunan Tim kini berjalan instan tanpa jeda (lag).
- Warta Acara Lebih Cepat: Memuat kategori pada halaman Warta Acara kini jauh lebih gesit.
- Hapus Data Tanpa Menunggu: Proses menghapus banyak data sekaligus (seperti riwayat notifikasi, kategori dokumen, atau kategori lainnya) kini diproses seketika di latar belakang.
- Pembaruan Statistik: Sistem kini menghitung dan memperbarui data statistik jauh lebih efisien dan cepat.

### 🔒 Keamanan & Perlindungan Privasi
- Privasi Data Pengguna Lebih Ketat: Menutup celah akses publik, sehingga data pribadi pengguna terlindungi dengan standar keamanan yang lebih tinggi.
- Penghapusan Akun Tuntas: Memperbaiki sistem penghapusan pengguna agar memastikan seluruh data yang berkaitan benar-benar terhapus bersih dari server tanpa sisa.
- Keamanan Unduhan: Aplikasi kini secara otomatis memblokir proses unduhan file dari tautan internet yang tidak aman (tanpa enkripsi).
- Verifikasi Sistem: Peningkatan keamanan di lapisan dalam (backend) untuk memastikan hanya aplikasi resmi yang dapat mengakses sistem (mencegah akses tidak sah/bot).

### 🛠 Perbaikan Kendala (Bug Fixes)
- Perbaikan Tampilan Jadwal: Memperbaiki masalah di mana Jadwal Ibadah terkadang gagal ditampilkan atau error saat dimuat ulang dari penyimpanan offline (cache).

</details>

<details markdown="1">
<summary><strong>Versi 2.12.0</strong></summary>

<br/>

### Diperbaiki

- **Migrasi Notifikasi FCM ke Client-Side HTTP v1 (Firebase Free/Spark Plan)**: Memindahkan seluruh pengiriman notifikasi push manual dari Firebase Cloud Functions & Cloudflare Worker ke pemanggilan langsung dari sisi client menggunakan FCM HTTP v1 REST API.
- Mengintegrasikan pustaka `googleapis_auth` untuk menghasilkan token OAuth2 secara lokal dari aplikasi menggunakan kredensial Service Account.
- Menyimpan riwayat notifikasi langsung ke koleksi di Cloud Firestore dari sisi client.
- Menghapus ketergantungan pada Cloudflare Workers dan Cloud Functions.
- Integrasi Firevase FCM

</details>

<details markdown="1">
<summary><strong>Versi 2.11.6</strong></summary>

<br/>

### Diperbaiki

- **Error `onReorder` deprecated**: Memperbaiki peringatan deprecation serta menghapus penyesuaian indeks manual sesuai dengan pembaruan Flutter v3.41.0.
- **Error `cacheExtent` deprecated**: Mengganti `cacheExtent` menjadi `scrollCacheExtent` pada `pdf_sidebar.dart` sesuai dengan pembaruan Flutter v3.41.0.
- **Peringatan `use_null_aware_elements`**: Mengganti *null check* manual menjadi *null-aware map elements* (`?`) pada `nyanyian_config_service.dart` dan `nyanyian_song.dart` sesuai dengan *lint rules* Dart terbaru.
- **Google Play Console Policy Violation**: Menghapus `READ_MEDIA_IMAGES` dan `READ_MEDIA_VIDEO` dari `AndroidManifest.xml` untuk mematuhi kebijakan Google Play Console terkait akses file media, karena aplikasi hanya melakukan operasi simpan (download) yang tidak memerlukan izin tersebut pada sistem Android modern.
- **Error `TickerMode.of` deprecated**: Memperbaiki peringatan deprecation sesuai dengan pembaruan Flutter v3.35.0.
- **Error `admin-restricted-operation` saat inisialisasi aplikasi**: Memperbaiki error FirebaseAuthException yang terjadi saat aplikasi dimulai.

</details>

<details markdown="1">
<summary><strong>Versi 2.11.4</strong></summary>

<br/>

**Perbaikan**
- **Error `Firebase App Check token is invalid` saat inisialisasi aplikasi**: Memperbaiki race condition kritis antara inisialisasi App Check dan query Firestore yang menyebabkan error saat aplikasi dimulai, terutama pada perangkat dengan koneksi lambat (Android 13-16). Perbaikan meliputi:
	- Menambahkan method `AppCheckService.waitForValidToken()` untuk memastikan token App Check valid sudah tersedia sebelum melanjutkan operasi Firestore
	- Update `AppInitializer._configureFirebaseServices()` untuk menunggu token App Check siap dengan retry logic (max 8 percobaan, exponential backoff dengan jitter)
	- Menambahkan delay tambahan 200ms di `_handlePostFrameBootstrap()` sebelum memanggil `teamCategoryProvider.initialize()` untuk memberikan waktu ekstra bagi App Check pada perangkat lambat
	- Logging yang lebih informatif untuk tracking status App Check token selama proses inisialisasi

</details>


<details markdown="1">
<summary><strong>Versi 2.11.3</strong></summary>

<br/>

**Perbaikan**
- **Error sintaks kritis** yang menyebabkan aplikasi crash: State class dan method yang hilang telah dipulihkan.
- **Peringatan kompilasi** di `Home Screen`: removed unused variables dan memperbaiki const correctness di widget `_PartangianganLoadingCard`.
- **Flash banner default** saat aplikasi dibuka: Banner Partangiangan kini langsung menampilkan data yang dikonfigurasi (title, deskripsi, icon) tanpa menampilkan "Info Partangiangan Weyk" terlebih dahulu dengan menambahkan method `getCachedPartangianganInfo()` untuk pembacaan cache sinkron.
- **Error `UNAUTHENTICATED` saat mengirim notifikasi**: Memperbaiki race condition di `FCMService` yang menyebabkan Cloud Function `adminSendNotification` gagal dengan error `UNAUTHENTICATED` ketika sesi Firebase Auth user berakhir atau menjadi invalid di antara proses validasi token dan pemanggilan Cloud Function. Perbaikan meliputi:
- Validasi ulang user setelah `user.reload()` di `_ensureAuthenticated()` dan `_refreshUserToken()` untuk memastikan sesi masih valid
- Penambahan pemeriksaan autentikasi final tepat sebelum `callable.call()` untuk meminimalkan jeda waktu antara validasi auth dan pemanggilan Cloud Function
- Peningkatan error handling untuk mendeteksi dan melaporkan masalah auth state dengan lebih baik, termasuk menghentikan retry jika user sudah logout
- Pesan error yang lebih jelas dan actionable untuk memandu pengguna melakukan login ulang ketika sesi berakhir

**Perubahan**
- Opsi pengiriman notifikasi kini memakai radio Pop Up/Notifikasi, sekaligus menghapus pengaturan Penjadwalan dan Kadaluarsa dari form kirim notifikasi.
- Mode Pop Up dikirim sebagai pesan data-only dan hanya muncul di dalam aplikasi; pesan ini tidak disimpan ke Firestore maupun status bar karena Cloud Function dan `NotificationHandler` melewati penulisan riwayat ketika `isPopup` aktif.
- Pengiriman notifikasi kini memaksa refresh token Firebase saat kena error `UNAUTHENTICATED` serta menolak pengiriman jika sesi login sudah habis, menghindari kegagalan callable `adminSendNotification`.
- Tambahan refresh token dan App Check sebelum setiap percobaan callable memastikan sesi terbaru selalu dipakai saat memanggil `adminSendNotification`.
- Fungsi callable kembali memakai instance default (us-central1) dengan fallback not-found, menyesuaikan lokasi deploy aktual.
- Optimisasi tombol refresh di *Tambah Postingan* kini mendeteksi perubahan konten (HTML/teks) menggunakan hashing SHA-256, mengatasi masalah di mana perubahan isi postingan tidak terdeteksi sebelumnya.
- Indikator "Diubah" pada daftar postingan kini langsung hilang segera setelah postingan berhasil disimpan, memberikan umpan balik instan tanpa perlu refresh manual.
- Daftar icon banner Partangiangan dikurasi dan dibersihkan: dihapus icon yang tidak relevan (love, music, people, transport, maps, weather, communication seperti guitar, mic, bubble chat) dan ditambahkan icon khusus perayaan.
- `HomeScreen` kini menggunakan data cache sebagai nilai awal di `StreamBuilder` sebelum stream data tersedia, memberikan pengalaman loading yang lebih mulus.
- Reference ke icon map sekarang menggunakan `PartangianganIcons`.

**Penambahan**
- Fitur **Manajemen Banner Partangiangan** yang dinamis: Admin kini dapat mengubah judul, deskripsi, dan visibilitas banner langsung dari aplikasi tanpa perlu update kodingan.
- Dukungan **Realtime Updates**: Perubahan pada konfigurasi banner langsung terefleksi di Home Screen semua pengguna yang sedang membuka aplikasi.
- Validasi URL gambar yang lebih fleksibel (mendukung ekstensi .JPG, .PNG, dll secara case-insensitive) dan tombol hapus cepat pada field input URL.
- Opsi URL gambar opsional: Banner tetap dapat ditampilkan dengan judul dan deskripsi saja meskipun tanpa gambar (menampilkan pesan "Gambar tidak tersedia" saat diketuk).
- Fitur **Pilih Semua** / **Batal Pilih Semua** di layar *Tambah Postingan* untuk memudahkan seleksi massal, lengkap dengan dukungan filter "Tampilkan yang diubah".
- Mekanisme invalidasi cache otomatis pada detail postingan: aplikasi kini mendeteksi perubahan konten (hash SHA-256) dan otomatis mengunduh ulang data terbaru tanpa interaksi pengguna.
- **Library icon terpusat** dengan ~50 icon yang relevan dari FontAwesome dan Material Icons untuk pemilihan icon banner Partangiangan.
- **Icon Material Design untuk perayaan**: Ditambahkan `Icons.celebration` (kembang api tahun baru), `Icons.auto_awesome` (kilauan), dan `Icons.flare` sebagai alternatif icon perayaan tanpa menambah dependensi.
- Method PartangianganService untuk membaca data cache Partangiangan secara sinkron, mencegah flash konten default.

**Penghapusan**
- Seluruh modul penjadwalan notifikasi (layanan Flutter, layar/admin widget, aturan Firestore, fallback koleksi `scheduled_notifications`, fungsi terjadwal, serta template/infra penjadwal) dihapus sejalan dengan penghentian fitur kadaluarsa pengiriman.

</details>

<details markdown="1">
<summary><strong>Versi 2.10.15</strong></summary>

<br/>

**Perbaikan**
- Menyeragamkan line ending dan membungkus baris panjang pada skrip Firebase Functions sehingga lint berbasis Unix line ending kembali lulus tanpa mengubah versi dependensi Node 22 / Firebase Functions.
- Inisialisasi Sentry kini memprioritaskan `--dart-define=SENTRY_DSN` dengan fallback ke `.env`, serta menampilkan peringatan saat DSN absen agar build rilis tidak diam-diam berjalan tanpa pelaporan.
- Menambahkan aturan ProGuard khusus Sentry agar auto-instrumentation, transport, dan AndroidX Startup tidak dipangkas saat rilis, sehingga pelaporan crash & performa tetap lengkap.
- Migrasi parameter `androidProvider` dan `appleProvider` yang usang pada `AppCheckService` menjadi `providerAndroid` dan `providerApple` sesuai rekomendasi Firebase App Check terbaru.
- Mengunci App Check debug token supaya nilai token konsisten saat run/debug (F5) dan tidak lagi berubah sehingga App Check tidak gagal dengan `App attestation failed`.
- Memanggil `_loadData` di Halaman jadwal setelah frame pertama selesai dibangun supaya Jadwal tidak memicu `notifyListeners` saat fase build, menghilangkan error Crashlytics "setState() or markNeedsBuild() called during build."
- Timeout prefetch PDF Google Drive kini dicatat sebagai log debug (tanpa warning Crashlytics) sehingga retry background tidak lagi memunculkan error non-fatal saat jaringan lambat atau link membutuhkan waktu lebih lama untuk merespons.
- Indikator carousel posting unggulan di `BlogScreen` kini memeriksa jumlah attach PageView sebelum membaca `PageController.page`, mencegah assertion "page property cannot be read when multiple PageViews are attached" saat navigasi antar tab.
- Tombol "Muat Lebih Banyak" di Warta Acara kini menampilkan shimmer list selama penambahan data dan tidak lagi langsung menunjukkan pesan "Semua file sudah dimuat" sebelum snapshot baru datang, menyelaraskan perilaku dengan halaman blog.

**Perubahan**
- Refaktor animasi load more pada WartaAcaraScreen agar menampilkan skeleton loader sebagai item daftar individual, menyamakan perilaku dengan BlogScreen untuk pengalaman pengguna yang lebih mulus.
- Tombol "Kirim error uji coba ke Sentry" pada halaman Tentang Aplikasi kini hanya muncul saat aplikasi berjalan dalam mode debug, mencegah pengguna produksi memicu laporan kesalahan palsu.

</details>

<details markdown="1">
<summary><strong>Versi 2.10.2</strong></summary>

<br/>

- Integrasi layanan Sentry pada Aplikasi
- Perubahan UI halaman "Kidung Nyanyian" dan "Isi Nyanyian"
- Menambah fungsi Bagikan Teks dan Bagikan Gambar untuk "Isi Nyanyian"
- Menonaktifkan Keypad "Kidung Nyanyian" jika sumber belum di unduh
- Penyesuaian Ukuran Teks "Isi Nyanyian"
- Menambah fitur gesture untuk zoom in dan zoom out pada halaman "Kidung Nyanyian"
- Memperluas fungsi Capture menjadi Long Capture agar dapat menangkap seluruh isi halaman "Isi nyanyian"
- Menambahkan Fungsi Download pada Fitur "Bagikan Gambar"
- Penyimpanan status selesai unduh per folder nyanyian sehingga aplikasi tahu kapan berkas sudah lengkap meski setelah restart
- Pesan keberhasilan di halaman Kidung Nyanyian yang muncul otomatis ketika semua berkas telah siap dipakai
- Hook Crashlytics yang sudah ada kini ikut meneruskan error ke Sentry

</details>

<details markdown="1">
<summary><strong>Versi 2.10.1</strong></summary>

<br/>

- Penambahan Halaman Publik "Kidung Nyanyian" yang memuat daftar lagu dari GitHub dengan dukungan unduhan offline
- Penambahan menu sidebar dan fitur keypad pada halaman "Kidung Nyanyian"
- Penambahan Rute "Kidung Nyanyian" pada konfigurasi internal
- Membuat endpoint menjadi raw agar mudah dalam pengunduhan
- Menghapus Interceptor header dan menghormati header khusus agar log tidak membocorkan token github
- Integrasi Judul dan jumlah kidung nyanyian pada firestore
- Integrasi Backend Admin untuk mengelola jenis kidung nyanyian

</details>

<details markdown="1">
<summary><strong>Versi 2.9.2</strong></summary>

<br/>

- Label overlay lingkungan pada build non-produksi dihapus sehingga tampilan debug kembali bersih tanpa memengaruhi fitur debug, logging, maupun konfigurasi lingkungan yang lain
- Pengiriman notifikasi manual kini mencoba beberapa region Cloud Functions sesuai konfigurasi
- Menghapus file-file Kritis dari sumber proyek untuk keamanan

</details>

<details markdown="1">
<summary><strong>Versi 2.9.1</strong></summary>

<br/>

- Pembersihan cache memastikan file lokal diregenerasi saat versi server
- Prefetch otomatis Partangiangan dijalankan di latar belakang
- Cloud Function baru untuk mengirim FCM secara aman melalui backend dengan validasi peran admin
- Pemuatan cache Partangiangan segera saat startup sehingga kartu langsung menampilkan data lokal
- Inisialisasi Partangiangan kini memakai satu jalur fallback yang mengutamakan berkas lokal
- Pemuatan snapshot fungsionaris dari cache Hive/DataCache segera setelah provider aktif
- Tombol "Info Partangiangan Weyk" kini selalu aktif tanpa pesan unduhan
- Tampilan penuh Partangiangan menampilkan banner "Harap Hubungkan ke Internet untuk mengambil Info Partangiangan" dan menonaktifkan tombol unduh ketika perangkat sedang offline
- Tombol **Clear Cache** di dasbor menaikkan versi cache di Firestore sehingga semua perangkat memaksa sinkron ulang dan mengosongkan salinan lama
- FCM dan utilitas terkait kini memakai Firebase Cloud Functions sehingga tidak lagi membaca kredensial service account dari bundle aplikasi
- Penyederhanaan penggunaan Firebase API
- Peningkatan keamanan file-file yang dapat diakses publik
- Jadwal Ibadah, Daftar Dokumen, dan Kategori Post kini menyimpan cache dengan metode yang sama
- Rutinitas warmup pasca-frame kini melibatkan `TeamProvider` untuk memicu revalidasi diam-diam ketika perangkat online
- Penambahan kemampuan akses warta dalam mode offline menggunakan pembaca PDF lokal
- Seluruh dialog dan snackbar lintas modul sudah menyimpan navigator/messenger sebelum operasi async
- Penanda lingkungan (`Banner`) dibungkus dengan `Directionality` sehingga overlay label tidak lagi memicu runtime error
- Tombol "Info Partangiangan Weyk" di beranda langsung membuka cache yang tersedia sehingga shimmer hanya muncul ketika aplikasi benar-benar mengambil data terbaru
- Halaman Warta kembali menampilkan daftar arsip ketika perangkat luring karena provider kini selalu mundur ke cache lokal sebelum menghubungi Firestore
- Konfigurasi lint Functions
- Pengubahan Metode CACHE-FIRST untuk semua widget yang mengambil data dari Firebase

</details>

<details markdown="1">
<summary><strong>Versi 2.9.0</strong></summary>

<br/>

- Skeleton shimmer global untuk halaman di tab utama
- Penyesuaian template shimmer untuk grid, list, dan detail
- Resolusi jalur lokal Partangiangan kini mengenali path Windows dan URI
- Kartu "Info Partangiangan Weyk" selalu aktif menampilkan cache awal
- Fallback shimmer kartu Partangiangan kini ditampilkan maksimal selama validasi ulang jaringan

</details>

<details markdown="1">
<summary><strong>Versi 2.8.6</strong></summary>

<br/>

- Perbaikan loop saat data offline
- Normalisasi pengambilan URL partangiangan
- Widget smoke test diperbarui agar mengikuti alur bootstrap
- Penambahan fallback agar perangkat tidak berhenti di splash screen
- Halaman Blog dan Warta Acara memaksa pengecekan koneksi pasca-frame
- Pembersihan indikator koneksi di main_page dan dipindahkan ke header
- Koreksi deteksi konektivitas ganda
- Banner offline kini menunggu setidaknya 3 detik setelah masa grace berakhir
- Kartu jadwal Partangiangan di beranda kini tetap aktif menggunakan versi cache
- Inisialisasi kartu Partangiangan memprioritaskan cache sinkron dan menampilkan indikator loading sampai data siap
- Penyesuaian banner indikator offline

</details>

<details markdown="1">
<summary><strong>Versi 2.8.5</strong></summary>

<br/>

- Update versi dart, kotlin, AGP
- Perbaikan aplikasi berhenti di flash screen
- Perbaikan kotlin
- Migrasi lanjutan build.gradle.kts
- Integrasi arsip native-debug untuk keperluan playconsole

</details>

<details markdown="1">
<summary><strong>Versi 2.8.4</strong></summary>

<br/>

- Update framework flutter 3.35.4
- Migrasi sinkron data admin dan editor
- Penggantian metode usang
- Integrasi verifikasi 2 langkah untuk admin dan editor

</details>

<details markdown="1">
<summary><strong>Versi 2.7.1</strong></summary>

<br/>

- Perbaikan kestabilan unduhan & guard UI
- Crash fatal Null check
- Perbaikan integrasi crashlytics
- Perbaikan metode pengambilan koneksi
- Perbaikan cache file pdf

</details>

<details markdown="1">
<summary><strong>Versi 2.6.5</strong></summary>

<br/>

- Optimisasi startup offline-first & pengurangan jank
- Revalidasi ringan jadwal hanya bila koneksi tersedia & data masih dari cache
- Revalidasi bertahap WartaAcara
- Hapus logging build berulang
- Warmup post-frame kini menerima context untuk akses provider aman dan menambahkan jadwal revalidation
- Revalidasi multi-provider bertingkat + guard scheduler

</details>

<details markdown="1">
<summary><strong>Versi 2.6.4</strong></summary>

<br/>

- Sinkronisasi Custom Notes ke HomeScreen
- Tambah render Custom Notes kategori 01 dan 02
- Menjamin konsistensi informasi penting

</details>

<details markdown="1">
<summary><strong>Versi 2.6.3</strong></summary>

<br/>

- Fokus stabilitas & pembersihan akhir PDF viewer + perbaikan lintas modul
- Perbaikan crash notifikasi firebase
- Perbaikan Build gagal ekstensi Matrix4
- Penyederhanaan controller & callback
- Rewrite terstruktur + scroll aman

</details>

<details markdown="1">
<summary><strong>Versi 2.6.2</strong></summary>

<br/>

- Refactor & finalisasi arsitektur PDF + telemetry tambahan
- Prefetch hingga 8 PDF Warta
- Penggunaan telemetry untuk pemantau kegagalan inisialisasi aplikasi
- Perbaikan build berlebih saat aplikasi dijalankan

</details>

<details markdown="1">
<summary><strong>Versi 2.6.1</strong></summary>

<br/>

- Ekstensi caching & observability
- Penerapan SWR secara menyeluruh dalam pengolahan cache
- Analisis kinerja aplikasi dalam Dashboard Admin
- Fallback menggunakan pembaca lokal jika pembaca webview gagal dimuat

</details>

<details markdown="1">
<summary><strong>Versi 2.6.0</strong></summary>

<br/>

- Fondasi fitur infra kinerja & offline
- Antrian operasi dokumen/kategori + flush otomatis saat online
- Penambahan fitur Prefetch untuk warta acara
- Grace startup
- Penerapan SWR untuk pengelola cache
- Penundaan informasi offline untuk kasus false offline
- Perbaiki banner indikasi offline menyebabkan flicker
- UX offline diawal pembukaan aplikasi

</details>

<details markdown="1">
<summary><strong>Versi 2.5.2</strong></summary>

<br/>

- Perbaikan beberapa halaman tertutup sistem navigasi perangkat
- Mengatur jarak bawah halaman secara global
- Pembersihan jarak bawah pada halaman-halaman lokal

</details>

</details>

---

## 🔬 Rilis Alpha _(Early Access)_

> _<p>**<strong>catatan:</strong> rilis alpha adalah rilis percobaan / sangat tidak stabil, diharapkan tidak mengupdate/install versi ini pada perangkat yang digunakan sehari-hari.</p>_
<details markdown="1">
<summary><strong>Cek Detail </strong>(Klik disini)</summary>

<br/>

<details markdown="1">
<summary><strong>Versi 2.25.0+138 - 2026-11-25</strong></summary>

### ✨ Fitur Baru
- **Auto-cache latar belakang Warta Acara (`DrivePdfViewerScreen`, `PDFViewerService`):** Warta yang dibuka via WebView otomatis diunduh ke cache lokal setelah PDF tampil, dan tetap selesai walau pengguna kembali ke `WartaAcaraScreen`.
- **Sakelar jaringan seluler (`SettingsScreen`):** preferensi baru `"Simpan cache PDF otomatis di jaringan seluler"` (default aktif). Prefetch daftar otomatis tetap khusus Wi-Fi.
- **Indikator progres unduhan (`WartaPdfStatusIcon`):** ikon berputar selama berkas diunduh, lalu menjadi centang hijau `Tersedia offline`; statis saat mode *Reduce Motion* aktif.
- **Footer navigasi halaman & zoom Pembaca Bawaan (`PdfBottomControlBar`, `PdfJumpToPageDialog`):** halaman sebelumnya/berikutnya, lompat halaman, dan zoom (`-`, `100%`, `+`) yang sinkron dengan gestur pinch-zoom.
- **Popup berbagi file PDF (`PdfShareSheet`, `PdfShareService`):** tombol unduh di header diganti tombol bagikan ke **WhatsApp**, **Telegram**, **Gmail**, dan **Lainnya**, ditambah **"Unduh ke folder download"**.
- **Sinkronisasi halaman terakhir dua arah (`PdfReadingProgressService`):** halaman baca terakhir kini tersimpan juga di mode WebView dan sama dengan Pembaca Bawaan.

### 🛠 Perbaikan / Patch
- Muat ulang dokumen tidak lagi melompat kembali ke halaman lama (Sentry `21104559/0`).
- `WartaAcaraScreen` kini memeriksa status cache seluruh URL per batch 20, bukan hanya 20 item pertama.
- Kategori preload lama `'13'` diselaraskan dengan kategori aktif `'15'`, dan tautan Google Drive `/view` & `/preview` dinormalisasi (Sentry `21103563/0`).

### 🔒 Peningkatan dan Keamanan
- **Eviksi cache PDF berbasis LRU (`DataCacheManager`, `PDFCacheService`):** cache PDF dibatasi maksimal 50 MB atau 50 file tanpa menghapus berkas gambar non-PDF (Sentry `21102285/0`).
- **Deduplikasi unduhan paralel:** beralih ke Pembaca Bawaan saat auto-cache masih berjalan akan menunggu unduhan aktif, bukan mengunduh berkas ganda (Sentry `21104559/1`).
- Validasi `%PDF-` pada antrean unduhan offline.
- Badge angka halaman ganda di `PDFHeader` dihapus karena indikator halaman kini berada di footer.

</details>

<details markdown="1">
<summary><strong>Versi 2.24.3+137 - 2026-11-25</strong></summary>

### ✨ Fitur Baru
- **Menu Pengaturan Tim (`Dashboard > Teams > Settings`):** URL foto profil default tim diatur global di Firestore `config/team_settings` lewat `TeamSettingsProvider` dan `TeamSettingsScreen`.
- **Manajemen foto default:** tombol `Periksa URL`, `Upload Foto` (ImageKit), `Media Library`, `Default Bawaan`, atau ganti URL manual, dengan peringatan otomatis bila URL gagal dimuat (HTTP 403/404/410).
- **Utilitas baru:** **Bersihkan URL Default Lama** dan **Audit Foto Profil Kustom Tim**.
- Anggota dengan foto kustom tetap memakai fotonya; menghapus foto di `AddEditTeamScreen` otomatis kembali ke foto default aktif.

### 🛠 Perbaikan / Patch
- **`HKBP_PERAWANG-8S`:** `NetworkImageLoadException` 403/410 diatasi dengan widget `SafeAvatarImage` pada layar profil & dashboard.
- **`HKBP_PERAWANG-8T`:** `cloud_firestore/permission-denied` di `QuickActionsService` kini dicatat sebagai info, bukan error.
- Seluruh 11 temuan review Sentry PR #233 diselesaikan.

### 🔒 Peningkatan dan Keamanan
- `firestore.rules`: pemisahan `/config/sticker` dan validasi `/config/team_settings` (baca publik, tulis oleh `admin`/`editor`).
- Transaksi atomik `runTransaction` pada `saveDefaultProfileImageUrl()` agar pembaruan tidak saling menimpa.
- Regression tests baru, `flutter analyze` bebas isu & 62/62 tes lulus.
- Pembaruan aturan kerja & kebijakan versi aplikasi di `AGENTS.md`.

</details>

<details markdown="1">
<summary><strong>Versi 2.24.2+136 - 2026-11-25</strong></summary>

### ✨ Fitur Baru
- **Kategori tim dinamis via Firestore & Dashboard Admin (`CategoryTeam`, `TeamCategoryProvider`, `DynamicTeamPageSections`):** penambahan, pemindahan, pengurutan, penggantian gaya judul, dan penyembunyian kategori langsung berlaku tanpa mengubah kode aplikasi.
- **`CategoriesTeamScreen`:** 4 tab halaman (`Fungsionaris`, `Info Huria`, `Tim Multimedia`, `Semua`), drag-and-drop urutan, sakelar tampil/sembunyi, serta gaya `Kartu`/`Badge`.
- **Redesain daftar tim selaras web `hkbpperawang.org` (`TeamSectionHeaderCard`, `TeamSubCategoryBadge`, `TeamMemberWrapGrid`):** kartu judul bergradien, badge sub-kategori, dan potret bundar (2 kolom di ponsel, 3-4 kolom di tablet/desktop).
- **Tim Multimedia** dikelompokkan otomatis per sub-divisi (`Devisi Digital`, `Devisi Dokumentasi`, `Devisi Publikasi`).

### 🛠 Perbaikan / Patch
- **Loop shimmer bagian tim `InfoHuriaScreen`:** `TeamProvider.teamsStream` kini mengirim snapshot terakhir ke setiap *late subscriber*, sehingga data cache tampil instan tanpa kedipan.
- Listener debug redundan di `InfoHuriaScreen` dihapus.

### 🔒 Peningkatan dan Keamanan
- Verifikasi otorisasi sisi klien *fail-closed* (`admin`/`editor`) pada pengelolaan kategori.
- *Cascade rename* atomik: mengganti nama kategori memperbarui seluruh dokumen `teams` terkait (Sentry `21034757/0`).
- Kategori **`Pegawai Gereja`** dipindah dari `InfoHuriaScreen` ke bagian bawah `FungsionarisScreen`.
- Pengujian unit & widget baru (`42/42 All tests passed!`).

</details>

<details markdown="1">
<summary><strong>Versi 2.24.1+135 - 2026-11-25</strong></summary>

### ✨ Fitur Baru
- **Data real & aksi cepat Admin Dashboard (`HomeDashboard`):** seksi `"Ringkasan Data Pelayanan"` dan `"Aksi Cepat Parhalado"` (`Kelola Warta`, `Kirim Notifikasi`, `Jadwal Ibadah`, `Tambah Postingan`) dengan `RefreshIndicator`.
- **Skeleton tabel Beranda (`JadwalTableSkeleton`):** kerangka memuat kini menyerupai tata letak nyata Beranda.

### 🛠 Perbaikan / Patch
- **`RenderFlex` overflow halaman Blog (`BlogScreen`, `BlogScreenHeader`):** header tidak lagi terpotong pada layar `320px-360px` maupun skala font besar.
- **Konten GitHub di menu Tentang (`WebContentScreen`, `TentangAplikasiScreen`):** halaman tampil bersih, gambar dan tautan relatif terbuka dengan benar (Sentry `21012418/0`, `21013115/0`).
- *Pull-to-refresh* dashboard tetap menjaga posisi scroll (Sentry `21011267/0`).

### 🔒 Peningkatan dan Keamanan
- **Tema *edge-to-edge* Android 15/16 (`values-v35/styles.xml`):** tanpa atribut terdepresiasi, mencegah peringatan di Google Play Console.
- Delay simulasi 2 detik di `HomeScreen` dihapus agar konten cache langsung tampil.
- Preferensi `"Buka langsung Pembaca Bawaan jika sudah di-cache"` kini default aktif.
- `ThemeModeSwitcher.sidebarBar()` disederhanakan, dan kartu skor sintetis (`Performance Score`, `"Performa Aplikasi"`) dihapus.
- Tautan `.md` dari host tak tepercaya dialihkan ke browser eksternal (Sentry `21010257/0`).

</details>

<details markdown="1">
<summary><strong>Versi 2.24.0+134 - 2026-11-24</strong></summary>

### ✨ Fitur Baru
- **Mode Gelap & Terang menyeluruh (`ThemeProvider`, `AppTheme`, `AppColorTokens`):** 3 mode (`ThemeMode.system`, `ThemeMode.light`, `ThemeMode.dark`) yang tersimpan di `SharedPreferences`.
- **Tombol tema beranimasi (`ThemeModeSwitcher`, `CircularThemeReveal`):** efek sapuan melingkar dari titik sentuhan, dipasang di `Sidebar`, `DashboardSidebar`, dan `SettingsScreen`.
- Seluruh App Shell, layar publik Jemaat, pembaca konten, penampil PDF, layar autentikasi, dan Admin Dashboard menyesuaikan kedua mode.
- Logo Tim Multimedia pada `TimDigitalScreen` adaptif mengikuti mode tampilan.

### 🛠 Perbaikan / Patch
- **`HKBP_PERAWANG-8R` (`AuthService.getCurrentUser()`):** kegagalan jaringan sementara saat `user.reload()` kembali ke pengguna lokal dan tidak lagi dikirim sebagai error.
- **`HKBP_PERAWANG-6H`:** crash sintetis `SIGSEGV` dari Google Play Robo Test disaring.
- **Double shimmer `MainPage`:** overlay shimmer global `720ms` diganti `FadeTransition` `140ms`.
- Error assertion `ListTile background color or ink splashes may be invisible.` saat mengganti tema diperbaiki.

### 🔒 Peningkatan dan Keamanan
- **Sentralisasi arsitektur tema (`lib/core/theme/`):** warna, tipografi, spasi, dan radius disatukan dalam satu modul.
- **Lebar konten responsif (`ResponsiveContentConstraint`):** `maxWidth: 960px` terpusat untuk tablet/desktop/web.
- Token warna semantik berkontras WCAG 2.2 AA (`context.colors`).
- `NotificationHandler._syncTopicSubscriptions()` menangani sesi kadaluwarsa dan gangguan koneksi tanpa tiket Sentry palsu.

</details>

<details markdown="1">
<summary><strong>Versi 2.23.0+133 - 2026-11-23</strong></summary>

### ✨ Fitur Baru
- **Popup pemutar video YouTube dalam aplikasi (`YouTubeHelper`, `YouTubeVideoPopup`):** untuk postingan `format: video` / `post_format: video`, dengan mode layar penuh, rotasi otomatis mengikuti rasio video, aksi Bagikan & Buka di YouTube.
- **Antrean & Video Berikutnya (*Up Next*):** navigasi *Sebelumnya / Berikutnya* tanpa menutup pemutar.
- **Simpan & Lanjutkan Posisi Terakhir (*Resume Playback*):** strip *"Melanjutkan dari MM:SS"* dan tombol *"Dari awal"*.
- **Seksi "Video Terbaru" di Beranda & tab "Video" di Blog (`LatestVideosSection`).**
- **Mode Hemat Kuota Video YouTube (`settings_video_data_saver`):** menunda *autoplay* saat memakai data seluler.
- **Video Tersimpan (Bookmark Favorit) (`BookmarkedVideosSheet`).**
- Overlay ikon *Play* pada thumbnail postingan video dan badge `Video` di `AllPostsScreen`.

### 🔒 Peningkatan dan Keamanan
- Dokumen YouTube IFrame Player API memakai `origin`/`referrer` `https://www.hkbpperawang.org` (mencegah Error 153 di Android WebView).
- Kueri "Video Terbaru" dibatasi (`fetchLimit` default 100) untuk mencegah *unbounded reads* (Sentry `20893193/0`).
- Unit & widget tests baru (`post_video_test.dart`, `youtube_video_popup_test.dart`).

</details>

<details markdown="1">
<summary><strong>Versi 2.22.2+132 - 2026-11-22</strong></summary>

### 🛠 Perbaikan / Patch
- **`HKBP_PERAWANG-8Q` (`DrivePdfViewerScreen`):** error sub-resource dan jaringan transien WebView dicatat sebagai info; error main frame menampilkan pesan ramah dengan opsi *Muat Ulang* / *Buka dengan Penampil Bawaan*.
- **`HKBP_PERAWANG-8P` (`WartaCategoryService`):** penolakan attestasi App Check pada stream `warta_categories` tidak lagi memicu tiket Sentry palsu.

</details>

<details markdown="1">
<summary><strong>Versi 2.22.1+131 - 2026-11-21</strong></summary>

### ✨ Fitur Baru
- **Bottom control bar terpadu (`DrivePdfViewerScreen`):** navigasi halaman (`‹  1 / 40  ›`), dialog *"Lompat ke Halaman"*, dan zoom ringkas (`−  100%  +`).
- **Zoom native Android WebView (`WebViewZoomPlugin.kt`):** tombol zoom memakai mesin yang sama dengan gestur *pinch-to-zoom*, rentang `100%`–`300%`.
- **Revalidasi otomatis cache PDF (`PDFCacheService`):** banner *"Versi terbaru dokumen tersedia — [Muat Ulang]"* dan tombol `Muat Ulang` di `PDFHeader`.
- **Indikator status 3-simbol Warta Acara:** hijau = `Tersedia offline`, oren = `Belum diunduh`, merah = `Link tidak tersedia`.
- **Pindah dua arah WebView dan Pembaca Bawaan:** tombol `Buka di WebView (Google Drive)` dan `Buka di Pembaca Bawaan`.
- **Silent background prefetch:** maksimal 2 Warta terbaru diunduh hanya saat Wi-Fi aktif, dengan progress bar persentase + ukuran.
- **Smart Cache** (*"Buka langsung Pembaca Bawaan jika sudah di-cache"*) dan *Resume Last Page* (`PdfReadingProgressService`).
- Efek suara notifikasi baru (`notification_sound.mp3`).

### 🛠 Perbaikan / Patch
- **`HKBP_PERAWANG-8M`:** resource suara notifikasi tidak lagi dihapus Android Resource Shrinker, sehingga notifikasi tampil saat aplikasi di *foreground*; ada fallback suara default sistem.
- Tombol zoom yang sebelumnya hanya menambah jarak antar halaman (CSS `zoom:`) diganti jalur native.
- Renderer mode offline di `PDFViewerScreen` konsisten memakai `PdfViewPinch` (`pdfx`).
- **`HKBP_PERAWANG-8K` (`BlogScreen`):** noise log attestasi App Check disaring.

### 🔒 Peningkatan dan Keamanan
- Validasi *magic header* `%PDF-` agar berkas HTML/corrupt otomatis dibersihkan.
- Refresh non-destruktif dan atomik: cache PDF lama tetap aman bila unduhan pengganti gagal (Sentry `20818326/1`, `20819549/0`).
- Tombol *Pop-out* dan toolbar bawaan Google Drive Preview disembunyikan secara *fail-safe* (CSS-only).
- Injeksi skrip zoom hanya untuk URL tepercaya Google Drive/Docs.

</details>

<details markdown="1">
<summary><strong>Versi 2.20.0+127- 2026-11-20</strong></summary>

### ✨ Fitur Baru
- Warta Acara kini punya kategori utama dan sub-kategori yang tersusun rapi di bawah kategori induknya.
- Warta yang aktif kini juga tampil di Blog, bisa difilter berdasarkan kategori, dicari, dan dibuka langsung sebagai PDF.

### 🎨 Tampilan & Pengalaman Pengguna
- Kartu warta tampil lebih ringkas, dengan tanggal ibadah yang jelas di bagian kiri kartu.

### 🔒 Peningkatan Keamanan & Privasi
- Admin kini bisa mengatur warta mana saja yang tampil di Blog, baik per kategori maupun per warta.
- Pengaturan yang sudah disimpan admin tidak lagi hilang atau tertimpa saat sinkronisasi warta.

### 🚀 Peningkatan Kecepatan & Performa
- Daftar warta di Blog kini lebih stabil, tidak berkedip atau tiba-tiba hilang saat dimuat.

### 🛠 Perbaikan Masalah & Stabilitas
- Peringatan bahasa Indonesia yang muncul saat aplikasi pertama dibuka sudah diperbaiki.
- Membuka aplikasi dari pintasan atau notifikasi kini tetap menampilkan header dan menu bawah, tanpa membuka halaman ganda.
- Sinkronisasi warta sudah diperbaiki, kategori dan pengaturan lama tetap terjaga.

</details>

<details markdown="1">
<summary><strong>Versi 2.19.1+126 - 2026-11-19</strong></summary>

### ✨ Fitur Baru
- Menu Warta Acara di dashboard kini lebih rapi, dengan sub-menu untuk semua warta dan untuk kategori.
- Kategori warta kini bisa disinkronkan otomatis dari konten yang ada, dan admin bisa memilih mana kategori utama dan mana sub-kategori.

### 🎨 Tampilan & Pengalaman Pengguna
- Ikon pintasan di layar utama kini tampil lebih rapi dengan warna biru dan ukuran yang pas.
- Label kategori di kartu warta kini lebih mudah dibedakan, kategori Bahasa Batak ditandai dengan warna merah.

### 🔒 Peningkatan Keamanan & Privasi
- Hanya admin dan editor yang bisa mengubah kategori Warta Acara.

### 🚀 Peningkatan Kecepatan & Performa
- Aplikasi kini lebih ringan dan lancar di ponsel spesifikasi rendah, tidak lagi sering macet saat memuat postingan.

### 🛠 Perbaikan Masalah & Stabilitas
- Memperbaiki aplikasi yang tiba-tiba menutup saat membuka Blog.
- Perbaikan sinkronisasi kategori agar daftar kategori tidak hilang, tidak duplikat, dan namanya tetap benar.
- Aplikasi kini bisa dipasang di lebih banyak perangkat Android.

</details>

<details markdown="1">
<summary><strong>Versi 2.17.0+123 - 2026-11-19</strong></summary>

### ✨ Fitur Baru
- Kategori blog kini tersinkron otomatis dari artikel yang ada, dan jumlah artikel per kategori dihitung lebih akurat.
- Admin kini bisa mengatur sendiri apakah sebuah kategori tampil di Blog, di Warta Acara, atau keduanya, tanpa perlu pembaruan aplikasi.
- Tab kategori di Blog dan Warta Acara kini diperbarui otomatis saat admin mengubah pengaturan.

### 🔒 Peningkatan Keamanan & Privasi
- Pengaturan tampilan kategori yang sudah diatur admin tidak lagi tertimpa saat sinkronisasi.

### 🛠 Perbaikan Masalah & Stabilitas
- Perbaikan sinkronisasi kategori agar tidak ada kategori yang hilang atau muncul kosong saat jaringan bermasalah.
- Perbaikan tampilan kategori agar tidak duplikat dan tetap sesuai dengan artikel aslinya.

</details>

<details markdown="1">
<summary><strong>Versi 2.16.0+122 - 2026-11-18</strong></summary>

### ✨ Fitur Baru
- Galeri foto kini bisa dibuka sebagai tampilan geser, dengan tombol sebelum dan sesudah, penanda nomor foto, perbesar dengan cubit, dan deretan gambar kecil di bawah.
- Mengetuk gambar di dalam artikel kini langsung membuka galeri dari gambar tersebut.
- Info penulis artikel kini tampil di kartu tersendiri yang lebih jelas, lengkap dengan nama, peran, dan foto.
- Judul banner Partangiangan kini mengikuti judul yang sudah diatur, termasuk saat dibagikan atau diunduh.
- Warta Acara kini bisa disinkronkan dari sumber baru, lebih cepat diperbarui dan tidak duplikat.

### 🎨 Tampilan & Pengalaman Pengguna
- Tampilan galeri dipercantik dengan tombol navigasi di bawah foto, deretan gambar kecil, tombol bagikan, dan mode layar penuh saat foto diketuk.

### 🔒 Peningkatan Keamanan & Privasi
- Aplikasi disiapkan agar sumber konten tetap aman jika di masa depan dipindah ke akses privat.

### 🚀 Peningkatan Kecepatan & Performa
- Gambar kecil di galeri kini dimuat lebih hemat memori dan hanya saat dibutuhkan, sehingga galeri dengan banyak foto tetap ringan.

### 🛠 Perbaikan Masalah & Stabilitas
- Perbaikan saat membuka artikel galeri agar tidak tertahan di layar pemuatan.
- Perbaikan pembacaan artikel agar teks dengan garis atau tabel tidak terpotong.

</details>

<details markdown="1">
<summary><strong>Versi 2.15.3+121 - 2026-11-18</strong></summary>

### 🛠 Perbaikan Masalah & Stabilitas
- Penyesuaian internal pada panduan pengembangan agar lebih konsisten.

</details>

<details markdown="1">
<summary><strong>Versi 2.15.2+120 - 2026-11-17</strong></summary>

### 🎨 Tampilan & Pengalaman Pengguna
- Pembaruan besar pada tampilan aplikasi ke versi terbaru, semua layar diperbarui agar tetap modern dan konsisten.

### 🛠 Perbaikan Masalah & Stabilitas
- Aplikasi tetap stabil dan kompatibel dengan versi terbaru, dan semua pengujian berhasil lulus.

</details>

<details markdown="1">
<summary><strong>Versi 2.15.1+119 - 2026-11-17</strong></summary>

### 🛠 Perbaikan Masalah & Stabilitas
- Perbaikan kompatibilitas dengan versi terbaru agar tampilan tetap berjalan normal.

</details>

<details markdown="1">
<summary><strong>Versi 2.15.0+118 - 2026-11-15</strong></summary>

### 🚀 Peningkatan Kecepatan & Performa
- Sumber artikel kini dipindah ke tempat baru, dan gambar artikel tampil dengan benar.

### 🛠 Perbaikan Masalah & Stabilitas
- Artikel yang disimpan ulang tidak lagi membuat duplikat, termasuk saat judulnya hanya berbeda tanda hubung atau spasi.
- Kategori artikel kini terbaca lebih akurat.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.24+117 - 2026-11-15</strong></summary>

### 🛠 Perbaikan Masalah & Stabilitas
- Perbaikan pencocokan judul agar artikel yang diganti nama tidak membuat dokumen duplikat saat disimpan ulang.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.23+116 - 2026-11-13</strong></summary>

### 🛠 Perbaikan Masalah & Stabilitas
- Perbaikan error di versi web agar gambar dan konten tetap tampil normal.
- Notifikasi tetap stabil saat perangkat sedang offline ketika aplikasi dibuka.
- Gambar yang rusak dari internet tidak lagi menyebabkan error, dan hanya dicatat sebagai peringatan.
- Perbaikan pemuatan data tim agar kegagalan jaringan sesaat tidak lagi dilaporkan sebagai error.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.22+115 - 2026-11-05</strong></summary>

### 🔒 Peningkatan Keamanan & Privasi
- Menutup celah akses data tanpa izin, hanya admin dan editor yang bisa mengubah konten.
- Login dengan username kini lebih aman tanpa membuka data pengguna lain.
- Tautan eksternal dan tampilan web di dalam aplikasi kini hanya menerima tautan yang aman.
- Pemeriksaan keamanan perangkat diperkuat.
- Akses file aplikasi di Android dibatasi hanya ke folder yang diperlukan.

### 🚀 Peningkatan Kecepatan & Performa
- Proses pembuatan aplikasi menjadi lebih bersih dan efisien.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.21 - 2026-11-04</strong></summary>

## [2.14.21+114] - 2026-11-04

### 🔒 Penguatan Keamanan Sistem
* **Aturan Otorisasi Firestore (`firestore.rules` - SEC-03 & SEC-04):**
  * Membatasi akses baca `/users/{userId}` khusus pemilik akun atau peran Admin guna mencegah kebocoran data profil (*PII enumeration*).
  * Membatasi hak pembuatan notifikasi publik `/notifications/{docId}` hanya untuk peran Admin dan Editor.
  * Menyelaraskan alur registrasi (`AuthService.signUp`) dengan mengunci peran default pengguna baru ke `viewer` untuk mencegah eskalasi hak akses mandiri.
* **Otorisasi Notifikasi Siaran (`FCMService` - SEC-01):**
  * Menambahkan validasi peran pengguna pada `_ensureAuthenticated()` untuk memastikan hanya Admin dan Editor yang dapat mengirim broadcast notifikasi FCM.
* **Perlindungan Kredensial Media (`ImageKitService` - SEC-02):**
  * Mematikan pencatatan header otentikasi pada `LogInterceptor` untuk mencegah tereksposnya kunci otentikasi di console log.
  * Mengisolasi pencatatan log hanya pada mode *debug* (`kDebugMode`) dan memvalidasi ketersediaan `IMAGEKIT_PRIVATE_KEY` sebelum proses unggah dimulai.
* **Integritas Request & Kriptografi (`SecureApiService` - SEC-06):**
  * Meningkatkan pembuatan *header* `X-Request-Signature` menggunakan HMAC-SHA256 berotentikasi dengan fallback digest 64-karakter hex.
* **Keamanan Hosting & Header Web (`firebase.json` - SEC-05):**
  * Menambahkan *security headers* (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, dan `Referrer-Policy: strict-origin-when-cross-origin`) untuk melindungi portal web dari potensi *clickjacking* dan *MIME-sniffing*.
* **Guard Multiplatform (`SecurityManager` - SEC-07):**
  * Membatasi pemanggilan Google Play Integrity API khusus untuk perangkat Android native non-web, mencegah crash `MissingPluginException` saat aplikasi dijalankan di platform Web atau Desktop.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.20 - 2026-10-27</strong></summary>

### 🛠️ Fitur & Penataan Jadwal Ibadah
- **Deduplikasi & Penataan Kategori:** Menyelaraskan kueri kueri `whereIn` pada `JadwalService` untuk menangani variasi penulisan nama kategori (huruf besar/kecil dan padding spasi), mencegah duplikasi dokumen atau jadwal tersembunyi.
- **Konsistensi Slot & Urutan:** Mengoptimalkan pemetaan kode slot semantik (`buildSlotCodeMap`) dan cache lokal dokumen slot (`_categoryDocSlots`), memastikan urutan jadwal dan catatan kustom tetap konsisten di mode luring (*offline*).
- **Pengamanan Form & Dialog:** Dialog tambah/edit/migrasi kategori kini berstatus non-dismissible saat proses penulisan berjalan (`isSubmitting`), mempertahankan input pengguna jika terjadi kendala jaringan.
- **Widget Lifecycle:** Menambahkan `ValueKey` dan `didUpdateWidget` pada widget tabel jadwal (`JadwalIbadahTable`, `JadwalPATable`, `SermonParhalado`, dll.) untuk mencegah data usang (*stale data*) saat urutan kategori berubah dinamis.

### 📇 Pembaruan & Ketahanan Modul Kontak
- **Pencegahan Data Yatim & Transaksi Atomik:** Membungkus operasi tambah, rename, delete, dan seeding default kontak ke dalam `runTransaction` Firestore dengan verifikasi `categoryId` yang ketat.
- **Konsistensi Cache Offline:** Memperbaiki `_reconcileKontakData` pada `kontak_screen.dart` agar cache lokal tidak tertimpa daftar kosong saat offline, serta mempertahankan status penghapusan data secara persisten.
- **Proteksi UI & Dialog:** Menambahkan dialog konfirmasi sebelum reset kontak bawaan dan mencegah penutupan dialog secara tidak sengaja di tengah proses transaksi.
- **Firestore Security Rules:** Menambahkan aturan akses baca dan tulis pada koleksi `kategori_kontak_claims`.

### 🐛 Stabilitas & Penanganan Error (Crash Fixes)
- **Cache Parsing:** Memperbaiki `TypeError: List<dynamic> is not a subtype of List<KontakCategory>` pada `_loadFromCache` dengan pengecekan tipe dan pemetaan aman `.whereType()`.
- **Inisialisasi Firebase & Nyanyian:** Mencegah error `[core/no-app]` dan inisialisasi provider gagal dengan membuat akses Firestore bersifat malas (*lazy*) dan menambahkan proteksi `Firebase.apps.isEmpty`.
- **Kompatibilitas Web:** Menambahkan proteksi `!kIsWeb` pada kompresi/dekompresi gzip `DataCacheManager` untuk mencegah `UnsupportedError` di browser.
- **Crashlytics & Sentry:** 
  - Membungkus pelaporan Crashlytics native dalam `try-catch` guna mencegah `IllegalStateException` merusak alur logging aplikasi.
  - Menangani ketiadaan berkas `.env` secara anggun pada mode rilis produksi (karena menggunakan `--dart-define`).
  - Menghapus logging duplikat palsu dan menyaring sinyal crash sintetis dari Google Play Robo Runner.

### ⚙️ Sistem Build & Pengujian
- **Gradle & Resource AGP 9.5+:** Mengeliminasi tabrakan simbol resource duplikat Crashlytics (`com.crashlytics...` vs `com_crashlytics...`) pada `strings.xml` dan `keep.xml`.
- **Gradle Task:** Menambahkan penjagaan `onlyIf` pada `copyCustomNamedAab` agar hanya memindahkan AAB jika proses build rilis berhasil sempurna.
- **Unit Tests:** Memperbarui cakupan uji regresi pada `test/unit/sentry_fixes_test.dart` untuk verifikasi pemetaan slot dan konsistensi kategori jadwal.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.18 - 2026-10-27</strong></summary>

### 🔒 Keamanan & Sistem Rilis

- **Perlindungan Data Konfigurasi:** Menghapus berkas konfigurasi mentah dari paket instalasi aplikasi (`.aab` dan `.apk`) agar kunci akses internal tidak dapat dibaca oleh pihak luar.
- **Enkripsi Konfigurasi Otomatis:** Menyematkan pengaturan sistem langsung ke dalam kode kompilasi aplikasi secara otomatis saat proses pembuatan versi rilis.
- **Standarisasi Tanda Tangan Digital:** Menyelaraskan pengaturan sertifikat keamanan aplikasi (*keystore*) agar hasil pembuatan aplikasi selalu konsisten dan terverifikasi.
- **Pembaruan Modul Layanan:** Meningkatkan cara aplikasi membaca konfigurasi keamanan, layanan gambar, dan notifikasi agar lebih aman di versi rilis namun tetap fleksibel saat pengembangan.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.14</strong></summary>

### 🚀 Peningkatan Kinerja & Mode Offline

- Akses Tanpa Internet Lebih Pintar: Aplikasi kini jauh lebih mulus dalam menangani gangguan jaringan. Jika koneksi internet Anda tiba-tiba tidak stabil saat memuat Jadwal Ibadah atau daftar Tim, aplikasi akan langsung menampilkan data simpanan terakhir (offline) tanpa memunculkan pesan error yang mengganggu.
- Hemat Kuota di Versi Web (Komputer): Sistem kini menghentikan pemuatan data otomatis di latar belakang yang tidak diperlukan pada versi web, sehingga penggunaan memori lebih ringan dan kuota internet Anda lebih hemat.

### 🛠 Stabilitas & Perbaikan Kendala (Bug Fixes)

- Bebas Gagal Muat di Web: Memperbaiki masalah sistem yang sesekali menyebabkan aplikasi versi web gagal terbuka (crash) saat baru pertama kali dimuat.
- Kestabilan Pemuatan Data: Memperbaiki kendala internal yang sebelumnya berpotensi membuat aplikasi macet secara tiba-tiba saat memuat memori (cache) atau membuka daftar Kidung Nyanyian.
- Sinkronisasi Kategori Tim: Memperbaiki jalur pembacaan data untuk Kategori Tim agar sistem selalu menampilkan data yang paling akurat dari server.

</details>

<details markdown="1">
<summary><strong>Versi 2.14.13</strong></summary>

<br/>

### 🚀 Peningkatan Kecepatan & Performa

- Warta Acara Lebih Gesit: Proses memuat dan menampilkan kategori pada halaman Warta Acara kini berjalan jauh lebih cepat.
- Manajemen Penyimpanan (Cache) Lebih Cerdas: Sistem penghitungan ukuran dan pembersihan data sementara (seperti cache dokumen PDF dan Warta) telah dioptimalkan agar diproses secara bersamaan, sehingga aplikasi terasa lebih ringan.
- Sinkronisasi & Pembaruan Instan: Proses sinkronisasi data yang tertunda dan pembaruan data statistik kini bekerja lebih efisien di latar belakang tanpa membebani aplikasi.
- Pengaturan Jadwal & Tim Tanpa Jeda: Menyusun ulang urutan Jadwal Ibadah dan daftar Tim kini berjalan seketika (responsif) tanpa waktu tunggu.
- Penghapusan Data Cepat: Menghapus banyak data sekaligus (seperti riwayat notifikasi atau kategori dokumen) kini dieksekusi lebih cepat dari sebelumnya.

### 🔒 Keamanan & Perlindungan Privasi

- Perlindungan Tautan (Link) & Unduhan: Aplikasi kini secara otomatis mendeteksi dan mencegah Anda membuka tautan berbahaya dari konten teks, serta memblokir unduhan file dari koneksi yang tidak aman.
- Privasi Data Pengguna Lebih Ketat: Menutup celah akses publik sehingga data pribadi Anda mendapatkan perlindungan privasi yang maksimal.
- Penghapusan Akun Tuntas: Memperbaiki sistem agar saat akun dihapus, seluruh data yang terkait benar-benar terhapus bersih dari server.
- Verifikasi Sistem Internal: Peningkatan keamanan sistem belakang (backend) untuk memastikan hanya aplikasi resmi dan aman yang dapat mengakses database.

### 🛠 Stabilitas & Perbaikan Kendala (Bug Fixes)

- Anti-Crash Saat Aplikasi Dibuka: Memperbaiki masalah yang terkadang menyebabkan aplikasi keluar dengan sendirinya (crash) saat baru dibuka, terutama ketika sistem sedang memuat data jaringan di latar belakang.
- Tampilan Pesan (Notifikasi) Lebih Aman: Memperbaiki error sistem yang sesekali muncul ketika aplikasi mencoba menampilkan pesan pemberitahuan di layar pada halaman yang keburu ditutup oleh pengguna.
- Tampilan Jadwal Mode Offline: Memperbaiki masalah sistem pembacaan data yang terkadang membuat Jadwal Ibadah gagal ditampilkan saat aplikasi dibuka tanpa koneksi internet (offline).

</details>

<details markdown="1">
<summary><strong>Versi 2.14.12</strong></summary>

<br/>

### 🚀 Peningkatan Kecepatan & Performa
- Sistem Notifikasi Lebih Cepat: Kami telah mengoptimalkan cara aplikasi memproses data notifikasi, sehingga berjalan lebih ringan dan menghemat waktu pemrosesan secara signifikan.
- Pembersihan Memori Lebih Gesit: Proses menghapus memori sementara (cache) untuk dokumen PDF kini diproses secara bersamaan di latar belakang, membuat performa aplikasi tetap terjaga dan lebih responsif.

### 🛠 Stabilitas & Perbaikan Kendala (Bug Fixes)
- Anti-Crash Saat Aplikasi Dibuka: Memperbaiki masalah sistem yang terkadang menyebabkan aplikasi menutup sendiri secara paksa (crash) sesaat setelah dibuka, terutama ketika koneksi jaringan sedang lambat dalam memuat data awal.
- Stiker Tetap Lancar Tanpa Internet: Meningkatkan kestabilan sistem pemuatan Stiker. Kini, jika koneksi internet Anda terputus atau tidak stabil, aplikasi akan dengan pintar beralih memuat stiker dari penyimpanan offline tanpa memunculkan error.

</details>

</details>

---

<br/>

## 📬 Info Lainnya

Kami menerima **Kritik, Masukan, dan Saran** terkait fitur dan pengembangan aplikasi.  
Bagi Amang Inang yang memiliki ide atau permintaan terkait aplikasi, dapat mengirimkan pesan melalui sosial media HKBP Perawang:

- **Facebook:** [https://fb.com/HKBPPerawang](https://fb.com/HKBPPerawang)
- **Instagram:** [https://instagram.com/HKBPPerawang](https://instagram.com/HKBPPerawang)

**Hormat Kami,**  
_Devisi Digital Tim Multimedia HKBP Perawang_
