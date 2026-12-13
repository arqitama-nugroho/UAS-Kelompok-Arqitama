# 1 Overview

Proyek ini merupakan implementasi otomatisasi administrasi sistem operasi Linux menggunakan Shell Script dan Docker. Proyek ini dibuat untuk memenuhi tugas akhir Praktikum Sistem Operasi dengan mengambil Pilihan C, yaitu Pemeliharaan dan Recovery Data Container.

Sistem yang dikembangkan berfokus pada pengelolaan data simulasi melalui proses pemeliharaan data, pemindahan file ke folder karantina, pencadangan (backup), serta pemulihan (restore) data.

Proyek ini terdiri dari tiga script utama, yaitu main.bash, logger.bash, dan checker.bash. Ketiga script tersebut memiliki fungsi yang saling mendukung dalam proses pemeliharaan, pencatatan aktivitas, dan verifikasi hasil pemulihan data.

Pengembangan proyek dilakukan menggunakan Visual Studio Code dengan lingkungan WSL Ubuntu dan Docker sebagai teknologi container.

# 2. Latar Belakang
Pengelolaan data merupakan salah satu aspek penting dalam administrasi sistem operasi. Data yang tersimpan di dalam lingkungan container perlu dikelola dengan baik agar tetap tersedia dan dapat dipulihkan ketika terjadi kehilangan atau gangguan.

Docker memungkinkan aplikasi dijalankan dalam lingkungan container. Namun, pengelolaan data tetap membutuhkan mekanisme pemeliharaan dan pencadangan agar data tidak hilang ketika container dihentikan atau dibuat ulang.

Oleh karena itu, proyek ini dikembangkan untuk menerapkan otomatisasi pemeliharaan dan recovery data menggunakan Shell Script dan Docker. Sistem dirancang untuk melakukan pemindahan file ke folder karantina, backup, restore, pencatatan aktivitas, serta pemeriksaan integritas data.

Melalui proyek ini, mahasiswa dapat memahami penerapan administrasi Linux, pengelolaan container, dan pentingnya menjaga ketersediaan serta integritas data.

# 3. Tujuan Proyek
Tujuan dari pengembangan proyek ini adalah:

1. Menerapkan otomatisasi administrasi Linux menggunakan Shell Script.
2. Mengelola file simulasi melalui proses pemeliharaan dan karantina.
3. Melakukan pencadangan (backup) terhadap data yang dikelola.
4. Melakukan pemulihan (restore) data dari hasil pencadangan.
5. Mencatat aktivitas dan tahapan proses menggunakan logger.
6. Memverifikasi integritas data hasil restore menggunakan hash SHA-256.
7. Menerapkan penggunaan Docker untuk menjalankan sistem dalam lingkungan container.
8. Memastikan data dapat dipertahankan melalui mekanisme penyimpanan persisten.

# 4. Teknologi Yang Digunakan
Dalam pengembangan proyek ini, terdapat beberapa teknologi dan tools yang digunakan, yaitu:
1. Visual Studio Code - Digunakan sebagai editor untuk menulis dan mengelola kode program.
2. WSL Ubuntu - Menyediakan lingkungan Linux di dalam Windows untuk menjalankan Shell Script.
3. Bash Shell Script - Digunakan untuk membuat otomatisasi proses pemeliharaan, backup, restore, logging, dan verifikasi data.
4. Docker - Digunakan untuk membangun dan menjalankan aplikasi dalam lingkungan container.
5. Git - Digunakan untuk mengelola perubahan kode dan riwayat pengerjaan proyek.
6. GitHub - Digunakan sebagai tempat penyimpanan repository dan kolaborasi antaranggota kelompok.
7. SHA-256 - Digunakan untuk memeriksa integritas data melalui perbandingan hash.

# 5. Struktur Repository
UAS-Kelompok-Arqitama/
│
├── evidence/
│   ├── checker.log
│   ├── main.log
│   └── run_...
│
├── source/
│   ├── checker.bash
│   ├── logger.bash
│   └── main.bash
│
├── Dockerfile
├── README.md
├── notes.txt
├── test-run.bash
└── to-do.md

# 6. Arsitektur sistem
Proyek Pemeliharaan dan Recovery Data Container menggunakan Docker sebagai lingkungan untuk menjalankan proses otomatisasi administrasi Linux. Sistem terdiri dari tiga script utama, yaitu `main.bash`, `logger.bash`, dan `checker.bash`.

Script `main.bash` berperan sebagai pengendali utama proses pemeliharaan data, mulai dari pembuatan file simulasi, pemindahan file ke folder karantina, pencadangan data, hingga pemulihan data.

