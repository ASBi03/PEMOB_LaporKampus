# Traceability Matrix — Lapor Kampus

**Versi:** 1.1  
**Tanggal:** 2026-12-05  
**Kelompok:** Tim OPTIMA — Fenzy Septia Marthanti, Agustin Salsabilla, Lily Putri Andini  
**Sumber:** `stories.md`, `srs.md` (FR-01..FR-15, PRV/SEC/UX), `usecase.md` (UC1..UC14), `classdiagram.md`, `sequence/skenario-1.md`, `sequence/skenario-2.md`

Matriks ini menghubungkan **requirement → user story → use case → layar → test**. Nama layar bersifat **sementara** sampai wireframe M03 final. Kolom *Status M04* diperbarui saat implementasi berjalan.

---

## Tabel 1 — Requirement Fungsional

| FR | Ringkasan | User Story | Use Case | Layar | Prioritas | Status M04 | Test |
|---|---|---|---|---|---|---|---|
| FR-01 | Form laporan (lokasi, deskripsi, 1 foto) → status Pending | US-01 | UC1, UC10 | BuatLaporanScreen | Must | Belum | T-01 |
| FR-02 | Kategori dan urgensi; penanda urgensi tinggi | US-02 | UC11 (include UC1) | BuatLaporanScreen, DashboardAdminScreen | Must | Belum | T-02 |
| FR-03 | Tampil status + waktu; notifikasi hanya bila aktif | US-03 | UC2, UC13 | RiwayatLaporanScreen, DetailLaporanScreen | Must | Belum | T-03 |
| FR-04 | Dashboard admin: saring, verifikasi, tugaskan petugas | US-04 | UC5, UC14 | DashboardAdminScreen | Must | Belum | T-04 |
| FR-05 | Petugas lihat tugas (tanpa identitas pelapor) dan ubah status | US-05 | UC6 | TugasPetugasScreen | Must | Belum | T-05 |
| FR-06 | Riwayat laporan milik sendiri | US-06 | UC3 | RiwayatLaporanScreen | Must | Belum | T-06 |
| FR-07 | Catat perubahan status (siapa, kapan) | US-03, US-04, US-05 | UC12 | DetailLaporanScreen (log riwayat) | Must | Belum | T-07 |
| FR-08 | Pembatasan data menurut peran | US-05, US-06 | UC3, UC5, UC6 | Semua layar per peran | Must | Belum | T-08 |
| FR-09 | Hapus satu laporan + foto | US-PRV-03 | UC4 | DetailLaporanScreen | Must | Belum | T-09 |
| FR-10 | Hapus akun dan semua data (maks. 2 ketukan) | US-PRV-03 | UC7 | PengaturanScreen | Must | Belum | T-10 |
| FR-11 | Ekspor data ke CSV/JSON | US-PRV-04 | UC8 | PengaturanScreen | Should | Belum | T-11 |
| FR-12 | Pengaturan: notifikasi, GPS, kebijakan privasi, keluhan | (turunan UX-02, PRV-05) | UC9 | PengaturanScreen | Must | Belum | T-12 |
| FR-13 | Edit laporan selama Pending | (turunan PRV-06) | — belum ada | EditLaporanScreen | Should | Belum | T-13 |
| FR-14 | PIN lokal | (turunan SEC-02) | — belum ada | PinScreen | Should | Sebagian (service M01) | T-14 |
| FR-15 | Rekap untuk pimpinan | — belum ada | — belum ada | RekapScreen | Could | Belum | T-15 |

---

## Tabel 2 — Requirement Non-Fungsional

| ID | Kategori | Terkait FR / UC | Verifikasi | Status | Test |
|---|---|---|---|---|---|
| PRV-01 | Data minimal sesuai R1 | FR-01, UC1 | Audit field form vs R1 | Belum | T-16 |
| PRV-02 | Tanpa SDK analytics/iklan/crash pihak ketiga | Seluruh app | Cek `pubspec.yaml`/`pubspec.lock` | Belum | T-17 |
| PRV-03 | Hapus akun/data maks. 2 ketukan | FR-09, FR-10, UC4, UC7 | Uji manual | Belum | T-09, T-10 |
| PRV-04 | Ekspor data | FR-11, UC8 | Uji file ter-generate | Belum | T-11 |
| PRV-05 | Kebijakan privasi + kanal keluhan di app | FR-12, UC9 | Uji manual | Sebagian | T-12 |
| PRV-06 | Koreksi data selama pending | FR-13 | Uji edit pending/non-pending | Belum | T-13 |
| PRV-07 | Hapus EXIF + petunjuk "jangan memotret orang" | FR-01, UC1 | Uji foto tanpa EXIF | Belum | T-01 |
| PRV-08 | Izin lokasi hanya saat dipakai | FR-12 | Code review + uji izin | Belum | T-18 |
| PRV-09 | Identitas pelapor hanya terlihat admin | FR-05, FR-08 | Uji per peran | Belum | T-08 |
| PRV-10 | Retensi dan SOP penghapusan | FR-10 | Dokumen kesepakatan | Belum | — |
| SEC-01 | Data sensitif di secure storage | FR-14 | Code review | Selesai (M01) | T-14 |
| SEC-02 | PIN PBKDF2 + salt | FR-14 | Code review `PinService` | Selesai (M01) | T-14 |
| SEC-03 | `allowBackup=false`, tanpa `print` | — | `flutter analyze`, `git grep` | Selesai (M01) | — |
| SEC-04 | Tanpa secret di repo | — | `git grep` | Sebagian | — |
| SEC-05 | Tanpa cleartext HTTP | — | Cek network config | Perlu perbaikan | — |
| SEC-06 | Izin minimum | — | Cek manifest | Sebagian | — |
| SEC-07 | Hak akses 4 peran ditegakkan rules | FR-08 | Uji per peran (M05) | Belum | T-08 |
| SEC-08 | Validasi unggahan foto | FR-01 | Uji unggah tidak sah (M05) | Belum | — |
| UX-01 | Lolos audit dark pattern | Semua UC | Evidence audit | Belum | — |
| UX-02 | GPS dan notifikasi default mati | FR-03, FR-12 | Uji instal baru | Belum | T-12 |
| UX-03 | Teks ≥ 14sp, kontras AA | Semua layar | Accessibility Scanner | Belum | — |
| UX-04 | Tolak izin tetap bisa lapor | FR-01 | Uji tolak izin | Belum | T-19 |
| UX-05 | Urgensi tinggi menonjol | FR-02, FR-04 | Uji dashboard | Belum | T-02 |
| UX-06 | Status berubah hanya lewat aksi tercatat | FR-07, UC12 | Uji riwayat | Belum | T-07 |

