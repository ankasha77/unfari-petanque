# Cara coba dan jalur update — UNFARI Petanque v1

## Coba di HP/laptop (versi kerangka)

1. Buka folder `app/` lewat server lokal atau hosting statis, misal
   GitHub + Vercel (lihat bawah). Membuka `index.html` langsung
   sebagai file juga bisa, tapi data JSON mungkin tidak terbaca
   oleh browser — aplikasi akan memakai salinan cadangan kosong.
2. Yang sudah bisa dilihat: 5 tab (Beranda, Jadwal, Anggota,
   Pengurus, Kas), info pertandingan dari `jadwal-eksternal.json`,
   dan label "Info awal — bisa berubah" di tiap info eksternal.
3. Yang BELUM ada datanya (sengaja kosong, tidak ditebak):
   anggota, nama pengurus, nominal kas, QRIS bendahara, dan
   jadwal latihan internal. Isi di `data.json`.

## Jalur update (yang membuat cek harian bisa masuk aplikasi)

- `index.html` TIDAK menempelkan jadwal eksternal di dalam kode.
  Setiap dibuka, aplikasi membaca `jadwal-eksternal.json`,
  `biaya-per-event.json`, dan `rute-biaya.json`.
- `jadwal-eksternal.json` adalah SATU-SATUNYA file yang diperbarui
  oleh pengecekan harian Muse. Cron harian mencari info baru,
  menambahkan entri baru dengan `id` yang stabil, dan kalau
  tanggal/lokasi berubah, memperbarui entri yang sama dan
  mengubah `status` menjadi `diupdate` + `terakhir_diupdate`.
  Entri lama tidak dihapus diam-diam, tidak ada duplikat.
- Untuk tiap event baru, pengecekan harian juga mencari kisaran
  rute Bandung ke kota tujuan (kereta, travel/bus, hotel),
  menyimpannya di `rute-biaya.json`, dan membuat draf perkiraan
  di `biaya-per-event.json`. Draf yang sudah ditandai diedit tim
  tidak ditimpa kisarannya. Kalau tidak ada kisaran yang bisa
  dipercaya, kolomnya kosong — jangan ditebak.
- Pencarian hotel dekat venue (keputusan user 2026-12-01):
  pencarian hotel berjangkar pada nama venue + kota, dan
  `hotel_catatan` mencatat venue, area, contoh hotel dan harga
  per malam, sumber, dan tanggal dicek. Hanya harga per malam
  per kamar yang dihitung; harga kos bulanan tidak boleh dipakai.
  Kisaran area stasiun/pusat kota hanya boleh disimpan dengan
  catatan area yang eksplisit, bukan sebagai kisaran dekat venue.
  Setiap run juga mencoba mengisi hotel untuk event mendatang
  yang draf hotel-nya masih kosong (backfill); event arsip yang
  sudah selesai tidak dicari hotelnya lagi.
- `data.json` TIDAK disentuh pengecekan harian. Itu milik pengurus.
- Tidak butuh database di v1: datanya file JSON statis + localStorage
  per perangkat. Database baru dibutuhkan kalau edit harus sinkron
  antar HP anggota (v2).

## Publish (langkah yang masih menunggu keputusan user)

Agar anggota lain bisa membuka aplikasi lewat link DAN melihat
update harian, file `app/` harus dihosting dengan redeploy
otomatis, misal: repo GitHub berisi folder `app/`, lalu Vercel
menghubungkan repo itu. Setiap `jadwal-eksternal.json` berubah
dan diterbitkan ke repo, Vercel menerbitkan ulang otomatis.

Sampai repo + akses itu ada, pengecekan harian hanya memperbarui
`jadwal-eksternal.json` di workspace Muse ini dan melaporkannya
di chat ini. Itu JALUR datanya, bukan link publiknya. Jangan
klaim link publik sudah update sebelum langkah publish ini selesai.

## Edit data internal

Edit `data.json` saja: ubah `jumlah_anggota` kalau jumlah anggota berubah,
isi `nama` pengurus, isi `jadwal_internal`, isi `kas.nominal_per_bulan`,
`kas.bendahara`, dan pasang QRIS statis bendahara di halaman Kas.
Nama anggota TIDAK disimpan di `data.json` lagi sejak v2 (2026-12-02):
nama anggota hanya ada di database Supabase dan terlihat setelah login;
menambah anggota baru berarti membuat profilnya di Supabase, bukan di file ini.
Jangan pernah menulis password m-banking, PIN, atau OTP di file apa pun.

## Galeri (foto latihan & pertandingan)

- Foto galeri dibaca dari `galeri.json`: larik grup, tiap grup berisi
  `judul`, `tanggal` (YYYY-MM-DD), `kategori` ("latihan" atau
  "pertandingan"), dan `foto` (larik `{src, keterangan}`).
- Tab Galeri punya tombol pilihan di atas: Semua / Latihan /
  Pertandingan. Grup tanpa `kategori` hanya tampil di "Semua" —
  jadi selalu isi `kategori` saat menambah grup baru.
- Foto disimpan sebagai file di dalam folder `app/` (misal
  `app/galeri/namafile.jpg`) dan `src` ditulis relatif terhadap
  folder `app/`. Galeri bersifat publik: jangan menaruh foto
  yang tidak boleh ditampilkan publik, PIN, atau kontak apa pun.
