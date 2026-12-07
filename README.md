# Sistem Manajemen Inventaris Barang Gudang (C++)

Prototipe aplikasi berbasis console (terminal) untuk mengelola inventaris barang gudang, dibuat dengan C++ sebagai media pembelajaran penerapan **struktur data** dan **algoritma**.

Proyek ini merupakan bagian dari tugas final project mata kuliah Struktur Data, Dosen Pengampu Rizky Tito Prasetyo, S.Si, M.T, Program Studi D-III Sistem Informasi, Fakultas Ilmu Komputer, Universitas Pembangunan Nasional "Veteran" Jakarta (2026).

## Fitur

| Menu | Fitur | Keterangan |
|------|-------|------------|
| 1 | Tambah barang | Menambah barang baru; kode ganda ditolak |
| 2 | Tampilkan barang | Menampilkan seluruh data inventaris |
| 3 | Cari barang | Pencarian berdasarkan kode atau nama (Sequential Search) |
| 4 | Ubah data barang | Memperbarui nama, kategori, batas minimum, harga, lokasi rak |
| 5 | Hapus barang | Menghapus barang berdasarkan kode |
| 6 | Barang masuk | Menambah stok dan mencatat riwayat |
| 7 | Barang keluar | Mengurangi stok; ditolak jika melebihi stok |
| 8 | Urutkan barang | Berdasarkan nama, stok, atau harga (Bubble Sort) |
| 9 | Tambah antrean | Memasukkan permintaan barang masuk/keluar ke queue |
| 10 | Proses antrean | Memproses permintaan paling depan (FIFO) |
| 11 | Riwayat transaksi | Menampilkan riwayat tindakan, dari yang terbaru |
| 12 | Undo | Membatalkan tindakan terakhir (LIFO) |
| 13 | Peringatan stok | Menampilkan barang dengan stok ≤ batas minimum |
| 0 | Simpan dan keluar | Menyimpan data ke file lalu mengakhiri program |

## Struktur Data dan Algoritma

| Komponen | Digunakan untuk |
|----------|-----------------|
| `struct` (`Barang`, `Transaksi`, `Permintaan`) | Mengelompokkan atribut data |
| `std::vector<Barang>` | Menyimpan daftar inventaris secara dinamis |
| `std::stack<Transaksi>` | Riwayat tindakan untuk fitur undo (LIFO) |
| `std::queue<Permintaan>` | Antrean permintaan stok (FIFO) |
| Sequential Search | Mencari barang berdasarkan kode/nama, O(n) |
| Bubble Sort (dengan flag pertukaran) | Mengurutkan salinan vector, O(n²) |
| File I/O (`<fstream>`) | Menyimpan dan memuat data inventaris |

### Atribut `Barang`

| Atribut | Tipe | Keterangan |
|---------|------|------------|
| `kode` | string | Kode unik barang |
| `nama` | string | Nama barang |
| `kategori` | string | Jenis/kelompok barang |
| `stok` | int | Jumlah stok saat ini |
| `stokMin` | int | Batas stok minimum |
| `harga` | double | Harga satuan |
| `lokasiRak` | string | Lokasi penyimpanan di gudang |

## Persyaratan

- Compiler C++ yang mendukung **C++17** (contoh: GCC/g++)
- Terminal atau Command Prompt
- Hanya memakai pustaka standar C++, tanpa dependensi tambahan

## Cara Kompilasi dan Menjalankan

```bash
# Kompilasi
g++ -std=c++17 -o inventaris main.cpp

# Menjalankan (Linux/macOS)
./inventaris

# Menjalankan (Windows)
inventaris.exe
```

> Ganti `main.cpp` dengan nama file kode sumber yang kamu gunakan.

## Penyimpanan Data

- Data inventaris disimpan di file teks `data_inventaris.txt`, satu barang per baris, dengan pemisah `|`.
- Data dimuat otomatis saat program dijalankan, dan disimpan saat memilih menu **0 (Simpan dan keluar)**.
- Riwayat transaksi (stack) dan antrean permintaan (queue) hanya tersimpan di memori selama program berjalan, sehingga kosong lagi saat program dijalankan ulang.

## Validasi Input

- Kolom teks tidak boleh kosong dan tidak boleh mengandung karakter `|`.
- Kode barang tidak boleh sama dengan yang sudah terdaftar.
- Stok, batas minimum, dan harga tidak boleh negatif.
- Jumlah transaksi harus bilangan bulat minimal 1.
- Barang keluar ditolak jika jumlahnya melebihi stok.
- Pilihan menu di luar rentang ditolak tanpa membuat program berhenti.

## Contoh Penggunaan

```
Tambah barang  : GDG-004 | Lakban Fragile | Kemasan | stok 50 | min 10 | Rp11.000 | rak A-03
Barang keluar  : GDG-001 sebanyak 100 -> stok tersisa 20, muncul peringatan stok menipis
Barang keluar  : GDG-003 sebanyak 20 (stok 4) -> ditolak, stok tetap 4
```

## Pengujian

Pengujian dilakukan dengan metode **Black Box Testing** menggunakan data valid dan tidak valid. Dalam makalah, 11 skenario uji dinyatakan lulus, meliputi tambah barang, kode duplikat, pencarian, stok melebihi batas, input negatif, undo, pengurutan, antrean FIFO, peringatan stok, serta simpan dan muat ulang data.

## Keterbatasan

- Belum ada login/autentikasi dan belum mendukung banyak pengguna sekaligus.
- Belum memakai database relasional maupun antarmuka grafis.
- Pencarian nama masih berupa kecocokan teks yang tepat (belum bisa sebagian kata).
- Riwayat dan antrean belum disimpan ke file.

## Rencana Pengembangan

- Menyimpan riwayat transaksi dan antrean ke file atau database
- Fitur login dan pembatasan akses
- Laporan stok dan transaksi
- Pencarian dengan sebagian kata nama barang

## Tim Penyusun

Dosen pengampu: Rizky Tito Prasetyo, S.Si, M.T.I

| Nama | NIM | Kontribusi |
|------|-----|------------|
| Intan Nur Maharani | 2610501086 | Coding, menjalankan program (Bab IV), finishing laporan |
| Ilham Rizky | 2610501102 | Materi dan perapian Bab III |
| Muhammad Kurniawan | 2610501078 | Materi, artikel, perapian Bab II, daftar pustaka |
| Muhammad Ferdyansyah | 2610501077 | Bab I, tambahan Bab II, perapian Bab IV, daftar pustaka |
| Zahra Farras Fitriani | 2610501092 | Materi dan perapian Bab IV dan V |
| Zahra Hurriyah F.Q. | 2610501098 | Rumusan masalah, tujuan, subbab stack dan queue, daftar isi |# IMPLEMENTASI-STRUKTUR-DATA-DAN-ALGORITMA-PADA-SISTEM-MANAJEMEN-INVENTARIS-BARANG-GUDANG-BERBASIS-C-
