# GoPay Merchant API Gateway

Gateway API mandiri berbasis Node.js (Express) untuk mengotomatiskan pembuatan **QRIS Dinamis** (standar EMVCo MPM) dan pengecekan mutasi **GoPay / GoBiz** secara real-time, lengkap dengan halaman checkout, webhook HMAC-SHA256, dan portal admin.

Untuk penjelasan lengkap mengenai cara kerja sistem, arsitektur, alur API end-to-end, spesifikasi endpoint, keamanan, dan troubleshooting, baca [DOCS.md](DOCS.md).

## Fitur Utama

* **QRIS Dinamis EMVCo MPM:** Mengubah QRIS Statis merchant menjadi QRIS Dinamis sesuai nominal tagihan dan menghitung ulang checksum CRC-16/CCITT-FALSE ([qrisHelper.js](qrisHelper.js)).
* **Halaman Checkout Siap Pakai (`/pay/:id`):** Tampilan minimalis dengan countdown 5 menit, auto-polling status pembayaran setiap 6 detik, dan auto-redirect ke `return_url` saat lunas.
* **Auto-Detector Mutasi (7 Detik):** Background engine di [server.js](server.js) memindai mutasi GoBiz dan otomatis menembakkan webhook callback.
* **Webhook dengan HMAC-SHA256 & Retry:** Mengirim notifikasi pelunasan ke server merchant (seperti Paymenter) dengan header `X-Callback-Signature` dan retry otomatis hingga 3 kali.
* **Auto-Refresh Sesi GoBiz:** Token diperbarui otomatis setiap 6 jam dan saat terjadi respon `401 Unauthorized` ([sessionManager.js](sessionManager.js)).
* **Portal Admin Browser:** Remote login OTP GoBiz (`/admin/login`) dan dashboard log transaksi & QRIS (`/admin/logs`).
* **Keamanan Berlapis:** API Key authentication, rate limiting per IP, anti-SSRF pada webhook URL, anti-double-claim mutasi, dan security headers.

## Quickstart

1. **Instalasi dependensi:**
   ```bash
   npm install
   ```

2. **Konfigurasi environment:**
   Salin `.env.example` menjadi `.env`, lalu sesuaikan `API_KEY`, `PORT`, dan konfigurasi lainnya.

3. **Login akun GoBiz (via terminal):**
   ```bash
   npm run login
   ```
   Masukkan nomor HP GoBiz dan 4 digit kode OTP dari SMS/WhatsApp.

4. **Jalankan server:**
   ```bash
   npm start
   ```

## Dokumentasi Lengkap

* **Arsitektur, Alur API, Spesifikasi Endpoint & Keamanan:** [DOCS.md](DOCS.md)
* **Integrasi Paymenter:** [paymenter-extension/README.md](paymenter-extension/README.md)
