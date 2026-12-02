# Bahan Rapat Analisis & Usulan Konsep: Aplikasi SIGAP PATI (Manajemen Panca Tertib)

**Konteks:** Persiapan rapat koordinasi pengembangan dan integrasi aplikasi operasional **SIGAP PATI / Manajemen Panca Tertib** (Satpol PP Kota Yogyakarta) dengan **Jogja Smart Service (JSS)** bersama Dinas Komunikasi, Informatika dan Persandian (Diskominfosan) Kota Yogyakarta.  
**Dokumen Rujukan:**
1. Surat Resmi Satpol PP Kota Yogyakarta No. `400.13.52.1/1158` tanggal 25 November 2026 (`2026_11_25_11_46_36_2_365585963.pdf`)
2. Deck Gambaran Sistem & Catatan Pengembang (`2026_11_25_07_24_21_175696382.pdf`)
3. Deck Tampilan Antarmuka Prototype (`2026_11_25_07_24_21_480754695.pdf`)

---

## 1. Temuan Awal Analis (Celah & Inkonsistensi Dokumen)

Sebelum masuk ke pengembangan produksi, temuan berikut perlu dikonfirmasi karena berpotensi menimbulkan perbedaan persepsi antara tim bisnis (Satpol PP) dan tim pengembang (Diskominfosan):

| No | Area Temuan | Deskripsi Celah / Inkonsistensi di Dokumen | Dampak Jika Tidak Diklarifikasi |
| :-: | :--- | :--- | :--- |
| 1 | **Penamaan Aplikasi & Istilah** | Surat resmi menyebut **SIGAP PATI** dan **Rumija** (*Ruang Milik Jalan*), sedangkan deck & UI prototipe menyebut **Manajemen Panca Tertib (PT)** dan **Damija** (*Daerah Milik Jalan*). | Ketidaksamaan label di UI, URL/domain, dokumen resmi, dan integrasi JSS. |
| 2 | **Jumlah Personel Pelaksana** | Surat resmi menyebut **16 PHK**, sedangkan deck gambaran sistem, beranda publik, login, dan tabel kinerja menyebut **17 Pelaksana / Duta**. | Ketidakcocokan data master user awal saat migrasi. |
| 3 | **Skor Risiko dari Teks Bebas** | Form laporan Bagian IV di UI berupa **teks bebas**, tetapi Peta Risiko menghitung angka `Temuan laporan 6 bulan terakhir (maks. 3 per kategori)`. | Mesin tidak bisa menghitung skor temuan secara otomatis dan objektif tanpa input terstruktur. |
| 4 | **Cakupan 30 Sekolah Dampingan** | Ada 169 kampung & 30 sekolah dampingan, tetapi modul Peta Risiko & tabel risiko di prototipe hanya berbasis **Kampung Dampingan** (14 titik kemantren). | Risiko gangguan di 30 sekolah dampingan tidak terpantau di peta/tabel risiko. |
| 5 | **Kewenangan Edit KHK vs Skor Rahasia** | KHK boleh **mengubah isi laporan Pelaksana sebelum ACC**, lalu Admin memberi skor rahasia (0–100) untuk rapor kinerja Pelaksana. | Berisiko menimbulkan sengketa akuntabilitas nilai jika tidak ada pembatasan atau riwayat revisi (*audit trail*). |
| 6 | **Perhitungan Kerja Tim pada Kinerja** | Form laporan memiliki field **II Personil Tim** (bisa lebih dari 1 nama), namun rumus kinerja mengukur kinerja individu per pelaksana. | Tidak jelas apakah skor, cakupan lokasi, dan produktivitas diberikan ke seluruh anggota tim atau pembuat jadwal saja. |
| 7 | **Dua Pintu Input Dana APBD** | Pelaksana dapat mengisi **Sumber & Jumlah Dana Kegiatan (opsional)** di form laporan, sementara KHK juga memiliki menu khusus **Kegiatan Dana APBD**. | Rawan duplikasi pencatatan dan selisih rekap anggaran. |
| 8 | **Kelengkapan Spesifikasi Form & Bug Prototipe** | Rincian **Laporan Bagian IV.B–VIII** dan **Profil Bagian A–J** belum terlampir; tampilan kalender prototipe Maret 2026 memunculkan sel tanggal `31–34`. | Tim pengembang belum bisa memetakan skema database final secara utuh. |

