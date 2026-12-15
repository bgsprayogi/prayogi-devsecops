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

Keamanan kontainer pada Docker menuntut penerapan strategi *defense-in-depth* secara menyeluruh sepanjang siklus hidup aplikasi karena kontainer berbagi kernel host yang sama dan hanya mengandalkan Linux *namespace* serta *cgroup* sebagai batas isolasi. Tanpa penguatan keamanan (*hardening*), celah konfigurasi seperti penggunaan pengguna `root`, pemasangan `/var/run/docker.sock` ke dalam kontainer, atau kredensial yang tertanam di dalam *image layer* dapat dieksploitasi untuk mengambil alih kendali penuh atas host. Oleh karena itu, pengamanan harus diterapkan sejak tahap pembangunan (*build*) melalui *base image* minimal, *multi-stage build*, dan penyaringan berkas sensitif dengan `.dockerignore`.

Pada tahap *runtime*, keamanan diperkuat dengan menjalankan proses sebagai pengguna non-root (UID `10001`), menghapus seluruh Linux *capabilities* berlebih (`cap_drop: ALL`), mengaktifkan `no-new-privileges`, mengunci sistem berkas utama menjadi *read-only* dengan ruang tulis terbatas pada `tmpfs`, membatasi sumber daya (CPU, memori, dan PID), serta menyuntikkan kredensial melalui mekanisme *file secret mount* (`/run/secrets/`). Selanjutnya, pemindaian kerentanan otomatis menggunakan Trivy bertindak sebagai *security gate* sebelum artefak didistribusikan ke *private registry* yang dilindungi enkripsi TLS dan autentikasi `htpasswd`.

### Tujuan Praktikum
* Mengidentifikasi permukaan serangan (*attack surface*) umum pada Docker: kontainer `root`, soket yang terekspos, *hardcoded secret*, image rentan, dan penyalahgunaan sumber daya.
* Menerapkan konfigurasi *non-root user*, *read-only filesystem*, *drop capabilities*, dan *resource limits* pada Docker Compose.
* Memindai arsip image dan konfigurasi dengan Trivy untuk mendeteksi CVE, miskonfigurasi, serta kebocoran *secret*.
* Membangun *private registry* berenkripsi TLS dan terautentikasi untuk menguji alur *push/pull* serta penegakan *security gate*.

---

## 2. Arsitektur & Struktur Direktori Proyek

Seluruh berkas praktikum ditempatkan pada direktori kerja terisolasi `~/docker-lab/bab-8` dengan pemisahan ketat antara kode sumber aplikasi, berkas *secret*, aset keamanan *registry*, skrip otomatisasi, dan keluaran bukti audit (*evidence*).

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

## 3. Dokumentasi Pelaksanaan Praktikum (Langkah 1–25)

### 3.1. Langkah 1–3: Inisialisasi Direktori, Konfigurasi Lingkungan, & Penyaringan Berkas

Tahap awal dimulai dengan membuat direktori kerja `~/docker-lab/bab-8` beserta seluruh subdirektorinya, mengatur hak akses ketat (`chmod 700`) pada folder sensitif (`secrets`, `registry`, `registry/certs`, `registry/auth`), serta menyusun berkas `.env.example` yang disalin menjadi `.env` berizin `600`.

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep

cat <<'EOF' > .env.example
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
EOF
cp .env.example .env
chmod 600 .env
```

Selanjutnya disusun berkas `.gitignore` agar kredensial aktif (`.env`, `secrets/*.txt`), materi kriptografi (`registry/auth/*`, `registry/certs/*`), dan keluaran laporan audit tidak ikut terunggah ke repositori Git, serta berkas `.dockerignore` agar folder sensitif tidak masuk ke *Docker build context*.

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

Layanan web dibangun menggunakan Python Flask (`Flask==3.1.3` dan `gunicorn==26.1.0` pada `app/requirements.txt`). Pada `app/app.py`, aplikasi membaca berkas rahasia langsung dari jalur standar Docker Compose *secrets* (`/run/secrets/app_secret`) melalui endpoint `/` (menampilkan UID, GID, dan status pemasangan *secret*) serta endpoint `/health` untuk pemeriksaan kesehatan kontainer.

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

Berkas `app/Dockerfile` menerapkan *multi-stage build* berbasis `python:3.11.16-slim`. Tahap `builder` memasang dependensi ke dalam *virtual environment* `/opt/venv`, sedangkan tahap `runtime` hanya menyalin hasil instalasi tersebut dan menjalankan Gunicorn menggunakan akun non-root `appuser` (`USER 10001:10001`) dengan direktori kerja sementara `--worker-tmp-dir=/tmp` agar kompatibel dengan sistem berkas utama yang bersifat *read-only*.

```dockerfile
# app/Dockerfile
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

Selanjutnya dibangkitkan nilai acak 256-bit menggunakan `openssl rand -hex 32` ke dalam `secrets/app_secret.txt` beserta templat contohnya di `secrets/app_secret.txt.example`:

```bash
echo "GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB" > secrets/app_secret.txt.example
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
```

---

### 3.3. Langkah 8–13: Konfigurasi `compose.yaml`, Skrip Otomatisasi, & Validasi Statis

Berkas `compose.yaml` mendefinisikan tiga layanan terpisah:
1. **`app`**: Kontainer aplikasi dengan `user: "10001:10001"`, `read_only: true`, `tmpfs /tmp`, `cap_drop: [ALL]`, `no-new-privileges:true`, `pids_limit: 100`, `cpus: 0.50`, `mem_limit: 256m`, serta injeksi `secrets: [app_secret]`.
2. **`registry`**: Menggunakan image `registry:3.1.1` dengan komunikasi HTTPS (`/certs/domain.crt` dan `/certs/domain.key`) serta autentikasi `htpasswd`.
3. **`trivy`**: Berada di bawah profil `tools` untuk memindai arsip image dan konfigurasi secara luring melalui *bind mount* `.:/workspace:ro` tanpa mengekspos `/var/run/docker.sock`.

Setelah menyusun keempat skrip Bash pada folder `scripts/` (`generate-registry-assets.sh`, `scan-image.sh`, `push-registry.sh`, dan `verify-hardening.sh`), dilakukan pemberian izin eksekusi dan validasi statis:

```bash
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done
python3 -m py_compile app/app.py
docker compose config --quiet
```

---

### 3.4. Langkah 14–18: Pembuatan Aset TLS, Trust Store Docker, & Build Runtime

Skrip `./scripts/generate-registry-assets.sh` dijalankan untuk membangkitkan pasangan kunci privat `registry/certs/domain.key`, sertifikat publik `registry/certs/domain.crt` yang berlaku 365 hari untuk SAN `DNS:localhost, IP:127.0.0.1`, serta berkas kredensial `registry/auth/htpasswd`. Sertifikat publik kemudian didaftarkan ke *trust store* Docker sebelum membangun image aplikasi:

```bash
./scripts/generate-registry-assets.sh
mkdir -p ~/.docker/certs.d/localhost:5000
cp registry/certs/domain.crt ~/.docker/certs.d/localhost:5000/ca.crt
docker compose build --pull app
```

Saat menjalankan layanan pertama kali dengan `docker compose up -d app registry`, layanan `registry-1` mengalami status `Restarting` karena kontainer non-root tidak dapat membaca berkas `htpasswd` dan `domain.key` berizin `600`, serta jaringan `internal: true` memblokir penerusan port ke antarmuka host `127.0.0.1:8088`. Setelah menyesuaikan izin baca berkas menjadi `644` (direktori `755`) dan mengubah jaringan menjadi `internal: false`, kedua layanan berjalan normal:

```bash
chmod 755 registry registry/certs registry/auth
chmod 644 registry/auth/htpasswd registry/certs/domain.key
sed -i 's/internal: true/internal: false/g' compose.yaml
docker compose down
docker compose up -d app registry
docker compose ps
```

Keluaran `docker compose ps`:

```text
NAME               IMAGE            COMMAND                  SERVICE    CREATED          STATUS                    PORTS
bab-8-app-1        pens-web:1.0     "gunicorn --bind=0.0…"   app        17 seconds ago   Up 16 seconds (healthy)   127.0.0.1:8088->8080/tcp
bab-8-registry-1   registry:3.1.1   "/entrypoint.sh /etc…"   registry   17 seconds ago   Up 16 seconds             127.0.0.1:5000->5000/tcp
```

---

### 3.5. Langkah 19–21: Pengujian Endpoint Aplikasi & Verifikasi Kontrol Hardening

Pengujian akses ke endpoint utama `http://127.0.0.1:8088/` mengonfirmasi bahwa layanan Flask berjalan dengan identitas non-root dan berhasil mendeteksi keberadaan berkas rahasia:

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

Selanjutnya dijalankan skrip `./scripts/verify-hardening.sh` untuk menguji 11 skenario keamanan *runtime* secara otomatis, serta mengekspor bukti konfigurasi kontainer dan metadata image ke `reports/app-hostconfig.json` dan `reports/app-image-config.json`:

| No | Kontrol Keamanan | Metode Pengujian & Bukti Verifikasi | Hasil |
| :---: | :--- | :--- | :---: |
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

Pada eksekusi `./scripts/scan-image.sh`, kontainer Trivy mengunduh basis data kerentanan CVE (`trivy-db:2` sebesar `147.82 MiB`) ke volume `trivy-cache`. Setelah menaikkan alokasi `tmpfs /tmp` layanan `trivy` dari `64m` menjadi `512m`, pemindaian berjalan tuntas dan mendeteksi adanya kerentanan tingkat `HIGH`/`CRITICAL` yang memiliki perbaikan pada paket sistem operasi bawaan Debian 13.7, sehingga skrip menulis status `BLOCKED` ke `reports/gate-status.txt`.

```bash
cat reports/gate-status.txt
# Output: BLOCKED

curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
# Output: HTTP 401

./scripts/push-registry.sh
# Output: [BLOCKED] Image belum lulus security gate.
```

Pemeriksaan riwayat lapisan image (`docker history --no-trunc`) dan pemindaian langsung pada direktori `/app`, `/opt`, `/etc`, dan `/usr/local` di dalam kontainer terisolasi membuktikan bahwa nilai `secrets/app_secret.txt` tidak tertanam di dalam image (keduanya mencetak `PASS`). Terakhir, seluruh sumber daya kontainer, jaringan, dan volume dibersihkan:

```bash
docker compose --profile tools down --volumes --remove-orphans
```

---

## 4. Analisis Masalah & Penyelesaian Teknis Selama Praktikum

| Gejala / Galat | Akar Masalah (Root Cause) | Tindakan Perbaikan |
| :--- | :--- | :--- |
| `dial unix /var/run/docker.sock: no such file or directory` | Layanan Docker daemon di dalam WSL2 belum aktif saat skrip pembuatan aset dijalankan pertama kali. | Menjalankan layanan Docker daemon serta menghapus berkas kunci setengah jadi sebelum mengulang skrip. |
| `registry-1` berstatus `Restarting` & koneksi `127.0.0.1:8088` ditolak | User non-root kontainer `registry:3.1.1` tidak dapat membaca `htpasswd`/`domain.key` berizin `600`, serta mode jaringan `internal: true` memblokir penerusan port ke host. | Mengatur izin berkas aset registry menjadi `644` (direktori `755`) dan mengubah jaringan Compose menjadi `internal: false`. |
| `write /tmp/trivy-.../db.tar.gz: no space left on device` | Ukuran database kerentanan Trivy mencapai `147.82 MiB`, melebihi alokasi awal `tmpfs /tmp` pada layanan `trivy` yang hanya sebesar `64m`. | Menaikkan kapasitas `tmpfs /tmp` khusus layanan `trivy` di `compose.yaml` menjadi `512m`. |

---

## 5. Evaluasi dan Latihan Mandiri

1. **Mengapa pengguna `root` di dalam container tetap berbahaya meskipun bukan selalu `root` host?**
   Kontainer berbagi kernel dengan sistem operasi host. Tanpa pemetaan *user namespace*, UID `0` di dalam kontainer dikenali kernel sebagai UID `0` yang sama. Jika terjadi kerentanan *container escape* atau kesalahan konfigurasi seperti pemasangan volume direktori host sensitif, mode `--privileged`, atau kapabilitas kernel berlebih, penyerang dapat memodifikasi berkas sistem dan mengambil alih kendali host.

2. **Apa kelemahan menyimpan *secret* pada *environment variable*?**
   Variabel lingkungan mudah terekspos melalui perintah `docker inspect`, pembacaan `/proc/<pid>/environ`, laporan *crash dump*, maupun pencatatan *log* aplikasi. Selain itu, variabel lingkungan otomatis diwariskan ke seluruh proses anak (*child processes*) sehingga memperluas permukaan kebocoran dibandingkan mekanisme *file secret mount* pada `/run/secrets/`.

3. **Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?**
   Keputusan diambil melalui *triage* berbasis konteks risiko: kerentanan wajib **segera diperbaiki** apabila komponen rentan aktif digunakan, jalur kodenya dapat diakses dari luar (*reachable*), tersedia eksploit aktif, dan *patch* resmi sudah dirilis. Sebaliknya, kerentanan **dapat ditoleransi sementara** jika belum tersedia perbaikan (*unfixed*), fungsi rentan tidak dieksekusi, atau terlindungi oleh kontrol kompensasi (isolasi jaringan, *read-only rootfs*, `cap_drop: ALL`) dengan persetujuan pengecualian berbatas waktu.

4. **Apa perbedaan *private registry* biasa dan *registry* dengan *policy scanning gate*?**
   *Private registry* biasa hanya menyediakan penyimpanan dan kontrol akses autentikasi/otorisasi (TLS dan `htpasswd`), sehingga setiap image yang diunggah pengguna sah langsung diterima tanpa pemeriksaan isi. Sementara itu, *registry* yang dilengkapi *policy scanning gate* menerapkan pemindaian otomatis (seperti Trivy) untuk mengevaluasi CVE, miskonfigurasi, dan kebocoran *secret*; hanya image berstatus `PASS` yang diizinkan masuk dan dipromosikan, sedangkan yang melanggar kebijakan otomatis diblokir (`BLOCKED`).

5. **Mengapa Docker socket setara dengan akses administratif ke Docker host?**
   Berkas `/var/run/docker.sock` merupakan antarmuka komunikasi utama ke Docker daemon yang berjalan dengan hak akses `root` di host. Kontainer yang memiliki akses ke soket ini dapat memerintahkan daemon membuat kontainer baru dalam mode `--privileged` atau memasang direktori root host (`/:/host`) sebagai volume, sehingga memberikan kendali penuh setara `root` atas seluruh mesin host.

---

## 6. Kesimpulan

Penerapan *defense-in-depth* pada siklus hidup kontainer terbukti efektif memperkecil *attack surface* aplikasi secara terukur. Kombinasi *multi-stage build*, pengguna non-root (UID `10001`), *read-only root filesystem*, penghapusan seluruh kapabilitas kernel (`cap_drop: ALL`), `no-new-privileges`, pembatasan sumber daya, serta penyuntikan kredensial melalui `/run/secrets/app_secret` berhasil lolos seluruh 11 pengujian *negative test* tanpa kebocoran data rahasia ke lapisan image maupun variabel lingkungan. Integrasi pemindaian Trivy secara luring tanpa mengekspos Docker socket juga berhasil menegakkan *security gate* yang memblokir distribusi image berkerentanan `HIGH`/`CRITICAL` ke *private registry* terproteksi TLS dan `htpasswd`.