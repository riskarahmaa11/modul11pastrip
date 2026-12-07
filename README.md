# PasTrip

Website informasi wisata dengan rincian biaya, fasilitas, dan akses yang transparan.
Tugas mata kuliah Desain Web (HTML, CSS, JavaScript, dan Bootstrap 5.3 lewat CDN).

## Halaman
| File | Isi |
|---|---|
| index.html | Beranda: pencarian, kategori, destinasi populer |
| destinasi.html | Daftar destinasi: pencarian, filter, urutan, pagination |
| detail.html?id=pantai-parangtritis | Detail satu destinasi (diisi dari js/data.js) |

## Struktur
```
index.html  destinasi.html  detail.html
css/style.css     token warna di :root (ubah warna cukup di sini)
js/data.js        15 destinasi (satu-satunya tempat mengubah data)
js/app.js         format rupiah, kartu, navbar, footer
js/home.js  js/destinasi.js  js/detail.js     satu skrip per halaman
img/              foto destinasi (lihat img/README.md)
```

## Menjalankan
Buka `index.html` di browser (klik dua kali). Butuh internet untuk memuat Bootstrap dan font.
Untuk mencoba seperti di hosting, jalankan `python -m http.server` di folder ini lalu buka http://localhost:8000.

## Hosting di GitHub Pages
1. Unggah semua isi folder ini ke repository (index.html harus di root).
2. Settings, Pages, Source: Deploy from a branch, branch `main`, folder `/ (root)`.
3. Tunggu beberapa menit, lalu buka `https://USERNAME.github.io/NAMA-REPO/`.

Semua path memakai bentuk relatif (`css/style.css`, bukan `/css/style.css`) supaya jalan di subfolder GitHub Pages.

## Mengubah data
Edit `js/data.js`. Total biaya dihitung otomatis dari tiket + parkir + biaya tambahan, jadi tidak perlu mengetik total.
Tambah destinasi baru dengan menyalin satu blok objek dan mengganti `id`, `urutan`, dan isinya.

## Yang masih perlu diverifikasi
- Tarif tiket dan parkir (dari sumber berita, bisa berubah), terutama Penglipuran dan Dieng.
- Jam operasional, biaya tambahan, dan fasilitas: perkiraan.
- Rating, jumlah ulasan, isi ulasan, nomor WhatsApp dan telepon: data contoh.
- Kategori "Religi" belum punya destinasi (hasilnya kosong sampai ditambahkan).
- Foto masih gradasi warna sampai file diletakkan di `img/`.

## Warna
Oranye tombol memakai `#C2410C` (kontras 5,2:1 dengan teks putih), sedikit lebih gelap dari mockup Figma (`#E8612D`, kontras 3,4:1) supaya lolos WCAG AA.