---

## 2. Daftar Pertanyaan untuk Rapat

Gunakan daftar cek di bawah ini sesuai pihak yang hadir dalam rapat.

### A. Rapat Kebijakan & Bisnis (Pimpinan / Struktural Satpol PP)

- [ ] **A1. Penamaan Resmi & Terminologi**  
  Nama resmi aplikasi yang akan dipakai pada versi produksi adalah **SIGAP PATI** atau **Manajemen Panca Tertib**? Istilah baku untuk aspek pertama yang dipakai di sistem dan laporan PDF adalah **Rumija** (*Ruang Milik Jalan*) atau **Damija** (*Daerah Milik Jalan*)?
- [ ] **A2. Validasi Jumlah Personel & Struktur Tim**  
  Jumlah riil pelaksana saat ini apakah **16 PHK** (sesuai surat) atau **17 Pelaksana/Duta** (sesuai prototipe)? Apakah seluruh 5 KHK dan 16/17 PHK berstatus ASN atau ada tenaga pendukung/non-ASN?
- [ ] **A3. Kewenangan Edit oleh KHK & Akuntabilitas Nilai**  
  Apakah KHK tetap diberi hak mengedit langsung isi laporan Pelaksana sebelum ACC, atau sebaiknya KHK hanya memberi catatan revisi agar penilaian kinerja Pelaksana tetap murni? Jika tetap boleh edit, apakah wajib mencatat riwayat perubahan (*siapa mengubah bagian mana*)?
- [ ] **A4. Alur Penilaian Admin (Jika Laporan Bermasalah)**  
  Pada panel Penilaian Admin terdapat pilihan `Status Penilaian`. Selain `Disetujui`, status apa lagi yang dibutuhkan? Apakah Admin dapat menolak/mengembalikan laporan yang sudah di-ACC KHK untuk diperbaiki kembali?
- [ ] **A5. Aturan Kredit Kinerja untuk Kegiatan Tim**  
  Jika satu jadwal/laporan dikerjakan bersama oleh 2–3 Pelaksana (diisi pada bagian *Personil Tim*), apakah nilai kualitas laporan, cakupan lokasi, dan jumlah laporan dihitung untuk **semua personil tim** atau **hanya penanggung jawab utama**?
- [ ] **A6. Detail Aturan Hitung Kinerja & Threshold**  
  - Status laporan apa yang dihitung sebagai `Produktivitas`: baru *submit*, sudah `ACC KHK`, atau sudah `Disetujui Admin`?  
  - Bagaimana pembulatan rumus `target (lokasi x 30%)` (dibulatkan ke atas, ke bawah, atau terdekat)?  
  - Pada warna total nilai (*hijau > 85, emas > 70, merah di bawahnya*), nilai pas `85` masuk hijau atau emas, dan nilai pas `70` masuk emas atau merah?
- [ ] **A7. Snapshot Historis saat Mutasi Personel**  
  Jika terjadi rotasi/mutasi PHK antar-KHK atau perubahan lokasi dampingan di tengah tahun, apakah riwayat laporan dan skor kinerja bulan-bulan sebelumnya wajib tetap terkunci atas nama pejabat/tim saat kegiatan berlangsung?
- [ ] **A8. Batasan Keterbukaan Informasi Publik**  
  Selain statistik agregat di Beranda Publik (`169 kampung, 30 sekolah, 5 KHK, 17 pelaksana`) dan deskripsi gerakan, informasi apa lagi yang boleh ditampilkan ke publik/warga di JSS? (Apakah Peta Risiko kampung boleh dibuka ke publik atau khusus internal?)

---

### B. Rapat Pendalaman Fungsional & Data (Admin Operasional, KHK, & Perwakilan PHK)

