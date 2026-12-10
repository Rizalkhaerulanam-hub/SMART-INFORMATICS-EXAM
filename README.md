# SMART INFORMATICS EXAM v1.9.0

**Offline Learning & Computer Based Examination System**  
**Pengembang:** Rizal Khaerul Anam  
**Platform:** Windows 10/11 64-bit  
**Teknologi:** Python 3.11–3.14, CustomTkinter, SQLite  
**Status:** Release Candidate 1 (RC1) — perlu verifikasi akhir pada komputer Windows sebelum digunakan untuk ujian resmi.

---

## 1. Tentang Aplikasi

SMART INFORMATICS EXAM adalah aplikasi desktop untuk mendukung pembelajaran dan evaluasi Informatika SMP kelas 7, 8, dan 9. Aplikasi menggabungkan pengelolaan materi, bank soal, ujian berbasis komputer (CBT), dan tes mengetik mandiri dalam satu program Windows.

Aplikasi dirancang untuk bekerja **secara offline pada satu komputer**. Data akun, materi, soal, sesi ujian, jawaban, hasil, dan pengaturan disimpan pada database SQLite lokal. Aplikasi tidak memerlukan akun cloud atau koneksi internet untuk menjalankan fungsi intinya.

### Tujuan

- Membantu guru mengelola materi dan soal Informatika.
- Menyelenggarakan ujian pilihan ganda berbasis komputer.
- Menghitung dan menyimpan hasil ujian.
- Memberikan latihan mengetik mandiri dengan teks yang dipilih secara acak.
- Menyediakan laporan, backup, dan pemulihan data.
- Memberikan pilihan aksesibilitas untuk kenyamanan pengguna.

## 2. Pengguna dan Hak Akses

### Administrator

Administrator mengelola seluruh data aplikasi, termasuk:

- Materi pembelajaran dan bank soal.
- Data siswa, kelas, username, dan reset password.
- Sesi ujian, pengaturan soal, durasi, dan status sesi.
- Hasil ujian, koreksi nilai, dan catatan perubahan.
- Bank teks tes mengetik, durasi, serta target WPM.
- Laporan, impor soal Excel, backup, restore, dan reset data.
- Pengaturan aplikasi dan aksesibilitas.

Akun administrator awal:

| Kolom | Nilai awal |
|---|---|
| Username | `admin` |
| Password | `admin123` |

**Keamanan:** segera ganti password awal setelah instalasi. Jangan membagikan akun administrator kepada siswa.

### Siswa

Siswa membuat akun melalui menu **Buat Akun**. Informasi yang diminta mencakup nama lengkap, NISN (opsional), jenis kelamin, kelas, username, dan password. Username harus unik. Setelah login, siswa diarahkan ke dashboard siswa dan hanya dapat melihat aktivitas serta hasil miliknya sendiri.

## 3. Fitur Utama

### 3.1 Pembelajaran dan Materi

- Materi dipisahkan menurut kelas 7, 8, dan 9.
- Administrator dapat menambah, melihat, mengubah, dan menghapus materi.
- Materi dapat dikaitkan dengan bank soal.
- Data materi disimpan lokal sehingga dapat dibuka tanpa internet.

### 3.2 Bank Soal

- Soal pilihan ganda dengan opsi A, B, C, dan D.
- Kunci jawaban, pembahasan, materi, kelas, tingkat kesulitan, bobot, dan durasi.
- Pengacakan urutan soal dan opsi jawaban jika diaktifkan pada sesi.
- Impor soal dari Excel dengan validasi sebelum data disimpan.
- Template impor tersedia pada `templates/Template_Bank_Soal_v1.9.xlsx`.

Kolom wajib template: `materi`, `pertanyaan`, `opsi_a`, `opsi_b`, `opsi_c`, `opsi_d`, `kunci`. Kolom opsional: `pembahasan`, `durasi`, `kesulitan`. Nama materi harus sudah tersedia pada Data Master untuk kelas yang dipilih.

### 3.3 Sesi Ujian CBT

