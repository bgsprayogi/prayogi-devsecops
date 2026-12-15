# LAPORAN WORKSHOP DEVOPS

## BAB-5: DATABASE SERVICE DI DOCKER (POSTGRESQL & PGADMIN)

* **Oleh:** Muhammad Bagas Prayogi (3126640057)

* **Dosen Pengajar:** Dr. Ferry Astika Saputra, S.T., M.Sc.

* **Program Studi:** Sarjana Terapan Lanjut Jenjang Teknik Informatika

* **Departemen:** Teknik Informatika dan Komputer — Politeknik Elektronika Negeri Surabaya (2026)

## BAB 1: TUJUAN PRAKTIKUM

Layanan basis data relasional seperti PostgreSQL merupakan komponen *stateful* inti pada arsitektur perangkat lunak modern. Praktikum Bab 5 ini bertujuan untuk membekali mahasiswa dengan keterampilan operasional dalam mengelola PostgreSQL 16 Alpine dan pgAdmin 4 menggunakan Docker Compose, dengan target spesifik sebagai berikut:

1. Membangun lingkungan *multi-container* PostgreSQL 16 dan pgAdmin 4 yang terisolasi di dalam jaringan internal Docker (`data-net`).

2. Mengamankan kredensial basis data (*Secret Management*) menggunakan berkas variabel lingkungan `.env` dengan pembatasan hak akses baca-tulis (`chmod 600`).

3. Mengimplementasikan otomatisasi skema *database* melalui *entrypoint init script* pada direktori `/docker-entrypoint-initdb.d`.

4. Memverifikasi persistensi data dan ketahanan *Named Volume* (`pg-data`) dengan melakukan simulasi pembongkaran *container* (`docker compose down`).

5. Mengeksekusi prosedur pencadangan logis (`pg_dump`), pengujian integritas dengan *checksum* (`SHA-256`), serta simulasi pemulihan data (`pg_restore`) ke basis data yang terpisah.

## BAB 2: LANGKAH KERJA DAN PEMBUKTIAN PRAKTIKUM

### 1. Inisialisasi Lingkungan Kerja dan File Konfigurasi Rahasia (`.env`)

Praktikum diawali dengan pembuatan struktur direktori terpisah `~/docker-lab/bab-5/{init,backup,pgadmin,scripts}` pada lingkungan WSL 2. Menghindari penanaman *password* secara polos pada berkas *compose*, variabel sensitif diisolasi ke dalam berkas `.env` dan diamankan menggunakan `chmod 600` untuk mencegah keterbacaan oleh *user* yang tidak berwenang:

```
prayogi@MSI:~$ cd ~
prayogi@MSI:~$ mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scripts}
prayogi@MSI:~$ cd ~/docker-lab/bab-5
prayogi@MSI:~/docker-lab/bab-5$ cat << 'EOF' > .env
POSTGRES_DB=labdb
POSTGRES_USER=labuser
POSTGRES_PASSWORD=labpass123
PGADMIN_DEFAULT_EMAIL=admin@pens.ac.id
PGADMIN_DEFAULT_PASSWORD=admin123
EOF
prayogi@MSI:~/docker-lab/bab-5$ chmod 600 .env

```

### 2. Pembuatan Skrip Inisialisasi Otomatis (`01-schema.sql`)

Berkas SQL dibuat di dalam folder `init/` untuk mengatur *schema* awal *database*. Skrip ini secara otomatis akan dieksekusi oleh *entrypoint* PostgreSQL untuk membentuk tabel `students` beserta indeksnya, dan menyisipkan data diri Muhammad Bagas Prayogi secara otomatis saat volume data masih kosong murni:

