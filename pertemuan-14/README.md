# PWD – Pertemuan 14 (UPDATE II)

## Identitas Pengembangan

- Mata kuliah: Pemrograman Web Dasar
- Pertemuan: 14
- Topik: CRUD – UPDATE II: Validasi dan Penyimpanan Perubahan Data
- Direktori pengembangan: `pertemuan-14/`
- Baseline: Kode final P13
- Basis data: `db_pwd_2611500022`, tabel `tbl_kontak_2611500022`

> **Catatan lingkungan pengujian.** Pengujian fungsional pada dokumen ini dijalankan dengan PHP 8.3
> (built-in server) dan MariaDB 10.11 menggunakan permintaan HTTP otomatis, bukan melalui
> Laragon/MySQL 8.0.30. Bagian yang bergantung pada Laragon ditandai **[ISI]** dan perlu dilengkapi
> setelah diperiksa langsung di Laragon.

## Ruang Lingkup P14

Pengembangan P14 melanjutkan aplikasi P13 dengan menambahkan proses validasi dan penyimpanan
perubahan data melalui operasi UPDATE pada tabel `tbl_kontak_2611500022`.

Ruang lingkup pengembangan meliputi:

1. Pemrosesan formulir edit menggunakan metode POST.
2. Validasi primary key dan data masukan di sisi peladen.
3. Normalisasi masukan sebelum penyimpanan.
4. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
5. Penerapan PRG dan flash message berbasis session.
6. Pemertahanan nilai masukan ketika validasi atau UPDATE tidak berhasil.
7. Pengujian UPDATE dan verifikasi hasil melalui READ.
8. Dokumentasi dan pengelolaan perkembangan kode menggunakan Git/GitHub.

Operasi CREATE dan READ dari P13 tetap dipertahankan. Operasi DELETE tidak termasuk dalam pembahasan
P14.

Berkas yang diubah dari baseline P13: `index.php` (pengembangan P14) dan `README.md` (dokumentasi).
Berkas `fungsi.php`, `koneksi.php`, `script.js`, `style.css`, dan `img/` tidak diubah.

## Catatan Tahapan Pengembangan

**Tahap A – Pendahuluan**

- Posisi P14: Melanjutkan proses UPDATE dari pemilihan data dan formulir edit pada P13.
- Fokus pengembangan: Validasi dan penyimpanan perubahan data.
- Status: Ruang lingkup pengembangan telah dipahami.
- Perubahan kode: Belum dilakukan pada tahap ini.

## B.1 Pemeriksaan Artefak P13

- Direktori sumber: `pertemuan-13/`
- Status aplikasi: Dapat dijalankan (diuji pada PHP built-in server + MariaDB)
- Tampilan profil dan navigasi: Berfungsi (markup tidak diubah) — pemeriksaan tampilan di browser: **[ISI]**
- Fitur READ: Data berhasil ditampilkan
- Formulir edit: Data record berhasil ditampilkan
- Fitur CREATE: Berhasil

**Catatan hasil pemeriksaan:**

Pada P13, daftar data kontak tampil melalui READ. Tautan Edit memuat `index.php?id=<ID>` dan formulir
terisi data record yang dipilih (prefill). Formulir tambah menyimpan data baru ke basis data. Pada
P13, formulir edit belum dapat mengirim perubahan (`onsubmit="return false;"`).

**Status pemeriksaan:** Berhasil

**Catatan kendala:** Tidak ada.

## B.2 Pemeriksaan Struktur Direktori dan Lingkungan Pengembangan

**Lokasi direktori proyek:**

`C:\laragon\www\pwd\[direktori-proyek]\pertemuan-14\` **[ISI direktori-proyek]**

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

**Alamat aplikasi P14:**

`http://localhost/pwd/[direktori-proyek]/pertemuan-14/`

**Hasil pengujian aplikasi:**

- Halaman utama: Dapat diakses (HTTP 200 pada lingkungan uji)
- Tampilan profil dan navigasi: **[ISI setelah dilihat di browser]**
- Penyajian data kontak: Data berhasil ditampilkan

**Catatan hasil pemeriksaan:**

Struktur direktori P14 sesuai susunan pada modul. Halaman utama dapat diakses dan daftar kontak tampil.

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

