# Laporan Workshop DevOps — Bab 8: Hardening Container, Secrets, Trivy, dan Private Registry

| Atribut | Keterangan |
| :--- | :--- |
| **Nama** | Muhammad Bagas Prayogi |
| **NRP** | 3126640057 |
| **Program Studi** | Sarjana Terapan Lanjut Jenjang Teknik Informatika |
| **Jurusan / Kampus** | Departemen Teknik Informatika dan Komputer — Politeknik Elektronika Negeri Surabaya |
| **Dosen Pengampu** | Dr. Ferry Astika Saputra, ST, M.Sc |
| **Lingkungan Eksekusi** | Ubuntu WSL2 (`prayogi@MSI`) |
| **Tanggal** | 15 Desember 2026 |

---

## 1. Pendahuluan & Tujuan Praktikum

### 1.1. Latar Belakang
Keamanan kontainer pada Docker menuntut penerapan strategi *defense-in-depth* secara menyeluruh sepanjang siklus hidup aplikasi karena kontainer berbagi kernel host yang sama dan hanya mengandalkan Linux *namespace* serta *cgroup* sebagai batas isolasi. Tanpa penguatan keamanan (*hardening*), celah konfigurasi seperti penggunaan pengguna `root`, pemasangan `/var/run/docker.sock` ke dalam kontainer, atau kredensial yang tertanam di dalam *image layer* dapat dieksploitasi untuk mengambil alih kendali penuh atas host.

Oleh karena itu, pengamanan harus diterapkan sejak tahap pembangunan (*build*) melalui pemilihan *base image* minimal, penggunaan *multi-stage build*, serta penyaringan berkas sensitif dengan `.dockerignore`. Pada tahap *runtime*, keamanan diperkuat dengan menjalankan proses sebagai pengguna non-root (UID `10001`), menghapus seluruh Linux *capabilities* berlebih (`cap_drop: ALL`), mengaktifkan `no-new-privileges`, mengunci sistem berkas utama menjadi *read-only* dengan ruang tulis terbatas pada `tmpfs`, membatasi sumber daya (CPU, memori, dan PID), serta menyuntikkan kredensial melalui mekanisme *file secret mount* (`/run/secrets/`). Selanjutnya, pemindaian kerentanan otomatis menggunakan Trivy bertindak sebagai *security gate* sebelum artefak didistribusikan ke *private registry* yang dilindungi enkripsi TLS dan autentikasi `htpasswd`.

### 1.2. Tujuan Praktikum
1. Mengidentifikasi permukaan serangan (*attack surface*) umum pada Docker: kontainer `root`, soket yang terekspos, *hardcoded secret*, image rentan, dan penyalahgunaan sumber daya.
2. Menerapkan konfigurasi *non-root user*, *read-only filesystem*, *drop capabilities*, dan *resource limits* pada Docker Compose.
3. Memindai arsip image dan konfigurasi dengan Trivy untuk mendeteksi CVE, miskonfigurasi, serta kebocoran *secret*.
4. Membangun *private registry* berenkripsi TLS dan terautentikasi untuk menguji alur *push/pull* serta penegakan *security gate*.

---

## 2. Arsitektur & Struktur Direktori Proyek

Seluruh berkas praktikum ditempatkan pada direktori kerja terisolasi `~/docker-lab/bab-8` dengan pemisahan ketat antara kode sumber aplikasi, berkas *secret*, aset keamanan *registry*, skrip otomatisasi, dan keluaran bukti audit (*evidence*):

```text
bab-8/
├── .env.example
├── .env
├── .gitignore
├── .dockerignore
├── compose.yaml
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── secrets/
│   ├── app_secret.txt.example
│   └── app_secret.txt
├── registry/
│   ├── auth/
│   │   └── htpasswd
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── scan-image.sh
│   ├── push-registry.sh
│   └── verify-hardening.sh
└── reports/
```

---

