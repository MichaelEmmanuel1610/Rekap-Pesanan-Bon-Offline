# Rekap Pesanan & Bon Offline — CV Surya Tara Food

Sistem web untuk mencatat pesanan beras, menerbitkan Faktur Penjualan dan Surat Jalan (PDF), memantau status pengiriman (Belum Dikirim → Akan Dikirim → Sudah Terkirim), serta mengelola keuangan penjualan offline: piutang, rekap bon, dana masuk, dan laporan Excel.

Repo ini berisi tahap **rancangan + prototipe**. Kode produksi (Laravel + React) belum dibuat.

## Isi

| Path | Keterangan |
| --- | --- |
| [`prototipe/index.html`](prototipe/index.html) | Prototipe interaktif satu file (HTML + JS biasa). Buka langsung di browser. Login contoh: `admin` / `admin123`. Data tersimpan di `localStorage` browser. |
| [`docs/rancangan-sistem.md`](docs/rancangan-sistem.md) | Dokumen rancangan: alur, ERD, daftar halaman, API, aturan bisnis & validasi, tahap pengerjaan, dan pertanyaan terbuka. |

## Fitur prototipe

- Dashboard: ringkasan status, grafik penjualan per toko dan kontribusi bulanan
- Rekap Pesanan: tab per status, filter, aksi massal (atur jadwal, verifikasi terkirim)
- Buat/Edit Pesanan dengan hitungan otomatis; nomor invoice & surat jalan terbit saat tanggal kirim tiba
- Faktur Penjualan & Surat Jalan (cetak/PDF), riwayat perubahan per pesanan
- Keuangan: Piutang (umur piutang), Rekap bon (+ PDF), Dana masuk (alokasi ke bon terlama)
- Laporan penjualan & piutang (Excel, via SheetJS)
- Data master: Barang, Toko (kategori Horeka/B2B/Tradisional/Modern, tempo), Kendaraan

## Rencana stack produksi

PHP 8.3 + Laravel 11 (REST API, Sanctum), React 18 + Vite, MySQL 8, dompdf untuk PDF, maatwebsite/excel untuk Excel. Zona waktu Asia/Jakarta (WIB).

## Catatan

Nomor telepon dan rekening bank pada kop di prototipe diganti placeholder. Di sistem asli, data kop diisi lewat halaman Pengaturan.