- [ ] **B1. Rincian Lengkap 8 Bagian Laporan & Profil A–J**  
  Bagaimana daftar lengkap field, tipe input (teks/angka/pilihan/tanggal), dan aturan wajib-isi untuk **Laporan Bagian I–VIII** serta **Profil Kampung/Sekolah Bagian A–J**?
- [ ] **B2. Mekanisme Penentuan "Temuan Laporan"**  
  Bagaimana cara pelaksana menginput temuan di lapangan agar sistem dapat menghitung `Temuan laporan 6 bulan terakhir (maks. 3 per kategori)` secara otomatis? Apakah diperlukan status terstruktur per 5 aspek Panca Tertib di dalam form laporan?
- [ ] **B3. Perlakuan terhadap 30 Sekolah Dampingan**  
  Apakah **30 Sekolah Dampingan** menggunakan formulir Profil A–J yang sama dengan kampung? Apakah sekolah juga perlu masuk perhitungan **Peta Risiko Gangguan** atau dibuatkan tab/indeks risiko tersendiri?
- [ ] **B4. Alur Data Pokir/Musrenbang & Dana APBD**  
  Bagaimana keterkaitan antara `Usulan Pokir/Musrenbang`, `Kegiatan Dana APBD` (input KHK), dan `Sumber & Jumlah Dana Kegiatan` (input opsional di form laporan Pelaksana)? Mana yang menjadi sumber kebenaran (*single source of truth*) agar nominal dana tidak terhitung ganda?
- [ ] **B5. Validasi KAK & Foto Dokumentasi**  
  - Apakah unggah KAK (PDF/Word/gambar maks. 2 MB) bersifat **wajib** saat membuat jadwal atau hanya untuk jenis kegiatan tertentu?  
  - Apakah maksimal 4 foto dokumentasi perlu validasi metadata **geotag (koordinat GPS) & timestamp** dari lokasi, atau bebas unggah dari galeri?
- [ ] **B6. Skema Peta Geografis**  
  Apakah peta risiko cukup menampilkan **14 titik koordinat Kemantren** (rata-rata kampung) seperti di prototipe, atau ke depan membutuhkan titik koordinat/polygon spesifik untuk **169 Kampung** dan **30 Sekolah**?
- [ ] **B7. Kebutuhan Notifikasi (Ikon Lonceng)**  
  Pada prototipe terdapat ikon lonceng notifikasi di pojok kanan atas. Peristiwa apa saja yang harus memicu notifikasi (misal: laporan dikembalikan KHK, ada laporan menunggu ACC, jadwal bentrok, pengingat laporan belum diisi) dan perlukah diteruskan ke notifikasi JSS / WhatsApp?

---

### C. Rapat Teknis & Integrasi JSS (Tim Pengembang & Tim JSS Diskominfosan)

- [ ] **C1. Mekanisme Otentikasi / SSO JSS**  
  Protokol apa yang digunakan oleh JSS untuk autentikasi (OAuth2 / OpenID Connect / Keycloak / API internal)? Bagaimana penanganan akun jika terdapat pelaksana yang belum memiliki akun SSO JSS/NIP?
- [ ] **C2. Integrasi Tindak Lanjut Aduan Masyarakat JSS**  
  - Apakah tersedia API/webhook dari sistem aduan JSS untuk menarik tiket aduan yang didisposisikan ke Satpol PP (khususnya aspek Panca Tertib)?  
  - Apakah setelah laporan tindak lanjut di-ACC KHK di SIGAP PATI, sistem harus melakukan **update status kembali ke JSS** (*two-way sync*) beserta ringkasan/foto tindak lanjut?
- [ ] **C3. Data Rujukan Wilayah & Master Sekolah**  
  Apakah Diskominfosan / Satu Data Kota Yogyakarta menyediakan API master wilayah baku (Kemantren, Kelurahan, Kampung, koordinat peta/GeoJSON) serta data referensi sekolah agar tidak dikelola manual?
- [ ] **C4. Penyajian Informasi Publik di JSS**  
  Bagaimana skema integrasi informasi publik ke JSS: apakah melalui widget/API JSON ke aplikasi JSS, atau menanamkan halaman Beranda Publik (*webview/iframe*)?
