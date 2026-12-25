# Oyen Tembus PTN — QA Bug Report & Onboarding Test Cases

Dokumentasi hasil pengujian **Manual & Automation QA (*Quality Assurance*)** pada aplikasi mobile **Oyen Tembus PTN** (`v1.0.0`, `versionCode=7`) di environment **Production (Android)**. Repositori ini memuat laporan **Test Case Onboarding, Sign-Up & Login (`TC-ONB-001` s.d. `TC-ONB-030`)**, laporan **25 temuan bug (`BUG-01` s.d. `BUG-25`)** lengkap dengan klasifikasi *Severity & Priority*, langkah reproduksi, saran investigasi teknis, serta bukti tangkapan layar dan rekaman layar.

> 📄 **Dokumen Utama:**
> - [**ONBOARDING_TC.md**](./ONBOARDING_TC.md) — Laporan Test Case Onboarding, Sign-Up & Login (*30 Test Cases*: `TC-ONB-001` s.d. `TC-ONB-030` · `20 PASS` · `5 FAIL` · `5 NOT EXECUTED` · `60 screenshot evidence`)
> - [**BUG_REPORT_OYEN_TEMBUS_PTN.md**](./BUG_REPORT_OYEN_TEMBUS_PTN.md) — Laporan Lengkap QA Bug Report (`BUG-01` s.d. `BUG-25`)

---

## Ringkasan Cepat

| Metrik | Nilai |
| --- | --- |
| **Aplikasi** | Oyen Tembus PTN (`ai.oyentembusptn.app`, v1.0.0 / `versionCode=7`) |
| **Environment** | Production — Mobile App (Android) |
| **Perangkat Uji** | Realme 5 Pro (`RMX1971`, `1080×2340`) & Android (Wireless Debug) |
| **Periode Pengujian** | 23–25 Desember 2026 |
| **Akun Pengujian** | `slsabilatami10@gmail.com` (`BUG-01`–`BUG-06`, `BUG-15`–`BUG-25`, Onboarding Automation)<br>`harfymalya@gmail.com` (`BUG-07`)<br>`malyasalsabila12@gmail.com` (`BUG-08`–`BUG-14`) |
| **Onboarding Test Cases** | **30 TC** (`25 Executed`: `20 PASS`, `5 FAIL` / 5 temuan baru + `BUG-01` terkonfirmasi Fixed · `60 PNG evidence`) |
| **Total Temuan Bug Manual** | **25 Bug** (`17/25` lengkap dengan evidence di repositori · `8/25` *pending upload*) |
| **Distribusi Severity** | 🔴 Critical (**3**) · 🟠 High (**13**) · 🟡 Medium (**7**) · 🟢 Low (**2**) |
| **Distribusi Priority** | **P1** (**7**) · **P2** (**16**) · **P3** (**2**) |

---

## Daftar Dokumen Laporan

| Dokumen | Fokus & Cakupan |
| --- | --- |
| [**ONBOARDING_TC.md**](./ONBOARDING_TC.md) | Laporan **Test Case Onboarding, Sign-Up & Login** berisi **30 Test Cases (`TC-ONB-001`–`TC-ONB-030`)** mencakup *Positive, Negative, Boundary, Edge,* dan *Regression*, lengkap dengan hasil eksekusi automation di perangkat Android fisik, 5 temuan bug baru (`NEW-BUG-01`–`NEW-BUG-05`), dan 60 tautan screenshot di [`evidence/onboarding/`](./evidence/onboarding/). |
| [**BUG_REPORT_OYEN_TEMBUS_PTN.md**](./BUG_REPORT_OYEN_TEMBUS_PTN.md) | Laporan standar QA berisi Ringkasan Eksekutif, Informasi Pengujian, Statistik Severity/Priority/Modul, Tabel Ringkas, Detail Reproduksi 25 Bug (`BUG-01`–`BUG-25`), Rekomendasi Prioritas Perbaikan, dan Kriteria Klasifikasi. |

---

## Struktur Repositori