```
prayogi@MSI:~/docker-lab/bab-5$ cat << 'EOF' > init/01-schema.sql
CREATE TABLE IF NOT EXISTS students (
  id BIGSERIAL PRIMARY KEY,
  nrp VARCHAR(20) UNIQUE NOT NULL,
  name TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (nrp, name) VALUES
  ('3126640057', 'Muhammad Bagas Prayogi'),
  ('31230001', 'Mahasiswa Satu'),
  ('31230002', 'Mahasiswa Dua')
ON CONFLICT (nrp) DO NOTHING;

CREATE INDEX IF NOT EXISTS idx_students_name ON students (name);
EOF

```

### 3. Penulisan Manifes Orkestrasi dan Automasi pgAdmin

Berkas `compose.yaml` dikonfigurasi untuk menjalankan *services* `postgres-db` dan `pgadmin` dengan integrasi `healthcheck` yang mewajibkan PostgreSQL siap sebelum pgAdmin menyala. Pemetaan port publik PostgreSQL dimodifikasi menjadi `127.0.0.1:5433:5432` guna mencegah bentrok (*port collision*) dengan instalasi PostgreSQL lokal di *host* Windows. Selain itu, berkas `pgadmin/servers.json` juga disusun agar antarmuka web pgAdmin dapat meregistrasi *database* `labdb` secara otomatis:

```
prayogi@MSI:~/docker-lab/bab-5$ cat << 'EOF' > compose.yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "127.0.0.1:5433:5432"
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    networks:
      - data-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10
      start_period: 10s
    restart: unless-stopped

  pgadmin:
    image: dpage/pgadmin4:latest
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_DEFAULT_EMAIL}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_DEFAULT_PASSWORD}
    ports:
      - "5050:80"
    volumes:
      - pgadmin-data:/var/lib/pgadmin
      - ./pgadmin/servers.json:/pgadmin4/servers.json:ro
    networks:
      - data-net
    depends_on:
      postgres-db:
        condition: service_healthy
    restart: unless-stopped

networks:
  data-net:

volumes:
  pg-data:
  pgadmin-data:
EOF

prayogi@MSI:~/docker-lab/bab-5$ cat << 'EOF' > pgadmin/servers.json
{
  "Servers": {
    "1": {
      "Name": "PostgreSQL Bab 5",
      "Group": "Laboratorium DevSecOps",
      "Host": "postgres-db",
      "Port": 5432,
      "MaintenanceDB": "labdb",
      "Username": "labuser",
      "SSLMode": "prefer"
    }
  }
}
EOF

```

### 4. Validasi Sintaks dan Pengaktifan Layanan (`Up` & `Healthcheck`)

Konfigurasi divalidasi dengan `docker compose config` untuk memastikan interpolasi variabel `.env` berjalan mulus. Eksekusi `docker compose up -d` kemudian mengunduh *image* yang diperlukan dan menyalakan infrastruktur. Observasi menggunakan `docker compose ps` membuktikan bahwa `postgres-db` sukses melewati *healthcheck* internal (`pg_isready`) dan mencapai status `Up (healthy)`:

