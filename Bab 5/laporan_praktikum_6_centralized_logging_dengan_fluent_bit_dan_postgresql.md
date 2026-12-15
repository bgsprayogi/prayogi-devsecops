# LAPORAN WORKSHOP DEVOPS

## BAB 6: CENTRALIZED LOGGING DENGAN FLUENT BIT DAN POSTGRESQL

* **Nama:** Muhammad Bagas Prayogi (3126640057)
* **Dosen Pengajar:** Dr. Ferry Astika Saputra, S.T., M.Sc.
* **Program Studi:** Sarjana Terapan Lanjut Jenjang Teknik Informatika
* **Departemen:** Teknik Informatika dan Komputer — Politeknik Elektronika Negeri Surabaya (2026)

---

## 1. LANDASAN TEORI

Lingkungan kontainer bersifat sementara (*ephemeral*), apabila kontainer mati, maka log yang ada di dalamnya akan ikut menghilang. Log yang hanya tersimpan pada kontainer lokal akan membuat proses *debugging* dan audit menjadi sulit. *Centralized logging* memecahkan masalah ini dengan memindahkan log ke satu *storage* terpusat sehingga dapat dicari, dianalisis, dan diaudit dengan lebih konsisten. **Fluent Bit** adalah sebuah agen *logging* terpusat yang akan menempel langsung pada titik sumber log (seperti di sebelah mesin Docker) untuk mengumpulkan data mentah secara cepat, memberikan sedikit *tag*, dan segera melempar data tersebut ke luar (ke *aggregator* atau *storage* terpusat). Docker *logging driver* `fluentd` akan mengirimkan log dari `stdout`/`stderr` kontainer ke Fluent Bit/Fluentd, lalu *output plugin* dapat menyimpan data ke *storage* seperti PostgreSQL.

Log yang disimpan pada PostgreSQL dapat disimpan dengan menggunakan tipe data `JSONB`. `JSONB` adalah tipe data khusus dari PostgreSQL untuk menyimpan JSON. Pada umumnya, JSON menyimpan dengan menggunakan JSON standar yaitu berupa teks biasa. `JSONB` mengurai data JSON tersebut ke dalam format biner saat disimpan. Perubahan ini akan menghilangkan spasi/indentasi, tetapi akan membuatnya jauh lebih cepat diproses dan mendukung pembuatan **Indeks GIN (*Generalized Inverted Index*)** sehingga memungkinkan pencarian kata spesifik di dalam dokumen JSON secara instan.

Perlu diperhatikan juga bahwa *database* relasional (RDBMS) bukan selalu menjadi pilihan terbaik untuk volume log yang sangat besar. Penggunaan PostgreSQL dengan tipe data `JSONB` pada arsitektur laboratorium ini terbukti efektif untuk menyimpan dan mengkueri log terstruktur secara dinamis. Namun, sebagai evaluasi untuk implementasi di lingkungan produksi dengan volume data (*ingestion rate*) yang masif, arsitektur ini berisiko mengalami hambatan performa (*bottleneck*) akibat beban komputasi RDBMS. Untuk skala *enterprise*, pangkalan data relasional ini perlu diganti dengan solusi penyimpanan spesifik observabilitas (*log-aggregation system*) seperti Grafana Loki atau OpenSearch yang secara arsitektural lebih tangguh dalam menangani data *append-only* berskala besar.

### Centralized Logging dan Observability

Sistem *logging* yang baik tidak hanya memindahkan teks dari terminal kontainer (`stdout`/`stderr`) ke *storage* terpusat, akan tetapi harus mempertahankan konteks, urutan waktu, dan integritas data. Log adalah salah satu pilar utama dari *Observability*. *Observability* merupakan kemampuan dalam memahami kondisi internal suatu sistem dari luar. **Logging** (rekaman kejadian), **Metrics** (angka performa seperti CPU/RAM), dan **Traces** (pelacakan alur fungsi) merupakan tiga pilar utama *Observability*. Dalam hal ini, Fluent Bit berperan sebagai agen yang akan membaca *input*, melakukan *parsing* dan *filtering* log, lalu mengirimkan *record output* yang ditetapkan untuk disimpan.

### Struktur Event dan Kualitas Data

*Structured logging* menggunakan *field* yang konsisten, misalnya `timestamp`, `severity`, `service`, `environment`, `event_type`, `request_id`, `trace_id`, `principal`, `status`, `duration`, dan `outcome`. JSON digunakan sebagai format utama karena sifatnya yang rapi dan terstruktur, akan tetapi hal yang perlu diperhatikan selanjutnya adalah kualitas dari data tersebut seperti atribut data yang konsisten. JSON hanya membuat data tersusun dengan rapi dan terstruktur, tidak memastikan isi dari data bersifat konsisten. Oleh karena itu, nama *field*, satuan durasi, zona waktu, dan kategori *error* harus distandardisasi (seperti waktu UTC, tingkat keparahan, lingkungan).

*Correlation ID* merupakan identitas unik (seperti UUID) yang disuntikkan (*inject*) saat permintaan pertama kali masuk ke *gateway*, lalu disebarkan ke setiap layanan *backend* yang merespons permintaan tersebut. *Correlation ID* memungkinkan penelusuran satu transaksi melalui *reverse proxy*, API, *database*, dan *pipeline asynchronous*. *Correlation ID* harus diteruskan atau dibuat pada *trust boundary* yang jelas. Nilai dari *client* tidak boleh langsung dipercaya tanpa adanya validasi. Selain itu, untuk mendukung kualitas data *logging*, log juga perlu membedakan kejadian bisnis, kejadian operasional, dan kejadian keamanan. Semakin jelas dan terklasifikasi dengan baik log yang disimpan, semakin mudah analis melihat kejadian yang sebenarnya terjadi dalam sebuah *security event*.

### Pipeline Input, Parser, Filter, dan Output

*Pipeline* pada Fluent Bit terdiri atas pemrosesan penangkapan (**Input**), distrukturkan (**Parser**), dimodifikasi/dibersihkan (**Filter**), dan dikirim ke penyimpanan (**Output**):
* **Input:** Menentukan sumber *record*.
* **Parser:** Mengubah representasi teks menjadi *field*.
* **Filter:** Menambah, menghapus, dan/atau mentransformasi *field*.
* **Output:** Mengirim data ke PostgreSQL atau sistem observabilitas lain.

**Minimisasi data** merupakan prinsip di mana kita tidak boleh menyimpan data sensitif secara sembarangan. Hal ini memungkinkan hanya *field* yang diperlukan untuk operasi, keamanan, kepatuhan, atau analisis yang disimpan. *Secret*, *access token*, *password*, *session identifier*, dan data pribadi tidak boleh dicatat secara *default*. Kemudian **Redaction** adalah proses sensor otomatis di tahap *Filter*, misalnya mengubah kata sandi, token JWT, atau nomor kartu kredit menjadi karakter `***` atau `[REDACTED]` sebelum log tersebut benar-benar menyentuh pangkalan data PostgreSQL.

### PostgreSQL sebagai Backend Laboratorium

PostgreSQL sangat ideal bagi lingkup laboratorium mahasiswa sebagai pembelajaran skema dan kueri karena kita bisa memanipulasi akses pengguna dan retensi dengan SQL standar. Meskipun demikian, RDBMS bukan merupakan solusi terbaik untuk penanganan log dari sistem produksi berskala besar. RDBMS (seperti PostgreSQL) memiliki keterbatasan berupa penggunaan mekanisme penguncian (*locking*) dan indeks struktural yang memakan biaya komputasi besar saat menyimpan. Pada saat log dari sistem produksi menghasilkan ribuan log per detik, PostgreSQL akan melambat. Solusi yang biasa digunakan untuk kasus seperti ini adalah menggunakan tumpukan NoSQL yang dioptimalkan untuk log pencarian teks penuh seperti Elasticsearch, OpenSearch, atau Grafana Loki.

### Reliability, Backpressure, dan Pengujian

*Backpressure* merupakan kondisi di mana terjadinya penumpukan *input* yang tidak dapat dilayani oleh *database* target akibat kecepatan *output* lebih rendah daripada *input*. Aplikasi dapat memberikan *input* (log) sebanyak ribuan per detik, sementara *database* tujuan terkadang memiliki keterbatasan penerimaan *input*. Pada kondisi ini, Fluent Bit bertugas sebagai *buffer* (tempat penyimpanan sementara) untuk menampung tumpukan log yang terlalu cepat. Penggunaan **Buffer Memori (RAM)** menunjang kecepatan prosesnya, akan tetapi apabila proses berhenti (sistem mati mendadak), seluruh log di RAM akan terhapus. Sedangkan **Buffer Sistem Berkas (Disk)** jauh lebih aman karena tersimpan pada penyimpanan lokal, akan tetapi apabila *Backpressure* yang terjadi terlalu lama, ruang di *Disk* bisa habis dan membuat kinerja server terganggu (lumpuh).

