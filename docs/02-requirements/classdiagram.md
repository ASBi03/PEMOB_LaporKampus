# Class Diagram — Lapor Kampus

**Versi:** 1.1  
**Tanggal:** 2026-12-05  
**Requirement:** FR-01 s.d. FR-11, PRV-03, PRV-09, SEC-07, UX-06

```mermaid
classDiagram
    class Pengguna {
        +String id
        +String nama
        +String email
        +PeranPengguna peran
    }
    class Laporan {
        +String id
        +String pelaporId
        +String? petugasId
        +KategoriLaporan kategori
        +UrgensiLaporan urgensi
        +String deskripsi
        +String kampus
        +String gedung
        +String? lantai
        +String? ruang
        +String? fotoPath
        +StatusLaporan status
        +DateTime dibuatPada
        +DateTime? diperbaruiPada
        +List~RiwayatStatus~ riwayat
        +copyWith(status, petugasId, diperbaruiPada) Laporan
    }
    class RiwayatStatus {
        +StatusLaporan status
        +String diubahOleh
        +DateTime waktu
    }
    class PeranPengguna {
        <<enumeration>>
        pelapor
        admin
        petugas
        pimpinan
    }
    class StatusLaporan {
        <<enumeration>>
        pending
        diverifikasi
        diproses
        selesai
    }
    class UrgensiLaporan {
        <<enumeration>>
        rendah
        sedang
        tinggi
    }
    class KategoriLaporan {
        <<enumeration>>
        listrik
        sanitasi
        furniture
        ac
        bangunan
        lainnya
    }
    class LaporanRepository {
        <<interface>>
        +getAll() Future~List~Laporan~~
        +getByPelapor(String) Future~List~Laporan~~
        +getByPetugas(String) Future~List~Laporan~~
        +getById(String) Future~Laporan?~
        +add(Laporan) Future~void~
        +update(Laporan) Future~void~
        +updateStatus(String, StatusLaporan, String) Future~void~
        +remove(String) Future~void~
        +removeByPelapor(String) Future~void~
        +clear() Future~void~
    }
    class InMemoryLaporanRepository {
        -Map~String, Laporan~ _items
    }
    class LaporanProvider {
        -LaporanRepository _repo
        -List~Laporan~ _laporan
        +List~Laporan~ laporan
        +kirimLaporan(Laporan) Future~void~
        +verifikasi(String, String) Future~void~
        +ubahStatus(String, StatusLaporan) Future~void~
        +hapusLaporan(String) Future~void~
        +hapusDataPelapor(String) Future~void~
    }
    class ChangeNotifier {
        <<Flutter>>
        +notifyListeners() void
    }
    class SecureStorageService {
        +isPinEnabled() Future~bool~
        +clearAll() Future~void~
    }
    class PinService {
        +setPin(String) Future~void~
        +verifyPin(String) Future~bool~
        +removePin() Future~void~
    }

    Pengguna "1" --> "0..*" Laporan : melapor (pelaporId)
    Pengguna "0..1" <-- "0..*" Laporan : ditugaskan ke (petugasId)
    Laporan "1" *-- "0..*" RiwayatStatus : mencatat
    Pengguna --> PeranPengguna
    Laporan --> StatusLaporan
    Laporan --> UrgensiLaporan
    Laporan --> KategoriLaporan
    RiwayatStatus --> StatusLaporan
    InMemoryLaporanRepository ..|> LaporanRepository
    LaporanProvider --> "1" LaporanRepository
    ChangeNotifier <|-- LaporanProvider
    LaporanProvider ..> SecureStorageService : clearAll (hapusDataPelapor)
    PinService ..> SecureStorageService
```

## Penjelasan Elemen

| Elemen | Peran | Requirement |
|---|---|---|
| `Laporan` | Entitas inti: isi laporan, lokasi manual, status | FR-01, FR-02, FR-03 |
| `RiwayatStatus` | Log perubahan status (siapa, kapan) | FR-03, FR-07 (UX-06) |
| `Pengguna` + `PeranPengguna` | Identitas dan hak akses berbasis peran; `PIMPINAN` hanya untuk rekap | FR-08 (SEC-07) |
| `StatusLaporan` | Alur `pending → diverifikasi → diproses → selesai` | FR-03, FR-04, FR-05 |
| `LaporanRepository` | Kontrak data; UI tidak menyentuh penyimpanan langsung | FR-06, FR-09, FR-10 |
| `InMemoryLaporanRepository` | Implementasi M04; diganti versi Firestore di M05 lewat `USE_REMOTE` | — |
| `LaporanProvider` | State aplikasi (`extends ChangeNotifier`) | semua FR |
| `SecureStorageService`, `PinService` | Sudah ada di M01; `clearAll()` dipanggil `hapusDataPelapor()` | PRV-03, FR-10, FR-14 |
| `removeByPelapor` / `hapusDataPelapor` | Hapus laporan belum selesai, anonimkan yang selesai, lalu hapus PIN; `clear()` tetap ada untuk kebutuhan uji | FR-10, PRV-03, PRV-09 |

## Perubahan terhadap Kode M01

Class yang sudah ada di `lib/` dipertahankan namanya; yang baru perlu ditambahkan di M04:

| Item | Status | Catatan |
|---|---|---|
| `Laporan`, tiga enum, `LaporanRepository`, `InMemoryLaporanRepository` | Sudah ada | Nama dan tipe field sama dengan kode |
| `Laporan.petugasId`, `Laporan.riwayat` | **Baru** | Untuk penugasan (FR-04) dan log status (FR-07) |
| `RiwayatStatus`, `Pengguna`, `PeranPengguna` | **Baru** | `lib/models/` |
| `LaporanRepository.update`, `getByPetugas`, `removeByPelapor`, `clear` | **Baru** | Panduan M02 mewajibkan `getAll/add/update/remove/clear`; `clear()` untuk reset data uji; FR-10 memakai `removeByPelapor` |
| `LaporanRepository.updateStatus` | Diubah | Tambah parameter `diubahOleh` agar riwayat tercatat |
| `LaporanProvider` | **Baru** | `lib/providers/laporan_provider.dart` |

## Konvensi Penamaan

- Class: PascalCase (`Laporan`, `RiwayatStatus`); file Dart: snake_case (`laporan.dart`, `riwayat_status.dart`)
- Nilai enum `StatusLaporan`, `UrgensiLaporan`, `KategoriLaporan` memakai huruf kecil, mengikuti kode M01