```
prayogi@MSI:~/docker-lab/bab-5$ docker compose config
name: bab-5
services:
  pgadmin:
    depends_on:
      postgres-db:
        condition: service_healthy
        required: true
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@pens.ac.id
      PGADMIN_DEFAULT_PASSWORD: admin123
    image: dpage/pgadmin4:latest
    networks:
      data-net: null
    ports:
      - mode: ingress
        target: 80
        published: "5050"
        protocol: tcp
    restart: unless-stopped
    volumes:
      - type: volume
        source: pgadmin-data
        target: /var/lib/pgadmin
        volume: {}
      - type: bind
        source: /home/prayogi/docker-lab/bab-5/pgadmin/servers.json
        target: /pgadmin4/servers.json
        read_only: true
        bind: {}
  postgres-db:
    environment:
      POSTGRES_DB: labdb
      POSTGRES_PASSWORD: labpass123
      POSTGRES_USER: labuser
    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}
      timeout: 5s
      interval: 5s
      retries: 10
...

prayogi@MSI:~/docker-lab/bab-5$ docker compose up -d
failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory
prayogi@MSI:~/docker-lab/bab-5$ sudo service docker start
[sudo: authenticate] Password:
 * Starting Docker: docker                                               [ OK ]
prayogi@MSI:~/docker-lab/bab-5$ docker compose up -d
[+] up 22/22
 ✔ Image dpage/pgadmin4:latest      Pulled                                71.3s
 ✔ Volume bab-5_pgadmin-data        Created                                0.0s
 ✔ Network bab-5_data-net           Created                                0.0s
 ✔ Volume bab-5_pg-data             Created                                0.0s
 ✔ Container bab-5-postgres-db-1    Healthy                                6.2s
 ✔ Container bab-5-pgadmin-1        Started                                5.9s

prayogi@MSI:~/docker-lab/bab-5$ docker compose ps
NAME                  IMAGE                   COMMAND                   SERVICE       CREATED          STATUS                    PORTS
bab-5-pgadmin-1       dpage/pgadmin4:latest   "/entrypoint.sh"          pgadmin       41 seconds ago   Up 35 seconds             443/tcp, 0.0.0.0:5050->80/tcp, [::]:5050->80/tcp
bab-5-postgres-db-1   postgres:16-alpine      "docker-entrypoint.s…"    postgres-db   41 seconds ago   Up 40 seconds (healthy)   127.0.0.1:5433->5432/tcp

```

### 5. Pembuktian Eksekusi Inisialisasi Skema dan Data Mahasiswa

Validasi tahap pertama dieksekusi menggunakan *query* langsung via antarmuka CLI (`docker compose exec -T postgres-db psql...`). Hasil tabel terminal memverifikasi bahwa skema tabel sukses terbentuk dan data mahasiswa **Muhammad Bagas Prayogi (3126640057)** telah tersisipkan pada baris pertama:

```
prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT id, nrp, name, created_at FROM students ORDER BY id;"
 id |    nrp     |          name          |          created_at           
----+------------+------------------------+-------------------------------
  1 | 3126640057 | Muhammad Bagas Prayogi | 2026-10-09 23:40:03.248834+00
  2 | 31230001   | Mahasiswa Satu         | 2026-10-09 23:40:03.248834+00
  3 | 31230002   | Mahasiswa Dua          | 2026-10-09 23:40:03.248834+00
(3 rows)

```

### 6. Pengujian Antarmuka Administrasi Web pgAdmin 4

Layanan GUI pgAdmin 4 diakses via peramban pada `http://localhost:5050`. Berkat berkas `servers.json`, pgAdmin otomatis mendeteksi *database* `labdb` dalam jaringan Docker (`data-net`) di bawah grup **Laboratorium DevSecOps** dengan nama server **PostgreSQL Bab 5**. Akses *database* dan eksekusi *query* visual (`SELECT * FROM public.students ORDER BY id ASC`) berjalan lancar melalui menu navigasi **Object Explorer** $\rightarrow$ **Query Tool** dan menampilkan ketiga data mahasiswa.

### 7. Pembuktian Persistensi Data pada Named Volume (`pg-data`)

Untuk memvalidasi ketahanan penyimpanan *stateful*, sebuah *record* `"Mahasiswa Uji Persistensi"` ditambahkan ke tabel. Infrastruktur kemudian dimusnahkan secara logis melalui perintah destruktif parsial `docker compose down`, lalu dinaikkan kembali dengan `docker compose up -d`. *Query* `psql` mengonfirmasi bahwa seluruh data tetap utuh 100%, membuktikan berkas fisik tersimpan dengan aman pada *Named Volume* di luar usia *container*:

```
prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "INSERT INTO students (nrp, name) VALUES ('3126640099', 'Mahasiswa Uji Persistensi');"
INSERT 0 1
prayogi@MSI:~/docker-lab/bab-5$ docker compose down
[+] down 3/3
 ✔ Container bab-5-pgadmin-1      Removed                                  2.7s
 ✔ Container bab-5-postgres-db-1  Removed                                  0.3s
 ✔ Network bab-5_data-net         Removed                                  0.2s
prayogi@MSI:~/docker-lab/bab-5$ docker compose up -d
[+] up 3/3
 ✔ Network bab-5_data-net         Created                                  0.0s
 ✔ Container bab-5-postgres-db-1  Healthy                                  5.9s
 ✔ Container bab-5-pgadmin-1      Started                                  5.9s
prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  psql -U labuser -d labdb \
  -c "SELECT id, nrp, name FROM students ORDER BY id;"
 id |    nrp     |           name            
----+------------+---------------------------
  1 | 3126640057 | Muhammad Bagas Prayogi
  2 | 31230001   | Mahasiswa Satu
  3 | 31230002   | Mahasiswa Dua
  4 | 3126640099 | Mahasiswa Uji Persistensi
(4 rows)

```

### 8. Pengujian Backup Logis (`pg_dump`) dan Restore Test (`pg_restore`)

Simulasi *Disaster Recovery* dilakukan dengan mengambil cadangan (*backup* logis) menggunakan `pg_dump` berformat kustom (`-Fc`). Berkas cadangan (`labdb_backup.dump`) dipindahkan ke direktori *host* dan dijamin integritasnya menggunakan *hashing* `SHA-256`. Simulasi pemulihan (`pg_restore`) ke dalam *database* buatan `labdb_restore_test` membuktikan bahwa aset data berhasil dipulihkan tanpa distorsi:

```
prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  pg_dump -U labuser -d labdb -Fc -b -v -f /tmp/labdb_backup.dump
pg_dump: last built-in OID is 16383
pg_dump: reading extensions
pg_dump: identifying extension members
pg_dump: reading schemas
pg_dump: reading user-defined tables
...
pg_dump: reading indexes
pg_dump: flagging indexes in partitioned tables
pg_dump: reading extended statistics

prayogi@MSI:~/docker-lab/bab-5$ docker cp $(docker compose ps -q postgres-db):/tmp/labdb_backup.dump ./backup/labdb_backup.dump
Successfully copied 3.44kB (transferred 5.12kB) to /home/prayogi/docker-lab/bab-5/backup/labdb_backup.dump
prayogi@MSI:~/docker-lab/bab-5$ sha256sum ./backup/labdb_backup.dump > ./backup/labdb_backup.dump.sha256
prayogi@MSI:~/docker-lab/bab-5$ ls -lh ./backup/
total 8.0K
-rw-rw-r-- 1 prayogi prayogi 3.4K Oct 10 07:13 labdb_backup.dump
-rw-rw-r-- 1 prayogi prayogi   93 Oct 10 07:13 labdb_backup.dump.sha256
prayogi@MSI:~/docker-lab/bab-5$ cat ./backup/labdb_backup.dump.sha256
1ea45617ba7639ffc915abce9bbdb33bc830e06688b10ae19c3af2c5d711ce25  ./backup/labdb_backup.dump

prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  psql -U labuser -d labdb -c "CREATE DATABASE labdb_restore_test;"
CREATE DATABASE
prayogi@MSI:~/docker-lab/bab-5$ docker cp ./backup/labdb_backup.dump $(docker compose ps -q postgres-db):/tmp/restore.dump
Successfully copied 3.44kB (transferred 5.12kB) to d7058fe5a78e154c8a7562fffc4267e3a9fb72029dc4de492eadb6b1c71a9a8c:/tmp/restore.dump

prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  pg_restore -U labuser -d labdb_restore_test -v /tmp/restore.dump
pg_restore: connecting to database for restore
pg_restore: creating TABLE "public.students"
pg_restore: creating SEQUENCE "public.students_id_seq"
pg_restore: creating SEQUENCE OWNED BY "public.students_id_seq"
pg_restore: creating DEFAULT "public.students id"
pg_restore: processing data for table "public.students"
pg_restore: executing SEQUENCE SET students_id_seq
pg_restore: creating CONSTRAINT "public.students students_nrp_key"
pg_restore: creating CONSTRAINT "public.students students_pkey"
pg_restore: creating INDEX "public.idx_students_name"

prayogi@MSI:~/docker-lab/bab-5$ docker compose exec -T postgres-db \
  psql -U labuser -d labdb_restore_test \
  -c "SELECT id, nrp, name FROM students ORDER BY id;"
 id |    nrp     |           name            
----+------------+---------------------------
  1 | 3126640057 | Muhammad Bagas Prayogi
  2 | 31230001   | Mahasiswa Satu
  3 | 31230002   | Mahasiswa Dua
  4 | 3126640099 | Mahasiswa Uji Persistensi
(4 rows)

```

