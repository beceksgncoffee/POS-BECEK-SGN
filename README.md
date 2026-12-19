# POS BECEK SGN

Aplikasi kasir (Point of Sale) untuk **ritel kaos oblong custom desain**. Berbentuk PWA: bisa diinstal di Android, berjalan **100% offline**, dan datanya tersimpan **di perangkat** (IndexedDB). Tidak butuh server maupun database online, jadi cukup di-hosting gratis lewat **GitHub Pages**.

---

## Fitur

### Kasir
- Katalog produk dengan pencarian.
- Keranjang: jumlah, ukuran (S, M, L, XL, XXL, 3XL), dan warna per item.
- **Pesanan custom** (tombol `+ Custom`): nama pesanan, harga, catatan desain, dan modal kaos/sablon/lainnya.
- Diskon, metode bayar (Tunai, QRIS, Transfer, Debit), hitung kembalian.
- Pesanan custom boleh dibayar sebagian (**DP**); produk ready stock harus lunas.
- Stok produk ready otomatis berkurang per cabang.
- Cetak struk (58 mm) dengan logo toko.

### Pesanan
- Daftar pesanan custom dan piutang yang belum selesai.
- Alur status produksi: **Desain → Cetak → Jadi → Selesai**.
- Pelunasan sisa pembayaran (cicil atau lunas).
- Tombol WhatsApp ke pelanggan dan cetak ulang struk.

### Produk dan Modal
- Tambah, edit, hapus produk, dan atur stok per cabang.
- **Modal per pcs** terbagi tiga:
  - **Modal Kaos** (harga kaos polos)
  - **Modal Sablon** (DTF, plastisol, sablon manual, dan sejenisnya)
  - **Modal Lainnya** (packing, plastik, label, dan sejenisnya)
- Total modal dan laba per pcs dihitung otomatis.

### Dashboard Penjualan
- Filter periode: Hari ini, 7 hari, 30 hari, Semua.
- Filter cabang: cabang aktif atau semua cabang.
- Omzet, laba bersih dan margin, kas masuk, piutang.
- Grafik batang omzet dan laba 7 hari.
- Rincian modal (kaos, sablon, lainnya).
- Perbandingan antar cabang, produk terlaris beserta laba, stok menipis (5 atau kurang), dan riwayat transaksi.

### Setelan
- Nama toko dan alamat (tampil di struk).
- Tambah cabang.
- Ekspor/Impor data (backup dan pemindahan antar perangkat).
- Reset data.

---

## Struktur File

| File | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (tampilan, logika, database) |
| `manifest.json` | Identitas PWA (nama, ikon, warna) agar bisa diinstal |
| `sw.js` | Service worker: menyimpan file di cache untuk mode offline |
| `icon-192.png`, `icon-512.png` | Ikon aplikasi |
| `icon-maskable-512.png` | Ikon adaptif Android (dengan margin aman) |
| `apple-touch-icon.png` | Ikon untuk iPhone/iPad |
| `favicon.png` | Ikon tab browser |
| `logo.png` | Logo di header dan struk |
| `wordmark.png` | Tulisan logo kuning (cadangan, belum dipakai) |

Semua file harus berada di **folder yang sama** (root repository).

---

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub, misalnya `pos-becek-sgn`.
2. Unggah semua file di atas ke root repository (**Add file → Upload files**), lalu **Commit**.
3. Buka **Settings → Pages**.
4. Pada *Build and deployment*, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu 1–2 menit. Alamat aplikasi muncul di halaman yang sama:
   `https://USERNAME.github.io/pos-becek-sgn/`

> GitHub Pages memakai HTTPS. Itu wajib agar fitur instal dan offline bisa jalan.

### Memperbarui aplikasi
Timpa file di repository dengan versi baru, lalu **Commit**. Di perangkat, buka aplikasi sekali saat online, tutup, lalu buka lagi agar versi baru aktif. Jika perubahan tidak muncul, naikkan nomor versi cache di `sw.js` (misalnya `becek-sgn-v4` menjadi `becek-sgn-v5`).

