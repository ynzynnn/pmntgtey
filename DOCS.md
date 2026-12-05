# Dokumentasi Teknis GoPay Merchant API Gateway

Dokumentasi ini menjelaskan arsitektur, cara kerja internal, alur API dari pembuatan tagihan hingga pelunasan, spesifikasi endpoint, keamanan, serta operasional server untuk **GoPay Merchant API Gateway** (`gateway.septacloud.net`).

---

## 1. Gambaran Umum Arsitektur

Gateway ini adalah service Node.js (Express) yang berjalan terus-menerus di server (VPS via PM2) sebagai jembatan antara platform billing (seperti Paymenter) dan API internal GoBiz / GoPay Merchant.

Komponen utama di dalam proyek ini:

| File | Fungsi Utama |
| :--- | :--- |
| [server.js](file:///c:/Users/Lenovo/Downloads/Semua%20Project/gopay%20merchant/server.js) | Server HTTP Express, router API, halaman checkout `/pay/:id`, portal admin (`/admin/login`, `/admin/logs`), rate limiter, background mutation detector (tiap 7 detik), dan webhook dispatcher. |
| [sessionManager.js](file:///c:/Users/Lenovo/Downloads/Semua%20Project/gopay%20merchant/sessionManager.js) | Autentikasi OTP GoBiz, penyimpanan token sesi (`.GOPAY_SESI_JANGAN_DIHAPUS.json`), auto-refresh token, retry otomatis saat `401 Unauthorized`, dan fetch mutasi transaksi dari Gojek Merchant Analytics API. |
| [qrisHelper.js](file:///c:/Users/Lenovo/Downloads/Semua%20Project/gopay%20merchant/qrisHelper.js) | Parser TLV (Tag-Length-Value) standar EMVCo MPM, konversi QRIS Statis ke QRIS Dinamis (mengubah Tag `01` ke `12`, menyisipkan nominal di Tag `54`), dan penghitung ulang checksum CRC-16/CCITT-FALSE. |
| [login.js](file:///c:/Users/Lenovo/Downloads/Semua%20Project/gopay%20merchant/login.js) | CLI interaktif untuk login akun GoBiz via terminal (`npm run login`). |
| [paymenter-extension/GoPay.php](file:///c:/Users/Lenovo/Downloads/Semua%20Project/gopay%20merchant/paymenter-extension/GoPay.php) | Driver ekstensi Paymenter yang membuat sesi QRIS ke gateway, memproses webhook callback, dan menyediakan fallback pengecekan status. |

---

## 2. Cara Kerja Sistem (Di Balik Layar)

### A. Autentikasi & Pemeliharaan Sesi GoBiz
1. **Login Awal (OTP):**
   * Gateway meminta kode OTP 4 digit ke `https://api.gobiz.co.id/goid/login/request` (SMS/WA).
   * Setelah OTP diverifikasi ke `/goid/token`, gateway menerima `access_token` dan `refresh_token`, lalu mengambil profil merchant dan string **QRIS Statis** aktif dari `/v1/merchants/:merchant_id`.
   * Sesi disimpan ke file `.GOPAY_SESI_JANGAN_DIHAPUS.json`.
2. **Auto-Refresh Token:**
   * Setiap **6 jam**, background job memeriksa masa berlaku token. Jika mendekati kedaluwarsa, `refreshSession()` memperbarui `access_token` menggunakan `refresh_token`.
   * Jika `fetchTransactions()` menerima respon `401 Unauthorized` dari server GoBiz, gateway otomatis melakukan refresh token dan mencoba ulang request sekali lagi.
   * Jika `refresh_token` sudah mati total, admin dapat login ulang lewat terminal (`npm run login`) atau lewat browser HP di `/admin/login`.

### B. Pembuatan QRIS Dinamis (EMVCo MPM)
Saat endpoint `/create-qris` dipanggil dengan nominal tertentu (misal `25000`):
1. Gateway mengambil template QRIS Statis dari `QRIS_STATIC` di `.env` (atau dari sesi GoBiz).
2. `qrisHelper.generateDynamicQRIS()` memecah string QRIS menjadi tag TLV:
   * Mengubah Tag `01` (Point of Initiation Method) dari `11` (Statis) menjadi `12` (Dinamis).
   * Memasukkan atau memperbarui Tag `54` dengan nominal transaksi (tanpa desimal).
   * Menghapus Tag `63` (CRC lama), lalu menghitung ulang checksum **CRC-16/CCITT-FALSE** (polynomial `0x1021`, initial `0xFFFF`) dan menambahkannya sebagai `6304XXXX`.
3. Data QRIS disimpan ke `qrisStore` (in-memory) dan ditulis ke `.GOPAY_QRIS_STORE.json` (bertahan 7 hari untuk histori dan anti-replay saat server restart).
4. Masa berlaku QRIS aktif adalah **5 menit** (`300 detik`).

### C. Deteksi Mutasi Otomatis & Anti-Double-Claim
Gateway memiliki 2 jalur deteksi pembayaran masuk:
1. **Background Scanner (Tiap 7 Detik):**
   * Jika ada minimal satu QRIS berstatus `PENDING` dan belum expired, server memanggil `fetchTransactions()` ke `https://api.gojekapi.com/merchant-analytics/v2/merchants/transactions` untuk 60 menit terakhir (`pageSize: 30`).
   * Nominal dari Gojek API dikirim dalam satuan sen (dikali 100), sehingga gateway membaginya dengan `100` (`Math.round(rawAmount / 100)`).
   * Transaksi dianggap cocok jika:
     * Nominal sama persis (`tx.amount === item.amount`).
     * Status transaksi `SETTLEMENT` atau `CAPTURE`.
     * `transaction_id` belum pernah diklaim oleh `trxId` lain di `claimedTransactions`.
     * Waktu transaksi GoBiz tidak lebih lama dari 10 menit sebelum QRIS dibuat (toleransi selisih jam server).
2. **Polling Halaman Checkout (`/api/qr-status/:id`):**
   * Halaman `/pay/:id` di browser pembeli memanggil `/api/qr-status/:id` setiap 6 detik (atau saat tombol "Cek Status Pembayaran" diklik).
   * Jika belum ditandai `PAID` oleh background scanner, endpoint ini juga melakukan pengecekan langsung ke mutasi GoBiz (30 menit terakhir, toleransi waktu 60 detik).

### D. Webhook Callback Engine
Begitu pembayaran terdeteksi lunas:
1. Status item diubah menjadi `PAID` dan disimpan ke disk.
2. Gateway menembakkan HTTP `POST` ke `webhook_url` (atau `WEBHOOK_URL` default di `.env`) dengan payload JSON dan header tanda tangan **HMAC-SHA256** (`X-Callback-Signature`).
3. Jika server tujuan gagal merespons `2xx`, gateway melakukan **retry maksimal 3 kali** dengan jeda `3 detik` lalu `6 detik` (timeout 10 detik per request).

---

## 3. Alur Lengkap Jalannya API (End-to-End Flow)

Berikut alur transaksi dari saat pembeli klik bayar di Paymenter hingga invoice berubah menjadi lunas:

```
Pembeli            Paymenter (septacloud.net)       Gateway (gateway.septacloud.net)       GoBiz / Gojek API
  |                           |                                     |                              |
  |-- Klik Pay (Invoice) ---->|                                     |                              |
  |                           |-- POST /create-qris --------------->|                              |
  |                           |   (amount, order_id, webhook_url,   |                              |
  |                           |    return_url)                      |                              |
  |                           |<-- JSON { qris_url, trx_id } -------|                              |
  |<-- Redirect ke qris_url --|                                     |                              |
  |                                                                 |                              |
  |-- Buka /qr/:id ------------------------------------------------>|                              |
  |<-- Redirect 302 ke /pay/:id ------------------------------------|                              |
  |                                                                 |                              |
  |-- Scan QRIS & Bayar (GoPay/DANA/BCA/dll) ----------------------------------------------------->|
  |                                                                 |                              |
  |   [Background Loop tiap 7s / Poll /api/qr-status/:id tiap 6s]   |                              |
  |                                                                 |-- GET /transactions -------->|
  |                                                                 |<-- Mutasi SETTLEMENT --------|
  |                                                                 |                              |
  |                           |<-- POST /extensions/gateways/gopay/webhook (HMAC-SHA256) ----------|
  |                           |-- Verifikasi signature & trx_id     |                              |
  |                           |-- Tandai Invoice PAID               |                              |
  |                           |-- HTTP 200 OK --------------------->|                              |
  |                                                                 |                              |
  |<-- Tampil "Pembayaran Berhasil" & Auto-Redirect (2 detik) ------|                              |
  |-- Kembali ke halaman Invoice (return_url) --------------------->|                              |
```

---

## 4. Spesifikasi Endpoint API

### A. Endpoint Publik & Checkout (Tanpa API Key)

| Method | Path | Deskripsi |
| :--- | :--- | :--- |
| `GET` | `/` | Landing page privat (minimalis, tidak membocorkan dokumentasi atau info merchant). Tambah `?format=json` untuk respon `{ service, status, version }`. |
| `GET` | `/health` | Status kesehatan server, ketersediaan sesi, waktu kedaluwarsa sesi, `merchant_id`, dan uptime. |
| `GET` | `/api/health` | Status kesehatan sederhana `{ success: true, message, timestamp }`. |
| `GET` | `/pay/:id` | Halaman checkout HTML untuk pembeli (menampilkan QR code, nominal, order ID, countdown 5 menit, auto-poll 6 detik, dan auto-redirect ke `return_url` saat lunas). |
| `GET` | `/qr/:id` | Jika dibuka dari browser, otomatis redirect ke `/pay/:id`. Tambah `?format=raw` untuk mengambil gambar PNG QR mentah, atau `?format=json` untuk data JSON QRIS. |
| `GET` | `/api/qr-status/:id` | Endpoint polling status pembayaran QRIS tertentu. Rate limit: 120 req/menit per IP. |

### B. Endpoint Transaksi Terproteksi (Wajib API Key)

Kirim API Key melalui salah satu cara:
* Header: `X-Api-Key: <API_KEY>`
* Query: `?api_key=<API_KEY>` atau `?apikey=<API_KEY>`
* Body JSON: `{ "api_key": "<API_KEY>" }`

#### 1. Buat QRIS Dinamis (`POST /create-qris`)
* **Rate Limit:** 60 request / menit per IP.
* **Parameter Body / Query:**
  * `amount` (wajib): Integer `100` sampai `500000000`.
  * `order_id` (opsional): ID invoice atau pesanan (contoh: `INV-75`).
  * `trx_id` (opsional): Custom ID transaksi. Jika kosong, dibuat otomatis berformat `TRX-XXXXXXXX`.
  * `webhook_url` (opsional): URL callback tujuan saat pembayaran lunas.
  * `return_url` (opsional): URL tujuan auto-redirect setelah pembeli selesai bayar di `/pay/:id`.
* **Contoh Respon `200 OK`:**
  ```json
  {
    "success": true,
    "data": {
      "qris_id": "8krlwm63",
      "trx_id": "TRX-DC4826NY",
      "order_id": "INV-75",
      "amount": 25000,
      "qris_code": "000201010212...",
      "qr_image_url": "https://gateway.septacloud.net/qr/8krlwm63?format=raw",
      "qr_image_base64": "data:image/png;base64,...",
      "pay_url": "https://gateway.septacloud.net/pay/8krlwm63",
      "webhook_url": "https://septacloud.net/extensions/gateways/gopay/webhook",
      "expires_at": "2026-10-09T11:05:00.000Z",
      "expires_in_seconds": 300
    }
  }
  ```

#### 2. Cek Status Pembayaran Server-to-Server (`POST /check-payment`)
* **Rate Limit:** 60 request / menit per IP.
* **Body:** `{ "amount": 25000, "trx_id": "TRX-DC4826NY", "startTime": "..." }`
* **Respon saat lunas:** `{ "success": true, "paid": true, "transaction": { ... } }`
* **Respon saat belum masuk:** `{ "success": true, "paid": false, "message": "Pembayaran belum ditemukan di mutasi GoPay" }`
* **Catatan penting integrasi:** Client wajib mengecek `paid === true`, jangan hanya mengecek `success === true`, karena `success: true` berarti request API berhasil diproses meskipun uang belum masuk (`paid: false`).

#### 3. Cek Status Token GoBiz (`GET /token-status`)
Menguji apakah sesi GoBiz aktif dengan menarik 1 transaksi terbaru dari API GoBiz.

#### 4. Daftar Mutasi Transaksi (`GET /transactions`)
* **Rate Limit:** 30 request / menit per IP.
* **Query opsional:** `startTime`, `endTime`, `pageSize` (default `20`).

#### 5. Log Aktivitas Sistem (`GET /api/logs`)
Mengembalikan maksimum 150 log aktivitas terbaru dari memori server.

### C. Portal Admin (Browser & API)

| Method | Path | Deskripsi & Keamanan |
| :--- | :--- | :--- |
| `GET` | `/admin/login` | Portal web untuk login ulang GoBiz lewat HP/browser tanpa SSH. Memerlukan `API_KEY` sebagai Admin Secret Key. |
| `POST` | `/api/admin/otp/request` | Meminta OTP ke nomor GoBiz. Rate limit: 6 req / 10 menit. |
| `POST` | `/api/admin/otp/verify` | Memverifikasi 4 digit OTP dan menyimpan sesi baru. Rate limit: 8 req / 10 menit. |
| `GET` | `/admin/logs` | Dashboard log pembayaran masuk, daftar QRIS yang dibuat (status `PAID`, `PENDING`, `EXPIRED`), dan status pengiriman webhook. |
| `GET` | `/api/admin/logs` | Endpoint JSON untuk dashboard log. Membutuhkan header `X-Api-Key` atau query `?secret=<API_KEY>`. Rate limit: 60 req / menit. |

---

## 5. Format Payload & Verifikasi Webhook

Gateway mengirim HTTP `POST` ke `webhook_url` dengan header:
* `Content-Type: application/json`
* `X-Callback-Event: payment.settled`
* `X-Callback-Signature: <HMAC_SHA256_HEX>`

**Body Payload:**
```json
{
  "event": "payment.settled",
  "status": "PAID",
  "trx_id": "TRX-DC4826NY",
  "order_id": "INV-75",
  "amount": 25000,
  "payment_type": "QRIS",
  "payer_issuer": "DANA",
  "transaction_id": "01a0fb4a-f9f0-7000-9a73-d68c49adfaae",
  "order_id_gobiz": "QRIS-0120261002062630CInXsbnVEGID",
  "settlement_time": "2026-10-09T11:02:30.871822+07:00",
  "created_at": "2026-10-09T11:00:00.000Z"
}
```

**Cara Verifikasi Signature di Server Penerima (PHP):**
```php
$rawPayload = file_get_contents('php://input');
$signature  = $_SERVER['HTTP_X_CALLBACK_SIGNATURE'] ?? '';
$expected   = hash_hmac('sha256', $rawPayload, $apiKey);

if (!hash_equals($expected, $signature)) {
    http_response_code(401);
    exit('Invalid signature');
}
```

---

## 6. Mekanisme Keamanan

1. **API Key Authentication:** Melindungi endpoint pembuatan QRIS, pengecekan mutasi, log, dan aksi admin.
2. **In-Memory Rate Limiter:** Membatasi spam per IP pada endpoint login OTP, status check, dan API utama, serta otomatis membersihkan bucket kadaluwarsa tiap 10 menit.
3. **Anti-SSRF (Server-Side Request Forgery):** Saat `NODE_ENV=production`, `isValidWebhookUrl()` menolak `webhook_url` yang mengarah ke `localhost`, `127.0.0.1`, `0.0.0.0`, `192.168.*`, atau `10.*`.
4. **Anti-Replay / Anti Dobel Klaim:** `claimedTransactions` memetakan `transaction_id` GoBiz ke `trxId` agar satu mutasi tidak pernah bisa melunasi dua invoice berbeda, dan tetap bertahan setelah server restart melalui `.GOPAY_QRIS_STORE.json`.
5. **Security Headers & Trust Proxy:** `app.set('trust proxy', true)` memastikan IP asli client dan protokol `https` terbaca benar di balik Nginx, disertai header `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `X-XSS-Protection: 1; mode=block`, dan `Referrer-Policy: no-referrer`.

---

## 7. Operasional & Troubleshooting Singkat

### Update Kode di VPS
```bash
cd ~/pmntgtey && git pull && pm2 restart gopay-gateway
```

### Cek Log Server PM2
```bash
pm2 logs gopay-gateway --lines 50
```

### Masalah Umum & Solusinya
* **Pembayaran tidak terdeteksi:** Cek `GET /health`. Jika `session_expires_at` sudah lewat atau `merchant_name` tampil `"Belum Login"`, lakukan login ulang di `https://gateway.septacloud.net/admin/login` atau jalankan `npm run login` di VPS.
* **502 Bad Gateway di browser:** Nginx menyala tetapi proses PM2 berhenti. Jalankan `cd ~/pmntgtey && npm install && pm2 restart gopay-gateway`.
* **Mixed content / polling status gagal di `/pay/:id`:** Pastikan `app.set('trust proxy', true)` aktif dan Nginx meneruskan header `X-Forwarded-Proto $scheme`.
* **Kenapa tidak cocok di-host di Vercel:** Vercel mematikan proses di luar request HTTP (serverless), sehingga scanner mutasi 7 detik dan file sesi lokal (`.GOPAY_SESI_JANGAN_DIHAPUS.json`) tidak akan bertahan. Gunakan VPS dengan PM2.
