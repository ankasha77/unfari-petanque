# UNFARI Petanque

Aplikasi info lingkaran petanque mahasiswa UNFARI: jadwal latihan internal,
info pertandingan petanque, perkiraan biaya tandang, anggota, pengurus,
dan kas.

**Bukan UKM resmi.** Ini inisiatif mahasiswa yang diorganisir sendiri
supaya kampus rame lewat petanque. Siapa pun boleh ikut main.

## Situsnya

Yang diterbitkan ke web adalah isi folder `app/` (file `index.html`
beserta data JSON-nya). Deploy otomatis lewat Vercel dari repositori ini.

## Datanya

- `app/data.json` — anggota, pengurus, jadwal internal, dan kas. Diedit
  manual, hanya dengan nama yang sudah dikonfirmasi.
- `app/jadwal-eksternal.json` — info pertandingan, diperbarui oleh
  pengecekan harian otomatis. Setiap entri berlabel "Info awal — bisa
  berubah" beserta sumber dan tanggal ditemukannya.
- `app/biaya-per-event.json` dan `app/rute-biaya.json` — draf perkiraan
  biaya tandang per event. Kisaran hanya dari sumber listing yang bisa
  dicek; yang belum dicek dibiarkan kosong, tidak ditebak.
- `app/CARA-UPDATE.md` — cara memperbarui data aplikasi.

Aplikasi ini tidak pernah meminta password m-banking, PIN, atau OTP
siapa pun, dan tidak menyimpan kontak anggota di versi terbuka ini.
