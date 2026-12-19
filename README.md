# Study Planner

Aplikasi manajemen jadwal belajar dan daftar tugas berbasis terminal yang ditulis menggunakan Python. Data jadwal dan tugas disimpan secara lokal dalam file JSON.

## Fitur

- Menampilkan menu utama untuk memilih modul jadwal atau tugas.
- Mengelola jadwal belajar dengan operasi tambah, lihat, edit, dan hapus.
- Validasi nama hari, format jam, mata kuliah, dan bentrok jadwal.
- Mengelola daftar tugas dengan operasi tambah, lihat, edit, dan hapus.
- Mendukung penghapusan satu tugas, beberapa tugas sekaligus, atau seluruh tugas.
- Menyimpan data secara lokal dalam format JSON.

## Struktur File

| File | Fungsi |
| --- | --- |
| `main.py` | Titik masuk utama aplikasi dan menu utama. Memuat submenu jadwal serta submenu tugas. |
| `defmenu1.py` | Menyediakan menu interaktif untuk modul jadwal belajar. |
| `defmenu2.py` | Menyediakan menu interaktif untuk modul daftar tugas. |
| `jadwalbelajar.py` | Berisi logika CRUD jadwal belajar, validasi data, pengecekan bentrok, pengurutan, dan penyimpanan ke JSON. |
| `daftartugas.py` | Berisi logika CRUD daftar tugas, validasi tanggal dan input, konfirmasi penghapusan, serta penyimpanan aman ke JSON. |
| `jadwal.json` | Penyimpanan data jadwal belajar dalam format JSON. |
| `tugas.json` | Penyimpanan data daftar tugas dalam format JSON. |

## Persyaratan

- Python 3
- Tidak memerlukan library pihak ketiga
- Jalankan aplikasi dari direktori proyek agar file JSON dapat ditemukan dengan benar

## Cara Menjalankan

Dari terminal atau Command Prompt:

```powershell
cd C:\Coding\study_planner
python main.py
```

Pada menu utama, masukkan pilihan:

```text
1. Sub Menu Jadwal Belajar
2. Sub Menu Daftar Tugas
3. Keluar
```

## Modul Jadwal Belajar

Pilihan `1` pada menu utama membuka modul jadwal belajar.

### Menu Jadwal

```text
1. Tambah Jadwal Belajar
2. Lihat Jadwal Belajar
3. Edit Jadwal Belajar
4. Hapus Jadwal Belajar
5. Kembali ke Menu Utama
```

### Format Penambahan Jadwal

```text
Hari, Jam Mulai - Jam Selesai, Mata Kuliah
```

Contoh:

```text
Senin, 08:00 - 10:00, Matematika
```

Aturan validasi:

- Hari harus `Senin`, `Selasa`, `Rabu`, `Kamis`, `Jumat`, `Sabtu`, atau `Minggu`.
- Format jam harus `HH:MM`.
- Jam mulai harus lebih awal daripada jam selesai.
- Mata kuliah tidak boleh kosong, hanya berupa angka/simbol, atau berupa nama hari.
- Jadwal yang waktunya saling tumpang tindih pada hari yang sama tidak diperbolehkan.
- Jadwal ditampilkan berdasarkan urutan hari dan jam.
- Jadwal dapat diedit per field atau sekaligus dan dapat dihapus berdasarkan nomor atau nama mata kuliah.

### Struktur Data `jadwal.json`

Setiap entri jadwal memiliki empat field:

```json
[
  {
    "hari": "Senin",
    "jam_mulai": "08:00",
    "jam_selesai": "10:00",
    "mata_kuliah": "Matematika"
  }
]
```

| Field | Tipe | Deskripsi |
| --- | --- | --- |
| `hari` | string | Nama hari dari Senin sampai Minggu. |
| `jam_mulai` | string | Waktu mulai dengan format `HH:MM`. |
| `jam_selesai` | string | Waktu selesai dengan format `HH:MM`. |
| `mata_kuliah` | string | Nama mata kuliah atau topik belajar. |

## Modul Daftar Tugas

Pilihan `2` pada menu utama membuka modul daftar tugas.

### Menu Tugas

```text
1. Tambah Tugas
2. Lihat Tugas
3. Edit Tugas
4. Hapus Tugas
0. Keluar
```

### Format Penambahan Tugas

```text
Nama Tugas, Deadline (YYYY-MM-DD), Mata Kuliah
```

Contoh:

```text
Tugas Matematika, 2026-12-30, Matematika
```

Aturan validasi:

- Nama tugas tidak boleh kosong.
- Mata kuliah tidak boleh kosong.
- Deadline harus menggunakan format `YYYY-MM-DD`.
- Daftar tugas ditampilkan berdasarkan deadline paling awal.
- Tugas dapat diedit nama, deadline, atau mata kuliah.
- Penghapusan mendukung satu nomor, beberapa nomor seperti `1,2,3`, atau kata `semua`/`all`.
- Penghapusan memerlukan konfirmasi saat menghapus beberapa atau seluruh tugas.

### Struktur Data `tugas.json`

Setiap entri tugas memiliki tiga field:

```json
[
  {
    "nama_tugas": "Tugas Matematika",
    "deadline": "2026-12-30",
    "mata_kuliah": "Matematika"
  }
]
```

| Field | Tipe | Deskripsi |
| --- | --- | --- |
| `nama_tugas` | string | Nama atau deskripsi tugas. |
| `deadline` | string | Batas waktu dalam format `YYYY-MM-DD`. |
| `mata_kuliah` | string | Mata kuliah terkait tugas. |

## Perilaku Penyimpanan Data

- `jadwalbelajar.py` memuat `jadwal.json` saat modul dijalankan.
- `daftartugas.py` memuat `tugas.json` saat modul dijalankan.
- Jika file belum ada, aplikasi akan memulai dengan daftar kosong.
- Jika `jadwal.json` berisi JSON yang rusak, jadwal dimulai sebagai daftar kosong.
- Jika `tugas.json` berisi format yang tidak dikenali atau rusak, data dimulai sebagai daftar kosong dan pesan peringatan ditampilkan.
- Entri tugas yang rusak dilewati satu per satu tanpa membuang seluruh daftar.
- Penyimpanan tugas menggunakan file sementara `tugas.json.tmp` lalu menggantikan `tugas.json` untuk mengurangi risiko data rusak.