## BAB 3: ANALISIS TROUBLE DAN PENYELESAIAN

### 1. Analisis Kendala: Daemon Docker Terhenti (`Docker API Connection Failed`)

* **Gejala / Error:**
  Pada saat melakukan inisialisasi tahap awal pengecekan *compose* (`docker compose config`) dan eksekusi layanan (`docker compose up -d`), muncul peringatan *fatal error* dari baris perintah:

  ```
  failed to connect to the docker API at unix:///var/run/docker.sock; check if the path is correct and if the daemon is running: dial unix /var/run/docker.sock: connect: no such file or directory
  
  ```

* **Diagnosis Teknis:**
  Pesan ini secara spesifik menginformasikan bahwa *Command Line Interface* (CLI) Docker pada sistem Ubuntu kehilangan sambungan ke *engine* atau *daemon* utama Docker. Dalam kasus ekosistem Windows Subsystem for Linux (WSL), *daemon* Docker dapat termatikan secara otomatis (*idle suspend*) setelah sistem di-*restart* atau akibat durasi inaktivitas (hibernasi) yang panjang.

* **Problem Solving (Solusi):**
  Langkah penyelesaian dilakukan dengan membangunkan dan menginisialisasi ulang *service* latar belakang (*daemon*) secara manual dengan izin administrator (*superuser*). Perintah `sudo service docker start` dieksekusi untuk me-*restart* soket Docker. Setelah *service* berhasil mengirim pesan `* Starting Docker: docker [ OK ]`, keseluruhan perintah *compose* dapat berjalan normal kembali tanpa hambatan.

## CHECKLIST PASS

* [x] `docker compose config` tidak menghasilkan galat.

* [x] PostgreSQL berstatus `healthy`.

* [x] Tabel `students` dan data awal tersedia.

* [x] pgAdmin dapat terhubung menggunakan *hostname* `postgres-db`.

* [x] Data tetap tersedia setelah `docker compose down` dan `up`.

* [x] *Backup dump* berukuran lebih dari nol.

* [x] *Checksum* *backup* valid.

* [x] *Restore* berhasil pada *database* `labdb_restore_test`.

* [x] Jumlah dan isi *record* hasil *restore* sesuai *database* sumber.

* [x] *Credential* dan *dump* tidak masuk repositori Git.

> **NB (Pernyataan Penggunaan AI):** Dalam pengerjaan laporan praktikum ini, saya memanfaatkan teknologi *Artificial Intelligence* (AI) generatif (sebesar ~15%–20%) khusus untuk penyempurnaan laporan. Pemanfaatan ini difokuskan pada:
> 1. **Penyesuaian Diksi dan Gaya Bahasa:** Membantu menyusun kalimat laporan agar lebih terstruktur, akademis, dan mudah dipahami, tanpa mengubah substansi teknis dari eksekusi yang saya lakukan sendiri.
> 2. **Validasi Komando (*Command Validation*):** Sebagai sarana pengecekan lapis kedua (*second-checker*) untuk memvalidasi apakah urutan *command* CLI (terutama *query* Docker dan PostgreSQL) yang saya jalankan di WSL sudah tepat dan sesuai dengan *best practice* (contoh: konfirmasi format koneksi `.env` pada *compose*). Seluruh pengerjaan praktikum di terminal dieksekusi secara mandiri.