- [ ] **C5. Kebutuhan Infrastruktur, Penyimpanan, & Keamanan**  
  - Berapa estimasi kapasitas *object storage* yang disediakan untuk file KAK dan foto dokumentasi per tahun?  
  - Apakah seluruh API yang mengembalikan data laporan ke peran KHK dan Pelaksana wajib menyaring (*strip*) field `skor_analisis` dan `skor_dokumentasi` di sisi server (bukan sekadar disembunyikan di frontend)?  
  - Apakah aplikasi wajib melewati uji kerentanan (*Vulnerability Assessment / Pentest*) dari Diskominfosan sebelum rilis produksi?
- [ ] **C6. Rencana Migrasi Data Awal**  
  Apakah data awal 169 kampung, 30 sekolah, daftar user, dan profil awal sudah tersedia dalam format Excel/CSV untuk dibuatkan skrip impor saat *go-live*?

---

## 3. Konsep yang Perlu Diusulkan di Rapat

Untuk membawa aplikasi dari level prototipe menjadi sistem operasional pemerintah daerah yang andal, berikut **5 konsep utama** yang direkomendasikan untuk diusulkan:

### Konsep 1: Integrasi 2-Arah (*Closed-Loop*) dengan JSS
Jangan memposisikan integrasi JSS hanya sebatas login (SSO). Usulkan alur *closed-loop* agar tidak ada input berulang oleh petugas:

```mermaid
flowchart LR
    A["Aduan Warga di JSS"] -->|"Pull / Webhook API"| B["Antrean Aduan SIGAP PATI"]
    B -->|"KHK / PHK Jadwalkan"| C["Jadwal & Laporan Tindak Lanjut"]
    C -->|"Verifikasi ACC KHK"| D["Status Selesai + Bukti Foto"]
    D -->|"Sync Status ke JSS"| A
    D -->|"Hitung Otomatis 3 Bln Terakhir"| E["Peta Risiko Gangguan"]
```

- **Manfaat**: Aduan warga di JSS langsung menjadi dasar penjadwalan lapangan, tiket di JSS otomatis tertutup setelah di-ACC KHK, dan angka `Aduan 3 bulan terakhir` di Peta Risiko terisi akurat tanpa entri manual.

---

### Konsep 2: Strukturisasi Data "Temuan Lapangan" & *Drill-Down* Risiko
- **Pemisahan Narasi & Indikator**: Di dalam form laporan (Bagian IV), tambahkan pilihan status temuan terstruktur per 5 aspek (misal: *Tertib / Perlu Pembinaan / Ada Temuan Pelanggaran*) berdampingan dengan kolom narasi deskriptif.
- **Auditabilitas Angka Risiko (*Drill-Down*)**: Saat Admin atau KHK mengklik skor risiko suatu kampung di Peta/Tabel Risiko, sistem menampilkan rincian sumber angkanya (skor profil + daftar laporan 6 bulan terakhir yang memiliki temuan + daftar tiket aduan 3 bulan terakhir).
- **Inklusi Sekolah Dampingan**: Tambahkan tab/layer khusus **Risiko Sekolah Dampingan** agar 30 sekolah terpantau setara dengan 169 kampung.

---

### Konsep 3: *Snapshot* Organisasi & *Immutable Audit Trail*
- **Snapshot Transaksi**: Setiap entitas `jadwal` dan `laporan` menyimpan salinan referensi (`phk_id`, `khk_id`, `lokasi_id`, dan tim saat itu) sebagai *snapshot historis*. Dengan begitu, mutasi personil atau penataan ulang wilayah dampingan di masa depan tidak akan mengacaukan statistik kinerja bulan-bulan sebelumnya.
- **Jejak Audit (*Audit Log*)**: Catat setiap kejadian kritis beserta *timestamp*, aktor, dan nilai sebelum–sesudah:
  - Perubahan isi laporan (khususnya bila KHK mengedit sebelum ACC).
  - Perubahan status verifikasi (`Menunggu -> Revisi -> Menunggu -> ACC`).
  - Pemberian atau perubahan skor rahasia dan bobot kinerja oleh Admin.