Tidak ada penambahan tabel maupun kolom untuk P14. Berkas SQL pada direktori ini memuat struktur tabel
saja; ekspor ulang beserta data terbaru dilakukan setelah praktikum selesai.

**Status pemeriksaan:** Berhasil

**Catatan kendala:** Tidak ada.

## C. Pemahaman Alur Validasi dan Penyimpanan Perubahan Data

Materi yang telah dipelajari:

1. Alur UPDATE tahap kedua.
2. Pengiriman data formulir edit menggunakan POST.
3. Pemeriksaan metode permintaan dan aksi formulir.
4. Validasi primary key sebelum UPDATE.
5. Normalisasi dan validasi data masukan.
6. Penyimpanan perubahan menggunakan MySQLi Prepared Statement.
7. Pola Post-Redirect-Get (PRG) dan flash message.
8. Pemertahanan nilai masukan menggunakan session.
9. Verifikasi perubahan melalui operasi READ.

**Hasil pemahaman:**

Formulir edit mengirim data lewat POST beserta `aksi=update` dan `id`. Peladen memeriksa aksi, memvalidasi
`id` (bilangan bulat ≥ 1), menormalisasi dan memvalidasi data, memastikan record ada, lalu menjalankan
UPDATE terparameter dengan `WHERE id = ?`. Hasilnya disimpan sebagai flash message di session, lalu
peramban diarahkan (PRG) ke halaman READ. Jika gagal, nilai masukan disimpan di `$_SESSION["old_input"]`
dan formulir edit dimuat ulang dengan nilai tersebut.

**Status pembelajaran:** Selesai

**Perubahan kode:** Belum ada. Pembahasan bagian C berfokus pada pemahaman konsep dan alur
pengembangan P14.

## D.1 Pemeriksaan Struktur Formulir Edit

- Berkas yang diperiksa: `index.php`
- Elemen formulir: `#contactForm`
- Metode formulir: `POST`
- Tujuan pengiriman: `index.php`
- Pencegahan pengiriman pada mode edit: Ditemukan pada baseline P13 (`onsubmit="return false;"`)
- Data lama pada formulir edit: Ditampilkan
- Tombol formulir tambah: Tersedia

**Hasil pemeriksaan aktual:**

Pada baseline, formulir memakai `action="index.php"`, `method="post"`, dan `novalidate`. Mode edit
membedakan `$modeEdit`, nilai formulir dari `$nilaiForm`, dan checkbox dari `$minatForm`. Mode tambah
menampilkan tombol Kirim dan Batal.

**Status pemeriksaan:** Selesai

## D.2 Mengaktifkan Pengiriman Formulir Edit

- Berkas: `index.php`
- Lokasi perubahan: Elemen pembuka `#contactForm`
- Metode pengiriman: `POST`
- Atribut `onsubmit="return false;"`: Sudah dihapus

**Hasil pemeriksaan aktual:**

Elemen pembuka formulir kini: `<form id="contactForm" class="js-contact-form ..." <?= !$modeEdit ? 'data-validation="contact"' : '' ?> action="index.php" method="post" novalidate>`.
Kode sumber halaman edit tidak lagi memuat atribut `onsubmit`.

**Status:** Selesai

**Catatan:** Pengiriman formulir telah diaktifkan. Informasi aksi dan primary key ditambahkan pada tahap berikutnya.

## D.3 Menambahkan Aksi Formulir dan Primary Key

- Berkas: `index.php`
- Lokasi penambahan: Setelah elemen pembuka `<form>` dan sebelum `form-feedback`.
- Input tersembunyi `aksi`: Sudah ditambahkan
- Input tersembunyi `id` pada mode edit: Sudah ditambahkan

**Hasil pemeriksaan formulir edit:**

- Nilai `aksi`: update
- Nilai `id`: 1 (record uji)

**Hasil pemeriksaan formulir tambah:**

- Nilai `aksi`: tambah (tanpa input `id`)

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## D.4 Pemisahan Tombol Formulir Tambah dan Edit

**Hasil pemeriksaan formulir tambah:**

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Hasil pemeriksaan formulir edit:**

- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan
- Tujuan tautan Batal: Sesuai (`index.php#contact`)