---

## Instal di Android

1. Buka alamat GitHub Pages di **Chrome**.
2. Ketuk menu **⋮ → Instal aplikasi** (atau *Tambahkan ke layar utama*).
3. Ikon **BECEK SGN** muncul di layar utama dan dibuka seperti aplikasi biasa (layar penuh).

Pertama kali, buka dengan internet agar semua file tersimpan. Setelah itu aplikasi bisa dipakai tanpa sinyal.

Di iPhone: Safari → Bagikan → **Tambah ke Layar Utama**.

---

## Panduan Penggunaan

### Persiapan awal
1. **Setelan**: isi nama toko dan alamat, tambahkan cabang bila perlu.
2. **Produk**: tekan `+ Baru`, isi nama, harga jual, dan ketiga modal, lalu **Simpan**.
3. Tambah stok dengan tombol `± Stok` (angka positif untuk menambah, negatif untuk mengurangi).

### Transaksi produk ready stock
1. Menu **Kasir**, ketuk produk untuk masuk keranjang.
2. Atur ukuran, warna, dan jumlah.
3. Tekan **Bayar**, isi nama pelanggan (opsional), diskon, metode, dan nominal dibayar.
4. **Selesaikan**: struk tercetak dan stok berkurang.

### Pesanan custom (kaos desain)
1. Di **Kasir**, tekan `+ Custom`. Isi nama pesanan, harga, catatan desain, dan modal per pcs.
2. Atur ukuran, warna, dan jumlah di keranjang, lalu **Bayar**. Isi nominal DP, atau lunas jika langsung dibayar penuh.
3. Pesanan masuk menu **Pesanan** dengan status *Desain*.
4. Tekan tombol status (`→ Cetak`, `→ Jadi`, `→ Selesai`) mengikuti progres produksi.
5. Saat pelanggan mengambil pesanan, tekan **Bayar** untuk melunasi sisa tagihan.

### Mengganti cabang
Pilih cabang di dropdown pada header. Stok, transaksi baru, dan pesanan aktif mengikuti cabang yang dipilih.

---

## Multi Device dan Multi Cabang

Data tiap perangkat disimpan **lokal**. Karena tidak ada server, perpindahan data dilakukan manual:

1. Di perangkat A: **Setelan → Ekspor**. File `becek-sgn-TANGGAL.json` terunduh.
2. Kirim file ke perangkat B (WhatsApp, Drive, kabel, dan sebagainya).
3. Di perangkat B: **Setelan → Impor (Gabung)**, lalu pilih file tersebut.

**Aturan penggabungan**
- Cabang, produk, dan transaksi yang belum ada ditambahkan.
- Produk yang sama: stok per cabang digabung.
- Transaksi yang sama: dipakai versi dengan nominal bayar lebih besar.
- Data yang sudah ada tidak dihapus.

**Saran pemakaian multi cabang:** satu HP per cabang, dan pilih cabang yang sesuai di tiap HP. Pemilik mengimpor ekspor dari semua cabang ke satu HP, lalu melihat **Dashboard → Semua cabang**.

> Sinkronisasi otomatis real-time tidak tersedia pada versi ini. Itu membutuhkan backend (misalnya Firebase atau Supabase).

---

## Backup dan Keamanan Data

- Data hanya ada di browser/aplikasi perangkat. Menghapus data situs atau mencopot aplikasi dapat **menghilangkan data**.
- Lakukan **Ekspor** secara rutin (disarankan harian atau mingguan) dan simpan file di Drive/WhatsApp.
- Aplikasi tidak memiliki login atau PIN. Jaga perangkat kasir dengan kunci layar.
- Tombol **Reset Data** menghapus seluruh data di perangkat tersebut dan tidak bisa dibatalkan.

