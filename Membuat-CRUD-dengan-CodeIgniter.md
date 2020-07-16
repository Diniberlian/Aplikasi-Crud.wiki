Sebelumnya kita membuat Login-Form dengan CodeIgniter, sekarang kita lanjutkan untuk membuat halaman User yang didalamnya memuat CRUD yaitu Create, Read, Update, dan Delete. Kita akan menggunakan database yang sebelumnya sudah dibuat. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

MEMBUAT HALAMAN USER CRUD

##  **1. Fungsi untuk menampilkan Data**
Membuat fungsi untuk menampilkan data. Membuat fungsi untuk menampilkan data yang ada di database. Kita buka model **M_user** kemudian tambahkan fungsi **get_user** berikut.

![M_user](https://user-images.githubusercontent.com/62317647/87675700-e8f12000-c7a1-11ea-835d-845aee90b577.PNG)

## **2. Membuat Controller User**
Selanjutnya, buat controller untuk menampilkan view, buat dengan nama **User**, kemudian tambahkan kodenya