```text
OyenPTN/
├── README.md                                                     # Ringkasan repositori, metrik, tabel bug, & panduan akses laporan
├── ONBOARDING_TC.md                                              # Laporan 30 Test Cases Onboarding, Sign-Up & Login (TC-ONB-001 s.d. TC-ONB-030)
├── BUG_REPORT_OYEN_TEMBUS_PTN.md                                 # Laporan lengkap QA Bug Report (BUG-01 s.d. BUG-25)
└── evidence/
    ├── onboarding/                                               # 60 screenshot evidence terverifikasi untuk ONBOARDING_TC.md (01 s.d. 60)
    ├── bug01_mulai_scan_skill.mp4                                # Evidence BUG-01 — Tombol Skill Scan tidak merespon (Registrasi)
    ├── bug02_cari_materi_exercise.mp4                            # Evidence BUG-02 — Pencarian materi tidak menerima input (Exercise)
    ├── bug03_berlangganan_premium.mp4                            # Evidence BUG-03 — Paket langganan Premium gagal dimuat (Premium)
    ├── bug04_bahasa_tidak_konsisten.mp4                          # Evidence BUG-04 — Bahasa campuran ID/EN tidak konsisten (Global UI)
    ├── bug05_tahun_kelulusan.jpeg                                # Evidence BUG-05 — Opsi tahun lulus 2024–2026 tanpa 2027 (Registrasi)
    ├── bug06_target_kampus.mp4                                   # Evidence BUG-06 — Kartu Target Kampus buka countdown UTBK (Beranda)
    ├── bug07_mapping_misi_terlewat.mp4                           # Evidence BUG-07 — Mapping misi 2 hari langsung terlewat (Beranda)
    ├── bug15_kota_tidak_sesuai_provinsi.mp4                      # Evidence BUG-15 — Input Kota tidak sesuai Provinsi (Komunitas)
    ├── bug16_tidak_bisa_isi_sekolah_npsn.mp4                     # Evidence BUG-16 — Tidak bisa isi Nama Sekolah / NPSN (Komunitas)
    ├── bug17_tidak_dapat_simpan_profil_komunitas.mp4             # Evidence BUG-17 — Gagal menyimpan Profil Komunitas (Komunitas)
    ├── bug19_timer_sesi_fokus_bermasalah.mp4                     # Evidence BUG-19 — Tombol Selesai & Mulai lagi bermasalah (Timer)
    ├── bug20_search_rumus_tidak_berfungsi.mp4                    # Evidence BUG-20 — Filter pencarian Rumus tidak berfungsi (Alat Belajar)
    ├── bug21_tanggal_utbk_salah.mp4                              # Evidence BUG-21 — Tanggal mulai UTBK 21 April vs 20 April (Beranda)
    ├── bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4    # Evidence BUG-22 — Card Strategi di Kartu Ilmu tak bisa dibuka (Alat Belajar)
    ├── bug23_sesi_fokus_crash_button.mp4                         # Evidence BUG-23 — Crash/malfungsi tombol pada Sesi Fokus (Alat Belajar)
    ├── bug24_fitur_back_ke_beranda.mp4                           # Evidence BUG-24 — Tombol Back selalu lompat ke Beranda (Global UI)
    └── bug25_clan_tanpa_ptn_membingungkan.jpeg                   # Evidence BUG-25 — Empty state "Clan Tanpa PTN" membingungkan (Komunitas)
```

> **Catatan Evidence:** Berkas evidence untuk `BUG-08` s.d. `BUG-14` serta `BUG-18` (8 bug) saat ini berstatus *pending upload* ke folder [`evidence/`](./evidence) dan dicatat secara transparan pada laporan utama.

---

## Ringkasan Temuan Bug (BUG-01 s.d. BUG-25)

