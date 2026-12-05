# Software Requirements Specification (Ringkas) — Lapor Kampus

**Versi:** 1.0  
**Tanggal:** 2026-11-11  
**Kelompok:** Tim OPTIMA — Fenzy Septia Marthanti, Agustin Salsabilla, Lily Putri Andini

---

## 1. Tujuan Dokumen

Dokumen ini mendefinisikan kebutuhan fungsional dan non-fungsional aplikasi Lapor Kampus
(pelaporan kerusakan fasilitas di 6 kampus UAD dengan pelacakan status) sebagai dasar
desain UI (M03) dan implementasi (M04).

**Peran pengguna:** Pelapor (mahasiswa, dosen, karyawan UAD), Admin SIMERU kampus,
Petugas maintenance. Pimpinan kampus (rekap saja) belum punya user story.

---

## 2. Kebutuhan Fungsional

ID FR-01 s.d. FR-06 dan PRV-03/PRV-04 mengikuti `Req ID` di `stories.md`.

| ID | Deskripsi | Sumber User Story | Prioritas |
|---|---|---|---|
| FR-01 | Sistem menampilkan form laporan dengan pengingat "Foto objek kerusakan, bukan orang", menerima lokasi (kampus, gedung, lantai, ruang), deskripsi, dan satu foto, lalu menyimpan laporan berstatus Pending dan menampilkan "Laporan terkirim"; bila ada kolom kosong, laporan tidak terkirim dan pesan error muncul di bawah kolom tersebut | US-01 | Must |
| FR-02 | Sistem menerima kategori (listrik, sanitasi, furniture, AC, bangunan, lainnya) dan urgensi (rendah, sedang, tinggi), menyimpannya bersama laporan, menolak pengiriman tanpa kategori ("Pilih kategori kerusakan"), dan memberi penanda khusus pada laporan urgensi tinggi di dashboard admin | US-02 | Must |
| FR-03 | Sistem menampilkan status laporan (Pending, Diverifikasi, Diproses, Selesai) beserta waktu perubahannya, dan mengirim notifikasi perubahan status hanya bila notifikasi diaktifkan; status terbaru tetap terlihat saat notifikasi mati | US-03 | Must |
| FR-04 | Sistem menampilkan dashboard admin berisi semua laporan masuk, dengan saringan kampus/kategori/urgensi dan laporan urgensi tinggi di urutan teratas; admin dapat memverifikasi laporan dan menugaskan satu petugas, sehingga status menjadi Diverifikasi dan nama petugas tercatat | US-04 | Must |
| FR-05 | Sistem menampilkan kepada petugas laporan yang ditugaskan kepadanya (kategori, urgensi, lokasi, foto, deskripsi, tanpa identitas pelapor) dan memungkinkan petugas mengubah status menjadi Diproses lalu Selesai dengan waktu tercatat | US-05 | Must |
| FR-06 | Sistem menampilkan riwayat laporan milik pengguna (terbaru di atas; kategori, lokasi, status, tanggal kirim), tanpa laporan pengguna lain, dan pesan "Belum ada laporan" dengan tombol buat laporan bila kosong | US-06 | Must |
| FR-07 | Sistem mencatat setiap perubahan status (siapa, kapan) dan hanya mengizinkan perubahan oleh admin atau petugas yang ditugaskan | US-03, US-04, US-05 | Must |
| FR-08 | Sistem membatasi data menurut peran: pelapor hanya laporannya, petugas hanya tugasnya dan tanpa identitas pelapor, identitas pelapor hanya terlihat admin | US-05, US-06 | Must |
| FR-09 | Sistem menghapus satu laporan beserta fotonya setelah pelapor mengonfirmasi, lalu menampilkan "Laporan berhasil dihapus" | US-PRV-03 | Must |
| FR-10 | Sistem menghapus akun dan semua data setelah konfirmasi (maks. 2 ketukan): profil dan preferensi dihapus, laporan belum selesai dihapus, laporan selesai dianonimkan, pengguna keluar dengan pesan "Semua data berhasil dihapus" | US-PRV-03 | Must |
| FR-11 | Sistem mengekspor profil, laporan, dan riwayat status pengguna ke CSV/JSON yang dapat disimpan atau dibagikan | US-PRV-04 | Should |
| FR-12 | Sistem menyediakan Pengaturan dengan sakelar notifikasi dan GPS otomatis (default mati), serta akses ke kebijakan privasi dan kanal keluhan | (turunan UX-02, PRV-05; belum ada story) | Must |
| FR-13 | Sistem mengizinkan pelapor mengedit isi, foto, dan lokasi laporan selama status Pending | (turunan PRV-06) | Should |
| FR-14 | Sistem mengunci aplikasi dengan PIN lokal (aktifkan, verifikasi, ganti, nonaktifkan) | (turunan SEC-02) | Should |
| FR-15 | Sistem menampilkan rekap laporan per kampus/kategori/status tanpa identitas kepada pimpinan | (belum ada story) | Could |

