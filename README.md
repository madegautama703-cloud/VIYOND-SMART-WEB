# Viyond Smart Web

Aplikasi sewa motor Bali dengan katalog, estimasi harga dan alur pemesanan.

Atur armada dan zona antar di `src/config/siteConfig.ts`. Saat webhook gagal, rute pembuatan pesanan dapat memakai penyimpanan lokal di `src/lib/masterDbStore.ts`. Periksa konfirmasi di sistem eksternal sebelum menganggap pesanan tersinkronisasi.

## Menjalankan aplikasi

Gunakan Node.js 24 dan npm.

```sh
npm ci
cp .env.example .env.local
npm run dev
```

Buka [localhost:3000](http://localhost:3000).

Simpan konfigurasi lokal di `.env.local`. Beberapa rute punya alamat webhook bawaan. Periksa tujuan di kode sebelum mengirim formulir dan gunakan data fiktif untuk pengujian.

## Pemeriksaan

- `npm test` menjalankan tes lokal tanpa menghubungi layanan eksternal.
- `npm run typecheck` memeriksa tipe TypeScript.
- `npm run build` membuat versi produksi untuk dijalankan dengan `npm start`.
