# Rancangan Sistem Rekap Pesanan CV Surya Tara Food

Nov 12, 2026 · @Michael

## Ringkasan

Sistem web untuk mencatat pesanan beras, mencetak Faktur Penjualan dan Surat Jalan dalam PDF, lalu memantau pengiriman dalam tiga status: Belum Dikirim, Akan Dikirim, dan Sudah Terkirim. Hanya ada satu peran, yaitu admin dengan login.

| Bagian | Pilihan yang diusulkan | Alasan |
| --- | --- | --- |
| Backend | PHP 8.3 + Laravel 11 (REST API) | Framework PHP paling umum, migrasi database dan validasi sudah tersedia |
| Frontend | React 18 + Vite, React Router, TanStack Query | Halaman cepat tanpa reload, mudah untuk form banyak baris |
| Database | MySQL 8 / MariaDB | Umum tersedia di hosting |
| Login | Laravel Sanctum (cookie sesi) | Aman untuk SPA satu domain, tanpa token manual |
| PDF | barryvdh/laravel-dompdf, dibuat di server dari template Blade | Hasil sama di semua komputer, layout bisa meniru contoh |
| Zona waktu | Asia/Jakarta (WIB) | Penentu "hari ini" untuk status pengiriman |

Stack ini adalah asumsi. Jika Anda lebih suka PHP tanpa framework atau CodeIgniter, rancangan ini tetap berlaku, hanya tahap pengerjaannya yang berubah.

## 1. Alur sistem

Pesanan disimpan sekali, nomor dokumen diambil saat itu juga, lalu statusnya bergerak sendiri mengikuti tanggal kirim sampai admin memverifikasi pengiriman.

```mermaid
flowchart TD
  A[Admin login] --> B[Buka Buat Pesanan]
  B --> C[Pilih toko, isi baris barang, qty, harga per kg, tanggal pesanan, opsional discount, ship via, ongkir]
  C --> D{Validasi lolos?}
  D -- tidak --> C
  D -- ya --> E[Simpan dengan no. pesanan PO-xxxx]
  E --> F{Tanggal kirim sudah pasti?}
  F -- belum --> G[Belum Dikirim, tanda Belum dijadwalkan]
  G -- admin Atur jadwal kirim: tanggal kirim + no. mobil --> H
  F -- sudah, diisi saat input --> H{Tanggal kirim dibanding hari ini}
  H -- setelah hari ini --> K[Belum Dikirim, terjadwal]
  K -- tanggal kirim tiba, otomatis --> L
  H -- hari ini atau lewat --> L[Masuk Akan Dikirim: no. invoice dan no. surat jalan terbit otomatis]
  L --> P[Faktur dan Surat Jalan PDF bisa diunduh]
  P --> Q{Sudah diverifikasi?}
  Q -- belum, tanggal lewat --> M[Akan Dikirim, tanda Terlambat]
  M --> Q
  Q -- admin klik Verifikasi Terkirim --> N[Sudah Terkirim, waktu verifikasi disimpan]
```

Status tidak disimpan sebagai kolom yang diubah jadwal (cron). Status dihitung setiap kali data dibaca dari tanggal kirim, tanggal hari ini (WIB), dan kolom waktu verifikasi. Dengan begitu perpindahan "otomatis" tidak pernah terlambat walau server sempat mati.

| Kondisi | Status | Tanda | Nomor dokumen |
| --- | --- | --- | --- |
| terkirim\_at terisi | Sudah Terkirim | waktu verifikasi | sudah terbit |
| tanggal\_kirim kosong | Belum Dikirim | Belum dijadwalkan | belum ada |
| tanggal\_kirim > hari ini | Belum Dikirim | sisa hari | belum ada |
| tanggal\_kirim = hari ini | Akan Dikirim | Hari ini | terbit otomatis |
| tanggal\_kirim < hari ini, belum verifikasi | Akan Dikirim | Terlambat N hari | sudah terbit |

## 2. ERD dan struktur tabel

Ada tujuh tabel. Pesanan menyalin nama barang, berat, nama toko, dan alamat saat disimpan, sehingga PDF lama tidak berubah walau data master diubah kemudian.

```mermaid
erDiagram
  users ||--o{ pesanan : "membuat dan memverifikasi"
  toko ||--o{ pesanan : "memesan"
  pesanan ||--|{ pesanan_detail : "berisi"
  barang ||--o{ pesanan_detail : "dipakai di"
  users {
    bigint id PK
    string nama
    string username UK
    string password
  }
  barang {
    bigint id PK
    string nama UK
    string satuan_ukur "kg atau L"
    decimal isi_per_kemasan
    string satuan_kemasan
    datetime deleted_at
  }
  toko {
    bigint id PK
    string nama
    text alamat
    datetime deleted_at
  }
  pesanan {
    bigint id PK
    bigint toko_id FK
    string no_invoice UK
    string no_surat_jalan UK
    date tanggal_pesanan
    date tanggal_kirim
    string no_kendaraan
    bigint discount
    bigint ongkos_kirim
    bigint total_invoice
    datetime terkirim_at
  }
  pesanan_detail {
    bigint id PK
    bigint pesanan_id FK
    bigint barang_id FK
    int qty
    bigint harga_per_satuan
    bigint harga_per_kemasan
    bigint jumlah
  }
  penomoran {
    bigint id PK
    string jenis UK
    int nomor_terakhir
    string format
  }
  pengaturan {
    string kunci PK
    text nilai
  }
```