Script `logger.bash` digunakan untuk mencatat aktivitas dan tahapan proses yang dijalankan. Sementara itu, `checker.bash` digunakan untuk memverifikasi kesesuaian data hasil restore melalui perbandingan hash SHA-256.

Ketiga komponen tersebut mendukung proses pengelolaan dan pemulihan data di dalam lingkungan container.

<img width="888" height="1952" alt="image" src="https://github.com/user-attachments/assets/27d098bb-a8fb-46d6-b1a9-ea436419fafa" />

# 7. Penjelasan Modul Sistem
7.1. Modul Pemeliharaan Data (main.bash)

Modul ini merupakan bagian utama yang mengatur proses pemeliharaan dan recovery data. Script main.bash bertugas menjalankan alur pengelolaan file simulasi, mulai dari proses pemeliharaan, pemindahan file ke folder karantina, pencadangan (backup), hingga pemulihan (restore).

Fungsi utama:
- Mengelola file simulasi.
- Memindahkan file tertentu ke folder karantina.
- Menjalankan proses backup data.
- Menjalankan proses restore data.
7.2. Modul Logging (logger.bash)

Modul ini digunakan untuk mencatat aktivitas yang terjadi selama sistem berjalan. Pencatatan dilakukan agar setiap tahapan proses dapat ditelusuri dan memudahkan pemeriksaan apabila terjadi kesalahan.

Fungsi utama:
- Mencatat aktivitas sistem.
- Mencatat tahapan proses yang dijalankan.
- Mencatat exit status dari proses.
- Membantu proses pemeriksaan melalui file log.
7.3. Modul Verifikasi Data (checker.bash)

Modul ini digunakan untuk memeriksa integritas data setelah proses restore dilakukan. Pemeriksaan menggunakan algoritma hash SHA-256 dengan membandingkan nilai hash data sebelum dan sesudah proses pemulihan.

Fungsi utama:
- Menghitung hash SHA-256.
- Membandingkan hash data sumber dengan data hasil restore.
- Mengetahui apakah data hasil restore sesuai dengan data yang dicadangkan.
7.4. Integrasi Antar Modul

Ketiga script bekerja secara saling mendukung. main.bash mengatur alur utama pemeliharaan dan recovery data, logger.bash mencatat aktivitas proses, sedangkan checker.bash memeriksa integritas data setelah pemulihan.

Integrasi tersebut bertujuan memastikan proses pengelolaan dan pemulihan data dapat dilakukan serta diperiksa hasilnya.

# 8. Instalasi dan Konfigurasi

Untuk menjalankan proyek ini, diperlukan beberapa perangkat lunak pendukung agar proses pemeliharaan dan recovery data container dapat berjalan dengan baik.

### 8.1 Kebutuhan Sistem

Perangkat lunak yang digunakan dalam proyek ini adalah:

1. **Visual Studio Code** – digunakan untuk mengelola dan mengedit file proyek.
2. **WSL Ubuntu** – digunakan sebagai lingkungan Linux untuk menjalankan perintah Shell Script.
3. **Docker Desktop** – digunakan untuk membangun dan menjalankan container.
4. Dockerfile – digunakan untuk menentukan konfigurasi image container, termasuk instalasi OpenSSH Server, penyalinan file proyek, dan pengaturan proses saat container dijalankan.
5. **Git dan GitHub** – digunakan untuk mengelola repository dan kolaborasi antaranggota kelompok.

### 8.2 Persiapan Lingkungan

Sebelum menjalankan proyek, pastikan beberapa hal berikut sudah dilakukan:

1. Docker Desktop telah terpasang pada komputer.
2. Fitur WSL Integration pada Docker Desktop telah diaktifkan untuk distribusi Ubuntu yang digunakan.
3. WSL Ubuntu dapat dibuka melalui terminal.
4. Docker Desktop dalam keadaan berjalan.
5. File proyek telah tersedia di lingkungan WSL Ubuntu.

### 8.3 Pemeriksaan Instalasi

Untuk memastikan Docker dapat digunakan melalui terminal Ubuntu, jalankan perintah berikut:

```bash
docker --version
```

Jika kedua perintah menampilkan informasi versi, berarti Docker dan Docker Compose sudah dapat diakses dari terminal Ubuntu.

### 8.4 Konfigurasi Proyek

Proyek ini menggunakan Dockerfile untuk membangun image berbasis Ubuntu 24.04. Image tersebut dilengkapi OpenSSH Server serta file Shell Script yang dibutuhkan untuk menjalankan sistem.
Setelah image berhasil dibangun, container dapat dijalankan menggunakan perintah Docker.

## 9. Cara Menjalankan Proyek

Berikut langkah-langkah untuk menjalankan proyek:

