Sebelumnya kita membuat Login_Form dengan CodeIgniter, sekarang kita lanjutkan untuk membuat halaman User yang didalamnya memuat CRUD yaitu Create, Read, Update, dan Delete. Kita akan menggunakan database yang sebelumnya sudah dibuat. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.


**1. Fungsi untuk menampilkan Data**

Membuat fungsi untuk menampilkan data. Membuat fungsi untuk menampilkan data yang ada di database. Kita buka model **M_user** kemudian tambahkan fungsi **get_user** berikut.

![M_user](https://user-images.githubusercontent.com/62317647/87675700-e8f12000-c7a1-11ea-835d-845aee90b577.PNG)

**2. Membuat Controller User**

Selanjutnya buat controller untuk menampilkan view, buat dengan nama **User**, kemudian tambahkan kodenya

![user](https://user-images.githubusercontent.com/62317647/87676650-0ffc2180-c7a3-11ea-843d-9a588e8a9e6a.PNG)

**3. Membuat Halaman User View**

Lalu membuat halaman untuk menampilkan datanya, di folder **Views** buatlah file dengan nama **user_views** tambahkan kodenya

![user view 1](https://user-images.githubusercontent.com/62317647/87677312-d11a9b80-c7a3-11ea-8912-9648f8d6ff02.PNG)

![user view 2](https://user-images.githubusercontent.com/62317647/87677325-d4158c00-c7a3-11ea-9a27-461d26e65928.PNG)

Kode diatas menggunakan Framework **Bootstrap** untuk menyusun halaman, lalu disitu sudah menambahkan button **tambah data**, **edit**, **log out** dan **delete**. Kemudian kita menambahkan fungsi pada kode javascript untuk memunculkan dialog konfirmasi apabila menekan button hapus.

**kemudian pada kode ini.**

![image](https://user-images.githubusercontent.com/62317647/87678801-93b70d80-c7a5-11ea-8557-4cadcf78807a.png)

Fungsi **Hapus Data** dengan parameter id yang akan dikirim ke dalam button delete. Jika button delete di klik maka akan muncul dialog konfirmasi.

**4. Membuat Halaman Tambah Data**

Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Oke tambahkan kode berikut ini.

![tambah data 1](https://user-images.githubusercontent.com/62317647/87679933-ff4daa80-c7a6-11ea-8d78-cea384dc1343.PNG)
![tambah data 2](https://user-images.githubusercontent.com/62317647/87679939-01176e00-c7a7-11ea-8b3d-7ff6810d67bd.PNG)

Perhatikan atribut Form **action="/user/save"** **method"POST"** yang artinya ketika tombol save di klik maka akan diarahkan dengan controller **user** dan memanggil fungsi **save** yang akan kita buat nanti dan juga menggunakan method **POST** untuk mengirim data.

**5. Membuat Halaman Edit Data**

Sama seperti sebelumnya kita buat file di dalam folder **Views** untuk menampilkan view edit data, tambahkan kode berikut ini.

![edit data 1](https://user-images.githubusercontent.com/62317647/87680507-b8ac8000-c7a7-11ea-9d06-09c77f02895d.PNG)
![edit data 2](https://user-images.githubusercontent.com/62317647/87680556-c3ffab80-c7a7-11ea-9d6c-ec728fe8b579.PNG)

Terdapat atribut **action="/user/updateData"** **method="POST"** pada formnya yang mengarah ke controller **user** dan fungsi **update Data** yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method **POST**.

**6. Membuat fungsi pada data pada model**





