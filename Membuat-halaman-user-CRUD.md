Kita akan mulai dengan membuat fungsi untuk memanggil data dari database, data ini digunakan pada tampilan setelah login. Pertama, buka model `UserModel` yang kita buat sebelumnya ([Form Login CodeIgniter](https://github.com/amelianovita/Form-Login-CodeIgniter/wiki/Form-Login-CodeIgniter)) kemudian tambahkan fungsi `get_user` 

```php
public function get_user($id = false)
    {
        if ($id === false) {
            return $this->findAll();
        }

        return $this->getWhere(['user_id' => $id]);
    }
```

Selanjutnya kita menambahkan pada controller user untuk menampilkan viewnya dan menampilkan data dari database tadi. Ubahlah kodenya menjadi seperti berikut ini,

```php
<?php namespace App\Controllers;
use CodeIgniter\Controller;
use App\Models\UserModel;

class User extends BaseController
{
   public function index()
   {
      if (session()->get('user_nama') == '') {
         session()->setFlashdata('gagal', 'Anda belum login');
         return redirect()->to(base_url('login'));
      }

      $model = new UserModel();
      $data['user'] = $model->get_user();

      return view('user_view', $data);
   }
   public function tambahdata()
   {
      echo view('view_tambah_data');
   }
```

Setelah itu, kita mengubah halaman untuk memuat sistem CRUD dan basisdata, dengan mengubah kode menjadi seperti berikut,

```html
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384 9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>

   <script>
      $(function() {
         $('#save').click(function() {
            $('#myForm').submit()
            $('#tambahdata').modal('hide')
         })
      })
   </script>

    <title>Wellcome!!</title>
  </head>
  <body>
    
<div class="jumbotron">
  <h1 class="display-4">Hello, <?= session()->get('user_nama');?>!</h1>
  <p class="lead">Selamat datang kembali di DataBase</p>
  <hr class="my-4">
  <p> Disini kamu dapat merubah, menghapus ataupun menambahkan id, nama, dan email yang digunakan.<br>
  Begitulah deskripsi singkat dari kami, dan perhatikan tentang apa yang kamu ubah tambah ataupun 
  delete karena belum ada fitur undo </p> 
 
</div>
<a style="float:right; "class="btn btn-primary btn-lg mr-5 mb-10" href="/user/tambahdata" role="button">Tambah Data</a>
<br><br><br>
<!--<h2 class="tabel mb-5" style="text-align:center;"> Tabel Data </h2>-->
<div class="tabel">
  <table class="table table-striped table-dark">
  <thead>
    <tr>
      <th scope="col">ID</th>
      <th scope="col">Nama</th>
      <th scope="col">Email</th>
      <th scope="col">Tindakan</th>
    </tr>
  </thead>
  <tbody>
  <?php foreach ($user as $row) : ?>
               <tr>
                  <td><?= $row['user_id']; ?></td>
                  <td><?= $row['user_nama']; ?></td>
                  <td><?= $row['user_email']; ?></td>
                  <td>
                     <a class="btn btn-success" href="/user/edit/<?= $row['user_id']; ?>" role="button">Edit</a>
                     <a class="btn btn-danger text-white" onclick="hapusData(<?= $row['user_id']; ?>)" role="button">Delete</a>
                  </td>
               </tr>
            <?php endforeach; ?>
  </tbody>
</table>
</div>
<div class="card col-md-7 text-white bg-dark mb-3 ml-4">
  <div class="card-header">
    Note:
  </div>
  <div class="card-body">
    <blockquote class="blockquote mb-0">
      <p>ID tidak dapat di edit dan saat penambahan data ID bersifat wajib</p>
      <footer class="blockquote-footer text-white">Catatan<cite title="Source Title">Pengembang</cite></footer>
    </blockquote>
  </div>
</div>
<br>

<a style="float:right; "class="btn btn-primary btn-lg mr-5 mb-10" href="<?= base_url('login/logout');?>" role="button">Logout</a>
<br><br>
<p> </p>

<script>
      function hapusData(id) {
         message = confirm('are sure want to delete this data ?')

         if (message) {
            window.location.href = ("<?= base_url('user/delete'); ?>") + "/" + id
         } else return false
      }
   </script>

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
  </body>
</html>
```

Kode tersebut dibuat dengan kerangka bootstrap dan memuat 4 macam button, yaitu tambah data, edit, hapus, dan logout. Masing masing telah ditambahkan arah untuk menuju fungsi di controller masing masing. Tambah data akan mengarahkan ke fungsi `tambahdata` pada controller user. Edit mengarah ke fungsi `edit` di controller user dan logout yang mengarah ke fungsi `logout` pada controller login. Serta Hapus mengarah ke fungsi pada javascript dengan kode `onclick="hapusData(<?= $row['user_id']; ?>)"` ke kode script dibawah ini,

```javascript
<script>
      function hapusData(id) {
         message = confirm('are sure want to delete this data ?')

         if (message) {
            window.location.href = ("<?= base_url('user/delete'); ?>") + "/" + id
         } else return false
      }
   </script>
```

Untuk memunculkan alert Ketika button delete di klik dan jika OK di klik maka akan mengarah ke controller  user fungsi  delete dan membawa parameter id sesuai data yang di pilih. 

Selanjutnya adalah membuat view untuk menampilkan form tambah data, disini kita juga akan menggunakan bootstrap. Oke tambahkan kode berikut ini.

```html
<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

    <!-- Bootstrap CSS -->
    <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

    <title>Login</title>
  </head>
  <body>
      <div class="container">
          <div class="row">
              <div class="col-md-4 mx-auto pt-5">
              <h2>Tambah data</h1><br>
              <form method="POST" action="/user/save">
              <div class="form-group">
                    <label for="id">ID User</label>
                    <input type="text" name="user_id" class="form-control"  placeholder ="ID User"required>
                </div>
                <div class="form-group">
                    <label for="nama">Nama</label>
                    <input type="text" name="user_nama" class="form-control" placeholder ="Nama">
                </div>
                <div class="form-group">
                    <label for="email">Email address</label>
                    <input type="email" name ="user_email" class="form-control" aria-describedby="emailHelp"placeholder ="Email">
                </div>
                <button type="submit" class="btn btn-primary">Save</button>
                </form>
            </div>
          </div>
      </div>
  

    <!-- Optional JavaScript -->
    <!-- jQuery first, then Popper.js, then Bootstrap JS -->
    <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
  </body>
</html>
```

ID digunakan sebagai parameter dalam delete dan edit jadi dengan alogaritma tersebut maka ID wajib diisi. Jika tidak maka data tersebut tidak akan bisa dihapus maupun diuba. Maka dari itu pula ID dalam form tambah data diberi kode required agar menjadi input yang wajib diisi.
Dan pada atribut formnya yaitu `action="/user/save" method="POST"` artinya ketika tombol save di klik maka akan diarahkan untuk  memanggil fungsi `save` pada controller user yang akan kita buat nanti dan method POST digunakan untuk mengirim data tanpa disertakan pada url.
Kali ini kita buat view untuk tampilan Ketika button edit diklik, kode sebagai berikut,

```html
<!doctype html>
<html lang="en">

<head>
   <!-- Required meta tags -->
   <meta charset="utf-8">
   <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">

   <!-- Bootstrap CSS -->
   <link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/css/bootstrap.min.css" integrity="sha384-9aIt2nRpC12Uk9gS9baDl411NQApFmC26EwAOH8WgZl5MYYxFfc+NcPb1dKGj7Sk" crossorigin="anonymous">

   <title>Hello, world!</title>
</head>

<body>
   <div class="container col-md-4 mx-auto pt-5">
      <h1>Edit Data</h1>
      <form action="/user/updateData" method="POST">
         <div class="form-group">
            <input type="text" class="form-control" name="user_id" value="<?= $user->user_id; ?>" readonly>
         </div>
         <div class="form-group">
            <input type="text" class="form-control" name="user_nama" value="<?= $user->user_nama; ?>">
         </div>
         <div class="form-group">
            <input type="text" class="form-control" name="user_email" value="<?= $user->user_email; ?>">
         </div>
         <button class="btn btn-primary" type="submit">Save</button>
      </form>
   </div>

   <!-- Optional JavaScript -->
   <!-- jQuery first, then Popper.js, then Bootstrap JS -->
   <script src="https://code.jquery.com/jquery-3.5.1.slim.min.js" integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj" crossorigin="anonymous"></script>
   <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.0/dist/umd/popper.min.js" integrity="sha384-Q6E9RHvbIyZFJoft+2mJbHaEWldlvI9IOYy5n3zV9zzTtmI3UksdQRVvoxMfooAo" crossorigin="anonymous"></script>
   <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.5.0/js/bootstrap.min.js" integrity="sha384-OgVRvuATP1z7JjHLkuOU7Xw704+h835Lr+6QL9UvYjZE3Ipu6Tp75j7Bh/kR0JKI" crossorigin="anonymous"></script>
</body>

</html>
```

Terdapat atribut `action="/user/updateData" method="POST"` pada formnya yang mengarah ke controller user dan fungsi `updateData` yang akan kita buat, lalu untuk mengirim data kembali kita menggunakan method POST.
Sekarang buka model yang sudah dibuat (`UserModal`), kemudian kita akan membuat fungsi `saveUser` untuk menyimpan data user, namun idnya tidak dapat diubah karena terdapat kode `readonly` pada atribut `input`. Selanjutnya kita menggunakan query builder seperti berikut, tambahkan kode ini.

```php
public function saveUser($data)
    {
        $query = $this->db->table($this->table)
            ->insert($data);
        return $query;
    }
```

Artinya adalah `insert into table user` dengan membawa parameter data yang akan di dapatkan dari controller User.
Setelahnya kita akan menambahkan fungsi untuk menghapus data, seperti berikut,

```php
public function deleteUser($id)
    {
        $query = $this->db->table($this->table)
            ->delete(array('user_id' => $id));
        return $query;
    }
```

Artinya kita akan menghapus data tersebut bedasarkan parameter `$id` yang dibawa dari controller.
Kemudian tambahkan satu fungsi lagi di `UserModel` untuk melakukan update data.

```php
public function updateUser($data, $id)
    {
        $query=$this->db->table($this->table)->update($data, array('user_id' => $id));
        return $query;
    }
```

Sekarang kita beralih ke masuk ke dalam controller User kemudian tambahkan fungsi berikut.

```php
public function tambahdata()
   {
      echo view('view_tambah_data');
   }

   public function save()
   {
      $model = new UserModel();
      $data = array(
        'user_id' => $this->request->getPost('user_id'),
        'user_nama' => $this->request->getPost('user_nama'),
         'user_email' => $this->request->getPost('user_email')
      );
      $model->saveUser($data);
      return redirect()->to('/user');
   }
```

Pada fungsi diatas kita arahkan dulu ke halaman view_tambah_data, kemudian apabila tombol save di klik, maka akan mengambil inputan dari form dan memanggil fungsi `saveUser` untuk menyimpan datanya ke database lalu di redirect lagi ke halaman user untuk menampilkan data tersebut.
Selanjutnya kita buat fungsi delete untuk menghapus data apabila tombol delete ditekan.

```php
   public function delete($id)
   {
      $model = new UserModel();
      $model->deleteUser($id);
      return redirect()->to('/user');
   }
```

Kemudian kita Kembali ke controller user untuk membuat fungsi edit dan hapus data, tambahkan kode berikut.

```php
   public function edit($id)
   {
      $model = new UserModel();
      $data['user'] = $model->get_user($id)->getRow();
      return view('user_view_edit', $data);
   }
   public function updateData()
   {
      $model = new UserModel();
      $id = $this->request->getPost('user_id');
      $data = array(
         'user_nama' => $this->request->getPost('user_nama'),
         'user_email' => $this->request->getPost('user_email')
   );
      $model->updateUser($data, $id);
      return redirect()->to('/user');
   }
```

Ketika tombol edit di klik pada halaman user maka akan mengarah ke halaman edit user dengan membawa parameter id, kemudian setelah data di update akan redirect kembali ke halaman user untuk menampilkan data.
***
                                                                               Alogaritma
***
<br><br>
Berikut tampilan dan alur kerja dari kodingan diatas. Yang pertama ialah, melakukan Login terlebih dahulu:
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521210-4441e600-c6ae-11ea-8be6-7a2c8e5b7d8b.png)
<br><br>
Jika password atau email salah maka akan muncul seperti berikut
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521229-49069a00-c6ae-11ea-89d5-07082f773aa2.png)
<br><br>
Jika password dan email tidak diisi namun telah menekan button maka akan muncul seperti
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521250-515ed500-c6ae-11ea-990c-c0ff40e8319b.png)
<br><br>
Tampilan halaman user ketika berhasil login dan menampilkan data user:
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521261-558af280-c6ae-11ea-8f3d-078782eb0b86.png)
<br><br>
Ketika tombol tambah data di klik, akan mengarah ke halaman untuk menambah data user:
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521270-5a4fa680-c6ae-11ea-878a-8a9a8fcdb720.png)
<br><br>
Id wajib diisi jika tidak, maka button untuk menyimpan tidak akan bisa akan ditekan dan muncul alert seperti berikut
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521283-5de32d80-c6ae-11ea-99c5-81bb2a7d2a6e.png)
<br><br>
Kembali ke halaman user setelah tombol save di klik dan menampilkan data termasuk yang sudah ditambahkan. Kemudian menampilkan dialog konfirmasi ketika tombol delete di klik untuk menghapus data:
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521300-63407800-c6ae-11ea-84ee-2d1fc12c2ed0.png)
<br><br>
Menampilkan halaman edit data ketika tombol edit di klik dan melakukan edit data pada form :
<br><br>
![image](https://user-images.githubusercontent.com/62319865/87521308-68052c00-c6ae-11ea-922a-06d7dbf1bd14.png)
<br><br>

***

                                                       Sekian dan terima kasih telah membaca sampai akhir ! ^^

***