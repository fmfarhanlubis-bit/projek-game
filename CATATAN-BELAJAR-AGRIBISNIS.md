# Catatan belajar: game Pengusaha Pertanian

Game ini dibuat dalam satu file HTML, jadi bisa dibuka langsung di browser tanpa proses instalasi.

## Bagian-bagian file

- **HTML** membuat kerangka halaman: panel lahan, pasar, gudang, dan log harian.
- **CSS** di dalam `<style>` mengatur warna, jarak, tombol, dan tata letak. Aturan `@media` membuat panel tersusun satu kolom di layar kecil.
- **JavaScript** di dalam `<script>` menyimpan aturan permainan, merespons klik, dan memperbarui tampilan.

## Cara kerja JavaScript

1. `C` menyimpan data tiap tanaman. Contohnya, `d` adalah lama tumbuh dalam hari dan `seed` adalah harga benih.
2. `G` menyimpan kondisi permainan yang sedang berjalan: hari, uang, petak, stok, dan tanaman yang dipilih.
3. `init()` membuat permainan baru. Fungsi ini menyiapkan saldo dan empat petak, lalu memanggil `render()`.
4. Setiap tombol memiliki atribut seperti `data-a="plot"`. Satu event listener membaca atribut itu dan meneruskannya ke `act()`.
5. Fungsi aksi seperti `plant()`, `harvest()`, dan `sell()` mengubah isi `G`. Setelah itu `render()` menggambar ulang panel supaya sesuai dengan data terbaru.
6. `next()` memajukan satu hari: harga pasar berubah, tanaman tumbuh, tanaman siap panen bisa layu, lalu biaya perawatan dibayar.

Pola pentingnya adalah: **klik → ubah data di `G` → panggil `render()` → lihat tampilan baru**.

## Tempat aman untuk mencoba perubahan

- Ubah harga atau waktu tumbuh di bagian `var C` pada `agribisnis.html`.
- Ubah modal awal `money: 200000` di dalam `init()`.
- Ubah batas maksimum petak pada pemeriksaan angka `12` di `buyPlot()` dan `render()`.
- Ubah warna pada variabel CSS di awal bagian `<style>`.

Simpan file lalu muat ulang browser untuk melihat perubahan. Permainan belum menyimpan progres; memuat ulang halaman akan memulai permainan baru.
