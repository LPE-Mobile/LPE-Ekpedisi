# LPE Ekspedisi

Aplikasi operasional LPE Ekspedisi dengan sinkronisasi database online dan penyimpanan lokal sementara.

## Menu
- Ringkasan
- Master Data: pelanggan, area, kendaraan, driver
- Surat Jalan
- Invoice (satu atau beberapa SJ)
- Pembayaran pelanggan (catat nominal aktual diterima; pajak hanya estimasi)
- BOP Expedisi
- Penyaluran Dana
- Laporan dan cetak
- Backup / pemulihan JSON

## Penyimpanan
- Menggunakan proyek Supabase `gaspos-online`, tabel `expedisi_bangrizal_state`.
- Data lokal pada browser digunakan sebagai cache sementara, bukan pengganti sinkronisasi online.
- Unduh backup secara berkala dan pastikan sinkronisasi selesai sebelum beralih alamat website.

## Menjalankan
Aktifkan GitHub Pages: Settings → Pages → GitHub Actions, lalu jalankan workflow deploy.
