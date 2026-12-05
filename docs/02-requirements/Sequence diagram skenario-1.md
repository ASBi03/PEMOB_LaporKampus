# Sequence Diagram — Skenario 1: Kirim Laporan Kerusakan Sukses

**Topik:** Lapor Kampus  
**Skenario:** Happy path — pelapor berhasil mengirim satu laporan kerusakan fasilitas  
**Requirement:** FR-01, FR-02, US-01, US-02

```mermaid
sequenceDiagram
    actor U  as Pelapor
    participant SC as BuatLaporanScreen
    participant P  as LaporanProvider
    participant R  as InMemoryLaporanRepository

    Note over U,R: Skenario 1 — Kirim Laporan Kerusakan Sukses

    U  ->> SC : pilih kampus, gedung, lantai, ruang, kategori, urgensi, isi deskripsi, lampirkan foto, ketuk Kirim
    Note right of SC: PRV-07 — pengingat "Foto objek kerusakan, bukan orang" tampil di bagian foto
    SC ->> SC : validasi form (_formKey.currentState!.validate())

    alt form valid (lokasi, kategori, urgensi, deskripsi, dan foto terisi)
        SC ->> P  : kirimLaporan(laporan)
        activate P
        P  ->> P  : pastikan status pending dan catat RiwayatStatus awal
        P  ->> R  : add(laporan)
        R -->> P  : selesai
        P  ->> P  : notifyListeners()
        deactivate P
        P -->> SC : Consumer rebuild
        SC -->> U : SnackBar "Laporan terkirim" dan kembali ke Riwayat Laporan
    else form tidak valid
        SC -->> U : pesan error di bawah setiap kolom yang kosong
    end
```

## Analisis Relasi Diagram → Kode

| Pesan dalam diagram | Method Dart yang akan dibuat | File |
|---|---|---|
| `SC ->> P : kirimLaporan(laporan)` | `LaporanProvider.kirimLaporan()` | `lib/providers/laporan_provider.dart` |
| `P ->> R : add(laporan)` | `InMemoryLaporanRepository.add()` | `lib/repositories/in_memory_laporan_repository.dart` |
| `P ->> P : notifyListeners()` | Dipanggil setelah setiap perubahan data | `lib/providers/laporan_provider.dart` |
| `SC ->> SC : validasi form` | `BuatLaporanScreen` memvalidasi sebelum memanggil provider | `lib/screens/buat_laporan_screen.dart` |
