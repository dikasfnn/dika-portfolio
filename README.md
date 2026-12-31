# Dika's Portofolio

Website portofolio Muhammad Zakaria Andika Sofyan, mahasiswa arsitektur UPI di Bandung. Isinya peta kota 3D dengan delapan proyek arsitektur, 15 poster, 14 gambar tangan, serta karya video dan editing.

Website ini statis: tidak perlu dipasang atau dibangun. Halamannya satu berkas `index.html`, dan gambarnya ada di folder-folder di sebelahnya.

## Mengunggah ke GitHub

Jumlah berkas lebih dari 300, sedangkan unggah lewat browser dibatasi 100 berkas sekali unggah. Karena itu, cara termudah adalah memakai GitHub Desktop.

1. Pasang GitHub Desktop dari https://desktop.github.com, lalu masuk dengan akun GitHub.
2. Pilih **File > New repository**. Isi nama `dika-portofolio`, lalu tekan **Create repository**.
3. Pilih **Repository > Show in Explorer** (di Mac: **Show in Finder**). Salin semua isi folder ini ke sana, termasuk `index.html`.
4. Kembali ke GitHub Desktop. Tulis "Versi pertama" di kotak Summary, lalu tekan **Commit to main**.
5. Tekan **Publish repository**. Hilangkan centang **Keep this code private**, karena GitHub Pages pada akun gratis hanya berjalan di repositori publik.

## Menayangkan dengan GitHub Pages

1. Buka repositorinya di github.com, lalu pilih **Settings > Pages**.
2. Pada **Source**, pilih **Deploy from a branch**.
3. Pilih cabang **main** dan folder **/ (root)**, lalu tekan **Save**.
4. Tunggu beberapa menit. Alamatnya menjadi `https://NAMA-AKUN.github.io/dika-portofolio/`.

`index.html` harus berada langsung di folder utama repositori, bukan di dalam folder lain.

## Mencoba di komputer sendiri

Jangan membuka `index.html` dengan klik dua kali, karena browser membatasi pembacaan gambar dari berkas lokal. Jalankan server kecil dari folder ini:

```
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Isi folder

| Folder | Isi |
|---|---|
| `br/` | Bangunan dan pohon di halaman depan |
| `gambar/`, `render/` | Rumah Pondok Hijau |
| `ic/` | Innovation Center |
| `as/` | Asrama Mahasiswa |
| `ra/` | Rumah Antara |
| `pg/` | Panggok Hub |
| `jg/` | Jagongan |
| `kt/` | Home Office Katumiri |
| `nk/` | Niskala Citepus |
| `poster/` | Poster; berkas berakhiran `-k` adalah versi kecil |
| `sketch/` | Gambar tangan |
| `vid/` | Cuplikan video dan gambar toko preset |
| `bk/`, `buku/`, `sampul/` | Isi dan sampul buku proyek |
| `lokasi/` | Peta lokasi tiap proyek |
| `logo/`, `diri/` | Logo aplikasi dan foto diri |

## Yang dimuat dari internet

- three.js 0.149.0 dari cdn.jsdelivr.net
- Huruf Archivo dan Plus Jakarta Sans dari Google Fonts

## Hak cipta

Semua karya dan gambar di repositori ini milik Muhammad Zakaria Andika Sofyan dan timnya untuk karya kelompok. Mohon tidak dipakai ulang tanpa izin.
