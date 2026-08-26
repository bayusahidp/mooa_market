# MOOA MARKET - Payment Gateway Detail

## ⚠️ Update Penting: Tripay Tutup Pendaftaran Sementara

Per saat ini, **Tripay sedang menutup pendaftaran untuk pengguna baru** karena peningkatan sistem. Jika kamu sudah punya akun Tripay, tetap bisa digunakan. Jika belum, pertimbangkan alternatif di bagian bawah dokumen ini.

---

## 1. Tripay - Informasi Umum

| Item | Detail |
|------|--------|
| Website | https://tripay.co.id |
| Tipe | Payment Gateway Aggregator |
| Badan Hukum | PT Trijaya Digital Grup |
| Lokasi | Ngawi, Jawa Timur |
| Sertifikasi | ISO/IEC 27001:2022 |
| Registrasi | Terdaftar PSE di Komdigi RI |
| Biaya Bulanan | **GRATIS** (tidak ada biaya langganan) |
| Biaya Setup | **GRATIS** |
| Model Bisnis | Hanya bayar per transaksi sukses |
| Python Library | `pip install tripay` (unofficial) |

---

## 2. Channel Pembayaran Tripay & Estimasi Tarif

> **Catatan:** Tarif di bawah ini berdasarkan informasi publik dan bisa berubah. Tarif QRIS diregulasi Bank Indonesia sebesar 0.7% (MDR). Untuk tarif aktual, cek dashboard Tripay atau hubungi CS mereka.

### 2.1 Virtual Account (Transfer Bank)

| Channel | Kode | Tipe Biaya | Estimasi Fee | Min. Transaksi |
|---------|------|-----------|-------------:|---------------:|
| BRI Virtual Account | `BRIVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| BNI Virtual Account | `BNIVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| Mandiri Virtual Account | `MANDIRIVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| BCA Virtual Account | `BCAVA` | Flat | Rp 3.000 - 5.000 | Rp 10.000 |
| Maybank Virtual Account | `MAYBANKVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| Permata Virtual Account | `PERMATAVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| CIMB Niaga VA | `CIMBVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| Muamalat VA | `MUAMALATVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| BSI VA | `BSIVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |
| Danamon VA | `DANAMONVA` | Flat | Rp 1.500 - 3.000 | Rp 10.000 |

### 2.2 QRIS

| Channel | Kode | Tipe Biaya | Fee | Keterangan |
|---------|------|-----------|----:|------------|
| QRIS | `QRIS` / `QRISC` / `QRIS2` | Persentase | **0.7%** | Regulasi Bank Indonesia (MDR) |

**Contoh perhitungan QRIS:**
- Transaksi Rp 50.000 → Fee = Rp 350
- Transaksi Rp 100.000 → Fee = Rp 700
- Transaksi Rp 200.000 → Fee = Rp 1.400

### 2.3 E-Wallet

| Channel | Kode | Tipe Biaya | Estimasi Fee | Keterangan |
|---------|------|-----------|-------------:|------------|
| OVO | `OVO` | Persentase | 1% - 2% | Direct e-wallet |
| DANA | `DANA` | Persentase | 1% - 2% | Direct e-wallet |
| ShopeePay | `SHOPEEPAY` | Persentase | 1% - 2% | Direct e-wallet |
| LinkAja | `LINKAJA` | Persentase | 1% - 2% | Direct e-wallet |

> **Tip:** Untuk e-wallet, lebih murah suruh user bayar via **QRIS** (0.7%) daripada direct e-wallet (1-2%). Semua app e-wallet bisa scan QRIS.

### 2.4 Convenience Store (Retail Outlet)

| Channel | Kode | Tipe Biaya | Estimasi Fee | Keterangan |
|---------|------|-----------|-------------:|------------|
| Alfamart | `ALFAMART` | Flat | Rp 3.000 - 5.000 | Bayar di kasir Alfamart |
| Indomaret | `INDOMARET` | Flat | Rp 3.000 - 5.000 | Bayar di kasir Indomaret |

---

## 3. Fitur Tripay

### 3.1 Tipe Transaksi

| Tipe | Keterangan | Use Case |
|------|------------|----------|
| **Closed Transaction** | 1 invoice = 1 kode bayar unik | Pembayaran order (yang kita pakai) |
| **Open Transaction** | 1 kode bayar permanen, bisa dipakai berulang | Top-up saldo, donasi |

**Untuk MOOA MARKET:** Gunakan **Closed Transaction** — setiap order punya kode pembayaran unik.

### 3.2 Webhook (Callback) - Auto-Check Pembayaran

Tripay akan mengirim HTTP POST ke URL webhook kamu setiap kali status pembayaran berubah.