Uang disimpan sebagai bilangan bulat rupiah (BIGINT), berat sebagai DECIMAL(10,2). Semua tabel punya created\_at dan updated\_at.

### users

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | BIGINT PK |  |
| nama | VARCHAR(100) |  |
| username | VARCHAR(50) UNIQUE | untuk login |
| password | VARCHAR(255) | hash bcrypt |
| remember\_token | VARCHAR(100) NULL |  |

### barang

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | BIGINT PK |  |
| nama | VARCHAR(150) UNIQUE | contoh: Beras Pusako Rancak IR-42 (Merah) 20kg |
| satuan\_ukur | ENUM('kg','L') | menentukan judul kolom Berat (kg) atau Ukuran (L) |
| isi\_per\_kemasan | DECIMAL(10,2) | contoh 20.00 |
| satuan\_kemasan | VARCHAR(20), default 'zak' |  |
| deleted\_at | TIMESTAMP NULL | hapus lunak |

### toko

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | BIGINT PK |  |
| nama | VARCHAR(150) | contoh: Bakmie Nikmat Rasa |
| alamat | TEXT | contoh: Tanjung Duren, Jakarta Barat |
| deleted\_at | TIMESTAMP NULL | hapus lunak |

Kombinasi nama + alamat dibuat UNIQUE, karena satu nama toko bisa punya beberapa cabang.

### pesanan

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | BIGINT PK |  |
| toko\_id | FK toko.id |  |
| toko\_nama, toko\_alamat | VARCHAR / TEXT | salinan saat disimpan |
| tanggal\_pesanan | DATE |  |
| tanggal\_kirim | DATE INDEX | dasar status |
| no\_invoice\_urut | INT UNIQUE | angka urut, contoh 328 |
| no\_invoice | VARCHAR(40) UNIQUE | contoh INV/STF/26/X/328 |
| no\_sj\_urut | INT UNIQUE | contoh 345 |
| no\_surat\_jalan | VARCHAR(40) UNIQUE | contoh 345/STF/XI/2026 |
| no\_kendaraan | VARCHAR(15) | hanya tampil di surat jalan |
| ship\_via | VARCHAR(100) NULL |  |
| ongkos\_kirim | BIGINT, default 0 |  |
| discount | BIGINT, default 0 | nominal rupiah |
| subtotal | BIGINT | jumlah semua baris |
| total\_invoice | BIGINT | subtotal - discount |
| total\_berat | DECIMAL(12,2) |  |
| terkirim\_at | DATETIME NULL INDEX | waktu verifikasi |
| diverifikasi\_oleh | FK users.id NULL |  |
| dibuat\_oleh | FK users.id |  |
| dibatalkan\_at | DATETIME NULL | jika pembatalan dipakai |

Karena tanggal kirim bisa menyusul, tabel pesanan juga punya no\_pesanan (INT UNIQUE, tampil sebagai PO-0012) dan nomor\_terbit\_at (DATETIME NULL). Kolom tanggal\_kirim, no\_kendaraan, no\_invoice\_urut, no\_invoice, no\_sj\_urut, dan no\_surat\_jalan boleh NULL sampai terisi.

### pesanan\_detail

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | BIGINT PK |  |
| pesanan\_id | FK pesanan.id, cascade |  |
| barang\_id | FK barang.id |  |
| urutan | SMALLINT | urutan baris di PDF |
| nama\_barang, satuan\_ukur, isi\_per\_kemasan, satuan\_kemasan | salinan dari barang |  |
| qty | INT | jumlah zak |
| harga\_per\_satuan | BIGINT | harga per kg atau per L |
| harga\_per\_kemasan | BIGINT | harga\_per\_satuan x isi\_per\_kemasan |
| berat\_total | DECIMAL(12,2) | qty x isi\_per\_kemasan |
| jumlah | BIGINT | qty x harga\_per\_kemasan |

### penomoran

| Kolom | Tipe | Keterangan |
| --- | --- | --- |
| id | BIGINT PK |  |
| jenis | ENUM('invoice','surat\_jalan') UNIQUE | satu baris per jenis |
| nomor\_terakhir | INT | nomor yang terakhir dipakai |
| format | VARCHAR(60) | INV/STF/{yy}/{romawi}/{no} dan {no}/STF/{romawi}/{yyyy} |

### pengaturan

Tabel kunci-nilai untuk kop dan teks dokumen: nama perusahaan, alamat, telepon, rekening bank, dan catatan faktur. Teks bisa diubah tanpa mengubah kode.

## 3. Daftar halaman

Sembilan halaman, semuanya di belakang login kecuali halaman Login. Tampilan setiap halaman ada di mockup terlampir.

