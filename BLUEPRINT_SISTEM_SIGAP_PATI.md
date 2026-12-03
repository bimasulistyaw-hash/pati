# BLUEPRINT SISTEM: SIGAP PATI (Manajemen Panca Tertib)
**Hasil Penyelarasan Wawancara Owner Aplikasi — Satpol PP Kota Yogyakarta**

Dokumen ini merupakan **Blueprint Teknis & Alur Bisnis Final** hasil wawancara dengan pemilik proses bisnis (*App Owner*) Satpol PP Kota Yogyakarta, sekaligus menyelaraskan perubahan alur dari prototipe awal.

---

## 1. Perubahan Alur Utama (Prototipe Awal vs. Hasil Interview)

Beberapa alur dari prototipe awal berubah signifikan agar sesuai kondisi kerja riil di lapangan:

| Aspek | Prototipe Awal | Hasil Interview Owner (Acuan Pembangunan) |
| :--- | :--- | :--- |
| **Pembuat Jadwal** | Pelaksana/Anggota input jadwal sendiri | **Top-Down oleh Koordinator** (membuat jadwal & mem-plot ke masing-masing anggota) |
| **Struktur Tim & Jadwal** | Belum ada aturan ketat penguncian anggota | **Dikelola oleh Penilai**. Tim **tidak boleh double anggota & tidak boleh double koordinator**. Ketentuan jadwal: **1 Koordinator + 3 Anggota** |
| **Pengecualian Jadwal** | Semua kegiatan wajib dijadwalkan | **Sambang Kampung** tidak perlu jadwal kegiatan (Anggota bisa langsung input) |
| **Manajemen Kegiatan** | Jenis kegiatan statis | **Manajemen Form Dinamis**: Jenis Kegiatan -> Nama Kegiatan -> Plotting per Anggota |
| **Aktor & Akun** | 1 Admin, 5 KHK, 17 Pelaksana (login lokal) | **3 Penilai**, **5 Koordinator** (*JSS-have*), **16 Pelaksana/Anggota** (*JSS-have*) — integrasi SSO JSS |
| **Penilaian & Target** | 1 Admin memberi skor rahasia | **3 Orang Penilai** mengatur **Aturan Target**, menilai, dan memantau **Performa per Anggota** |

---

## 2. Aktor, Jumlah Personel, & Matriks Kewenangan (RBAC)

Seluruh Koordinator dan Anggota telah memiliki akun **Jogja Smart Service (`JSS-have`)**, sehingga autentikasi utama diarahkan menggunakan **SSO JSS** (atau *token mapping* akun JSS).

| Peran | Jumlah | Sumber Akun | Tanggung Jawab Utama |
| :--- | :---: | :--- | :--- |
| **Penilai** *(sekaligus Admin Manajemen Tim & Target)* | 3 Orang | SSO JSS / Admin Pemkot | 1. Manajemen Tim (plotting Koordinator & Anggota dengan validasi anti-double)<br>2. Manajemen Master Kegiatan & Manajemen Form (Jenis -> Nama Kegiatan)<br>3. Manajemen Profil Kampung & Kode Wilayah<br>4. Mengatur **Aturan Target** & menilai laporan<br>5. Memantau **Performa per Anggota** |
| **Koordinator** *(Verifikator)* | 5 Orang | JSS (`JSS-have`) | 1. Membuat **Jadwal Kegiatan** (`1 Koordinator + 3 Anggota`)<br>2. Melakukan **Plotting Kegiatan ke Anggota** timnya agar tiap anggota mendapat target/inputan masing-masing<br>3. Melakukan **Verifikasi inputan KHK** bawahan (ACC / Kembalikan Revisi)<br>4. Memantau capaian tim sendiri |
| **Anggota / Pelaksana (PHK)** *(Operator Input)* | 16 Orang | JSS (`JSS-have`) | 1. Melihat jadwal & daftar plotting tugas dari Koordinatornya<br>2. Melakukan **Input KHK / Laporan** sesuai plotting (dan input langsung untuk **Sambang Kampung** tanpa jadwal)<br>3. Mengunggah **Bukti Foto** yang tervalidasi sistem<br>4. Memperbaiki inputan jika direvisi Koordinator |

> **Catatan Glosarium:** Di wawancara, istilah **KHK** dipakai untuk menyebut **lembar inputan/kegiatan lapangan milik Anggota** sesuai plotting (selain sebutan Koordinator di dokumen awal). Pada sistem produksi, sebaiknya diberi label yang jelas di UI: peran disebut **Koordinator** dan **Anggota (PHK)**, sedangkan form inputan anggota disebut **Input Kegiatan / KHK**.