Kebijakan untuk melakukan *Retry*, *Timeout*, dan *Drop* pada permasalahan ini merupakan hal yang krusial untuk dipertimbangkan dan disepakati oleh analis log dan pengelola server. Mekanisme *Retry* merupakan proses di mana Fluent Bit akan terus mencoba mengirimkan ulang log yang disimpan sementara ke *database* target. Namun, pada saat *database* mati, proses ini dapat terjebak ke dalam *infinite loop* akibat ketiadaan aturan batas yang jelas, yaitu pengaturan *maximum retries* dan *timeout*, sehingga dapat membuat performa CPU menjadi turun drastis. Oleh karena itu, harus ada kesepakatan skenario yang jelas, seperti kapan log akan dicoba dikirimkan ulang, dan kapan log terpaksa dibuang (*drop*) karena sudah melewati batas yang ditentukan demi menjaga performa sistem utama.

Kesehatan *pipeline* tidak boleh ditebak-tebak. Pengelola wajib memantau metrik utama melalui dasbor telemetri. Metrik yang dipantau sebagai bukti kesehatan *pipeline* antara lain jumlah log yang masuk dibandingkan dengan jumlah log yang berhasil terkirim, frekuensi gagal *parsing* (log yang cacat formatnya), tingkat keterisian kapasitas *buffer* di *disk*, serta waktu tunda pengiriman (*latency*). Sistem *logging* yang dapat dikatakan sehat harus melalui pengujian yang mencakup kondisi ekstrem, seperti teks multi-baris (*stack trace error*), karakter aneh, simulasi *database* mati mendadak, serta penyensoran (*redaction*) data sensitif. Sistem akan dikatakan lulus (**PASS**) apabila memenuhi 4 dimensi kualitas berikut ini:

1. **Completeness (Kelengkapan):** Tidak ada log yang hilang tanpa alasan jelas saat terjadi kemacetan.
2. **Timeliness (Ketepatan Waktu):** Waktu pencatatan presisi (menggunakan zona waktu UTC yang seragam).
3. **Correctness (Keakuratan):** Struktur JSON dan *field* log dapat dikueri dengan valid.
4. **Confidentiality (Kerahasiaan):** Token, kata sandi, atau data pribadi otomatis tersensor (*masked*) sebelum menyentuh *database*.

### Log sebagai Evidence dan Produk Data

Log merupakan aset data strategis dan barang bukti forensik yang valid. Tim aplikasi bertanggung jawab untuk mendefinisikan arti dan struktur isi dari log. Tim DevOps bertanggung jawab untuk menjaga jalan dan keandalan pengiriman log. Tim keamanan bertanggung jawab untuk menentukan kejadian apa saja yang wajib dicatat untuk kebutuhan investigasi.

Log harus dapat digunakan sebagai bukti sah saat terjadi insiden atau audit kepatuhan. Rekaman log harus mampu menjawab 5 pertanyaan tanpa mengumpulkan data pribadi berlebihan (*Data Minimization*):
* **Who:** Siapa pengguna atau sistem yang melakukan aksi.
* **What:** Apa tindakan atau transaksi yang dieksekusi.
* **Where/Which:** Pada *resource* mana target atau komponen yang diakses.
* **When:** Kapan waktu pasti kejadian secara presisi.
* **Outcome:** Hasil apakah aksi tersebut berhasil atau ditolak oleh sistem.

Analis keamanan hanya boleh diberi hak akses membaca data log. Mereka tidak boleh memiliki akses untuk mengubah atau menghapus isi tabel log. Setiap kueri yang dijalankan oleh administrator *database* pada tabel log juga wajib dicatat. Saat ekspor log dilakukan untuk kebutuhan analisis insiden, berkas ekspor wajib dilampirkan bersama rentang waktu, detail kueri, zona waktu, dan nilai *checksum*. Nilai *hash* ini menjamin bahwa log tersebut bersifat utuh dan tidak pernah direkayasa sejak diekstrak.

---

## 2. PRAKTIKUM BAB 6

### 1. Membuat File `.env.example` dan Menyalinnya ke Dalam File `.env`

Isi berkas `.env.example`:

```env
POSTGRES_DB=labdb
POSTGRES_USER=labadmin
POSTGRES_PASSWORD=labadminpass123
FLUENTBIT_DB_USER=fluentbit_user
FLUENTBIT_DB_PASSWORD=fluentbitpass123
```

Menyalin `.env.example` menjadi `.env` dan membatasi hak aksesnya menggunakan `chmod 600` agar hanya dapat dibaca dan ditulis oleh *owner*:

```bash
prayogi@MSI:~/docker-lab/bab-6$ ls -la
total 76
drwxrwxr-x  7 prayogi prayogi  4096 Nov  3 00:09 .
drwxrwxr-x 10 prayogi prayogi  4096 Oct 27 18:48 ..
-rw-rw-r--  1 prayogi prayogi   147 Oct 27 18:54 .env.example
-rw-rw-r--  1 prayogi prayogi    20 Oct 27 18:55 .gitignore
-rwxrwxr-x  1 prayogi prayogi 35026 Oct 28 22:06 PMB_DevSecOps_Lab_Bab06_v1.0.0_1793085202838.zip
-rw-rw-r--  1 prayogi prayogi  2770 Oct 27 19:11 compose.yaml
drwxrwxr-x  2 prayogi prayogi  4096 Oct 27 18:58 fluent-bit
drwxrwxr-x  2 prayogi prayogi  4096 Oct 27 18:59 init
drwxr-xr-x  9 prayogi prayogi  4096 Oct 29 12:41 pmb-devsecops-lab
drwxrwxr-x  2 prayogi prayogi  4096 Oct 27 18:59 queries
drwxrwxr-x  2 prayogi prayogi  4096 Oct 27 19:01 scripts
prayogi@MSI:~/docker-lab/bab-6$ cp .env.example .env
prayogi@MSI:~/docker-lab/bab-6$ ls -la | grep .env
-rw-rw-r--  1 prayogi prayogi   147 Nov  3 00:10 .env
-rw-rw-r--  1 prayogi prayogi   147 Oct 27 18:54 .env.example
prayogi@MSI:~/docker-lab/bab-6$ chmod 600 .env
prayogi@MSI:~/docker-lab/bab-6$ ls -la | grep .env
-rw-------  1 prayogi prayogi   147 Nov  3 00:10 .env
-rw-rw-r--  1 prayogi prayogi   147 Oct 27 18:54 .env.example
```

Isi berkas `.env`:

```env
POSTGRES_DB=labdb
POSTGRES_USER=labadmin
POSTGRES_PASSWORD=labadminpass123
FLUENTBIT_DB_USER=fluentbit_user
FLUENTBIT_DB_PASSWORD=fluentbitpass123
```

### 2. Membuat File `.gitignore`

Memerintahkan Git untuk mengabaikan berkas sensitif (`.env`), berkas log lokal (`*.log`), dan folder laporan (`reports/`) agar kredensial serta artefak temporer tidak sengaja terunggah ke repositori Git:

```gitignore
.env
*.log
reports/
```

### 3. File Orkestrasi Kontainer `compose.yaml`

Terdapat 5 kontainer yang didefinisikan dan berada dalam jaringan yang sama (`logging-net`) berbasis driver `bridge`:

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - logging-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 12
      start_period: 10s
    restart: unless-stopped
```

* **Service `postgres-db`:** Bertindak sebagai pangkalan data terpusat untuk menerima, memproses, dan menyimpan seluruh rekaman log terstruktur yang dikirimkan oleh Fluent Bit. Dibangun dari *image* resmi PostgreSQL versi 16 berbasis Alpine Linux, terhubung ke *Docker Named Volume* `pg-data` untuk penyimpanan permanen, serta mengeksekusi skrip otomatis pada fase inisiasi melalui `/docker-entrypoint-initdb.d`. Blok `healthcheck` memastikan layanan benar-benar siap menerima koneksi, sedangkan `restart: unless-stopped` menjamin kontainer menyala kembali secara otomatis jika terjadi *crash*.

```yaml
  fluent-bit:
    image: fluent/fluent-bit:4.2.8
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      FLUENTBIT_DB_USER: ${FLUENTBIT_DB_USER}
      FLUENTBIT_DB_PASSWORD: ${FLUENTBIT_DB_PASSWORD}
    volumes:
      - ./fluent-bit/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro
      - flb-storage:/var/log/flb-storage
    ports:
      - "127.0.0.1:24224:24224"
      - "127.0.0.1:2020:2020"
    networks:
      - logging-net
    depends_on:
      postgres-db:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
