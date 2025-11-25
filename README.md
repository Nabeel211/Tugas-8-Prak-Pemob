# Data Diri

Nama        : Daan Nabil<br>
NIM         : H1D023100<br>
Shift Lama  : F<br>
Shift Baru  : B

# Screenshoot

![Lampiran Home](Home.png)
![Lampiran Logout](Logout.png)
![Lampiran Ubah](Ubah.png)
![Lampiran Detail](Detail.png)
![Lampiran Hapus](Hapus.png)
![Lampiran Tambah](Tambah.png)

## 📁 Penjelasan Singkat File

### **main.dart**
- Entry point aplikasi.
- Mengatur `MaterialApp`.
- Menentukan halaman awal (registrasi / login / produk).

---

## 📦 Folder `model/`

### **model/login.dart**
- Menampung response login dari API: `code`, `status`, `token`, `userID`, `email`.

### **model/registrasi.dart**
- Model response registrasi pengguna: `code`, `status`, `data`.

### **model/produk.dart**
- Model produk: `id`, `kodeProduk`, `namaProduk`, `hargaProduk`.

---

## 🖥 Folder `ui/`

### **ui/registrasi_page.dart**
- Form registrasi pengguna baru.
- Validasi input.

### **ui/login_page.dart**
- Form login.
- Link menuju halaman registrasi.

### **ui/produk_page.dart**
- Menampilkan list produk (masih hard-coded).
- Memiliki tombol tambah, drawer logout, dan navigasi ke detail produk.

### **ui/produk_form.dart**
- Form tambah/ubah produk.
- Field: kode produk, nama produk, harga produk.

### **ui/produk_detail.dart**
- Menampilkan detail produk.
- Tombol edit & delete (delete belum aktif karena belum ada `ProdukBloc` dan `WarningDialog`).