## 3. Dokumentasi Pelaksanaan Praktikum (Langkah 1 – 25)

### 3.1. Langkah 1–3: Inisialisasi Direktori, Konfigurasi Lingkungan, & Penyaringan Berkas

#### A. Menyiapkan Direktori Kerja (`~/docker-lab/bab-8`)
Tahap awal dimulai dengan membuat direktori kerja induk beserta seluruh subdirektorinya menggunakan *brace expansion* Bash, mengatur hak akses ketat (`chmod 700`) pada direktori sensitif (`secrets`, `registry`, `registry/certs`, `registry/auth`), serta membuat berkas penanda `reports/.gitkeep`.

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

#### B. Konfigurasi Variabel Lingkungan (`.env.example` & `.env`)
Berkas `.env.example` dibuat sebagai templat terpusat untuk menyimpan identitas image dan kredensial akses *private registry* tanpa menuliskannya secara *hardcoded* di dalam skrip maupun `compose.yaml`. Berkas tersebut kemudian disalin menjadi `.env` dan dikunci dengan `chmod 600`.

```bash
cat <<'EOF' > .env.example
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
EOF

cp .env.example .env
chmod 600 .env
```

#### C. Penyaringan Repositori & Build Context (`.gitignore` & `.dockerignore`)
Untuk mencegah kebocoran materi kriptografi, kredensial aktif, dan artefak lokal berukuran besar ke Git maupun ke lapisan *image*, disusun dua berkas pengecualian berikut:

```gitignore
# .gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

```dockerignore
# .dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

---

### 3.2. Langkah 4–7: Kode Aplikasi Flask, Multi-Stage Dockerfile, & Secret Runtime

#### A. Penguncian Dependensi (`app/requirements.txt`)
Daftar pustaka Python dikunci secara eksplisit untuk menjamin reproduktibilitas *build* dan konsistensi audit kerentanan:

```text
Flask==3.1.3
gunicorn==26.1.0
```

#### B. Kode Sumber Layanan Web (`app/app.py`)
Aplikasi Flask dirancang untuk membaca berkas rahasia langsung dari jalur standar Docker Compose *secrets* (`/run/secrets/app_secret`), bukan dari variabel lingkungan. Endpoint `/` menampilkan identitas proses (`uid`, `gid`) dan indikator `secret_mounted`, sedangkan `/health` memvalidasi ketersediaan berkas *secret*.

```python
# app/app.py
import os
from pathlib import Path
from flask import Flask, jsonify

app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_mounted=SECRET_PATH.is_file(),
    )


@app.get("/health")
def health():
    if not SECRET_PATH.is_file():
        return jsonify(status="degraded", reason="secret_missing"), 503
    return jsonify(status="ok"), 200
```

#### C. Multi-Stage Dockerfile (`app/Dockerfile`)
*Dockerfile* menerapkan arsitektur *multi-stage build* berbasis `python:3.11.16-slim`. Tahap `builder` memasang paket ke dalam `/opt/venv`, sedangkan tahap `runtime` hanya menyalin hasil instalasi tersebut dan menjalankan Gunicorn menggunakan akun non-root `appuser` (`USER 10001:10001`) dengan `--worker-tmp-dir=/tmp` agar tetap berfungsi pada *root filesystem* yang bersifat *read-only*.

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.11.16-slim AS builder
ENV PIP_DISABLE_PIP_VERSION_CHECK=1 PIP_NO_CACHE_DIR=1
WORKDIR /build
COPY app/requirements.txt ./requirements.txt
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt

FROM python:3.11.16-slim AS runtime
ARG APP_UID=10001
ARG APP_GID=10001
ENV PATH="/opt/venv/bin:${PATH}" PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
RUN groupadd --gid "${APP_GID}" appgroup \
    && useradd --uid "${APP_UID}" --gid "${APP_GID}" --no-create-home --shell /usr/sbin/nologin appuser
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py
USER 10001:10001
EXPOSE 8080
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]
CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

