# LAPORAN WORKSHOP DEVOPS

## BAB 3 (CHEATSHEETS): DOCKER NETWORK, VOLUME, BIND MOUNT, TMPFS, DAN COMPOSE

* **Nama:** Muhammad Bagas Prayogi (3126640057)
* **Dosen Pengajar:** Dr. Ferry Astika Saputra, ST, M.Sc
* **Program Studi:** Sarjana Terapan Lanjut Jenjang Teknik Informatika
* **Departemen:** Teknik Informatika dan Komputer — Politeknik Elektronika Negeri Surabaya (2026)

---

## 1. TUJUAN PRAKTIKUM

Praktikum ini memiliki tujuan utama agar mahasiswa mampu:

1. Menulis file konfigurasi deklaratif `compose.yaml` untuk mengorkestrasi aplikasi multi-kontainer yang melibatkan *service*, *network*, *volume*, dan *healthcheck*.
2. Membedakan penggunaan *volume* untuk data persisten basis data dan *bind mount* untuk kode sumber/konfigurasi *host*.
3. Menerapkan segmentasi jaringan (`frontend` dan `backend`) sebagai batas keamanan arsitektur.
4. Mengelola siklus hidup aplikasi secara komprehensif mulai dari `build`, `up`, `ps`, pengujian integrasi (`curl`), inspeksi `logs`, hingga pembersihan lingkungan menggunakan `down`.

---

## 2. LANGKAH-LANGKAH PRAKTIKUM

### 1. Membuat Direktori Praktikum

Mempersiapkan struktur direktori kerja terisolasi untuk layanan `app` dan `html` di lingkungan WSL.

```bash
prayogi@MSI:~/docker-lab/bab-3/app$ cd ~
prayogi@MSI:~/docker-lab/bab-3$ mkdir -p ~/docker-lab/bab-3/app
prayogi@MSI:~/docker-lab/bab-3$ ls
app  data-vol-backup.tar.gz  docker-compose.yml  html  nginx.conf
```

### 2. Menulis `compose.yaml`

Mendefinisikan tiga layanan (`web`, `app`, `db`) menggunakan editor teks Nano. Konfigurasi ini secara spesifik membatasi publikasi port Nginx hanya pada antarmuka *loopback* (`127.0.0.1:8080:80`) demi keamanan.

```bash
prayogi@MSI:~/docker-lab/bab-3$ nano compose.yaml
```

Isi konfigurasi `compose.yaml`:

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks:
      - frontend
    depends_on:
      - app

  app:
    build:
      context: ./app
    environment:
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: labdb
      DB_USER: labuser
      DB_PASS: labpass123
    networks:
      - frontend
      - backend
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: labdb
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD: labpass123
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U labuser -d labdb"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pg-data:

networks:
  frontend:
  backend:
```

### 3. Membuat Aplikasi Flask (`requirements.txt` dan `app.py`)

Mendefinisikan pustaka Python yang dibutuhkan (`Flask`, `psycopg`, `gunicorn`) dan membuat logika routing API untuk memverifikasi koneksi aplikasi *backend* ke database PostgreSQL.

```bash
prayogi@MSI:~/docker-lab/bab-3$ nano app/requirements.txt
```

Isi `app/requirements.txt`:

```text
Flask==3.1.2
psycopg[binary]==3.2.9
gunicorn==23.0.0
```

```bash
prayogi@MSI:~/docker-lab/bab-3$ nano app/app.py
```

Isi `app/app.py`:

```python
import os

import psycopg
from flask import Flask, jsonify

app = Flask(__name__)


def database_connection():
    return psycopg.connect(
        host=os.environ["DB_HOST"],
        port=os.getenv("DB_PORT", "5432"),
        dbname=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASS"],
    )


@app.get("/")
def index():
    try:
        with database_connection() as connection:
            with connection.cursor() as cursor:
                cursor.execute("SELECT version();")
                database_version = cursor.fetchone()[0]

        return jsonify(
            status="ok",
            message="Nginx, Flask, dan PostgreSQL berhasil terhubung",
            database=database_version,
        )
    except Exception as error:
        return jsonify(
            status="error",
            message="Koneksi database gagal",
            detail=str(error),
        ), 500


@app.get("/health")
def health():
    return jsonify(status="healthy")