```

* **Service `fluent-bit`:** Bertindak sebagai *telemetry pipeline* yang menangkap log mentah dari Docker Engine, menampungnya dalam *buffer disk* (`flb-storage`), dan mengirimkannya ke PostgreSQL. Port `24224` digunakan untuk *forward protocol* dan port `2020` untuk HTTP Monitoring API (`/api/v1/health` dan `/api/v1/metrics`), yang keduanya diikat pada antarmuka lokal `127.0.0.1` demi keamanan. Atribut `security_opt: no-new-privileges:true` mencegah eskalasi hak akses proses di dalam kontainer.

```yaml
  generator-auth:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"auth","severity":"INFO","event":"login_test","sequence":%s}\n' "$$i"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

  generator-api:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"api","severity":"WARN","event":"latency_test","duration_ms":%s}\n' "$$((i * 10))"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit

  generator-worker:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"worker","severity":"ERROR","event":"retry_test","attempt":%s}\n' "$$i"
          i=$$((i + 1))
          sleep 1
        done
    logging:
      driver: fluentd
      options:
        fluentd-address: "127.0.0.1:24224"
        fluentd-async: "true"
        tag: "docker.{{.Name}}"
    depends_on:
      - fluent-bit
```

* **Service Generator (`generator-auth`, `generator-api`, `generator-worker`):** Ketiga layanan ini mengalihkan *logging driver* Docker dari `json-file` ke `fluentd` menuju alamat `127.0.0.1:24224` secara asinkron (`fluentd-async: "true"`). `generator-auth` menyimulasikan aktivitas autentikasi rutin (`INFO`), `generator-api` menyimulasikan peningkatan *latency* (`WARN`), dan `generator-worker` menyimulasikan percobaan ulang *background job* yang gagal (`ERROR`).

### 4. File `01-init-logging.sh` pada Direktori `init/`

Skrip inisiasi Bash ini menyiapkan *role*, *schema*, tabel `logs.fluentbit`, indeks, *view* `logs.recent_logs`, serta hak akses pengguna:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

: "${POSTGRES_USER:?POSTGRES_USER belum diatur}"
: "${POSTGRES_DB:?POSTGRES_DB belum diatur}"
: "${FLUENTBIT_DB_USER:?FLUENTBIT_DB_USER belum diatur}"
: "${FLUENTBIT_DB_PASSWORD:?FLUENTBIT_DB_PASSWORD belum diatur}"

psql \
  --set=ON_ERROR_STOP=1 \
  --username "$POSTGRES_USER" \
  --dbname "$POSTGRES_DB" \
  --set=fb_user="$FLUENTBIT_DB_USER" \
  --set=fb_password="$FLUENTBIT_DB_PASSWORD" <<'SQL'
SELECT format(
  'CREATE ROLE %I LOGIN PASSWORD %L',
  :'fb_user',
  :'fb_password'
)
WHERE NOT EXISTS (
  SELECT 1 FROM pg_roles WHERE rolname = :'fb_user'
)
\gexec

CREATE SCHEMA IF NOT EXISTS logs;

CREATE TABLE IF NOT EXISTS logs.fluentbit (
  tag TEXT NOT NULL,
  time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
  data JSONB NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_fluentbit_time
  ON logs.fluentbit (time DESC);

CREATE INDEX IF NOT EXISTS idx_fluentbit_tag
  ON logs.fluentbit (tag);

CREATE INDEX IF NOT EXISTS idx_fluentbit_data_gin
  ON logs.fluentbit USING GIN (data);

CREATE OR REPLACE VIEW logs.recent_logs AS
SELECT
  time,
  tag,
  replace(data ->> 'container_name', '/', '') AS container_name,
  data ->> 'source' AS source,
  left(data ->> 'log', 200) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 100;

SELECT format(
  'ALTER ROLE %I IN DATABASE %I SET search_path TO logs, public',
  :'fb_user',
  current_database()
)
\gexec

SELECT format('GRANT USAGE, CREATE ON SCHEMA logs TO %I', :'fb_user')
\gexec

SELECT format(
  'GRANT SELECT, INSERT ON TABLE logs.fluentbit TO %I',
  :'fb_user'
)
\gexec

SELECT format('GRANT SELECT ON TABLE logs.recent_logs TO %I', :'fb_user')
\gexec
SQL
```

**Penjelasan Komponen Skrip Inisiasi:**
* **`set -Eeuo pipefail`:** Mengaktifkan *Strict Error Handling* di Bash (`-e` keluar saat error, `-u` error jika variabel kosong, `-o pipefail` gagal jika ada perintah dalam *pipe* yang gagal).
* **Validasi Variabel (`${VAR:?Pesan}`):** Memastikan seluruh kredensial di `.env` telah terdefinisi sebelum menjalankan `psql`.
* **`SELECT format(...)` & `\gexec`:** Membuat *role* `fluentbit_user` secara dinamis dengan *identifier* (`%I`) dan *literal* (`%L`) jika *role* belum ada, lalu langsung mengeksekusinya.
* **Struktur Tabel & Indeks:** Membuat tabel `logs.fluentbit` dengan kolom `tag`, `time`, dan `data` (`JSONB`), dilengkapi indeks B-Tree pada `time` dan `tag`, serta indeks **GIN** pada `data` untuk mempercepat pencarian atribut JSON.
* **`VIEW logs.recent_logs`:** Tabel virtual yang mengekstrak kolom `container_name` (menghapus tanda `/` di depan nama kontainer), `source`, dan 200 karakter pertama dari `log_preview`.
* **Pengaturan Hak Akses:** Mengatur `search_path` pengguna `fluentbit_user` ke `logs, public` serta memberikan izin `USAGE, CREATE` pada *schema* `logs` dan `SELECT, INSERT` pada tabel `logs.fluentbit`.

**Verifikasi Hasil Pembuatan Role, Tabel, dan View:**

```bash
prayogi@MSI:~/docker-lab/bab-6$ docker compose exec postgres-db psql -U labadmin -d labdb -c "\du"
                             List of roles
   Role name    |                         Attributes                         
----------------+------------------------------------------------------------
 fluentbit_user | 
 labadmin       | Superuser, Create role, Create DB, Replication, Bypass RLS

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec postgres-db psql -U labadmin -d labdb -c "SELECT * FROM logs.fluentbit;"
               tag               |        time         |                                                                                                      data                                                                                                      
---------------------------------+---------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 docker.bab-6-generator-worker-1 | 2026-11-05 17:37:41 | {"log": "{\"service\":\"worker\",\"severity\":\"ERROR\",\"event\":\"retry_test\",\"attempt\":1}", "date": 1793900261.0, "source": "stdout", "container_id": "0a238d3c83551f88f19333fa889e3d912753fd9a41ef6ced8ad0474342eec962", "container_name": "/bab-6-generator-worker-1"}
 docker.bab-6-generator-api-1    | 2026-11-05 17:37:41 | {"log": "{\"service\":\"api\",\"severity\":\"WARN\",\"event\":\"latency_test\",\"duration_ms\":10}", "date": 1793900261.0, "source": "stdout", "container_id": "efdf23bafd32087b34a3f8c03c1a51cfce4c6ef76cea4254082b7f43e672d360", "container_name": "/bab-6-generator-api-1"}

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql --username labadmin --dbname labdb -c 'TABLE logs.recent_logs;'
        time         |               tag               |      container_name      | source |                                  log_preview                                  
---------------------+---------------------------------+--------------------------+--------+-------------------------------------------------------------------------------
 2026-11-06 10:45:52 | docker.bab-6-generator-worker-1 | bab-6-generator-worker-1 | stdout | {"service":"worker","severity":"ERROR","event":"retry_test","attempt":4}
 2026-11-06 10:45:52 | docker.bab-6-generator-api-1    | bab-6-generator-api-1    | stdout | {"service":"api","severity":"WARN","event":"latency_test","duration_ms":40}
 2026-11-06 10:45:52 | docker.bab-6-generator-auth-1   | bab-6-generator-auth-1   | stdout | {"service":"auth","severity":"INFO","event":"login_test","sequence":4}
 2026-11-06 10:45:51 | docker.bab-6-generator-auth-1   | bab-6-generator-auth-1   | stdout | {"service":"auth","severity":"INFO","event":"login_test","sequence":3}
 2026-11-06 10:45:51 | docker.bab-6-generator-worker-1 | bab-6-generator-worker-1 | stdout | {"service":"worker","severity":"ERROR","event":"retry_test","attempt":3}
```

### 5. File `fluent-bit.conf` pada Direktori `fluent-bit/`

Berkas ini merupakan konfigurasi utama *pipeline* Fluent Bit dengan alur `INPUT` $\rightarrow$ `SERVICE / BUFFER` $\rightarrow$ `OUTPUT`:

