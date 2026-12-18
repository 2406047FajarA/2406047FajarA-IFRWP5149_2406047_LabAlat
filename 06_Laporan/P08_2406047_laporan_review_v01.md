# LAPORAN PRAKTIKUM PERTEMUAN 8
## CLASS DIAGRAM DESAIN: DARI KEBUTUHAN DAN SKENARIO KE MODEL DESAIN

- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
- **Nama Mahasiswa:** Fajar Alamsyah
- **NIM:** 2406047
- **Kelas:** Informatika B
- **Tanggal Praktikum:** 18-12-2026

---

## 1. Tujuan Praktikum
1. Menentukan *class*, atribut, *method*, dan *visibility* dari kebutuhan dan tabel skenario (Pertemuan 3–5) serta *sequence diagram* Pertemuan 7, dengan atribut ditulis *private* (`-`) dan *method* ditulis *public* (`+`) (Indikator 8.1).
2. Menentukan relasi *association* dan *composition* beserta multiplisitasnya, dengan alasan tertulis untuk setiap keputusan relasi dan multiplisitas (Indikator 8.2).
3. Membedakan *association*, *aggregation*, dan *composition* dengan uji ketergantungan daur hidup, dan menjelaskan mengapa tidak ada contoh *aggregation* pada kasus LAB (Indikator 8.2).
4. Menjelaskan mengapa tidak ada *generalization class* pada kasus LAB, dan mengapa *generalization* aktor serta *generalization use case* Pertemuan 4 tidak disalin menjadi *generalization class* (Indikator 8.1).
5. Mengelompokkan *class* ke dalam *package* dan menulis satu baris *responsibility* untuk setiap *class* (Indikator 8.1).
6. Merevisi *class diagram* LAB sendiri berdasarkan *checklist* Bagian C.4 dan *review*, lalu mencatat perubahan pada logbook (Indikator 8.1 dan 8.2).

---

## 2. Struktur Workspace dan Daftar Berkas
Seluruh berkas sumber (`.drawio`) dan hasil ekspor (`.png`) disimpan di dalam folder `IFRWP5149_2406047_LabAlat/04_model_analisis/P08/` tanpa menimpa berkas pertemuan sebelumnya:

### A. Folder `P08/LAB/`
1. `P08_2406047_LAB_class_v01.drawio` & `.png`

### B. Folder `P08/SIA/`
1. `P08_2406047_SIA_class_v01.drawio` & `.png`

---

## 3. Pembahasan & Metadata Studi Kasus LAB

### 3.1 Metadata Class Diagram Desain LAB
- **Package:** `LabAlat`
- **Daftar Class:** `Peralatan`, `Peminjaman`, dan `Pengembalian`.
- **Enumeration:**
  - `StatusPeminjaman`: `Menunggu Keputusan`, `Ditolak`, `Dipinjam`, `Selesai`.
  - `KondisiPeralatan`: `Baik`, `Rusak Ringan`, `Rusak Berat`.

### 3.2 Pemetaan Class, Atribut, Method, dan Responsibility LAB
| Class | Atribut (`private -`) | Method (`public +`) | Responsibility |
| :--- | :--- | :--- | :--- |
| **Peralatan** | `- ketersediaan: boolean`<br>`- kondisi: KondisiPeralatan`<br>`- keadaan: boolean` | `+ tambah(): void`<br>`+ ubah(): void`<br>`+ hapus(): void`<br>`+ periksaKetersediaan(): boolean`<br>`+ periksaKondisi(): KondisiPeralatan` | Menyimpan data peralatan dan ketersediaannya serta memeriksa ketersediaan dan kondisi. |
| **Peminjaman** | `- nomorPengajuan: String` *(penambahan tahap desain dari Tabel 5.1 langkah 6)*<br>`- status: StatusPeminjaman` | `+ ajukan(): void`<br>`+ prosesKeputusan(): void`<br>*(aturan: pengembalian hanya bila status Dipinjam; berakhir Selesai)* | Menyimpan pengajuan peminjaman dan statusnya serta memproses keputusan peminjaman. |
| **Pengembalian** | `- tanggalKembali: Date`<br>`- kondisiSaatKembali: KondisiPeralatan` | `+ catatPengembalian(): void` | Mencatat kejadian pengembalian beserta tanggal kembali dan kondisi peralatan. |

### 3.3 Keputusan Relasi dan Multiplisitas LAB
1. **Peminjaman ke Peralatan (*Association* – `merujuk peralatan yang dipinjam`):**
   - **Alasan Jenis Relasi:** `Peralatan` tetap bermakna dan dapat dipakai secara mandiri di luar peminjaman (`LAB-UC01` dan `LAB-UC02`).
   - **Multiplisitas:** `1` di ujung `Peralatan` dan `0..*` di ujung `Peminjaman`. Satu pengajuan merujuk tepat satu peralatan, dan satu peralatan dapat dirujuk oleh banyak peminjaman sepanjang waktu.
2. **Peminjaman ke Pengembalian (*Composition* – `mencatat pengembalian dari`):**
   - **Alasan Jenis Relasi:** `Pengembalian` tidak bermakna tanpa `Peminjaman` yang dikembalikannya (ketergantungan daur hidup).
   - **Multiplisitas:** `1` di ujung `Peminjaman` dan `0..1` di ujung `Pengembalian`. Setiap pengembalian adalah kejadian atas tepat satu peminjaman, dan satu peminjaman memiliki paling banyak satu pengembalian.
