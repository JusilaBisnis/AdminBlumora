# BLUMORA Bouquet — GitHub Pages

## Isi paket
- `index.html` — halaman pelanggan, katalog, kustomisasi, keranjang, checkout, dan pelacakan pesanan.
- `admin.html` — portal admin untuk pesanan, status produksi/pembayaran, katalog, laporan keuangan, dan impor kode pesanan WhatsApp.
- `.nojekyll` — konfigurasi untuk hosting file statis.

## Cara memasang
1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub.
3. Upload seluruh isi folder ini ke root repository (bukan ke subfolder).
4. Pastikan `index.html`, `admin.html`, dan `.nojekyll` sejajar di root.
5. Buka **Settings → Pages**.
6. Pada **Build and deployment**, pilih **Deploy from a branch**.
7. Pilih branch **main** dan folder **/(root)**, lalu klik **Save**.

## Alamat website
- Pelanggan: `https://USERNAME.github.io/NAMA-REPOSITORY/`
- Admin: `https://USERNAME.github.io/NAMA-REPOSITORY/admin.html`

Ganti `USERNAME` dan `NAMA-REPOSITORY` sesuai akun dan repository GitHub.

## Catatan penting
- Tailwind CSS dan Google Fonts dimuat dari CDN sehingga tampilan lengkap memerlukan koneksi internet.
- `localStorage` dan `BroadcastChannel` hanya menyinkronkan data dalam konteks browser/perangkat yang sama. Data tidak otomatis dibagikan antarperangkat.
- Sinkronisasi online memerlukan konfigurasi Firebase Realtime Database pada kedua halaman.
- **PIN admin yang tertanam di HTML/JavaScript bukan autentikasi aman** karena kode sumber dapat dilihat pengunjung. Jangan gunakan untuk mengelola transaksi/data pelanggan sungguhan sebelum autentikasi dan aturan keamanan Firebase dikonfigurasi dengan benar.

## Struktur repository
```text
blumora-bouquet/
├── index.html
├── admin.html
├── .nojekyll
└── README.md
```