- Administrator membuat sesi ujian dan memilih kelas serta soal.
- Sesi dapat dibuat dari Exam Blueprint berdasarkan materi, jumlah soal, dan tingkat kesulitan.
- Sesi hasil pembuatan blueprint berada dalam status nonaktif agar dapat diperiksa sebelum diaktifkan.
- Timer dapat diterapkan per soal.
- Terdapat navigasi soal, indikator progres, status jawaban, serta peringatan audio.
- Jawaban sementara disimpan sebagai draf sebelum dikunci.
- Snapshot soal menjaga isi ujian yang sedang berlangsung agar tidak berubah ketika bank soal diedit.
- Ketika waktu soal habis, soal dikunci dan dicatat timeout.

### 3.4 Pemulihan Ujian

Aplikasi menyimpan identitas percobaan, urutan soal, snapshot soal, jawaban sementara, nomor soal aktif, dan deadline. Jika aplikasi tertutup, siswa dapat melanjutkan percobaan yang masih berjalan setelah login kembali.

Jika deadline soal aktif telah lewat ketika aplikasi tertutup, soal tersebut akan dikunci sebagai timeout saat ujian dilanjutkan. Soal berikutnya mendapatkan waktu sesuai aturan pemulihan aplikasi.

### 3.5 Tes Mengetik Mandiri

Tes mengetik mandiri terpisah dari nilai CBT. Siswa dapat memilih mulai tes, lalu sistem mengambil teks aktif secara acak dari bank teks sesuai kelas. Administrator dapat menambah dan mengelola teks, mengatur durasi, target WPM, dan status aktif.

- Materi teks disimpan sebagai snapshot ketika percobaan dimulai.
- Draf ketikan disimpan berkala dan dapat dipulihkan.
- Riwayat tes mengetik mandiri disimpan terpisah dari nilai CBT.
- WPM memakai konvensi lima karakter per kata.
- Akurasi menggunakan Levenshtein similarity.

Hasil latihan mengetik mandiri tidak mengubah nilai ujian CBT.

### 3.6 Penilaian

Nilai pilihan ganda dihitung dari jumlah jawaban benar dibandingkan jumlah soal. Jika sesi menyertakan tes mengetik, nilai akhir menggunakan bobot pilihan ganda dan tes mengetik yang dikonfigurasi pada sesi. Jika tes mengetik tidak disertakan, nilai pilihan ganda digunakan sesuai kebijakan sesi.

Predikat default:

| Rentang nilai | Predikat |
|---|---|
| 90–100 | Sangat Baik |
| 80–<90 | Baik |
| 70–<80 | Cukup |
| 0–<70 | Perlu Latihan |

### 3.7 Hasil dan Laporan

- Siswa melihat hasil dan riwayat miliknya.
- Administrator melihat hasil lintas kelas.
- Administrator dapat mengoreksi nilai dan menambahkan catatan koreksi.
- Perubahan administratif dicatat dalam audit log.
- Laporan dapat diekspor ke PDF atau Excel sesuai fitur yang tersedia.

### 3.8 Aksesibilitas dan Antarmuka

- Reduced Motion untuk mengurangi animasi.
- High Contrast Mode.
- Font Scaling.
- Navigasi keyboard dan indikator fokus.
- Pengaturan suara peringatan.
- Tema tampilan.
- Animasi singkat yang tidak seharusnya menghalangi input.

### 3.9 Backup, Restore, dan Reset

- Backup menggunakan SQLite Backup API.
- Restore memvalidasi file dan membuat backup keselamatan sebelum mengganti database aktif.
- Reset data menghapus data operasional sesuai konfirmasi, dengan mempertahankan akun administrator sebagaimana dirancang.

**Peringatan:** reset data bersifat destruktif. Buat dan simpan backup di lokasi terpisah sebelum menjalankannya. Pastikan file backup dapat ditemukan dan tidak berada di folder yang akan dihapus.

## 4. Teknologi

| Teknologi | Peran |
|---|---|
| Python | Bahasa pemrograman utama |
| CustomTkinter/Tkinter | Antarmuka desktop |
| SQLite | Database lokal |
| Pillow | Dukungan gambar |
| ReportLab | Pembuatan PDF |
| OpenPyXL | Impor/ekspor Excel |
| PyInstaller | Mengemas aplikasi Python menjadi aplikasi Windows |
| Inno Setup 6 | Membuat installer Windows |

## 5. Lokasi Data dan Keamanan

Database aktif disimpan di:

```text
%LOCALAPPDATA%\SMART_INFORMATICS_EXAM\database
```