3. **Aggregation dan Generalization:**
   - Tidak ada contoh *aggregation* pada kasus LAB karena tidak ada hubungan keseluruhan–bagian yang longgar.
   - Tidak ada *generalization class* pada kasus LAB; *generalization* aktor (`Mahasiswa` dan `Dosen` ke `Peminjam`) serta *generalization use case* (`UC08`, `UC09`, `UC10` ke `UC02`) Pertemuan 4 tidak disalin menjadi *generalization class*.

---

## 4. Pembahasan & Metadata Tugas SIA

### 4.1 Metadata Class Diagram Desain SIA
- **Nama Berkas:** `P08_2406047_SIA_class_v01.drawio` dan `P08_2406047_SIA_class_v01.png`
- **Skenario Sumber:** `SIA-UC08` (Input Nilai Mata Kuliah), `SIA-UC09` (Lihat KHS), serta `SIA-UC10` sampai `SIA-UC13` (Kelola Data Mahasiswa).
- **Package:** `Akademik`
- **Daftar Class:** `Mahasiswa` dan `Nilai Mata Kuliah`.
- **Enumeration:** `StatusPublikasi` (`Belum Terpublikasi`, `Terpublikasi`).

### 4.2 Pemetaan Class, Atribut, Method, dan Responsibility SIA
Sesuai dengan *class diagram* SIA yang telah dikerjakan:

| Class | Atribut (`private -`) | Method (`public +`) | Responsibility |
| :--- | :--- | :--- | :--- |
| **Mahasiswa** | `- nim: String`<br>`- nama: String`<br>`- prodi: String` | `+ tambah(): void`<br>`+ ubah(): void`<br>`+ hapus(): void` | Menyimpan dan mengelola data induk mahasiswa (`tambah`, `ubah`, `hapus`). |
| **Nilai Mata Kuliah** | `- nilai: int`<br>`- statusPublikasi: StatusPublikasi` | `+ inputNilai(nilai: int): void`<br>`+ publikasikan(): void` | Menyimpan data nilai mata kuliah mahasiswa, menerima input nilai, serta mengelola status publikasi nilai. |

### 4.3 Keputusan Relasi, Multiplisitas, dan Batasan Dokumen SIA
- **Relasi (`Association` – `nilai milik mahasiswa`):** Menghubungkan `Nilai Mata Kuliah` ke `Mahasiswa` dengan multiplisitas `1` di ujung `Mahasiswa` dan `0..*` di ujung `Nilai Mata Kuliah`.
- **Alasan Multiplisitas:** Satu nilai adalah nilai dari tepat satu mahasiswa (`1`), dan satu mahasiswa dapat memiliki banyak nilai dari berbagai mata kuliah yang diambilnya sepanjang masa studi (`0..*`).
- **Catatan Batasan Dokumen (Tabel 9.5):**
  - `KHS` tidak digambar sebagai kotak *class* karena `KHS` merupakan dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah` (`SIA-UC09`).
  - `Kalender Akademik` tetap ditandai sebagai keputusan terbuka seperti pada Pertemuan 7.

---

## 5. Checklist Penilaian Mandiri (Bagian C.4)
- ✅ Setiap *class* tertelusur ke tabel skenario dan *sequence diagram* dengan nama yang sama persis (Indikator 8.1).
- ✅ Atribut setiap *class* hanya berasal dari data yang disebut dokumen; `status` Peminjaman persis empat nilai dokumen dan `kondisi` Peralatan persis tiga nilai dokumen (Indikator 8.1).
- ✅ *Method* setiap *class* sama dengan label pesan *sequence* Pertemuan 7 untuk *class* itu, yaitu `periksaKetersediaan()` dan `periksaKondisi()` pada `Peralatan`, `ajukan()` dan `prosesKeputusan()` pada `Peminjaman`, `catatPengembalian()` pada `Pengembalian`, serta `inputNilai()` dan `publikasikan()` pada `Nilai Mata Kuliah` (Indikator 8.1).
- ✅ Atribut ditulis *private* (`-`) dan *method* ditulis *public* (`+`) pada seluruh *class* (Indikator 8.1).
- ✅ Relasi *association* dan *composition* benar jenis dan arahnya, dengan alasan tertulis untuk *composition* `Peminjaman` dan `Pengembalian` (Indikator 8.2).
- ✅ Multiplisitas pada setiap ujung relasi sudah diisi beserta alasan tertulis, dan konsisten dengan keputusan multiplisitas Pertemuan 7 sendiri atau dengan perubahan yang beralasan (Indikator 8.2).
- ✅ Tidak ada *generalization class* dari *generalization* aktor atau *generalization use case* Pertemuan 4 (Indikator 8.2).
- ✅ `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai kotak *class* (Indikator 8.1).
- ✅ Setiap *class* berada dalam *package* yang benar (`LabAlat` untuk LAB, `Akademik` untuk SIA) dan mempunyai satu baris *responsibility* tertulis (Indikator 8.1).
- ✅ Nama berkas dan folder penyimpanan sesuai pola `P08`, dan ekspor PNG menyertai setiap berkas `.drawio`.