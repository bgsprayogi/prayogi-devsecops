# LAPORAN WORKSHOP DEVOPS

## BAB-7: MONITORING RESOURCE DENGAN PROMETHEUS, CADVISOR, NODE EXPORTER, DAN GRAFANA

* **Oleh:** Muhammad Bagas Prayogi (3126640057)

* **Dosen Pengajar:** Dr. Ferry Astika Saputra, S.T., M.Sc.

* **Program Studi:** Sarjana Terapan Lanjut Jenjang Teknik Informatika

* **Departemen:** Teknik Informatika dan Komputer — Politeknik Elektronika Negeri Surabaya (2026)

## BAB 1: TUJUAN PRAKTIKUM

Pemantauan sumber daya (*resource monitoring*) sangat dibutuhkan untuk menjawab "apa yang sedang terjadi pada sistem" secara kuantitatif melalui data *time-series*. Praktikum Bab 7 ini bertujuan untuk:

1. Membangun *stack* pemantauan terpadu menggunakan Prometheus, Node Exporter, cAdvisor, dan Grafana di atas Docker Compose.

2. Memahami arsitektur penarikan metrik (*pull/scrape model*) Prometheus melalui jaringan internal DNS Docker tanpa mengekspos seluruh *exporter* ke jaringan publik/*host*.

3. Mengumpulkan metrik performa perangkat keras *host* (CPU, RAM, *disk*) menggunakan Node Exporter serta metrik spesifik setiap *container* menggunakan cAdvisor.

4. Menggunakan fungsi agregasi PromQL seperti `rate()` untuk menganalisis metrik bertipe *counter* secara akurat, serta memvisualisasikannya ke dalam *dashboard* Grafana.

## BAB 2: LANGKAH KERJA DAN PEMBUKTIAN PRAKTIKUM

### 1. Inisialisasi Direktori dan Konfigurasi Target Prometheus (`prometheus.yml`)

Praktikum diawali dengan membuat direktori kerja khusus `~/docker-lab/bab-7` pada lingkungan WSL 2 Ubuntu. Berkas `prometheus.yml` disusun dengan interval pengambilan data (`scrape_interval`) setiap 15 detik untuk menarik metrik dari tiga target utama: `prometheus:9090`, `node-exporter:9100`, dan `cadvisor:8080`:

```
prayogi@MSI:~$ cd docker-lab
prayogi@MSI:~/docker-lab$ ls
bab-2  bab-3  bab-5  bab-6  compose-test  custom-web  pmb-devsecops-lab
prayogi@MSI:~/docker-lab$ mkdir -p ~/docker-lab/bab-7
prayogi@MSI:~/docker-lab$ ls
bab-2  bab-3  bab-5  bab-6  bab-7  compose-test  custom-web  pmb-devsecops-lab
prayogi@MSI:~/docker-lab$ cd bab-7
prayogi@MSI:~/docker-lab/bab-7$ cat << 'EOF' > prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["prometheus:9090"]

  - job_name: node
    static_configs:
      - targets: ["node-exporter:9100"]

  - job_name: cadvisor
    static_configs:
      - targets: ["cadvisor:8080"]
EOF

```

### 2. Penulisan Manifes Orkestrasi (`compose.yaml`) dan Aktivasi Layanan

Berkas `compose.yaml` dibuat untuk menjalankan empat layanan *monitoring* beserta *persistent volume* (`prom-data` dan `grafana-data`). Layanan `node-exporter` dijalankan dengan mode `pid: host` tanpa pemetaan port ke *host* demi keamanan, sedangkan `cadvisor` diberi hak akses `privileged: true` agar dapat membaca statistik *cgroup* seluruh *container* pada mesin *host*. Layanan dijalankan menggunakan perintah `docker compose up -d`:

```
prayogi@MSI:~/docker-lab/bab-7$ cat << 'EOF' > compose.yaml
services:
  prometheus:
    image: prom/prometheus:latest
    ports: ["9090:9090"]
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prom-data:/prometheus

  grafana:
    image: grafana/grafana:latest
    ports: ["3000:3000"]
    volumes:
      - grafana-data:/var/lib/grafana
    depends_on: [prometheus]

  node-exporter:
    image: prom/node-exporter:latest
    pid: host

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    privileged: true
    ports: ["8082:8080"]
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

volumes:
  prom-data:
  grafana-data:
EOF

prayogi@MSI:~/docker-lab/bab-7$ sudo service docker start
[sudo: authenticate] Password:
 * Starting Docker: docker                                               [ OK ]
prayogi@MSI:~/docker-lab/bab-7$ docker compose up -d
[+] up 39/39
 ✔ Image prom/prometheus:latest         Pulled                          111.0s
 ✔ Image prom/node-exporter:latest      Pulled                          113.0s
 ✔ Image grafana/grafana:latest         Pulled                          346.5s
 ✔ Image gcr.io/cadvisor/cadvisor:latest Pulled                          28.8s
 ✔ Network bab-7_default                Created                           0.1s
 ✔ Volume bab-7_prom-data               Created                           0.0s
 ✔ Volume bab-7_grafana-data            Created                           0.0s
 ✔ Container bab-7-cadvisor-1           Started                           0.7s
 ✔ Container bab-7-node-exporter-1      Started                           0.6s
 ✔ Container bab-7-prometheus-1         Started                           0.8s
 ✔ Container bab-7-grafana-1            Started                           0.9s

```

### 3. Verifikasi Status Container dan Eksposur Port (`docker compose ps` & `ss -lntp`)

Pemeriksaan status layanan dilakukan dengan `docker compose ps`, yang mengonfirmasi bahwa keempat *container* aktif berjalan (`Up` dan `Healthy`). Pemeriksaan soket jaringan *host* menggunakan `ss -lntp` membuktikan bahwa port yang terbuka ke *host* hanya port `3000` (Grafana), `8082` (cAdvisor), dan `9090` (Prometheus), sementara port `9100` milik `node-exporter` hanya terbuka di jaringan internal `bab-7_default`:

```
prayogi@MSI:~/docker-lab/bab-7$ docker compose ps
NAME                    IMAGE                             COMMAND                  SERVICE         CREATED         STATUS                   PORTS
bab-7-cadvisor-1        gcr.io/cadvisor/cadvisor:latest   "/usr/bin/cadvisor -…"   cadvisor        4 minutes ago   Up 4 minutes (healthy)   0.0.0.0:8082->8080/tcp, [::]:8082->8080/tcp
bab-7-grafana-1         grafana/grafana:latest            "/run.sh"                grafana         4 minutes ago   Up 4 minutes             0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp
bab-7-node-exporter-1   prom/node-exporter:latest         "/bin/node_exporter"     node-exporter   4 minutes ago   Up 4 minutes             9100/tcp
bab-7-prometheus-1      prom/prometheus:latest            "/bin/prometheus --c…"   prometheus      4 minutes ago   Up 4 minutes             0.0.0.0:9090->9090/tcp, [::]:9090->9090/tcp

```

### 4. Pengujian Query PromQL pada Prometheus dan Visualisasi Grafana

Akses dilakukan melalui peramban web menuju antarmuka Prometheus (`http://localhost:9090`) untuk mengeksekusi kueri status `up` (yang menghasilkan nilai `1` untuk semua target: `up{instance="node-exporter:9100", job="node"}`, `up{instance="cadvisor:8080", job="cadvisor"}`, dan `up{instance="prometheus:9090", job="prometheus"}`). Selanjutnya, Prometheus dihubungkan sebagai *Data Source* di Grafana (`http://localhost:3000`) melalui menu **Explore** untuk memvisualisasikan metrik penggunaan CPU *container* menggunakan fungsi `rate(container_cpu_usage_seconds_total[5m])` dalam bentuk grafik *time-series*.

## BAB 3: ANALISIS TROUBLE, RISIKO KEAMANAN, DAN REKOMENDASI

### 1. Analisis Masalah dan Diagnosis: Pencegahan Bentrok Port cAdvisor (`8080`)

* **Gejala / Potensi Kendala:**
  Secara bawaan pada modul, layanan cAdvisor memetakan port *host* `8080:8080` atau `8081:8080`. Pada lingkungan laboratorium WSL ini, port `8080` telah diikat (*bound*) oleh layanan `registration-api` dari skenario praktikum Portal PMB, dan port `8081` digunakan oleh `auth-service`. Jika dipaksakan menggunakan port tersebut, Docker Daemon akan menolak menyalakan cAdvisor dengan galat `Bind for 0.0.0.0:8080 failed: port is already allocated`.

* **Diagnosis & Solusi:**
  Pengecekan daftar soket aktif melalui perintah `ss -lntp` menunjukkan bahwa `127.0.0.1:8080` sudah berstatus `LISTEN`. Solusinya adalah menggeser *host port binding* pada layanan `cadvisor` di berkas `compose.yaml` menjadi `"8082:8080"` tanpa mengubah port internal *container*. Dengan demikian, Prometheus tetap melakukan *scrape* ke `cadvisor:8080` secara internal, sementara akses web ke cAdvisor dari *host* dialihkan ke port `8082`.

### 2. Analisis Risiko Keamanan dan Operasional

1. **Penggunaan Mode `privileged: true` pada cAdvisor:**
   cAdvisor memerlukan mode `privileged` dan *bind mount* direktori sistem sensitif (`/`, `/var/run`, `/sys`, `/var/lib/docker`) secara *read-only* untuk membaca metrik *container* lain. Pada lingkungan *multi-tenant* atau server produksi bersama, mode ini berisiko tinggi menimbulkan celah *container escape* yang memungkinkan penyerang mengambil alih kendali penuh atas *host* utama jika terjadi kerentanan pada *image* cAdvisor.

2. **Ketiadaan Autentikasi pada Endpoint Metrik & Prometheus:**
   Antarmuka Prometheus (`9090`) dan cAdvisor (`8082`) diekspos langsung ke alamat `0.0.0.0` tanpa lapisan autentikasi. *Endpoint* `/metrics` dapat membocorkan informasi sensitif infrastruktur seperti versi kernel, daftar *container* yang berjalan, jalur *filesystem*, hingga pola beban trafik aplikasi.

### 3. Rekomendasi Perbaikan untuk Lingkungan Produksi (*Production-Like*)

* **Pembatasan Eksposur Jaringan:** Hapus pemetaan port publik pada `cadvisor` dan `prometheus` di `compose.yaml`, lalu letakkan Grafana di belakang *reverse proxy* (seperti Nginx atau Traefik) yang dilengkapi sertifikat TLS (HTTPS).

* **Pengamanan Kredensial & Akses:** Nonaktifkan akses anonim di Grafana, ganti kredensial bawaan (`admin/admin`) menggunakan manajemen *secrets*, serta terapkan *basic authentication* atau pembatasan IP (*firewall*) pada antarmuka administrasi Prometheus.

## EVALUASI DAN LATIHAN MANDIRI

1. **Mengapa Prometheus menggunakan *scrape model* dan bukan hanya *push model*?**
   Dengan *scrape* (*pull*) *model*, server Prometheus memiliki kendali penuh atas laju pengambilan data (*rate control*) sehingga tidak mudah kewalahan (*overloaded*) saat terjadi lonjakan trafik. Selain itu, Prometheus dapat langsung mendeteksi status kesehatan target secara otomatis (melalui metrik $up = 0$ jika target gagal dihubungi) tanpa perlu menunggu laporan mati dari *client*, serta menyederhanakan konfigurasi aplikasi karena target tidak perlu mengetahui alamat IP server *monitoring*.

2. **Apa dampak `scrape_interval` terlalu kecil terhadap *storage* dan *network*?**
   Interval penarikan yang terlalu singkat (misalnya 1 detik) akan meningkatkan frekuensi permintaan HTTP secara drastis, yang membebani *bandwidth* jaringan internal dan siklus CPU baik pada server Prometheus maupun pada layanan target. Di sisi penyimpanan, jumlah sampel *time-series* yang masuk per menit akan membengkak berkali-kali lipat, mempercepat konsumsi kapasitas *disk* TSDB (*Time-Series Database*) serta memperlambat proses kueri agregasi historis.

3. **Mengapa `rate()` diperlukan untuk *counter* seperti `node_cpu_seconds_total`?**
   Metrik bertipe *counter* sifatnya kumulatif dan hanya terus bertambah nilainya sejak sistem menyala (dan akan kembali ke nol jika sistem/*container* mengalami *restart*). Membaca nilai mentah *counter* hanya menghasilkan garis grafik yang terus menanjak tanpa makna operasional. Fungsi `rate()` menghitung laju kenaikan rata-rata per detik dalam rentang waktu tertentu (misalnya `[5m]`) sekaligus secara otomatis menangani *reset* nilai akibat *restart*, sehingga menghasilkan angka utilisasi atau *throughput* aktual yang akurat.

4. **Apa indikator awal *container* mengalami *memory pressure*?**
   Indikator awalnya terlihat ketika metrik `container_memory_working_set_bytes` terus meningkat mendekati batas alokasi maksimumnya (`container_spec_memory_limit_bytes`) tanpa pernah turun saat beban berkurang. Gejala ini biasanya diikuti oleh lonjakan aktivitas *page fault* (`container_memory_failures_total` dengan tipe `pgmajfault`), sebelum akhirnya memicu proses *Out-Of-Memory* (OOM) *Killer* dari kernel Linux yang menghentikan (*restart*) *container* secara paksa.

5. **Bagaimana menghubungkan *alert metrics* dengan pencarian *log*?**
   Korelasi dilakukan dengan menyamakan dimensi waktu (*timestamp*) dan label identitas layanan (*service/container name*). Saat *alert* metrik memicu notifikasi pada rentang waktu tertentu (misalnya lonjakan CPU atau *error rate* pada pukul `14:05`), operator menggunakan rentang waktu yang sama ditambah toleransi beberapa menit sebelumnya sebagai filter waktu (`$_timeFilter(time)`) serta nama *container* terkait untuk menelusuri pesan galat spesifik (`WARN`/`ERROR`) pada sistem *centralized logging* di Grafana Explore.

> **NB (Pernyataan Penggunaan AI):** Dalam penyusunan laporan praktikum ini, saya memanfaatkan teknologi *Artificial Intelligence* (AI) generatif (sebesar ~15%–20%) untuk membantu merapikan struktur penulisan akademis dan memvalidasi sintaks konfigurasi YAML serta kueri PromQL. Seluruh eksekusi perintah di terminal WSL, konfigurasi *stack* Docker Compose, serta pengambilan bukti tangkapan layar dilakukan secara mandiri pada lingkungan laboratorium pribadi.