Folder data tersebut terpisah dari folder instalasi aplikasi. Karena itu, memperbarui atau menghapus aplikasi **tidak boleh diikuti dengan menghapus folder data** jika data siswa dan hasil ujian masih diperlukan.

Password akun disimpan dalam bentuk hash, bukan teks biasa. Walaupun demikian, file database dan backup tetap berisi data pribadi siswa. Lindungi komputer dengan akun Windows yang aman, batasi akses folder, dan simpan backup pada lokasi yang terlindungi.

## 6. Persyaratan Sistem

Untuk menjalankan installer yang sudah jadi:

- Windows 10 atau Windows 11 64-bit.
- Ruang penyimpanan yang cukup.
- Hak administrator Windows untuk memasang aplikasi jika diminta installer.
- Python tidak diperlukan pada komputer pengguna akhir jika aplikasi sudah dipaketkan dengan benar oleh PyInstaller.

Untuk **membangun installer dari source code**, diperlukan:

- Windows 10/11 64-bit.
- Python 3.11 sampai 3.14 64-bit.
- Koneksi internet sementara untuk mengunduh dependensi Python, kecuali seluruh dependensi sudah tersedia.
- Inno Setup 6.

## 7. Tutorial Instalasi untuk Pengguna Akhir

Bagian ini digunakan jika Anda sudah menerima file installer:

`SMART_INFORMATICS_EXAM_Setup_v1.9.0.exe`

### Langkah 1 — Siapkan file installer

1. Buka folder tempat file installer diunduh, biasanya folder **Downloads/Unduhan**.
2. Cari file `SMART_INFORMATICS_EXAM_Setup_v1.9.0.exe`.
3. Pastikan nama file sesuai dan file berasal dari pengembang atau sumber distribusi resmi yang Anda percaya.
4. Jangan menjalankan installer dari arsip ZIP sebelum file diekstrak jika installer masih berada di dalam ZIP.

### Langkah 2 — Jalankan installer

1. Klik dua kali file `.exe`.
2. Jika Windows menampilkan jendela User Account Control (UAC), periksa nama aplikasi/penerbit. Pilih **Yes** hanya jika Anda yakin file berasal dari sumber tepercaya.
3. Jika Windows SmartScreen menampilkan peringatan, jangan langsung melewatinya. Pastikan asal file dan identitas penerbit sudah diverifikasi oleh pihak yang mendistribusikan aplikasi. Jangan memilih **Run anyway** untuk file yang tidak dikenal.

### Langkah 3 — Ikuti Wizard Instalasi

1. Pada halaman awal, baca nama aplikasi lalu klik **Next**.
2. Pilih folder instalasi. Jika tidak ada kebutuhan khusus, gunakan lokasi bawaan yang disarankan installer.
3. Klik **Next** untuk melanjutkan.
4. Jika tersedia pilihan membuat shortcut Desktop, centang pilihan tersebut jika ingin ikon aplikasi muncul di Desktop.
5. Klik **Install**.
6. Tunggu proses penyalinan file sampai selesai. Jangan menutup komputer ketika proses berlangsung.
7. Setelah muncul halaman selesai, klik **Finish**. Jika tersedia pilihan menjalankan aplikasi, biarkan tercentang untuk langsung membuka aplikasi.

### Langkah 4 — Buka Aplikasi

1. Cari ikon **SMART INFORMATICS EXAM** di Desktop. Jika tidak ada, buka menu Start lalu ketik nama aplikasi.
2. Klik ikon aplikasi untuk menjalankannya.
3. Pada penggunaan pertama, aplikasi akan menyiapkan database lokal. Tunggu sampai halaman login muncul.
4. Jika aplikasi diblokir antivirus atau Windows, jangan mematikan perlindungan keamanan secara sembarangan. Periksa file dan sumber distribusinya terlebih dahulu.

### Langkah 5 — Login Administrator Pertama Kali

Masukkan akun awal berikut:

```text
Username : admin
Password : admin123
```

Setelah berhasil masuk:

1. Buka menu pengaturan akun administrator.
2. Ganti password awal dengan password baru yang kuat dan tidak digunakan di akun lain.
3. Simpan password di tempat yang aman.
4. Jangan memberikan username dan password administrator kepada siswa.

### Langkah 6 — Buat Akun Siswa