```ini
[SERVICE]
    Flush                     1
    Daemon                    Off
    Log_Level                 info
    storage.path              /var/log/flb-storage
    storage.sync              normal
    storage.checksum          on
    storage.backlog.mem_limit 10M
    HTTP_Server               On
    HTTP_Listen               0.0.0.0
    HTTP_Port                 2020

[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    Mem_Buf_Limit 10M
    storage.type  filesystem

[OUTPUT]
    Name                     pgsql
    Match                    *
    Host                     postgres-db
    Port                     5432
    User                     ${FLUENTBIT_DB_USER}
    Password                 ${FLUENTBIT_DB_PASSWORD}
    Database                 ${POSTGRES_DB}
    Table                    fluentbit
    storage.total_limit_size 256M

[OUTPUT]
    Name   stdout
    Match  *
    Format json_lines
```

* **`[SERVICE]`:** Mengatur pengiriman log setiap 1 detik (`Flush 1`), berjalan di *foreground* (`Daemon Off`), menyimpan *buffer disk* di `/var/log/flb-storage` dengan proteksi integritas CRC32 (`storage.checksum on`), serta mengaktifkan server pemantauan HTTP pada port `2020`.
* **`[INPUT]`:** Menggunakan *plugin* `forward` pada port `24224` dengan mode penyimpanan *buffer* berbasis sistem berkas (`storage.type filesystem`) agar log aman jika *database* mengalami gangguan.
* **`[OUTPUT]` (`pgsql` & `stdout`):** Mengirimkan seluruh log (`Match *`) ke tabel `fluentbit` di host `postgres-db` dengan batas maksimal kapasitas *disk buffer* sebesar `256M`, sekaligus mencetak salinan log ke `stdout` dalam format `json_lines` untuk keperluan *debugging*.

### 6. Berkas Analisis `analysis.sql` pada Direktori `queries/`

Skrip SQL untuk melakukan analisis telemetri dan investigasi log di PostgreSQL:

```sql
\pset pager off
\timing on

-- 1. Jumlah event dan rentang waktu.
SELECT
  count(*) AS total_event,
  min(time) AS event_pertama,
  max(time) AS event_terakhir
FROM logs.fluentbit;

-- 2. Distribusi berdasarkan tag Docker.
SELECT
  tag,
  count(*) AS total
FROM logs.fluentbit
GROUP BY tag
ORDER BY total DESC, tag;

-- 3. Metadata terstruktur dari Docker logging driver.
SELECT
  time,
  tag,
  replace(data ->> 'container_name', '/', '') AS container_name,
  data ->> 'source' AS source,
  left(data ->> 'log', 160) AS log_preview
FROM logs.fluentbit
ORDER BY time DESC
LIMIT 15;

-- 4. Pencarian severity pada JSON yang masih berada di field log.
SELECT
  time,
  tag,
  data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE data ->> 'log' ILIKE '%"severity":"ERROR"%'
ORDER BY time DESC;

-- 5. Ringkasan per menit untuk mengamati laju ingest.
SELECT
  date_trunc('minute', time) AS minute_bucket,
  count(*) AS total
FROM logs.fluentbit
GROUP BY minute_bucket
ORDER BY minute_bucket DESC
LIMIT 10;

-- Contoh retensi; tinjau dahulu sebelum menghapus data.
DELETE FROM logs.fluentbit
WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days';
```

### 7. Berkas `scripts/generate-logs.sh`

Skrip otomatisasi untuk memastikan `postgres-db` dan `fluent-bit` sudah *healthy* sebelum menjalankan ketiga kontainer generator:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
  echo "[FAIL] File .env tidak ditemukan." >&2
  exit 1
fi

docker compose up -d postgres-db fluent-bit

for attempt in {1..30}; do
  if curl -fsS http://127.0.0.1:2020/api/v1/health >/dev/null; then
    break
  fi

  if [[ "$attempt" -eq 30 ]]; then
    echo "[FAIL] Endpoint kesehatan Fluent Bit belum siap." >&2
    exit 1
  fi
  sleep 2
done

docker compose up -d --force-recreate \
  generator-auth \
  generator-api \
  generator-worker

echo "[PASS] Tiga generator telah dijalankan. Tunggu sekitar 25 detik."
echo "[INFO] Pantau dengan: docker compose ps"
```

### 8. Berkas Pengujian Ketahanan Sistem `scripts/test-buffering.sh`

Skrip simulasi *fault injection* untuk membuktikan bahwa *disk buffering* (`storage.type filesystem`) mencegah kehilangan log saat PostgreSQL dimatikan sementara:

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
  echo "[FAIL] File .env tidak ditemukan." >&2
  exit 1
fi

set -a
source .env
set +a

count_rows() {
  docker compose exec -T postgres-db \
    psql \
    --username "$POSTGRES_USER" \
    --dbname "$POSTGRES_DB" \
    --tuples-only \
    --no-align \
    --command 'SELECT count(*) FROM logs.fluentbit;'
}

before="$(count_rows)"
echo "[INFO] Jumlah awal: $before"

docker compose stop postgres-db

docker compose up -d --force-recreate \
  generator-auth \
  generator-api \
  generator-worker

echo "[INFO] PostgreSQL berhenti; generator berjalan selama 25 detik."
sleep 25

docker compose start postgres-db

for attempt in {1..30}; do
  if docker compose exec -T postgres-db \
    pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB" >/dev/null 2>&1; then
    break
  fi

  if [[ "$attempt" -eq 30 ]]; then
    echo "[FAIL] PostgreSQL tidak kembali sehat." >&2
    exit 1
  fi
  sleep 2
done

for attempt in {1..60}; do
  after="$(count_rows)"
  if (( after > before )); then
    echo "[PASS] Jumlah sesudah pemulihan: $after"
    echo "[INFO] Kenaikan record: $((after - before))"
    exit 0
  fi
  sleep 2
done

echo "[FAIL] Tidak ada record baru setelah PostgreSQL pulih." >&2
echo "[INFO] Periksa: docker compose logs --tail 200 fluent-bit" >&2
exit 1
```

### 9. Memberikan Izin Eksekusi (`+x`) dan Memvalidasi Berkas

```bash
prayogi@MSI:~/docker-lab/bab-6$ chmod +x init/01-init-logging.sh
prayogi@MSI:~/docker-lab/bab-6$ chmod +x scripts/generate-logs.sh scripts/test-buffering.sh
prayogi@MSI:~/docker-lab/bab-6$ ls -la init/ scripts/
init/:
total 16
drwxrwxr-x 2 prayogi prayogi 4096 Nov 11 04:59 .
drwxrwxr-x 8 prayogi prayogi 4096 Nov 12 12:25 ..
-rwxrwxr-x 1 prayogi prayogi 1701 Oct 27 18:57 01-init-logging.sh
-rwxrwxr-x 1 prayogi prayogi 1701 Nov  4 09:30 01-init-logging.sh.save

scripts/:
total 16
drwxrwxr-x 2 prayogi prayogi 4096 Nov 12 12:38 .
drwxrwxr-x 8 prayogi prayogi 4096 Nov 12 12:25 ..
-rwxrwxr-x 1 prayogi prayogi  685 Oct 27 19:00 generate-logs.sh
-rwxrwxr-x 1 prayogi prayogi 1429 Oct 27 19:01 test-buffering.sh

prayogi@MSI:~/docker-lab/bab-6$ bash -n init/01-init-logging.sh
prayogi@MSI:~/docker-lab/bab-6$ bash -n scripts/generate-logs.sh
prayogi@MSI:~/docker-lab/bab-6$ bash -n scripts/test-buffering.sh
prayogi@MSI:~/docker-lab/bab-6$ docker compose config -q

prayogi@MSI:~/docker-lab/bab-6$ docker compose run --rm --no-deps fluent-bit \
> --dry-run \
> --config=/fluent-bit/etc/fluent-bit.conf
[+] Creating 3/3
 ✔ Network bab-6_logging-net  Created
 ✔ Volume bab-6_pg-data       Created
 ✔ Volume bab-6_flb-storage   Created
Fluent Bit v4.2.8
* Copyright (C) 2015-2026 The Fluent Bit Authors
* Fluent Bit is a CNCF graduated project under the Fluent organization
* https://fluentbit.io

configuration test is successful
```

### 10. Menjalankan Sistem dan Melakukan Pengiriman Log Normal

