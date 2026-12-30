# CV. Sembilan Cipta Raya (SCR)

Website portofolio SCR, spesialis marka jalan dan keselamatan lalu lintas.

## Cara menerbitkan website melalui GitHub Pages

### 1. Buat repository

1. Masuk ke [GitHub](https://github.com/) dan buat repository baru dengan tombol **New repository**.
2. Isi nama repository, misalnya `scr-portfolio`.
3. Pilih **Public** agar website dapat diakses publik.
4. Klik **Create repository**.

### 2. Upload file website

1. Di repository yang baru dibuat, pilih **Add file → Upload files**.
2. Buka folder `SCR-website-ready` di komputer.
3. Upload **isi folder tersebut**: `index.html`, `README.md`, dan folder `assets` beserta seluruh isinya.
4. Pastikan `index.html` berada langsung di halaman utama repository. Jangan upload folder pembungkus `SCR-website-ready` sebagai satu-satunya folder di repository.
5. Isi pesan commit, misalnya `Upload website SCR`, lalu pilih **Commit changes**.

Struktur repository harus seperti ini:

```text
scr-portfolio/
├── index.html
├── README.md
└── assets/
    ├── scr-logo.png
    └── portfolio/
        └── foto-foto-proyek.jpeg
```

### 3. Aktifkan GitHub Pages

1. Buka tab **Settings** pada repository.
2. Di menu samping, pilih **Pages**.
3. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih branch `main` dan folder `/(root)`, lalu klik **Save**.
5. Tunggu beberapa menit. Muat ulang halaman **Settings → Pages** sampai GitHub menampilkan alamat website.

Alamat website biasanya berbentuk `https://NAMA-AKUN.github.io/NAMA-REPOSITORY/`.

## Isi website

- `index.html` — halaman utama website.
- `assets/scr-logo.png` — logo SCR.
- `assets/portfolio/` — foto hasil pekerjaan.

Jangan mengubah nama atau lokasi file aset kecuali path-nya juga diperbarui di `index.html`.

## Catatan

Website ini statis, jadi tidak membutuhkan proses build atau instalasi package. Tailwind CSS, Google Fonts, dan peta Google Maps dimuat dari layanan eksternal; koneksi internet diperlukan agar semuanya tampil dengan baik.