| ID | Judul | Modul | Severity | Priority | Frekuensi | Status | Evidence |
| --- | --- | --- | :---: | :---: | --- | :---: | :---: |
| [**BUG-01**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01) | Production – Tombol Mulai Skill Scan Tidak Merespon Saat Registrasi – Registrasi | Registrasi | 🔴 Critical | **P1** | Always | Open | [Video](./evidence/bug01_mulai_scan_skill.mp4) |
| [**BUG-02**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-02) | Production – Kolom Pencarian Materi UTBK-SNBT Tidak Menerima Input – Exercise | Exercise | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug02_cari_materi_exercise.mp4) |
| [**BUG-03**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03) | Production – Daftar Paket Langganan Premium Gagal Dimuat – Premium | Premium | 🔴 Critical | **P1** | Intermittent* | Open | [Video](./evidence/bug03_berlangganan_premium.mp4) |
| [**BUG-04**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-04) | Production – Penggunaan Bahasa Tidak Konsisten (Campuran ID/EN) – Global UI | Global UI | 🟢 Low | **P3** | Always | Open | [Video](./evidence/bug04_bahasa_tidak_konsisten.mp4) |
| [**BUG-05**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-05) | Production – Opsi Tahun Kelulusan Tidak Sesuai Ketentuan Angkatan UTBK – Registrasi | Registrasi | 🟠 High | **P1** | Always | Open | [Screenshot](./evidence/bug05_tahun_kelulusan.jpeg) |
| [**BUG-06**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-06) | Production – Kartu Target Kampus Membuka Hitung Mundur UTBK – Beranda | Beranda | 🟠 High | **P1** | Always | Open | [Video](./evidence/bug06_target_kampus.mp4) |
| [**BUG-07**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07) | Production – Mapping Misi Langsung Berstatus Terlewat Saat Login Kembali – Beranda | Beranda | 🟡 Medium | **P2** | Once | Open | [Video](./evidence/bug07_mapping_misi_terlewat.mp4) |
| [**BUG-08**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-08) | Production – Ketidaksesuaian Jumlah Soal pada Fitur Drill (Label 50, Muat 10) – Exercise | Exercise | 🟡 Medium | **P2** | Always | Open | *Pending upload* |
| [**BUG-09**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-09) | Production – Fitur Bookmark Soal Tidak Berfungsi – Exercise | Exercise | 🟠 High | **P2** | Always | Open | *Pending upload* |
| [**BUG-10**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-10) | Production – Kegagalan Mekanika Collision & Crash Fatal pada Campus Run – Mini Game | Mini Game | 🔴 Critical | **P1** | Always | Open | *Pending upload* |
| [**BUG-11**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-11) | Production – Pencarian Target Jurusan Tidak Memunculkan Hasil – Target Kampus | Target Kampus | 🟠 High | **P1** | Always | Open | *Pending upload* |
| [**BUG-12**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-12) | Production – Auto-Switch ke Soal Berikutnya Tanpa Menekan Selanjutnya – Tes Minat Bakat | Registrasi | 🟡 Medium | **P2** | Always | Open | *Pending upload* |
| [**BUG-13**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-13) | Production – Link Tantangan Teman Tidak Berfungsi (Gagal Memuat Soal) – Exercise | Exercise | 🟠 High | **P1** | Always | Open | *Pending upload* |
| [**BUG-14**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14) | Production – Share Link Komunitas Tidak Berfungsi – Komunitas | Komunitas | 🟠 High | **P2** | Always | Open | *Pending upload* |
| [**BUG-15**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-15) | Production – Dapat Mengisi Kota yang Tidak Sesuai dengan Provinsi – Komunitas | Komunitas | 🟡 Medium | **P2** | Always | Open | [Video](./evidence/bug15_kota_tidak_sesuai_provinsi.mp4) |
| [**BUG-16**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-16) | Production – Tidak Bisa Mengisi Nama Sekolah maupun NPSN di Profil Komunitas – Komunitas | Komunitas | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug16_tidak_bisa_isi_sekolah_npsn.mp4) |
| [**BUG-17**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-17) | Production – Tidak Dapat Menyimpan Profil Komunitas – Komunitas | Komunitas | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug17_tidak_dapat_simpan_profil_komunitas.mp4) |
| [**BUG-18**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-18) | Production – Teks Jawaban pada Mini Game Tangkap Ikan Terpotong – Mini Game | Mini Game | 🟡 Medium | **P2** | Always | Open | *Pending upload* |
| [**BUG-19**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-19) | Production – Tombol Selesai Tidak Berfungsi & Mulai Lagi Tidak Stabil pada Timer / Sesi Fokus – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always / Intermittent | Open | [Video](./evidence/bug19_timer_sesi_fokus_bermasalah.mp4) |
| [**BUG-20**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-20) | Production – Filter Search Pencarian Rumus Tidak Berfungsi – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug20_search_rumus_tidak_berfungsi.mp4) |
| [**BUG-21**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-21) | Production – Tanggal Mulai UTBK Default Salah (21 April, Seharusnya 20 April) – Beranda | Beranda | 🟡 Medium | **P2** | Always | Open | [Video](./evidence/bug21_tanggal_utbk_salah.mp4) |
| [**BUG-22**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-22) | Production – Card Kategori Strategi di Kartu Pengetahuan Tidak Dapat Dibuka – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4) |
| [**BUG-23**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-23) | Production – Crash / Malfungsi Tombol pada Fitur Sesi Fokus – Alat Belajar | Alat Belajar | 🟠 High | **P2** | Always | Open | [Video](./evidence/bug23_sesi_fokus_crash_button.mp4) |
| [**BUG-24**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-24) | Production – Tombol Back Tidak Kembali ke Fitur Terakhir Dibuka, Melainkan ke Beranda – Global UI | Global UI | 🟡 Medium | **P2** | Always | Open | [Video](./evidence/bug24_fitur_back_ke_beranda.mp4) |
| [**BUG-25**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-25) | Production – Penamaan dan Empty State "Clan Tanpa PTN" Membingungkan Pengguna – Komunitas | Komunitas | 🟢 Low | **P3** | Always (saat Target PTN kosong) | Open | [Screenshot](./evidence/bug25_clan_tanpa_ptn_membingungkan.jpeg) |