```bash
prayogi@MSI:~/docker-lab/bab-6$ ./scripts/generate-logs.sh
[+] Running 2/2
 ✔ Container bab-6-postgres-db-1  Healthy                                       6.5s
 ✔ Container bab-6-fluent-bit-1   Started                                       7.4s
[+] Running 6/6
 ✔ Network bab-6_default               Created                                  0.3s
 ✔ Container bab-6-postgres-db-1       Healthy                                  1.1s
 ✔ Container bab-6-fluent-bit-1        Running                                  0.0s
 ✔ Container bab-6-generator-api-1     Started                                  2.4s
 ✔ Container bab-6-generator-auth-1    Started                                  2.3s
 ✔ Container bab-6-generator-worker-1  Started                                  2.4s
[PASS] Tiga generator telah dijalankan. Tunggu sekitar 25 detik.
[INFO] Pantau dengan: docker compose ps

prayogi@MSI:~/docker-lab/bab-6$ docker compose ps -a
NAME                       IMAGE                     COMMAND                  SERVICE            CREATED         STATUS                     PORTS
bab-6-fluent-bit-1         fluent/fluent-bit:4.2.8   "/fluent-bit/bin/flu…"   fluent-bit         4 minutes ago   Up 4 minutes               127.0.0.1:2020->2020/tcp, 127.0.0.1:24224->24224/tcp
bab-6-generator-api-1      alpine:3.20               "/bin/sh -c 'i=1\nwhi…"  generator-api      4 minutes ago   Exited (0) 3 minutes ago   
bab-6-generator-auth-1     alpine:3.20               "/bin/sh -c 'i=1\nwhi…"  generator-auth     4 minutes ago   Exited (0) 3 minutes ago   
bab-6-generator-worker-1   alpine:3.20               "/bin/sh -c 'i=1\nwhi…"  generator-worker   4 minutes ago   Exited (0) 3 minutes ago   
bab-6-postgres-db-1        postgres:16-alpine        "docker-entrypoint.s…"   postgres-db        4 minutes ago   Up 4 minutes (healthy)     5432/tcp

prayogi@MSI:~/docker-lab/bab-6$ curl -s http://127.0.0.1:2020/api/v1/health
{"fluent-bit":{"version":"4.2.8","edition":"Community",...}}
```

Status `Exited (0)` pada ketiga generator setelah sekitar 20 detik adalah hasil normal karena proses pengiriman 20 iterasi log telah selesai, sementara `postgres-db` dan `fluent-bit` tetap berstatus `Up`.

### 11. Verifikasi Skema Database dan Analisis Kueri Log

```bash
prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c "\du"
                             List of roles
   Role name    |                         Attributes                         
----------------+------------------------------------------------------------
 fluentbit_user | 
 labadmin       | Superuser, Create role, Create DB, Replication, Bypass RLS

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c "\d logs.*"
                       Table "logs.fluentbit"
 Column |            Type             | Collation | Nullable | Default 
--------+-----------------------------+-----------+----------+---------
 tag    | text                        |           | not null | 
 time   | timestamp without time zone |           | not null | 
 data   | jsonb                       |           | not null | 
Indexes:
    "idx_fluentbit_data_gin" gin (data)
    "idx_fluentbit_tag" btree (tag)
    "idx_fluentbit_time" btree ("time" DESC)

                       View "logs.recent_logs"
     Column     |            Type             | Collation | Nullable | Default 
----------------+-----------------------------+-----------+----------+---------
 time           | timestamp without time zone |           |          | 
 tag            | text                        |           |          | 
 container_name | text                        |           |          | 
 source         | text                        |           |          | 
 log_preview    | text                        |           |          | 

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb < queries/analysis.sql
Pager usage is off.
Timing is on.
 total_event |    event_pertama    |   event_terakhir    
-------------+---------------------+---------------------
          60 | 2026-11-13 12:59:59 | 2026-11-13 13:00:18
(1 row)
Time: 31.883 ms

               tag               | total 
---------------------------------+-------
 docker.bab-6-generator-api-1    |    20
 docker.bab-6-generator-auth-1   |    20
 docker.bab-6-generator-worker-1 |    20
(3 rows)
Time: 16.027 ms
```

### 12. Pengujian Ketahanan (Disk Buffering & Fault Injection)

```bash
prayogi@MSI:~/docker-lab/bab-6$ ./scripts/test-buffering.sh
[INFO] Jumlah awal: 60
[+] Stopping 1/1
 ✔ Container bab-6-postgres-db-1  Stopped
[+] Running 5/5
 ✔ Container bab-6-fluent-bit-1        Running
 ✔ Container bab-6-generator-worker-1  Started
 ✔ Container bab-6-generator-auth-1    Started
 ✔ Container bab-6-generator-api-1     Started
 ✔ Container bab-6-postgres-db-1       Healthy
[INFO] PostgreSQL berhenti; generator berjalan selama 25 detik.
[PASS] Jumlah sesudah pemulihan: 120
[INFO] Kenaikan record: 60
```

Berdasarkan pengujian ketahanan tersebut, 60 log yang diproduksi selama `postgres-db` dimatikan tidak hilang melainkan ditampung pada *disk buffer* `/var/log/flb-storage`, lalu langsung dikirimkan ulang ke PostgreSQL begitu pangkalan data kembali sehat (total bertambah dari `60` menjadi `120`).

---

## 3. PRAKTIKUM PMB-DEVSECOPS-LAB

### 1. Persiapan dan Validasi

```bash
prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ ./scripts/setup.sh
[INFO] .env sudah ada; konfigurasi dipertahankan.
[INFO] Login laboratorium: student / StudentLab!2026
[INFO] Berikutnya: make validate && make up

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ ./scripts/validate.sh
Can't list 'tests'
[PASS] YAML Compose dapat diparse dan tujuh service ditemukan
test_invalid_request_id_is_replaced (test_common.CommonTests.test_invalid_request_id_is_replaced) ... ok
test_sensitive_fields_are_redacted (test_common.CommonTests.test_sensitive_fields_are_redacted) ... ok
test_valid_request_id_is_preserved (test_common.CommonTests.test_valid_request_id_is_preserved) ... ok
----------------------------------------------------------------------
Ran 3 tests in 0.003s

OK
[PASS] docker compose config
[PASS] Validasi statis selesai.
```

Skrip `setup.sh` menyiapkan kredensial dan *session secret* pada `.env`, sedangkan `validate.sh` memvalidasi sintaks skrip, kompilasi Python, struktur 7 layanan di `compose.yaml`, serta menjalankan *unit test* `test_common.py`.

### 2. Menyalakan Stack Service PMB dan Verifikasi

```bash
prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ docker compose up -d
[+] Running 13/13
 ✔ Network pmb-lab_frontend-net             Created                             0.3s
 ✔ Network pmb-lab_logging-net              Created                             0.1s
 ✔ Network pmb-lab_app-net                  Created                             0.1s
 ✔ Volume pmb-lab_log-db-data               Created                             0.0s
 ✔ Volume pmb-lab_fluent-bit-buffer         Created                             0.0s
 ✔ Volume pmb-lab_app-db-data               Created                             0.0s
 ✔ Container pmb-lab-app-db-1               Healthy                            11.1s
 ✔ Container pmb-lab-log-db-1               Healthy                             8.7s
 ✔ Container pmb-lab-fluent-bit-1           Started                             9.5s
 ✔ Container pmb-lab-verification-worker-1  Started                            10.3s
 ✔ Container pmb-lab-auth-service-1         Healthy                            15.3s
 ✔ Container pmb-lab-registration-api-1     Started                            15.6s
 ✔ Container pmb-lab-nginx-gateway-1        Started                            16.2s

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ docker compose ps -a
NAME                            IMAGE                         COMMAND                  SERVICE               CREATED          STATUS                    PORTS
pmb-lab-app-db-1                postgres:16-alpine            "docker-entrypoint.s…"   app-db                24 seconds ago   Up 21 seconds (healthy)   5432/tcp
pmb-lab-auth-service-1          pmb-lab-auth-service          "gunicorn --bind 0.0…"   auth-service          23 seconds ago   Up 13 seconds (healthy)   8080-8081/tcp
pmb-lab-fluent-bit-1            fluent/fluent-bit:4.2.8       "/fluent-bit/bin/flu…"   fluent-bit            23 seconds ago   Up 14 seconds             127.0.0.1:2020->2020/tcp, 127.0.0.1:24224->24224/tcp
pmb-lab-log-db-1                postgres:16-alpine            "docker-entrypoint.s…"   log-db                24 seconds ago   Up 21 seconds (healthy)   5432/tcp
pmb-lab-nginx-gateway-1         nginx:alpine                  "/docker-entrypoint.…"   nginx-gateway         22 seconds ago   Up 6 seconds              127.0.0.1:8080->80/tcp
pmb-lab-registration-api-1      pmb-lab-registration-api      "gunicorn --bind 0.0…"   registration-api      23 seconds ago   Up 7 seconds (healthy)    8080-8081/tcp
pmb-lab-verification-worker-1   pmb-lab-verification-worker   "python worker.py"       verification-worker   23 seconds ago   Up 12 seconds             8080-8081/tcp

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ curl -fsS http://127.0.0.1:8080/healthz
{"service":"registration-api","status":"ok"}

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ curl -fsS http://127.0.0.1:2020/api/v1/health
{"fluent-bit":{"version":"4.2.8","edition":"Community",...}}

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ curl -fsS http://127.0.0.1:24224
curl: (52) Empty reply from server
```

