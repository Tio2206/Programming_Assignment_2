# Laporan Assignment

**Nama:** Bagus Satrio Baroto  
**NRP:** 5024251097  

---

## 1. Penjelasan
Pada tugas ini, saya melengkapi 3 fungsi untuk menghitung umur dan hari lahir menggunakan struktur waktu `tm` dari library `<ctime>`:

- **`yearsOld`**: Selisih tahun saat ini dan tahun lahir. Jika tanggal ulang tahun belum terlewati pada tahun ini, umur dikurangi 1.
- **`monthsOld`**: Menghitung umur dalam hitungan total bulan. Jika tanggal lahir belum terlewati pada bulan ini, total bulan dikurangi 1.
- **`dayOfDate`**: Menggunakan fungsi `mktime()` untuk mendapatkan angka hari dalam seminggu (`tm_wday` dari 0-6). Angka tersebut lalu diubah menjadi string teks (Minggu - Sabtu) menggunakan *array*.

## 2. Contoh
Contoh ketika program dijalankan:

**Input (DD/MM/YYYY):**
```
22/06/2007
```

**Output (Tahun Bulan Hari):**
```
18 225 Jumat
```

_Note: output akan berubah menyesuaikan kapan program dijalankan._