---

### Konsep 4: Pengalaman Lapangan *Mobile-First* & Deteksi Bentrok Jadwal
- **Antarmuka Responsif / PWA + *Auto-Save Draft***: Karena PHK menyusun laporan dari lokasi kampung/sekolah dengan kondisi sinyal seluler beragam, antarmuka wajib *mobile-friendly* dan menyimpan draf otomatis (*auto-save*) agar isian laporan 8 bagian tidak hilang.
- **Validasi Lapangan pada Foto**: Sediakan opsi kompresi otomatis di sisi klien sebelum unggah serta pencatatan metadata waktu & lokasi (*geotag*) bila diizinkan perangkat.
- **Deteksi Bentrok Jadwal (*Conflict Warning*)**: Saat Pelaksana atau KHK membuat jadwal pada tanggal, jam, dan lokasi yang sama dengan jadwal tim lain yang sudah terdaftar, sistem memberi peringatan instan (menjawab langsung masalah bentrok jadwal di surat resmi).

---

### Konsep 5: Peta Jalan Implementasi Bertahap (*Phased Rollout*)
Alih-alih menunggu seluruh integrasi lintas instansi rampung sebelum dipakai, usulkan pola rilis bertahap agar Satpol PP segera mendapatkan manfaat operasional:

| Fase | Fokus Rilis | Ruang Lingkup Utama | Output / Dampak Langsung |
| :-: | :--- | :--- | :--- |
| **Fase 1** | **Core Operasional & Keamanan** | Arsitektur backend/database relasional, RBAC aman (isolasi skor rahasia di API), Master Data, Kalender & Jadwal (+ deteksi bentrok), Laporan 8 Bagian, Verifikasi KHK, Penilaian Admin, Rekap Ekspor PDF/CSV. | Menggantikan grup pesan singkat & spreadsheet terpisah secara penuh. |
| **Fase 2** | **Profil, Peta Risiko, Kinerja & APBD** | Formulir Profil A–J lengkap, Strukturisasi Temuan, Peta Risiko Geografis (Kampung & Sekolah), Penilaian Kinerja otomatis, Modul Pokir/Musrenbang & Dana APBD (1 pintu). | Pemetaan kerawanan wilayah & evaluasi kinerja bulanan berjalan otomatis. |
| **Fase 3** | **Integrasi Penuh JSS & Stabilisasi** | SSO JSS, sinkronisasi aduan masyarakat JSS 2-arah, publikasi statistik ke beranda publik JSS, migrasi data awal, pelatihan user, dan masa stabilisasi. | Terhubung penuh ke ekosistem layanan pintar Pemkot Yogyakarta (JSS). |

---

## 4. Daftar Dokumen / Bahan yang Perlu Diminta pada Rapat Berikutnya

Agar tim pengembang bisa langsung masuk ke tahap desain database (*ERD*) dan spesifikasi teknis (*SRS*), pastikan bahan berikut diminta kepada pihak terkait:
1. **Dari Satpol PP**:
   - Template resmi **Laporan Kegiatan (Bagian I sampai VIII)** dalam format Word/PDF.
   - Template resmi **Formulir Profil Kampung & Sekolah (Bagian A sampai J)**.
   - Daftar master awal **169 Kampung Dampingan**, **30 Sekolah Dampingan**, **5 KHK**, **16/17 PHK**, serta pembagian wilayah ampuannya (Excel/CSV).
   - Daftar jenis kegiatan resmi dan contoh **KAK** yang biasa diunggah.
2. **Dari Diskominfosan / Tim JSS**:
   - Dokumentasi API **SSO JSS**, **API Aduan Masyarakat JSS**, dan **API Master Wilayah/GeoJSON** Kota Yogyakarta.
   - Standar arsitektur, stack teknologi yang didukung/direkomendasikan untuk hosting Pemkot, serta panduan keamanan aplikasi (*pentest checklist*).