#### D. Pembangkitan Berkas Secret (`secrets/app_secret.txt`)
Nilai acak 256-bit dibangkitkan menggunakan OpenSSL ke dalam `secrets/app_secret.txt` disertai templat contohnya:

```bash
echo "GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB" > secrets/app_secret.txt.example
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
```

---

### 3.3. Langkah 8–13: Orkestrasi `compose.yaml`, Skrip Otomatisasi, & Validasi Statis

#### A. Definisi Orkestrasi & Hardening (`compose.yaml`)
Berkas `compose.yaml` mengatur tiga layanan terpisah beserta kontrol *defense-in-depth* pada level kontainer:

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs:/certs:ro
      - ./registry/auth:/auth:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=512m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  app-net:
    internal: false
  registry-net:
    internal: false
```

#### B. Ringkasan Empat Skrip Otomatisasi (`scripts/`)
1. **`scripts/generate-registry-assets.sh`**: Membangkitkan kunci privat RSA 3072-bit (`domain.key`), sertifikat X.509 *self-signed* berlaku 365 hari dengan ekstensi SAN `DNS:localhost, IP:127.0.0.1` (`domain.crt`), serta hash kata sandi *bcrypt* (`htpasswd`) menggunakan kontainer sementara `httpd:2.4-alpine`.
2. **`scripts/scan-image.sh`**: Mengekspor `pens-web:1.0` menjadi arsip `reports/pens-web-1.0.tar`, menjalankan Trivy untuk memindai CVE (`trivy-image.json`), menghasilkan SBOM CycloneDX (`pens-web-1.0.cdx.json`), mengaudit miskonfigurasi (`trivy-config.txt`), memindai kebocoran *secret* (`trivy-secret.txt`), serta menegakkan *security gate* untuk kerentanan `HIGH`/`CRITICAL` yang sudah tersedia perbaikannya (`--ignore-unfixed`).
3. **`scripts/push-registry.sh`**: Memeriksa berkas `reports/gate-status.txt`; apabila bernilai `PASS`, skrip melakukan `docker login`, `tag`, `push`, dan `pull` ke `localhost:5000/pens-web:1.0`, lalu memverifikasi katalog dan digest repositori melalui endpoint HTTPS `/v2/_catalog` dan `/v2/pens-web/tags/list`.
4. **`scripts/verify-hardening.sh`**: Menjalankan 11 pengujian *negative test* secara otomatis untuk membuktikan isolasi pengguna non-root, penolakan tulis pada *root filesystem*, penghapusan *Linux capabilities*, aktivasi `NoNewPrivs`, kerahasiaan `/run/secrets/app_secret`, ketiadaan Docker socket, pembatasan sumber daya, kesehatan aplikasi, serta penolakan akses anonim pada *private registry*.

#### C. Validasi Statis Sebelum Eksekusi
Seluruh skrip diberikan hak eksekusi dan diperiksa validitas sintaksnya secara statis:

```bash
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done
python3 -m py_compile app/app.py
docker compose config --quiet
```

---

### 3.4. Langkah 14–18: Pembuatan Aset TLS, Trust Store Docker, & Build Runtime

Sertifikat TLS dan berkas kredensial dibangkitkan, kemudian sertifikat CA `domain.crt` didaftarkan ke *trust store* Docker pada `~/.docker/certs.d/localhost:5000/ca.crt` sebelum membangun *multi-stage image* aplikasi:

```bash
./scripts/generate-registry-assets.sh
# Output:
# [PASS] Sertifikat dan htpasswd berhasil dibuat.
# [INFO] Sertifikat berlaku 365 hari untuk localhost.

