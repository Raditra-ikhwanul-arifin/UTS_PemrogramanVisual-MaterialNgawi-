# 💻 Material Ngawi – Solusi Material Konstruksi

## 👤 Profil Mahasiswa

| Atribut         | Keterangan            |
| --------------- | --------------------- |
| **Nama**        | Raditra Ikhwanul Arifin        |
| **NIM**         | 312310487           |
| **Kelas**       | TI.23.A.5             |
| **Mata Kuliah** | Pemrograman Visual |

---

## 🧩 1. Setting Web Service & Configuration Web
Untuk proses setting web service dan konfigurasi aplikasi, dapat dilihat melalui video tutorial berikut:  
🎥 [YouTube: Setting Web Service & Configuration](https://www.youtube.com/watch?v=Hp8wSYv-Zxk&t=594s)

---

## 🏗️ 2. Nama Project dan Alasan Penggunaan

### **Nama Project**
**Material Ngawi – Solusi Material Konstruksi**

### **Latar Belakang**
Perkembangan teknologi informasi mendorong digitalisasi di berbagai sektor, termasuk penjualan material konstruksi.  
PT. **Material Ngawi** bergerak di bidang penjualan bahan bangunan seperti semen, pasir, keramik, besi, dan perlengkapan konstruksi lainnya.

Sebelumnya, proses transaksi masih dilakukan **secara manual**, yang menimbulkan kendala seperti:
- Keterlambatan pencatatan pesanan  
- Kesalahan perhitungan total pembayaran  
- Sulitnya membuat laporan transaksi secara cepat dan akurat  

Melalui sistem informasi **berbasis web**, proses bisnis menjadi lebih **efisien**, **akurat**, dan **mudah diawasi**.

### **Tujuan Project**
1. **Digitalisasi Transaksi** – Mengganti proses manual dengan sistem berbasis web.  
2. **Efisiensi Waktu** – Mempercepat pengelolaan data pesanan, pembayaran, dan stok barang.  
3. **Transparansi dan Akurasi** – Mengurangi kesalahan pencatatan serta meningkatkan keakuratan laporan.  
4. **Kemudahan Monitoring** – Admin dapat memantau status pesanan dan pembayaran pelanggan secara real-time.

---

## 🔄 3. Business Process

### a. Proses Pemesanan Barang
- Pelanggan datang atau memesan melalui sistem.  
- Data disimpan ke tabel **PesanBarang**.  
- Admin dapat mengubah status pesanan menjadi “Selesai” setelah konfirmasi.

### b. Proses Pembayaran
- Setelah pesanan selesai, pelanggan melakukan pembayaran.  
- Admin mencatat transaksi pada tabel **Pembayaran** dengan rincian:
  - ID pesanan
  - Total bayar
  - Tanggal bayar
  - Status pembayaran (Lunas / Belum Lunas)

### c. Manajemen Barang
- Admin dapat menambah, mengedit, dan menghapus data barang.  
- Menampilkan harga satuan dan stok barang.

### d. Laporan
- Admin dapat menampilkan laporan penjualan dan pembayaran berdasarkan periode tertentu.

**Alur Singkat:**
> Customer → Pesan Barang → Admin Verifikasi → Pembayaran → Data Tersimpan → Laporan

---

## 🗂️ 4. Model Data (Database Model)

### **Tabel PesanBarang**
| Kolom | Tipe Data | Keterangan |
|--------|------------|-------------|
| pesanbarang_id | INT (PK) | ID unik untuk setiap pesanan |
| customer_id | INT (FK) | Relasi ke pelanggan |
| barang_id | INT (FK) | Relasi ke barang |
| jumlah_barang | INT | Jumlah barang dipesan |
| harga_satuan | DECIMAL | Harga satuan barang |
| tanggal_pesan | DATETIME | Tanggal pemesanan |
| status_pesanan | NVARCHAR(50) | Status: “Pending”, atau “Selesai” |
| total | COMPUTED | jumlah_barang × harga_satuan |

### **Tabel Pembayaran**
| Kolom | Tipe Data | Keterangan |
|--------|------------|-------------|
| pembayaran_id | INT (PK) | ID unik untuk pembayaran |
| pesanbarang_id | INT (FK) | Relasi ke tabel PesanBarang |
| total_bayar | DECIMAL | Jumlah pembayaran |
| tanggal_bayar | DATETIME | Tanggal pembayaran |
| status_pembayaran | NVARCHAR(50) | “Belum Lunas” / “Lunas” |

---

## 👥 5. Schema Team Project (Individu)

| Posisi | Nama | Deskripsi Tugas |
|--------|------|----------------|
| **Project Manager** | - | Mengatur jalannya proyek dan waktu pengerjaan |
| **System Analyst** | **Raditra Ikhwanul Arifin** | Menganalisis kebutuhan sistem, membuat DFD, ERD, dan rancangan database |
| **Backend Developer** | - | Mengembangkan logika sistem dan koneksi ke database |
| **Frontend Developer** | - | Mendesain antarmuka menggunakan HTML, CSS, dan JavaScript |
| **Tester / QA** | - | Menguji sistem untuk memastikan tidak ada bug |
| **Documentation / Support** | - | Membuat dokumentasi dan laporan proyek |

---

## 🧠 6. Mockup Project
Tampilan antarmuka (mockup) sistem Material Ngawi dirancang untuk mempermudah interaksi pengguna (user-friendly) dengan fitur utama:
- 🖼️ Halaman Login

<img src="ASSETS/Mock1.png" alt="Mockup 1" width="500">

---

- 🏠 Dashboard  

<img src="ASSETS/Mock2.png" alt="Mockup 1" width="500">

---

- 👩‍💻 User Management  

<img src="ASSETS/Mock3.png" alt="Mockup 1" width="500">

---

- ⚙️ Role Management 

<img src="ASSETS/Mock4.png" alt="Mockup 1" width="500">

---

- 🧩 Menu Management

<img src="ASSETS/Mock5.png" alt="Mockup 1" width="500">

---

- 🧾 Menu Editor

<img src="ASSETS/Mock6.png" alt="Mockup 1" width="500">

---

### 🔄 Alur Keseluruhan Sistem UI
1. **Login** → Akses awal pengguna ke sistem.  
2. **Dashboard** → Pusat navigasi utama.  
3. **User Management** → Atur data akun pengguna.
4. **Role Management** → Atur hak akses pengguna.   
5. **Menu Management** → Atur struktur navigasi aplikasi.  
6. **Menu Editor** → Tambah atau ubah menu baru.

---

## 🔗 Referensi
- [Video Tutorial Web Service & Configuration](https://www.youtube.com/watch?v=Hp8wSYv-Zxk&t=594s)

---

© 2025 — *Material Ngawi System by Raditra Ikhwanul Arifin*