---

## 3. Alur Bisnis End-to-End

```mermaid
flowchart TD
    subgraph S1["1. SETUP & MASTER (Oleh 3 Penilai)"]
        P1["Manajemen Tim: 1 Koordinator + Anggota (Anti-Double)"]
        P2["Manajemen Profil Kampung & Wilayah (Kec/Kel/Kampung)"]
        P3["Manajemen Form: Jenis Kegiatan -> Nama Kegiatan"]
        P4["Aturan Target & Bobot Performa per Anggota"]
    end

    subgraph S2["2. PENJADWALAN & PLOTTING (Oleh 5 Koordinator)"]
        K1["Buat Jadwal: Tanggal-Bulan, Koordinator, Ref Kegiatan, Kode Kec/Kel/Kampung"]
        K2["Pilih Tim Jadwal: 1 Koordinator + 3 Anggota"]
        K3["Plotting Tugas per Anggota (Goal: Tiap Anggota Dapat Input KHK)"]
        K1 --> K2 --> K3
    end

    subgraph S3["3. EKSEKUSI LAPANGAN (Oleh 16 Anggota)"]
        A1{"Jenis Kegiatan?"}
        A2["Sesuai Plotting Jadwal dari Koordinator"]
        A3["Sambang Kampung (Tanpa Jadwal)"]
        A4["Input Form KHK + Validasi Bukti Foto"]
        A1 -->|"Terjadwal"| A2 --> A4
        A1 -->|"Sambang Kampung"| A3 --> A4
    end

    subgraph S4["4. VERIFIKASI & PENILAIAN"]
        V1["Koordinator Verifikasi Inputan Bawahan"]
        V2{"ACC / Revisi?"}
        V3["Revisi: Kembali ke Anggota"]
        V4["ACC: Terkunci & Masuk Antrean Penilai"]
        V5["3 Penilai: Evaluasi & Hitung Performa vs Target per Anggota"]
        V1 --> V2
        V2 -->|"Revisi"| V3 --> A4
        V2 -->|"ACC"| V4 --> V5
    end

    S1 --> S2
    K3 --> A1
    A4 --> V1
```

---

## 4. Aturan Bisnis & Logika Validasi Wajib (*Business Rules*)

### A. Aturan Manajemen Tim (Anti-Double)
1. **Unique Coordinator Rule**: Satu orang **Koordinator** hanya boleh memimpin maksimal **1 tim aktif**.
2. **Unique Member Rule**: Satu orang **Anggota (PHK)** hanya boleh terdaftar pada **1 tim aktif** (tidak boleh muncul di 2 tim berbeda secara bersamaan).
3. **Disjoint Role Rule**: Seseorang yang terdaftar sebagai **Koordinator** tidak dapat sekaligus didaftarkan sebagai **Anggota** pada tim lain.
4. **Database Enforcement**: Wajib dikunci di level database menggunakan *unique constraint* pada tabel `team_members(user_id)` untuk status aktif, bukan hanya validasi di UI.

### B. Aturan Jadwal & Plotting Kegiatan
1. **Komposisi Jadwal**: Setiap jadwal kegiatan terdiri dari **1 Koordinator** + **3 Anggota** *(validasi maksimal/tepat 3 anggota per jadwal sesuai ketentuan)*.
2. **Atribut Wajib Jadwal**:
   - `Periode`: Tanggal & Bulan pelaksanaan
   - `Koordinator`: Otomatis/terkait dengan Koordinator pembuat jadwal
   - `Referensi Kegiatan`: Mengacu pada master **Jenis Kegiatan -> Nama Kegiatan**
   - `Lokasi Rujukan`: `Kode Kecamatan` (Kemantren) -> `Kode Kelurahan` -> `Kode Kampung` *(berjenjang/cascading dropdown dari Master Profil Kampung)*
3. **Plotting per Anggota**:
   - Setelah memilih kegiatan dan 3 anggota pada jadwal, Koordinator mem-**plot** tugas masing-masing anggota (*assignment item*).
   - Tujuannya: setiap anggota yang di-plot memiliki slot **Input KHK** tersendiri yang muncul di dashboard pribadinya, sehingga kontribusi dan capaian tiap anggota terukur terpisah.

