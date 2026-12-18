# LAPORAN PRAKTIKUM PERTEMUAN 9
## COMPONENT DIAGRAM: DARI CLASS DAN PACKAGE KE KOMPONEN PERANGKAT LUNAK

- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
- **Nama Mahasiswa:** Fajar Alamsyah
- **NIM:** 2406047
- **Kelas:** Informatika B
- **Tanggal Praktikum:** 18-12-2026

---

## 1. Tujuan Praktikum
1. Menentukan komponen perangkat lunak studi kasus LAB dari *package* dan *class diagram* Pertemuan 8 serta objek antarmuka *sequence* Pertemuan 7, tanpa mengarang fungsi baru (Indikator 9.1).
2. Menulis setiap komponen dengan stereotype `<<component>>`, nama komponen, ikon komponen, dan isi *class* atau sumber dokumennya (Indikator 9.1).
3. Menentukan *provided interface* dan *required interface* setiap komponen, dengan operasi *interface* sama persis dengan nama *method class* Pertemuan 8 (Indikator 9.1).
4. Menghubungkan *required interface* ke *provided interface* dengan *assembly connector* dan menggambar *port* pada batas komponen untuk *interface* yang dilaluinya (Indikator 9.2).
5. Menentukan dependensi antar komponen dengan arah panah dari komponen pemakai ke komponen penyedia, beserta alasan tertulis untuk setiap dependensi (Indikator 9.2).
6. Menggambar *component diagram* SIA dari *package* `Akademik` dan objek antarmuka `:Sistem Hasil Studi`, dengan pengelompokan komponen dan *interface* beralasan tertulis, lalu merevisi diagram LAB sendiri berdasarkan *checklist* Bagian C.4 dan mencatat perubahan pada logbook (Indikator 9.1 dan 9.2).

---

## 2. Struktur Workspace dan Daftar Berkas
Seluruh berkas sumber (`.drawio`) dan hasil ekspor (`.png`) disimpan di dalam folder `IFRWP5149_2406047_LabAlat/04_model_analisis/P09/` tanpa menimpa berkas pertemuan sebelumnya:

### A. Folder `P09/LAB/`
1. `P09_2406047_LAB_component_v01.drawio` & `.png`

### B. Folder `P09/SIA/`
1. `P09_2406047_SIA_component_v01.drawio` & `.png`

---

## 3. Pembahasan & Metadata Studi Kasus LAB

### 3.1 Pemetaan Komponen LAB dari Dokumen
| Komponen | Sumber Dokumen | Isi dan Interface | Alasan Pengelompokan |
| :--- | :--- | :--- | :--- |
| **Antarmuka Peminjaman** | Objek antarmuka `:Sistem Peminjaman`, *sequence* Pertemuan 7 | Tidak memuat *class* domain; membutuhkan `Layanan Peminjaman` | Antarmuka adalah titik masuk pemakai ke sistem pada *sequence*, sehingga menjadi komponen tersendiri yang hanya membutuhkan layanan, tidak menyediakannya. |
| **Pengelola Peminjaman** | *Class* `Peminjaman` dan `Pengembalian`, *package* `LabAlat`, Pertemuan 8 | Menyediakan `Layanan Peminjaman`; membutuhkan `Layanan Peralatan` | `Pengembalian` adalah kejadian atas satu peminjaman dan terikat *composition* pada `Peminjaman`, sehingga keduanya satu kesatuan tanggung jawab pengelolaan peminjaman. |
| **Pengelola Peralatan** | *Class* `Peralatan`, *package* `LabAlat`, Pertemuan 8 | Menyediakan `Layanan Peralatan` | `Peralatan` ada secara mandiri di luar peminjaman dan dikelola tersendiri, sehingga menjadi komponen penyedia yang tidak bergantung pada komponen peminjaman. |

### 3.2 Interface, Operasi, Port, dan Dependency LAB
- **`Layanan Peminjaman`** (soket pada `Antarmuka Peminjaman`, bola dan *port* pada batas kiri `Pengelola Peminjaman`): operasi `ajukan()`, `prosesKeputusan()`, `catatPengembalian()`.
- **`Layanan Peralatan`** (soket pada `Pengelola Peminjaman`, bola pada `Pengelola Peralatan`): operasi `tambah()`, `ubah()`, `hapus()`, `periksaKetersediaan()`, `periksaKondisi()`.
- **Dependency (`<<dependency>>`):**
  - `Antarmuka Peminjaman` -> `Pengelola Peminjaman`
  - `Pengelola Peminjaman` -> `Pengelola Peralatan`

---

## 4. Pembahasan & Metadata Tugas SIA

### 4.1 Metadata Component Diagram SIA
- **Nama Berkas:** `P09_2406047_SIA_component_v01.drawio` dan `P09_2406047_SIA_component_v01.png`
- **Sumber Dokumen:** *Package* `Akademik` dan *class* `Mahasiswa` serta `Nilai Mata Kuliah` Jobsheet Pertemuan 8, serta objek antarmuka `:Sistem Hasil Studi` *sequence* Jobsheet Pertemuan 7.