**Hasil pemeriksaan record tidak ditemukan:**

- Tombol pengiriman formulir: Tidak ditampilkan

**Catatan hasil pengujian:**

Kondisi tombol: `$modeEdit && $recordDitemukan` → Simpan Perubahan + Batal; `!$modeEdit` → Kirim + Batal.
Pada `?id=6` (tidak ada) dan `?id=0` (tidak valid) tidak ada tombol pengiriman.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## E.1 Pemeriksaan Metode Permintaan

- Berkas: `index.php`
- Pemeriksaan: `$_SERVER["REQUEST_METHOD"] === "POST"`
- Kondisi pemeriksaan: Tetap tersedia
- Posisi pemeriksaan: Sebelum pemrosesan data formulir.

**Hasil pemeriksaan aktual:**

Blok `if ($_SERVER["REQUEST_METHOD"] === "POST") {` tetap membuka seluruh pemrosesan formulir.

**Status:** Selesai

## E.2 Pemeriksaan Aksi Formulir

- Berkas: `index.php`
- Variabel aksi: `$aksiForm`
- Nilai yang diizinkan: `tambah` dan `update`
- Pemeriksaan menggunakan: `in_array()` (mode ketat)
- Penanganan aksi tidak valid: Session, redirect, dan `exit`.

**Hasil pemeriksaan aktual:**

Kode berada di dalam blok POST dan sebelum pengambilan data formulir. Nilai yang diizinkan sesuai input
tersembunyi pada formulir. Pengujian: POST tanpa `aksi` dan `aksi=hapus` ditolak dengan pesan
"Aksi formulir tidak valid. Tidak ada perubahan data yang dilakukan." dan data tidak berubah.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## E.3 Validasi Primary Key

- Berkas: `index.php`
- Variabel masukan: `$idInput`
- Variabel hasil validasi: `$idUpdate`
- Sumber nilai: `$_POST["id"]`
- Fungsi validasi: `FILTER_VALIDATE_INT`
- Batas minimum: `1`
- Penanganan primary key tidak valid: Session, redirect, dan `exit`.

**Hasil pemeriksaan aktual:**

Validasi hanya dijalankan ketika `$aksiForm === "update"`, setelah pemeriksaan aksi dan sebelum
pengambilan data formulir. Pengujian dengan `id` = `abc`, `0`, `-5`, `1 OR 1=1`, dan kosong: seluruhnya
ditolak dengan pesan "ID data tidak valid. Perubahan tidak dapat disimpan."

**Status:** Selesai

## E.4 Pemeriksaan Penanganan Permintaan Tidak Valid

**Hasil pemeriksaan kode:**

- Aksi formulir tidak valid: Ditangani
- Primary key tidak valid: Ditangani
- Pesan kesalahan disimpan melalui session: Ya
- Redirect dilakukan: Ya
- Pemrosesan dihentikan menggunakan `exit`: Ya
- Urutan pemeriksaan: Sesuai

**Catatan hasil pemeriksaan:**

Urutan di dalam blok POST: ambil `$aksiForm` → cek aksi → validasi `id` (khusus update) → ambil data
formulir. Kedua kondisi tidak valid mengisi `form_errors` dan `blokir_form`, redirect ke
`index.php#contact`, lalu `exit`.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## F.1 Pengambilan Data Masukan Formulir

- Berkas: `index.php`
- Sumber data: `$_POST`
- Data teks: nama, email, semester, tanggal, jenis pesan, program studi, dan pesan.
- Data checkbox: `minat`
- Pemeriksaan tipe data: `is_string()` dan `is_array()`
- Pembatasan pilihan checkbox: `HTML` dan `CSS`
- Penghapusan pilihan ganda: `array_unique()`

**Hasil pemeriksaan aktual:**

Seluruh data teks diambil dengan `is_string()` dan `trim()`. Checkbox diperiksa sebagai larik dan
disaring. Pengujian: `minat[]=HTML&minat[]=HTML&minat[]=CSS&minat[]=PHP` tersimpan sebagai `HTML, CSS`.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## F.2 Normalisasi Data Masukan

- Normalisasi teks: `trim()`
- Pembatasan checkbox: `in_array()` dengan nilai `HTML` dan `CSS`
- Penghapusan duplikasi: `array_unique()`
- Penyusunan ulang indeks: `array_values()`

