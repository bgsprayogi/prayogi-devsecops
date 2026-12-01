# LAPORAN WORKSHOP DEVOPS

BAB 1 :

FONDASI TEORITIS DAN KERANGKA KERJA DEVSECOPS

## Muhammad Bagas Prayogi (3126640057) Dr. Ferry Astika Saputra, ST, M.Sc Dosen Pengajar: Oleh:

## PROGRAM STUDI SARJANA TERAPAN LANJUT JENJANG TEKNIK DEPARTEMEN TEKNIK INFORMATIKA DAN KOMPUTER POLITEKNIK ELEKTRONIKA NEGERI SURABAYA INFORMATIKA 2026


## PENDAHULUAN

Transformasi digital menuntut organisasi untuk mengembangkan perangkat lunak yang tidak

hanya cepat, tetapi juga aman. Evolusi dari metode pengembangan tradisional (Waterfall) menuju Agile

dan DevOps telah terbukti mampu meningkatkan kecepatan delivery aplikasi melalui otomatisasi

Continuous Integration/Continuous Deployment (CI/CD). Namun, kecepatan ini memunculkan celah

risiko yang besar apabila pengujian keamanan baru dilakukan pada tahap akhir menjelang rilis.

Oleh karena itu, pendekatan DevSecOps hadir untuk mengintegrasikan kontrol keamanan secara

berkelanjutan ke dalam seluruh siklus pengembangan. Praktikum ini dilaksanakan untuk menanamkan

fondasi bahwa DevSecOps bukanlah sekadar sekumpulan tools pemindai otomatis, melainkan sebuah

sistem sosio-teknis yang mengandalkan kolaborasi, budaya tanggung jawab bersama, dan ketersediaan

bukti jaminan (evidence) yang dapat diaudit.

Adapun tujuan dari pelaksanaan praktikum pengantar ini adalah sebagai berikut:

- 1. Menjelaskan DevSecOps sebagai sebuah sistem sosio-teknis yang terintegrasi, bukan sekadar penambahan alat keamanan pada pipeline.

- 2. Memetakan praktik DevSecOps dengan standar industri yang berlaku, seperti kerangka kerja NIST SSDF, panduan OWASP, dan jaminan SLSA.

- 3. Membedakan penerapan shift-left, shift-right, penetapan security gate, dan pengumpulan evidence yang valid.

- 4. Menyusun dan memverifikasi baseline (titik awal) laboratorium pengujian yang aman, terstandarisasi, dan siap digunakan untuk eksperimen selanjutnya.

DevSecOps tidak dapat direduksi hanya dengan memasang perangkat lunak pemindai (scanner) ke

dalam pipeline CI/CD, karena alat secanggih apapun akan gagal jika tidak diimbangi dengan perubahan

budaya kerja organisasi. Sebagai sebuah sistem sosio-teknis, DevSecOps memadukan elemen manusia,

proses, dan teknologi di mana tim Pengembang (Developer), Operasi (Operations), dan Keamanan

(Security) berbagi tanggung jawab yang sama. Integrasi ini mendistribusikan keputusan keamanan kepada

pihak yang memiliki konteks teknis paling sesuai, sehingga kontrol keamanan berfungsi sebagai pagar

pengaman (guardrail) yang terotomatisasi, bukan sekadar gerbang inspeksi manual yang memperlambat

laju rilis aplikasi.


## PRAKTIKUM 1

Arsitektur laboratorium dan prasyarat lingkungan yang dibutuhkan pada praktikum kali ini

sekaligus sebagai lingkungan dasar Mata Kuliah Workshop DevOps adalah menggunakan menggunakan

satu host Linux atau mesin virtual yang menjalankan Docker Engine dan Docker Compose. Lingkungan

diperlakukan sebagai baseline terisolasi: versi sistem, resource, network, izin pengguna, dan status

daemon dicatat sebelum eksperimen agar hasil dapat direproduksi.

Dikarenakan perangkat utama menggunakan sistem operasi Windows, maka dilakukan

penyesuaian menggunakan fitur WSL (Windows Subsystem for Linux).

## Langkah 1: Masuk ke Lingkungan Linux

*Gambar 1. Instalasi awal distribusi Linux Ubuntu*

Instalasi awal distribusi Linux Ubuntu dijalankan melalui PowerShell menggunakan perintah

interaktif wsl --install -d Ubuntu. Setelah proses pengunduhan dan instalasi selesai, sistem meminta

pembuatan akun pengguna UNIX baru atas nama prayogi beserta konfirmasi kata sandi (password).

Terminal WSL kemudian dibuka kembali, dilanjutkan dengan perintah cd ~ untuk memastikan akses

masuk sudah berada secara tepat di dalam home directory sistem Linux.

## Langkah 2: Pembuatan Direktori Laboratorium