> Won't (sesuai charter): lapor kehilangan/penemuan barang, peta interaktif + GPS tagging otomatis,
> login SIMERU, chat dan rating petugas.

---

## 3. Kebutuhan Non-Fungsional

Dikompilasi dari register M01 (R1 `data-inventory`, R2 `ethics-matrix`, R3 `pdp-rights-map`,
R4 `owasp-assessment`, R5 `dark-pattern-audit`).

| ID | Kategori | Deskripsi | Cara Verifikasi | Status |
|---|---|---|---|---|
| PRV-01 | Privasi | Hanya data R1 (D01–D12) yang dikumpulkan; data pada daftar "Tidak Dikumpulkan" tidak diminta/disimpan | Audit field form terhadap R1; tidak ada network call di M04 | Belum |
| PRV-02 | Privasi | Tanpa SDK analytics, iklan, atau crash reporting pihak ketiga; hanya Firebase mulai M05 | Cek `pubspec.yaml` dan `pubspec.lock` | Belum |
| PRV-03 | Privasi | Hapus akun/data maks. 2 ketukan (pilih → konfirmasi); laporan diproses dianonimkan | Uji manual: Pengaturan → Hapus → konfirmasi | Belum |
| PRV-04 | Privasi | Ekspor profil dan seluruh laporan ke format portabel (UU PDP Ps. 7) | Uji: file JSON/CSV ter-generate dan bisa dibuka | Belum |
| PRV-05 | Privasi | Kebijakan privasi dan kanal keluhan dapat dibuka dari dalam aplikasi | Uji manual; dokumen kebijakan sudah ada (M01) | Sebagian |
| PRV-06 | Privasi | Koreksi profil dan laporan selama `pending` (UU PDP Ps. 6) | Uji: edit laporan pending berhasil, non-pending ditolak | Belum |
| PRV-07 | Privasi | EXIF (termasuk koordinat) dihapus dari foto sebelum disimpan/diunggah; ada petunjuk "jangan memotret orang" | Uji: foto hasil tidak memuat EXIF | Belum |
| PRV-08 | Privasi | Izin lokasi hanya saat dipakai; koordinat diambil sekali saat kirim; tanpa pelacakan latar belakang | Code review + uji izin | Belum |
| PRV-09 | Privasi | Identitas pelapor (nama, email) hanya terlihat admin | Uji per role (M04 model, M05 rules) | Belum |
| PRV-10 | Privasi | Masa retensi laporan/foto (usulan 3 tahun sejak selesai) dan SOP penghapusan disepakati dengan admin SIMERU | Dokumen kesepakatan | Belum |
| SEC-01 | Keamanan | Data sensitif (status PIN, hash PIN) disimpan di `flutter_secure_storage`, bukan SharedPreferences | Code review `SecureStorageService`, `PinService` | ✅ M01 |
| SEC-02 | Keamanan | PIN memakai PBKDF2-HMAC-SHA256 (120.000 iterasi), salt acak 16 byte, perbandingan waktu-konstan | Code review `PinService` | ✅ M01 |
| SEC-03 | Keamanan | `allowBackup=false`, `avoid_print` aktif, tanpa `print` di `lib/` | `flutter analyze`, `git grep "print("` (bukti `sec-03-*.txt`) | ✅ M01 |
| SEC-04 | Keamanan | Tanpa secret di repo (`.env`, `*.jks`, `key.properties` di `.gitignore`); `pubspec.lock` di-commit | `git grep -niE "secret\|api.?key\|password"` | Sebagian |
| SEC-05 | Keamanan | Cleartext HTTP dilarang; semua jaringan HTTPS | Cek `network_security_config.xml` | Perlu perbaikan |
| SEC-06 | Keamanan | Tanpa izin INTERNET sampai M05; CAMERA ditambah hanya saat fitur foto dibuat | Cek `AndroidManifest.xml`; isi `sec-06-permisions.txt` | Sebagian |
| SEC-07 | Keamanan | Hak akses 4 peran ditegakkan oleh Firestore/Storage rules, bukan hanya UI | Uji per role sebelum rilis M05 | Belum |
| SEC-08 | Keamanan | Validasi unggahan foto: tipe dan ukuran dibatasi, nama file diacak | Uji unggah file tidak sah (M05) | Belum |
| UX-01 | UX | Lulus audit dark pattern pada setiap rilis milestone | `evidence/ux-01-audit-[milestone].md` | Belum |
| UX-02 | UX | GPS otomatis dan notifikasi default mati; persetujuan bisa ditarik kapan saja | Uji: instal baru → sakelar mati | Belum |
| UX-03 | UX | Teks ≥ 14sp, kontras AA, label aksesibilitas pada kontrol utama | Uji manual + Accessibility Scanner | Belum |
| UX-04 | UX | Penolakan izin tidak menghalangi fungsi inti (membuat dan mengirim laporan) | Uji: tolak izin → laporan tetap terkirim | Belum |
| UX-05 | UX | Urgensi tinggi tampil menonjol di dashboard admin dan memicu notifikasi | Uji: laporan urgensi tinggi tampil di atas/bertanda | Belum |
| UX-06 | UX | Status hanya berubah oleh aksi admin/petugas yang tercatat (siapa, kapan) | Uji: ubah status → riwayat tercatat | Belum |

