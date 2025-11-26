# Praktikum 8: PHP & Database MySQL

**Nama:** Muhammad Hafizh Alfauzi  
**NIM:** 312410501  
**Kelas:** TI.24.A5  
**Mata Kuliah:** Pemrograman Web  
**Universitas:** Universitas Pelita Bangsa  

---

## 📌 Tujuan Praktikum
1. Mempelajari dasar penggunaan MySQL untuk penyimpanan data.
2. Memahami cara menghubungkan PHP dengan database menggunakan `mysqli_connect`.
3. Membangun aplikasi sederhana berbasis **CRUD** (Create, Read, Update, Delete).
4. Mengelola data dengan operasi **insert**, **update**, **delete**, dan **read**.

---

## 📂 Persiapan Lingkungan
1. Install & jalankan **XAMPP**  
   - Aktifkan **Apache**  
   - Aktifkan **MySQL**
2. Buat folder project:

C:\xampp\htdocs\lab8_php_database

3. Akses phpMyAdmin:  
👉 http://localhost/phpmyadmin/

---

# 1️⃣ Membuat Database `latihan1`

Masukkan query berikut di phpMyAdmin:

```sql
CREATE DATABASE latihan1;


---

2️⃣ Membuat Tabel data_barang

CREATE TABLE data_barang (
  id_barang int(10) auto_increment PRIMARY KEY,
  kategori varchar(30),
  nama varchar(30),
  gambar varchar(100),
  harga_beli decimal(10,0),
  harga_jual decimal(10,0),
  stok int(4)
);


---

3️⃣ Insert Data Awal

INSERT INTO data_barang (kategori, nama, gambar, harga_beli, harga_jual, stok)
VALUES
('Elektronik', 'HP Samsung Android', 'hp_samsung.jpg', 2000000, 2400000, 5),
('Elektronik', 'HP Xiaomi Android', 'hp_xiaomi.jpg', 1000000, 1400000, 5),
('Elektronik', 'HP OPPO Android', 'hp_oppo.jpg', 1800000, 2300000, 5);


---

4️⃣ Membuat File koneksi.php

File ini menghubungkan PHP dengan database MySQL.

<?php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "latihan1";

$conn = mysqli_connect($host, $user, $pass, $db);

if (!$conn){
    die("Koneksi gagal: " . mysqli_connect_error());
}
?>


---

5️⃣ Membuat Halaman index.php (Read Data)

<?php
include("koneksi.php");

$sql = 'SELECT * FROM data_barang';
$result = mysqli_query($conn, $sql);
?>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Data Barang</title>
    <link rel="stylesheet" type="text/css" href="style.css">
</head>
<body>
<div class="container">
    <h1>Data Barang</h1>
    <a href="tambah.php" class="btn">+ Tambah Barang</a>

    <table>
        <tr>
            <th>Gambar</th>
            <th>Nama</th>
            <th>Kategori</th>
            <th>Harga Jual</th>
            <th>Harga Beli</th>
            <th>Stok</th>
            <th>Aksi</th>
        </tr>

        <?php if($result): ?>
            <?php while($row = mysqli_fetch_array($result)): ?>
            <tr>
                <td><img src="<?= $row['gambar']; ?>" width="80"></td>
                <td><?= $row['nama']; ?></td>
                <td><?= $row['kategori']; ?></td>
                <td><?= number_format($row['harga_jual']); ?></td>
                <td><?= number_format($row['harga_beli']); ?></td>
                <td><?= $row['stok']; ?></td>
                <td>
                    <a href="ubah.php?id=<?= $row['id_barang']; ?>">Edit</a> |
                    <a href="hapus.php?id=<?= $row['id_barang']; ?>" onclick="return confirm('Yakin hapus data?')">Hapus</a>
                </td>
            </tr>
            <?php endwhile; ?>
        <?php endif; ?>
    </table>

</div>
</body>
</html>


---

6️⃣ Halaman tambah.php (Create)

<?php
include("koneksi.php");

if ($_POST) {
    $nama     = $_POST['nama'];
    $kategori = $_POST['kategori'];
    $harga_jual = $_POST['harga_jual'];
    $harga_beli = $_POST['harga_beli'];
    $stok = $_POST['stok'];
    $gambar = $_FILES['gambar']['name'];
    move_uploaded_file($_FILES['gambar']['tmp_name'], $gambar);

    $sql = "INSERT INTO data_barang (nama, kategori, harga_jual, harga_beli, stok, gambar)
            VALUES ('$nama','$kategori','$harga_jual','$harga_beli','$stok','$gambar')";

    if (mysqli_query($conn, $sql)) {
        header('Location: index.php');
    }
}
?>

(Form HTML sesuai modul)


---

7️⃣ Halaman ubah.php (Update)

Script update sesuai modul (sudah kamu kerjakan).


---

8️⃣ Halaman hapus.php (Delete)

<?php
include_once 'koneksi.php';

$id = $_GET['id'];
$sql = "DELETE FROM data_barang WHERE id_barang='$id'";
mysqli_query($conn, $sql);

header('Location: index.php');
?>


---

🎉 Kesimpulan

Pada praktikum ini saya telah:

Membuat database MySQL bernama latihan1

Menghubungkan PHP ke MySQL menggunakan mysqli_connect

Membuat aplikasi CRUD sederhana:

Create: tambah data

Read: menampilkan tabel data

Update: mengubah data barang

Delete: menghapus data barang


Menerapkan upload gambar dengan move_uploaded_file()


Dengan demikian, aplikasi berbasis database dapat berjalan dengan baik menggunakan PHP dan MySQL.


---

🔗 Link Repository

(Isi setelah kamu upload ke GitHub)

https://github.com/.../Lab8Web
