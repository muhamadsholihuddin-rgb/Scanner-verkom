# ScanPdf — Scan Bukti Verifikasi Pendidikan

Aplikasi PWA untuk memindai dokumen dari kamera atau galeri HP menjadi PDF
di bawah 1 MB, berapa pun jumlah halamannya. Semua pemrosesan berjalan di
browser pengguna; tidak ada berkas yang diunggah ke server.

## Fitur

- Foto dokumen langsung dari kamera atau pilih banyak gambar dari galeri.
- Urutan halaman bisa diubah (↑ ↓), diputar (⟳), dan dihapus (🗑).
- Filter dokumen: Warna, Abu-abu, Hitam-Putih Tajam.
- PDF disusun dengan anggaran ukuran per halaman sehingga totalnya di bawah
  1 MB; hasil akhir menampilkan ukuran sebenarnya.
- Unduh PDF, bagikan via HP (bila didukung), dan tombol membuka folder
  Drive Verkom (DATA VERDIK SEKOLAH SE KEDIRI RAYA 2026).
- PWA: bisa di-install ke HP dari browser (tombol "Install ScanPDF ke HP"
  muncul bila browser mendukung), dan tetap bisa dibuka offline setelah
  kunjungan pertama.

## Deploy

Upload semua berkas ini ke repo, lalu hubungkan repo ke Vercel (framework:
Other / static). Tidak perlu build step.

Berkas: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`,
`icon-512.png`.
