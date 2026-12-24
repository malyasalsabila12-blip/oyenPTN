# QA Bug Report — Oyen Tembus PTN (Mobile App)

> **Status Laporan:** Final — Manual QA (Production)  
> **Aplikasi:** Oyen Tembus PTN (`ai.oyentembusptn.app`, v1.0.0 / `versionCode=7`)  
> **Perangkat Uji:** Realme 5 Pro (`RMX1971`) — Android (`1080×2340`)  
> **Periode Pengujian:** 23–24 Desember 2026  
> **Total Temuan:** **25 Bug** (`3 Critical` · `13 High` · `7 Medium` · `2 Low` | `7 P1` · `16 P2` · `2 P3`)  
> **Kelengkapan Evidence:** **17 / 25 Bug** tersedia di folder [`evidence/`](./evidence) (`15` video `.mp4`, `2` screenshot `.jpeg`); **8 Bug** berstatus *pending upload*  
> **Dokumen Terkait:** [README.md](./README.md) · [PRD_COMPLIANCE_REPORT_OYEN_TEMBUS_PTN.md](./PRD_COMPLIANCE_REPORT_OYEN_TEMBUS_PTN.md)

---

## Daftar Isi

1. [Ringkasan Eksekutif](#1-ringkasan-eksekutif)
2. [Informasi Pengujian](#2-informasi-pengujian)
3. [Statistik & Distribusi Bug](#3-statistik--distribusi-bug)
4. [Daftar Ringkas Seluruh Bug (BUG-01 s.d. BUG-25)](#4-daftar-ringkas-seluruh-bug-bug-01-sd-bug-25)
5. [Detail Temuan Bug (BUG-01 s.d. BUG-25)](#5-detail-temuan-bug-bug-01-sd-bug-25)
6. [Rekomendasi Prioritas Perbaikan](#6-rekomendasi-prioritas-perbaikan)
7. [Referensi Kriteria Severity, Priority, Frekuensi & Status](#7-referensi-kriteria-severity-priority-frekuensi--status)

---

## 1. Ringkasan Eksekutif

Berdasarkan hasil pengujian **Manual QA (*Functional & Exploratory Testing*)** terhadap aplikasi mobile **Oyen Tembus PTN** (`v1.0.0`, `versionCode=7`) pada environment **Production (Android)** selama periode **23–24 Desember 2026**, ditemukan **25 defect** yang tersebar di 9 area modul: *Registrasi / Onboarding*, *Premium / Langganan*, *Beranda (Home)*, *Target Kampus*, *Exercise (Latihan)*, *Mini Game*, *Komunitas*, *Alat Belajar (Lainnya)*, dan *Global UI*.

- **Risiko Utama (Release Blockers — 7 Bug P1):**
  - **Blocker Onboarding & Monetisasi (`BUG-01`, `BUG-03` — Critical / P1):** Tombol *Skill Scan* pada tahap akhir registrasi tidak merespons sehingga menghambat pengguna baru masuk ke halaman daftar, dan halaman *Premium* pernah gagal memuat paket/harga (`"Paket tidak dapat dimuat"`) tanpa mekanisme *retry* yang memadai.
  - **Crash Fatal Mini Game (`BUG-10` — Critical / P1):** Mini game *Campus Run* mengalami kerusakan mekanika *collision* (nyawa tidak berkurang saat menabrak rintangan), *crash* fatal, dan tombol pemulihan **"↻ Coba Lagi"** tidak merespons.
  - **Aturan Bisnis & Fitur Inti Bermasalah (`BUG-05`, `BUG-06`, `BUG-11`, `BUG-13` — High / P1):** Opsi tahun kelulusan UTBK masih menampilkan `2024–2026` (angkatan `2027` tidak tersedia), ketukan pada kartu *Target Kampus* di Beranda justru membuka modal hitung mundur UTBK, pencarian *Target Jurusan* selalu kosong, dan tautan *Tantangan Teman* gagal memuat soal.
- **Isu Fungsional Penting (16 Bug P2):** Meliputi pencarian materi *Exercise* ([BUG-02](#bug-02)), ketidaksesuaian jumlah soal *Drill* ([BUG-08](#bug-08)), kegagalan *Bookmark* ([BUG-09](#bug-09)), *auto-switch* soal *Tes Minat Bakat* ([BUG-12](#bug-12)), tautan berbagi komunitas ([BUG-14](#bug-14)), validasi lokasi & penyimpanan *Profil Komunitas* ([BUG-15](#bug-15), [BUG-16](#bug-16), [BUG-17](#bug-17)), teks jawaban terpotong di *Tangkap Ikan* ([BUG-18](#bug-18)), malfungsi tombol *Timer* & *Sesi Fokus* ([BUG-19](#bug-19), [BUG-23](#bug-23)), pencarian *Rumus* ([BUG-20](#bug-20)), kesalahan tanggal default UTBK `21 April` vs `20 April` ([BUG-21](#bug-21)), kartu *Strategi* pada *Kartu Ilmu* tidak dapat dibuka ([BUG-22](#bug-22)), status *mapping misi* terlewat ([BUG-07](#bug-07)), serta perilaku *back stack* tombol *Back* yang melompat ke Beranda ([BUG-24](#bug-24)).
- **Isu UX / Kosmetik (2 Bug P3):** Pencampuran bahasa ID/EN pada UI ([BUG-04](#bug-04)) dan penamaan/empty state membingungkan `"Clan Tanpa PTN"` ([BUG-25](#bug-25)).
- **Kesimpulan QA:** Disarankan melakukan **hotfix segera** untuk seluruh **7 temuan P1** sebelum memperluas akuisisi pengguna baru atau kampanye berlangganan Premium, diikuti penyelesaian **16 temuan P2** pada sprint berikutnya dan **2 temuan P3** di backlog.

---

## 2. Informasi Pengujian

| Atribut | Detail |
| --- | --- |
| **Nama Aplikasi** | Oyen Tembus PTN |
| **Package / Versi** | `ai.oyentembusptn.app` — v1.0.0 (`versionCode=7`, `minSdk=24`, `targetSdk=36`) |
| **Environment** | Production — Mobile App (Android) |
| **Perangkat Pengujian** | Realme 5 Pro (`RMX1971`, resolusi `1080×2340`) & Android (Wireless Debugging) |
| **Tipe Pengujian** | Manual Functional, Regression & Exploratory QA |
| **Periode Pengujian** | 23–24 Desember 2026 |
| **Akun Pengujian** | `slsabilatami10@gmail.com` (`BUG-01` s.d. `BUG-06`, `BUG-15` s.d. `BUG-25`)<br>`harfymalya@gmail.com` (`BUG-07`)<br>`malyasalsabila12@gmail.com` (`BUG-08` s.d. `BUG-14`) |
| **Kelengkapan Evidence** | **17 / 25 Bug** tersedia di folder [`evidence/`](./evidence) (`15` video `.mp4`, `2` screenshot `.jpeg`)<br>**8 / 25 Bug** (`BUG-08` s.d. `BUG-14`, `BUG-18`) berstatus *pending upload* ke repositori |

---

## 3. Statistik & Distribusi Bug

### 3.1 Berdasarkan Severity

| Severity | Jumlah | Persentase | ID Bug |
| --- | :---: | :---: | --- |
| 🔴 **Critical** | 3 | 12.0% | [BUG-01](#bug-01), [BUG-03](#bug-03), [BUG-10](#bug-10) |
| 🟠 **High** | 13 | 52.0% | [BUG-02](#bug-02), [BUG-05](#bug-05), [BUG-06](#bug-06), [BUG-09](#bug-09), [BUG-11](#bug-11), [BUG-13](#bug-13), [BUG-14](#bug-14), [BUG-16](#bug-16), [BUG-17](#bug-17), [BUG-19](#bug-19), [BUG-20](#bug-20), [BUG-22](#bug-22), [BUG-23](#bug-23) |
| 🟡 **Medium** | 7 | 28.0% | [BUG-07](#bug-07), [BUG-08](#bug-08), [BUG-12](#bug-12), [BUG-15](#bug-15), [BUG-18](#bug-18), [BUG-21](#bug-21), [BUG-24](#bug-24) |
| 🟢 **Low** | 2 | 8.0% | [BUG-04](#bug-04), [BUG-25](#bug-25) |
| **Total** | **25** | **100.0%** | |

### 3.2 Berdasarkan Priority

| Priority | Jumlah | Persentase | ID Bug | Target Penanganan |
| --- | :---: | :---: | --- | --- |
| **P1** | 7 | 28.0% | [BUG-01](#bug-01), [BUG-03](#bug-03), [BUG-05](#bug-05), [BUG-06](#bug-06), [BUG-10](#bug-10), [BUG-11](#bug-11), [BUG-13](#bug-13) | Immediate Fix / Hotfix |
| **P2** | 16 | 64.0% | [BUG-02](#bug-02), [BUG-07](#bug-07), [BUG-08](#bug-08), [BUG-09](#bug-09), [BUG-12](#bug-12), [BUG-14](#bug-14), [BUG-15](#bug-15), [BUG-16](#bug-16), [BUG-17](#bug-17), [BUG-18](#bug-18), [BUG-19](#bug-19), [BUG-20](#bug-20), [BUG-21](#bug-21), [BUG-22](#bug-22), [BUG-23](#bug-23), [BUG-24](#bug-24) | Sprint / Rilis Berikutnya |
| **P3** | 2 | 8.0% | [BUG-04](#bug-04), [BUG-25](#bug-25) | Backlog / UI Polish |
| **Total** | **25** | **100.0%** | | |

### 3.3 Berdasarkan Modul / Area Fitur

| Modul / Halaman | Total | Critical | High | Medium | Low | ID Bug | Severity Tertinggi |
| --- | :---: | :---: | :---: | :---: | :---: | --- | :---: |
| **Registrasi / Onboarding** | 3 | 1 | 1 | 1 | 0 | [BUG-01](#bug-01), [BUG-05](#bug-05), [BUG-12](#bug-12) | 🔴 Critical |
| **Premium / Langganan** | 1 | 1 | 0 | 0 | 0 | [BUG-03](#bug-03) | 🔴 Critical |
| **Beranda (Home)** | 3 | 0 | 1 | 2 | 0 | [BUG-06](#bug-06), [BUG-07](#bug-07), [BUG-21](#bug-21) | 🟠 High |
| **Target Kampus** | 1 | 0 | 1 | 0 | 0 | [BUG-11](#bug-11) | 🟠 High |
| **Exercise (Latihan)** | 4 | 0 | 3 | 1 | 0 | [BUG-02](#bug-02), [BUG-08](#bug-08), [BUG-09](#bug-09), [BUG-13](#bug-13) | 🟠 High |
| **Mini Game** | 2 | 1 | 0 | 1 | 0 | [BUG-10](#bug-10), [BUG-18](#bug-18) | 🔴 Critical |
| **Komunitas** | 5 | 0 | 3 | 1 | 1 | [BUG-14](#bug-14), [BUG-15](#bug-15), [BUG-16](#bug-16), [BUG-17](#bug-17), [BUG-25](#bug-25) | 🟠 High |
| **Alat Belajar (Lainnya)** | 4 | 0 | 4 | 0 | 0 | [BUG-19](#bug-19), [BUG-20](#bug-20), [BUG-22](#bug-22), [BUG-23](#bug-23) | 🟠 High |
| **Global UI** | 2 | 0 | 0 | 1 | 1 | [BUG-04](#bug-04), [BUG-24](#bug-24) | 🟡 Medium |
| **Total** | **25** | **3** | **13** | **7** | **2** | | |

---

## 4. Daftar Ringkas Seluruh Bug (BUG-01 s.d. BUG-25)

| ID | Judul | Modul | Severity | Priority | Frekuensi | Status | Evidence |
| --- | --- | --- | :---: | :---: | --- | :---: | :---: |
| [**BUG-01**](#bug-01) | Production – Tombol Mulai Skill Scan Tidak Merespon Saat Registrasi – Registrasi | Registrasi | 🔴 Critical | **P1** | Always | Open | [Video](./evidence/bug01_mulai_scan_skill.mp4) |
| [**BUG-02**](#bug-02) | Production – Kolom Pencarian Materi UTBK-SNBT Tidak Menerima Input – Exercise | Exercise | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug02_cari_materi_exercise.mp4) |
| [**BUG-03**](#bug-03) | Production – Daftar Paket Langganan Premium Gagal Dimuat – Premium | Premium | 🔴 Critical | **P1** | Intermittent* | Open | [Video](./evidence/bug03_berlangganan_premium.mp4) |
| [**BUG-04**](#bug-04) | Production – Penggunaan Bahasa Tidak Konsisten (Campuran ID/EN) – Global UI | Global UI | 🟢 Low | **P3** | Always | Open | [Video](./evidence/bug04_bahasa_tidak_konsisten.mp4) |
| [**BUG-05**](#bug-05) | Production – Opsi Tahun Kelulusan Tidak Sesuai Ketentuan Angkatan UTBK – Registrasi | Registrasi | 🟠 High | **P1** | Always | Open | [Screenshot](./evidence/bug05_tahun_kelulusan.jpeg) |
| [**BUG-06**](#bug-06) | Production – Kartu Target Kampus Membuka Hitung Mundur UTBK – Beranda | Beranda | 🟠 High | **P1** | Always | Open | [Video](./evidence/bug06_target_kampus.mp4) |
| [**BUG-07**](#bug-07) | Production – Mapping Misi Langsung Berstatus Terlewat Saat Login Kembali – Beranda | Beranda | 🟡 Medium | **P2** | Once | Open | [Video](./evidence/bug07_mapping_misi_terlewat.mp4) |
| [**BUG-08**](#bug-08) | Production – Ketidaksesuaian Jumlah Soal pada Fitur Drill (Label 50, Muat 10) – Exercise | Exercise | 🟡 Medium | **P2** | Always | Open | *Pending upload* |
| [**BUG-09**](#bug-09) | Production – Fitur Bookmark Soal Tidak Berfungsi – Exercise | Exercise | 🟠 High | **P2** | Always | Open | *Pending upload* |
| [**BUG-10**](#bug-10) | Production – Kegagalan Mekanika Collision & Crash Fatal pada Campus Run – Mini Game | Mini Game | 🔴 Critical | **P1** | Always | Open | *Pending upload* |
| [**BUG-11**](#bug-11) | Production – Pencarian Target Jurusan Tidak Memunculkan Hasil – Target Kampus | Target Kampus | 🟠 High | **P1** | Always | Open | *Pending upload* |
| [**BUG-12**](#bug-12) | Production – Auto-Switch ke Soal Berikutnya Tanpa Menekan Selanjutnya – Tes Minat Bakat | Registrasi | 🟡 Medium | **P2** | Always | Open | *Pending upload* |
| [**BUG-13**](#bug-13) | Production – Link Tantangan Teman Tidak Berfungsi (Gagal Memuat Soal) – Exercise | Exercise | 🟠 High | **P1** | Always | Open | *Pending upload* |
| [**BUG-14**](#bug-14) | Production – Share Link Komunitas Tidak Berfungsi – Komunitas | Komunitas | 🟠 High | **P2** | Always | Open | *Pending upload* |
| [**BUG-15**](#bug-15) | Production – Dapat Mengisi Kota yang Tidak Sesuai dengan Provinsi – Komunitas | Komunitas | 🟡 Medium | **P2** | Always | Open | [Video](./evidence/bug15_kota_tidak_sesuai_provinsi.mp4) |
| [**BUG-16**](#bug-16) | Production – Tidak Bisa Mengisi Nama Sekolah maupun NPSN di Profil Komunitas – Komunitas | Komunitas | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug16_tidak_bisa_isi_sekolah_npsn.mp4) |
| [**BUG-17**](#bug-17) | Production – Tidak Dapat Menyimpan Profil Komunitas – Komunitas | Komunitas | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug17_tidak_dapat_simpan_profil_komunitas.mp4) |
| [**BUG-18**](#bug-18) | Production – Teks Jawaban pada Mini Game Tangkap Ikan Terpotong – Mini Game | Mini Game | 🟡 Medium | **P2** | Always | Open | *Pending upload* |
| [**BUG-19**](#bug-19) | Production – Tombol Selesai Tidak Berfungsi & Mulai Lagi Tidak Stabil pada Timer / Sesi Fokus – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always / Intermittent | Open | [Video](./evidence/bug19_timer_sesi_fokus_bermasalah.mp4) |
| [**BUG-20**](#bug-20) | Production – Filter Search Pencarian Rumus Tidak Berfungsi – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug20_search_rumus_tidak_berfungsi.mp4) |
| [**BUG-21**](#bug-21) | Production – Tanggal Mulai UTBK Default Salah (21 April, Seharusnya 20 April) – Beranda | Beranda | 🟡 Medium | **P2** | Always | Open | [Video](./evidence/bug21_tanggal_utbk_salah.mp4) |
| [**BUG-22**](#bug-22) | Production – Card Kategori Strategi di Kartu Pengetahuan Tidak Dapat Dibuka – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4) |
| [**BUG-23**](#bug-23) | Production – Crash / Malfungsi Tombol pada Fitur Sesi Fokus – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug23_sesi_fokus_crash_button.mp4) |
| [**BUG-24**](#bug-24) | Production – Tombol Back Tidak Kembali ke Fitur Terakhir Dibuka, Melainkan ke Beranda – Global UI | Global UI | 🟡 Medium | **P2** | Always | Open | [Video](./evidence/bug24_fitur_back_ke_beranda.mp4) |
| [**BUG-25**](#bug-25) | Production – Penamaan dan Empty State "Clan Tanpa PTN" Membingungkan Pengguna – Komunitas | Komunitas | 🟢 Low | **P3** | Always (saat Target PTN kosong) | Open | [Screenshot](./evidence/bug25_clan_tanpa_ptn_membingungkan.jpeg) |

> \* **Catatan [BUG-03](#bug-03):** Terjadi secara konsisten pada sesi pengujian 23 Des 2026 (`"Paket tidak dapat dimuat"`), namun paket sempat termuat pada audit live 24 Des 2026 — mengindikasikan isu *environment/account-dependent* pada *Google Play Billing* yang tetap memerlukan penanganan *error state* dan tombol *retry*.

---

## 5. Detail Temuan Bug (BUG-01 s.d. BUG-25)

<a id="bug-01"></a>
### BUG-01 — Production – Tombol Mulai Skill Scan Tidak Merespon Saat Registrasi – Registrasi

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-01` | **Severity** | 🔴 Critical |
| **Modul** | Registrasi / Onboarding | **Priority** | **P1** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Onboarding & Skill Scan Flow | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
Menghambat penyelesaian alur *onboarding* pengguna baru (*onboarding blocker*), sehingga pengguna terjebak di akhir langkah *Skill Scan* dan berpotensi menyebabkan *drop-off* tinggi sebelum berhasil mendaftar/masuk ke aplikasi.

**Prasyarat (Preconditions):**  
Aplikasi terpasang dan pengguna berada di halaman awal sebelum registrasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Ketuk tombol **"Mulai"**.
3. Ikuti seluruh tahapan alur registrasi hingga tahap akhir.
4. Pada bagian terakhir **Skill Scan**, ketuk ikon/tombol lanjut tersebut.

| Expected Result | Actual Result |
| :--- | :--- |
| Ketika tombol/ikon **Skill Scan** diklik, pengguna langsung diarahkan ke halaman daftar / Beranda. | Ketika mengklik ikon/tombol tersebut, **tidak ada respon apapun** (navigasi tidak berjalan). |

**Saran Investigasi Teknis:**  
Periksa *event handler* (`onPress`) dan rute navigasi pada langkah terakhir wizard registrasi / *Skill Scan*; pastikan tidak ada *disabled state* permanen, *API timeout* tanpa *fallback*, atau *unhandled exception* yang memblokir perpindahan layar.

**Evidence:**
- 🎥 [bug01_mulai_scan_skill.mp4](./evidence/bug01_mulai_scan_skill.mp4) — Rekaman layar tombol Skill Scan tidak merespons pada alur Registrasi.

---

<a id="bug-02"></a>
### BUG-02 — Production – Kolom Pencarian Materi UTBK-SNBT Tidak Menerima Input – Exercise

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-02` | **Severity** | 🟠 High |
| **Modul** | Exercise (Latihan) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Learning Center — Pencarian Materi | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat mencari topik atau materi UTBK-SNBT secara cepat pada halaman *Exercise*, sehingga harus menelusuri puluhan daftar materi secara manual dan menurunkan efisiensi belajar.

**Prasyarat (Preconditions):**  
Pengguna sudah login ke aplikasi dengan akun aktif dan berada di tab **Exercise**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Pilih halaman **"Exercise"**.
3. Ketuk kolom pencarian **"Cari materi UTBK-SNBT"**.
4. Ketik kata kunci materi (misalnya `"Logika"` atau karakter lainnya) melalui keyboard perangkat.

| Expected Result | Actual Result |
| :--- | :--- |
| Kolom pencarian aktif menerima input ketikan dan memfilter daftar materi secara akurat sesuai kata kunci. | Saat mengetik pada kolom/ikon pencarian, **tidak ada respon apapun** dan teks tidak muncul atau daftar tidak terfilter sesuai kata kunci. |

**Saran Investigasi Teknis:**  
Periksa komponen input pencarian (*TextInput*): pastikan `editable={true}`, *state binding* (`value` & `onChangeText`) terhubung dengan benar, tidak tertutup oleh *touchable overlay* yang menyerap fokus sentuhan, serta evaluasi akurasi algoritma pemfilteran kata kunci subtes/topik.

**Evidence:**
- 🎥 [bug02_cari_materi_exercise.mp4](./evidence/bug02_cari_materi_exercise.mp4) — Rekaman layar kolom `"Cari materi UTBK-SNBT"` pada halaman Exercise tidak menerima input.

---

<a id="bug-03"></a>
### BUG-03 — Production – Daftar Paket Langganan Premium Gagal Dimuat – Premium

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-03` | **Severity** | 🔴 Critical |
| **Modul** | Premium / Langganan | **Priority** | **P1** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Intermittent *(Every time pada sesi 23 Des 2026)* |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Subscription & Google Play Billing | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
**Revenue blocker.** Pengguna yang berniat berlangganan tidak dapat melihat daftar harga maupun melakukan pembelian paket Premium di environment Production.

**Prasyarat (Preconditions):**  
Pengguna sudah login ke aplikasi dengan koneksi internet aktif.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Pilih tab **"Premium"**.
3. Ketuk tombol **"Aktifkan Premium"**.
4. Amati tampilan daftar paket dan harga yang muncul pada layar.

| Expected Result | Actual Result |
| :--- | :--- |
| Halaman **Premium** memuat daftar paket langganan beserta harganya secara lengkap dan stabil (serta menyediakan opsi *retry* jika koneksi/Play Billing bermasalah). | Tidak ada daftar harga maupun paket yang dimuat; aplikasi hanya menampilkan pesan **`"Paket tidak dapat dimuat"`**. |

**Saran Investigasi Teknis:**  
Periksa konfigurasi produk *In-App Purchase (Google Play Billing)* dan *endpoint* API paket langganan di Production; pastikan SKU produk aktif di Play Console, tambahkan *timeout handling*, pesan error informatif, serta tombol **"Coba lagi"** (*retry*). *(Catatan re-test live 24 Des 2026: 3 paket sempat termuat normal, mengindikasikan kegagalan bersifat environment/account-dependent yang tetap perlu error handling tangguh).*

**Evidence:**
- 🎥 [bug03_berlangganan_premium.mp4](./evidence/bug03_berlangganan_premium.mp4) — Rekaman layar halaman Premium menampilkan `"Paket tidak dapat dimuat"`.

---

<a id="bug-04"></a>
### BUG-04 — Production – Penggunaan Bahasa Tidak Konsisten (Campuran ID/EN) – Global UI

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-04` | **Severity** | 🟢 Low |
| **Modul** | Global UI (Semua Bagian) | **Priority** | **P3** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Localization & Copywriting Consistency | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
Menurunkan kualitas pengalaman pengguna (UX) dan kesan profesionalitas aplikasi akibat pencampuran istilah Bahasa Indonesia dan Bahasa Inggris pada label navigasi, judul fitur, dan konten antarhalaman (mis. `Beranda` & `Lainnya` berdampingan dengan `Exercise`, `Insight`, `Formula Pocket`, `Private Challenge`).

**Prasyarat (Preconditions):**  
Pengguna sudah login ke aplikasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Navigasi ke seluruh tab utama (**Beranda**, **Exercise**, **Insight**, **Premium**, **Lainnya**).
3. Amati label menu, judul fitur, dan teks antarmuka pada tiap halaman.

| Expected Result | Actual Result |
| :--- | :--- |
| Seluruh fitur dan antarmuka aplikasi menggunakan satu standar bahasa secara konsisten (mis. Bahasa Indonesia sesuai target peserta UTBK) dengan glosarium istilah baku. | Ditemukan **inkonsistensi bahasa** (pencampuran istilah Bahasa Indonesia dan Bahasa Inggris) di berbagai halaman, bahkan fitur yang sama diberi nama berbeda antar tab (`Rumus` di Lainnya vs `Formula Pocket` di Exercise). |

**Saran Investigasi Teknis:**  
Lakukan audit *copywriting* menyeluruh dan sentralisasi seluruh string UI ke dalam berkas lokalisasi (*i18n*) mengacu pada glosarium istilah resmi produk.

**Evidence:**
- 🎥 [bug04_bahasa_tidak_konsisten.mp4](./evidence/bug04_bahasa_tidak_konsisten.mp4) — Rekaman layar inkonsistensi bahasa pada halaman Exercise, Premium, dan Insight.

---

<a id="bug-05"></a>
### BUG-05 — Production – Opsi Tahun Kelulusan Tidak Sesuai Ketentuan Angkatan UTBK – Registrasi

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-05` | **Severity** | 🟠 High |
| **Modul** | Registrasi / Onboarding | **Priority** | **P1** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Onboarding — Personal Information | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
Melanggar ketentuan eligibilitas peserta UTBK-SNBT (batas 3 angkatan kelulusan yang berlaku). Siswa angkatan **2027** tidak dapat memilih tahun kelulusannya secara akurat saat registrasi.

**Prasyarat (Preconditions):**  
Pengguna berada pada alur registrasi pengguna baru di tahap pengisian profil.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Ketuk tombol **"Mulai"** untuk memulai registrasi.
3. Pada tahap pengisian profil, amati opsi pilihan pada bagian **"Tahun lulus"**.

| Expected Result | Actual Result |
| :--- | :--- |
| Opsi **Tahun lulus** memuat tahun **2025, 2026, dan 2027** sesuai ketentuan angkatan peserta UTBK yang berlaku. | Opsi **Tahun lulus** masih menampilkan **`2026`, `2025`, dan `2024`** (angkatan **2027** tidak tersedia). |

**Saran Investigasi Teknis:**  
Ganti daftar tahun yang bersifat *hardcoded* (`2024, 2025, 2026`) menjadi daftar dinamis berbasis konfigurasi periode UTBK aktif (`2025, 2026, 2027`, atau berbasis tahun ujian berjalan `N, N-1, N-2`) agar tidak kadaluarsa setiap pergantian tahun ajaran.

**Evidence:**
- 📸 [bug05_tahun_kelulusan.jpeg](./evidence/bug05_tahun_kelulusan.jpeg) — Tangkapan layar opsi *Tahun lulus* yang hanya menampilkan `2026`, `2025`, dan `2024`.

<p align="left">
  <img src="./evidence/bug05_tahun_kelulusan.jpeg" alt="BUG-05 Pilihan Tahun Kelulusan 2026, 2025, 2024" width="280" />
</p>

---

<a id="bug-06"></a>
### BUG-06 — Production – Kartu Target Kampus Membuka Hitung Mundur UTBK – Beranda

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-06` | **Severity** | 🟠 High |
| **Modul** | Beranda (Home) | **Priority** | **P1** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Home — Target PTN Navigation | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat melihat atau mengubah informasi kampus/PTN impian dari pintu akses utama di Beranda karena area klik kartu *Target Kampus* mengarah ke modal yang keliru.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada pada halaman utama (**Beranda**).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Login menggunakan akun yang sudah terdaftar.
3. Pilih tab **Beranda** pada navigasi utama.
4. Ketuk bagian/kartu **Target Kampus** di bagian atas layar.

| Expected Result | Actual Result |
| :--- | :--- |
| Menampilkan detail **Target Kampus** yang sudah diinput atau membuka halaman pengaturan untuk **memilih/mengubah kampus target**. | Aplikasi justru membuka modal **hitung mundur hari-H UTBK (`Menuju UTBK-SNBT`)** dan target jadwal belajar, bukan halaman pengaturan Target Kampus. |

**Saran Investigasi Teknis:**  
Periksa *click listener*, *touch target bounds*, dan *route mapping* pada komponen header **Target Kampus** di halaman Beranda; pisahkan *handler* kartu Target Kampus dari widget hitung mundur UTBK agar navigasi mengarah ke halaman pengaturan Kampus Impian.

**Evidence:**
- 🎥 [bug06_target_kampus.mp4](./evidence/bug06_target_kampus.mp4) — Rekaman layar aksi ketuk kartu Target Kampus pada Beranda.

---

<a id="bug-07"></a>
### BUG-07 — Production – Mapping Misi Langsung Berstatus Terlewat Saat Login Kembali – Beranda

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-07` | **Severity** | 🟡 Medium |
| **Modul** | Beranda (Home) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Once |
| **Account** | `harfymalya@gmail.com` | **Status** | Open |
| **Related Test** | Learning Journey & Streak Tracking | **Tanggal Dilaporkan** | 23 Desember 2026 |

**Dampak (Impact):**  
Menimbulkan kebingungan pengguna terhadap akurasi pelacakan progres belajar (*learning journey*) serta berpotensi menurunkan motivasi/streak harian pengguna karena hari sebelum akun aktif sudah ditandai terlewat.

**Prasyarat (Preconditions):**  
Pengguna memiliki akun terdaftar dan baru melakukan login kembali ke aplikasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Login menggunakan akun terdaftar (`harfymalya@gmail.com`).
3. Pilih menu **"Beranda"**.
4. Amati status hari pada bagian **mapping perjalanan**.

| Expected Result | Actual Result |
| :--- | :--- |
| Tidak ada misi/mapping yang langsung ditandai terlewat untuk hari sebelum akun mulai aktif ketika pengguna baru login kembali. | Terdapat **mapping 2 hari yang langsung berstatus terlewat**. |

**Saran Investigasi Teknis:**  
Tinjau logika sinkronisasi tanggal server vs. *timezone* perangkat serta inisialisasi status misi harian pada *learning journey* (jangan tandai hari sebelum tanggal registrasi/aktivasi akun sebagai `terlewat`).

**Evidence:**
- 🎥 [bug07_mapping_misi_terlewat.mp4](./evidence/bug07_mapping_misi_terlewat.mp4) — Rekaman layar status 2 hari misi terlewat pada mapping perjalanan di Beranda.

---

<a id="bug-08"></a>
### BUG-08 — Production – Ketidaksesuaian Jumlah Soal pada Fitur Drill (Label 50, Muat 10) – Exercise

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-08` | **Severity** | 🟡 Medium |
| **Modul** | Exercise (Latihan) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | Exercise — Drill Topik | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna merasa bingung karena ekspektasi mengerjakan jumlah soal sesuai label tombol (misal: `50 soal`) tidak terpenuhi; sistem hanya memuat 10 soal secara paksa tanpa indikasi bahwa sesi dibatasi per batch.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada di halaman Unit Detail salah satu topik pada menu **Exercise** (misal: `PPU - Antonim`).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Exercise**.
2. Pilih salah satu topik yang menampilkan total soal besar (misal: `"Antonim"` yang mencantumkan `"50 soal"`).
3. Ketuk tombol oranye **"Drill topik ini"**.
4. Amati indikator total soal yang dimuat di dalam layar kuis.

| Expected Result | Actual Result |
| :--- | :--- |
| Aplikasi memuat jumlah soal sesuai label tombol (`50 soal`), atau menjelaskan secara eksplisit pada tombol bahwa 1 sesi terdiri dari 10 soal (mis. `"Drill 10 dari 50 soal"`). | Aplikasi hanya memuat **10 soal** (indikator menunjukkan `1/10`) meskipun tombol menampilkan label `50 soal`. |

**Saran Investigasi Teknis:**  
Periksa *query parameter* atau *hardcoded limit* (`limit=10`) pada fungsi `startDrill` di frontend/backend; sinkronkan jumlah soal yang di-fetch dengan label UI atau tampilkan informasi ukuran sesi secara transparan.

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 10.00.36.mp4`): tombol `"50 soal"` hanya memuat `10 soal` saat ditekan.

---

<a id="bug-09"></a>
### BUG-09 — Production – Fitur Bookmark Soal Tidak Berfungsi – Exercise

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-09` | **Severity** | 🟠 High |
| **Modul** | Exercise (Latihan) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | Study Tools — Bookmark | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat menyimpan soal penting untuk dipelajari kembali; salah satu fitur utama alat belajar (*Study Tools*) gagal berfungsi sepenuhnya.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan sedang mengerjakan soal di dalam salah satu *Lesson* pada tab **Exercise**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Exercise**, pilih salah satu *Lesson*, lalu mulai mengerjakan soal.
2. Ketuk ikon **Bookmark** di pojok kanan atas layar soal.
3. Keluar dari *Lesson*, kembali ke halaman **Exercise**, lalu buka **Alat Belajar → Bookmark**.
4. Periksa apakah soal yang ditandai muncul di daftar Bookmark.

| Expected Result | Actual Result |
| :--- | :--- |
| Ikon bookmark berubah status/memberi umpan balik visual dan soal tersimpan pada halaman daftar **Bookmark**. | Tidak ada umpan balik saat ikon ditekan dan **daftar Bookmark tetap kosong**. |

**Saran Investigasi Teknis:**  
Periksa fungsi `handleBookmark` (penyimpanan ID soal ke *local storage* / API backend) serta sinkronisasi *state* antara *quiz renderer* dan halaman daftar *Bookmark* / *Jurnal Soal*.

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 11.58.18.mp4`): ikon bookmark tidak merespons dan daftar Bookmark tetap kosong.

---

<a id="bug-10"></a>
### BUG-10 — Production – Kegagalan Mekanika Collision & Crash Fatal pada Campus Run – Mini Game

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-10` | **Severity** | 🔴 Critical |
| **Modul** | Mini Game | **Priority** | **P1** |
| **Environment** | Production — Android (Wireless Debug) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | Mini Game Core Logic — Campus Run | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Mekanika permainan utama rusak (deteksi tabrakan/*collision* tidak berfungsi) dan aplikasi mengalami *crash* fatal tanpa kemampuan pemulihan karena tombol **"↻ Coba Lagi"** juga tidak merespons.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan mengakses menu **Mini Game** (`Campus Run`).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka fitur **Mini Game** (`Campus Run`) dan mulai permainan.
2. Tabrak rintangan yang muncul dan amati indikator nyawa pemain.
3. Lanjutkan permainan hingga terjadi *crash* (layar error muncul).
4. Ketuk tombol **"↻ Coba Lagi"** pada layar error dan amati responsnya.

| Expected Result | Actual Result |
| :--- | :--- |
| Mekanika *collision* mengurangi nyawa dengan akurat, permainan berjalan stabil tanpa *crash*, dan jika terjadi error tombol pemulihan dapat me-reset permainan dengan bersih. | Nyawa tidak berkurang saat tabrakan, aplikasi mengalami *crash* fatal, dan tombol pemulihan **"↻ Coba Lagi"** tidak merespons. |

**Saran Investigasi Teknis:**  
Periksa *collision handler* / *bounding box* antara karakter dan rintangan pada *game loop*, tangani *null-safety* / *exception* pemicu *crash*, serta perbaiki fungsi *reset state* pada *Error Boundary* tombol **"↻ Coba Lagi"**.

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 12.17.33.mp4`): kegagalan *collision*, *crash* fatal, dan tombol *retry* tidak merespons.

---

<a id="bug-11"></a>
### BUG-11 — Production – Pencarian Target Jurusan Tidak Memunculkan Hasil – Target Kampus

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-11` | **Severity** | 🟠 High |
| **Modul** | Target Kampus | **Priority** | **P1** |
| **Environment** | Production — Android (Wireless Debug) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | PTN Insight — Search Target Jurusan | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat memilih atau mengganti jurusan target karena daftar hasil pencarian selalu kosong, menghambat fitur personalisasi target PTN & analisis peluang.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada pada halaman **Pilih Jurusan** (pengaturan Target Kampus / PTN Impian).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi dan masuk ke halaman **Pilih Jurusan** pada pengaturan Target Kampus.
2. Ketikkan nama jurusan yang valid pada kolom pencarian.
3. Amati daftar hasil pencarian yang tampil.

| Expected Result | Actual Result |
| :--- | :--- |
| Muncul daftar jurusan yang cocok dengan kata kunci pencarian dan dapat dipilih oleh pengguna. | Tidak ada data jurusan yang muncul (layar hasil pencarian kosong). |

**Saran Investigasi Teknis:**  
Periksa pengiriman parameter `university_id` dan `query` pada *API call* pencarian jurusan, pastikan respons API tidak kosong/error, serta cek logika *filtering* dan *state rendering* di frontend.

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 12.39.06.mp4`): hasil pencarian Target Jurusan kosong.

---

<a id="bug-12"></a>
### BUG-12 — Production – Auto-Switch ke Soal Berikutnya Tanpa Menekan Selanjutnya – Tes Minat Bakat

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-12` | **Severity** | 🟡 Medium |
| **Modul** | Registrasi / Onboarding (Tes Minat Bakat) | **Priority** | **P2** |
| **Environment** | Production — Android (Wireless Debug) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | Tes Minat Bakat Flow | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna kehilangan kendali untuk meninjau atau mengubah opsi jawaban sebelum lanjut karena sistem langsung berpindah soal otomatis begitu opsi dipilih, sehingga tombol **"Selanjutnya"** menjadi tidak bermakna dan rentan salah klik (*misclick*).

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada di halaman pengerjaan **Tes Minat Bakat**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka fitur **Tes Minat Bakat**.
2. Ketuk salah satu opsi jawaban pada pernyataan aktif.
3. Amati perpindahan ke soal/pernyataan berikutnya.

| Expected Result | Actual Result |
| :--- | :--- |
| Opsi jawaban terpilih ditandai aktif terlebih dahulu, dan aplikasi menunggu pengguna menekan tombol **"Selanjutnya"** untuk berpindah ke soal berikutnya. | Aplikasi langsung berpindah ke soal berikutnya secara otomatis tanpa menekan tombol **"Selanjutnya"**. |

**Saran Investigasi Teknis:**  
Pisahkan *state* pemilihan jawaban (`setSelectedOption`) dari aksi navigasi; pindahkan pemanggilan fungsi perpindahan soal dari `onPress` opsi jawaban ke `onPress` tombol **"Selanjutnya"**.

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 12.39.48.mp4`): soal Tes Minat Bakat berpindah otomatis saat opsi diklik.

---

<a id="bug-13"></a>
### BUG-13 — Production – Link Tantangan Teman Tidak Berfungsi (Gagal Memuat Soal) – Exercise

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-13` | **Severity** | 🟠 High |
| **Modul** | Exercise (Latihan) | **Priority** | **P1** |
| **Environment** | Production — Android (Wireless Debug) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | Social Share & Private Challenge | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Fitur kompetisi antar teman (*Private Challenge / Clash*) tidak dapat digunakan karena tautan tantangan yang dibagikan gagal membuka atau memuat soal yang dituju.

**Prasyarat (Preconditions):**  
Pengguna menerima tautan tantangan (*challenge link*) yang dibagikan oleh pengguna lain.

**Langkah Reproduksi (Steps to Reproduce):**
1. Ketuk tautan tantangan teman yang dibagikan.
2. Masuk ke aplikasi **Oyen Tembus PTN** dan coba mulai tantangan tersebut.
3. Amati proses pemuatan soal tantangan.

| Expected Result | Actual Result |
| :--- | :--- |
| Aplikasi memproses *deep link* dengan benar dan memuat paket soal tantangan teman secara penuh. | Soal tantangan gagal dimuat atau tantangan tidak berfungsi. |

**Saran Investigasi Teknis:**  
Periksa konfigurasi *Android App Links / Deep Link* (`intent-filter`), *parsing* parameter kode tantangan, serta *API call* pengambilan paket soal tantangan beserta validasi masa berlaku kode.

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 12.48.12.mp4`): link tantangan teman gagal memuat soal.

---

<a id="bug-14"></a>
### BUG-14 — Production – Share Link Komunitas Tidak Berfungsi – Komunitas

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-14` | **Severity** | 🟠 High |
| **Modul** | Komunitas | **Priority** | **P2** |
| **Environment** | Production — Android (Wireless Debug) | **Frekuensi** | Always |
| **Account** | `malyasalsabila12@gmail.com` | **Status** | Open |
| **Related Test** | Social Share & Community Deep Link | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Menghambat pertumbuhan klan/grup belajar dan interaksi antar pengguna karena tautan undangan komunitas yang dibagikan tidak dapat membuka halaman komunitas tujuan.

**Prasyarat (Preconditions):**  
Pengguna menerima tautan komunitas/klan yang dibagikan oleh pengguna lain.

**Langkah Reproduksi (Steps to Reproduce):**
1. Ketuk tautan komunitas yang dibagikan.
2. Amati respons aplikasi saat membuka tautan tersebut.

| Expected Result | Actual Result |
| :--- | :--- |
| Aplikasi terbuka dan langsung mengarahkan pengguna ke halaman profil klan/komunitas yang dibagikan. | Tautan tidak berfungsi atau gagal mengarahkan ke halaman komunitas tujuan. |

**Saran Investigasi Teknis:**  
Periksa konfigurasi *Deep Link / App Links*, *path matching*, dan *route handler* khusus rute komunitas/klan (termasuk saat aplikasi dalam kondisi *cold start* maupun *background*).

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Rekaman layar QA asli (`WhatsApp Video 2026-12-24 at 12.51.33.mp4`): share link komunitas gagal mengarahkan ke halaman klan.

---

<a id="bug-15"></a>
### BUG-15 — Production – Dapat Mengisi Kota yang Tidak Sesuai dengan Provinsi – Komunitas

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-15` | **Severity** | 🟡 Medium |
| **Modul** | Komunitas | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Profil Komunitas — Validasi Lokasi | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Integritas data lokasi pengguna menjadi tidak valid karena tidak ada validasi relasi antara Provinsi dan Kota/Kabupaten. Hal ini merusak akurasi pengelompokan dan filter wilayah pada fitur **Peringkat TO** (*provinsi* & *kab/kota*) di menu Komunitas dan Leaderboard.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada di menu **Lainnya → Komunitas → Profil komunitas**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu pilih menu **Komunitas**.
2. Pilih **Profil komunitas** (*Nama panggilan, lokasi (opsional), privasi*).
3. Pilih salah satu **Provinsi**.
4. Pada field **Kota/Kabupaten**, masukkan atau pilih nama kota yang **tidak berada di provinsi tersebut**.
5. Tekan tombol **Simpan**.

| Expected Result | Actual Result |
| :--- | :--- |
| Daftar pilihan atau validasi **Kota/Kabupaten** dibatasi hanya untuk wilayah yang termasuk dalam **Provinsi** yang dipilih (*dependent dropdown*), dan sistem menolak kombinasi Provinsi–Kota yang tidak cocok. | Pengguna dapat mengisi dan menyimpan **Kota/Kabupaten** yang tidak sesuai dengan **Provinsi** yang dipilih tanpa ada validasi atau pesan kesalahan. |

**Saran Investigasi Teknis:**  
Terapkan *dependent/cascading dropdown* Provinsi → Kota/Kabupaten berdasarkan master data kode wilayah resmi (Kemendagri/BPS), reset nilai Kota/Kabupaten otomatis setiap kali Provinsi diubah, serta tambahkan validasi relasi `province_id` ↔ `city_id` di sisi backend API sebelum menyimpan profil komunitas.

**Evidence:**
- 🎥 [bug15_kota_tidak_sesuai_provinsi.mp4](./evidence/bug15_kota_tidak_sesuai_provinsi.mp4) — Rekaman layar input Kota/Kabupaten yang tidak sesuai dengan Provinsi terpilih pada Profil Komunitas.

---

<a id="bug-16"></a>
### BUG-16 — Production – Tidak Bisa Mengisi Nama Sekolah maupun NPSN di Profil Komunitas – Komunitas

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-16` | **Severity** | 🟠 High |
| **Modul** | Komunitas | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Profil Komunitas — Informasi Sekolah & NPSN | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat mengisi atau memperbarui **Nama Sekolah** maupun **NPSN** pada Profil Komunitas, sehingga pengguna tidak bisa terhubung ke **Leaderboard Sekolah** maupun filter **Peringkat TO tingkat sekolah**.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada di menu **Lainnya → Komunitas → Profil komunitas**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu pilih menu **Komunitas**.
2. Pilih **Profil komunitas**.
3. Coba ketuk dan isi kolom **Nama Sekolah** maupun **NPSN**.
4. Amati respon input dan proses penyimpanan.

| Expected Result | Actual Result |
| :--- | :--- |
| Pengguna dapat mengetik/memilih **Nama Sekolah** dan/atau mengisi **NPSN** yang valid, lalu menyimpannya ke Profil Komunitas. | Kolom **Nama Sekolah** maupun **NPSN** tidak dapat diisi/diubah di halaman Profil Komunitas. |

**Saran Investigasi Teknis:**  
Periksa properti *enabled/readOnly/focusable* pada komponen input Nama Sekolah & NPSN di halaman Profil Komunitas, periksa apakah data referensi sekolah (API pencarian NPSN/Kemendikbud) gagal dimuat atau memblokir input, serta pastikan *state* form mengizinkan edit dan submit field sekolah + NPSN.

**Evidence:**
- 🎥 [bug16_tidak_bisa_isi_sekolah_npsn.mp4](./evidence/bug16_tidak_bisa_isi_sekolah_npsn.mp4) — Rekaman layar kolom Nama Sekolah dan NPSN tidak dapat diisi di Profil Komunitas.

---

<a id="bug-17"></a>
### BUG-17 — Production – Tidak Dapat Menyimpan Profil Komunitas – Komunitas

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-17` | **Severity** | 🟠 High |
| **Modul** | Komunitas | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Profil Komunitas — Simpan Perubahan | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat menyimpan perubahan pada **Profil Komunitas** (nama panggilan, lokasi, maupun preferensi privasi), sehingga seluruh pembaruan identitas komunitas dan pengaturan peringkat wilayah gagal tersimpan.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan berada di menu **Lainnya → Komunitas → Profil komunitas**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu pilih menu **Komunitas**.
2. Pilih **Profil komunitas**.
3. Isi atau ubah data profil komunitas (nama panggilan, lokasi, dan/atau privasi).
4. Tekan tombol **Simpan**.
5. Amati respon aplikasi dan status penyimpanan data.

| Expected Result | Actual Result |
| :--- | :--- |
| Data Profil Komunitas berhasil disimpan, muncul konfirmasi sukses, dan perubahan tetap tersimpan saat halaman dibuka kembali. | Tombol **Simpan** tidak berhasil menyimpan data Profil Komunitas (tidak merespon atau gagal menyimpan perubahan). |

**Saran Investigasi Teknis:**  
Periksa *click handler* tombol Simpan, validasi form tersembunyi (termasuk field wajib seperti Nama Sekolah/NPSN yang terkait dengan [BUG-16](#bug-16)), serta respons HTTP/error dari endpoint update profil komunitas di backend.

**Evidence:**
- 🎥 [bug17_tidak_dapat_simpan_profil_komunitas.mp4](./evidence/bug17_tidak_dapat_simpan_profil_komunitas.mp4) — Rekaman layar gagal menyimpan perubahan pada Profil Komunitas.

---

<a id="bug-18"></a>
### BUG-18 — Production – Teks Jawaban pada Mini Game Tangkap Ikan Terpotong – Mini Game

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-18` | **Severity** | 🟡 Medium |
| **Modul** | Mini Game | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Mini Game — Tangkap Ikan (LBE) | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Teks pilihan jawaban pada mini game **Tangkap Ikan** (subtes Literasi Bahasa Inggris / LBE) terpotong (*clipped/truncated*), sehingga pengguna tidak dapat membaca opsi jawaban secara utuh dan berisiko salah memilih jawaban saat bermain.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan membuka menu **Lainnya → Mini Game → Tangkap Ikan (LBE)**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu pilih **Mini Game**.
2. Pilih mini game **Tangkap Ikan** (`LBE`).
3. Mulai permainan dan amati teks pilihan jawaban yang muncul pada objek ikan / kartu jawaban.

| Expected Result | Actual Result |
| :--- | :--- |
| Seluruh teks pilihan jawaban tampil utuh, terbaca jelas (dengan *text wrapping* atau penyesuaian ukuran font/wadah), dan tidak terpotong di tepi elemen. | Teks pilihan jawaban terpotong sehingga sebagian kata/kalimat tidak dapat dibaca oleh pemain. |

**Saran Investigasi Teknis:**  
Periksa properti tata letak wadah teks jawaban pada komponen/canvas **Tangkap Ikan** (aktifkan *multi-line text wrapping*, *auto-size text*, atau perlebar *bounding box* objek jawaban agar menampung teks panjang pada layar resolusi standar `1080×2340`).

**Evidence:**
- ⏳ *Pending upload ke folder [`evidence/`](./evidence)* — Target berkas: `evidence/bug18_jawaban_tangkap_ikan_terpotong.mp4` (belum diunggah ke repositori).

---

<a id="bug-19"></a>
### BUG-19 — Production – Tombol Selesai Tidak Berfungsi & Mulai Lagi Tidak Stabil pada Timer / Sesi Fokus – Alat Belajar

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-19` | **Severity** | 🟠 High |
| **Modul** | Alat Belajar (Lainnya) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always (Selesai) / Intermittent (Mulai lagi) |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Alat Belajar — Timer & Sesi Fokus | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat menutup atau menyelesaikan sesi belajar pada fitur **Timer / Sesi Fokus** secara normal, sehingga ringkasan hasil sesi gagal diselesaikan dan kontrol ulang sesi (`Mulai lagi`) tidak andal.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan membuka menu **Lainnya → Alat belajar → Timer** (atau **Sesi fokus**).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu masuk ke **Alat belajar → Timer** (atau **Sesi fokus**).
2. Atur dan mulai sesi fokus.
3. Tekan tombol **Akhiri sesi**.
4. Pada dialog/layar konfirmasi akhir sesi, coba tekan tombol **Selesai**.
5. Coba tekan tombol **Mulai lagi** beberapa kali dan amati responnya.

| Expected Result | Actual Result |
| :--- | :--- |
| Tombol **Selesai** merespon segera untuk mengakhiri sesi fokus (menyimpan progres/ringkasan dan keluar dari sesi), serta tombol **Mulai lagi** selalu mereset dan memulai sesi baru secara konsisten. | Tombol **Selesai** tidak dapat ditekan / tidak merespon; pengguna hanya bisa menekan **Mulai lagi**, yang juga tidak stabil (kadang berfungsi, kadang tidak merespon). |

**Saran Investigasi Teknis:**  
Periksa *state machine* timer/countdown saat status berpindah ke *ended/paused*, pastikan *click listener* tombol **Selesai** tidak tertutup *overlay* atau terblokir kondisi state (`isRunning` / `isFinished`), serta pastikan *debounce* dan reset timer pada tombol **Mulai lagi** berjalan deterministik.

**Evidence:**
- 🎥 [bug19_timer_sesi_fokus_bermasalah.mp4](./evidence/bug19_timer_sesi_fokus_bermasalah.mp4) — Rekaman layar tombol Selesai tidak merespon dan Mulai lagi tidak stabil pada Timer / Sesi Fokus.

---

<a id="bug-20"></a>
### BUG-20 — Production – Filter Search Pencarian Rumus Tidak Berfungsi – Alat Belajar

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-20` | **Severity** | 🟠 High |
| **Modul** | Alat Belajar (Lainnya) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Alat Belajar — Rumus (Formula Pocket) | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat memfilter atau menemukan rumus tertentu secara cepat pada fitur **Rumus / Formula Pocket**, sehingga harus menelusuri seluruh daftar rumus secara manual.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan membuka fitur **Rumus** (melalui **Lainnya → Alat belajar → Rumus** atau **Exercise → Formula Pocket**).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya → Alat belajar → Rumus** (atau **Formula Pocket** di tab **Exercise**).
2. Ketuk kolom pencarian (*search bar*) / filter pencarian rumus.
3. Masukkan kata kunci rumus atau topik yang ingin dicari.
4. Amati perubahan daftar rumus yang ditampilkan.

| Expected Result | Actual Result |
| :--- | :--- |
| Daftar rumus terfilter secara *real-time* menampilkan rumus yang cocok dengan kata kunci pencarian. | Filter pencarian rumus tidak berfungsi (daftar tidak berubah atau pencarian tidak memfilter hasil). |

**Saran Investigasi Teknis:**  
Periksa *binding* `onChangeText` / query state pada search bar **Formula Pocket / Rumus** terhadap fungsi filter daftar rumus lokal maupun API, serta pastikan pencocokan bersifat *case-insensitive* pada judul rumus, kategori subtes, dan kata kunci.

**Evidence:**
- 🎥 [bug20_search_rumus_tidak_berfungsi.mp4](./evidence/bug20_search_rumus_tidak_berfungsi.mp4) — Rekaman layar filter search pencarian rumus tidak memfilter daftar rumus.

---

<a id="bug-21"></a>
### BUG-21 — Production – Tanggal Mulai UTBK Default Salah (21 April, Seharusnya 20 April) – Beranda

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-21` | **Severity** | 🟡 Medium |
| **Modul** | Beranda (Home) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Countdown Exam SNBT & Jadwal Belajar | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Tanggal mulai UTBK-SNBT default pada countdown aplikasi meleset 1 hari (menampilkan **21 April** alih-alih **20 April**), sehingga informasi hitung mundur (`H-`) di **Beranda**, **Exercise**, dan **Jadwal Belajar (Smart Study Scheduler)** tidak akurat dan berpotensi menyesatkan jadwal persiapan pengguna.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan melihat banner hitung mundur UTBK di **Beranda**, **Exercise**, atau menu **Lainnya → Jadwal**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Beranda** (atau **Exercise** / **Lainnya → Jadwal**).
2. Amati tanggal UTBK yang ditampilkan pada widget countdown (`21 APR`).
3. Ketuk widget countdown untuk membuka modal detail **Menuju UTBK-SNBT** dan lihat tanggal hari pertama UTBK yang tercantum.

| Expected Result | Actual Result |
| :--- | :--- |
| Tanggal mulai default UTBK-SNBT menampilkan **20 April** sesuai jadwal mulai resmi, dengan hitung mundur (`H-`) yang disesuaikan. | Aplikasi menampilkan tanggal mulai default UTBK-SNBT sebagai **21 April** (`21 APR` / `Rabu, 21 April 2027`) di Beranda, Exercise, dan Jadwal Belajar. |

**Saran Investigasi Teknis:**  
Perbarui konstanta/konfigurasi remote tanggal default hari pertama UTBK-SNBT dari tanggal `21 April` ke `20 April` (sekaligus pastikan perhitungan selisih hari `H-` konsisten di seluruh zona waktu WIB/WITA/WIT tanpa pergeseran *timezone offset* UTC→WIB yang menyebabkan tanggal bergeser +1 hari).

**Evidence:**
- 🎥 [bug21_tanggal_utbk_salah.mp4](./evidence/bug21_tanggal_utbk_salah.mp4) — Rekaman layar tanggal default UTBK menampilkan `21 April` bukan `20 April`.

---

<a id="bug-22"></a>
### BUG-22 — Production – Card Kategori Strategi di Kartu Pengetahuan Tidak Dapat Dibuka – Alat Belajar

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-22` | **Severity** | 🟠 High |
| **Modul** | Alat Belajar (Lainnya) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Alat Belajar — Kartu Ilmu / Knowledge Collection | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Pengguna tidak dapat membuka maupun membaca isi kartu pada kategori **Strategi** di fitur **Kartu Pengetahuan / Kartu Ilmu**, sehingga koleksi materi strategi pengerjaan soal tidak dapat dimanfaatkan.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan membuka menu **Lainnya → Alat belajar → Kartu ilmu** (Kartu Pengetahuan).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu masuk ke **Alat belajar → Kartu ilmu** (Kartu Pengetahuan).
2. Pilih tab/bagian **Strategi**.
3. Ketuk salah satu card strategi yang tersedia.
4. Amati respon aplikasi.

| Expected Result | Actual Result |
| :--- | :--- |
| Card pada bagian **Strategi** terbuka dan menampilkan detail isi/penjelasan strategi pengerjaan soal. | Card tidak merespon saat diketuk dan tidak dapat dibuka. |

**Saran Investigasi Teknis:**  
Periksa *onClick / onPress handler* dan *route navigation* khusus kategori kartu `Strategi` pada komponen **Knowledge Collection / Kartu Ilmu**, serta pastikan data detail kartu kategori `Strategi` tidak bernilai *null* atau terkunci secara keliru (*isLocked* flag).

**Evidence:**
- 🎥 [bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4](./evidence/bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4) — Rekaman layar card kategori Strategi pada Kartu Pengetahuan tidak merespon saat diketuk.

---

<a id="bug-23"></a>
### BUG-23 — Production – Crash / Malfungsi Tombol pada Fitur Sesi Fokus – Alat Belajar

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-23` | **Severity** | 🟠 High |
| **Modul** | Alat Belajar (Lainnya) | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Alat Belajar — Sesi Fokus (Focus Session) | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Fitur **Sesi fokus** mengalami malfungsi / *crash button* yang sama dengan fitur **Timer** ([BUG-19](#bug-19)) saat pengguna menekan tombol untuk mengakhiri/menyelesaikan atau memulai ulang sesi, sehingga pengguna tidak dapat menyelesaikan sesi fokus dan melihat ringkasan hasil secara normal.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan membuka menu **Lainnya → Alat belajar → Sesi fokus**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**, lalu masuk ke **Alat belajar → Sesi fokus**.
2. Mulai sesi fokus.
3. Tekan tombol **Akhiri sesi**.
4. Coba tekan tombol **Selesai** dan tombol **Mulai lagi**, lalu amati respon aplikasi.

| Expected Result | Actual Result |
| :--- | :--- |
| Tombol **Selesai** berhasil mengakhiri sesi fokus dengan bersih (menampilkan ringkasan/kembali ke menu) dan tombol **Mulai lagi** selalu berfungsi stabil. | Fitur **Sesi fokus** mengalami *crash button* / tombol tidak berfungsi dengan pola yang sama seperti fitur **Timer** ([BUG-19](#bug-19)). |

**Saran Investigasi Teknis:**  
Karena gejala identik dengan [BUG-19](#bug-19) pada fitur **Timer**, periksa komponen *shared timer/session controller* dan dialog konfirmasi akhir sesi yang dipakai bersama oleh **Timer** dan **Sesi fokus** (kemungkinan *shared state machine*, *callback lifecycle*, atau *modal button handler* yang bermasalah di kedua fitur sekaligus).

**Evidence:**
- 🎥 [bug23_sesi_fokus_crash_button.mp4](./evidence/bug23_sesi_fokus_crash_button.mp4) — Rekaman layar malfungsi / *crash button* pada fitur Sesi Fokus.

---

<a id="bug-24"></a>
### BUG-24 — Production – Tombol Back Tidak Kembali ke Fitur Terakhir Dibuka, Melainkan ke Beranda – Global UI

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-24` | **Severity** | 🟡 Medium |
| **Modul** | Global UI | **Priority** | **P2** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Global Navigation — Back Stack | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Alur navigasi terputus dan tidak intuitif karena riwayat halaman (*back stack*) tidak terjaga. Setiap kali pengguna menekan tombol **Back** dari sub-fitur yang dibuka lewat tab lain (seperti **Lainnya**, **Exercise**, atau **Insight**), pengguna langsung dilempar ke **Beranda** dan harus menavigasi ulang dari awal.

**Prasyarat (Preconditions):**  
Pengguna sudah login dan membuka suatu fitur/sub-halaman dari tab selain **Beranda** (misalnya **Lainnya**, **Exercise**, atau **Insight**).

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka salah satu tab selain **Beranda** (mis. **Lainnya**, **Exercise**, atau **Insight**).
2. Masuk ke salah satu sub-fitur di dalamnya.
3. Tekan tombol **Back** (tombol kembali aplikasi atau *system back* Android).
4. Amati halaman tujuan setelah menekan tombol **Back**.

| Expected Result | Actual Result |
| :--- | :--- |
| Aplikasi kembali ke halaman/fitur yang terakhir dibuka sebelumnya (*recent open feature / previous screen in back stack*). | Aplikasi langsung mengarahkan pengguna ke halaman **Beranda**, mengabaikan fitur/tab terakhir yang dibuka. |

**Saran Investigasi Teknis:**  
Periksa konfigurasi *navigation graph / back stack* Android (Compose Navigation / React Navigation / Fragment `BackStackEntry`) serta *custom `OnBackPressedCallback`*. Pastikan aksi **Back** melakukan `popBackStack()` ke rute sebelumnya (*previous route*) alih-alih melakukan *reset* atau navigasi langsung ke `Beranda` (*home route*).

**Evidence:**
- 🎥 [bug24_fitur_back_ke_beranda.mp4](./evidence/bug24_fitur_back_ke_beranda.mp4) — Rekaman layar tombol Back langsung mengarah ke Beranda bukan ke halaman terakhir dibuka.

---

<a id="bug-25"></a>
### BUG-25 — Production – Penamaan dan Empty State "Clan Tanpa PTN" Membingungkan Pengguna – Komunitas

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-25` | **Severity** | 🟢 Low |
| **Modul** | Komunitas (Clan PTN) | **Priority** | **P3** |
| **Environment** | Production — Android (Realme 5 Pro) | **Frekuensi** | Always (saat Target PTN kosong) |
| **Account** | `slsabilatami10@gmail.com` | **Status** | Open |
| **Related Test** | Clan PTN — Empty State & UX Copy | **Tanggal Dilaporkan** | 24 Desember 2026 |

**Dampak (Impact):**  
Penamaan **`Clan Tanpa PTN`** di bawah label **`Clan PTN`** dan teks *"Teman yang memilih Tanpa PTN otomatis masuk ke sini"* membingungkan pengguna—terkesan seperti nama sebuah universitas/pilihan khusus padahal kondisi sebenarnya pengguna belum menetapkan **Target PTN**, serta tidak menyediakan tombol CTA langsung untuk memilih Target PTN.

**Prasyarat (Preconditions):**  
Pengguna sudah login dengan kondisi belum menetapkan kampus target (**Target PTN** kosong), lalu membuka menu **Lainnya → Clan PTN**.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka tab **Lainnya**.
2. Pilih menu **Clan PTN**.
3. Amati judul clan dan teks deskripsi yang tampil di bagian atas halaman.

| Expected Result | Actual Result |
| :--- | :--- |
| Saat Target PTN belum dipilih, halaman menampilkan *empty state* yang jelas (mis. *"Belum ada Target PTN — Pilih kampus impianmu untuk bergabung ke Clan PTN terkait"*) beserta tombol CTA **Pilih Target PTN**, atau nama grup umum yang tidak membingungkan (mis. *"Clan Umum / Pejuang PTN"*). | Halaman menampilkan judul kontradiktif **`Clan PTN` → `Clan Tanpa PTN`** dengan teks *"Teman yang memilih Tanpa PTN otomatis masuk ke sini"* tanpa tombol CTA untuk memilih Target PTN. |

**Saran Investigasi Teknis:**  
Tangani kondisi `targetUniversity == null` pada halaman **Clan PTN** dengan *dedicated empty state* + CTA langsung menuju pengaturan **Kampus Impian / Target PTN**, bukan menempelkan *fallback string* literal `"Tanpa PTN"` ke template `"Clan {nama_ptn}"` dan `"Teman yang memilih {nama_ptn}"`.

**Evidence:**
- 📸 [bug25_clan_tanpa_ptn_membingungkan.jpeg](./evidence/bug25_clan_tanpa_ptn_membingungkan.jpeg) — Tangkapan layar tampilan `Clan PTN` → `Clan Tanpa PTN` tanpa tombol CTA pilih Target PTN.

<p align="left">
  <img src="./evidence/bug25_clan_tanpa_ptn_membingungkan.jpeg" alt="BUG-25 Tampilan Clan Tanpa PTN yang Membingungkan" width="280" />
</p>

---

## 6. Rekomendasi Prioritas Perbaikan

### Fase 1 — P1 (Immediate Fix / Hotfix · 7 Bug)
1. **[BUG-01](#bug-01) (`Critical`) — Registrasi / Mulai Skill Scan:** Perbaiki navigasi klik akhir *Skill Scan* agar alur pendaftaran pengguna baru tidak terblokir (*onboarding blocker*).
2. **[BUG-03](#bug-03) (`Critical`) — Premium / Berlangganan:** Perkuat integrasi *Google Play Billing* di Production serta tambahkan *error handling* dan tombol *retry* (*revenue blocker*).
3. **[BUG-10](#bug-10) (`Critical`) — Mini Game / Campus Run:** Perbaiki deteksi *collision*, *null-safety* pemicu *crash* fatal, serta tombol pemulihan **"↻ Coba Lagi"**.
4. **[BUG-05](#bug-05) (`High`) — Registrasi / Tahun Kelulusan UTBK:** Perbarui opsi tahun kelulusan secara dinamis menjadi `2025, 2026, 2027` agar sesuai ketentuan resmi UTBK.
5. **[BUG-06](#bug-06) (`High`) — Beranda / Target Kampus:** Pisahkan *click listener* kartu *Target Kampus* dari modal hitung mundur UTBK agar langsung membuka detail/pengaturan kampus target.
6. **[BUG-11](#bug-11) (`High`) — Target Kampus / Pencarian Jurusan:** Perbaiki parameter `university_id` dan logika *filtering* API pencarian Target Jurusan agar daftar hasil tampil akurat.
7. **[BUG-13](#bug-13) (`High`) — Exercise / Link Tantangan Teman:** Perbaiki konfigurasi *Deep Link / App Links* dan *API fetching* soal tantangan teman (`Private Challenge`).

### Fase 2 — P2 (Sprint / Rilis Berikutnya · 16 Bug)
8. **[BUG-02](#bug-02) (`High`) — Exercise / Cari Materi UTBK-SNBT:** Perbaiki komponen *TextInput* dan indeks pencarian agar menerima ketikan dan memfilter materi secara akurat.
9. **[BUG-09](#bug-09) (`High`) — Exercise / Bookmark Soal:** Perbaiki fungsi penyimpanan `handleBookmark` dan sinkronisasi *state* agar soal tersimpan dan muncul pada daftar Bookmark.
10. **[BUG-14](#bug-14) (`High`) — Komunitas / Share Link Komunitas:** Perbaiki konfigurasi *Deep Link* dan *route handler* tautan berbagi komunitas/klan.
11. **[BUG-16](#bug-16) (`High`) — Komunitas / Input Nama Sekolah & NPSN:** Perbaiki field input & pencarian Nama Sekolah / NPSN di Profil Komunitas agar pengguna dapat terhubung ke Leaderboard Sekolah.
12. **[BUG-17](#bug-17) (`High`) — Komunitas / Simpan Profil Komunitas:** Perbaiki *click handler*, validasi form, dan endpoint API penyimpanan Profil Komunitas dengan umpan balik sukses/error yang jelas.
13. **[BUG-19](#bug-19) (`High`) — Alat Belajar / Timer:** Perbaiki *state machine* dan *click listener* tombol **Selesai** dan **Mulai lagi** saat mengakhiri sesi pada fitur **Timer**.
14. **[BUG-20](#bug-20) (`High`) — Alat Belajar / Filter Search Rumus:** Perbaiki fungsi pencarian & pemfilteran *case-insensitive* pada halaman **Rumus (Formula Pocket)**.
15. **[BUG-22](#bug-22) (`High`) — Alat Belajar / Kartu Pengetahuan (Strategi):** Perbaiki *click handler* & navigasi detail card pada kategori **Strategi** di fitur **Kartu Ilmu / Kartu Pengetahuan**.
16. **[BUG-23](#bug-23) (`High`) — Alat Belajar / Sesi Fokus:** Perbaiki komponen *shared session controller* yang menyebabkan *crash button* / tombol **Selesai** & **Mulai lagi** bermasalah (identik dengan [BUG-19](#bug-19)).
17. **[BUG-07](#bug-07) (`Medium`) — Beranda / Mapping Misi Terlewat:** Perbaiki sinkronisasi tanggal/status misi pada *mapping perjalanan* agar hari sebelum akun aktif tidak langsung berstatus terlewat.
18. **[BUG-08](#bug-08) (`Medium`) — Exercise / Jumlah Soal Fitur Drill:** Selaraskan jumlah soal yang dimuat dengan label tombol (misal: `50 soal`) atau tampilkan ukuran batch sesi secara eksplisit.
19. **[BUG-12](#bug-12) (`Medium`) — Registrasi / Tes Minat Bakat:** Hapus *auto-switch* saat memilih opsi jawaban dan wajibkan penekanan tombol **"Selanjutnya"**.
20. **[BUG-15](#bug-15) (`Medium`) — Komunitas / Validasi Lokasi (Provinsi & Kota):** Terapkan *cascading dropdown* dan validasi backend agar Kota/Kabupaten selalu sesuai dengan Provinsi yang dipilih.
21. **[BUG-18](#bug-18) (`Medium`) — Mini Game / Tangkap Ikan (LBE):** Perbaiki *wrapping* / ukuran kontainer teks jawaban pada mini game Tangkap Ikan agar tidak terpotong.
22. **[BUG-21](#bug-21) (`Medium`) — Beranda / Tanggal Mulai UTBK:** Perbaiki tanggal mulai default UTBK-SNBT dari `21 April` menjadi `20 April` pada Countdown dan Jadwal Belajar.
23. **[BUG-24](#bug-24) (`Medium`) — Global UI / Navigasi Back Stack:** Perbaiki perilaku tombol **Back** agar kembali ke halaman/fitur terakhir yang dibuka (*recent open feature*) bukan selalu ke **Beranda**.

### Fase 3 — P3 (Backlog / UI Polish · 2 Bug)
24. **[BUG-04](#bug-04) (`Low`) — Global UI / Lokalisasi:** Standarisasi konsistensi bahasa (ID/EN) di seluruh modul aplikasi menggunakan berkas lokalisasi terpusat dan glosarium resmi.
25. **[BUG-25](#bug-25) (`Low`) — Komunitas / Empty State Clan PTN:** Ganti *fallback string* `"Clan Tanpa PTN"` dengan *empty state* yang informatif beserta tombol CTA untuk memilih Target PTN.

---

## 7. Referensi Kriteria Severity, Priority, Frekuensi & Status

### 7.1 Kriteria Severity

| Level Severity | Definisi |
| --- | --- |
| 🔴 **Critical** | Memblokir alur inti bisnis/pengguna (*onboarding*, *monetisasi*, *crash* fatal, atau kehilangan data) tanpa *workaround*. |
| 🟠 **High** | Fitur utama tidak berfungsi sesuai spesifikasi atau melanggar aturan bisnis, namun aplikasi masih dapat digunakan (*ada workaround*). |
| 🟡 **Medium** | Fungsi terganggu sebagian atau menampilkan status/data yang kurang akurat tanpa memblokir fitur inti. |
| 🟢 **Low** | Isu kosmetik, UI minor, tipografi, *copywriting*, atau inkonsistensi bahasa yang tidak memengaruhi fungsionalitas. |

### 7.2 Kriteria Priority

| Level Priority | Definisi |
| --- | --- |
| **P1** | Wajib diperbaiki segera (*hotfix* / prioritas tertinggi sebelum atau saat rilis aktif). |
| **P2** | Dijadwalkan untuk diperbaiki pada sprint atau pembaruan rilis berikutnya. |
| **P3** | Dimasukkan ke backlog untuk peningkatan kualitas dan konsistensi jangka menengah. |

### 7.3 Kriteria Frekuensi (*Reproducibility*)

| Frekuensi | Definisi |
| --- | --- |
| **Always** | Defect selalu muncul 100% setiap kali langkah reproduksi dijalankan. |
| **Intermittent** | Defect muncul tidak menentu atau bergantung pada kondisi/environment/akun tertentu. |
| **Once** | Defect hanya teramati satu kali pada kondisi khusus (mis. sesi login/registrasi pertama). |

### 7.4 Kriteria Status Bug

| Status | Definisi |
| --- | --- |
| **Open** | Bug telah dilaporkan dan terverifikasi QA, menunggu perbaikan dari tim Engineering. |
| **In Progress** | Bug sedang diinvestigasi atau diperbaiki oleh tim Engineering. |
| **Fixed** | Perbaikan telah diimplementasikan dan siap untuk verifikasi ulang (*re-test*) oleh QA. |
| **Verified / Closed** | Perbaikan telah diverifikasi ulang oleh QA pada build target dan dinyatakan selesai. |
