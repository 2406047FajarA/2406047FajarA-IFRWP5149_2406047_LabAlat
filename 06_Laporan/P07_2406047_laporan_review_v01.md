# LAPORAN PRAKTIKUM PERTEMUAN 7
## SEQUENCE DIAGRAM: INTERAKSI OBJEK BERDASARKAN SKENARIO DAN KANDIDAT CLASS

- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
- **Nama Mahasiswa:** Fajar Alamsyah
- **NIM:** 2406047
- **Kelas:** Informatika B
- **Tanggal Praktikum:** 18-12-2026

---

## 1. Tujuan Praktikum
1. Menentukan aktor, objek, dan *lifeline* *sequence diagram* dari baris Aktor tabel skenario dan dari kandidat *class* Pertemuan 7, dengan nama objek ditulis persis sama dengan nama *class*, misalnya `:Peralatan`, `:Peminjaman`, dan `:Pengembalian` (Indikator 6.1).
2. Menyusun pesan secara berurutan dari atas ke bawah mengikuti urutan langkah pada tabel skenario, dengan satu langkah Kegiatan menjadi pesan dari pengirimnya dan satu langkah Respon sistem menjadi pesan ke objek yang bertanggung jawab atau pesan balasan (Indikator 6.2).
3. Menggambarkan relasi *include* sebagai fragmen `ref` yang merujuk *sequence* *use case* yang disertakan, relasi *alternative* sebagai fragmen `alt` dengan dua operand ber-*guard*, dan relasi *extend* sebagai fragmen `opt` yang memuat *condition* dan *extension point* (Indikator 6.2).
4. Menggambarkan *activation bar* yang menempel pada *lifeline* dan pesan balasan berpanah terbuka dengan garis putus-putus pada titik pengembalian hasil yang tepat (Indikator 6.1).
5. Memeriksa konsistensi setiap pesan dengan kandidat *class*, yaitu *method* yang dipanggil pada label pesan benar-benar ada pada kompartemen *method* *class* tujuannya (Indikator 6.3).
6. Menggambar *sequence diagram* `LAB-UC06` secara mandiri, membandingkannya dengan berkas pembanding, dan mencatat perbedaan serta perbaikannya pada logbook (Indikator 6.2 dan 6.3).

---

## 2. Struktur Workspace dan Daftar Berkas
Seluruh berkas sumber (`.drawio`) dan hasil ekspor (`.png`) disimpan di dalam folder `IFRWP5149_2406047_LabAlat/04_model_analisis/P07/` tanpa menimpa berkas pertemuan sebelumnya:

### A. Folder `P07/LAB/`
1. `P07_2406047_LAB_class_v01.drawio` & `.png` (perangkat pendamping)
2. `P07_2406047_LAB_sequence_peminjaman_v01.drawio` & `.png` (Sumber: `LAB-UC03`)
3. `P07_2406047_LAB_sequence_pengembalian_v01.drawio` & `.png` (Sumber: `LAB-UC11`)
4. `P07_2406047_LAB_sequence_keputusan_v01.drawio` & `.png` (Sumber: `LAB-UC06` – Tugas Mandiri)

### B. Folder `P07/SIA/`
1. `P07_2406047_SIA_class_v01.drawio` & `.png` (perangkat pendamping)
2. `P07_2406047_SIA_sequence_v01.drawio` & `.png` (Sumber: `SIA-UC08` sampai `SIA-UC09`)

---

## 3. Pembahasan & Metadata Studi Kasus LAB

### 3.1 Sequence Diagram Ajukan Peminjaman (`LAB-UC03`)
- **Tabel skenario sumber:** Tabel 5.1 (`LAB-UC03`), `LAB-UC04` (*include*), `LAB-UC05` (*extend*).
- **Peserta (*Lifeline*):** `Peminjam`, `:Sistem Peminjaman`, `:Peminjaman`, `:Peralatan`.
- **Method & Fragmen:** `periksaKetersediaan()` pada `:Peralatan` (di dalam fragmen `ref Periksa Ketersediaan (LAB-UC04)`), pesan ke diri sendiri `memeriksa kelengkapan isian` pada `:Sistem Peminjaman`, `ajukan()` pada `:Peminjaman` (menyimpan status `Menunggu Keputusan`), dua fragmen `alt` (ketersediaan peralatan & kelengkapan isian), serta fragmen `opt` `[mahasiswa memilih cetak]` dengan *extension point* `Bukti pengajuan tersedia`.
- **Ringkasan Alur:** Peminjam memilih peralatan, sistem memeriksa ketersediaan (`ref`), lalu menampilkan cabang alternatif bila peralatan tidak tersedia. Peminjam mengisi tanggal dan keperluan, sistem memeriksa kelengkapan isian (pesan ke diri sendiri) beserta `alt` kelengkapan isian, menyimpan pengajuan lewat `ajukan()` dengan pesan balasan nomor pengajuan, dan menyediakan opsi cetak bukti (`opt`).

