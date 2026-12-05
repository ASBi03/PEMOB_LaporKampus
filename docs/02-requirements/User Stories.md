# User Stories - Lapor Kampus

**Peran:** 
pelapor = civitas akademika UAD (mahasiswa, dosen, karyawan) 
admin = admin SIMERU kampus 
petugas = petugas maintenance

---

## US-01 - Kirim Laporan Kerusakan

**Prioritas:** Must  
**Req ID:** FR-01

> Sebagai **pelapor**,  
> saya ingin **mengirim laporan kerusakan fasilitas dengan foto, lokasi, dan deskripsi**,  
> agar **kerusakan tercatat jelas dan bisa ditindaklanjuti tanpa harus menghubungi admin lewat WhatsApp**.

**Acceptance Criteria:**

```gherkin
Given pelapor membuka halaman Buat Laporan yang menampilkan pengingat "Foto objek kerusakan, bukan orang"
When  pelapor memilih kampus, gedung, lantai, dan ruang, mengisi deskripsi, melampirkan satu foto, lalu mengetuk Kirim
Then  laporan tersimpan dengan status Pending
  And pelapor melihat pesan "Laporan terkirim"
  And laporan muncul di Riwayat Laporan milik pelapor
```

```gherkin
Given pelapor membuka halaman Buat Laporan
When  pelapor mengetuk Kirim saat lokasi, deskripsi, atau foto masih kosong
Then  laporan tidak terkirim
  And pesan error muncul di bawah setiap kolom yang belum diisi
```


---

## US-02 - Tentukan Kategori dan Urgensi

**Prioritas:** Must  
**Req ID:** FR-02

> Sebagai **pelapor**,  
> saya ingin **menentukan kategori dan tingkat urgensi kerusakan**,  
> agar **laporan saya ditangani sesuai tingkat bahayanya**.

**Acceptance Criteria:**

```gherkin
Given pelapor sedang mengisi formulir laporan
When  pelapor memilih kategori (listrik, sanitasi, furniture, AC, bangunan, atau lainnya) dan urgensi (rendah, sedang, atau tinggi)
Then  kategori dan urgensi tersimpan bersama laporan
  And laporan berurgensi tinggi diberi penanda khusus di dashboard admin
```

```gherkin
Given pelapor belum memilih kategori
When  pelapor mengetuk Kirim
Then  laporan tidak terkirim
  And muncul pesan "Pilih kategori kerusakan"
```

&nbsp;

---

## US-03 - Pantau Status Laporan

**Prioritas:** Must  
**Req ID:** FR-03

> Sebagai **pelapor**,  
> saya ingin **melihat status laporan saya dan mendapat pemberitahuan setiap status berubah**,  
> agar **saya tahu perkembangannya tanpa perlu bertanya ke admin**.

**Acceptance Criteria:**

```gherkin
Given pelapor memiliki laporan berstatus Pending
When  admin atau petugas mengubah status menjadi Diverifikasi, Diproses, atau Selesai
Then  status pada laporan pelapor ikut berubah beserta waktu perubahannya
  And pelapor menerima notifikasi perubahan status
```

```gherkin
Given pelapor mematikan notifikasi di Pengaturan
When  status laporan berubah
Then  tidak ada notifikasi yang dikirim
  And status terbaru tetap terlihat saat pelapor membuka laporan
```


---

## US-04 - Verifikasi dan Tugaskan Laporan

**Prioritas:** Must  
**Req ID:** FR-04

> Sebagai **admin SIMERU**,  
> saya ingin **melihat semua laporan masuk, memverifikasinya, dan menugaskannya ke petugas**,  
> agar **setiap laporan punya penanggung jawab dan tidak tercecer seperti di WhatsApp**.

**Acceptance Criteria:**

```gherkin
Given admin membuka dashboard dan ada laporan berstatus Pending
When  admin memeriksa foto dan lokasi laporan, memilih Verifikasi, lalu menunjuk satu petugas
Then  status laporan menjadi Diverifikasi
  And nama petugas tercatat sebagai penanggung jawab
  And pelapor menerima notifikasi perubahan status
```

