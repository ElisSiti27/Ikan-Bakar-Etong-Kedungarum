# Ikan Bakar Etong Kedungarum

Landing page statis untuk memperkenalkan menu, jam operasional, lokasi, dan kontak Ikan Bakar Etong Kedungarum. Website menggunakan HTML, CSS, dan JavaScript vanilla; tidak membutuhkan backend, proses build, atau database.

## Menjalankan secara lokal

1. Unduh atau clone repository ini.
2. Buka `index.html` langsung di browser, atau gunakan ekstensi Live Server di editor.
3. Koneksi internet diperlukan untuk memuat Google Fonts dan foto ilustrasi yang masih menggunakan Unsplash.

## Menyesuaikan foto

Foto usaha yang sudah tersedia disimpan di `assets/` dan digunakan pada hero, menu, serta galeri: foto Ikan Etong Bakar, Cah Kangkung, Udang Bakar, sajian, dan rumah makan. Foto lain yang masih berasal dari Unsplash tetap merupakan **foto ilustrasi**, bukan dokumentasi tempat usaha. Ganti sumber foto ilustrasi pada atribut `src` di `index.html` jika foto asli tersedia. Untuk menjaga performa, gunakan gambar WebP/JPEG yang sudah dioptimalkan; sesuaikan teks `alt` dengan isi fotonya. Catatan aset galeri tersedia di `assets/images/galeri/README.md`.

## Informasi bisnis dan menu

Alamat, jam buka, nomor WhatsApp, Instagram, Google Maps, serta daftar dan harga menu terdapat di `index.html`. Harga yang belum tersedia sengaja ditampilkan sebagai “Tanyakan Harga”; sesuaikan hanya jika pemilik telah memberikan harga resmi.

## Publikasi gratis dengan GitHub Pages

1. Buat repository GitHub dan unggah seluruh isi folder ini, termasuk `index.html` di root repository.
2. Buka **Settings → Pages**.
3. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/(root)`, lalu tekan **Save**.
5. Setelah proses deployment selesai, buka URL GitHub Pages yang ditampilkan pada halaman tersebut.

Tidak diperlukan konfigurasi server atau langkah build tambahan.
