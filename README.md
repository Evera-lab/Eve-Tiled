# Tilemap Editor

Editor tilemap dan collision berbasis web untuk map Tiled (`.tmj`). Buat atau buka map, atur layer, lalu coba jalankan karakter di atasnya.

## Fitur

- Buat map kosong atau buka file `.tmj` beserta gambarnya
- Layer gambar, asset, collision, dan path, dengan grup
- Rename layer atau grup dengan double-click
- Warna penanda untuk layer
- Alat seleksi, gambar, hapus, transform, undo, dan redo
- Toolbar dan tool layer yang bisa disembunyikan
- Mode jalan untuk mengetes collision
- Ekspor ke ZIP (`map.tmj` dan semua gambarnya)

## Cara menjalankan

Buka `index.html` di browser. Tidak perlu install atau build.

Koneksi internet dibutuhkan untuk font (Google Fonts) dan pustaka [JSZip](https://stuk.github.io/jszip/) yang dipakai saat Save ZIP.

## Kontrol

| Aksi | Kontrol |
| --- | --- |
| Jalan | WASD atau tombol panah |
| Teleport | Klik kanan di map |
| Geser tampilan | Scroll (Ctrl + scroll untuk kiri/kanan) |
| Zoom | Alt + scroll, atau tombol Z |
| Grid | G |
| Salin seleksi ke layer baru | Ctrl + J |
| Rename layer/grup | Double-click |

## Publikasi dengan GitHub Pages

1. Buka **Settings → Pages** di repository.
2. Di **Source**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/ (root)`, lalu **Save**.
