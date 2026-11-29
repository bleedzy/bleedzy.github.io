<div align="center">

# Portofolio Firsta Adi Widjaya

Situs portofolio pribadi sebagai Mahasiswa Informatika dan Software Developer.
Berisi profil, perjalanan pendidikan, keahlian, serta proyek aplikasi web yang pernah saya bangun.

[![Live Site](https://img.shields.io/badge/Live%20Site-bleedzy.github.io-0d6efd?style=for-the-badge&logo=githubpages&logoColor=white)](https://bleedzy.github.io/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap%205.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white)

<img src="images/preview.png" alt="Pratinjau halaman utama portofolio" width="860">

</div>

---

## Tentang Situs

Situs satu halaman (*single page*) yang dibuat dengan HTML, CSS, dan Bootstrap 5 tanpa framework tambahan.
Seluruh konten statis sehingga ringan dan bisa langsung di-*host* di GitHub Pages.

### Bagian pada situs

| Bagian | Isi |
|---|---|
| **Profile** | Foto, nama, peran, dan ringkasan singkat tentang saya |
| **Journey** | Linimasa pendidikan dan pengalaman: S1 Informatika, PKL, dan SMK |
| **Skills** | Keahlian dan *tools* dalam bentuk badge |
| **Project** | Kartu proyek dengan jendela detail (latar belakang, solusi, fitur utama, teknologi, dan tautan GitHub) |
| **Contact** | Tautan ke GitHub dan email |

### Fitur

- Desain responsif untuk desktop, tablet, dan ponsel
- Navigasi dengan *scrollspy* yang menandai bagian aktif
- Jendela detail proyek (Bootstrap Modal) yang diisi secara dinamis dari satu objek JavaScript
- Tombol **Live Demo** otomatis disembunyikan bila sebuah proyek belum punya URL demo
- Tipografi memakai Poppins dan ikon dari Bootstrap Icons

---

## Proyek yang Ditampilkan

| | Proyek | Deskripsi | Teknologi |
|---|---|---|---|
| <img src="images/perpustakaan.png" width="140"> | [**Perpustakaan Digital**](https://github.com/bleedzy/Perpustakaan-Digital) | Sistem informasi perpustakaan dengan registrasi anggota, tiga level akses (admin, petugas, peminjam), katalog buku dan kategori, koleksi pribadi, serta peminjaman multi-buku. | CodeIgniter 3, MySQL, Bootstrap |
| <img src="images/kasir.png" width="140"> | [**Aplikasi Kasir**](https://github.com/bleedzy/Kasir) | Aplikasi *Point of Sale* dengan manajemen produk dan stok, data pelanggan, transaksi penjualan, rincian nota, dan ringkasan omzet harian serta bulanan. | CodeIgniter 3, MySQL, Bootstrap |
| <img src="images/kasbuku.png" width="140"> | [**Kas Buku**](https://github.com/bleedzy/Kas-Buku) | Pembukuan kas dengan pencatatan pemasukan dan pengeluaran, ringkasan saldo akhir, serta cetak laporan per rentang tanggal yang bisa disimpan sebagai PDF. | CodeIgniter 3, MySQL, Bootstrap, Simple-DataTables |
| <img src="images/cms.png" width="140"> | [**Content Management System**](https://github.com/bleedzy/content-management-system) | Portal berita dan konten dengan hak akses Admin dan Kontributor untuk mengelola artikel, kategori, galeri, carousel, dan kotak saran. | CodeIgniter 3, MySQL, Bootstrap |
| <img src="images/jimpitan.png" width="140"> | [**Sistem Pencatatan Jimpitan**](https://github.com/bleedzy/Jimpitan) | Pencatatan status jimpitan harian tiap warga beserta nama pengambil, dengan rekap bulanan dan total uang harian yang dihitung otomatis. | CodeIgniter 3, MySQL, Skydash UI |

Semua repositori proyek ada di [github.com/bleedzy](https://github.com/bleedzy?tab=repositories).

---

## Teknologi yang Digunakan

- **HTML5** dan **CSS3** untuk struktur dan gaya kustom (`style.css`)
- **Bootstrap 5.3.2** untuk *layout*, komponen, dan responsivitas
- **Bootstrap Icons 1.11.1** untuk ikon
- **Google Fonts (Poppins)** untuk tipografi
- **JavaScript** murni (*vanilla*) untuk jendela detail proyek
- **GitHub Pages** untuk *hosting*

Bootstrap, Bootstrap Icons, dan Poppins dimuat lewat CDN, jadi dibutuhkan koneksi internet saat membuka situs.

---

## Struktur Folder

```text
bleedzy.github.io/
├── index.html      # Seluruh halaman, termasuk data proyek (objek projectDetails)
├── style.css       # Gaya kustom
├── images/
│   ├── user.jpeg       # Foto profil
│   ├── perpustakaan.png
│   ├── kasir.png
│   ├── kasbuku.png
│   ├── cms.png
│   ├── jimpitan.png
│   └── preview.png     # Pratinjau untuk README
└── README.md
```

---

## Menjalankan Secara Lokal

Tidak ada proses *build*. Cukup salin repositori dan buka di peramban.

```bash
git clone https://github.com/bleedzy/bleedzy.github.io.git
cd bleedzy.github.io
```

Buka `index.html` langsung di peramban, atau jalankan server lokal:

```bash
# Python 3
python -m http.server 8000
# lalu buka http://localhost:8000
```

---

## Menambah atau Mengubah Proyek

1. Salin salah satu kartu proyek di bagian `#project` pada `index.html`, lalu ganti gambar, judul, deskripsi singkat, dan badge teknologinya.
2. Pastikan atribut `onclick="openProjectModal('kunci-proyek')"` memakai kunci yang baru.
3. Tambahkan entri dengan kunci yang sama pada objek `projectDetails` di tag `<script>` di bagian bawah `index.html`:

```js
kunciproyek: {
    category: "Jenis Aplikasi",
    title: "Nama Proyek",
    image: "images/nama-gambar.png",
    problem: "Masalah yang ingin diselesaikan.",
    solution: "Solusi yang dibangun.",
    features: ["Fitur 1", "Fitur 2", "Fitur 3"],
    tech: ["CodeIgniter 3", "MySQL", "Bootstrap"],
    githubUrl: "https://github.com/bleedzy/nama-repo",
    demoUrl: "" // kosongkan bila belum ada demo
}
```

Gambar kartu sebaiknya berukuran 1200×720 piksel (rasio 5:3) agar tampil proporsional.

---

## Deployment

Situs di-*deploy* dengan GitHub Pages dari cabang utama repositori ini:

1. Buka **Settings** lalu **Pages** pada repositori.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih cabang `main` dengan folder `/ (root)`, lalu simpan.

Alamat situs: **https://bleedzy.github.io/**

---

## Kontak

- GitHub: [@bleedzy](https://github.com/bleedzy)
- Email: [firstaadiwidjaya@gmail.com](mailto:firstaadiwidjaya@gmail.com)

---

<div align="center">

© 2026 Firsta Adi Widjaya

</div>