```gherkin
Given dashboard admin menampilkan banyak laporan
When  admin menyaring berdasarkan kampus, kategori, atau urgensi
Then  hanya laporan yang sesuai saringan yang tampil
  And laporan berurgensi tinggi berada di urutan paling atas
```


---

## US-05 - Perbarui Status Penanganan

**Prioritas:** Must  
**Req ID:** FR-05

> Sebagai **petugas maintenance**,  
> saya ingin **melihat laporan yang ditugaskan kepada saya dan memperbarui status penanganannya**,  
> agar **admin dan pelapor tahu perkembangan perbaikan**.

**Acceptance Criteria:**

```gherkin
Given petugas memiliki laporan yang ditugaskan kepadanya
When  petugas membuka laporan tersebut
Then  petugas melihat kategori, urgensi, lokasi, foto, dan deskripsi kerusakan
  And identitas pelapor tidak ditampilkan
```

```gherkin
Given petugas membuka laporan berstatus Diverifikasi
When  petugas mengubah status menjadi Diproses, dan setelah perbaikan menjadi Selesai
Then  setiap perubahan status tersimpan beserta waktunya
  And pelapor menerima notifikasi pada setiap perubahan
```


---

## US-06 - Lihat Riwayat Laporan

**Prioritas:** Must  
**Req ID:** FR-06

> Sebagai **pelapor**,  
> saya ingin **melihat semua laporan yang pernah saya kirim beserta statusnya**,  
> agar **saya bisa memantau dan merujuk kembali laporan lama**.

**Acceptance Criteria:**

```gherkin
Given pelapor pernah mengirim beberapa laporan
When  pelapor membuka halaman Riwayat Laporan
Then  daftar laporan milik pelapor tampil dengan laporan terbaru di atas
  And setiap laporan menampilkan kategori, lokasi, status, dan tanggal kirim
  And laporan milik pengguna lain tidak tampil
```

```gherkin
Given pelapor belum pernah mengirim laporan
When  pelapor membuka halaman Riwayat Laporan
Then  muncul pesan "Belum ada laporan"
  And tersedia tombol untuk membuat laporan baru
```


---

## US-PRV-03 - Hapus Data Saya (WAJIB)

**Prioritas:** Must  
**Req ID:** PRV-03

> Sebagai **pengguna aplikasi**,  
> saya ingin **menghapus laporan saya atau seluruh data akun saya**,  
> agar **data pribadi saya tidak tersimpan lagi bila saya tidak menginginkannya**.

**Acceptance Criteria:**

```gherkin
Given pelapor membuka detail salah satu laporannya
When  pelapor memilih "Hapus Laporan" dan mengonfirmasi
Then  laporan beserta fotonya terhapus dari Riwayat Laporan
  And muncul pesan "Laporan berhasil dihapus"
```

```gherkin
Given pengguna membuka menu Pengaturan
When  pengguna memilih "Hapus Akun & Semua Data" dan mengonfirmasi
Then  profil dan preferensi pengguna terhapus
  And laporan yang belum selesai ikut terhapus
  And laporan yang sudah selesai tidak lagi memuat identitas pelapor
  And pengguna keluar dari aplikasi dengan pesan "Semua data berhasil dihapus"
```


---

## US-PRV-04 - Unduh Data Saya

**Prioritas:** Should  
**Req ID:** PRV-04

> Sebagai **pengguna aplikasi**,  
> saya ingin **mengunduh salinan data saya**,  
> agar **saya bisa menyimpan data sendiri di luar aplikasi**.

**Acceptance Criteria:**

```gherkin
Given pengguna membuka menu Pengaturan
When  pengguna memilih "Unduh Data Saya"
Then  sistem menghasilkan file CSV/JSON berisi profil, laporan, dan riwayat status milik pengguna
  And file tersedia untuk disimpan atau dibagikan
```
