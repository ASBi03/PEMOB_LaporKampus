# Use Case Diagram — Lapor Kampus

**Versi:** 1.0
**Tanggal:** 2026-11-28
**Kelompok:** Tim OPTIMA — Fenzy Septia Marthanti, Agustin Salsabilla, Lily Putri Andini
**Sumber:** `stories.md` (US-01 s.d. US-06, US-PRV-03, US-PRV-04) dan `srs.md` (FR-01 s.d. FR-11)

---

## Diagram

```mermaid
flowchart TB
    PA([👤 Pengguna Aplikasi])
    P([👤 Pelapor])
    AD([👤 Admin SIMERU])
    PT([👤 Petugas Maintenance])

    P -->|generalisasi| PA
    AD -->|generalisasi| PA
    PT -->|generalisasi| PA

    subgraph sys ["Lapor Kampus System"]
        UC1([Kirim Laporan Kerusakan])        %% US-01, FR-01
        UC2([Pantau Status Laporan])           %% US-03, FR-03
        UC3([Lihat Riwayat Laporan])           %% US-06, FR-06
        UC4([Hapus Laporan Sendiri])           %% US-PRV-03, FR-09
        UC5([Verifikasi dan Tugaskan Laporan]) %% US-04, FR-04
        UC6([Perbarui Status Penanganan])      %% US-05, FR-05
        UC7([Hapus Akun dan Semua Data])       %% US-PRV-03, FR-10 (PRV-03 WAJIB)
        UC8([Unduh Data Saya])                 %% US-PRV-04, FR-11
        UC9([Lihat Kebijakan Privasi])         %% PRV-05 WAJIB

        UC10([Validasi Form])                  %% sub: selalu dipanggil
        UC11([Pilih Kategori dan Urgensi])     %% sub: selalu dipanggil (US-02, FR-02)
        UC12([Catat Riwayat Status])           %% sub: selalu dipanggil (FR-07)
        UC13([Kirim Notifikasi Status])        %% sub: kondisional (notifikasi aktif)
        UC14([Saring Laporan Dashboard])       %% sub: opsional (kampus/kategori/urgensi)
    end

    P --> UC1 & UC2 & UC3 & UC4
    AD --> UC5
    PT --> UC6
    PA --> UC7 & UC8 & UC9

    UC1 -->|include| UC10
    UC1 -->|include| UC11
    UC5 -->|include| UC12
    UC6 -->|include| UC12

    UC13 -.->|extend| UC5
    UC13 -.->|extend| UC6
    UC14 -.->|extend| UC5
```

---

## Daftar Use Case

| ID | Use Case | Aktor | User Story | FR / NFR |
|---|---|---|---|---|
| UC1 | Kirim Laporan Kerusakan | Pelapor | US-01 | FR-01 |
| UC2 | Pantau Status Laporan | Pelapor | US-03 | FR-03 |
| UC3 | Lihat Riwayat Laporan | Pelapor | US-06 | FR-06, FR-08 |
| UC4 | Hapus Laporan Sendiri | Pelapor | US-PRV-03 | FR-09 |
| UC5 | Verifikasi dan Tugaskan Laporan | Admin SIMERU | US-04 | FR-04, FR-08 |
| UC6 | Perbarui Status Penanganan | Petugas | US-05 | FR-05, FR-08 |
| UC7 | Hapus Akun dan Semua Data | Semua pengguna | US-PRV-03 | FR-10, PRV-03 |
| UC8 | Unduh Data Saya | Semua pengguna | US-PRV-04 | FR-11, PRV-04 |
| UC9 | Lihat Kebijakan Privasi | Semua pengguna | (turunan PRV-05) | FR-12, PRV-05 |
| UC10 | Validasi Form | (sub-use case) | US-01 | FR-01 |
| UC11 | Pilih Kategori dan Urgensi | (sub-use case) | US-02 | FR-02 |
| UC12 | Catat Riwayat Status | (sub-use case) | US-03, US-04, US-05 | FR-07, UX-06 |
| UC13 | Kirim Notifikasi Status | (sub-use case) | US-03 | FR-03, UX-02 |
| UC14 | Saring Laporan Dashboard | (sub-use case) | US-04 | FR-04 |

---

## Penjelasan Relasi

| Relasi | Jenis | Alasan |
|---|---|---|
| Kirim Laporan → Validasi Form | `<<include>>` | Form **selalu** divalidasi sebelum laporan tersimpan; kolom kosong membuat laporan tidak terkirim |
| Kirim Laporan → Pilih Kategori dan Urgensi | `<<include>>` | Kategori **wajib** dipilih ("Pilih kategori kerusakan"), sehingga laporan tidak bisa selesai tanpanya |
| Verifikasi dan Tugaskan → Catat Riwayat Status | `<<include>>` | Setiap perubahan status **selalu** dicatat (siapa, kapan) |
| Perbarui Status Penanganan → Catat Riwayat Status | `<<include>>` | Sama seperti di atas, berlaku untuk Diproses dan Selesai |
| Kirim Notifikasi Status ↗ Verifikasi dan Tugaskan | `<<extend>>` | Notifikasi **hanya** terkirim bila pelapor mengaktifkan notifikasi (default mati) |
| Kirim Notifikasi Status ↗ Perbarui Status Penanganan | `<<extend>>` | Syarat sama; status tetap berubah walau notifikasi mati |
| Saring Laporan Dashboard ↗ Verifikasi dan Tugaskan | `<<extend>>` | Admin **opsional** menyaring daftar sebelum memilih laporan |
| Pelapor, Admin, Petugas → Pengguna Aplikasi | Generalisasi aktor | Hapus data, unduh data, dan kebijakan privasi bisa dipakai ketiga peran |

---

## Cakupan

- **Use case wajib per topik (Lapor):** Hapus Akun dan Semua Data (PRV-03), Lihat Kebijakan Privasi (PRV-05), Hapus Laporan Sendiri (hak penghapusan), dan Unduh Data Saya (PRV-04, karena butir Should) sudah tercakup.
- **Belum digambar:** FR-13 (edit laporan Pending), FR-14 (PIN lokal), dan FR-15 (rekap untuk Pimpinan) karena belum punya user story Must atau berstatus Should/Could. Aktor Pimpinan kampus juga belum dimasukkan karena belum ada story.
- **Notifikasi:** pada M04 berupa notifikasi lokal/dalam aplikasi, dan push (FCM) baru di M05.
