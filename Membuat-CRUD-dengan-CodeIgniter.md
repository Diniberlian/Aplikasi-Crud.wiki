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

buka model yang sudah kita buat tadi yaitu **M_user**, kemudian disini kita akan membuat fungsi **saveUser** untuk menyimpan data user. Kita menggunakan query builder CI 4 seperti berikut, tambahkan kode ini.

![save user](https://user-images.githubusercontent.com/62317647/87685062-2909d000-c7ad-11ea-98b3-30af182d56c7.PNG)

7. Membuat fungsi untuk menghapus data pada model

Masih di dalam model **M_user** tambahkan fungsi untuk menghapus data berikut.

![delete user](https://user-images.githubusercontent.com/62317647/87685217-56ef1480-c7ad-11ea-9aa1-944eeca6f819.PNG)

8. Membuat fungsi untuk update

Tambahkan satu fungsi lagi di **M_user** untuk melakukan update data

![update user](https://user-images.githubusercontent.com/62317647/87685365-8140d200-c7ad-11ea-9e8e-049764840121.PNG)

9. Membuat fungsi tambah data 

Masuk kedalam controller **user** kemudian tambahkan fungsi berikut 

![user tambah data](https://user-images.githubusercontent.com/62317647/87685597-c7963100-c7ad-11ea-8fe1-b9bbe184673a.PNG)

Pada fungsi diatas kita arahkan dulu ke halaman view tambah data, kemudian apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi **saveUser** untuk menyimpan datanya ke database.

10. Membuat fungsi Delete

Masih di dalam controller, kita buat fungsi **delete** untuk menghapus data apabila tombol delete di klik pada halaman user yang tadi sudah kita arahkan.

![g](https://user-images.githubusercontent.com/62317647/87686567-d6311800-c7ae-11ea-81f2-d5371c9adbdb.PNG)

11. Membuat fungsi edit dan update data

Kemudian kita buat fungsi lagi di dalam controller **user** untuk edit dan hapus data, tambahkan kode berikut.

![image](https://user-images.githubusercontent.com/62317647/87686830-2f00b080-c7af-11ea-93c6-08bda239e2ef.png)

Ketika tombol **edit** di klik pada halaman **user** maka akan mengarah ke halaman edit user dengan membawa parameter id, kemudian setelah data di update akan redirect kembali ke halaman user

12. Redirect dari login ke user

Terakhir kita akan redirect ke halaman user apabila berhasil login, kita hanya tinggal mengganti viewnya saja ketika login berhasil.

![image](https://user-images.githubusercontent.com/62317647/87687551-11801680-c7b0-11ea-97d1-9d2467d125c2.png)

**H A S I L**

Login terlebih dahulu :

![image](https://user-images.githubusercontent.com/62317647/87690160-4772ca00-c7b3-11ea-9ce6-03adc0cb24d8.png)

Tampilan halaman user ketika berhasil login dan menampilkan data user :

![tampilan](https://user-images.githubusercontent.com/62317647/87690275-70935a80-c7b3-11ea-92ce-3a5a0f857146.PNG)

Klik tombol tambah data, akan mengarah ke halaman untuk menambah data user:

![tampilan tambah data](https://user-images.githubusercontent.com/62317647/87690422-a46e8000-c7b3-11ea-93e4-dba7d7bfe255.PNG)

Kembali ke halaman user setelah tombol save di klik data akan masuk :

![tuhkannambah](https://user-images.githubusercontent.com/62317647/87690640-e697c180-c7b3-11ea-9505-00d4d2e12a51.PNG)

Menampilkan dialog konfirmasi ketika tombol delete di klik untuk menghapus data :

![konfirmasi delete](https://user-images.githubusercontent.com/62317647/87690708-fb745500-c7b3-11ea-9280-5afc6cb349a0.PNG)

Menampilkan halaman edit data ketika tombol edit di klik dan melakukan edit data pada form :

![tampilan edit data](https://user-images.githubusercontent.com/62317647/87690892-2fe81100-c7b4-11ea-9121-6a139e137a30.PNG)

Tampilan ketika berhasil di edit :

![tuhkannambah 2](https://user-images.githubusercontent.com/62317647/87691014-5017d000-c7b4-11ea-9240-e8b3127d794a.PNG)