---

## Ketentuan & Standar Penulisan Bug Report

Untuk menjaga konsistensi dan kejelasan laporan QA di repositori ini, setiap temuan bug wajib mengikuti standar berikut:

1. **Format ID & Judul:**  
   `BUG-XX — <Environment> – <Ringkasan Masalah Spesifik> – <Modul>`  
   *(Contoh: `BUG-06 — Production – Kartu Target Kampus Membuka Hitung Mundur UTBK – Beranda`)*
2. **Komponen Wajib Setiap Bug:**
   - **Tabel Metadata:** `Bug ID`, `Severity`, `Modul`, `Priority`, `Environment`, `Frekuensi`, `Account`, `Status`, `Related Test`, `Tanggal Dilaporkan`.
   - **Dampak (*Impact*):** Penjelasan dampak terhadap pengguna maupun tujuan bisnis.
   - **Prasyarat (*Preconditions*):** Kondisi akun, halaman, atau data sebelum langkah reproduksi dimulai.
   - **Langkah Reproduksi (*Steps to Reproduce*):** Urutan langkah bernomor yang deterministik dan mudah diikuti ulang.
   - **Tabel *Expected Result* vs. *Actual Result*:** Perbandingan eksplisit antara perilaku yang diharapkan dan perilaku aktual.
   - **Saran Investigasi Teknis:** Petunjuk awal bagi tim Engineering untuk mempercepat *root cause analysis*.
   - **Evidence:** Tautan relatif menuju berkas di folder [`evidence/`](./evidence) (tidak diperbolehkan memakai path lokal `file:///`).
3. **Konvensi Penamaan File Evidence:**  
   `evidence/bug<NN>_<deskripsi_singkat_snake_case>.<mp4|jpeg|png>`
4. **Klasifikasi Severity & Priority:**
   - **Severity:** 🔴 `Critical` (blocker/crash fatal) · 🟠 `High` (fitur utama rusak / langgar aturan bisnis) · 🟡 `Medium` (fungsi terganggu sebagian / data tidak akurat) · 🟢 `Low` (kosmetik / UX copy / bahasa).
   - **Priority:** `P1` (Immediate Fix / Hotfix) · `P2` (Sprint / Rilis Berikutnya) · `P3` (Backlog / UI Polish).

---

## Cara Mengakses Laporan & Evidence

1. Buka [**ONBOARDING_TC.md**](./ONBOARDING_TC.md) untuk melihat laporan lengkap **30 Test Cases Onboarding, Sign-Up & Login (`TC-ONB-001`–`TC-ONB-030`)** beserta 60 screenshot evidence di [`evidence/onboarding/`](./evidence/onboarding/).
2. Buka [**BUG_REPORT_OYEN_TEMBUS_PTN.md**](./BUG_REPORT_OYEN_TEMBUS_PTN.md) untuk membaca ringkasan eksekutif, distribusi statistik, detail reproduksi 25 bug, saran investigasi teknis, serta rencana prioritas perbaikan.
3. Klik tautan pada kolom **ID** di tabel ringkasan untuk langsung melompat ke detail bug terkait.
4. Klik tautan pada kolom **Evidence** untuk membuka tangkapan layar (`.png`/`.jpeg`) atau rekaman layar (`.mp4`) dari folder [`evidence/`](./evidence).
