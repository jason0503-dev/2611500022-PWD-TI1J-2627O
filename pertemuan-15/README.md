# PWD – Pertemuan 15 (DELETE melalui POST dan Integrasi CRUD)

## Identitas Pengembangan

- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 15
- Topik: CRUD – DELETE melalui POST dan Persiapan UAS
- Direktori pengembangan: `pertemuan-15/`
- Baseline: Kode final P14
- Basis data: `db_pwd_2611500022`, tabel `tbl_kontak_2611500022`

> **Catatan lingkungan pengujian.** Pengujian fungsional pada dokumen ini dijalankan dengan PHP 8.3
> (built-in server) dan MariaDB 10.11 menggunakan permintaan HTTP otomatis. Perilaku `confirm()` diuji
> dengan jsdom. Pengujian ini bukan melalui Laragon/MySQL 8.0.30 dan tampilan CSS belum dilihat di
> peramban. Bagian yang bergantung pada Laragon atau peramban ditandai **[ISI]** dan perlu dilengkapi
> setelah diperiksa langsung.

## Ruang Lingkup P15

Pengembangan P15 melanjutkan aplikasi P14 dengan menambahkan operasi DELETE pada tabel
`tbl_kontak_2611500022` serta mengintegrasikan operasi CRUD.

Ruang lingkup pengembangan meliputi:

1. Penambahan formulir Delete pada halaman READ.
2. Pengiriman permintaan penghapusan menggunakan metode POST setelah konfirmasi pengguna.
3. Pemeriksaan metode HTTP dan validasi *primary key*.
4. Eksekusi DELETE menggunakan MySQLi *Prepared Statement* dengan kondisi WHERE berdasarkan *primary key*.
5. Penerapan PRG dan *flash message* berbasis session.
6. Integrasi dan pengujian CREATE, READ, UPDATE, dan DELETE pada satu tabel.
7. Identifikasi dan perbaikan galat serta pembaruan dokumentasi.
8. Pengelolaan perkembangan kode menggunakan Git/GitHub.

Operasi CREATE, READ, dan UPDATE dari P14 tetap dipertahankan. Pengelolaan data lebih dari satu tabel
tidak termasuk dalam pembahasan P15.

Berkas yang diubah dari baseline P14: `index.php`, `style.css`, dan `README.md`. Berkas `fungsi.php`,
`koneksi.php`, `script.js`, dan `img/` tidak diubah.

## Catatan Tahapan Pengembangan

### Tahap A – Pendahuluan

- Posisi P15: Melanjutkan aplikasi P14 dengan menambahkan operasi DELETE dan mengintegrasikan CRUD.
- Fokus pengembangan: Penghapusan data melalui POST dan integrasi CRUD pada satu tabel.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P14

- Direktori sumber: `pertemuan-14/`
- Status aplikasi: Dapat dijalankan (diuji pada PHP built-in server + MariaDB)
- Fitur READ: Data berhasil ditampilkan
- Fitur CREATE: Berhasil
- Fitur UPDATE: Berhasil
- Fitur DELETE: Belum tersedia pada baseline P14.

**Catatan hasil pemeriksaan:**

Pada baseline P14, formulir tambah menyimpan data baru, tautan Edit memuat formulir edit dengan data
record, dan formulir edit menyimpan perubahan. Pada halaman READ hanya ada tautan Edit; belum ada
tombol Delete. Aplikasi P14 pada Laragon: **[ISI]**

**Status pemeriksaan:** Berhasil

**Catatan kendala:** Tidak ada.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**

`C:\laragon\www\pwd\[direktori-proyek]\pertemuan-15\` **[ISI direktori-proyek]**

**Hasil pemeriksaan struktur direktori:**

- `index.php`: Tersedia
- `fungsi.php`: Tersedia
- `koneksi.php`: Tersedia
- `script.js`: Tersedia
- `style.css`: Tersedia
- `README.md`: Tersedia
- `db_pwd_2611500022.sql`: Tersedia
- Direktori `img/` dan berkas `foto-profil.png`: Tersedia

**Hasil pemeriksaan layanan:**

- Apache: **[ISI: Berjalan/Tidak berjalan]**
- MySQL: **[ISI: Berjalan/Tidak berjalan]**

**Alamat aplikasi P15:**

`http://localhost/pwd/[direktori-proyek]/pertemuan-15/`

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses (HTTP 200 pada lingkungan uji)
- Tampilan profil dan navigasi: **[ISI setelah dilihat di peramban]**
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**

