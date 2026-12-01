# LAPORAN WORKSHOP DEVOPS

## BAB 2: KONSEP CONTAINER DAN INSTALASI DOCKER

* **Nama:** Muhammad Bagas Prayogi (3126640057)
* **Dosen Pengajar:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Program Studi:** Sarjana Terapan Lanjut Jenjang Teknik Informatika
* **Departemen:** Teknik Informatika dan Komputer — Politeknik Elektronika Negeri Surabaya (2026)

## 1. PENDAHULUAN & LANDASAN TEORI

Bab 2 ini berfokus pada pemahaman mendalam mengenai konsep *containerization*, arsitektur Docker Engine, serta manajemen *lifecycle* kontainer. Berbeda dengan *Virtual Machine* yang membawa sistem operasi mandiri di atas *hypervisor*, *container* memanfaatkan mekanisme *namespace* dan *cgroup* dari kernel Linux *host* untuk mengisolasi proses secara ringan dan efisien. Praktikum ini juga melatih keterampilan dasar dalam mengelola *image*, menjalankan *container* interaktif, dan merancang `Dockerfile` kustom.

## 2. PRAKTIKUM 2: IMPLEMENTASI DAN PENGUJIAN KONSEP CONTAINER

### A. Menyiapkan Direktori Kerja Laboratorium

Langkah awal dilakukan dengan membuat direktori terisolasi khusus untuk pengerjaan modul Bab 2 agar seluruh file konfigurasi dan log terstruktur dengan rapi.

```bash
prayogi@MSI:~$ sudo service docker start
[sudo: authenticate] Password:
 * Starting Docker: docker                                               [ OK ]
prayogi@MSI:~$ mkdir -p ~/docker-lab/bab-2
prayogi@MSI:~$ cd ~/docker-lab/bab-2
prayogi@MSI:~/docker-lab/bab-2$
```

### B. Pengujian Container Nginx dan Ubuntu Interactive

1. **Mengunduh Image Nginx:** Melakukan penarikan (*pull*) *image* resmi web server Nginx versi `1.26` dari Docker Hub.

```bash
prayogi@MSI:~/docker-lab/bab-2$ docker pull nginx:1.26
1.26: Pulling from library/nginx
4fd410795c0f: Pull complete
7a0654aeb922: Pull complete
6923759e66ab: Pull complete
d44088bb6ae8: Pull complete
8a628cdd7ccc: Pull complete
5e98d206134b: Pull complete
9ebfb40fb06b: Pull complete
5c2c3686e536: Download complete
f17adcc09044: Download complete
Digest: sha256:41b194461e4bae16f9b25d68b0976ed4735b89ca625c89aad88e1c1c3b7e8860
Status: Downloaded newer image for nginx:1.26
docker.io/library/nginx:1.26
```

2. **Menjalankan Container Publik:** Mengaktifkan kontainer dengan nama `web-public` serta memetakan port *host* `8080` ke port kontainer `80`.
3. **Memeriksa Status Container:** Memastikan kontainer aktif berjalan menggunakan perintah `docker ps`.

```bash
prayogi@MSI:~/docker-lab/bab-2$ docker run -d --name web-public -p 8080:80 nginx:1.26
29d348522617c61f3d46f81c66b80263959d76b9cf0901f821874cbfa18449b0
prayogi@MSI:~/docker-lab/bab-2$ docker ps
CONTAINER ID   IMAGE        COMMAND                  CREATED          STATUS          PORTS                                     NAMES
29d348522617   nginx:1.26   "/docker-entrypoint.…"   24 seconds ago   Up 23 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   web-public
```

4. **Observasi Log Container:** Memeriksa keluaran log operasional (`stdout`) untuk memastikan proses inisialisasi Nginx berjalan tanpa hambatan.

```bash
prayogi@MSI:~/docker-lab/bab-2$ docker logs --tail 20 web-public
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2026/09/08 11:46:08 [notice] 1#1: using the "epoll" event method
2026/09/08 11:46:08 [notice] 1#1: nginx/1.26.3
2026/09/08 11:46:08 [notice] 1#1: built by gcc 12.2.0 (Debian 12.2.0-14)
2026/09/08 11:46:08 [notice] 1#1: OS: Linux 6.18.33.2-microsoft-standard-WSL2
2026/09/08 11:46:08 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 10240:524288
2026/09/08 11:46:08 [notice] 1#1: start worker processes
2026/09/08 11:46:08 [notice] 1#1: start worker process 29
2026/09/08 11:46:08 [notice] 1#1: start worker process 30
2026/09/08 11:46:08 [notice] 1#1: start worker process 31
2026/09/08 11:46:08 [notice] 1#1: start worker process 32
2026/09/08 11:46:08 [notice] 1#1: start worker process 33
2026/09/08 11:46:08 [notice] 1#1: start worker process 34
2026/09/08 11:46:08 [notice] 1#1: start worker process 35
2026/09/08 11:46:08 [notice] 1#1: start worker process 36
```