mkdir -p ~/.docker/certs.d/localhost:5000
cp registry/certs/domain.crt ~/.docker/certs.d/localhost:5000/ca.crt
docker compose build --pull app
# Output: Image pens-web:1.0 Built
```

Saat layanan dijalankan pertama kali menggunakan `docker compose up -d app registry`, terdeteksi bahwa `bab-8-registry-1` mengalami *restart loop* karena proses non-root di dalam `registry:3.1.1` tidak dapat membaca berkas `htpasswd` dan `domain.key` berizin `600`, serta jaringan `internal: true` memblokir penerusan port ke `127.0.0.1`. Setelah menyesuaikan izin baca menjadi `644` (direktori `755`) dan mengatur `internal: false`, kedua kontainer berjalan stabil:

```bash
chmod 755 registry registry/certs registry/auth
chmod 644 registry/auth/htpasswd registry/certs/domain.key
sed -i 's/internal: true/internal: false/g' compose.yaml
docker compose down
docker compose up -d app registry
docker compose ps
```

Keluaran verifikasi status kontainer:

```text
NAME               IMAGE            COMMAND                  SERVICE    CREATED          STATUS                    PORTS
bab-8-app-1        pens-web:1.0     "gunicorn --bind=0.0…"   app        17 seconds ago   Up 16 seconds (healthy)   127.0.0.1:8088->8080/tcp
bab-8-registry-1   registry:3.1.1   "/entrypoint.sh /etc…"   registry   17 seconds ago   Up 16 seconds             127.0.0.1:5000->5000/tcp
```

---

### 3.5. Langkah 19–21: Pengujian Endpoint Aplikasi & Verifikasi Kontrol Hardening

Pengujian akses ke endpoint utama aplikasi di `http://127.0.0.1:8088/` mengembalikan JSON yang membuktikan layanan berjalan sebagai `uid: 10001`, `gid: 10001`, dan berhasil memuat berkas rahasia:

```bash
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

```json
{
    "gid": 10001,
    "secret_mounted": true,
    "service": "pens-web",
    "status": "running",
    "uid": 10001
}
```

Selanjutnya dijalankan `./scripts/verify-hardening.sh` dan dilakukan ekspor konfigurasi *runtime* efektif (`HostConfig` dan `Config`) ke dalam folder `reports/`:

```bash
./scripts/verify-hardening.sh
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

| No | Kontrol Keamanan | Metode Pengujian & Bukti Verifikasi | Hasil |
| :--- | :--- | :--- | :--- |
| 1 | Identitas Pengguna Non-Root | `id -u` di dalam kontainer `app` mengembalikan UID `10001`. | **PASS** |
| 2 | Read-Only Root Filesystem | Percobaan `touch /unauthorized-write` ditolak oleh sistem berkas. | **PASS** |
| 3 | Ruang Tulis Terbatas (`tmpfs`) | Penulisan dan penghapusan berkas pada `/tmp` berjalan normal. | **PASS** |
| 4 | Penghapusan Linux Capabilities | Nilai `CapEff` pada `/proc/1/status` bernilai `0000000000000000`. | **PASS** |
| 5 | Pemblokiran Eskalasi Privilege | Flag `NoNewPrivs` pada `/proc/1/status` bernilai aktif (`1`). | **PASS** |
| 6 | Ketersediaan File Secret | Berkas `/run/secrets/app_secret` dapat dibaca secara *read-only* oleh aplikasi. | **PASS** |
| 7 | Isolasi Environment Variable | Pemeriksaan `env` memastikan tidak ada variabel `APP_SECRET` yang terekspos. | **PASS** |
| 8 | Isolasi Docker Socket | Soket `/var/run/docker.sock` tidak terpasang di dalam kontainer aplikasi. | **PASS** |
| 9 | Pembatasan Sumber Daya | `docker inspect` mengonfirmasi batas memori 256 MB, 0.5 CPU, dan 100 PID. | **PASS** |
| 10 | Healthcheck Aplikasi | Endpoint `http://127.0.0.1:8088/health` merespons HTTP 200 OK. | **PASS** |
| 11 | Autentikasi Private Registry | Permintaan tanpa kredensial ke `https://localhost:5000/v2/` ditolak (HTTP 401). | **PASS** |