Pembuatan direktori kerja tunggal dilakukan untuk memusatkan seluruh berkas latihan dan

eksperimen. Perintah mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys} dieksekusi

untuk membuat folder utama devsecops-lab beserta lima subdirektori pendukung secara sekaligus, yaitu

folder app, policy, reports, sbom, dan keys. Pengguna kemudian masuk ke dalam folder tersebut

menggunakan perintah cd ~/devsecops-lab dan memverifikasi struktur direktori dengan perintah ls -


l guna memastikan seluruh folder hak akses telah tercipta dengan benar.

```
Copyright (C) Microsoft Corporation. All rights reserved.
PS wsl
cd -
mkdir policy, —p
cd -/devsecops-lab
ls -1
total 20
prayogi prayogi 4096 Aug app
prayogi prayogi 4096 Aug keys
prayogi prayogi 4096 Aug policy
prayogi prayogi 4096 Aug reports
prayogi prayogi 4096 Aug sbom
```

*Gambar 2. Pembuatan Direktori Labolatorium*

## Langkah 3: Pengecekan Versi Komponen (Baseline)

Sebelum memulai konfigurasi keamanan lebih lanjut, status daemon Docker diaktifkan terlebih

dahulu menggunakan perintah hak akses administratif sudo service docker start. Merekam versi

komponen perangkat lunak yang digunakan sangat krusial agar seluruh hasil pengujian dan pemindaian

kerentanan di masa mendatang dapat direproduksi secara akurat. Perintah baseline yang dieksekusi

mencakup pemeriksaan versi Docker Engine (docker version), pemeriksaan plugin orkestrasi (docker

compose version), pelacakan versi pengelola kode (git --version), pustaka kriptografi (openssl

version), hingga utilitas transfer data jaringan (curl --version).


*Gambar 3. Pengecekan Versi Komponen (Baseline)*

## Pengecekan Fitur Keamanan Docker

Memeriksa status mekanisme pengamanan lapis bawah (security options) yang aktif pada daemon

Docker. Pengecekan ini dilakukan dengan mengeksekusi parameter pemformatan khusus melalui perintah

docker info --format '{{json .SecurityOptions}}' untuk menampilkan modul pengaman host

seperti profil seccomp dan cgroupns.

*Gambar 4. Pengecekan Fitur Keamanan Docker*


## ANALISIS

Hasil dari praktikum 1 berhasil membangun sebuah lingkungan laboratorium yang terisolasi dan

sesuai dengan kebutuhan Mata Kuliah Workshop DevOps. Sistem operasi Linux berbasis Ubuntu berhasil

berjalan optimal di atas Windows melalui WSL.

Sebagai tahapan verifikasi terakhir dari rangkaian baseline, dilakukan pengujian fungsionalitas

daemon Docker:

## Langkah 5: Pengujian Akhir (Hello World)

*Gambar 5. Run Docker Hello World*

Pengujian fungsionalitas dijalankan melalui perintah docker run hello-world. Perintah ini

memicu klien Docker untuk menghubungi daemon, mengunduh image uji coba hello-world secara

otomatis dari registri Docker Hub karena belum tersedia secara lokal, serta mengeksekusi kontainer

tersebut hingga menghasilkan keluaran teks verifikasi sukses. Proses ini membuktikan secara empiris

bahwa komunikasi antara klien dan daemon Docker di dalam ekosistem WSL telah berjalan dengan

sempurna tanpa kendala.


## EVALUASI & LATIHAN MANDIRI

- 1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline? DevSecOps merupakan sebuah sistem sosio-teknis yang mengintegrasikan elemen manusia, proses, dan teknologi. Menambahkan scanner pada pipeline tanpa adanya kolaborasi atau peran proaktif antar tim akan membuat alat tersebut menjadi sia-sia. DevSecOps harus dijalankan sebagai tanggung jawab bersama oleh seluruh lini (pengembang, operasional, dan keamanan).

- 2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?

- Klaim kontrol: Pernyataan bahwa sistem telah aman.

- Kontrol yang terverifikasi: Klaim yang disertai dengan bukti nyata (evidence) yang dapat diaudit secara independen. Bukti ini berupa laporan pemindaian (SARIF), Software Bill of Materials (SBOM), catatan evaluasi kebijakan, log deployment, hingga tanda tangan digital (digital signature) yang dapat dilacak kembali ke asal perubahan.

- 3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan? Prinsip tanggung jawab bersama (shared responsibility) mendistribusikan keputusan keamanan dan penanganan masalah kepada pihak yang memiliki konteks teknis paling sesuai tanpa duplikasi tugas. Tim keamanan merancang standar dan aturan, pengembang bertanggung jawab mematuhi dan memperbaiki celah kode secara langsung, sementara tim operasi menjaga keamanan infrastruktur.