**Hasil pemeriksaan aktual:**

Baris `$minatValid = array_values(array_unique($minatValid));` berada setelah `foreach` di dalam blok
POST. Pengujian: nama `"  Andi Baru  "` tersimpan sebagai `Andi Baru`.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## F.3 Validasi Data Masukan

Validasi sisi peladen telah disesuaikan untuk memeriksa nama, email, semester, tanggal, jenis
pesan, minat, program studi, dan pesan.

**Hasil pemeriksaan aktual:**

- Nama: Sesuai
- Email: Sesuai
- Semester: Sesuai
- Tanggal: Sesuai (format `YYYY-MM-DD` + `checkdate()`; `2026-02-31` ditolak)
- Jenis pesan: Sesuai
- Minat: Sesuai
- Program studi: Sesuai
- Pesan: Sesuai

**Status:** Selesai

**Catatan kendala:** Tidak ada. Hanya satu rangkaian validasi (tidak ada duplikasi dari baseline).

## F.4 Penyusunan Nilai Masukan

- Nama larik: `$oldInput`
- Jumlah elemen: 8
- Data yang disimpan: nama, email, semester, tanggal, jenis pesan, minat, program studi, dan pesan.

**Hasil pemeriksaan aktual:**

Kedelapan kunci (`nama`, `email`, `semester`, `tanggal`, `jenis_pesan`, `minat`, `prodi`, `pesan`)
sesuai nama elemen formulir. `semester` memakai `$semesterForm`, `minat` memakai `$minatValid`.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## F.5 Penanganan Kesalahan Validasi

- Pemeriksaan kesalahan: `count($errors) > 0`
- Session pesan kesalahan: `$_SESSION["form_errors"]`
- Session nilai masukan: `$_SESSION["old_input"]`
- Penghapusan pesan keberhasilan sebelumnya: `unset($_SESSION["status_validasi"])`
- Proses penyimpanan hanya dilanjutkan jika tidak terdapat kesalahan.

**Hasil pemeriksaan aktual:**

Struktur `if (count($errors) > 0) { ... } elseif ($aksiForm === "update") { ... } else { ... }`.
UPDATE dan CREATE hanya berjalan ketika `$errors` kosong. Pengujian dengan data tidak valid: database
tidak berubah.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## G.1 Pemeriksaan Keberadaan Record

- Berkas: `index.php`
- Variabel kueri: `$sqlCek`
- Tabel: `tbl_kontak_2611500022`
- Kondisi pencarian: `WHERE id = ?`
- Variabel statement: `$stmtCek`
- Variabel hasil pemeriksaan: `$recordAda`
- Parameter: `$idUpdate`
- Tipe parameter: `i`

**Hasil pemeriksaan aktual:**

Kueri `SELECT id FROM tbl_kontak_2611500022 WHERE id = ?` memakai prepared statement. `$recordAda`
bernilai `true` hanya jika `mysqli_num_rows($hasilCek) === 1`.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## G.2 Penyusunan Kueri UPDATE

- Nama tabel: `tbl_kontak_2611500022`
- Variabel kueri: `$sqlUpdate`
- Jumlah atribut yang diperbarui: 8
- Kondisi record: `WHERE id = ?`
- Penggabungan pilihan minat: `implode(", ", $minatValid)`
- Tipe parameter: `i` untuk `id`

**Hasil pemeriksaan aktual:**

`UPDATE tbl_kontak_2611500022 SET nama = ?, email = ?, semester = ?, tanggal = ?, jenis_pesan = ?, minat = ?, prodi = ?, pesan = ? WHERE id = ?`
— satu tabel, delapan kolom sesuai struktur tabel, `$minat` dibentuk sebelum dipakai.

**Status:** Selesai

## G.3 Persiapan Kueri UPDATE

- Fungsi: `mysqli_prepare()`
- Koneksi: `$koneksi`
- Kueri: `$sqlUpdate`
- Variabel statement: `$stmtUpdate`

**Hasil pemeriksaan aktual:**

`$stmtUpdate = mysqli_prepare($koneksi, $sqlUpdate);` ditempatkan tepat setelah deklarasi `$sqlUpdate`.

