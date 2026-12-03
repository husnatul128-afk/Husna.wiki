# Jalur B: Menyambung Lewat API Accurate

Kembali ke [Beranda](Home). Jalur ini **tingkat lanjut**: perlu sedikit pemahaman teknis, atau dibantu Claude Code atau programmer.

> **Penting:** Claude di jendela chat biasa tidak otomatis bisa memanggil API Accurate. Harus ada program atau konektor buatan sendiri yang menjadi "jembatan" antara Claude dan Accurate. Panduan ini menjelaskan bahan-bahan dan alurnya.

## Gambaran alur

```
1. Daftar sebagai pengembang di Area Developer Accurate
2. Buat aplikasi  →  dapat Client ID dan Client Secret
3. Minta izin (OAuth) atau pakai API Token  →  dapat access token
4. Ambil daftar database (db-list) dan buka database (open-db)  →  dapat session dan host
5. Panggil API Accurate (misalnya daftar barang) dengan token + session
```

## Langkah 1: Daftar sebagai pengembang dan buat aplikasi

Alamat: https://account.accurate.id/developer

1. Login dengan email dan password akun Accurate.
2. Daftar sebagai pengembang: baca syarat dan ketentuan, isi email, centang persetujuan, klik **Daftar Sekarang**.
3. Di menu **Aplikasi**, klik **Tambah Aplikasi Baru**.
4. Isi nama aplikasi, klik **Simpan**.
5. Klik nama aplikasi yang baru dibuat.
6. Buka **OAuth**, isi **URL OAuth Callback**, klik **Tambah Platform**.
7. Pilih platform:
   - **Website**: mendukung Authorization Code dan Implicit (disarankan karena lebih aman dan punya refresh token)
   - **Android** atau **iOS**: Implicit saja
8. Isi data platform lalu **Simpan**.
9. Kamu mendapat **Client ID** dan **Client Secret**. Simpan dengan aman.

## Langkah 2: Dapatkan access token

### Pilihan 1: OAuth 2.0 (untuk aplikasi yang dipakai banyak orang)

1. Pengguna dibawa ke `https://account.accurate.id/oauth/authorize` dengan parameter:
   - `client_id`: Client ID kamu
   - `response_type`: `code` (Authorization Code)
   - `redirect_uri`: URL callback yang sudah didaftarkan
   - `scope`: izin yang diminta, dipisahkan spasi, misalnya `item_view item_save sales_invoice_view`
2. Pengguna login lalu menekan **Beri Akses**.
3. Server aplikasi menukar *authorization code* menjadi token dengan POST ke `https://account.accurate.id/oauth/token`:
   - Header: `Authorization: Basic <base64(client_id:client_secret)>`
   - Body: `code`, `grant_type=authorization_code`, `redirect_uri`
4. Hasilnya berisi `access_token`, `refresh_token`, `expires_in`, `scope`.

**Masa berlaku:** access token berlaku **15 hari**. Perbarui dengan POST ke alamat token yang sama, body `grant_type=refresh_token` dan `refresh_token=<token tersimpan>`, paling lambat sehari sebelum kedaluwarsa.

### Pilihan 2: API Token (untuk pemakaian pribadi/internal perusahaan)

Accurate menyediakan **API Token** untuk pengguna yang memakai API bagi kebutuhan sendiri atau internal organisasi. Keamanannya setara dan **tanpa proses refresh token**, jadi biasanya lebih sederhana untuk pemula.
Dokumentasi resminya (berkas PDF dari Accurate): https://drive.google.com/file/d/1nbej0s7Bk1OOh1OfeiEXzPPIUhSPSe2k/view
> Detail pembuatan dan penggunaan API Token mengikuti dokumen tersebut. Baca dulu sebelum mencoba.

## Langkah 3: Ambil session database

Ganti `<access_token>` dengan token kamu.

**Daftar database:**
```bash
curl "https://account.accurate.id/api/db-list.do" \
  -H "Authorization: Bearer <access_token>"
```
Hasilnya berisi daftar database dengan `id` dan `alias` (nama database).

**Buka database:**
```bash
curl -G "https://account.accurate.id/api/open-db.do" \
  -H "Authorization: Bearer <access_token>" \
  --data-urlencode "id=<id_database>"
```
Hasilnya berisi **`session`** dan **`host`**. Simpan keduanya.

## Langkah 4: Panggil API Accurate

- Setiap panggilan membawa dua header: `Authorization: Bearer <access_token>` dan `X-Session-ID: <session>`.
- Alamatnya diawali **host** dari langkah 3, misalnya `https://public.accurate.id/accurate/api/...`.
- Host bisa berpindah. Server membalas HTTP 308, jadi pastikan program mengikuti pengalihan (*follow redirect*).

**Contoh: daftar barang**
```bash
curl -G "https://<host>/accurate/api/item/list.do" \
  -H "Authorization: Bearer <access_token>" \
  -H "X-Session-ID: <session>" \
  --data-urlencode "fields=id,name,no" \
  --data-urlencode "filter.itemType=INVENTORY"
```

**Contoh: simpan barang baru (menulis data, uji di database percobaan dulu)**
```bash
curl -X POST "https://<host>/accurate/api/item/save.do" \
  -H "Authorization: Bearer <access_token>" \
  -H "X-Session-ID: <session>" \
  -d "name=Barang Uji Coba" \
  -d "itemType=INVENTORY"
```

Daftar lengkap API dan parameternya:
- https://account.accurate.id/developer/api-docs.do
- Coba interaktif tanpa coding: https://app.swaggerhub.com/apis/cpssoft/accurate-online_public_api/

## Bagaimana Claude terlibat di jalur ini?

Beberapa cara yang umum:
1. **Claude Code**: Claude menulis dan menjalankan skrip yang memanggil API di komputer kamu.
2. **Konektor/MCP buatan sendiri**: programmer membungkus API Accurate agar bisa dipakai Claude langsung dari percakapan.
3. **Claude sebagai penyusun saja**: Claude menyiapkan data dan perintahnya, lalu kamu atau skrip yang menjalankan.

Mulailah dari panggilan yang hanya **membaca** (`list.do`, `detail.do`). Panggilan yang **menulis** (`save.do`) baru dicoba setelah yakin, dan hanya di database percobaan.

Selanjutnya: [Keamanan dan masalah umum](Keamanan-dan-Masalah-Umum).