---

### 3.6. Langkah 22–25: Pemindaian Trivy, Penegakan Security Gate, & Pembersihan Lab

Pada saat menjalankan `./scripts/scan-image.sh`, kontainer Trivy mengunduh basis data kerentanan CVE (`trivy-db:2` sebesar `147.82 MiB`) ke dalam volume `trivy-cache`. Setelah kapasitas `tmpfs /tmp` pada layanan `trivy` dinaikkan dari `64m` menjadi `512m`, proses pemindaian berjalan tuntas dan mendeteksi adanya kerentanan tingkat `HIGH`/`CRITICAL` yang sudah tersedia perbaikannya pada paket OS bawaan Debian 13.7. Sesuai kebijakan *security gate*, skrip mencatat status `BLOCKED` ke `reports/gate-status.txt`.

```bash
./scripts/scan-image.sh
# Output akhir:
# [BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi.
# [INFO] Tinjau reports/trivy-gate.txt dan perbarui image.

cat reports/gate-status.txt
# Output: BLOCKED

curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
# Output: HTTP 401

./scripts/push-registry.sh
# Output: [BLOCKED] Image belum lulus security gate.
```

Untuk memastikan bahwa berkas `secrets/app_secret.txt` tidak bocor ke dalam lapisan image, dilakukan pemeriksaan riwayat pembangunan (`docker history --no-trunc`) serta pencarian langsung di dalam sistem berkas kontainer terisolasi (`--network none`):

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
grep -qF -f secrets/app_secret.txt reports/docker-history.txt && echo FAIL || echo PASS
# Output: PASS

docker run --rm -i --network none --entrypoint sh pens-web:1.0 \
  -c 'read -r s; grep -rqsF "$s" /app /opt /etc /usr/local && echo FAIL || echo PASS' \
  < secrets/app_secret.txt