```json
// Contoh payload webhook dari Tripay
{
  "reference": "T0001000000000000006",
  "merchant_ref": "INV-MOA-20250821-001",
  "payment_method": "QRIS",
  "payment_method_code": "QRIS",
  "total_amount": 150000,
  "fee_merchant": 1050,
  "fee_customer": 0,
  "total_fee": 1050,
  "amount_received": 148950,
  "is_closed_payment": 1,
  "status": "PAID",
  "paid_at": 1629518400,
  "note": null
}
```

### 3.3 Fee Calculator API

Tripay menyediakan endpoint untuk menghitung fee sebelum transaksi:

```python
# Menggunakan library tripay-python
from tripay import TriPay

tripay = TriPay(
    api_key="DEV-xxx",
    merchant_code="xxx",
    merchant_private_key="xxx",
    debug=True  # sandbox mode
)

# Hitung fee untuk semua channel
result = tripay.fee_calculator(50000).json()

# Hitung fee untuk channel spesifik
# GET https://tripay.co.id/api/merchant/fee-calculator?code=QRIS&amount=50000
```

**Response contoh:**

```json
{
  "success": true,
  "message": "Success",
  "data": [
    {
      "code": "QRIS",
      "name": "QRIS",
      "fee": {
        "flat": 0,
        "percent": 0.7,
        "merchant": 350,
        "customer": 0
      },
      "total_fee": {
        "merchant": 350,
        "customer": 0
      }
    },
    {
      "code": "BRIVA",
      "name": "BRI Virtual Account",
      "fee": {
        "flat": 1500,
        "percent": 0,
        "merchant": 1500,
        "customer": 0
      },
      "total_fee": {
        "merchant": 1500,
        "customer": 0
      }
    }
  ]
}
```

### 3.4 Siapa yang Bayar Fee?

Tripay memberikan opsi:
1. **Fee ditanggung merchant** — Pelanggan bayar harga asli, fee dipotong dari penerimaan merchant
2. **Fee ditanggung customer** — Fee ditambahkan ke total yang dibayar customer
3. **Kombinasi** — Sebagian merchant, sebagian customer

**Rekomendasi untuk MOOA MARKET:**
- QRIS: Fee ditanggung merchant (kecil, 0.7%)
- VA: Fee ditanggung customer (flat, jelas terlihat)

---

## 4. Integrasi dengan FastAPI (Backend MOOA MARKET)

### 4.1 Alur Integrasi

```
[User checkout]
    │
    ▼
[Backend buat transaksi via Tripay API]
    │
    ▼
[Tripay kembalikan: kode bayar / QR code / VA number]
    │
    ▼
[Frontend tampilkan ke user]
    │
    ▼
[User bayar via app banking / scan QRIS]
    │
    ▼
[Tripay kirim webhook ke backend]  ← OTOMATIS
    │
    ▼
[Backend update status order → PAID]
    │
    ▼
[Notif ke user & admin]
```

### 4.2 Endpoint yang Dibutuhkan

```python
# app/api/v1/payments.py

@router.post("/create")
async def create_payment(order_id: int, method: str):
    """
    Buat transaksi pembayaran via Tripay.
    method: QRIS, BRIVA, BCAVA, dll.
    """
    pass

@router.post("/webhook/tripay")
async def tripay_webhook(request: Request):
    """
    Endpoint untuk menerima callback dari Tripay.
    Verifikasi signature sebelum proses.
    """
    pass

@router.get("/{order_id}/status")
async def check_payment_status(order_id: int):
    """
    Cek status pembayaran (fallback jika webhook gagal).
    """
    pass
```

### 4.3 Verifikasi Webhook Signature

```python
import hmac
import hashlib
import json

def verify_tripay_signature(
    raw_body: bytes,
    signature_header: str,
    private_key: str
) -> bool:
    """Verifikasi bahwa webhook benar dari Tripay."""
    calculated = hmac.new(
        private_key.encode(),
        raw_body,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(calculated, signature_header)
```

---

## 5. Simulasi Biaya untuk MOOA MARKET

### Skenario: 100 transaksi/hari, rata-rata Rp 75.000

| Metode Bayar | % User | Transaksi/hari | Fee/trx | Total Fee/hari | Fee/bulan |
|--------------|-------:|---------------:|--------:|---------------:|----------:|
| QRIS | 50% | 50 | Rp 525 | Rp 26.250 | Rp 787.500 |
| VA (BRI/BNI) | 30% | 30 | Rp 1.500 | Rp 45.000 | Rp 1.350.000 |
| COD | 20% | 20 | Rp 0 | Rp 0 | Rp 0 |
| **Total** | | **100** | | **Rp 71.250** | **Rp 2.137.500** |

### Jika fee VA dibebankan ke customer:

| Metode | Fee Merchant/bulan |
|--------|-------------------:|
| QRIS (0.7% ditanggung merchant) | Rp 787.500 |
| VA (ditanggung customer) | Rp 0 |
| COD | Rp 0 |
| **Total biaya merchant** | **Rp 787.500** |

---

## 6. Alternatif (Karena Tripay Tutup Pendaftaran)

### 6.1 Midtrans (Rekomendasi Utama Alternatif)

| Item | Detail |
|------|--------|
| Website | https://midtrans.com |
| QRIS | ✅ (0.7% MDR) |
| VA | ✅ BCA, BNI, BRI, Mandiri, Permata (Rp 4.000 flat) |
| E-Wallet | ✅ GoPay, ShopeePay |
| Webhook | ✅ Otomatis (notification URL) |
| Python SDK | ✅ **Official** (`pip install midtransclient`) |
| Biaya Setup | Gratis |
| Biaya Bulanan | Gratis |
| Docs | https://docs.midtrans.com |

**Kelebihan Midtrans vs Tripay:**
- SDK Python official & well-maintained
- Dokumentasi sangat lengkap
- Sandbox gratis untuk testing
- Support GoPay (populer)
- Lebih enterprise-ready

**Kekurangan:**
- VA fee lebih mahal (Rp 4.000 vs Rp 1.500)
- Proses approval bisa lebih lama

### 6.2 Xendit

| Item | Detail |
|------|--------|
| Website | https://xendit.co |
| QRIS | ✅ (0.7% MDR) |
| VA | ✅ (Rp 4.000 flat) |
| E-Wallet | ✅ OVO, DANA, LinkAja, ShopeePay |
| Webhook | ✅ Otomatis |
| Python SDK | ✅ **Official** (`pip install xendit-python`) |
| Biaya Setup | Gratis |
| Biaya Bulanan | Gratis |

### 6.3 Perbandingan Final

| Fitur | Tripay | Midtrans | Xendit |
|-------|:------:|:--------:|:------:|
| QRIS (0.7%) | ✅ | ✅ | ✅ |
| VA termurah | **Rp 1.500** | Rp 4.000 | Rp 4.000 |
| Webhook otomatis | ✅ | ✅ | ✅ |
| Python SDK official | ❌ | ✅ | ✅ |
| Pendaftaran saat ini | ❌ Tutup | ✅ Buka | ✅ Buka |
| Dokumentasi | Cukup | **Sangat Bagus** | Bagus |
| GoPay | ❌ | ✅ | ❌ |
| Approval cepat | ✅ | Sedang | Sedang |

---

## 7. Rekomendasi untuk MOOA MARKET

### Jika sudah punya akun Tripay → Pakai Tripay
- Fee VA paling murah
- Sudah terbukti untuk UMKM

### Jika belum punya akun → Pakai Midtrans
- Pendaftaran buka
- SDK Python official
- Docs terbaik
- Support GoPay (sangat populer)
- QRIS fee sama (0.7%)
- Selisih VA fee (Rp 2.500/trx) bisa dibebankan ke customer

### Strategi Pembayaran MOOA MARKET

```
Prioritas tampilan di checkout:
1. QRIS          → Fee 0.7%, semua app bisa bayar
2. COD           → Fee 0%, radius dekat saja
3. GoPay*        → Fee ~2%, populer (jika pakai Midtrans)
4. Virtual Account → Fee flat, untuk nominal besar
```

> *GoPay hanya tersedia di Midtrans karena satu grup (GoTo).

---

## 8. Setup Cepat dengan Midtrans (Alternatif Aktif)

```python
# Installation
# pip install midtransclient

import midtransclient

# Sandbox credentials (untuk development)
snap = midtransclient.Snap(
    is_production=False,
    server_key='SB-Mid-server-xxx',
    client_key='SB-Mid-client-xxx'
)

# Buat transaksi
param = {
    "transaction_details": {
        "order_id": "MOA-ORDER-001",
        "gross_amount": 150000
    },
    "item_details": [
        {
            "id": "prod-001",
            "price": 25000,
            "quantity": 5,
            "name": "Indomie Goreng"
        },
        {
            "id": "delivery",
            "price": 25000,
            "quantity": 1,
            "name": "Ongkos Kirim"
        }
    ],
    "customer_details": {
        "first_name": "Ahmad",
        "phone": "08123456789"
    },
    "enabled_payments": ["gopay", "qris", "bri_va", "bni_va"]
}

# Dapatkan payment token/URL
transaction = snap.create_transaction(param)
redirect_url = transaction['redirect_url']
token = transaction['token']
```

---

*Dokumen ini terakhir diperbarui: Agustus 2025*
*Tarif bersifat estimasi dan bisa berubah. Selalu cek dashboard provider untuk tarif aktual.*
