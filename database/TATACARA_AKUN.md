# Tata Cara Menyiapkan Database dan Akun Admin/Penjual

Aplikasi tidak punya halaman daftar akun. Akun admin (penjual) dan aset pertama dibuat lewat SQL di pgAdmin. Pembeli tidak perlu dibuat manual: datanya terisi otomatis saat pembelian pertama.

Istilah: **akun admin = satu baris di tabel `penjual`**. Setiap penjual juga harus punya satu baris di tabel `person` (induknya), jadi urutan pengisian tidak boleh dibalik.

## 1. Buat database dan struktur tabel

1. Buka pgAdmin 4. Klik kanan **Databases** > **Create** > **Database**, nama: `Projectuas`.
2. Klik kanan database `Projectuas` > **Query Tool**.
3. Klik ikon folder (Open File), pilih file schema `.sql` dari folder `database`, lalu klik **Run** (F5).
4. Klik kanan **Tables** > **Refresh**. Harus ada 7 tabel: `person`, `pembayaran`, `customer`, `penjual`, `aset_digital`, `penjualan_crypto`, `detail_penjualan`.

File `.sql` tidak bisa dibuka lewat menu **Restore**. Selalu pakai Query Tool.

## 2. Tambah akun admin (penjual) pertama

Buka Query Tool baru di database `Projectuas`. Jalankan **satu blok per langkah**, berurutan. Ubah teks di dalam tanda kutip sesuai kebutuhan.

**a. Rekening tujuan transfer**

```sql
INSERT INTO public.pembayaran (bank, nomor_rekening, atas_nama)
VALUES ('BCA', '1234567890', 'Nama Pemilik Rekening');
```

**b. Identitas penjual (tabel person)**

`peran` harus persis `Penjual` (huruf P besar). `kode` tidak boleh sama dengan kode lain.

```sql
INSERT INTO public.person (kode, nama, peran)
VALUES ('PJ-001', 'Nama Penjual', 'Penjual');
```

**c. Akun login (tabel penjual)**

Username minimal 4 karakter tanpa spasi. Password minimal 6 karakter. Username tidak boleh sama dengan penjual lain.

```sql
INSERT INTO public.penjual (penjual_id, perusahaan, username, password, rekening_id)
VALUES ((SELECT id FROM public.person WHERE kode = 'PJ-001'),
        'Nama Toko', 'admin', 'admin123',
        (SELECT MAX(id) FROM public.pembayaran));
```

**d. Aset di katalog**

`jumlah_aset` adalah stok. `harga_per_unit` dalam rupiah.

```sql
INSERT INTO public.aset_digital (nama_aset, jumlah_aset, harga_per_unit, penjual_id)
VALUES ('BTC', 2,  1500000000, (SELECT id FROM public.person WHERE kode = 'PJ-001')),
       ('ETH', 10, 50000000,   (SELECT id FROM public.person WHERE kode = 'PJ-001'));
```

**e. Cek hasilnya**

```sql
SELECT p.kode, p.nama, pj.username, pj.perusahaan, pb.bank
FROM public.penjual pj
JOIN public.person p       ON p.id = pj.penjual_id
LEFT JOIN public.pembayaran pb ON pb.id = pj.rekening_id;

SELECT * FROM public.aset_digital;
```

## 3. Login di aplikasi

Jalankan aplikasi, buka halaman login, lalu masuk dengan username dan password dari langkah 2c (contoh: `admin` / `admin123`). Setelah login, admin mengelola produk, penjualan, dan profil toko dari menu di sebelah kiri.

## 4. Menambah penjual atau admin lain

Ulangi langkah 2a sampai 2c dengan nilai baru. Yang wajib berbeda: `kode` (misalnya `PJ-002`), `username`, dan `nomor_rekening` kalau rekeningnya berbeda. Ganti `PJ-001` pada query 2c dan 2d dengan kode baru.

Catatan: aplikasi ini dirancang untuk **satu toko = satu penjual**. Kalau ada lebih dari satu penjual di database, pastikan yang dipakai saat demo adalah akun yang asetnya sudah diisi.

## 5. Kalau muncul error

| Pesan error | Penyebab | Perbaikan |
|---|---|---|
| `duplicate key ... person_kode_key` | `kode` sudah dipakai | Ganti kode, misalnya `PJ-002` |
| `duplicate key ... penjual_username_key` | Username sudah dipakai | Ganti username |
| `null value in column "penjual_id"` | Langkah 2b belum dijalankan atau kodenya salah | Jalankan 2b dulu, pastikan `kode` sama persis |
| `violates foreign key constraint` | Urutan terbalik | Ikuti urutan a, b, c, d |
| `relation "public.person" does not exist` | Struktur tabel belum dibuat | Ulangi langkah 1 |
| Login gagal di aplikasi | Username atau password salah, atau database yang dibuka bukan `Projectuas` | Jalankan query cek 2e, lalu periksa koneksi database di kode |

## 6. Mengulang dari awal

Untuk mengosongkan semua data tapi mempertahankan struktur:

```sql
TRUNCATE public.detail_penjualan, public.penjualan_crypto, public.aset_digital,
         public.penjual, public.customer, public.pembayaran, public.person
RESTART IDENTITY CASCADE;
```

Setelah itu ulangi langkah 2.