### 3. Simulasi / Skenario Normal

Simulasi skenario normal (*happy-flow*) menjalankan *login* dengan akun `student / StudentLab!2026`, mengirimkan formulir pendaftaran mahasiswa baru, dan memverifikasi status akhir `VERIFIED`:

```bash
prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ ./scripts/demo-normal.sh
[PASS] Portal PMB siap
[INFO] Request ID: REQ-8aee5f898fa9424bb828e0af3012b182
              public_id               |  status  | attempt | failure_code |              request_id              
--------------------------------------+----------+---------+--------------+--------------------------------------
 d29f5a97-9498-461a-86d7-341170306141 | VERIFIED |       1 |              | REQ-8aee5f898fa9424bb828e0af3012b182
(1 row)

[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.
```

Pengujian juga diverifikasi melalui antarmuka web Portal Pendaftaran Mahasiswa Baru (`http://127.0.0.1:8080`) dengan langkah *login*, pengisian formulir pendaftaran (nama lengkap, email sintetis, program studi), dan pengecekan tabel **Status verifikasi** hingga berstatus `VERIFIED`.

### 4. Skenario Fault Injection (Mode Timeout)

Menjalankan skrip `demo-incident.sh` untuk mengubah `incident_mode` pada tabel `lab_control` menjadi `timeout`. Layanan `verification-worker` melakukan 3 kali percobaan ulang sebelum mengakhiri transaksi dengan status `FAILED` dan kode `VERIFY-TIMEOUT`:

```bash
prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ ./scripts/demo-incident.sh
[PASS] Portal PMB siap
[INFO] Request ID: REQ-68c0722e14394fc0b7ef6f37cd2617c1
              public_id               | status | attempt |  failure_code  |              request_id              
--------------------------------------+--------+---------+----------------+--------------------------------------
 f8f05d54-f151-499d-ab60-f521aeeb2178 | FAILED |       3 | VERIFY-TIMEOUT | REQ-68c0722e14394fc0b7ef6f37cd2617c1
(1 row)

[INFO] Gunakan request ID di atas pada queries/incident-analysis.sql.
[PASS] Demo insiden selesai. Status yang diharapkan: FAILED / VERIFY-TIMEOUT.

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ docker compose exec -T app-db psql -U pmb_admin -d pmbdb -c 'SELECT * FROM lab_control;'
      key      |  value  |          updated_at           
---------------+---------+-------------------------------
 incident_mode | timeout | 2026-11-16 08:27:05.25225+00
(1 row)
```

### 5. Recovery Service

Mengembalikan sistem ke mode normal (`none`) melalui skrip `set-incident.sh` sehingga pendaftaran baru kembali berstatus `VERIFIED`:

```bash
prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ ./scripts/set-incident.sh none
UPDATE 1
      key      | value |          updated_at           
---------------+-------+-------------------------------
 incident_mode | none  | 2026-11-16 13:20:52.003927+00
(1 row)

[PASS] Mode insiden: none

prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ ./scripts/demo-normal.sh
[PASS] Portal PMB siap
[INFO] Request ID: REQ-fb7b8008dfcb45979a52bcee281cc1f1
              public_id               |  status  | attempt | failure_code |              request_id              
--------------------------------------+----------+---------+--------------+--------------------------------------
 9b5d37c4-df22-41f3-87cc-c4a48a7863d0 | VERIFIED |       1 |              | REQ-fb7b8008dfcb45979a52bcee281cc1f1
(1 row)

[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.
```

### 6. Investigasi SQL dan Audit Keamanan

#### A. Investigasi Transaksi Insiden (`VERIFY-TIMEOUT`)

Mengatur `\set investigated_request_id 'REQ-c43999a0f3a9400abe658cdd250395c3'` pada `queries/incident-analysis.sql` untuk merekonstruksi kronologi insiden:

```text
        time         |       service       |       event_name       | severity | attempt |   error_code   
---------------------+---------------------+------------------------+----------+---------+----------------
 2026-11-16 14:10:42 | registration-api    | registration_submitted | INFO     |         | 
 2026-11-16 14:10:42 | registration-api    | http_request           | INFO     |         | 
 2026-11-16 14:10:43 | verification-worker | verification_started   | INFO     |         | 
 2026-11-16 14:10:43 | verification-worker | verification_retry     | WARN     |       1 | 
 2026-11-16 14:10:44 | verification-worker | verification_retry     | WARN     |       2 | 
 2026-11-16 14:10:45 | verification-worker | verification_retry     | WARN     |       3 | 
 2026-11-16 14:10:46 | verification-worker | dependency_timeout     | ERROR    |       3 | VERIFY-TIMEOUT
(7 rows)
```

**Hasil Analisis:** `registration-api` dan `auth-service` berjalan normal tanpa *error*. Gangguan terjadi pada `verification-worker` yang mencatat 3 kali `verification_retry` (`WARN`), lalu mencatat `dependency_timeout` (`ERROR`) dengan kode `VERIFY-TIMEOUT` setelah batas maksimum *retry* tercapai.

#### B. Investigasi Transaksi Normal (`VERIFIED`)

Mengatur `\set investigated_request_id 'REQ-d743c6ccd28b40dd83783818140b0ccb'` pada `queries/incident-analysis.sql`:

```bash
prayogi@MSI:~/docker-lab/bab-6/pmb-devsecops-lab$ docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" --file=/dev/stdin < queries/incident-analysis.sql
```

```text
        time         |       service       |       event_name       | severity | attempt | error_code 
---------------------+---------------------+------------------------+----------+---------+------------
 2026-11-16 14:08:08 | registration-api    | registration_submitted | INFO     |         | 
 2026-11-16 14:08:08 | registration-api    | http_request           | INFO     |         | 
 2026-11-16 14:08:10 | verification-worker | verification_started   | INFO     |         | 
 2026-11-16 14:08:11 | verification-worker | verification_completed | INFO     |       1 | 
(4 rows)
```

**Hasil Analisis:** Seluruh tahapan transaksi dari `registration_submitted`, `verification_started`, hingga `verification_completed` selesai dalam satu kali percobaan (`attempt = 1`) dengan status `INFO` dan tidak ditemukan pesan log mencurigakan (`0 rows`).

---

## 4. EVALUASI & LATIHAN MANDIRI

### A. Teori Bab 6

1. **Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?**
   Ketika kontainer Fluent Bit tidak tersedia, alur pengiriman log ke pangkalan data terputus. Docker akan menampung sementara log yang masuk ke dalam *buffer* internal (RAM atau Disk) hingga layanan Fluent Bit kembali aktif. Namun, *buffer* internal ini memiliki batas kapasitas; apabila kapasitasnya penuh sebelum Fluent Bit pulih, log baru yang belum sempat dikirim akan hilang secara permanen.

2. **Mengapa *structured logging* lebih mudah dianalisis dibanding *plain text logging*?**
   Karena *structured logging* (format JSON) menyimpan atribut dalam pasangan *key-value* eksplisit sehingga sistem dapat langsung memfilter kolom spesifik menggunakan operator `JSONB` PostgreSQL tanpa perlu *regular expression* (Regex) yang rumit dan lambat. Selain itu, tipe data `JSONB` mendukung **Indeks GIN** yang mempercepat kueri pada jutaan baris data secara signifikan dan tetap mudah dibaca oleh manusia.

3. **Kapan PostgreSQL tidak lagi cocok sebagai *log storage* utama?**
   PostgreSQL memadai untuk volume log kecil hingga menengah, tetapi tidak lagi cocok ketika sistem menghasilkan ribuan hingga puluhan ribu *event* per detik (tingginya beban I/O penulisan dan *locking* RDBMS) atau ketika volume data mencapai miliaran baris / terabyte per hari yang membutuhkan retensi panjang dan pencarian teks penuh skala masif. Pada skala tersebut, solusi seperti OpenSearch/Elasticsearch, ClickHouse, atau Grafana Loki jauh lebih efisien.