### C. Pengecualian Khusus: Sambang Kampung
1. Kegiatan bertipe/berjenis **Sambang Kampung** (`is_requires_schedule = false`) **tidak memerlukan jadwal** dari Koordinator.
2. Anggota dapat langsung menekan tombol **Input Sambang Kampung**, memilih `Kode Kecamatan -> Kelurahan -> Kampung`, mengisi form KHK, dan mengunggah foto bukti.
3. Hasil inputan tetap masuk ke daftar verifikasi **Koordinator timnya masing-masing** sebelum dihitung ke performa.

### D. Aturan Input KHK & Validasi Bukti Foto
1. **Form Mengikuti Plotting**: Field form yang diisi Anggota menyesuaikan konfigurasi form dari **Jenis Kegiatan -> Nama Kegiatan** yang di-plot.
2. **Validasi Bukti Foto (Wajib)**:
   - Setiap inputan KHK wajib melampirkan minimal 1 foto (maks. sesuai konfigurasi, misal 4 foto).
   - Validasi teknis di sistem: format gambar valid (`JPG/PNG/WebP`), batas ukuran file (kompresi otomatis di frontend/backend), serta opsi **validasi EXIF / Geotag & Timestamp** (menandai apakah foto diambil di sekitar koordinat kampung dan tanggal kegiatan yang sesuai).
3. **Locking Pasca-ACC**: Setelah Koordinator menekan **ACC**, data inputan Anggota terkunci (*read-only*) agar tidak diubah sepihak sebelum dinilai oleh 3 Penilai.

### E. Aturan Target & Performa per Anggota
1. **Manajemen Aturan Target (oleh Penilai)**:
   - Penilai dapat menetapkan target per periode (bulanan), misalnya: jumlah minimal inputan KHK per jenis kegiatan, cakupan kampung, atau bobot nilai kualitas.
2. **Kalkulasi Performa per Anggota**:
   - Hanya inputan berstatus **ACC Koordinator** (dan/atau sudah dinilai **Penilai**) yang dihitung sebagai capaian sah (*valid achievement*).
   - Perbandingan: `Realisasi per Anggota / Target Periode` + `Skor Kualitas dari Penilai`.

---

## 5. Arsitektur Data (ERD Konseptual)

Berikut rancangan entitas relasional yang mengakomodasi manajemen tim anti-double, form dinamis, jadwal + plotting per anggota, Sambang Kampung tanpa jadwal, serta target & penilaian:

```mermaid
erDiagram
    USERS ||--o| TEAM_MEMBERS : "1 user max 1 tim aktif"
    TEAMS ||--|{ TEAM_MEMBERS : "1 Koordinator + N Anggota"
    TEAMS {
        uuid id PK
        string nama_tim
        uuid koordinator_id FK
        boolean is_active
    }
    TEAM_MEMBERS {
        uuid id PK
        uuid team_id FK
        uuid user_id FK "UNIQUE active"
        enum role_in_team "KOORDINATOR | ANGGOTA"
    }

    KECAMATAN ||--|{ KELURAHAN : "memiliki"
    KELURAHAN ||--|{ KAMPUNG : "memiliki"
    KAMPUNG ||--|| PROFIL_KAMPUNG : "memiliki profil"
    KAMPUNG {
        string kode_kampung PK
        string kode_kelurahan FK
        string nama_kampung
        decimal lat
        decimal lng
    }

    JENIS_KEGIATAN ||--|{ NAMA_KEGIATAN : "memiliki"
    NAMA_KEGIATAN ||--o{ FORM_FIELDS : "manajemen form"
    JENIS_KEGIATAN {
        uuid id PK
        string kode_jenis
        string nama_jenis
        boolean butuh_jadwal "false utk Sambang Kampung"
    }

    JADWAL ||--|{ JADWAL_PLOTTING : "1 Koordinator + 3 Anggota"
    JADWAL {
        uuid id PK
        date tanggal
        int bulan
        int tahun
        uuid koordinator_id FK
        uuid nama_kegiatan_id FK
        string kode_kecamatan FK
        string kode_kelurahan FK
        string kode_kampung FK
    }
    JADWAL_PLOTTING {
        uuid id PK
        uuid jadwal_id FK
        uuid anggota_id FK
        string deskripsi_tugas
        enum status_tugas "PENDING | SUBMITTED | REVISI | ACC"
    }

    JADWAL_PLOTTING ||--o| LAPORAN_KHK : "0..1 (null jika Sambang Kampung)"
    LAPORAN_KHK ||--|{ LAPORAN_FOTO : "bukti foto tervalidasi"
    LAPORAN_KHK ||--o{ PENILAIAN : "dinilai oleh 3 Penilai"
    LAPORAN_KHK {
        uuid id PK
        uuid plotting_id FK "NULLABLE"
        uuid anggota_id FK
        uuid nama_kegiatan_id FK
        string kode_kampung FK
        jsonb data_isian_form
        enum status_verifikasi "MENUNGGU | REVISI | ACC"
        text catatan_koordinator
    }
```