---

## 4. Batasan Sistem

- Aplikasi Flutter (Dart) untuk Android dan iOS; backend Firebase free tier (Authentication, Firestore, Storage, Cloud Messaging) baru aktif di M05
- M01–M04: data lokal/in-memory lewat `LaporanRepository`; peralihan ke Firestore cukup lewat sakelar `USE_REMOTE` (M05)
- Lokasi dipilih manual (kampus → gedung → lantai → ruang); GPS otomatis opsional dan default mati
- Autentikasi terpisah dari SIMERU; verifikasi civitas lewat domain email kampus (M05)
- Alur status tetap: `pending` → `diverifikasi` → `diproses` → `selesai`
- Cakupan: 6 kampus UAD, ±50 gedung, ±15.000 civitas
- Data pelapor tunduk pada UU PDP No. 27/2022; penggunaan resmi memerlukan koordinasi dengan admin SIMERU tiap kampus
- Waktu pengerjaan: satu semester

---

## 5. Asumsi

- Pada M04 peran (pelapor/admin/petugas) disimulasikan lewat pemilih peran lokal; peran sungguhan ditegakkan di M05
- Notifikasi pada M04 berupa notifikasi dalam aplikasi/lokal; push notification (FCM) baru di M05
- Isi notifikasi tidak memuat data pribadi (cukup "Status laporanmu berubah")
- Pelapor menggunakan perangkat pribadi dan mengelola PIN-nya sendiri
- Admin SIMERU bersedia masa transisi paralel dengan alur WhatsApp
- Target bisnis dari charter: pelapor mendapat kejelasan status ≤ 24 jam sejak laporan masuk