| No | Halaman | Alamat (URL) | Fungsi |
| --- | --- | --- | --- |
| 1 | Login | /login | Masuk dengan username dan password. Salah 5 kali berturut-turut, tunggu 1 menit. |
| 2 | Dashboard | / | Angka ringkas: jumlah Belum Dikirim, Akan Dikirim hari ini, Terlambat, dan Terkirim bulan ini. Daftar pengiriman hari ini dengan tombol verifikasi cepat. |
| 3 | Rekap Pesanan | /pesanan | Tiga tab sesuai status dengan jumlah di tiap tab. Pencarian (no. invoice, no. surat jalan, nama toko, no. kendaraan), filter toko, filter rentang tanggal kirim. Tab Akan Dikirim menandai yang terlambat dan punya tombol Verifikasi Terkirim. |
| 4 | Buat Pesanan | /pesanan/baru | Form pesanan: pilih toko, baris barang yang bisa ditambah dan dihapus, perhitungan langsung, pratinjau nomor invoice dan surat jalan berikutnya. Simpan, lalu diarahkan ke Detail. |
| 5 | Detail Pesanan | /pesanan/:id | Semua data pesanan, status dan riwayatnya, tombol Unduh Faktur PDF, Unduh Surat Jalan PDF, Edit, dan Verifikasi Terkirim. |
| 6 | Edit Pesanan | /pesanan/:id/edit | Form yang sama dengan Buat Pesanan. Nomor dokumen tidak berubah. Terkunci setelah Sudah Terkirim. |
| 7 | Master Barang | /barang | Tabel barang dengan pencarian. Tambah dan ubah lewat jendela form, hapus dengan konfirmasi. |
| 8 | Master Toko | /toko | Tabel toko dengan pencarian. Tambah, ubah, hapus. Menampilkan jumlah pesanan per toko. |
| 9 | Pengaturan | /pengaturan | Nomor awal invoice dan surat jalan, format nomor, data kop dan rekening, ganti password admin. |

Toko dan barang juga bisa ditambah langsung dari form pesanan lewat tombol "+ Toko baru" di samping pilihan toko, supaya admin tidak perlu meninggalkan form.

Endpoint API utama yang melayani halaman di atas:

| Metode | Endpoint | Kegunaan |
| --- | --- | --- |
| POST | /api/login, /api/logout | masuk dan keluar |
| GET, POST, PUT, DELETE | /api/barang, /api/toko | data master |
| GET | /api/pesanan?status=&q=&toko\_id=&dari=&sampai= | rekap per tab |
| GET | /api/pesanan/ringkasan | angka di tab dan dashboard |
| POST, GET, PUT | /api/pesanan, /api/pesanan/{id} | buat, lihat, ubah |
| POST | /api/pesanan/{id}/verifikasi | tandai Sudah Terkirim |
| GET | /api/pesanan/{id}/faktur.pdf, /api/pesanan/{id}/surat-jalan.pdf | unduh PDF |
| GET, PUT | /api/pengaturan, /api/penomoran | pengaturan |

## 4. Aturan bisnis dan validasi

Semua perhitungan dilakukan dua kali: di React agar admin langsung melihat hasilnya, dan di Laravel saat menyimpan. Angka yang tersimpan selalu hasil hitungan server, bukan kiriman dari browser.

### Perhitungan

| Hasil | Rumus | Contoh: Beras 20kg, 3 zak, Rp17.000/kg |
| --- | --- | --- |
| Berat total | qty x berat per kemasan | 3 x 20 = 60 kg |
| Harga per kemasan | harga per kg x berat per kemasan | 17.000 x 20 = 340.000 |
| Jumlah | qty x harga per kemasan | 3 x 340.000 = 1.020.000 |
| Subtotal | jumlah semua baris | 1.020.000 |
| Total invoice | subtotal - discount | 1.020.000 - 20.000 = 1.000.000 |

Ongkos kirim dicetak terpisah di bawah Ship via dan tidak ikut Total invoice, sesuai rumus Anda. Untuk barang dengan ukuran liter, "harga per kg" dibaca sebagai harga per liter dan judul kolom PDF menjadi Ukuran (L).

### Status pengiriman

1. Status dihitung dari tanggal kirim dan tanggal hari ini menurut WIB, bukan disimpan. Tidak perlu jadwal otomatis di server.
2. Verifikasi Terkirim hanya bisa dilakukan jika tanggal kirim sudah hari ini atau lewat. Pesanan Belum Dikirim tidak punya tombol ini.
3. Saat verifikasi, sistem menyimpan terkirim\_at (tanggal dan jam) dan admin yang memverifikasi. Ada jendela konfirmasi sebelum disimpan.
4. Terlambat = tanggal kirim lebih kecil dari hari ini dan belum diverifikasi. Lama terlambat ditampilkan dalam hari.
5. Urutan tampil: Belum Dikirim menurut tanggal kirim terdekat, Akan Dikirim dengan yang paling terlambat di atas, Sudah Terkirim menurut verifikasi terbaru.

### Penomoran dokumen (usulan awal, menunggu aturan Anda)

