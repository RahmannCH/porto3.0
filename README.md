<p align="center">
  <img src="assets/readme/hero-stickers.png" alt="Hero PortoRawman dengan stiker interaktif di atas tipografi nama raksasa" width="100%" />
</p>

<h1 align="center">PortoRawman</h1>

<p align="center">
  <strong>Portfolio interaktif Muhammad Nur Rahman, mahasiswa S1 Ilmu Komputer ULM.</strong><br>
  <em>Stiker fisika di atas huruf nama, kartu ID 3D berayun, maskot otonom, terminal CLI, dan studi kasus proyek dalam satu halaman statis tanpa framework.</em>
</p>

<p align="center">
  <a href="https://porto-rawman.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

PortoRawman adalah portfolio utama Rahman CH, dibangun sebagai situs statis HTML, CSS, dan JavaScript vanilla. Interaksinya bukan dekorasi tempelan: stiker hero memakai solver fisika 2D kustom dengan kontur huruf sebagai medan, kartu ID memakai dinamika pendulum polar yang diproyeksikan ke transformasi 3D CSS, dan maskot berkeliaran dengan perilaku otonom serta pelacakan tatapan.

Demo publik berjalan di [porto-rawman.vercel.app](https://porto-rawman.vercel.app/).

## Visualisasi

![Kartu ID 3D berayun pada tali lanyard](assets/readme/id-card-swing.png)

Kartu identitas gantung dengan ayunan pendulum dan pin hiu enamel.

![Maskot PortoRawman pada mode gelap](assets/readme/mascot-dark.png)

Maskot otonom yang beradaptasi dengan tema terang dan gelap.

![Terminal CLI RahmanOS](assets/readme/cli-drawer.png)

Laci terminal pengembang, dibuka dengan tombol backtick atau tombol di footer.

![Hero PortoRawman mode gelap dengan tipografi nama dan stiker](docs/readme/01-hero-dark.svg)

Hero mode gelap sebagai kesan pertama.

![Kartu proyek Zadify dan CodeChrome pada PortoRawman](docs/readme/02-projects.svg)

Proyek unggulan Zadify dan CodeChrome, dengan tautan demo dan repo pada kartu Zadify.

![Dialog studi kasus Zadify](docs/readme/03-case-study-zadify.svg)

Studi kasus membuka ringkasan arsitektur proyek.

![Bagian kemampuan PortoRawman](docs/readme/04-skills.svg)

Kemampuan ditampilkan sebagai bagian portfolio.

![Galeri tumpukan kartu dokumentasi kegiatan](docs/readme/05-journey.svg)

Dokumentasi kegiatan berbentuk tumpukan kartu di bagian perjalanan.

![Terminal RahmanOS menampilkan perintah help](docs/readme/06-terminal-help.svg)

Terminal CLI dengan perintah help.

## Fitur Utama

### 1. Stiker Fisika di Atas Huruf

- Solver rigid-body 2D kustom tanpa library fisika eksternal.
- Batas atas teks nama raksasa menjadi kontur medan dengan puncak dan lembah huruf.
- Stiker bisa ditarik dan dilempar mengikuti momentum kursor, lalu berhenti sendiri saat kecepatannya cukup kecil.
- Tombol Home meratakan stiker kembali ke alas nama.

### 2. Kartu ID 3D Berayun

- Simulasi pendulum polar teredam dua derajat kebebasan untuk tali elastis.
- Sudut ayunan diproyeksikan ke rotasi 3D CSS.
- Tombol panah mengayunkan dan menarik kartu dari keyboard.
- Lanyard disembunyikan pada layar sempit agar tidak menutupi teks.

### 3. Maskot Otonom

- Maskot berjalan di lantai platform, menatap kursor, dan menampilkan dialog serta reaksi.
- Warna tubuh beradaptasi dengan tema terang dan gelap.
- Klik maskot untuk menyapa, atau ketik perintah `pet` di terminal.

### 4. Terminal CLI RahmanOS

- Dibuka dengan tombol backtick, ditutup dengan Escape.
- Perintah yang tersedia antara lain `help`, `whoami`, `projects`, `skills`, `theme`, `contact`, `print`, `pet`, `clear`, dan `exit`.
- Riwayat perintah ditelusuri dengan tombol panah atas dan bawah.

### 5. Proyek, Studi Kasus, dan Galeri Kegiatan

- Kartu proyek unggulan, termasuk Zadify, CodeChrome, Game-Farm-2.0, dan VirtualPet TeKom, masing masing dengan tautan demo atau repo.
- Dialog studi kasus membuka ringkasan arsitektur proyek yang dipilih.
- Galeri dokumentasi kegiatan berbentuk tumpukan kartu yang digeser dengan drag atau tombol panah.

### 6. Tema Terang dan Gelap

- Toggle tema mengganti palet off-white teal navy ke navy cyan.
- Perintah terminal `theme light`, `theme dark`, dan `theme toggle` melakukan hal yang sama dari keyboard.

## Cara Memakai

1. Buka [porto-rawman.vercel.app](https://porto-rawman.vercel.app/).
2. Tarik dan lempar stiker di hero, atau tekan Home untuk meratakannya.
3. Ayunkan kartu ID dengan drag atau tombol panah.
4. Gulir ke bagian proyek, lalu klik kartu untuk membuka studi kasusnya.
5. Tekan backtick untuk membuka terminal dan ketik `help`.
6. Ganti tema terang atau gelap dari toggle navigasi.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Markup | HTML semantik | Struktur halaman dan dialog |
| Styling | CSS kustom | Design token, lanyard 3D, maskot, galeri, lembar cetak |
| Logika | JavaScript vanilla | Fisika stiker, pendulum, maskot, CLI, interaksi |
| Snapshot | SnapDOM | Dependensi tangkapan DOM pada package.json |
| Pengujian | Playwright | Uji end-to-end pada scripts/smoke.spec.js |
| Deployment | Vercel | Hosting demo publik |

Tidak ada framework front-end dan tidak ada build step untuk halaman utamanya.

## Arsitektur

```text
index.html
  -> css/ untuk token desain, komponen interaktif, scrollcraft, dan cetak
  -> js/main.js untuk fisika stiker, pendulum kartu, maskot, dan CLI
  -> js/scrollcraft.js untuk interaksi berbasis gulir
  -> assets/ untuk pratinjau proyek, foto, logo, dan aset README
  -> scripts/ untuk server lokal dan uji Playwright
```

## Struktur Direktori

Struktur berikut cocok dengan root dan folder yang diaudit pada 26 Desember 2026:

```text
porto3.0/
├── index.html            # Halaman portfolio utama
├── 404.html              # Halaman tidak ditemukan
├── assets/               # Pratinjau proyek, foto, logo, font
│   └── readme/           # Delapan tangkapan layar dokumentasi README
├── css/                  # Token desain, komponen, scrollcraft, cetak
├── js/                   # Engine interaksi dan SnapDOM
├── scripts/
│   ├── serve.mjs         # Server pengembangan lokal statis
│   ├── smoke.spec.js     # Uji end-to-end Playwright
│   └── test-3d-card.spec.js
├── package.json          # Script dan dependensi
├── playwright.config.mjs # Konfigurasi Playwright
└── README.md
```

## Menjalankan Lokal

### Prasyarat

- Node.js dan npm.

### Instalasi

```bash
git clone https://github.com/RahmannCH/porto3.0.git
cd porto3.0
npm install
npm run dev
```

Server lokal berjalan lewat `scripts/serve.mjs`. Buka alamat yang ditampilkan terminal di browser.

### Test

```bash
npm run test:e2e
```

Perintah itu menjalankan Playwright. Jumlah dan hasil test terbaru tidak diklaim di README ini karena belum dijalankan ulang pada audit terakhir, lihat bagian status.

Tidak membutuhkan environment variable.

## Status dan Batasan

- Demo publik berjalan di Vercel pada domain porto-rawman.vercel.app. Tautan GitHub Pages pada README lama tidak dipakai lagi sebagai pintu demo utama.
- File `scripts/smoke.spec.js` memuat 66 deklarasi `test(` pada audit 26 Desember 2026. Angka 70 dari 70 lulus pada README lama tidak dipertahankan karena belum ada hasil jalan terbaru yang membuktikannya.
- Klaim kepatuhan WCAG 2.2 AA pada README lama tidak dipertahankan. Aksesibilitas perlu diaudit ulang dengan alat dan pembaca layar sebelum diklaim.
- Interaksi suara, unduhan CV, dan sebagian gestur belum teruji ulang pada perangkat nyata dalam audit ini.
- Foto dan aset personal pada situs adalah bagian dari portfolio pemiliknya. Jangan memakai ulang aset tersebut di luar konteks repo ini tanpa izin.

## Lisensi

Kode PortoRawman dirilis dengan [Lisensi MIT](LICENSE). Foto, logo institusi, dan aset personal pihak lain tidak tercakup lisensi tersebut.

## Penutup

Dibuat oleh [Rahman CH](https://github.com/RahmannCH).