---

## 6. Rancangan Struktur Menu / Modul per Aktor

### 1. Menu **Penilai** (3 Orang)
- **Dashboard Performa**: Ringkasan capaian 16 Anggota & 5 Tim Koordinator terhadap target.
- **Manajemen Tim**: Buat/edit tim, validasi otomatis anti-double anggota & koordinator.
- **Manajemen Kegiatan & Form**: CRUD Jenis Kegiatan (termasuk flag *Butuh Jadwal / Tanpa Jadwal*), Nama Kegiatan, dan penyusun *field* form dinamis.
- **Manajemen Profil Kampung**: Master `Kode Kecamatan`, `Kode Kelurahan`, `Kode Kampung`, beserta data profil kampung.
- **Aturan Target**: Pengaturan target bulanan dan bobot performa per anggota.
- **Penilaian Laporan & Rekap**: Menilai laporan yang sudah di-ACC Koordinator dan melihat rapor performa per anggota + ekspor PDF/Excel.

### 2. Menu **Koordinator** (5 Orang)
- **Dashboard Tim**: Pantauan tugas anggota, antrean verifikasi, dan progres target tim.
- **Jadwal & Plotting Kegiatan**: Form pembuatan jadwal (`Tanggal-Bulan`, `Ref Kegiatan`, `Kode Kec/Kel/Kampung`) + pemilihan `3 Anggota` + plotting tugas per anggota.
- **Verifikasi Inputan Anggota**: Daftar inputan KHK (baik dari plotting jadwal maupun Sambang Kampung) untuk di-ACC atau dikembalikan (revisi + catatan).
- **Profil Kampung**: Akses lihat profil kampung wilayah dampingan.

### 3. Menu **Anggota / Pelaksana** (16 Orang)
- **Tugas & Jadwal Saya**: Daftar plotting kegiatan dari Koordinator yang harus dieksekusi (`Status: Belum Input / Revisi / Menunggu Verifikasi / ACC`).
- **Input Sambang Kampung**: Jalur input cepat tanpa jadwal.
- **Form Input KHK & Upload Foto**: Mengisi form dinamis sesuai jenis/nama kegiatan + unggah bukti foto tervalidasi.
- **Performa Saya**: Melihat progres realisasi pribadi terhadap aturan target bulanan.

---

## 7. Poin Konfirmasi Terakhir ke Owner (Sebelum Coding)

Ada 4 hal detail hasil interview yang perlu dikunci singkat dengan *Owner* sebelum masuk ke penulisan kode dan migrasi database:

1. **Komposisi 5 Koordinator vs 16 Anggota (`5 x 3 = 15` vs `16`)**:  
   Ketentuan `1 Koordinator + 3 Anggota` menghasilkan 15 anggota untuk 5 Koordinator. Sisa **1 anggota** (anggota ke-16) posisinya bagaimana? Apakah ada **1 tim yang beranggotakan 4 orang** (sementara saat membuat *jadwal kegiatan* maksimal memilih 3 anggota), atau 1 anggota bersifat *cadangan/lintas tim*?
2. **Mekanisme Kerja 3 Orang Penilai**:  
   Apakah setiap laporan KHK yang sudah di-ACC Koordinator dinilai oleh **salah satu Penilai** (dibagi per tim/wilayah), atau **ketiga Penilai wajib memberi nilai** lalu skor akhirnya diambil dari **rata-rata ketiga Penilai**?
3. **Kebijakan Validasi Bukti Foto**:  
   Apakah validasi foto cukup memeriksa keberadaan foto + format/ukuran, atau mewajibkan **kamera langsung (bukan dari galeri)** beserta **koordinat GPS (geotag)** agar sesuai dengan Kode Kampung yang dipilih?
4. **Cakupan Sekolah Dampingan & Pokir/APBD**:  
   Pada wawancara baru ini fokus utama adalah *Profil Kampung, Sambang Kampung, Plotting Jadwal, dan Performa Anggota*. Apakah modul **30 Sekolah Dampingan**, **Peta Risiko**, serta **Pokir/Musrenbang/APBD** dari dokumen surat awal tetap dibangun di Fase 2 atau ditangguhkan terlebih dahulu?