1. Buka terminal Ubuntu melalui WSL.
2. Masuk ke direktori repository proyek.
3. Pastikan Docker Desktop sedang berjalan.
4. Bangun Docker image menggunakan perintah:

```bash
docker build -t uas-os .
```

5. Jalankan container menggunakan perintah:

```bash
docker run -d --name uas-os -p 2222:22 -v uas-os_keys:/etc/ssh -v uas-os_homes:/home uas-os
```

6. Periksa container menggunakan perintah:

```bash
docker ps
```

7. Setelah selesai, hentikan container menggunakan perintah:

```bash
docker stop uas-os
```

## 10. Pengujian

Pengujian dilakukan untuk memastikan setiap modul dalam sistem dapat berjalan sesuai fungsinya.

Beberapa aspek yang diuji meliputi:

1. **Pengujian Pemeliharaan Data**  
   Memastikan script `main.bash` dapat menjalankan proses pemeliharaan data.

2. **Pengujian Karantina**  
   Memastikan file yang perlu dipisahkan dapat dipindahkan ke direktori karantina.

3. **Pengujian Backup dan Restore**  
   Memastikan data dapat dicadangkan dan dipulihkan kembali.

4. **Pengujian Logging**  
   Memastikan aktivitas sistem tercatat melalui `logger.bash`.

5. **Pengujian Integritas Data**  
   Memastikan hasil pemulihan data dapat diperiksa menggunakan SHA-256 melalui `checker.bash`.

Hasil pengujian didokumentasikan dalam folder `evidence/` sebagai bukti pelaksanaan proyek.

## 11. Monitoring dan Logging

Monitoring dan logging digunakan untuk memantau aktivitas sistem serta mencatat proses yang dijalankan selama pemeliharaan dan recovery data.

Pada proyek ini, proses logging dilakukan menggunakan modul `logger.bash`.

Informasi aktivitas sistem disimpan dalam file log yang terdapat pada folder `evidence/`, yaitu:

- `main.log` untuk mencatat aktivitas dari proses utama.
- `checker.log` untuk mencatat aktivitas pemeriksaan integritas data.

File log membantu proses pemantauan dan memudahkan identifikasi apabila terjadi kesalahan selama program dijalankan.

## 12. Cleanup dan Recovery

Proyek ini menerapkan proses pemeliharaan dan recovery data untuk membantu menjaga keamanan serta ketersediaan data di dalam container.

Proses yang dilakukan meliputi:

1. **Cleanup** – memisahkan file yang perlu ditangani melalui mekanisme karantina.
2. **Backup** – membuat salinan data sebagai cadangan.
3. **Restore** – mengembalikan data dari hasil backup apabila diperlukan.
4. **Verification** – memeriksa kesesuaian data setelah proses restore menggunakan SHA-256.

Proses tersebut membantu memastikan data yang dikelola dapat dipulihkan dan diperiksa kembali integritasnya.

## 13. Kontribusi Anggota

Berikut pembagian tugas anggota kelompok dalam pengerjaan proyek:

| No. | Nama Anggota | Kontribusi |
|---|---|---|
| 1 | Arqitama Dzimar Nugroho | Membuat repository, struktur folder, konfigurasi SSH, Dockerfile, image, volume, network, dan mengelola README serta proses merge. |
| 2 | Ifsan Kurniansyah Ramadhan | Mengembangkan `logger.bash` untuk mencatat aktivitas dan status proses sistem. |
| 3 | Indira Alifa Zaskia Baskoro | Menyusun laporan pengujian, slide presentasi, dan dokumen pendukung. |
| 4 | Athirah Shabrina Arianto | Mengembangkan `main.bash` untuk proses pemeliharaan data, karantina, backup, dan restore. |
| 5 | Muhammad Achilles Wajdi Alfano | Menyusun laporan pengujian, slide presentasi, dan dokumen pendukung. |
| 6 | Radhika Nur Fathahillah | Mengembangkan `checker.bash` untuk memeriksa hasil restore menggunakan SHA-256. |

## Demonstration Steps (PowerShell)

### Build Image

docker rm -f uas-os
docker build --no-cache -t uas-os .
docker run -d --name uas-os -p 2222:22 -v uas-os_keys:/etc/ssh -v uas-os_homes:/home uas-os

### Create ssh key

ssh-keygen -R "[localhost]:2222"

### Create Account

docker exec -u 0 uas-os useradd -m -s /bin/bash -G root (username)
docker exec -u 0 uas-os bash -c "echo (username):(password) | chpasswd"
docker exec -u 0 uas-os chown -R (username):root /home/(username)
docker exec -u 0 uas-os chmod 1777 /evidence

### Log In

ssh -p 2222 (username)@localhost

### Run Test

Inside Container:
test-run