4. **Apa perbedaan log untuk *observability* dan log untuk forensik?**
   * **Log Observability (Operasional):** Digunakan untuk memantau kesehatan sistem secara *real-time*, mengukur latensi, mendeteksi *bottleneck*, dan mempercepat *troubleshooting*. Log ini fokus pada metrik performa, status HTTP, durasi proses, dan kode *error* teknis; boleh di-*sampling* atau dihapus dalam waktu singkat demi efisiensi biaya.
   * **Log Forensik (Audit & Keamanan):** Digunakan untuk merekonstruksi kronologi insiden keamanan dan menyajikan barang bukti audit (*evidence*). Fokus pada identitas aktor, alamat sumber, stempel waktu presisi, dan perubahan otorisasi; bersifat *immutable* (tidak boleh diubah/dihapus), memiliki retensi panjang, serta memerlukan sinkronisasi waktu yang ketat.

5. **Query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir:**
   ```sql
   SELECT
     date_trunc('minute', time) AS minute_bucket,
     count(*) AS total_logs
   FROM logs.fluentbit
   WHERE time >= CURRENT_TIMESTAMP - INTERVAL '10 minutes'
   GROUP BY minute_bucket
   ORDER BY minute_bucket DESC;
   ```

---

### B. Praktikum Bab 6

#### 1. Menambahkan `request_id` pada Generator dan Menyusun Query Tracing

Menambahkan atribut `request_id` pada perintah `printf` masing-masing generator di `compose.yaml`:

```yaml
  generator-auth:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - |
        i=1
        while [ "$$i" -le 20 ]; do
          printf '{"service":"auth","severity":"INFO","event":"login_test","request_id":"REQ-ID-NO-%s","sequence":%s}\n' "$$i" "$$i"
          i=$$((i + 1))
          sleep 1
        done
```

Membuat skrip kueri `queries/trace.sql` untuk melacak transaksi `REQ-ID-NO-12`:

```sql
WITH parsed_logs AS (
  SELECT
    time,
    tag,
    (data ->> 'log')::jsonb AS payload
  FROM logs.fluentbit
  WHERE left(ltrim(data ->> 'log'), 1) = '{'
)
SELECT
  time,
  tag,
  payload ->> 'service'    AS service,
  payload ->> 'severity'   AS severity,
  payload ->> 'event'      AS event,
  payload ->> 'request_id' AS request_id
FROM parsed_logs
WHERE payload ->> 'request_id' = 'REQ-ID-NO-12'
ORDER BY time ASC;
```

Eksekusi dan hasil penelusuran lintas *service*:

```bash
prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb < queries/trace.sql
        time         |               tag               | service | severity |    event     |  request_id  
---------------------+---------------------------------+---------+----------+--------------+--------------
 2026-11-21 04:54:13 | docker.bab-6-generator-auth-1   | auth    | INFO     | login_test   | REQ-ID-NO-12
 2026-11-21 04:54:13 | docker.bab-6-generator-api-1    | api     | WARN     | latency_test | REQ-ID-NO-12
 2026-11-21 04:54:13 | docker.bab-6-generator-worker-1 | worker  | ERROR    | retry_test   | REQ-ID-NO-12
(3 rows)
```

#### 2. Modifikasi Pipeline untuk Parsing JSON & Pengujian Negatif

Membuat berkas `fluent-bit/parsers.conf`:

```ini
[PARSER]
    Name   json_log_parser
    Format json
```

Memperbarui `fluent-bit/fluent-bit.conf` dengan menambahkan `Parsers_File parsers.conf` dan blok `[FILTER]`:

```ini
[SERVICE]
    Flush                     1
    Daemon                    Off
    Log_Level                 info
    storage.path              /var/log/flb-storage
    storage.sync              normal
    storage.checksum          on
    storage.backlog.mem_limit 10M
    HTTP_Server               On
    HTTP_Listen               0.0.0.0
    HTTP_Port                 2020
    Parsers_File              parsers.conf

[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    Mem_Buf_Limit 10M
    storage.type  filesystem

[FILTER]
    Name         parser
    Match        docker.*
    Key_Name     log
    Parser       json_log_parser
    Reserve_Data On
    Preserve_Key Off
```

Menambahkan *bind mount* `./fluent-bit/parsers.conf:/fluent-bit/etc/parsers.conf:ro` pada `compose.yaml`, lalu memverifikasi hasil *parsing* dan melakukan pengujian negatif dengan teks bukan JSON:

```bash
prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c "\
SELECT \
  time, data ->> 'service' AS service, data ->> 'event' AS event, data ->> 'request_id' AS req_id \
FROM logs.fluentbit \
WHERE data ? 'service' \
ORDER BY time DESC \
LIMIT 5;"
        time         | service |    event     |    req_id    
---------------------+---------+--------------+--------------
 2026-11-21 06:05:51 | api     | latency_test | REQ-ID-NO-20
 2026-11-21 06:05:51 | worker  | retry_test   | REQ-ID-NO-20
 2026-11-21 06:05:51 | auth    | login_test   | REQ-ID-NO-20
 2026-11-21 06:05:50 | api     | latency_test | REQ-ID-NO-19
 2026-11-21 06:05:50 | worker  | retry_test   | REQ-ID-NO-19
(5 rows)

prayogi@MSI:~/docker-lab/bab-6$ docker run --rm --log-driver=fluentd --log-opt fluentd-address=127.0.0.1:24224 \
> --log-opt tag="docker.negative-test" \
> alpine:3.20 /bin/sh -c 'echo "INI BUKAN LOG JSON YANG VALID - ERROR BIASA"'
INI BUKAN LOG JSON YANG VALID - ERROR BIASA

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c \
> "SELECT \
> time, tag, data \
> FROM \
> logs.fluentbit \
> WHERE tag = 'docker.negative-test' \
> ORDER BY time DESC \
> LIMIT 3;"
        time         |         tag          |                                                                                 data                                                                                 
---------------------+----------------------+----------------------------------------------------------------------------------------------------------------------------------------------------------------------
 2026-11-21 06:29:25 | docker.negative-test | {"log": "INI BUKAN LOG JSON YANG VALID - ERROR BIASA", "date": 1795242565.0, "source": "stdout", "container_id": "8c9dd29def91a6e7c7c77ff5499119ddda64185620e6159cc9991db370675ccc", "container_name": "/gifted_wilson"}
(1 row)
```

Hasil pengujian membuktikan bahwa log *plain text* yang gagal di-*parse* tetap disimpan dengan aman sebagai string pada *field* `log` tanpa menyebabkan *pipeline* berhenti.

#### 3. Penyisipan Canary Token dan Filter Redaction

Menambahkan *field* sensitif `authorization` berisi *canary token* pada `generator-auth`:

```yaml
printf '{"service":"auth","severity":"INFO","event":"login_test","request_id":"REQ-ID-NO-%s","authorization":"Bearer CANARY_TOKEN_RAHASIA_998877"}\n' "$$i"
```

Menambahkan blok `[FILTER]` `modify` pada `fluent-bit/fluent-bit.conf` untuk menyensor *field* `authorization`:

```ini
[FILTER]
    Name      modify
    Match     docker.*
    Condition Key_exists authorization
    Set       authorization [REDACTED]
```

Verifikasi di PostgreSQL untuk memastikan nilai token tidak bocor ke *database*:

```bash
prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb \
> -c " \
> SELECT count(*) AS canary_leaked_count \
> FROM logs.fluentbit \
> WHERE data::text LIKE '%CANARY_TOKEN_RAHASIA_998877%';"
 canary_leaked_count 
---------------------
                   0
(1 row)

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c " \
> SELECT \
>   time, \
>   data ->> 'service' AS service, \
>   data ->> 'event' AS event, \
>   data ->> 'request_id' AS req_id, \
>   data ->> 'authorization' AS authorization \
> FROM logs.fluentbit \
> WHERE data ->> 'service' = 'auth' \
> AND data ? 'authorization' \
> ORDER BY time DESC LIMIT 5;"
        time         | service |   event    |    req_id    | authorization 
---------------------+---------+------------+--------------+---------------
 2026-11-21 07:26:40 | auth    | login_test | REQ-ID-NO-20 | [REDACTED]
 2026-11-21 07:26:39 | auth    | login_test | REQ-ID-NO-19 | [REDACTED]
 2026-11-21 07:26:38 | auth    | login_test | REQ-ID-NO-18 | [REDACTED]
 2026-11-21 07:26:37 | auth    | login_test | REQ-ID-NO-17 | [REDACTED]
 2026-11-21 07:26:36 | auth    | login_test | REQ-ID-NO-16 | [REDACTED]
(5 rows)
```

#### 4. Perbandingan Jumlah Event (Generator vs Input Fluent Bit vs PostgreSQL)

