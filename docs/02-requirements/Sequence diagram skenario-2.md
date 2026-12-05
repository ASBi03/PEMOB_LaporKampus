# Sequence Diagram — Skenario 2: Hapus Akun dan Semua Data

**Topik:** Lapor Kampus  
**Skenario:** Privasi — pelapor menjalankan hak penghapusan data (PRV-03)  
**Requirement:** FR-10, PRV-03, PRV-09, SEC-01, US-PRV-03

```mermaid
sequenceDiagram
    actor U   as Pelapor
    participant SS  as PengaturanScreen
    participant D   as ConfirmDialog
    participant P   as LaporanProvider
    participant R   as InMemoryLaporanRepository
    participant SEC as SecureStorageService

    Note over U,SEC: Skenario 2 — Hapus Akun dan Semua Data (PRV-03)

    U  ->> SS  : ketuk "Hapus Akun dan Semua Data"
    SS ->> D   : showDialog(context)
    D -->> U   : "Data akun dan laporan yang belum selesai akan dihapus permanen. Lanjutkan?"

    alt pelapor konfirmasi (ketuk Hapus)
        U  ->> D   : ketuk Hapus
        D -->> SS  : true
        SS ->> P   : hapusDataPelapor(pelaporId)
        activate P
        P  ->> R   : removeByPelapor(pelaporId)
        Note right of R: PRV-03 dan PRV-09 — hapus laporan belum selesai, anonimkan laporan selesai
        R -->> P   : selesai
        P  ->> SEC : clearAll()
        Note right of SEC: SEC-01 — hapus hash dan salt PIN
        SEC -->> P : selesai
        P  ->> P   : notifyListeners()
        deactivate P
        P -->> SS  : rebuild (daftar kosong)
        SS -->> U  : kembali ke halaman awal dan SnackBar "Semua data berhasil dihapus"
    else pelapor batal (ketuk Batal)
        U  ->> D   : ketuk Batal
        D -->> SS  : false
        SS -->> U  : tidak ada perubahan
    end

    Note over P,R: M05 — R diganti implementasi cloud, alur tidak berubah
```

## Catatan Keamanan / Privasi

- **PRV-03:** `hapusDataPelapor()` menghapus data dari dua sumber sekaligus — repository laporan dan secure storage (PIN). Pengguna cukup tahu bahwa "semua data" terhapus, tanpa perlu paham detail teknisnya.
- **PRV-09:** laporan yang sudah selesai tidak dihapus, tetapi identitas pelapor dilepas sehingga hanya kategori, urgensi, lokasi, status, dan waktu yang tersisa untuk rekap anggaran.
- **Konfirmasi netral:** teks dialog menjelaskan akibatnya tanpa membujuk pengguna membatalkan (dark pattern confirmshaming). Teks dialog di UI nanti juga menyebut bahwa laporan selesai tidak lagi memuat identitas pelapor (diringkas di diagram).
- **M05:** saat data pindah ke cloud, akun di layanan autentikasi ikut dihapus lewat langkah yang sama.

## Analisis Relasi Diagram → Kode

| Pesan dalam diagram | Method Dart yang akan dibuat | File |
|---|---|---|
| `SS ->> P : hapusDataPelapor(pelaporId)` | `LaporanProvider.hapusDataPelapor()` | `lib/providers/laporan_provider.dart` |
| `P ->> R : removeByPelapor(pelaporId)` | `InMemoryLaporanRepository.removeByPelapor()` | `lib/repositories/in_memory_laporan_repository.dart` |
| `P ->> SEC : clearAll()` | `SecureStorageService.clearAll()` | `lib/services/secure_storage_service.dart` |
| `P ->> P : notifyListeners()` | Dipanggil setelah penghapusan selesai | `lib/providers/laporan_provider.dart` |