**Status:** Selesai

## G.4 Pengikatan Parameter UPDATE

- Fungsi: `mysqli_stmt_bind_param()`
- Statement: `$stmtUpdate`
- String tipe: `ssisssssi`
- Jumlah parameter: 9
- Primary key: `$idUpdate`

**Hasil pemeriksaan aktual:**

Sembilan placeholder cocok dengan sembilan variabel: `$nama, $email, $semesterValid, $tanggal,
$jenisPesan, $minat, $prodi, $pesan, $idUpdate`; urutan dan tipe sesuai.

**Status:** Selesai

## G.5 Eksekusi Kueri UPDATE

- Fungsi eksekusi: `mysqli_stmt_execute()`
- Statement: `$stmtUpdate`
- Pesan keberhasilan: `$_SESSION["status_validasi"]` ("Perubahan data berhasil disimpan.")
- Pesan kegagalan: `$_SESSION["form_errors"]` ("Perubahan data gagal disimpan ke database.")
- Pemertahanan nilai masukan: `$_SESSION["old_input"]`
- Penutupan statement: `mysqli_stmt_close()`

**Hasil pemeriksaan aktual:**

Eksekusi dilakukan setelah parameter diikat. Pada keberhasilan, `form_errors` dan `old_input` dihapus.
Pada kegagalan, nilai masukan dipertahankan. Pengujian UPDATE valid: delapan kolom record berubah sesuai masukan.

**Status:** Selesai

## G.6 Penanganan Hasil dan Kegagalan UPDATE

**Hasil pemeriksaan kode:**

- Record tidak ditemukan atau tidak dapat diperiksa: Ditangani
- Kueri UPDATE gagal disiapkan: Ditangani
- Eksekusi UPDATE gagal: Ditangani
- Eksekusi UPDATE berhasil: Ditangani
- Nilai masukan dipertahankan ketika gagal: Ya
- Statement ditutup: Ya
- Kode CREATE P13 tetap dipertahankan: Ya

**Catatan hasil pemeriksaan:**

Cabang UPDATE berada pada `elseif ($aksiForm === "update")`, cabang CREATE (INSERT) tetap pada `else`.
Pengujian CREATE setelah P14: data tersimpan dengan pesan "Data berhasil disimpan ke database."

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## H.1 Memahami Pola PRG

- Metode pengiriman formulir: POST
- Metode setelah redirect: GET
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`
- Penyimpanan pesan sementara: Session

**Hasil pemeriksaan aktual:**

Pemrosesan POST berada sebelum HTML. Setiap permintaan POST diakhiri `header("Location: ...")` dan
`exit` (respons HTTP 302). Memuat ulang halaman tidak mengirim ulang data.

**Status:** Selesai

## H.2 Penentuan Tujuan Redirect

- Variabel pemeriksaan: `$updateGagal`
- Kondisi: Aksi `update` dan terdapat pesan kesalahan.
- Tujuan ketika UPDATE gagal: `index.php?id={id}#contact`
- Tujuan ketika UPDATE berhasil: `index.php#contact`
- Fungsi redirect: `header()`
- Penghentian pemrosesan: `exit`

**Hasil pemeriksaan aktual:**

Redirect hanya ada satu kali di akhir blok POST. Terverifikasi: UPDATE valid → `index.php#contact`;
validasi gagal pada `id=2` → `index.php?id=2#contact`; record tidak ada (`id=999`) → `index.php?id=999#contact`.

**Status:** Selesai

**Catatan kendala:** Tidak ada.

## H.3 Pemertahanan Konteks Edit

**Hasil pemeriksaan kode:**

- Kondisi kegagalan UPDATE: Sesuai
- Primary key disertakan pada tujuan redirect ketika gagal: Ya
- Tujuan redirect ketika gagal: `index.php?id={id}#contact`
- Tujuan redirect ketika berhasil: `index.php#contact`

**Catatan hasil pemeriksaan:**

Kegagalan validasi, record tidak ditemukan, kegagalan persiapan statement, dan kegagalan eksekusi
semuanya mengisi `form_errors`, sehingga pengguna kembali ke konteks edit selama `id` valid.

**Status:** Selesai

## H.4 Penampilan Flash Message