5. **Verifikasi Akses Web Server:** Menguji respons server melalui utilitas `curl`.

```bash
prayogi@MSI:~/docker-lab/bab-2$ curl http://localhost:8080
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>
```

6. **Eksplorasi Container Ubuntu Interaktif:** Menjalankan kontainer berbasis Ubuntu `22.04` secara interaktif untuk memverifikasi isolasi lingkungan sistem operasi di dalam kontainer.

```bash
prayogi@MSI:~/docker-lab/bab-2$ docker run -it --name ubuntu-test ubuntu:22.04 /bin/bash
Unable to find image 'ubuntu:22.04' locally
22.04: Pulling from library/ubuntu
d544298cabd5: Pull complete
5370ab2c86d9: Download complete
Digest: sha256:2edbbc5dc405e9612ba3584ce95480277e3eb37440765505fe26f17df77c7dbc
Status: Downloaded newer image for ubuntu:22.04
root@cab59d455b1f:/# cat /etc/os-release
PRETTY_NAME="Ubuntu 22.04.5 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
VERSION="22.04.5 LTS (Jammy Jellyfish)"
VERSION_CODENAME=jammy
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=jammy
root@cab59d455b1f:/# exit
exit
```

7. **Pembersihan Kontainer Uji Coba:** Menghapus kontainer uji coba yang sudah tidak digunakan agar tidak membebani sumber daya dan mencegah konflik port.

```bash
prayogi@MSI:~/docker-lab/bab-2$ docker rm -f web-public ubuntu-test
web-public
ubuntu-test
```

### C. Pembuatan Dockerfile Custom Web Statis

1. **Membuat Direktori Kustom:** Menyiapkan subdirektori khusus untuk proses *build* web statis dan masuk ke dalamnya.
2. **Membuat Berkas HTML Kustom:** Menuliskan kode halaman web sederhana ke dalam berkas `index.html`.
3. **Menyusun Dockerfile:** Mengonfigurasi instruksi deklaratif berbasis `nginx:1.26-alpine` untuk menyalin konten HTML kustom ke direktori web *root* Nginx.

```bash
prayogi@MSI:~/docker-lab/bab-2$ mkdir -p ~/docker-lab/custom-web && cd ~/docker-lab/custom-web
prayogi@MSI:~/docker-lab/custom-web$ cat > index.html << 'EOF'
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
EOF
prayogi@MSI:~/docker-lab/custom-web$ cat > Dockerfile << 'EOF'
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
```

4. **Kompilasi dan Deployment Image Lokal:** Membangun *image* lokal bernama `pens-web:1.0` dan menjalankan kontainernya dengan nama `pens-app` pada port `9090`.

```bash
prayogi@MSI:~/docker-lab/custom-web$ docker build -t pens-web:1.0 .
[+] Building 21.8s (7/7) FINISHED                                                                        docker:default
 => [internal] load build definition from Dockerfile                                                               0.0s
 => => transferring dockerfile: 192B                                                                               0.0s
 => [internal] load metadata for docker.io/library/nginx:1.26-alpine                                               3.3s
 => [internal] load .dockerignore                                                                                  0.0s
 => => transferring context: 2B                                                                                    0.0s
 => [internal] load build context                                                                                  0.0s
 => => transferring context: 98B                                                                                   0.0s
 => [1/2] FROM docker.io/library/nginx:1.26-alpine@sha256:1eadbb07820339e8bbfed18c771691970baee292ec4ab2558f1453d  18.0s
 => [2/2] COPY index.html /usr/share/nginx/html/index.html                                                         0.1s
 => exporting to image                                                                                             0.2s
 => => exporting layers                                                                                            0.1s
 => => naming to docker.io/library/pens-web:1.0                                                                    0.0s

prayogi@MSI:~/docker-lab/custom-web$ docker run -d --name pens-app -p 9090:80 pens-web:1.0
daecb79a8b81533cac4e6ac6991139876b213fdd784ce74cbc8133cdb70d6e47
```

5. **Verifikasi Akhir Kontainer Kustom:** Memastikan kontainer berjalan stabil dan menguji respons aplikasinya.

