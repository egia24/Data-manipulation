# Data Handling & Python Exploration

Latihan ini mencakup **Data Type & Structure**, **Object-Oriented Programming (OOP)**, **Data Preprocessing**, serta **Profiling, Cleaning, dan Validation** untuk memahami teknik pengolahan data secara praktis.

---

## Part A: Basic Calculation
- Operasi matematika dasar (`a=12`, `b=5`): penjumlahan, pengurangan, perkalian, pembagian, floor division, modulus, eksponen.

---

## Part B: Data Structures
- **List:** buat list buah, tambah item, tampilkan panjang list.  
- **Tuple:** buat tuple kota, akses kota kedua.  
- **Set:** buat set angka ganjil, tambah angka baru.  
- **Dictionary:** buat dictionary data siswa, akses nilai jurusan.

---

## Part C: DataFrame Exploration & Manipulation
- **Data Kontinu & Kategorikal:** identifikasi tipe data.  
- **Jenis Kategorikal:** tentukan ordinal atau nominal.  
- **Looping:** manipulasi DataFrame menggunakan loop.  
- **Lambda Function:** transformasi kolom numerik & kategorikal.

---

## Part D: Object-Oriented Programming (OOP)
- **Class & Object:** buat `Person` dengan atribut dan metode info.  
- **Encapsulation:** atribut private `__saldo`, metode `deposit()`, `tarik()`, `cek_saldo()`.  
- **Inheritance:** subclass `Mahasiswa`, `Pegawai`, `Dosen` dengan atribut tambahan.  
- **Polymorphism:** override metode `tabungan()` di masing-masing subclass.  
- **Abstraction:** class abstrak `TabunganInterface` dengan metode `tabung(amount)` wajib diimplementasikan.

---

## Part E: Data Preprocessing
- **Outlier Handling:** Z-Score & IQR/Winsorizing untuk `bmi` dan `blood_sugar`.  
- **Missing Values:** imputasi median dan mode; periksa perubahan statistik.  
- **Encoding:** Ordinal untuk `diagnosis_risk`, Binary/Frequency untuk `city`.  
- **Scaling & Normalization:** Min-Max Scaling pada `age`, Robust Scaling pada `bmi`.  
- **Distribution Transformation:** Log Transform (`blood_sugar`), Yeo-Johnson Transform (`bmi`).  
- **Imbalance Data:** SMOTE untuk menyeimbangkan kelas minoritas; tampilkan distribusi sebelum & sesudah.

---

## Part F: Data Profiling, Cleaning & Validation
- **Profiling:** hitung total record, missing value, duplicate, nilai invalid (jumlah ≤0, harga ekstrem, tanggal salah format, email invalid), visualisasi distribusi `jumlah` & `harga`.  
- **Cleaning:** hapus duplikasi, normalisasi kategori, isi missing `kode_pos`, catat jumlah baris sebelum & sesudah.  
- **Validation:** tentukan schema (unik, range, format valid), jalankan validasi (pandasql, Pandera, atau Great Expectations), buat laporan baris lolos/gagal, contoh baris gagal, dan insight terkait kualitas data.

---

## Reflection
- Profiling, cleaning, dan validation menunjukkan bahwa **kualitas data mempengaruhi akurasi keputusan bisnis**.  
- Insight: data invalid atau duplikat menurunkan kepercayaan (trustworthiness) analisis; validasi sistematis meningkatkan integritas dataset sebelum digunakan untuk analisis atau model prediksi.
