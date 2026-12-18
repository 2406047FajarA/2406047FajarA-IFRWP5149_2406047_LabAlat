# LAPORAN PRAKTIKUM PERTEMUAN 10
## DEPLOYMENT DIAGRAM: DARI KOMPONEN KE LINGKUNGAN IMPLEMENTASI

- **Mata Kuliah:** Praktikum Analisis dan Desain Berorientasi Objek (IFRWP5149)
- **Program Studi:** S1 Teknik Informatika – Institut Teknologi Garut
- **Nama Mahasiswa:** Fajar Alamsyah
- **NIM:** 2406047
- **Kelas:** Informatika B
- **Tanggal Praktikum:** 18-12-2026

---

## 1. Tujuan Praktikum
1. Menentukan *node* dan *execution environment* studi kasus LAB dari peran pemakai dan penyedia *interface* pada *component diagram* Pertemuan 9, tanpa mengarang infrastruktur yang tidak ditetapkan dokumen (Indikator 10.1).
2. Menentukan *artifact* yang memanifestasikan setiap komponen Pertemuan 9, dengan *manifestation* satu berbanding satu pada contoh ini dan nama *artifact* tanpa ekstensi berkas karangan (Indikator 10.1).
3. Menempatkan setiap *artifact* pada *node* dengan *deployment relation* beralasan tertulis, dan membedakan penempatan yang tertelusur ke dokumen dari contoh keputusan desain (Indikator 10.1).
4. Menggambar *communication path* antar *node* mengikuti arah dependensi komponen Pertemuan 9, dengan label generik tanpa nama protokol karangan (Indikator 10.2).
5. Menjelaskan mengapa *node* dan *artifact* basis data pada contoh ini adalah contoh keputusan desain yang tidak wajib digambar, karena dokumen tidak menetapkan penyimpanan persisten (Indikator 10.2).
6. Menggambar *deployment diagram* SIA dari komponen Pertemuan 9 tugas sendiri, dengan penempatan *artifact* pada *node* beralasan tertulis, lalu merevisi diagram LAB sendiri berdasarkan *checklist* Bagian C.4 dan mencatat perubahan pada logbook (Indikator 10.1 dan 10.2).

---

## 2. Struktur Workspace dan Daftar Berkas
Seluruh berkas sumber (`.drawio`) dan hasil ekspor (`.png`) disimpan di dalam folder `IFRWP5149_2406047_LabAlat/04_model_analisis/P10/` tanpa menimpa berkas pertemuan sebelumnya:

### A. Folder `P10/LAB/`
1. `P10_2406047_LAB_deployment_v01.drawio` & `.png`

### B. Folder `P10/SIA/`
1. `P10_2406047_SIA_deployment_v01.drawio` & `.png`

---

## 3. Pembahasan & Metadata Studi Kasus LAB

### 3.1 Pemetaan Komponen LAB ke Artifact dan Node
| Komponen Pertemuan 9 | Artifact | Node Penampung | Alasan Penempatan |
| :--- | :--- | :--- | :--- |
| **Antarmuka Peminjaman** | `Antarmuka Peminjaman` | `Perangkat Pengguna` (`<<device>>`) | Komponen antarmuka adalah titik masuk pemakai pada *sequence* Pertemuan 7, sehingga *artifact*-nya ditempatkan pada perangkat pemakai (keputusan desain contoh). |
| **Pengelola Peminjaman** | `Layanan Peminjaman` | `Server Aplikasi` (`<<executionEnvironment>>` `Lingkungan Eksekusi Aplikasi`) | `Pengelola Peminjaman` menyediakan `Layanan Peminjaman` untuk komponen antarmuka, sehingga *artifact*-nya dijalankan pada *node* penyedia layanan. |
| **Pengelola Peralatan** | `Layanan Peralatan` | `Server Aplikasi` (`<<executionEnvironment>>` `Lingkungan Eksekusi Aplikasi`) | `Pengelola Peralatan` menyediakan `Layanan Peralatan` untuk `Pengelola Peminjaman`. Keduanya ditempatkan pada server aplikasi yang sama pada contoh ini. |
| *(Tidak ada komponen)* | `Basis Data LabAlat` *(contoh keputusan desain)* | `Server Basis Data` *(contoh keputusan desain)* | Dokumen tidak menetapkan penyimpanan persisten, sehingga *artifact* dan *node* basis data hanya contoh keputusan desain (tidak wajib digambar). |

### 3.2 Relasi dan Jalur Komunikasi LAB
- **Manifestation (`<<manifest>>`):** Satu berbanding satu dari setiap *artifact* antarmuka dan layanan ke komponen Pertemuan 9 di bawahnya.
- **Deployment Relation (`<<deploy>>`):** Panah putus-putus berlabel `<<deploy>>` dari setiap *artifact* ke batas *node* yang menampungnya.
- **Communication Path:** Garis penghubung antar *node* berlabel generik `jalur komunikasi` dari `Perangkat Pengguna` ke `Server Aplikasi`, serta dari `Server Aplikasi` ke `Server Basis Data` (sebagai contoh keputusan desain).

---

## 4. Pembahasan & Metadata Tugas SIA