* **Jumlah event yang dihasilkan generator:** `60` (`auth`: 20, `api`: 20, `worker`: 20).
* **Jumlah event yang diterima input Fluent Bit:** `60` (diverifikasi melalui metrik Prometheus):
  ```bash
  prayogi@MSI:~/docker-lab/bab-6$ curl -s http://127.0.0.1:2020/api/v1/metrics/prometheus | grep -E 'fluentbit_input_records_total|fluentbit_output_proc_records_total'
  # HELP fluentbit_input_records_total Number of input records.
  # TYPE fluentbit_input_records_total counter
  fluentbit_input_records_total{name="forward.0"} 60 1795259243009
  fluentbit_input_records_total{name="storage_backlog.1"} 0 1795259243009
  # HELP fluentbit_output_proc_records_total Number of processed output records.
  # TYPE fluentbit_output_proc_records_total counter
  fluentbit_output_proc_records_total{name="pgsql.0"} 60 1795259243009
  fluentbit_output_proc_records_total{name="stdout.1"} 60 1795259243009
  ```
* **Jumlah event yang tersimpan di PostgreSQL:** `60`:
  ```bash
  prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c "SELECT COUNT(*) FROM logs.fluentbit"
   count 
  -------
      60
  (1 row)
  ```
* **Penjelasan Selisih:** Ketiga jumlah tersebut bernilai identik (`60`, selisih `0`) karena seluruh *service* dalam kondisi sehat saat pengiriman berlangsung dan `storage_backlog.1` bernilai `0`. Selisih dapat muncul apabila terjadi *downtime* pada database, injeksi pengujian manual (*negative test*), atau duplikasi pengiriman ulang (*retry*) saat koneksi tidak stabil.

#### 5. Kebijakan Retensi Tujuh Hari Tanpa Mengunci Tabel Berlebihan

Menerapkan penghapusan bertahap (*chunked deletion*) berbasis `ctid` sebanyak `5000` baris per iterasi dengan jeda `0.5` detik (`scripts/cleanup-retention.sh`) agar tidak memblokir proses `INSERT` dari Fluent Bit:

```bash
#!/usr/bin/env bash
set -euo pipefail

BATCH_SIZE=5000
RETENTION_DAYS=7
TOTAL_DELETED=0

echo "[INFO] Memulai pembersihan log yang telah berumur lebih dari ${RETENTION_DAYS} hari ..."

while true; do
  DELETED=$(docker compose exec -T postgres-db psql -U labadmin -d labdb -t -A -c "
    WITH expired_rows AS (
      SELECT ctid
      FROM logs.fluentbit
      WHERE time < CURRENT_TIMESTAMP - INTERVAL '${RETENTION_DAYS} days'
      LIMIT ${BATCH_SIZE}
    ),
    deleted_rows AS (
      DELETE FROM logs.fluentbit
      WHERE ctid IN (SELECT ctid FROM expired_rows)
      RETURNING 1
    )
    SELECT count(*) FROM deleted_rows;
  ")

  TOTAL_DELETED=$((TOTAL_DELETED + DELETED))
  echo "[INFO] Batch terhapus: ${DELETED} baris (Total: ${TOTAL_DELETED})"

  if [ "${DELETED}" -lt "${BATCH_SIZE}" ]; then
    break
  fi

  sleep 0.5
done

echo "[PASS] Pembersihan retensi selesai. Total dihapus: ${TOTAL_DELETED} baris."
```

**Pengujian Skrip Retensi:**

```bash
prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c "\
> INSERT INTO logs.fluentbit (tag, time, data) \
> VALUES ('docker.expired-test', CURRENT_TIMESTAMP - INTERVAL '10 days', '{\"service\":\"test\",\"event\":\"old_log\"}');"
INSERT 0 1

prayogi@MSI:~/docker-lab/bab-6$ ./scripts/cleanup-retention.sh
[INFO] Memulai pembersihan log yang telah berumur lebih dari 7 hari ...
[INFO] Batch terhapus: 5 baris (Total: 5)
[PASS] Pembersihan retensi selesai. Total dihapus: 5 baris.

prayogi@MSI:~/docker-lab/bab-6$ docker compose exec -T postgres-db psql -U labadmin -d labdb -c "
> SELECT
>   count(*) FILTER (WHERE time < CURRENT_TIMESTAMP - INTERVAL '7 days') AS expired_remaining,
>   count(*) FILTER (WHERE time >= CURRENT_TIMESTAMP - INTERVAL '7 days') AS active_logs
> FROM logs.fluentbit;"
 expired_remaining | active_logs 
-------------------+-------------
                 0 |          60
(1 row)
```

#### 6. Kesesuaian PostgreSQL untuk Laboratorium vs Telemetri Skala Besar

PostgreSQL sangat sesuai untuk skala laboratorium karena operasionalnya ringan, mudah dipelajari menggunakan SQL standar, dan mendukung kueri terstruktur pada `JSONB` menggunakan Indeks GIN. Namun, pada skala telemetri yang sangat besar, PostgreSQL menghadapi kendala performa akibat tingginya beban *Write-Ahead Log* (WAL), pembengkakan ruang penyimpanan dan beban `autovacuum` akibat operasi `DELETE` rutin, serta keterbatasan skalabilitas *sharding*. Untuk skala produksi masif, penyimpanan sebaiknya menggunakan mesin khusus seperti **Grafana Loki**, **ClickHouse**, atau **OpenSearch**.

---

### C. Praktikum PMB-DevSecOps-Lab

1. **Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?**
   Karena status `Up` hanya menandakan proses utama di dalam kontainer berjalan pada tingkat sistem operasi, namun belum menjamin aplikasi di dalamnya sudah siap menerima koneksi, terhubung ke *database*, atau mampu menjalankan logika bisnis yang diharapkan.

2. **Apa perbedaan *event time*, waktu penerimaan *collector*, dan waktu penyimpanan *database*?**
   * **Event Time:** Waktu persis saat peristiwa bisnis terjadi di layanan aplikasi.
   * **Waktu Penerimaan Collector:** Waktu saat paket log ditangkap oleh agen pengumpul log seperti Fluent Bit.
   * **Waktu Penyimpanan Database:** Waktu saat rekaman log resmi ditulis dan disimpan secara permanen di pangkalan data target.

3. **Mengapa nama dan email tidak dimasukkan ke *structured log*?**
   Karena nama dan email merupakan data pribadi sensitif (PII) yang tidak boleh dicatat sembarangan sesuai prinsip *Data Minimization*. Pelacakan transaksi cukup menggunakan `request_id` dan `user_ref` anonim agar meminimalkan risiko kebocoran data sensitif jika log terekspos.

4. **Apa risiko penggunaan `request_id` dari *client* tanpa validasi?**
   *Client* dapat mengirimkan `request_id` duplikat untuk dua transaksi berbeda sehingga merusak validitas audit dan korelasi log, atau menyisipkan karakter khusus / *injection payload* (seperti karakter kontrol atau format JSON manipulatif) yang dapat merusak *parser* log.

5. **Apa yang terjadi bila *buffer* Fluent Bit mencapai batas `256 MB`?**
   Fluent Bit akan berhenti menerima aliran log baru (*backpressure*) dari Docker Engine sehingga antrean log menumpuk di sisi Docker daemon. Jika menggunakan `fluentd-async: "true"`, Docker akan mulai membuang (*drop*) paket log yang tidak tertampung; sedangkan tanpa mode asinkron, aplikasi di dalam kontainer dapat mengalami *blocking* atau *hang*.

6. **Bagaimana mendeteksi duplikasi *record* setelah *retry*?**
   Dengan menjalankan kueri agregasi SQL untuk mencari kombinasi `request_id`, `service`, `event`, dan `timestamp` yang muncul lebih dari satu kali (`HAVING count(*) > 1`), serta membandingkan metrik `fluentbit_output_proc_records_total` terhadap `fluentbit_input_records_total`:
   ```sql
   SELECT
     data ->> 'request_id' AS request_id,
     data ->> 'service'    AS service,
     data ->> 'event'      AS event,
     data ->> 'timestamp'  AS event_time,
     count(*)              AS jumlah_duplikat
   FROM logs.fluentbit
   GROUP BY
     data ->> 'request_id',
     data ->> 'service',
     data ->> 'event',
     data ->> 'timestamp'
   HAVING count(*) > 1
   ORDER BY jumlah_duplikat DESC;
   ```

7. **Kapan PostgreSQL tidak lagi sesuai sebagai *backend* log utama?**
   Ketika sistem berkembang ke skala masif dengan laju penulisan log ribuan *event* per detik serta membutuhkan kapasitas penyimpanan puluhan GB hingga TB dengan masa retensi berbulan-bulan.

8. **Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai pada produksi?**
   * Mengaktifkan enkripsi jalur komunikasi menggunakan **TLS/mTLS** antara aplikasi, Fluent Bit, dan pangkalan data.
   * Menerapkan **Secrets Management** terpusat (seperti Docker Secrets atau HashiCorp Vault) serta kontrol hak akses berbasis peran (*Role-Based Access Control* / *least privilege*) yang ketat.