1. Kembali ke halaman login.
2. Pilih **Buat Akun**.
3. Isi nama lengkap siswa.
4. Isi NISN jika tersedia; kolom ini opsional.
5. Pilih jenis kelamin.
6. Pilih kelas yang sesuai.
7. Buat username yang belum digunakan.
8. Buat password dan konfirmasi password.
9. Simpan registrasi.
10. Siswa kemudian login menggunakan username dan password yang dibuat.

Administrator dapat membantu memperbarui data siswa atau mereset password jika siswa lupa kredensialnya.

### Langkah 7 — Backup Data Awal

Sebelum aplikasi digunakan untuk kegiatan sekolah:

1. Login sebagai administrator.
2. Buka menu **Backup & Restore**.
3. Pilih fungsi backup.
4. Simpan file backup ke folder lain atau media penyimpanan eksternal.
5. Pastikan file backup terlihat di lokasi tujuan.

Lakukan backup berkala, terutama sebelum ujian, setelah ujian, sebelum reset data, dan sebelum pembaruan versi.

## 8. Tutorial Membuat Installer dari Source Code

Bagian ini khusus untuk orang yang membangun installer sendiri. Jika Anda hanya menerima file Setup `.exe` yang sudah jadi, lewati bagian ini dan gunakan tutorial instalasi pengguna akhir di atas.

### Langkah 1 — Unduh dan Ekstrak Source Code

1. Unduh ZIP source code SMART INFORMATICS EXAM.
2. Buka folder **Downloads**.
3. Klik kanan file ZIP.
4. Pilih **Extract All...**.
5. Pilih lokasi yang mudah ditemukan, misalnya Desktop.
6. Klik **Extract**.
7. Buka folder hasil ekstraksi sampai terlihat `build_windows_installer.bat`.

### Langkah 2 — Pasang Python 64-bit

1. Buka situs resmi Python: https://www.python.org/downloads/windows/.
2. Unduh Python 3.11–3.14 64-bit.
3. Jalankan file installer Python.
4. Centang **Add python.exe to PATH** jika pilihan tersedia.
5. Lanjutkan instalasi sampai selesai.
6. Tutup lalu buka kembali Command Prompt.
7. Ketik:

```bat
python --version
```

8. Pastikan versi yang muncul berada pada rentang Python 3.11 sampai 3.14.
9. Periksa pip:

```bat
python -m pip --version
```

Jika kedua perintah tidak dikenali, perbaiki instalasi/PATH Python sebelum lanjut.

### Langkah 3 — Pasang Inno Setup 6

1. Buka situs resmi: https://jrsoftware.org/isinfo.php.
2. Unduh Inno Setup 6.
3. Jalankan installer.
4. Ikuti petunjuk instalasi sampai selesai.
5. Gunakan lokasi instalasi standar agar script build dapat menemukan `ISCC.exe`.

### Langkah 4 — Jalankan Pembuat Installer

1. Kembali ke folder proyek hasil ekstraksi.
2. Cari `build_windows_installer.bat`.
3. Klik dua kali file tersebut.
4. Jendela Command Prompt akan terbuka.
5. Script akan mendeteksi Python, memasang dependensi dari `requirements.txt`, menjalankan unit test, membangun aplikasi menggunakan PyInstaller, lalu menjalankan Inno Setup.
6. Tunggu sampai proses selesai. Jangan menutup jendela selama proses berlangsung.

Jika jendela tertutup atau muncul error:

1. Buka folder proyek.
2. Klik address bar File Explorer.
3. Ketik `cmd`, lalu tekan Enter.
4. Jalankan:

```bat
build_windows_installer.bat
```

5. Baca pesan error yang tampil dan simpan screenshot atau salin teksnya untuk proses perbaikan.

### Langkah 5 — Temukan Installer

Jika proses build selesai dengan pesan **BUILD BERHASIL**, buka folder:

```text
release
```

File target:

```text
SMART_INFORMATICS_EXAM_Setup_v1.9.0.exe
```

Periksa bahwa file benar-benar ada. Jangan menganggap installer berhasil dibuat jika proses build menampilkan pesan gagal.

### Langkah 6 — Uji Installer

Sebelum dibagikan kepada siswa atau sekolah:

