# newsia-web

Newsia: REST API portal berita Indonesia berbasis Laravel 8 dengan autentikasi token Laravel Sanctum. Walau namanya `newsia-web`, isi repo ini adalah API; halaman web hanya `welcome` bawaan Laravel.

## Endpoint

Didefinisikan di `routes/api.php`:

| Metode | Endpoint | Token | Fungsi |
|---|---|---|---|
| POST | `/api/register` | tidak | Registrasi pengguna |
| POST | `/api/login` | tidak | Login, mengembalikan token bearer |
| GET | `/api/profile` | ya | Profil pengguna yang login |
| GET | `/api/user` | ya | Data pengguna yang login |
| POST | `/api/logout` | ya | Logout |
| resource | `/api/berita` | ya | Daftar, tambah, lihat, ubah, hapus berita |

## Stack

- PHP 7.3 atau 8.0, Laravel 8, Laravel Sanctum, `fruitcake/laravel-cors`
- MySQL. Skema bisa dibuat dengan migrasi Laravel atau diimpor dari `db_newsia.sql` di akar repo.

## Menjalankan

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate        # atau impor db_newsia.sql
php artisan serve
```

## Tangkapan layar

Registrasi:

![Registrasi](https://i.imgur.com/PqMB4Ou.png)

Login, mendapatkan token bearer:

![Login](https://i.imgur.com/dgwVF08.png)

Profil dengan access token:

![Profil](https://i.imgur.com/pSJYt7j.png)

Menambah berita:

![Tambah berita](https://i.imgur.com/LTPB5lJ.png)

Mengambil data berita:

![Ambil berita](https://i.imgur.com/Ex3fUn6.png)

Mencari berita tertentu:

![Cari berita](https://i.imgur.com/B2OoEzZ.png)

Mengubah berita:

![Ubah berita](https://i.imgur.com/eDIxfHD.png)

Menghapus berita:

![Hapus berita](https://i.imgur.com/6rE9dTT.png)

Logout:

![Logout](https://i.imgur.com/DmfQxKf.png)

## Lisensi

Kerangka Laravel berlisensi [MIT](https://opensource.org/licenses/MIT).

Sebelumnya bernama `1818046_newsia`.