1. Saat disimpan, pesanan hanya mendapat no. pesanan internal (PO-0001, PO-0002, dan seterusnya). Tanggal kirim dan no. kendaraan boleh kosong dan diisi admin setelah jadwalnya pasti.
2. No. invoice dan no. surat jalan terbit otomatis saat pesanan masuk Akan Dikirim, yaitu saat tanggal kirim tiba. Jika admin mengisi tanggal kirim hari ini atau tanggal yang sudah lewat, nomor langsung terbit saat disimpan.
3. Di server, penerbitan dijalankan oleh tugas terjadwal Laravel setiap hari pukul 00.01 WIB, dan juga setiap kali tanggal kirim disimpan. Beberapa pesanan di hari yang sama diberi nomor urut menurut tanggal kirim, lalu no. pesanan.
4. Invoice dan surat jalan punya urutan nomor sendiri-sendiri. Admin mengisi nomor awal sekali di halaman Pengaturan, lalu setiap nomor yang terbit bertambah 1.
5. Pengambilan nomor berjalan di dalam transaksi database dengan penguncian baris, sehingga tidak ada dua pesanan dengan nomor sama.
6. Format invoice INV/STF/{2 digit tahun}/{bulan Romawi}/{nomor} dan surat jalan {nomor}/STF/{bulan Romawi}/{4 digit tahun}. Bulan dan tahun keduanya diambil dari tanggal kirim. Tanggal di Faktur dan Surat Jalan juga tanggal kirim.
7. Setelah nomor terbit, nomor tidak berubah dan tidak dipakai ulang, juga jika pesanan dibatalkan. Tanggal kirim boleh diubah tetapi tidak boleh ke tanggal setelah hari ini.
8. PDF Faktur dan Surat Jalan baru bisa diunduh setelah nomor terbit.
9. Nomor terus berjalan tanpa reset bulanan atau tahunan. Bulan Romawi: I sampai XII.

### Ubah dan batal

1. Pesanan bisa diubah selama belum Sudah Terkirim. Nomor dokumen tetap, PDF otomatis mengikuti data terbaru.
2. Pesanan tidak dihapus permanen. Tombol Batalkan menandai dibatalkan\_at, pesanan hilang dari ketiga tab, dan nomornya tidak dipakai lagi.
3. Barang dan toko dihapus secara lunak: hilang dari pilihan, tetapi pesanan lama tetap utuh karena menyimpan salinan nama dan alamat.

### PDF

1. PDF dibuat di server dari data pesanan setiap kali tombol unduh ditekan, sehingga selalu bisa diunduh ulang dan tidak perlu menyimpan file.
2. Nama file: Faktur\_INV-STF-26-X-328.pdf dan SuratJalan\_345-STF-XI-2026.pdf.
3. Rupiah memakai titik ribuan tanpa desimal (1.020.000). Berat memakai koma untuk desimal jika ada (60,5).
4. Faktur tidak menampilkan no. kendaraan. Surat jalan tidak menampilkan harga, qty ditulis dengan satuan ("3 zak").

### Validasi input

| Kolom | Aturan |
| --- | --- |
| Toko | wajib, harus toko aktif dari daftar |
| Baris barang | minimal 1 baris; barang yang sama tidak boleh muncul dua kali dalam satu pesanan |
| Barang | wajib, harus barang aktif |
| Qty | wajib, bilangan bulat 1 sampai 100.000 |
| Harga per kg | wajib, bilangan bulat rupiah lebih dari 0 |
| Tanggal pesanan | wajib, format tanggal, default hari ini |
| Tanggal kirim | opsional saat input; tidak boleh sebelum tanggal pesanan; jika sebelum hari ini, muncul peringatan bahwa pesanan langsung berstatus Terlambat; setelah nomor terbit tidak boleh dikosongkan atau diubah ke setelah hari ini |
| No. kendaraan | wajib jika tanggal kirim diisi, huruf besar, pola plat Indonesia seperti B 9734 VAC (1-2 huruf, 1-4 angka, 0-3 huruf) |
| Discount | opsional, bilangan bulat 0 sampai subtotal |
| Ship via | opsional, maksimal 100 karakter |
| Ongkos kirim | opsional, bilangan bulat 0 atau lebih |
| Nama barang | wajib, unik di antara barang aktif, maksimal 150 karakter |
| Berat atau ukuran per kemasan | wajib, angka lebih dari 0, maksimal 2 desimal, satuan kg atau L |
| Satuan kemasan | wajib, default zak |
| Nama dan alamat toko | keduanya wajib; pasangan nama dan alamat tidak boleh kembar |
| Nomor awal (Pengaturan) | bilangan bulat lebih dari 0, tidak boleh lebih kecil atau sama dengan nomor yang sudah terpakai |

## 5. Urutan tahap pengerjaan

Tujuh tahap, masing-masing menghasilkan sesuatu yang bisa langsung Anda coba. PDF dikerjakan setelah contoh layout Anda diterima.