```

### 4. Membuat `Dockerfile` Aplikasi

Membuat resep pembentukan *image* kustom berbasis `python:3.12-slim`. `Dockerfile` ini dikonfigurasi untuk menjalankan aplikasi menggunakan *user* non-root (`USER appuser`) agar lebih aman dari potensi eskalasi hak akses.

```bash
prayogi@MSI:~/docker-lab/bab-3$ nano app/Dockerfile
```

Isi `app/Dockerfile`:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN useradd --system --uid 10001 appuser
USER appuser

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

### 5. Membuat Konfigurasi Nginx (`nginx.conf`)

Menyiapkan konfigurasi *reverse proxy* yang meneruskan *traffic* dari port `80` menuju layanan *backend* (Flask) di port `5000`, serta mengatur pengalamatan rute lokasi spesifik `/static.html` untuk memuat berkas statis dari *host*.

```bash
prayogi@MSI:~/docker-lab/bab-3$ nano nginx.conf
```

Isi `nginx.conf`:

```nginx
upstream flask_backend {
    server app:5000;
}

server {
    listen 80;
    server_name localhost;

    location / {
        proxy_pass http://flask_backend;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    location = /static.html {
        root /usr/share/nginx/html;
    }
}
```

### 6. Membuat Halaman Statis Opsional

Membuat berkas HTML sederhana sebagai aset statis yang nantinya akan di-*mount* oleh Nginx. Sesuai modul, berkas ini awalnya dinamakan `index.html`.

```bash
prayogi@MSI:~/docker-lab/bab-3$ nano html/index.html
```

Isi `html/index.html`:

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Laboratorium Docker Compose</title>
</head>
<body>
    <h1>Docker Compose Bab 3</h1>
    <p>Bind mount Nginx berhasil digunakan.</p>
</body>
</html>
```

### 7. Memvalidasi Compose

Memverifikasi keabsahan sintaks YAML dan melihat struktur layanan yang siap dijalankan guna memastikan tidak ada kesalahan indentasi.

```bash
prayogi@MSI:~/docker-lab/bab-3$ docker compose config
WARN[0000] Found multiple config files with supported names: /home/prayogi/docker-lab/bab-3/compose.yaml, /home/prayogi/docker-lab/bab-3/docker-compose.yml
WARN[0000] Using /home/prayogi/docker-lab/bab-3/compose.yaml
name: bab-3
services:
  app:
    build:
      context: /home/prayogi/docker-lab/bab-3/app
      dockerfile: Dockerfile
    depends_on:
      db:
        condition: service_healthy
        required: true
    environment:
      DB_HOST: db
      DB_NAME: labdb
      DB_PASS: labpass123
      DB_PORT: "5432"
      DB_USER: labuser
    networks:
      backend: null
      frontend: null
  db:
    environment:
      POSTGRES_DB: labdb
      POSTGRES_PASSWORD: labpass123
      POSTGRES_USER: labuser
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U labuser -d labdb
      timeout: 5s
      interval: 5s
      retries: 5
    image: postgres:16-alpine
    networks:
      backend: null
    volumes:
      - type: volume
        source: pg-data
        target: /var/lib/postgresql/data
        volume: {}
  web:
    depends_on:
      app:
        condition: service_started
        required: true
    image: nginx:alpine
    networks:
      frontend: null
    ports:
      - mode: ingress
        host_ip: 127.0.0.1
        target: 80
        published: "8080"
        protocol: tcp
    volumes:
      - type: bind
        source: /home/prayogi/docker-lab/bab-3/html
        target: /usr/share/nginx/html
        read_only: true
        bind: {}
      - type: bind
        source: /home/prayogi/docker-lab/bab-3/nginx.conf
        target: /etc/nginx/conf.d/default.conf
        read_only: true
        bind: {}
networks:
  backend: null
  frontend: null
volumes:
  pg-data:
    name: bab-3_pg-data

prayogi@MSI:~/docker-lab/bab-3$ docker compose config --services
WARN[0000] Found multiple config files with supported names: /home/prayogi/docker-lab/bab-3/compose.yaml, /home/prayogi/docker-lab/bab-3/docker-compose.yml
WARN[0000] Using /home/prayogi/docker-lab/bab-3/compose.yaml
db
app
web
```

### 8. Menjalankan Stack

Melakukan *build image* dan menghidupkan seluruh layanan kontainer secara asinkron di latar belakang (*detached mode*).