1. Gunakan komputer Windows 10/11 lain atau mesin uji yang bersih.
2. Pastikan komputer uji tidak bergantung pada Python pengembang.
3. Jalankan installer.
4. Buka aplikasi dari shortcut.
5. Uji login admin dan registrasi siswa.
6. Uji Data Master, Bank Soal, sesi CBT, timer, audio, tes mengetik, hasil, backup, restore, dan reset.
7. Tutup dan buka kembali aplikasi untuk memeriksa persistensi data.
8. Pastikan database berada di `%LOCALAPPDATA%\SMART_INFORMATICS_EXAM`.
9. Simpan hasil pengujian sebelum mendistribusikan installer.

## 9. Memperbarui Aplikasi ke Versi Baru

1. Buat backup database terlebih dahulu.
2. Tutup aplikasi.
3. Jalankan installer versi baru.
4. Ikuti wizard instalasi.
5. Buka aplikasi setelah instalasi selesai.
6. Periksa apakah akun, materi, soal, dan hasil lama masih tersedia.

**Jangan menghapus folder berikut ketika memperbarui aplikasi:**

```text
%LOCALAPPDATA%\SMART_INFORMATICS_EXAM
```

Folder tersebut berisi database aktif dan data pengguna.

## 10. Menghapus Aplikasi

1. Buka **Settings** Windows.
2. Pilih **Apps** lalu **Installed apps**.
3. Cari **SMART INFORMATICS EXAM**.
4. Klik menu titik tiga, pilih **Uninstall**.
5. Ikuti petunjuk sampai selesai.

Uninstall aplikasi tidak dimaksudkan untuk menghapus database pengguna. Jika ingin menghapus data secara permanen, lakukan melalui fitur Reset Data yang disediakan administrator setelah membuat backup dan memastikan keputusan tersebut benar.

## 11. Pemecahan Masalah Umum

| Masalah | Langkah pemeriksaan |
|---|---|
| Aplikasi tidak terbuka | Restart Windows, coba jalankan kembali, periksa antivirus dan log aplikasi. |
| Login gagal | Periksa username, password, dan status akun. Hubungi administrator untuk reset password siswa. |
| Data tidak muncul | Pastikan membuka aplikasi dengan profil Windows yang sama dan database berada di folder data pengguna. |
| Build gagal | Jalankan BAT melalui CMD agar pesan error tidak hilang; periksa Python, dependensi, dan Inno Setup 6. |
| Audio tidak terdengar | Periksa volume Windows, perangkat output, dan pengaturan suara aplikasi. |
| Ujian belum selesai setelah aplikasi dibuka kembali | Login menggunakan akun siswa yang sama dan periksa apakah percobaan aktif tersedia. Deadline soal yang terlewati akan diproses sebagai timeout. |
| Restore gagal | Jangan menghapus database aktif. Simpan pesan error dan backup keselamatan sebelum mencoba lagi. |

## 12. Batasan dan Catatan Penggunaan

- Aplikasi menggunakan database lokal satu komputer. Belum menyediakan sinkronisasi terpusat untuk banyak komputer laboratorium.
- Draf tes mengetik disimpan berkala; ketikan setelah penyimpanan terakhir dapat hilang jika listrik terputus mendadak.
- Installer harus diuji pada perangkat Windows sasaran sebelum digunakan secara resmi.
- Unit test tidak menggantikan pengujian GUI, perangkat audio, performa, installer, dan skenario penggunaan nyata.
- Aplikasi belum memiliki sertifikasi keamanan, audit penetrasi independen, atau sertifikasi aksesibilitas formal.
- Administrator bertanggung jawab menjaga kerahasiaan akun dan backup yang berisi data pribadi siswa.

## 13. Kritik, Saran, dan Dukungan

Kami terbuka terhadap kritik, saran, laporan kesalahan, dan masukan pengembangan untuk meningkatkan kualitas SMART INFORMATICS EXAM.

Silakan kunjungi:

**https://rizalkhaerulanam.my.id**

Sertakan informasi versi aplikasi, jenis Windows, langkah yang dilakukan, dan screenshot pesan kesalahan jika melaporkan masalah. Jangan mengirimkan password, data pribadi siswa, atau file database yang berisi informasi sensitif melalui kanal publik.

## 14. Identitas Pengembang

**SMART INFORMATICS EXAM**  
Offline Learning & Computer Based Examination System  
**Dikembangkan oleh: Rizal Khaerul Anam**  
Website kritik dan saran: https://rizalkhaerulanam.my.id

---

© Rizal Khaerul Anam. SMART INFORMATICS EXAM.