```bash
prayogi@MSI:~/docker-lab/custom-web$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS          PORTS                                     NAMES
daecb79a8b81   pens-web:1.0   "/docker-entrypoint.…"   15 seconds ago   Up 15 seconds   0.0.0.0:9090->80/tcp, [::]:9090->80/tcp   pens-app
prayogi@MSI:~/docker-lab/custom-web$ curl http://localhost:9090
<h1>Docker Lab PENS</h1>
<p>Container berhasil berjalan.</p>
```

## 3. ANALISIS DAN REFLEKSI OPERASIONAL

### 1. Analisis Masalah dan Cara Mendiagnosisnya

Selama proses eksplorasi dan praktikum berlangsung, ditemukan beberapa kendala teknis operasional yang berhasil diidentifikasi dan diselesaikan melalui tahapan berikut:

#### A. Kendala 1: Ketiadaan Argumen Konteks pada Perintah Build
* **Perintah Pemicu Error:**
  ```bash
  prayogi@MSI:~/docker-lab/custom-web$ docker build -t pens-web:1.0
  ERROR: docker: 'docker buildx build' requires 1 argument
  Usage:  docker buildx build [OPTIONS] PATH | URL | -
  Run 'docker buildx build --help' for more information
  ```
* **Gejala / Pesan Error:** CLI Docker menolak eksekusi karena kekurangan argumen penunjuk direktori dan menampilkan pesan error `ERROR: docker: 'docker buildx build' requires 1 argument`.
* **Diagnosis & Solusi:** Perintah `build` memerlukan parameter jalur direktori (*build context*) sebagai acuan sumber data file. Masalah diatasi dengan menambahkan spasi dan tanda titik (`.`) di akhir perintah untuk merepresentasikan direktori aktif saat ini (`docker build -t pens-web:1.0 .`), sehingga proses kompilasi *layer* berhasil diselesaikan dengan sukses.

#### B. Kendala 2: Ketiadaan Berkas Manifes Konfigurasi pada Docker Compose
* **Perintah Pemicu Error:**
  ```bash
  prayogi@MSI:~/docker-lab/custom-web$ mkdir -p ~/docker-lab/compose-test && cd ~/docker-lab/compose-test
  prayogi@MSI:~/docker-lab/compose-test$ docker compose up -d
  no configuration file provided: not found
  ```
* **Gejala / Pesan Error:** Sistem orkestrasi gagal membaca konfigurasi karena berkas manifes tidak ditemukan di dalam direktori kerja, sehingga mengeluarkan pesan error `no configuration file provided: not found`.
* **Diagnosis & Solusi:** Layanan Docker Compose memerlukan berkas manifes bernama `docker-compose.yml` di dalam direktori kerja aktif. Masalah diselesaikan dengan membuat berkas konfigurasi dasar menggunakan perintah `cat` yang mendefinisikan `services`, `image`, dan pemetaan `ports` sebelum menjalankan ulang perintah `docker compose up -d`.

  ```bash
  prayogi@MSI:~/docker-lab/compose-test$ cat > docker-compose.yml << 'EOF'
  services:
    web-frontend:
      image: nginx:1.26-alpine
      ports:
        - "7777:80"
  EOF
  prayogi@MSI:~/docker-lab/compose-test$ docker compose up -d
  [+] up 3/3
   ✔ Image nginx:1.26-alpine                    Pulled
   ✔ Network compose-test_default               Created
   ✔ Container compose-test-web-frontend-1      Started
  ```

### 2. Risiko Keamanan dan Operasional

* **Risiko Eskalasi Hak Akses (*Privilege Escalation*):** Penggunaan *daemon* Docker standar yang berjalan dengan hak istimewa `root` atau penambahan user ke dalam grup `docker` memberikan level kendali yang setara dengan `root` pada sistem *host*. Jika aplikasi web di dalam kontainer mengalami kompromi (*remote code execution*), penyerang berpotensi membobol isolasi dan mengambil alih sistem operasi *host*.
* **Ketergantungan pada Tag Image Publik:** Penggunaan *tag image* yang tidak spesifik atau rentan terhadap perubahan di repositori publik dapat mendatangkan celah keamanan tak terduga (*vulnerabilities*) ke dalam sistem produksi.

### 3. Rekomendasi Perbaikan untuk Lingkungan *Production-Like*

* Menerapkan pembatasan hak akses dengan beralih ke arsitektur **Docker Rootless Mode** guna meredam dampak buruk apabila terjadi pembobolan pada kontainer.
* Melakukan pemindaian kerentanan (*vulnerability scanning*) secara otomatis terhadap seluruh *image* kustom sebelum artefak di-*deploy* ke lingkungan produksi.