| Tahap | Isi pekerjaan | Hasil yang bisa dicek |
| --- | --- | --- |
| 1. Fondasi | Proyek Laravel + React, database, migrasi semua tabel, login Sanctum, kerangka menu | Bisa login dan logout, menu tampil |
| 2. Data master | CRUD barang dan toko, hapus lunak, pencarian | Daftar barang dan toko bisa diisi |
| 3. Pengaturan | Nomor awal invoice dan surat jalan, data kop dan rekening, ganti password | Pratinjau nomor berikutnya benar |
| 4. Input pesanan | Form banyak baris, hitungan langsung, validasi, simpan transaksional dengan nomor otomatis | Pesanan tersimpan dengan nomor dan total yang benar |
| 5. Rekap dan verifikasi | Tiga tab dengan jumlah, pencarian, filter toko dan tanggal, tanda terlambat, verifikasi, dashboard | Status berpindah sesuai tanggal |
| 6. PDF | Template Faktur Penjualan dan Surat Jalan mengikuti contoh, tombol unduh di Detail | PDF cocok dengan contoh kertas Anda |
| 7. Detail, edit, uji, pasang | Halaman detail dan edit, batal, uji perhitungan dan penomoran, pemasangan di hosting | Sistem siap dipakai |

Tahap 1 sampai 3 tidak bergantung pada jawaban pertanyaan di bawah, jadi bisa dimulai lebih dulu.

## 6. Pertanyaan untuk Michael

Rancangan di atas memakai jawaban usulan di kolom kanan. Cukup balas nomor yang ingin diubah.

| No | Pertanyaan | Usulan sementara |
| --- | --- | --- |
| 1 | Contoh PDF Faktur dan Surat Jalan belum terlampir. Bisa dikirim ulang? | Mockup memakai layout umum |
| 2 | Apakah nomor invoice dan surat jalan berjalan terpisah? | Terpisah (328 dan 345) |
| 3 | Apakah nomor direset tiap bulan atau tahun? | Tidak direset |
| 4 | Bulan dan tahun di nomor diambil dari tanggal pesanan atau tanggal kirim? | Keduanya dari tanggal kirim, tanggal saat nomor terbit |
| 5 | Apakah admin boleh mengubah nomor untuk satu pesanan tertentu? | Tidak, hanya lewat nomor awal di Pengaturan |
| 6 | Apakah ongkos kirim ikut dijumlahkan ke total yang dibayar toko? | Tidak, dicetak terpisah |
| 7 | Discount dalam rupiah atau persen? Per pesanan atau per baris? | Rupiah, per pesanan |
| 8 | Bolehkah pesanan diubah atau dibatalkan setelah PDF dikirim ke toko? | Boleh selama belum Sudah Terkirim, nomor tetap |
| 9 | Apakah verifikasi Sudah Terkirim boleh dibatalkan jika salah klik? | Boleh, dengan konfirmasi |
| 10 | Apakah harga per kg kadang memakai sen (misal 12.750,50)? | Bilangan bulat rupiah |
| 11 | Apakah satuan kemasan selain zak dipakai (karung, dus, jeriken)? | Bisa diisi bebas, default zak |
| 12 | Format tanggal di PDF: 12/11/2026 atau 12 November 2026? | 12 November 2026 |
| 13 | Apakah satu pesanan selalu satu kendaraan dan satu surat jalan? | Ya |
| 14 | Perlu kolom telepon atau nama kontak di data toko? | Tidak, nama dan alamat saja |
| 15 | Kolom Harga (Rp) di faktur berisi harga per zak atau harga per kg? | Harga per zak (contoh 340.000) |