```bash
prayogi@MSI:~/docker-lab/bab-3$ docker compose up -d --build
WARN[0000] Found multiple config files with supported names: /home/prayogi/docker-lab/bab-3/compose.yaml, /home/prayogi/docker-lab/bab-3/docker-compose.yml
WARN[0000] Using /home/prayogi/docker-lab/bab-3/compose.yaml
[+] Building 39.3s (13/13) FINISHED
 => [internal] load build definition from Dockerfile                                                               0.0s
 => => transferring dockerfile: 307B                                                                               0.0s
 => [internal] load metadata for docker.io/library/python:3.12-slim                                                5.5s
 => [1/6] FROM docker.io/library/python:3.12-slim@sha256:2f17fc044b579bab382c2e8004d3a686e2cb9a83de48e70534b94cd  20.7s
 => [2/6] WORKDIR /app                                                                                             0.2s
 => [3/6] COPY requirements.txt .                                                                                  0.0s
 => [4/6] RUN pip install --no-cache-dir -r requirements.txt                                                      10.9s
 => [5/6] COPY app.py .                                                                                            0.0s
 => [6/6] RUN useradd --system --uid 10001 appuser                                                                 0.3s
 => exporting to image                                                                                             1.5s
 => => naming to docker.io/library/bab-3-app:latest                                                                0.0s
[+] up 4/4
 ✔ Image bab-3-app          Built                                                                                 39.5s
 ✔ Container bab-3-app-1    Started                                                                                6.4s
 ✔ Container bab-3-web-1    Started                                                                                6.1s
 ✔ Container bab-3-db-1     Healthy                                                                                5.7s
```

### 9. Menguji Aplikasi

Memvalidasi fungsionalitas keseluruhan sistem dengan mengeksekusi tiga permintaan HTTP (*API Root*, *Health Check*, dan *Static Page*) melalui utilitas CLI `curl`.

```bash
prayogi@MSI:~/docker-lab/bab-3$ curl http://localhost:8080/
{"database":"PostgreSQL 16.15 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0) 15.2.0, 64-bit","message":"Nginx, Flask, dan PostgreSQL berhasil terhubung","status":"ok"}

prayogi@MSI:~/docker-lab/bab-3$ curl -i http://localhost:8080/health
HTTP/1.1 200 OK
Server: nginx/1.31.5
Date: Wed, 23 Sep 2026 01:29:48 GMT
Content-Type: application/json
Content-Length: 21
Connection: keep-alive

{"status":"healthy"}

prayogi@MSI:~/docker-lab/bab-3$ curl http://localhost:8080/static.html
<html>
<head><title>404 Not Found</title></head>
<body>
<center><h1>404 Not Found</h1></center>
<hr><center>nginx/1.31.5</center>
</body>
</html>
```

### 10. Memeriksa Log

Melakukan inspeksi rekam jejak (*log*) operasional dari keseluruhan *stack* untuk mendeteksi anomali *request*, keberhasilan proses integrasi `gunicorn`, dan proses rilis PostgreSQL.

```bash
prayogi@MSI:~/docker-lab/bab-3$ docker compose logs --tail 100
app-1  | [2026-09-23 01:26:08 +0000] [1] [INFO] Starting gunicorn 23.0.0
app-1  | [2026-09-23 01:26:08 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
app-1  | [2026-09-23 01:26:08 +0000] [1] [INFO] Using worker: sync
app-1  | [2026-09-23 01:26:08 +0000] [7] [INFO] Booting worker with pid: 7
app-1  | [2026-09-23 01:26:08 +0000] [8] [INFO] Booting worker with pid: 8
web-1  | /docker-entrypoint.sh: Configuration complete; ready for start up
web-1  | 2026/09/23 01:26:08 [notice] 1#1: nginx/1.31.5
web-1  | 172.21.0.1 - - [23/Sep/2026:01:29:44 +0000] "GET / HTTP/1.1" 200 178 "-" "curl/8.18.0"
web-1  | 172.21.0.1 - - [23/Sep/2026:01:29:48 +0000] "GET /health HTTP/1.1" 200 21 "-" "curl/8.18.0"
web-1  | 172.21.0.1 - - [23/Sep/2026:01:29:52 +0000] "GET /static.html HTTP/1.1" 404 153 "-" "curl/8.18.0"
web-1  | 2026/09/23 01:29:52 [error] 24#24: *5 open() "/usr/share/nginx/html/static.html" failed (2: No such file or directory), client: 172.21.0.1, server: localhost, request: "GET /static.html HTTP/1.1", host: "localhost:8080"
web-1  | 172.21.0.1 - - [23/Sep/2026:01:40:35 +0000] "GET /static.html HTTP/1.1" 200 227 "-" "curl/8.18.0"
db-1   | 2026-09-23 01:26:03.204 UTC [1] LOG:  database system is ready to accept connections
```

