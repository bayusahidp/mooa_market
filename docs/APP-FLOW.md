# MOOA MARKET - Dokumentasi Flow Aplikasi

Dokumen ini menjelaskan alur (flow) end-to-end untuk seluruh platform MOOA MARKET:
1. Web User & Mobile App (Pelanggan)
2. Web Admin Panel (Admin/Owner)

---

## Daftar Isi

1. [Flow Autentikasi](#1-flow-autentikasi)
2. [Flow Belanja & Checkout](#2-flow-belanja--checkout)
3. [Flow Perhitungan Ongkir](#3-flow-perhitungan-ongkir)
4. [Flow Pembayaran](#4-flow-pembayaran)
5. [Flow Status Pesanan](#5-flow-status-pesanan)
6. [Flow Admin - Kelola Pesanan](#6-flow-admin---kelola-pesanan)
7. [Flow Admin - Kelola Produk](#7-flow-admin---kelola-produk)
8. [Flow Notifikasi](#8-flow-notifikasi)
9. [State Machine Pesanan](#9-state-machine-pesanan)
10. [Peta Navigasi Halaman](#10-peta-navigasi-halaman)

---

## 1. Flow Autentikasi

### 1.1 Registrasi (User Baru)

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│  User   │     │   Frontend   │     │   Backend   │     │  Redis/SMS   │
└────┬────┘     └──────┬───────┘     └──────┬──────┘     └──────┬───────┘
     │ Isi form        │                    │                   │
     │ (nama,phone,pw) │                    │                   │
     ├────────────────>│                    │                   │
     │                 │ POST /auth/register│                   │
     │                 ├───────────────────>│                   │
     │                 │                    │ Validasi data     │
     │                 │                    │ Cek phone unik    │
     │                 │                    │ Generate OTP      │
     │                 │                    ├──────────────────>│
     │                 │                    │  Simpan OTP (5m)  │
     │                 │                    │  Kirim SMS OTP    │
     │                 │  201 + user_id     │                   │
     │                 │<───────────────────┤                   │
     │  Halaman OTP    │                    │                   │
     │<────────────────┤                    │                   │
     │ Input kode OTP  │                    │                   │
     ├────────────────>│ POST /verify-otp   │                   │
     │                 ├───────────────────>│ Cek OTP di Redis  │
     │                 │                    ├──────────────────>│
     │                 │                    │<──────────────────┤
     │                 │                    │ Aktivasi akun     │
     │                 │  JWT tokens        │                   │
     │                 │<───────────────────┤                   │
     │  Login sukses   │                    │                   │
     │<────────────────┤                    │                   │
```

### 1.2 Login

```
[User buka app]
    │
    ▼
[Input phone + password]
    │
    ▼
POST /auth/login
    │
    ├── Password salah ──→ [Error: kredensial salah]
    │
    ├── Akun belum aktif ──→ [Redirect ke verifikasi OTP]
    │
    ▼
[Backend generate JWT]
    │
    ├── access_token (15 menit)
    └── refresh_token (7 hari, simpan di Redis)
    │
    ▼
[Frontend simpan token]
    │
    ▼
[Redirect ke Home]
```

### 1.3 Auto-Refresh Token

```
[Request API dengan access_token]
    │
    ├── Token valid ──→ [Response OK]
    │
    ▼
[Token expired (401)]
    │
    ▼
[Frontend interceptor tangkap 401]
    │
    ▼
POST /auth/refresh-token (pakai refresh_token)
    │
    ├── Refresh valid ──→ [Dapat access_token baru] ──→ [Retry request]
    │
    └── Refresh expired ──→ [Logout, redirect ke Login]
```

---

## 2. Flow Belanja & Checkout

### 2.1 Alur Utama Belanja

```
┌──────────────────────────────────────────────────────────┐
│                     HOME / KATALOG                         │
│  [Banner promo] [Kategori] [Produk populer] [Search bar]   │
└────────────────────────┬───────────────────────────────────┘
                         │ Klik produk / kategori
                         ▼
┌──────────────────────────────────────────────────────────┐
│                    DETAIL PRODUK                           │
│  [Gambar] [Nama] [Deskripsi]                               │
│  [Pilih tipe: Ecer / Grosir]                               │
│  [Harga bertingkat berdasarkan qty]                        │
│  [Input jumlah] [+ Keranjang]                              │
└────────────────────────┬───────────────────────────────────┘
                         │ Tambah ke keranjang
                         ▼
              [Cek stok tersedia?]
                         │
          ┌──────────────┴──────────────┐
          │ Ya                          │ Tidak
          ▼                             ▼
[Item masuk keranjang]        [Notif: stok habis/kurang]
          │
          ▼
┌──────────────────────────────────────────────────────────┐
│                      KERANJANG                             │
│  [List item] [Ubah qty] [Hapus] [Subtotal per item]       │
│  [Harga otomatis update: ecer→grosir jika qty cukup]      │
│  [Total belanja] [Lanjut ke Checkout]                     │
└────────────────────────┬───────────────────────────────────┘
                         │
                         ▼
                  [Lanjut checkout]
```

### 2.2 Logika Harga Ecer vs Grosir

```
[User pilih produk & qty]
    │
    ▼
[Cek tabel product_prices]
    │
    ├── qty < min_qty_grosir ──→ [Pakai harga ECER]
    │
    └── qty >= min_qty_grosir ──→ [Pakai harga GROSIR]
    │
    ▼
[Tampilkan harga & subtotal]

Contoh:
  Produk: Minyak Goreng 1L
  - Ecer:   1-11 pcs → Rp 18.000/pcs
  - Grosir: >= 12 pcs → Rp 16.500/pcs

  User beli 15 pcs → otomatis harga grosir Rp 16.500
  Total = 15 × 16.500 = Rp 247.500
```

### 2.3 Flow Checkout

```
┌──────────────────────────────────────────────────────────┐
│                       CHECKOUT                             │
└────────────────────────┬───────────────────────────────────┘
                         │
    ┌────────────────────┼────────────────────┐
    ▼                    ▼                     ▼
[1. Pilih Alamat]  [2. Hitung Ongkir]   [3. Pilih Bayar]
    │                    │                     │
    ├── Alamat tersimpan │                     ├── QRIS
    ├── Tambah alamat    │ (lihat section 3)   ├── Virtual Account
    │   baru (pin peta)  │                     ├── E-Wallet
    │                    │                     └── COD
    ▼                    ▼                     ▼
         [Ringkasan Pesanan]
         - Subtotal produk
         - Ongkos kirim
         - Total bayar
                    │
                    ▼
         [Konfirmasi & Buat Pesanan]
                    │
                    ▼
         POST /orders (create order)
                    │
                    ▼
         [Stok di-reserve]
                    │
                    ▼
         [Redirect ke Pembayaran]
```

---

## 3. Flow Perhitungan Ongkir

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌──────────────┐
│  User   │     │   Frontend   │     │   Backend   │     │  PostGIS/DB  │
└────┬────┘     └──────┬───────┘     └──────┬──────┘     └──────┬───────┘
     │ Pilih alamat    │                    │                   │
     ├────────────────>│                    │                   │
     │                 │ POST /delivery/calculate                │
     │                 │ {lat, lng}         │                   │
     │                 ├───────────────────>│                   │
     │                 │                    │ Ambil lokasi toko │
     │                 │                    ├──────────────────>│
     │                 │                    │ Hitung jarak      │
     │                 │                    │ (ST_Distance)     │
     │                 │                    │<──────────────────┤
     │                 │                    │ jarak_lurus × 1.4 │
     │                 │                    │ = jarak_estimasi  │
     │                 │                    │                   │
     │                 │                    │ Cek zona tarif    │
     │                 │                    ├──────────────────>│
     │                 │                    │<──────────────────┤
     │                 │ {distance, fee}    │                   │
     │                 │<───────────────────┤                   │
     │  Tampil ongkir  │                    │                   │
     │<────────────────┤                    │                   │
```

### 3.1 Detail Penentuan Lokasi User

```
[User di halaman alamat]
    │
    ▼
[Minta izin lokasi GPS]
    │
    ├── Diizinkan ──→ [Auto-pin lokasi di peta Leaflet]
    │                        │
    │                        ▼
    │                 [User konfirmasi/geser pin]
    │
    └── Ditolak ──→ [User pin manual di peta]
                          │
                          │ atau
                          ▼
                   [Pilih kecamatan dari dropdown]
                          │
    ┌─────────────────────┘
    ▼
[Simpan koordinat (lat, lng) + alamat teks]
    │
    ▼
[Validasi: dalam jangkauan Kab. Bone?]
    │
    ├── Ya ──→ [Lanjut hitung ongkir]
    │
    └── Tidak ──→ [Error: di luar jangkauan pengiriman]
```

### 3.2 Logika Zona Tarif

```
jarak_estimasi = jarak_garis_lurus × 1.4

┌───────────────┬──────────────┬─────────────┐
│ Zona          │ Jarak        │ Tarif       │
├───────────────┼──────────────┼─────────────┤
│ Zona 1        │ 0 - 3 km     │ Rp 5.000    │
│ Zona 2        │ 3 - 6 km     │ Rp 8.000    │
│ Zona 3        │ 6 - 10 km    │ Rp 12.000   │
│ Zona 4        │ 10 - 15 km   │ Rp 18.000   │
│ Zona 5        │ > 15 km      │ Tolak/Rp25k │
└───────────────┴──────────────┴─────────────┘
```

---

## 4. Flow Pembayaran

### 4.1 Flow Pembayaran Non-Tunai (QRIS/VA/E-Wallet)

```
┌─────────┐   ┌──────────┐   ┌──────────┐   ┌──────────────┐
│  User   │   │ Frontend │   │ Backend  │   │Payment Gateway│
└────┬────┘   └────┬─────┘   └────┬─────┘   └──────┬───────┘
     │ Pilih QRIS  │              │                │
     ├────────────>│ POST /payments/create         │
     │             ├─────────────>│                │
     │             │              │ Buat transaksi │
     │             │              ├───────────────>│
     │             │              │  QR/VA number  │
     │             │              │<───────────────┤
     │             │ QR code/VA   │                │
     │             │<─────────────┤                │
     │ Tampil QR   │              │                │
     │<────────────┤              │                │
     │             │              │                │
     │ Scan & bayar via app banking/e-wallet       │
     ├─────────────────────────────────────────────>
     │             │              │                │
     │             │              │  WEBHOOK:       │
     │             │              │  payment PAID   │
     │             │              │<───────────────┤ (OTOMATIS)
     │             │              │ Verify signature│
     │             │              │ Update order    │
     │             │              │ → status PAID   │
     │             │  Poll status │                │
     │             │  (setiap 5s) │                │
     │             ├─────────────>│                │
     │             │  {status:PAID}│               │
     │             │<─────────────┤                │
     │ "Bayar OK!" │              │                │
     │<────────────┤              │                │
```

### 4.2 Flow COD (Cash on Delivery)

```
[User pilih COD]
    │
    ▼
[Validasi: dalam radius COD? (misal < 10km)]
    │
    ├── Tidak ──→ [COD tidak tersedia, pilih metode lain]
    │
    ▼
[Buat pesanan langsung status: PAID (pending cash)]
    │
    ▼
[Pesanan masuk ke admin]
    │
    ▼
[Kurir antar & terima uang tunai]
    │
    ▼
[Kurir/admin tandai: cash received]
    │
    ▼
[Status → COMPLETED]
```

### 4.3 Handling Pembayaran Gagal/Expired

```
[Transaksi dibuat]
    │
    ▼
[Timer: batas waktu bayar 1 jam]
    │
    ├── Bayar dalam 1 jam ──→ [Status PAID] ──→ [Proses]
    │
    └── Lewat 1 jam ──→ [Webhook: EXPIRED]
                              │
                              ▼
                      [Status order: CANCELLED]
                              │
                              ▼
                      [Stok dikembalikan (release reserve)]
                              │
                              ▼
                      [Notif ke user: pesanan dibatalkan]
```

---

## 5. Flow Status Pesanan (Sisi User)

```
┌──────────────────────────────────────────────────────────┐
│                    HALAMAN PESANAN SAYA                    │
│  [Tab: Semua | Belum Bayar | Diproses | Dikirim | Selesai]│
└────────────────────────┬───────────────────────────────────┘
                         │ Klik salah satu pesanan
                         ▼
┌──────────────────────────────────────────────────────────┐
│                    DETAIL PESANAN                          │
│  [Nomor pesanan] [Status + timeline]                       │
│  [List item + qty + harga]                                 │
│  [Alamat pengiriman]                                       │
│  [Rincian: subtotal + ongkir + total]                      │
│  [Metode pembayaran]                                       │
│                                                            │
│  Aksi berdasarkan status:                                  │
│  - PENDING_PAYMENT → [Bayar Sekarang] [Batalkan]           │
│  - PAID/PROCESSING → [Lihat status]                        │
│  - SHIPPED         → [Lacak pengiriman]                    │
│  - DELIVERED       → [Konfirmasi Terima] [Beri Rating]     │
└──────────────────────────────────────────────────────────┘

Timeline visual:
  ● Pesanan Dibuat      (21 Agu, 10:00)
  ● Pembayaran Diterima (21 Agu, 10:05)
  ● Sedang Diproses     (21 Agu, 10:30)
  ● Dalam Pengiriman    (21 Agu, 11:00)
  ○ Selesai             (menunggu)
```

---

## 6. Flow Admin - Kelola Pesanan

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐
│  Admin  │     │ Admin Panel  │     │   Backend   │
└────┬────┘     └──────┬───────┘     └──────┬──────┘
     │ Buka Dashboard  │                    │
     ├────────────────>│ GET /admin/orders  │
     │                 │ ?status=PAID       │
     │                 ├───────────────────>│
     │                 │  List pesanan baru │
     │                 │<───────────────────┤
     │  Lihat pesanan  │                    │
     │<────────────────┤                    │
     │ Klik pesanan    │                    │
     ├────────────────>│ GET /admin/orders/{id}
     │                 ├───────────────────>│
     │  Detail lengkap │<───────────────────┤
     │<────────────────┤                    │
     │                 │                    │
     │ Update status:  │                    │
     │ "Proses"        │ PUT /admin/orders/{id}/status
     ├────────────────>├───────────────────>│
     │                 │                    │ Update → PROCESSING
     │                 │                    │ Trigger notif user
     │                 │  OK                │
     │<────────────────┤                    │
     │                 │                    │
     │ Assign kurir &  │ PUT .../status     │
     │ "Kirim"         │ {SHIPPED, courier} │
     ├────────────────>├───────────────────>│
     │                 │                    │ Update → SHIPPED
     │                 │                    │ Notif user + kurir
```

### 6.1 Alur Kerja Admin Harian

```
[Login Admin Panel]
    │
    ▼
[Dashboard: ringkasan hari ini]
    │  - Pesanan baru: 12
    │  - Perlu diproses: 5
    │  - Dalam pengiriman: 3
    │  - Pendapatan hari ini: Rp 2.5jt
    │
    ▼
[Kelola Pesanan Masuk]
    │
    ├── Verifikasi pembayaran (otomatis via webhook)
    ├── Siapkan barang → status PROCESSING
    ├── Assign kurir → status SHIPPED
    └── Konfirmasi selesai → status COMPLETED
```

---

## 7. Flow Admin - Kelola Produk

```
┌──────────────────────────────────────────────────────────┐
│                   MANAJEMEN PRODUK                         │
│  [+ Tambah Produk] [Search] [Filter kategori]              │
│  [Tabel: Gambar | Nama | Kategori | Stok | Harga | Aksi]  │
└────────────────────────┬───────────────────────────────────┘
                         │ Klik "Tambah Produk"
                         ▼
┌──────────────────────────────────────────────────────────┐
│                   FORM PRODUK                              │
│  [Nama produk]                                             │
│  [Kategori (dropdown)]                                     │
│  [Deskripsi]                                               │
│  [Upload gambar] → MinIO/S3                                │
│  [Stok awal]                                               │
│                                                            │
│  Harga Bertingkat:                                         │
│  ┌────────────┬─────────┬──────────┬────────┐             │
│  │ Tipe       │ Min Qty │ Harga    │ Unit   │             │
│  ├────────────┼─────────┼──────────┼────────┤             │
│  │ Ecer       │ 1       │ 18000    │ pcs    │             │
│  │ Grosir     │ 12      │ 16500    │ pcs    │             │
│  └────────────┴─────────┴──────────┴────────┘             │
│  [+ Tambah tingkat harga]                                  │
│                                                            │
│  [Simpan]                                                  │
└────────────────────────┬───────────────────────────────────┘
                         │
                         ▼
              POST /admin/products
                         │
                         ▼
              [Invalidate cache produk di Redis]
                         │
                         ▼
              [Produk tampil di katalog user]
```

---

## 8. Flow Notifikasi

```
┌─────────────────────────────────────────────────────────┐
│                  TRIGGER NOTIFIKASI                       │
└─────────────────────────────────────────────────────────┘

Event                        →  Notif ke      →  Channel
─────────────────────────────────────────────────────────
Pembayaran diterima          →  User          →  Push + In-app
Pesanan diproses             →  User          →  Push + In-app
Pesanan dikirim              →  User          →  Push + In-app
Pesanan selesai              →  User          →  Push + In-app
Pesanan baru masuk           →  Admin         →  In-app + Sound
Stok produk menipis          →  Admin         →  In-app
Pembayaran expired           →  User          →  Push + In-app
Promo baru                   →  Semua user    →  Push

┌─────────┐   ┌──────────┐   ┌─────────┐   ┌──────────┐
│ Event   │   │ Backend  │   │  Redis  │   │  Celery  │
│ terjadi │   │          │   │  Queue  │   │  Worker  │
└────┬────┘   └────┬─────┘   └────┬────┘   └────┬─────┘
     │             │              │             │
     │ trigger     │              │             │
     ├────────────>│ push job     │             │
     │             ├─────────────>│             │
     │             │              │ ambil job   │
     │             │              │<────────────┤
     │             │              │             │ proses:
     │             │              │             │ - simpan DB
     │             │              │             │ - kirim push
     │             │              │             │ - kirim in-app
```

---

## 9. State Machine Pesanan

```
                    ┌──────────────────┐
                    │ PENDING_PAYMENT  │ (pesanan dibuat, belum bayar)
                    └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              │ bayar sukses │ expired/batal│
              ▼              │               ▼
        ┌──────────┐         │         ┌──────────┐
        │   PAID   │         │         │CANCELLED │◄─── (dari PENDING/PAID)
        └────┬─────┘         │         └──────────┘
             │               │              ▲
             │ admin proses  │              │ user/admin batal
             ▼               │              │ (stok direlease)
      ┌──────────────┐       │              │
      │  PROCESSING  │───────┼──────────────┘
      └──────┬───────┘       │
             │ admin kirim   │
             ▼               │
        ┌──────────┐         │
        │ SHIPPED  │         │
        └────┬─────┘         │
             │ kurir sampai  │
             ▼               │
      ┌──────────────┐       │
      │  DELIVERED   │       │
      └──────┬───────┘       │
             │ user konfirmasi terima
             ▼
        ┌──────────────┐         ┌──────────┐
        │  COMPLETED   │────────>│ RETURNED │ (opsional, jika retur)
        └──────────────┘         └──────────┘
```

### 9.1 Aturan Transisi Status

| Dari | Ke | Trigger | Efek |
|------|-----|---------|------|
| PENDING_PAYMENT | PAID | Webhook pembayaran sukses | Stok tetap reserved |
| PENDING_PAYMENT | CANCELLED | Timeout / user batal | Stok direlease |
| PAID | PROCESSING | Admin mulai proses | - |
| PAID | CANCELLED | Admin tolak (stok habis) | Stok direlease + refund |
| PROCESSING | SHIPPED | Admin assign kurir | Notif user + kurir |
| SHIPPED | DELIVERED | Kurir tandai sampai | - |
| DELIVERED | COMPLETED | User konfirmasi / auto 2 hari | Stok confirmed berkurang |
| COMPLETED | RETURNED | Pengajuan retur (opsional) | Proses refund |

---

## 10. Peta Navigasi Halaman

### 10.1 Web User & Mobile App

```
Home
├── Kategori
│   └── Daftar Produk (per kategori)
│       └── Detail Produk
│           └── + Keranjang
├── Search
│   └── Hasil Pencarian
│       └── Detail Produk
├── Keranjang
│   └── Checkout
│       ├── Pilih/Tambah Alamat
│       │   └── Peta (Leaflet)
│       ├── Pilih Pembayaran
│       └── Konfirmasi
│           └── Halaman Pembayaran
│               └── Status Pembayaran
├── Pesanan Saya
│   └── Detail Pesanan
│       ├── Lacak Pengiriman
│       ├── Bayar Sekarang (jika pending)
│       └── Beri Rating (jika selesai)
├── Notifikasi
└── Profil
    ├── Edit Profil
    ├── Kelola Alamat
    └── Ubah Password
```

### 10.2 Web Admin Panel

```
Login Admin
└── Dashboard
    ├── Manajemen Produk
    │   ├── Tambah Produk
    │   ├── Edit Produk
    │   └── Kelola Stok
    ├── Manajemen Kategori
    ├── Manajemen Pesanan
    │   └── Detail Pesanan
    │       └── Update Status
    ├── Manajemen Pelanggan
    │   └── Detail Pelanggan
    ├── Pengiriman
    │   ├── Zona & Tarif
    │   └── Kelola Kurir
    ├── Pembayaran
    │   └── Rekonsiliasi
    ├── Laporan
    │   ├── Penjualan Harian/Bulanan
    │   └── Produk Terlaris
    ├── Promosi
    │   ├── Voucher
    │   └── Diskon
    └── Pengaturan
        ├── Lokasi Toko
        ├── Jam Operasional
        └── Banner
```

---

## 11. Flow Data Antar Sistem (High-Level)

```
┌──────────────────────────────────────────────────────────┐
│                    ORDER LIFECYCLE                         │
└──────────────────────────────────────────────────────────┘

User App          Backend           DB              Gateway
   │                 │               │                 │
   │ Buat order      │               │                 │
   ├────────────────>│ INSERT order  │                 │
   │                 ├──────────────>│                 │
   │                 │ Reserve stok  │                 │
   │                 ├──────────────>│                 │
   │                 │ Create payment│                 │
   │                 ├───────────────────────────────>│
   │ QR/VA           │<───────────────────────────────┤
   │<────────────────┤               │                 │
   │                 │               │                 │
   │ ... user bayar ...              │                 │
   │                 │  webhook PAID │                 │
   │                 │<───────────────────────────────┤
   │                 │ UPDATE status │                 │
   │                 ├──────────────>│                 │
   │                 │ Queue notif   │                 │
   │ Push notif      │               │                 │
   │<────────────────┤               │                 │
   │                 │               │                 │
   │           [Admin proses & kirim]│                 │
   │ Push notif      │ UPDATE status │                 │
   │<────────────────┤──────────────>│                 │
   │                 │               │                 │
   │ Konfirmasi      │ UPDATE done   │                 │
   ├────────────────>│──────────────>│                 │
   │                 │ Commit stok   │                 │
   │                 ├──────────────>│                 │
```

---

*Dokumen ini adalah living document dan akan diperbarui seiring perkembangan project.*