- Variabel pesan kesalahan: `$errors`
- Variabel pesan keberhasilan: `$statusValidasi`
- Tampilan pesan kesalahan: `form-feedback-error`
- Tampilan pesan keberhasilan: `form-feedback-success`
- Fungsi penanganan keluaran: `bersihkan()`

**Hasil pemeriksaan aktual:**

- Pesan kesalahan: Tersedia
- Pesan keberhasilan: Tersedia
- Posisi pesan: Sebelum formulir

**Status:** Selesai

## H.5 Pengelolaan Flash Message dan Session

**Hasil pemeriksaan aktual:**

- Pengambilan `form_errors`: Sesuai
- Pengambilan `status_validasi`: Sesuai
- Pengambilan `old_input`: Sesuai
- Pemeriksaan `hasOldInput`: Sesuai
- Pengambilan `blokir_form`: Sesuai
- Penghapusan session setelah diambil: Sesuai

**Status:** Selesai

**Catatan kendala:** Tidak ada. Pesan hanya tampil sekali: setelah halaman dimuat ulang, pesan sukses,
pesan galat, dan nilai lama tidak muncul lagi.

## I.1 Penyimpanan Nilai Masukan ke Session

**Hasil pemeriksaan kode:**

- Validasi gagal: Tersedia
- Record tidak ditemukan: Tersedia
- Kueri UPDATE gagal disiapkan: Tersedia
- Eksekusi UPDATE gagal: Tersedia

**Catatan hasil pemeriksaan:**

`$_SESSION["old_input"] = $oldInput;` ada pada keempat kondisi gagal tersebut dan tidak diulang di luar
kondisi kegagalan.

**Status pemeriksaan:** Sesuai

**Catatan kendala:** Tidak ada.

## I.2 Pengambilan Nilai Masukan dari Session

**Hasil pemeriksaan kode:**

- Pengambilan `$oldInput`: Sesuai
- Deklarasi `$hasOldInput`: Sesuai (`isset($_SESSION["old_input"])`)
- Penghapusan `$_SESSION["old_input"]`: Sesuai
- Urutan penempatan kode: Sesuai (sebelum penentuan sumber nilai formulir)

**Catatan hasil pemeriksaan:**

Pengambilan, deklarasi `$hasOldInput`, dan `unset` berada setelah blok POST dan sebelum `$nilaiForm`.

**Status pemeriksaan:** Sesuai

**Catatan kendala:** Tidak ada.

## I.3 Penentuan Sumber Nilai Formulir

**Hasil pemeriksaan kode:**

- `$nilaiForm` menggunakan `$dataEdit` ketika record ditemukan dan tidak terdapat old input: Sesuai
- `$nilaiForm` menggunakan `$oldInput` ketika old input tersedia: Sesuai
- `$minatForm` menggunakan sumber nilai yang sesuai: Sesuai

**Catatan hasil pemeriksaan:**

`$nilaiForm = ($recordDitemukan && !$hasOldInput) ? $dataEdit : $oldInput;` dan `$minatForm` memakai
kondisi yang sama. Setelah gagal, formulir memakai input terakhir; setelah dimuat ulang, kembali ke data basis data.

**Status pemeriksaan:** Sesuai

**Catatan kendala:** Tidak ada.

## I.4 Pengujian Pemertahanan Nilai Formulir

**Data record yang diuji:**

- ID record: 2 (data uji)
- Nama: Citra Kirana

**Hasil pengujian:**

| Elemen formulir      | Hasil tampilan |
| -------------------- | -------------- |
| Nama                 | Sesuai         |
| Email                | Sesuai         |
| Semester             | Sesuai         |
| Tanggal              | Sesuai         |
| Radio jenis pesan    | Sesuai         |
| Checkbox minat       | Sesuai         |
| Select program studi | Sesuai         |
| Pesan                | Sesuai         |

**Catatan hasil pengujian:**

UPDATE dikirim dengan semester `0` (tidak valid), jenis pesan `saran`, minat `CSS`, prodi `SI`, pesan
`Cheese puff`. Setelah kembali ke `index.php?id=2#contact`, pesan "Semester harus berupa angka 1 sampai
14." tampil dan seluruh nilai yang dikirim tampil kembali; data di basis data tidak berubah.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.