Mockup tampilan ada di [Mockup Rekap Pesanan STF](https://claude.ai/artifact/FcHpftHukFAfza5TRnjc6B): Rekap Pesanan, Buat Pesanan, Detail Pesanan, Master Barang, PDF Faktur, dan PDF Surat Jalan.

## 7. Keuangan: Piutang, Rekap bon, Dana masuk

Menu Keuangan memantau tagihan setiap bon. Setiap faktur yang sudah terbit menjadi piutang, lalu dana masuk dari toko dicatat dan dialokasikan ke bon-bon tersebut sampai lunas. Ketiga halamannya sudah bisa dicoba di [prototipe](https://claude.ai/artifact/2yBZackf31BJKkoVa7BYMs).

```mermaid
flowchart LR
  A[Diverifikasi Sudah Terkirim] --> B[Bon jadi piutang: sisa = total invoice]
  B --> C[Admin catat dana masuk dari toko]
  C --> D[Alokasi ke bon, otomatis dari bon terlama atau diisi manual]
  D --> E{Sisa bon = 0?}
  E -- ya --> F[Lunas]
  E -- tidak --> G[Sebagian]
  G --> C
  B -- lewat jatuh tempo --> H[Tanda Lewat N hari]
```

### Halaman

| Halaman | Alamat | Fungsi |
| --- | --- | --- |
| Piutang | /keuangan/piutang | Total piutang dan umurnya (belum jatuh tempo, lewat 1-30 hari, lewat lebih dari 30 hari). Tabel per toko berisi jumlah bon belum lunas, sisa, nilai yang lewat jatuh tempo, dan tombol Lihat bon serta Catat dana masuk. |
| Rekap bon | /keuangan/bon | Semua faktur yang sudah terbit dengan tagihan, dibayar, sisa, jatuh tempo, dan status (Belum bayar, Sebagian, Lunas, Lewat N hari). Bisa difilter per toko, status bayar, dan rentang tanggal, dengan ringkasan total di atas tabel. |
| Dana masuk | /keuangan/dana-masuk | Daftar pembayaran (DM-0001 dan seterusnya) dengan tanggal, toko, metode, jumlah, dan bon yang dibayar. Ada ringkasan per metode, filter toko dan tanggal, tombol catat, dan tombol hapus. |

Halaman Detail Pesanan juga mendapat kartu Pembayaran yang berisi tagihan, dibayar, sisa, jatuh tempo, dan riwayat dana masuk untuk bon tersebut.

### Tabel baru

| Tabel | Kolom utama | Keterangan |
| --- | --- | --- |
| toko (tambahan) | tempo\_hari INT default 14, kategori ENUM('horeka','b2b','tradisional','modern') wajib | Jatuh tempo bon = tanggal terverifikasi terkirim + tempo\_hari |
| dana\_masuk | id, no\_urut UNIQUE, toko\_id FK, tanggal DATE, metode ENUM('transfer\_bca','tunai','giro'), jumlah BIGINT, keterangan, dibuat\_oleh FK users | Satu baris per uang yang diterima |
| dana\_masuk\_alokasi | id, dana\_masuk\_id FK cascade, pesanan\_id FK, jumlah BIGINT | Bagian uang yang dipakai untuk satu bon |

Kolom "dibayar" dan "sisa" tidak disimpan di tabel pesanan. Keduanya dihitung dari jumlah alokasi, sehingga hasilnya selalu benar setelah dana masuk dihapus.

### Aturan dan validasi

1. Bon otomatis masuk piutang saat pesanan diverifikasi Sudah Terkirim, termasuk lewat verifikasi massal. Tagihan sama dengan Total invoice, dan ongkos kirim tidak ikut.
2. Satu dana masuk hanya dari satu toko dan boleh membayar beberapa bon milik toko itu.
3. Alokasi otomatis mengisi bon dengan jatuh tempo paling lama lebih dulu. Admin boleh mengubah angkanya per bon.
4. Jumlah diterima harus lebih dari 0 dan tidak boleh melebihi total sisa piutang toko. Total alokasi harus sama dengan jumlah diterima, dan alokasi per bon tidak boleh melebihi sisa bon itu.
5. Tanggal diterima wajib dan tidak boleh setelah hari ini.
6. Status bon: Belum bayar (belum ada alokasi), Sebagian, atau Lunas (sisa 0). Bon yang belum lunas setelah jatuh tempo diberi tanda Lewat N hari.
7. Dana masuk yang salah dihapus dengan konfirmasi. Sisa bon yang dibayarnya kembali seperti semula.
8. Pesanan yang dibatalkan tidak dihitung sebagai piutang.

### Pertanyaan untuk bagian keuangan

| No | Pertanyaan | Usulan sementara |
| --- | --- | --- |
| 16 | Berapa tempo bayar toko, dan apakah berbeda per toko? | 14 hari, bisa diatur per toko |
| 17 | Apakah ongkos kirim ikut ditagih sebagai piutang? | Tidak, piutang = Total invoice |
| 18 | Metode pembayaran apa saja yang dipakai? | Transfer BCA, Tunai, Giro / Cek |
| 19 | Jika toko membayar lebih dari tagihannya, apakah sisanya disimpan sebagai saldo titipan? | Ditolak dulu, jumlah tidak boleh melebihi piutang |
| 20 | Perlukah potongan atau retur yang mengurangi piutang tanpa uang masuk? | Belum, bisa ditambah nanti |
| 21 | Perlukah ekspor Rekap bon dan Dana masuk ke Excel? | Ya, satu tombol unduh per halaman |
| 22 | "Offline" di sini berarti penjualan di luar marketplace, atau aplikasi yang bisa jalan tanpa internet? | Penjualan di luar marketplace, aplikasi tetap web |

## 8. Kategori customer dan aksi massal

Setiap toko punya satu dari empat kategori customer, dan Rekap Pesanan punya kotak centang untuk memindahkan banyak pesanan sekaligus.

### Kategori customer

1. Kategorinya adalah Horeka, B2B, Tradisional, dan Modern. Kategori wajib dipilih saat menambah atau mengubah toko.
2. Kategori tampil di Data Master Toko, di bawah nama toko di Rekap Pesanan, dan di halaman Piutang.
3. Filter kategori tersedia di Rekap Pesanan, Rekap bon, Piutang, dan Data Master Toko. Halaman Piutang juga menampilkan total sisa piutang per kategori.

### Aksi massal di Rekap Pesanan

| Tab | Aksi massal | Aturan |
| --- | --- | --- |
| Belum Dikirim | Atur jadwal kirim | Satu tanggal kirim dan satu no. kendaraan untuk semua pesanan terpilih. Tanggal tidak boleh sebelum tanggal pesanan paling akhir di antara yang dipilih. Jika tanggalnya hari ini, nomor langsung terbit. |
| Akan Dikirim | Verifikasi terkirim | Semua pesanan terpilih pindah ke Sudah Terkirim dengan waktu verifikasi yang sama, lalu otomatis masuk piutang. |
| Sudah Terkirim | Batalkan verifikasi | Pesanan kembali ke Akan Dikirim dan keluar dari piutang. Pesanan yang sudah punya dana masuk dilewati. |

Kotak centang di judul tabel memilih semua baris yang sedang tampil sesuai filter. Pilihan direset saat pindah tab atau setelah aksi selesai. Batalkan verifikasi satu per satu juga ditolak jika bon sudah punya dana masuk.

Di API ditambahkan POST /api/pesanan/massal dengan isi aksi (jadwal, verifikasi, batal\_verifikasi) dan daftar id pesanan. Semua perubahan diproses dalam satu transaksi.

## 9. Data master Kendaraan

No. mobil sekarang dipilih dari dropdown yang isinya berasal dari data master Kendaraan, sehingga admin tidak perlu mengetik ulang plat.

| Bagian | Rancangan |
| --- | --- |
| Tabel kendaraan | id, plat VARCHAR(15) UNIQUE di antara yang aktif, keterangan VARCHAR(100) NULL (jenis atau nama sopir), deleted\_at |
| Halaman | Data Master > Kendaraan (/kendaraan): daftar plat, keterangan, jumlah pesanan yang memakainya, tambah, ubah, hapus lunak |
| Dropdown | Dipakai di Buat/Edit Pesanan, Atur jadwal kirim, dan Atur jadwal kirim massal. Isinya plat dan keterangan. |
| Kendaraan baru | Pilihan terakhir "+ Kendaraan baru…" membuka kolom plat. Plat itu otomatis tersimpan ke data master saat pesanan atau jadwal disimpan. |
| Validasi | Plat wajib berpola B 9734 VAC dan tidak boleh kembar. |
| Pesanan | Kolom no\_kendaraan tetap menyimpan teks plat, sehingga surat jalan lama tidak berubah walau data kendaraan diubah atau dihapus. |

## 10. PDF Rekap bon

Halaman Rekap bon punya tombol **Download PDF**. Isinya persis daftar yang sedang tampil, jadi semua filter ikut terbawa: kategori, toko, status bayar, pencarian, dan periode.

- **Filter Bulan** (baru): memilih bulan mengisi otomatis Tgl bon dari dan sampai dengan tanggal 1 dan tanggal terakhir bulan itu.
- **Judul**: "Rekap Bon {Bulan Tahun}" bila periodenya tepat satu bulan penuh. Bila rentang bebas, judulnya "Rekap Bon 3 Okt 2026 – 20 Okt 2026". Tanpa filter tanggal, judulnya "Rekap Bon Semua Periode".
- **Subjudul**: cakupan filter (Semua pemesan, nama toko, kategori, status) dan tanggal cetak. Kop CV Surya Tara Food di kanan atas.
- **Isi**: bon dikelompokkan per toko. Tiap kelompok diawali nama toko dan total tagihan toko itu. Tabelnya: No. invoice, Tanggal, Barang, Jumlah (qty + kemasan), Berat (kg atau L, "–" bila kosong), Harga per kg/L, Subtotal. Satu baris per barang, nomor dan tanggal hanya di baris pertama bon.
- **Baris total bon**: "Total bon {no. invoice} · Lunas / Belum lunas / Sebagian, sisa Rp…" dengan nilai tagihan bon (total invoice setelah diskon, tanpa ongkir). Diskon tampil sebagai baris sendiri bila ada.
- **Urutan**: toko mengikuti bon terbarunya, bon di dalam toko terbaru di atas.
- **Ringkasan akhir** di halaman terakhir: jumlah bon dan toko, total tagihan, sudah dibayar, dan sisa piutang.
- **Kertas**: A4 (bawaan) atau continuous form 9,5 × 11 in. Bila panjang, otomatis lanjut ke halaman berikutnya dengan nama toko "(lanjutan)" dan nomor halaman. Satu bon pendek tidak dipotong ke dua halaman.
- **Tanggal** untuk periode dan kolom Tanggal adalah tanggal kirim (sama dengan tanggal invoice).
- **Nama file**: RekapBon\_Oktober-2026.pdf.

Pertanyaan terbuka:

23. Total per toko dan per bon menampilkan tagihan penuh, status bayar ditulis di sampingnya. Apakah lebih butuh angka sisa yang belum dibayar?
24. Periode berdasarkan tanggal kirim. Atau sebaiknya tanggal verifikasi terkirim, yaitu tanggal bon masuk piutang?

## 11. Grafik penjualan di Dashboard

Dashboard punya dua grafik baru di bawah kartu angka, dengan pilihan **Bulan** (bawaan bulan berjalan).

- **Penjualan per toko**: grafik batang mendatar, satu batang per toko, diurutkan dari penjualan terbesar. Di kanan tiap batang tertulis nilai rupiah dan jumlah bon.
- **Kontribusi ke pendapatan bulanan**: grafik lingkaran (donat) berisi persentase tiap toko terhadap total penjualan bulan itu. Total bulan tampil di tengah. Legenda di sampingnya memuat nama toko, persen, dan rupiah, ditambah total dan perbandingan dengan bulan sebelumnya.
- Lima toko teratas punya warna sendiri, dan warnanya sama di kedua grafik. Toko lain digabung menjadi "Lainnya (n toko)" berwarna abu-abu.
- **Definisi penjualan**: pesanan yang sudah punya nomor invoice dan tidak batal, dikelompokkan menurut bulan tanggal kirim. Nilainya total invoice setelah diskon, tanpa ongkir. Belum dikurangi pembayaran.
- API: `GET /api/dashboard/penjualan?bulan=2026-11` mengembalikan per toko `{toko_id, nama, kategori, total, jumlah_bon}` dan total bulan sebelumnya.

Pertanyaan terbuka:

25. Penjualan dihitung sejak invoice terbit (Akan Dikirim). Atau baru dihitung setelah Sudah Terkirim diverifikasi?

## 12. Keputusan 12 Nov 2026 (malam)

Jawaban Pak Michael yang menutup beberapa pertanyaan terbuka:

- **Tanggal invoice = tanggal kirim.** Sudah begitu di desain. Bulan dan tahun pada nomor invoice serta surat jalan ikut tanggal kirim.
- **Tempo pembayaran diisi manual oleh admin.** Kolom tempo di Data Master Toko tidak lagi berisi 14 hari bawaan, tapi kosong dan boleh dikosongkan. Selama kosong, bon dari toko itu tampil "Tempo belum diisi": masuk piutang tapi belum punya jatuh tempo dan tidak dihitung lewat tempo. Kolom `toko.tempo_hari` jadi nullable.
- **Penjualan dihitung setelah barang terkirim.** Grafik Dashboard hanya memakai bon yang sudah diverifikasi Sudah Terkirim, dikelompokkan menurut bulan tanggal invoice (tanggal kirim).
- **Kunci edit dan riwayat perubahan** (disetujui):
  - Pesanan yang sudah Sudah Terkirim terkunci, tidak bisa diedit. Untuk mengubahnya, verifikasi harus dibatalkan dulu, dan itu hanya bisa bila bon belum punya pembayaran.
  - Mengedit pesanan yang nomornya sudah terbit menampilkan peringatan bahwa perubahan dicatat dan PDF yang sudah dicetak perlu dicetak ulang.
  - Setiap kejadian dicatat di Riwayat perubahan pada halaman detail: pesanan dibuat, jadwal diatur, nomor terbit, diedit (field apa, dari apa ke apa, termasuk total invoice), verifikasi, batal verifikasi, dan pembatalan. Setiap catatan menyimpan waktu dan nama user.
  - Tabel baru `pesanan_log` (id, pesanan\_id, user\_id, aksi, detail JSON, created\_at).

Yang masih terbuka: apakah nomor invoice mulai dari 1 lagi tiap bulan, tiap tahun, atau terus berlanjut. Di prototipe, nomor saat ini terus berlanjut.

## 13. Menu Laporan (Excel)

Menu baru **Laporan** di grup Keuangan. Isinya dua tab, masing-masing dengan pratinjau di layar dan tombol **Download Excel** (.xlsx). Filter yang tersedia: kategori dan toko.

**Laporan penjualan** (filter tambahan: Bulan)

- Dasar perhitungan: bon yang sudah diverifikasi Sudah Terkirim, menurut bulan tanggal invoice, tanpa ongkir.
- Sheet *Ringkasan*: per toko, berisi kategori, jumlah bon, berat (kg), volume (L), penjualan, dan kontribusi (%), ditutup baris total.
- Sheet *Detail*: satu baris per barang per bon. Kolomnya no. invoice, tanggal invoice, no. surat jalan, toko, kategori, barang, qty, kemasan, berat/volume, harga per kg/L, subtotal, diskon bon, total bon, dan status bayar.
- Nama file: Laporan\_Penjualan\_November\_2026.xlsx.

**Laporan piutang** (posisi per hari ini)

- Sheet *Per toko*: tempo, jumlah bon belum lunas, sisa piutang, lalu umur piutang (belum jatuh tempo, lewat 1–30, 31–60, dan lebih dari 60 hari) serta kolom "tempo belum diisi".
- Sheet *Detail bon*: no. invoice, tanggal invoice, tanggal terkirim, toko, kategori, tempo, jatuh tempo, hari lewat, tagihan, dibayar, sisa, dan status.
- Nama file: Laporan\_Piutang\_2026-11-12.xlsx.

**Format file**

- Setiap sheet diawali kop CV Surya Tara Food, judul, periode atau posisi, filter, dan tanggal cetak.
- Angka disimpan sebagai angka berformat ribuan dan tanggal sebagai tanggal (dd/mm/yyyy), jadi bisa langsung dijumlah dan diurutkan di Excel.
- Header diberi autofilter.
- Implementasi di Laravel: paket `maatwebsite/excel` (PhpSpreadsheet), dengan endpoint `GET /api/laporan/penjualan.xlsx?bulan=&kategori=&toko_id=` dan `GET /api/laporan/piutang.xlsx?kategori=&toko_id=`.