# Output: PASS
```

Sebagai langkah penutup, seluruh kontainer, jaringan, dan volume sementara dibersihkan sementara berkas bukti audit di dalam `reports/` tetap dipertahankan:

```bash
docker compose --profile tools down --volumes --remove-orphans
```

---

## 4. Analisis Masalah & Penyelesaian Teknis Selama Praktikum

Selama proses eksekusi praktikum pada lingkungan Ubuntu WSL2, ditemukan tiga kendala teknis yang berhasil didiagnosis dan diselesaikan sebelum pengujian akhir:

| Gejala / Galat | Akar Masalah (Root Cause) | Tindakan Perbaikan |
| :--- | :--- | :--- |
| `dial unix /var/run/docker.sock: no such file or directory` | Layanan Docker daemon di dalam WSL2 belum aktif saat skrip pembuatan aset dijalankan pertama kali. | Menjalankan layanan Docker daemon serta menghapus berkas kunci setengah jadi sebelum mengulang skrip. |
| `registry-1` berstatus `Restarting` & koneksi `127.0.0.1:8088` ditolak | User non-root kontainer `registry:3.1.1` tidak dapat membaca `htpasswd`/`domain.key` berizin `600`, serta mode jaringan `internal: true` memblokir penerusan port ke host. | Mengatur izin berkas aset registry menjadi `644` (direktori `755`) dan mengubah jaringan Compose menjadi `internal: false`. |
| `write /tmp/trivy-.../db.tar.gz: no space left on device` | Ukuran database kerentanan Trivy mencapai `147.82 MiB`, melebihi alokasi awal `tmpfs /tmp` pada layanan `trivy` yang hanya sebesar `64m`. | Menaikkan kapasitas `tmpfs /tmp` khusus layanan `trivy` di `compose.yaml` menjadi `512m`. |

---

## 5. Evaluasi dan Latihan Mandiri

1. **Mengapa pengguna `root` di dalam container tetap berbahaya meskipun bukan selalu `root` host?**
   Kontainer berbagi kernel yang sama dengan sistem operasi host. Tanpa pemetaan *user namespace*, UID `0` di dalam kontainer dikenali kernel sebagai UID `0` yang sama. Jika terjadi kerentanan *container escape* atau kesalahan konfigurasi seperti pemasangan volume direktori host sensitif, mode `--privileged`, atau kapabilitas kernel berlebih, penyerang dapat memodifikasi berkas sistem dan mengambil alih kendali host.

2. **Apa kelemahan menyimpan *secret* pada *environment variable*?**
   Variabel lingkungan mudah terekspos melalui perintah `docker inspect`, pembacaan `/proc/<pid>/environ`, laporan *crash dump*, maupun pencatatan *log* aplikasi. Selain itu, variabel lingkungan otomatis diwariskan ke seluruh proses anak (*child processes*) sehingga memperluas permukaan kebocoran dibandingkan mekanisme *file secret mount* pada `/run/secrets/`.

3. **Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?**
   Keputusan diambil melalui *triage* berbasis konteks risiko:
   - **Segera diperbaiki:** Apabila komponen rentan aktif digunakan, jalur kodenya dapat diakses dari luar (*reachable*), tersedia eksploit aktif, dan *patch* resmi sudah dirilis.
   - **Dapat ditoleransi sementara:** Apabila belum tersedia perbaikan (*unfixed*), fungsi rentan tidak dieksekusi, atau terlindungi oleh kontrol kompensasi (isolasi jaringan, *read-only rootfs*, `cap_drop: ALL`) dengan persetujuan pengecualian resmi yang memiliki batas waktu kedaluwarsa.

4. **Apa perbedaan *private registry* biasa dan *registry* dengan *policy scanning gate*?**
   *Private registry* biasa hanya menyediakan penyimpanan dan kontrol akses autentikasi/otorisasi (TLS dan `htpasswd`), sehingga setiap image yang diunggah pengguna sah langsung diterima tanpa pemeriksaan isi. Sementara itu, *registry* yang dilengkapi *policy scanning gate* menerapkan pemindaian otomatis (seperti Trivy) untuk mengevaluasi CVE, miskonfigurasi, dan kebocoran *secret*; hanya image berstatus `PASS` yang diizinkan masuk dan dipromosikan, sedangkan yang melanggar kebijakan otomatis diblokir (`BLOCKED`).

5. **Mengapa Docker socket setara dengan akses administratif ke Docker host?**
   Berkas `/var/run/docker.sock` merupakan antarmuka komunikasi utama menuju Docker daemon yang berjalan dengan hak akses `root` di host. Kontainer yang memiliki akses ke soket ini dapat memerintahkan daemon membuat kontainer baru dalam mode `--privileged` atau memasang direktori root host (`/:/host`) sebagai volume, sehingga memberikan kendali penuh setara `root` atas seluruh mesin host.

---

## 6. Kesimpulan

Penerapan *defense-in-depth* pada siklus hidup kontainer terbukti efektif memperkecil *attack surface* aplikasi secara terukur. Kombinasi *multi-stage build*, pengguna non-root (UID `10001`), *read-only root filesystem*, penghapusan seluruh kapabilitas kernel (`cap_drop: ALL`), `no-new-privileges`, pembatasan sumber daya, serta penyuntikan kredensial melalui `/run/secrets/app_secret` berhasil lolos seluruh 11 pengujian *negative test* tanpa kebocoran data rahasia ke lapisan image maupun variabel lingkungan. Integrasi pemindaian Trivy secara luring tanpa mengekspos Docker socket juga berhasil menegakkan *security gate* yang memblokir distribusi image berkerentanan `HIGH`/`CRITICAL` ke *private registry* terproteksi TLS dan `htpasswd`.