### 4.2 Pemetaan Komponen SIA
Sesuai dengan *component diagram* SIA yang telah dikerjakan:

| Komponen | Sumber Dokumen | Isi dan Interface | Alasan Pengelompokan |
| :--- | :--- | :--- | :--- |
| **Antarmuka Hasil Studi** | Objek antarmuka `:Sistem Hasil Studi` (*sequence* Pertemuan 7) | Membutuhkan: `Layanan Nilai` | Titik masuk interaksi pengguna pada *sequence diagram* Pertemuan 7 yang hanya membutuhkan layanan, tidak menyediakannya. |
| **Pengelola Nilai** | *Class* `Nilai Mata Kuliah`, *package* `Akademik` (Pertemuan 8) | Menyediakan: `Layanan Nilai`<br>Membutuhkan: `Layanan Mahasiswa` | Bertanggung jawab atas proses bisnis penyimpanan, input nilai, dan pengelolaan status publikasi nilai mata kuliah. |
| **Pengelola Mahasiswa** | *Class* `Mahasiswa`, *package* `Akademik` (Pertemuan 8) | Menyediakan: `Layanan Mahasiswa` | Data induk mahasiswa ada dan dikelola secara mandiri terpisah dari transaksi nilai. |

### 4.3 Interface, Operasi, Port, Dependency, dan Batasan Dokumen SIA
- **`Layanan Nilai`** (soket pada `Antarmuka Hasil Studi`, bola dan *port* pada batas kiri `Pengelola Nilai`): operasi `inputNilai(nilai: int)` dan `publikasikan()`.
- **`Layanan Mahasiswa`** (soket pada `Pengelola Nilai`, bola pada `Pengelola Mahasiswa`): operasi `tambah()`, `ubah()`, dan `hapus()`.
- **Assembly Connector:** Menghubungkan soket *required interface* ke bola *provided interface* pada `Layanan Nilai` dan `Layanan Mahasiswa`.
- **Dependency (`<<dependency>>`):**
  - `Antarmuka Hasil Studi` -> `Pengelola Nilai`: antarmuka membutuhkan layanan nilai untuk memproses interaksi pengguna.
  - `Pengelola Nilai` -> `Pengelola Mahasiswa`: pengelolaan nilai bergantung pada data mahasiswa yang disediakan oleh `Pengelola Mahasiswa`.
- **Catatan Batasan Dokumen:** `KHS` tidak digambar sebagai komponen karena merupakan dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`. `Kalender Akademik` tetap menjadi keputusan terbuka sehingga tidak digambar sebagai komponen. Operasi *interface* sama persis dengan *method class* Pertemuan 8 termasuk parameter `inputNilai(nilai: int)`.

---

## 5. Checklist Penilaian Mandiri (Bagian C.4)
- ✅ Setiap komponen tertelusur ke *package* dan *class* Pertemuan 8 atau objek antarmuka *sequence* Pertemuan 7, tanpa fungsi baru yang dikarang (Indikator 9.1).
- ✅ Setiap komponen ditulis dengan stereotype `<<component>>`, nama komponen, ikon komponen, dan isi *class* atau sumber dokumennya (Indikator 9.1).
- ✅ Pengelompokan *class* ke dalam komponen mempunyai alasan tertulis yang tertelusur ke tanggung jawab *class* pada dokumen (Indikator 9.1).
- ✅ *Provided interface* digambar sebagai bola dan *required interface* sebagai soket, dengan nama *interface* yang sama persis pada pasangan kebutuhan dan penyediaannya (Indikator 9.1).
- ✅ Operasi setiap *interface* sama persis dengan nama *method class* Pertemuan 8, termasuk parameter `inputNilai(nilai: int)` pada tugas SIA (Indikator 9.1).
- ✅ *Assembly connector* menghubungkan setiap soket ke bola pasangannya, dan tidak ada soket yang menggantung tanpa penyedia (Indikator 9.2).
- ✅ *Dependency* digambar putus-putus berlabel `<<dependency>>` dari komponen pemakai ke komponen penyedia, dengan alasan tertulis untuk setiap dependensi (Indikator 9.2).
- ✅ *Port* digambar sebagai kotak kecil pada batas komponen penyedia utama dan dilalui garis *interface* yang bersangkutan (Indikator 9.2).
- ✅ `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai komponen, dan `Kalender Akademik` tidak digambar sebagai komponen pada tugas SIA (Indikator 9.1).
- ✅ *Artifact*, *manifestation*, dan *delegation connector* tidak digambar pada diagram final pertemuan ini (Indikator 9.1 dan 9.2).
- ✅ Nama berkas dan folder penyimpanan sesuai pola `P09`, dan ekspor PNG menyertai setiap berkas `.drawio`.