### 11. Menghentikan Lingkungan

Mematikan layanan dan memusnahkan jaringan tanpa menghapus volume data persisten basis data agar data tetap terlindungi pasca praktikum.

```bash
prayogi@MSI:~/docker-lab/bab-3$ docker compose down
[+] down 5/5
 ✔ Container bab-3-web-1    Removed
 ✔ Container bab-3-app-1    Removed
 ✔ Container bab-3-db-1     Removed
 ✔ Network bab-3_backend    Removed
 ✔ Network bab-3_frontend   Removed
```

---

## 3. ANALISIS TROUBLE DAN PENYELESAIAN

Selama proses perakitan infrastruktur multi-kontainer, ditemukan tiga kendala yang berhasil dianalisis dan diremediasi:

### 1. Docker API Connection Failed (Daemon Mati)

* **Gejala:** Eksekusi pertama `docker compose up -d --build` ditolak dengan galat `failed to connect to the docker API at unix:///var/run/docker.sock`.
* **Diagnosis & Solusi:** Sistem operasi WSL kehilangan koneksi ke *engine* Docker karena layanan (*daemon*) latar belakang dalam keadaan tidak aktif (berstatus mati setelah sistem di-*restart* atau *idle*). Masalah diatasi dengan mengeksekusi inisialisasi ulang menggunakan hak akses *superuser*: `sudo service docker start`.

```bash
prayogi@MSI:~/docker-lab/bab-3$ docker compose up -d --build
WARN[0000] Found multiple config files with supported names: /home/prayogi/docker-lab/bab-3/compose.yaml, /home/prayogi/docker-lab/bab-3/docker-compose.yml
WARN[0000] Using /home/prayogi/docker-lab/bab-3/compose.yaml
failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory
```

### 2. Warning Multiple Config Files

* **Gejala:** Proses instalasi *stack* selalu memunculkan log peringatan berwarna kuning `WARN[0000] Found multiple config files with supported names...`.
* **Diagnosis & Solusi:** Direktori kerja berisi dua berkas pengaturan yang bersinggungan: `docker-compose.yml` (artefak praktikum versi lama) dan `compose.yaml` (berkas praktikum terbaru). Walaupun Docker secara otomatis memilih versi terbaru (`compose.yaml`), berkas yang usang harus dibersihkan (`rm docker-compose.yml`) untuk menjaga kebersihan dan konsistensi direktori *environment* pengembangan.

```bash
prayogi@MSI:~/docker-lab/bab-3$ ls
app  compose.yaml  data-vol-backup.tar.gz  docker-compose.yml  html  nginx.conf
prayogi@MSI:~/docker-lab/bab-3$ rm docker-compose.yml
prayogi@MSI:~/docker-lab/bab-3$ ls
app  compose.yaml  data-vol-backup.tar.gz  html  nginx.conf
```

### 3. Inkonsistensi Logika Routing Nginx (`Error 404 Not Found`)

* **Gejala:** Saat melakukan pengujian akses berkas statis menggunakan perintah `curl http://localhost:8080/static.html`, *web server* mengembalikan galat `404 Not Found` alih-alih menampilkan struktur HTML.
* **Diagnosis & Solusi:** Terdapat inkonsistensi penulisan pada panduan modul. Pada langkah 5, aturan konfigurasi lokasi `nginx.conf` memerintahkan peladen untuk merender `/static.html` secara eksklusif. Namun, pada langkah 6, instruksi modul menyuruh membuat berkas dengan nama `index.html`. Akibat ketidakcocokan nama target tersebut, Nginx gagal menemukan berkasnya. Masalah ini berhasil diselesaikan dengan mengubah nama aset statis dari pihak *host* (*bind mount*) menjadi `static.html` menggunakan perintah `mv html/index.html html/static.html`. Setelah diuji ulang, halaman berhasil dirender dengan kode status `200 OK`.

```bash
prayogi@MSI:~/docker-lab/bab-3$ mv html/index.html html/static.html
prayogi@MSI:~/docker-lab/bab-3$ curl http://localhost:8080/static.html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Laboratorium Docker Compose</title>
</head>
<body>
    <h1>Docker Compose Bab 3</h1>
    <p>Bind mount Nginx berhasil digunakan.</p>
</body>
</html>
```