---

## Tabel 3 — Sequence Diagram → Class Diagram → Kode

| Skenario | Pesan | Method | File | FR / Req | Status konsistensi |
|---|---|---|---|---|---|
| 1 — Kirim laporan | `kirimLaporan(laporan)` | `LaporanProvider.kirimLaporan()` | `lib/providers/laporan_provider.dart` | FR-01, FR-02 | Sesuai class diagram |
| 1 | `add(laporan)` | `InMemoryLaporanRepository.add()` | `lib/repositories/in_memory_laporan_repository.dart` | FR-01 | Sesuai |
| 1 | validasi form | `BuatLaporanScreen` | `lib/screens/buat_laporan_screen.dart` | FR-01 | Sesuai |
| 2 — Hapus akun | `hapusDataPelapor(pelaporId)` | `LaporanProvider.hapusDataPelapor()` | `lib/providers/laporan_provider.dart` | FR-10, PRV-03 | Sesuai (class diagram v1.1) |
| 2 | `removeByPelapor(pelaporId)` | `InMemoryLaporanRepository.removeByPelapor()` | `lib/repositories/in_memory_laporan_repository.dart` | FR-10, PRV-03 | Sesuai (class diagram v1.1) |
| 2 | `clearAll()` | `SecureStorageService.clearAll()` | `lib/services/secure_storage_service.dart` | FR-10, SEC-01 | Sesuai |

---

## Tabel 4 — Skenario Test

| Test | Skenario | Req |
|---|---|---|
| T-01 | Form valid → Pending + "Laporan terkirim"; kolom kosong → error; foto tanpa EXIF | FR-01, PRV-07 |
| T-02 | Kategori wajib; urgensi tinggi bertanda di dashboard | FR-02, UX-05 |
| T-03 | Status dan waktu tampil; notifikasi hanya bila aktif | FR-03 |
| T-04 | Admin verifikasi, tugaskan, saring | FR-04 |
| T-05 | Petugas ubah status; identitas pelapor tersembunyi | FR-05 |
| T-06 | Riwayat milik sendiri, terbaru di atas, kosong → "Belum ada laporan" | FR-06 |
| T-07 | Riwayat status tercatat (siapa, kapan) | FR-07, UX-06 |
| T-08 | Akses data sesuai peran | FR-08, PRV-09, SEC-07 |
| T-09 | Hapus satu laporan + foto | FR-09 |
| T-10 | Hapus akun: belum selesai dihapus, selesai dianonimkan, PIN terhapus | FR-10 |
| T-11 | Unduh data berisi data milik pengguna | FR-11 |
| T-12 | Pengaturan: sakelar default mati, kebijakan privasi terbuka | FR-12, UX-02 |
| T-13 | Edit laporan Pending berhasil; non-Pending ditolak | FR-13 |
| T-14 | PIN: aktifkan, verifikasi, ganti, nonaktifkan | FR-14, SEC-01/02 |
| T-15 | Rekap tanpa identitas | FR-15 |
| T-16 | Audit field form vs R1 | PRV-01 |
| T-17 | Tidak ada SDK pihak ketiga | PRV-02 |
| T-18 | Izin lokasi hanya saat dipakai | PRV-08 |
| T-19 | Tolak izin → laporan tetap terkirim | UX-04 |

---

## Temuan Ketidakkonsistenan (perlu diputuskan tim)

1. ~~Skenario 2 vs class diagram~~ — selesai, class diagram v1.1 menambah `hapusDataPelapor()` dan `removeByPelapor()`.
2. **GPS:** FR-12 dan PRV-08 menyebut GPS opsional, tetapi charter menyatakan GPS otomatis Won't dan R1 menyatakan GPS tidak dikumpulkan.
3. **Retensi:** SRS PRV-10 usulan 3 tahun, R1 PRV-09 foto 6 bulan dan anonim 2 tahun.
4. **R1:** SRS menyebut D01–D12, R1 hanya D-01..D-11. ID requirement di R1 (PRV-08/09) juga bentrok dengan SRS.
5. **US-03/04/05:** AC pertama menjanjikan notifikasi, padahal notifikasi default mati.
6. **FR-13, FR-14, FR-15** belum punya story dan use case.
