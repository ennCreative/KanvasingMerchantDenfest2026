# Panduan pasang Formulir Mapping Merchant Denfest 2026

Pakai Spreadsheet dan repo yang baru, terpisah dari Dashboard Livin' Food.

## A. Database (Google Spreadsheet)

1. Buat Google Spreadsheet baru, misalnya **DB Mapping Merchant Denfest 2026**.
2. Buka **Ekstensi > Apps Script**, hapus isinya, tempel seluruh isi `Code.gs`, lalu simpan.
3. Pilih fungsi **setup**, tekan **Jalankan**, dan izinkan aksesnya.
4. Sheet **Daftar Merchant** (123 merchant, 4 cabang) dan **Hasil Mapping** dibuat otomatis.
5. Pilih **Terapkan > Deployment baru > Aplikasi web**. Jalankan sebagai: **Saya**. Akses: **Siapa saja**.
6. Salin URL yang berakhiran `/exec`.

## B. Website (GitHub)

1. Tempel URL tadi di `config.js`, di antara tanda kutip `API_URL: ""`.
2. Buat repo baru (Public), misalnya `MappingMerchantDenfest`, lalu upload `index.html` dan `config.js`.
3. Buka **Settings > Pages**, pilih branch **main** dan folder **/(root)**, tekan **Save**.
4. Buka alamatnya. Pita kuning "Mode contoh" harus sudah hilang.

## C. Aturan pengisian

- Merchant yang **belum berhasil** bisa diisi lagi saat didatangi ulang. Semua kunjungan tersimpan, dan rekap memakai hasil terbaiknya.
- Merchant yang sudah berhasil **EDC** masih bisa diisi untuk **LVM**, dan sebaliknya. Produk yang sama ditolak.
- Nama cabang dan nama pegawai diingat di HP masing-masing.

## D. Mengelola data

- **Tambah atau ubah merchant:** edit sheet Daftar Merchant. Dropdown mengikuti otomatis.
- **Koreksi isian:** ubah atau hapus barisnya di sheet Hasil Mapping.
- **Setelah mengubah Code.gs:** Terapkan > Kelola deployment > Edit > Versi baru.
