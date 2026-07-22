# Web Angkatan 2026 — Pendidikan Matematika, Universitas Tidar

Website 4 halaman: **Beranda, Profil, Anggota, Galeri**. Dibuat dengan HTML, CSS, dan JavaScript murni — tidak butuh instalasi apa pun untuk mulai.

## Struktur folder

```
prodi-matematika-2026/
├── index.html       # Beranda
├── profil.html      # Profil program studi
├── anggota.html     # Daftar anggota
├── galeri.html       # Galeri kegiatan
├── css/
│   └── style.css
└── js/
    ├── script.js         # logika nav, render anggota & galeri
    └── anggota-data.js   # DATA ANGGOTA — edit di sini
```

## 1. Menjalankan di VS Code

1. Buka folder `prodi-matematika-2026` di VS Code (**File → Open Folder**).
2. Install extension **Live Server** (oleh Ritwick Dey) dari tab Extensions.
3. Klik kanan pada `index.html` → **Open with Live Server**.
4. Browser akan terbuka otomatis di `http://127.0.0.1:5500` dan website bisa langsung dicoba, termasuk berpindah antar halaman lewat menu navigasi.

Kalau tidak mau pakai extension, cara lain: buka file `index.html` langsung di browser (double click), tapi beberapa fitur (mis. path relatif) lebih stabil lewat Live Server.

## 2. Mengedit isi

Beranda sekarang bergaya seperti website organisasi (mirip BEM FEB UI): hero, statistik, tentang kami, visi & misi, linimasa, program, **foto anggota**, dan kontak + peta.

- **Nama-nama anggota & foto** → edit array `ANGGOTA_DATA` di `js/anggota-data.js`. Tiap anggota punya `name`, `nim`, `role` ("Pengurus"/"Mahasiswa"), `jabatan`, dan `photo`. Enam anggota pertama otomatis tampil di section "Anggota Angkatan 2026" pada Beranda, dan semuanya tampil lengkap di halaman Anggota.
- **Foto anggota asli** → simpan file foto di folder `assets/anggota/` (buat folder ini sendiri), lalu isi field `photo` misalnya `"assets/anggota/budi.jpg"`. Kalau `photo` dikosongkan `""`, otomatis dibuatkan avatar inisial berwarna.
- **Angka statistik di Beranda** (jumlah mahasiswa, pengurus, dst) → cari `data-target="8"` dan sejenisnya di `index.html` bagian `<!-- STATS BAR -->`, ganti angkanya sesuai data asli.
- **Linimasa kegiatan** → edit isi `<div class="timeline-item">` di `index.html` bagian `<!-- TIMELINE -->`.
- **Alamat, kontak, jam sekretariat** → edit bagian `<!-- CONTACT -->` di `index.html`. Peta sudah otomatis mengarah ke Universitas Tidar Magelang.
- **Link media sosial** → ganti `href="#"` pada ikon Instagram/YouTube/TikTok di bagian Contact dan Footer dengan link asli.
- **Foto galeri asli** → buka `js/script.js`, cari `GALERI_DATA`, ganti placeholder dengan foto asli (tambahkan properti `image: "assets/galeri/foto1.jpg"` dan sesuaikan sedikit kode render di `initGaleriPage()` untuk menampilkan `<img>` bila `image` terisi).
- **Teks Profil (visi, misi, deskripsi prodi)** → edit langsung di `profil.html`.
- **Warna & font** → semua diatur lewat variabel di bagian atas `css/style.css` (`:root { --ink, --amber, --teal, ... }`).

## 3. Supaya bisa diakses banyak orang (hosting gratis)

Website ini adalah situs statis (HTML/CSS/JS biasa) sehingga bisa langsung dihosting gratis. Rekomendasi paling mudah:

### Opsi A — GitHub Pages (gratis, cocok untuk mahasiswa)
1. Buat akun di [github.com](https://github.com) jika belum punya.
2. Buat repository baru, misalnya `matematika-2026`.
3. Upload seluruh isi folder `prodi-matematika-2026` ke repository tersebut (bisa lewat GitHub Desktop, atau drag-and-drop di web GitHub).
4. Buka **Settings → Pages** pada repository, pilih branch `main` dan folder `/root`, lalu **Save**.
5. Setelah beberapa menit, website bisa diakses di `https://<username-github>.github.io/matematika-2026/`.

### Opsi B — Netlify (drag & drop, tanpa akun GitHub)
1. Buka [app.netlify.com/drop](https://app.netlify.com/drop).
2. Drag folder `prodi-matematika-2026` ke halaman tersebut.
3. Netlify otomatis memberi link publik seperti `https://nama-acak.netlify.app`.
4. Bisa daftar akun gratis untuk mengganti nama subdomain dan update website kapan saja.

### Opsi C — Vercel
Mirip Netlify: hubungkan repository GitHub ke [vercel.com](https://vercel.com), lalu deploy otomatis setiap kali ada perubahan.

Semua opsi di atas gratis dan cukup untuk website angkatan skala kecil–menengah.

## Catatan
Semua nama anggota, foto, dan teks profil dalam file ini masih **contoh/placeholder** — pastikan diganti dengan data asli sebelum website dipublikasikan.