Struktur direktori P15 sesuai susunan pada modul. Berkas `README.md` dan berkas SQL tidak disalin dari P14,
README dibuat baru untuk P15.

**Status pemeriksaan:** Berhasil (lingkungan uji); verifikasi Laragon **[ISI]**

**Catatan kendala:** Tidak ada.

## B.3 Pemeriksaan Basis Data dan Tabel Kontak

- Nama basis data: `db_pwd_2611500022`
- Nama tabel: `tbl_kontak_2611500022`
- Atribut primary key: `id`
- Tipe data `id`: `INT`
- `AUTO_INCREMENT`: Ya
- Jumlah record saat pemeriksaan: **[ISI jumlah record pada MySQL Laragon]**
- Record yang tersedia untuk pengujian: **[ISI ID aktual]**

**Hasil pemeriksaan:**

- Basis data tersedia: Ya (hasil impor `db_pwd_2611500022.sql`)
- Tabel kontak tersedia: Ya
- Struktur atribut sesuai: Ya (`id`, `nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, `pesan`)
- Primary key dan `AUTO_INCREMENT` sesuai: Ya
- Record kontak tersedia: **[ISI]**

**Catatan hasil pemeriksaan:**

Tidak ada penambahan basis data, tabel, maupun kolom untuk P15. Berkas SQL di direktori ini masih memuat
struktur tabel saja; ekspor ulang beserta data terbaru dilakukan setelah praktikum selesai.

**Status pemeriksaan:** Berhasil

**Catatan kendala:** Tidak ada.

### Tahap C – Memahami Konsep dan Alur Operasi DELETE

- Operasi: DELETE berdasarkan primary key (`id`).
- Metode pengiriman: POST setelah konfirmasi pengguna.
- Pemrosesan: Validasi primary key dan MySQLi Prepared Statement.
- Penanganan hasil: PRG dan flash message berbasis session.
- Tujuan penghapusan: Satu record pada tabel `tbl_kontak_2611500022`.
- Perubahan kode: Belum dilakukan pada tahap ini.
- Status: Alur operasi DELETE telah dipahami.

### D.1 Menambahkan Aksi DELETE

- Berkas: `index.php`
- Lokasi: Pemeriksaan daftar aksi formulir POST.
- Aksi yang diizinkan: `tambah`, `update`, dan `hapus`.
- Status: Selesai.

**Hasil pemeriksaan aktual:**

Kode menjadi `if (!in_array($aksiForm, ["tambah", "update", "hapus"], true))` dengan komentar `// P15`.
Pengujian: `aksi=hapus` diproses, sedangkan `aksi=HAPUS` (huruf kapital) dan aksi kosong tetap ditolak
dengan pesan "Aksi formulir tidak valid. Tidak ada perubahan data yang dilakukan."

### D.2 Validasi Primary Key DELETE

- Berkas: `index.php`
- Variabel: `$idInput` dan `$idHapus`.
- Validasi: `FILTER_VALIDATE_INT` dengan minimum `1`.
- Status: Kode validasi telah ditambahkan.
- Pengujian fungsional: Dilakukan pada tahap G.

**Hasil pemeriksaan aktual:**

Blok `if ($aksiForm === "hapus")` berada setelah pemeriksaan aksi tidak valid dan sebelum validasi
UPDATE. Blok validasi UPDATE (`$idUpdate`) tidak diubah. Jika `$idHapus === false`, pesan "ID data tidak
valid. Penghapusan tidak dapat dilakukan." disimpan ke session, lalu redirect ke `index.php#contact`
dan `exit`.

### E. Menjalankan Operasi DELETE

- Berkas: `index.php`
- Kueri: `DELETE FROM tbl_kontak_2611500022 WHERE id = ?`.
- Pemrosesan: MySQLi Prepared Statement.
- Parameter: `$idHapus` dengan tipe integer (`"i"`).
- Pemeriksaan hasil: `mysqli_stmt_affected_rows()`.
- Penanganan hasil: Pesan keberhasilan atau kesalahan melalui session.
- Penutupan statement: `mysqli_stmt_close()`.
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Kode DELETE telah ditambahkan.

**Hasil pemeriksaan aktual:**

Pesan yang digunakan: "Data berhasil dihapus." (satu record terhapus), "Data tidak ditemukan atau tidak ada
data yang dihapus.", "Penghapusan data gagal dijalankan.", dan "Kueri DELETE gagal disiapkan."

### F. Menerapkan PRG dan Flash Message

- Pengalihan: `index.php#contact` setelah pemrosesan DELETE.
- Pola: Post-Redirect-Get (PRG).
- Pesan: Keberhasilan dan kesalahan melalui session.
- Penampilan pesan: Menggunakan mekanisme flash message P14.
- Pengujian fungsional: Dilakukan pada tahap G.
- Status: Pemeriksaan kode selesai.

**Hasil pemeriksaan aktual:**

Blok `hapus` diakhiri `header("Location: index.php#contact"); exit;` sehingga proses tambah/edit tidak
ikut berjalan. Pengambilan dan penghapusan session pada baseline tidak diubah. Terverifikasi: respons
HTTP 302 ke `index.php#contact`, pesan tampil satu kali, dan hilang setelah halaman dimuat ulang.

### G. Menambahkan Formulir DELETE

- Berkas: `index.php` dan `style.css`.
- Formulir: POST dengan nilai `aksi` dan `id`.
- Konfirmasi: JavaScript `confirm()`.
- Tampilan: Tombol Edit dan Delete pada setiap record.
- Pengujian pembatalan penghapusan: Berhasil.
- Pengujian penghapusan dan pesan flash: Berhasil.
- Pemeriksaan data setelah halaman dimuat ulang: Berhasil.
- Status: Selesai.

**Hasil pengujian aktual:**

| Pengujian | Hasil |
| --------- | ----- |
| Setiap record memiliki tautan Edit dan tombol Delete (3 dari 3 record) | Sesuai |
| Formulir: `method="post"`, `aksi=hapus`, `id` sesuai record | Sesuai |
| Cancel pada `confirm()` (jsdom): pengiriman dibatalkan, data tidak berubah | Berhasil |
| OK pada `confirm()` (jsdom): formulir dikirim | Berhasil |
| Hapus record `id=2`: kembali ke `index.php#contact`, pesan "Data berhasil dihapus." | Berhasil |
| Record `id=2` tidak lagi tampil di READ; record lain tetap | Berhasil |
| Muat ulang halaman: record tetap hilang, pesan tidak muncul lagi | Berhasil |
| ID tidak valid (`abc`, `0`, `-5`, `1 OR 1=1`, `1.5`, kosong, tanpa `id`) | Ditolak, data tidak berubah |
| ID valid yang tidak ada (`999`) atau hapus ulang record yang sudah terhapus | Pesan "Data tidak ditemukan atau tidak ada data yang dihapus." |
| `GET ?aksi=hapus&id=1` | Tidak menghapus (hanya POST) |
| Hapus seluruh record, lalu CREATE kembali | READ tetap tampil tanpa galat; CREATE berhasil |
| Regresi CREATE, READ, UPDATE (berhasil dan gagal validasi) | Tetap berfungsi |
| Tampilan tombol Edit (oranye) dan Delete (merah) di peramban | **[ISI]** |

**Catatan kendala:** Tidak ada.

### H. Persiapan UAS

- Ruang lingkup: Pengembangan aplikasi CRUD satu tabel.
- Materi: HTML, CSS, PHP, MySQLi, validasi, session, PRG, dan Git/GitHub.
- Durasi UAS: 100 menit.
- Lingkungan pengerjaan: Laragon dan localhost.
- Pengumpulan: Repositori GitHub dan LMS.
- Status: **[ISI sesuai kesiapan masing-masing]**