## I.5 Pengujian Primary Key dan Record Tidak Ditemukan

**Hasil pengujian primary key tidak valid:**

- ID yang diuji: GET `0`, `-90`, `abc`; POST `abc`, `0`, `-5`, `1 OR 1=1`, kosong
- Pesan kesalahan: Ditampilkan
- Formulir: GET → formulir tampil tanpa tombol pengiriman; POST → diblokir (`$blokirForm`)

**Hasil pengujian record tidak ditemukan:**

- ID yang diuji: 6 (GET) dan 999 (POST)
- Pesan kesalahan: Ditampilkan ("Data dengan ID tersebut tidak ditemukan." / "Data yang akan diubah
  tidak ditemukan atau tidak dapat diperiksa.")
- Formulir edit: Ditampilkan
- Tombol Simpan Perubahan: Tidak ditampilkan

**Catatan hasil pengujian:**

Pada record tidak ditemukan, input tersembunyi `aksi` dan `id` juga tidak dikirim. Tidak ada record baru
yang terbentuk.

**Status pengujian:** Berhasil

**Catatan kendala:** Tidak ada.

## J.1 Memastikan Pemisahan Aksi Formulir

**Hasil pemeriksaan formulir tambah:**

- Nilai `aksi`: tambah
- Primary key: Tidak dikirimkan

**Hasil pemeriksaan formulir edit:**

- Nilai `aksi`: update
- Primary key: 1 (record uji)

**Hasil pemeriksaan record tidak ditemukan:**

- Aksi UPDATE: Tidak dikirimkan
- Primary key UPDATE: Tidak dikirimkan

**Catatan hasil pemeriksaan:**

Pemisahan diperiksa pada kode sumber halaman. POST tanpa `aksi` ditolak sehingga tidak diproses sebagai
penambahan data.

**Status:** Selesai

## J.2 Memastikan Formulir Edit Berdasarkan Record

**Hasil pemeriksaan record ditemukan:**

- Data awal formulir: Ditampilkan
- Tombol Simpan Perubahan: Ditampilkan
- Tautan Batal: Ditampilkan

**Hasil pemeriksaan record tidak ditemukan:**

- Pesan data tidak ditemukan: Ditampilkan
- Tombol pengiriman formulir: Tidak ditampilkan

**Hasil pemeriksaan mode tambah:**

- Tombol Kirim: Ditampilkan
- Tombol Batal: Ditampilkan

**Catatan hasil pengujian:**

Seluruh kondisi sesuai dengan `$modeEdit && $recordDitemukan` dan `!$modeEdit`.

**Status:** Selesai

## J.3 Menerapkan dan Menguji Kondisi Penampilan Formulir

- Kondisi penampilan: `if (!$blokirForm)`
- Pengujian kondisi normal: Formulir ditampilkan
- Pengujian `$blokirForm` aktif: Formulir disembunyikan (diuji melalui POST dengan aksi/ID tidak valid)
- Setelah dimuat ulang: Formulir ditampilkan kembali
- Perintah pengujian sementara `$blokirForm = true`: Tidak digunakan, sehingga tidak ada pada kode akhir

**Catatan hasil pengujian:**

`<?php if (!$blokirForm): ?>` ditempatkan sebelum `<form>` dan `<?php endif; ?>` tepat setelah `</form>`.

**Status:** Selesai

## J.4 Memverifikasi Hasil UPDATE melalui READ

**Data record yang diuji:**

- ID record: 1 (data uji)
- Nama sebelum UPDATE: Andi Arief
- Nama setelah UPDATE: Andi Baru

**Hasil pengujian:**

- Proses UPDATE: Berhasil
- Pesan keberhasilan: Ditampilkan ("Perubahan data berhasil disimpan.")
- Data terbaru pada READ: Ditampilkan
- Kesesuaian data hasil READ: Sesuai

**Catatan hasil pengujian:**

Delapan atribut berhasil diperbarui (nama, email, semester, tanggal, jenis pesan, minat, prodi, pesan).
Record lain tidak berubah, dan setelah halaman dimuat ulang data baru tetap tampil sementara pesan sukses
hilang.

**Status:** Berhasil

**Catatan kendala:** Tidak ada.