### 3.2 Sequence Diagram Catat Pengembalian Peralatan (`LAB-UC11`)
- **Tabel skenario sumber:** Tabel 5.12 (`LAB-UC11`) dan Tabel 5.13 (`LAB-UC12`).
- **Peserta (*Lifeline*):** `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Pengembalian`, `:Peminjaman`, `:Peralatan`.
- **Method & Fragmen:** Fragmen `ref Periksa Kondisi Peralatan (LAB-UC12)` memanggil `periksaKondisi()` pada `:Peralatan`, fragmen `alt` untuk status bukan `Dipinjam`, fragmen `alt` untuk kondisi `Rusak Ringan` atau `Rusak Berat` (menandai kondisi tanpa denda), serta `catatPengembalian()` pada `:Pengembalian` dan pembaruan status peminjaman menjadi `Selesai`.

### 3.3 Sequence Diagram Proses Keputusan Peminjaman (`LAB-UC06` – Tugas Mandiri)
- **Tabel skenario sumber:** Tabel 5.10 (`LAB-UC06`).
- **Peserta (*Lifeline*):** `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Peminjaman`.
- **Method & Fragmen:** Pengambilan daftar pengajuan berstatus `Menunggu Keputusan`, fragmen `alt` untuk pengajuan yang tidak ditemukan atau statusnya sudah berubah, dan fragmen `alt` keputusan dengan operand `[petugas menyetujui]` (memanggil `prosesKeputusan()` dan mengubah status menjadi `Disetujui`) serta operand `[petugas menolak]` (mengubah status menjadi `Ditolak`).

---

## 4. Catatan Perbandingan Tugas Mandiri (`LAB-UC06`)

| Aspek yang Dibandingkan | Hasil Pengerjaan Mandiri Awal | Berkas Pembanding Lampiran | Perbaikan yang Dilakukan |
| :--- | :--- | :--- | :--- |
| **Lifeline & Peserta** | `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Peminjaman` | `Petugas Laboratorium`, `:Sistem Peminjaman`, `:Peminjaman` | Sudah sesuai, tanpa menambahkan aktor yang tidak terlibat. |
| **Fragmen `alt`** | Memuat cabang keputusan setuju dan tolak | Memuat `alt` pengajuan tidak ditemukan/status berubah dan `alt` keputusan (`[petugas menyetujui]` / `[petugas menolak]`) | Menambahkan fragmen `alt` validasi status pengajuan agar semua skenario alternatif tertangani. |
| **Method & Status** | `<Sesuaikan kondisi awal Anda>` | Memanggil `prosesKeputusan()` pada `:Peminjaman` dengan status baku `Menunggu Keputusan`, `Disetujui`, `Ditolak` | Menyesuaikan penamaan method dan label status agar konsisten dengan kandidat *class* Pertemuan 7. |

---

## 5. Pembahasan & Metadata Tugas SIA (`SIA-UC08` sampai `SIA-UC09`)

### 5.1 Metadata Diagram SIA
- **Nama Berkas:** `P07_2406047_SIA_sequence_v01.drawio` dan `P07_2406047_SIA_sequence_v01.png`
- **Sumber alur:** Skenario `SIA-UC08` (Input Nilai Mata Kuliah) dan `SIA-UC09` (Lihat KHS) Pertemuan 5, serta *activity diagram* SIA Pertemuan 6.
- **Peserta (*Lifeline*):** `Dosen`, `:Sistem Hasil Studi`, `:Nilai Mata Kuliah`, `Admin Akademik`, `Mahasiswa` (`KHS` tidak digambar sebagai *lifeline* karena merupakan dokumen keluaran hasil baca).
- **Method & Fragmen:** `ambilMataKuliahDiampu(idDosen)`, `periksaRentangNilai(nilai)`, `inputNilai(nilai, status: belum terpublikasi)`, `publikasikan()`, `ambilDaftarSemesterTerpublikasi(nim)`, `ambilNilaiSemester(nim, semester)`, serta dua fragmen `alt` (`[nilai dalam rentang yang sah]` / `[nilai di luar rentang yang sah]` dan `[semester sudah dipublikasikan]` / `[semester belum dipublikasikan]`).

### 5.2 Pemetaan Urutan Pesan Diagram SIA
Berdasarkan *sequence diagram* SIA yang telah dikerjakan:

1. **Input Nilai Mata Kuliah (`SIA-UC08`)**
   - `Dosen` -> `:Sistem Hasil Studi`: `1. membuka fungsi input nilai`
   - `:Sistem Hasil Studi` -> `:Nilai Mata Kuliah`: `2. ambilMataKuliahDiampu(idDosen)` dan balasan `daftar mata kuliah yang diampu`
   - `:Sistem Hasil Studi` -> `Dosen`: `3. menampilkan daftar mata kuliah yang diampu`
   - `Dosen` -> `:Sistem Hasil Studi`: `4. memilih mata kuliah dan mahasiswa`
   - `:Sistem Hasil Studi` -> `Dosen`: `5. menampilkan formulir input nilai`
   - `Dosen` -> `:Sistem Hasil Studi`: `6. mengisi dan mengirim nilai mahasiswa`
   - `:Sistem Hasil Studi` -> `:Nilai Mata Kuliah`: `7. periksaRentangNilai(nilai)` dan balasan `hasil validasi rentang nilai`
   - **Fragmen `alt` (Validasi Rentang Nilai):**
     - Operand `[nilai dalam rentang yang sah]`: `:Sistem Hasil Studi` memanggil `8. inputNilai(nilai, status: belum terpublikasi)` ke `:Nilai Mata Kuliah`, menerima balasan `konfirmasi nilai tersimpan (belum terpublikasi)`, lalu mengirim `9. menampilkan konfirmasi penyimpanan nilai` ke `Dosen`.
     - Operand `[nilai di luar rentang yang sah]`: `:Sistem Hasil Studi` mengirim `menampilkan pesan nilai di luar rentang yang sah; minta input ulang` ke `Dosen`.
2. **Pengesahan dan Publikasi Nilai**
   - `Admin Akademik` -> `:Sistem Hasil Studi`: `10. memeriksa dan mengesahkan nilai mata kuliah`
   - `:Sistem Hasil Studi` -> `:Nilai Mata Kuliah`: `11. publikasikan()` dan balasan `status nilai berubah menjadi terpublikasi`
   - `:Sistem Hasil Studi` -> `Admin Akademik`: `12. menampilkan konfirmasi publikasi nilai`
   - `:Sistem Hasil Studi` -> `Mahasiswa`: `13. mengirim pemberitahuan hasil studi`
3. **Lihat KHS (`SIA-UC09`)**
   - `Mahasiswa` -> `:Sistem Hasil Studi`: `14. membuka fungsi lihat KHS`
   - `:Sistem Hasil Studi` -> `:Nilai Mata Kuliah`: `15. ambilDaftarSemesterTerpublikasi(nim)` dan balasan `daftar semester`
   - `:Sistem Hasil Studi` -> `Mahasiswa`: `16. menampilkan daftar semester`
   - `Mahasiswa` -> `:Sistem Hasil Studi`: `17. memilih semester`
   - `:Sistem Hasil Studi` -> `:Nilai Mata Kuliah`: `18. ambilNilaiSemester(nim, semester)` dan balasan `data mata kuliah, nilai, dan IPS`
   - **Fragmen `alt` (Status Publikasi Semester):**
     - Operand `[semester sudah dipublikasikan]`: `:Sistem Hasil Studi` mengirim `19. menampilkan KHS (daftar mata kuliah, nilai, dan indeks prestasi semester)` ke `Mahasiswa`.
     - Operand `[semester belum dipublikasikan]`: `:Sistem Hasil Studi` mengirim `menampilkan pesan nilai semester belum dipublikasikan` ke `Mahasiswa`.

---

## 6. Checklist Penilaian Mandiri (Bagian C.4)
- ✅ Satu diagram digambar untuk satu *use case*, dan judul diagram menyebut ID serta nama *use case* sumbernya.
- ✅ Urutan pesan dari atas ke bawah sama dengan urutan nomor langkah pada tabel skenario sumber, termasuk posisi cabang *alternative* terhadap langkah tempat cabang terjadi.
- ✅ Setiap *lifeline* objek tertelusur ke kandidat *class* dengan nama yang sama persis, termasuk tanda titik dua pada nama objek.
- ✅ Aktor pada diagram sama persis dengan baris Aktor pada tabel skenario *use case* yang digambar.
- ✅ *Method* yang dipanggil pada label pesan ada pada kompartemen *method* *class* tujuan di kandidat *class* (Indikator 6.3).
- ✅ Relasi *include* digambar sebagai fragmen `ref` dengan nama *use case* yang disertakan tertulis di dalam bingkai.
- ✅ Fragmen `alt` mempunyai dua operand, setiap operand mempunyai *guard* dalam kurung siku `[...]`, dan tepat satu operand berjalan untuk setiap keadaan.
- ✅ Fragmen `opt` memuat *condition* dalam kurung siku dan *extension point* dari relasi *extend* yang bersangkutan.
- ✅ Pesan balasan digambar putus-putus dengan mata panah terbuka pada titik hasil tersedia, dan tidak tertukar dengan pesan sinkron.
- ✅ *Activation bar* menempel pada *lifeline* yang benar dan rentangnya sejalan dengan pesan yang dikerjakan *lifeline* tersebut.
- ✅ Label pesan menyebut data atau status secara eksplisit, misalnya status `Menunggu Keputusan`, `Disetujui`, `Ditolak`, `Selesai`, `belum terpublikasi`, dan `terpublikasi`.
- ✅ Bukti pengajuan, `KHS`, dan laporan tidak digambar sebagai *lifeline*, melainkan sebagai pesan hasil kepada aktor.
- ✅ Berkas disimpan pada folder `04_model_analisis/P07` dengan nama resmi dan disertai ekspor PNG serta logbook perbaikan.