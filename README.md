# Mutiara Sport (MS)

Situs web untuk **PB Mutiara** dan **Toko Mutiara Sport** di Pangkalan Kerinci. Satu aplikasi dengan dua sisi: beranda publik untuk memperkenalkan klub dan toko, serta dashboard pribadi untuk mencatat keuangan toko dan SPP atlet.

mutiarasport.netlify.app

## Fitur

### Halaman publik
- Profil PB Mutiara: lokasi, pelatih, dan kontak (WhatsApp dan telepon).
- Daftar atlet berprestasi.
- Profil Toko Mutiara Sport: jenis barang yang dijual dan lokasi (SP 6, Pangkalan Kerinci) dengan tautan peta.
- Katalog stok barang dengan filter kategori. Pengunjung hanya melihat nama, kategori, harga, dan status Tersedia atau Habis.
- Latar animasi bertema bulutangkis: dua pemain saling memukul shuttlecock di depan tribun penonton yang bersorak.

### Dashboard pemilik (perlu login)
- **Dashboard:** pemasukan, pengeluaran, laba, SPP terkumpul, margin laba (grafik berbentuk raket), pemasukan per kategori, grafik 6 bulan, dan daftar stok menipis.
- **Transaksi:** kartu transaksi dengan filter, grafik arus harian, dan grafik pengeluaran per kategori. Stok barang ikut berubah otomatis saat ada penjualan atau pembelian.
- **Barang:** kartu barang per kategori (raket, baju, celana, kaus kaki, sepatu, senar, shuttlecock, grip karet, grip handuk) berisi nama, harga, dan jumlah stok.
- **SPP:** data atlet, status lunas atau belum, tanggal bayar, pengingat lewat WhatsApp, dan riwayat 6 bulan per atlet.
- Sidebar yang bisa dikecilkan, tampilan kaca transparan, serta tema gelap dan terang mengikuti perangkat.

## Teknologi

- HTML, CSS, dan JavaScript murni dalam satu file (`index.html`), tanpa proses build.
- [Supabase](https://supabase.com): autentikasi email dan kata sandi serta database PostgreSQL dengan Row Level Security.
- Deploy sebagai situs statis di Netlify atau GitHub Pages.

## Keamanan

- Pendaftaran akun di Supabase dimatikan, sehingga hanya satu akun pemilik yang bisa masuk.
- Semua data pribadi berada di tabel `items` yang dilindungi Row Level Security, jadi hanya pemilik yang sudah login yang bisa membaca atau mengubahnya.
- Publik hanya membaca view `katalog`, yang tidak menampilkan jumlah stok.
- Kunci `anon` Supabase di dalam file memang bersifat publik. Jangan pernah menaruh kunci `service_role` di repositori.

## Struktur berkas

| Berkas | Fungsi |
| --- | --- |
| `index.html` | Seluruh aplikasi (beranda publik, login, dan dashboard) |

## Pengembang

**M. Rajif Dauta Abimanyu**, mahasiswa Teknik Informatika, Politeknik Caltex Riau, sekaligus atlet bulutangkis.

- Email: abimanyu220823@gmail.com
- GitHub: [github.com/rajif24ti](https://github.com/rajif24ti)