### 4.1 Metadata Deployment Diagram SIA
- **Nama Berkas:** `P10_2406047_SIA_deployment_v01.drawio` dan `P10_2406047_SIA_deployment_v01.png`
- **Sumber Komponen:** *Component diagram* SIA Pertemuan 9 milik sendiri (`Antarmuka Hasil Studi`, `Pengelola Nilai`, dan `Pengelola Mahasiswa`).

### 4.2 Pemetaan Komponen SIA ke Artifact dan Node
Sesuai dengan *deployment diagram* SIA yang telah dikerjakan:

| Komponen Pertemuan 9 | Artifact | Node Penampung | Alasan Penempatan |
| :--- | :--- | :--- | :--- |
| **Antarmuka Hasil Studi** | `Antarmuka Hasil Studi` | `Perangkat Pengguna` (`<<device>>`) | Artifact antarmuka ditempatkan pada perangkat pemakai sebagai titik masuk interaksi pengguna. Penempatan ini keputusan desain contoh; dokumen tidak menetapkan perangkatnya. |
| **Pengelola Nilai** | `Layanan Nilai` | `Server Aplikasi` (`<<executionEnvironment>>` `Lingkungan Eksekusi Aplikasi`) | Menyediakan `Layanan Nilai` bagi komponen antarmuka, sehingga dijalankan pada *node* penyedia layanan di dalam lingkungan eksekusi aplikasi. |
| **Pengelola Mahasiswa** | `Layanan Mahasiswa` | `Server Aplikasi` (`<<executionEnvironment>>` `Lingkungan Eksekusi Aplikasi`) | Menyediakan `Layanan Mahasiswa` bagi `Pengelola Nilai`, sehingga dijalankan bersama pada *node* penyedia layanan yang sama. |
| *(Tidak ada komponen)* | `Basis Data SIA` *(contoh keputusan desain)* | `Server Basis Data` *(contoh keputusan desain)* | Dokumen tidak menetapkan penyimpanan persisten, sehingga *artifact* ini tidak memanifestasikan komponen Pertemuan 9 dan *node* ini tidak wajib digambar. |

### 4.3 Relasi, Jalur Komunikasi, dan Batasan Dokumen SIA
- **Manifestation (`<<manifest>>`):**
  - `Antarmuka Hasil Studi` (*artifact*) -> `Antarmuka Hasil Studi` (*component*)
  - `Layanan Nilai` (*artifact*) -> `Pengelola Nilai` (*component*)
  - `Layanan Mahasiswa` (*artifact*) -> `Pengelola Mahasiswa` (*component*)
- **Deployment Relation (`<<deploy>>`):** Panah putus-putus berlabel `<<deploy>>` dari setiap *artifact* ke batas *node* yang menampungnya (`Perangkat Pengguna`, `Lingkungan Eksekusi Aplikasi` pada `Server Aplikasi`, dan `Server Basis Data`).
- **Communication Path:** Menghubungkan `Perangkat Pengguna` ke `Server Aplikasi` (dan ke `Server Basis Data` sebagai contoh) dengan label generik `jalur komunikasi` tanpa nama protokol karangan.
- **Catatan Batasan Dokumen:** `KHS` tidak digambar sebagai *artifact* karena merupakan dokumen keluaran hasil baca atas data `Mahasiswa` dan `Nilai Mata Kuliah`. `Kalender Akademik` tetap menjadi keputusan terbuka sehingga tidak digambar sebagai *artifact* atau *node*. Nama server, protokol, dan format berkas *artifact* merupakan keputusan desain, bukan ketetapan dokumen.

---

## 5. Checklist Penilaian Mandiri (Bagian C.4)
- ✅ Setiap *artifact* tertelusur ke komponen Pertemuan 9 dengan *manifestation* berlabel `<<manifest>>`, kecuali *artifact* basis data contoh yang ditandai keputusan desain (Indikator 10.1).
- ✅ Setiap *artifact* ditempatkan pada *node* dengan *deployment relation* berlabel `<<deploy>>` dan alasan tertulis untuk setiap penempatan (Indikator 10.1).
- ✅ *Node*, *device*, dan *execution environment* digambar dengan notasi yang benar dan nama yang ditandai sebagai keputusan desain (Indikator 10.1).
- ✅ Nama *artifact* ditulis tanpa ekstensi berkas karangan dan tanpa nama produk yang tidak ditetapkan dokumen (Indikator 10.1).
- ✅ *Communication path* menghubungkan *node* pemakai ke *node* penyedia mengikuti arah dependensi komponen Pertemuan 9, dengan label generik atau contoh protokol yang ditandai keputusan desain (Indikator 10.2).
- ✅ Lingkungan implementasi yang digambar konsisten dengan skenario dan komponen Pertemuan 9 mahasiswa sendiri, bukan menyalin topologi contoh tanpa alasan (Indikator 10.2).
- ✅ *Node* dan *artifact* basis data, bila digambar, ditandai contoh keputusan desain; ketiadaannya tidak mengurangi nilai bila alasan tertulisnya konsisten (Indikator 10.2).
- ✅ `Bukti Pengajuan`, `Laporan Peminjaman`, dan `KHS` tidak digambar sebagai *artifact*, dan `Kalender Akademik` tidak digambar sebagai *artifact* atau *node* pada tugas SIA (Indikator 10.1).
- ✅ Nama berkas dan folder penyimpanan sesuai pola `P10`, dan ekspor PNG menyertai setiap berkas `.drawio`.