---

## Cara Perhitungan

- **Omzet** = total penjualan setelah diskon (termasuk yang belum lunas).
- **Modal** = (modal kaos + sablon + lainnya) × jumlah, per item.
- **Laba bersih** = omzet − modal.
- **Margin** = laba ÷ omzet.
- **Kas masuk** = total yang sudah dibayar pelanggan (termasuk DP).
- **Piutang** = omzet − kas masuk.

Modal disimpan di setiap transaksi saat terjadi, sehingga mengubah modal produk **tidak mengubah** laporan lama. Transaksi lama tanpa data modal dihitung dengan modal nol.

---

## Struktur Data

Seluruh data disimpan sebagai satu objek di IndexedDB (database `becek-sgn`, store `k`, key `state`):

```json
{
  "toko": "BECEK.SGN",
  "alamat": "Kupang, NTT",
  "aktif": "c1",
  "cabang": [{ "id": "c1", "nama": "Pusat" }],
  "produk": [{
    "id": "p1", "nama": "Kaos Oblong Polos Cotton 30s",
    "harga": 65000, "mk": 30000, "ms": 10000, "ml": 2000,
    "stok": { "c1": 50 }
  }],
  "trx": [{
    "id": "...", "no": "TRX0001", "tgl": "ISO-8601", "cid": "c1",
    "items": [{ "nama": "...", "harga": 0, "qty": 1, "ukuran": "L",
                "warna": "", "mk": 0, "ms": 0, "ml": 0,
                "custom": 1, "desain": "" }],
    "diskon": 0, "total": 0, "dibayar": 0, "metode": "Tunai",
    "pelanggan": "", "hp": "", "status": "Desain"
  }]
}
```

---

## Kustomisasi

| Ingin mengubah | Lokasi di `index.html` |
|---|---|
| Daftar ukuran | array `['S','M','L','XL','XXL','3XL']` pada fungsi `kasir()` |
| Alur status produksi | konstanta `ST` |
| Metode pembayaran | elemen `<select id="mt">` pada fungsi `bayar()` |
| Batas stok menipis | `stok(p)<=5` pada fungsi `laporan()` |
| Warna tema | `#111827` (gelap) dan `#f59e0b` (oranye) pada CSS |
| Lebar struk | `width:58mm` pada fungsi `struk()` |

Jika mengubah file apa pun, naikkan versi cache di `sw.js` agar perangkat memuat versi baru.

---

## Pemecahan Masalah

| Masalah | Solusi |
|---|---|
| Tombol instal tidak muncul | Pastikan dibuka lewat HTTPS (GitHub Pages) di Chrome, semua file terunggah, dan buka halaman dua kali |
| Perubahan tidak tampil setelah update | Tutup aplikasi sepenuhnya lalu buka lagi; naikkan versi cache di `sw.js` |
| Ikon lama masih tampil | Hapus aplikasi dari layar utama lalu instal ulang |
| Struk tidak muncul | Izinkan popup untuk situs ini di pengaturan browser |
| Tidak bisa dibuka saat offline | Buka sekali dengan internet agar semua file tersimpan di cache |
| Data hilang | Pulihkan lewat **Setelan → Impor** dari file ekspor terakhir |

---

## Batasan Versi Ini

- Belum ada sinkronisasi otomatis antar perangkat (hanya ekspor/impor).
- Stok dihitung per produk, belum per ukuran/warna.
- Belum ada kode batang, login kasir, hak akses, atau fitur retur dan pembatalan transaksi.
- Cetak struk memakai dialog cetak browser. Untuk printer Bluetooth, gunakan aplikasi pencetak bawaan perangkat.

---

## Teknologi

HTML, CSS, dan JavaScript murni tanpa framework maupun library eksternal. Memakai IndexedDB, Service Worker, dan Web App Manifest.

**POS BECEK SGN** — Kupang, NTT
