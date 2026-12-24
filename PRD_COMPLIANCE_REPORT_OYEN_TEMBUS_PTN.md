# PRD Compliance Audit Report — Oyen Tembus PTN (Mobile App)

> **Status Laporan:** Final — Live PRD Compliance Audit (Production)  
> **Aplikasi:** Oyen Tembus PTN (`ai.oyentembusptn.app`, v1.0.0 / `versionCode=7`)  
> **Perangkat Uji:** Realme 5 Pro (`RMX1971`) — Android (`1080×2340`)  
> **Tanggal Audit:** 24 Desember 2026  
> **Status Kepatuhan:** ⚠️ **Partially Compliant (~75–80% Kesesuaian Struktural · Belum Siap Rilis Penuh)**  
> **Dokumen Terkait:** [README.md](./README.md) · [BUG_REPORT_OYEN_TEMBUS_PTN.md](./BUG_REPORT_OYEN_TEMBUS_PTN.md)

---

## Daftar Isi

1. [Pendahuluan & Metodologi Audit](#1-pendahuluan--metodologi-audit)
2. [Ringkasan Eksekutif (Executive Summary)](#2-ringkasan-eksekutif-executive-summary)
3. [Audit Detail per Bagian PRD](#3-audit-detail-per-bagian-prd)
4. [Matriks Korelasi Bug QA terhadap Persyaratan PRD](#4-matriks-korelasi-bug-qa-terhadap-persyaratan-prd)
5. [Ringkasan Gap Spesifikasi (Keputusan Produk vs Engineering)](#5-ringkasan-gap-spesifikasi-keputusan-produk-vs-engineering)
6. [Rencana Aksi & Prioritas Perbaikan](#6-rencana-aksi--prioritas-perbaikan)

---

## 1. Pendahuluan & Metodologi Audit

Dokumen ini menyajikan hasil audit kesesuaian (*PRD Compliance Audit*) antara aplikasi mobile **Oyen Tembus PTN** yang berjalan di environment **Production (Android)** terhadap spesifikasi **Product Requirements Document (PRD) Oyen Tembus PTN v1.0 (114 halaman)**, serta mengkorelasikannya dengan temuan pengujian QA di [**BUG_REPORT_OYEN_TEMBUS_PTN.md**](./BUG_REPORT_OYEN_TEMBUS_PTN.md).

### Informasi Lingkungan & Cakupan Audit

| Atribut | Nilai |
| --- | --- |
| **Aplikasi** | Oyen Tembus PTN (`ai.oyentembusptn.app`) |
| **Versi Build** | `v1.0.0` (`versionCode=7`, `minSdk=24`, `targetSdk=36`) |
| **Perangkat Uji** | Realme 5 Pro (`RMX1971`, Android, resolusi `1080×2340`) |
| **Akun Pengujian Live** | `slsabilatami10@gmail.com` (`salsabila utami` · Level 2 Pemula) |
| **Tanggal Audit** | 24 Desember 2026 |
| **Dokumen Referensi** | PRD Oyen Tembus PTN v1.0 (114 halaman) & [BUG_REPORT_OYEN_TEMBUS_PTN.md](./BUG_REPORT_OYEN_TEMBUS_PTN.md) |
| **Metode Verifikasi** | Inspeksi *live UI hierarchy* verbatim (`adb uiautomator dump`), ekstraksi teks WinRT OCR pada layar beranimasi kontinu, navigasi interaktif ke seluruh 5 tab utama dan sub-layar kunci, serta validasi silang terhadap 25 bug produksi (`BUG-01` s.d. `BUG-25`). |

---

## 2. Ringkasan Eksekutif (Executive Summary)

### Status Kepatuhan Keseluruhan: ⚠️ **Partially Compliant (~75–80% Kesesuaian Struktural · Belum Siap Rilis Penuh)**

Secara arsitektur dan cakupan fitur UTBK-SNBT, implementasi aplikasi **Oyen Tembus PTN v1.0.0** memiliki kesesuaian yang kuat terhadap struktur PRD v1.0—seluruh 5 tab navigasi utama, 4 mode Exercise, 4 pilar Oyen Insight, sistem gamifikasi global, serta seluruh 11 fitur tambahan (*Additional Features*) telah hadir di dalam aplikasi.

Namun, aplikasi **belum sepenuhnya sesuai dengan PRD** karena dua kategori hambatan utama:
1. **Cakupan PRD Belum Lengkap / Berubah dari Spesifikasi (*Spec Gaps & Divergences*)**:
   - 4 dari 5 kategori ujian (`Ujian Mandiri`, `Kedinasan`, `TKA SMA`, `TKA Mata Pelajaran Pilihan`) masih berstatus **`Segera`** (*Coming Soon*).
   - Modul `Premium` tidak memiliki bagian **`Testimoni`** (PRD Premium §6), memindahkan **`Daily Reward`** ke tab `Lainnya` dengan tabel hadiah yang berbeda total dari PRD, menggunakan hadiah kosmetik stiker pada **`Paw Spin`**, serta menamai asisten AI sebagai **`Tanya Oyen`** alih-alih **`Navi`**.
   - Mini game lintas-subtes **`Oyen Adventure`** (PRD Mini Games) belum tersedia, meskipun aplikasi menambahkan 14 mini game per-subtes di luar PRD (total 16 mini game).
2. **Defek Fungsional Kritis & Tinggi (*Release-Blocking QA Bugs*)**:
   - Terdapat **25 bug produksi** terverifikasi ([BUG-01](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01) s.d. [BUG-25](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-25)), termasuk *blocker* registrasi Skill Scan, *crash* fatal pada mini game `Campus Run`, teks jawaban terpotong di mini game `Tangkap Ikan`, kegagalan *tap* `Target kampus` & tanggal mulai UTBK salah (`21 April` vs `20 April`) di Beranda, fitur `Bookmark` tidak berfungsi, pencarian Target Jurusan kosong, kegagalan simpan & validasi `Profil komunitas` (Provinsi–Kota, Nama Sekolah/NPSN), *empty state* membingungkan `"Clan Tanpa PTN"`, *crash button* / tombol `Selesai` & `Mulai lagi` bermasalah pada `Timer` dan `Sesi fokus`, pencarian `Rumus` tidak berfungsi, card `Strategi` pada `Kartu ilmu` tidak dapat dibuka, tombol `Back` melompat ke `Beranda`, serta tautan tantangan teman dan berbagi komunitas yang rusak.

### Matriks Ringkasan Kepatuhan per Modul PRD

| # | Modul PRD | Status Kepatuhan | Skor Estimasi | Bug QA Terkait | Catatan Utama |
| :-: | --- | :---: | :-: | --- | --- |
| 1 | **Arsitektur Informasi & Navigasi (§3.1)** | ⚠️ Partial (Bugged) | 85% | [BUG-04](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-04), [BUG-24](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-24) | 5 tab utama lengkap; Profil & Pengaturan di `Lainnya`; tombol `Back` langsung ke `Beranda` bukan halaman sebelumnya; label campuran ID/EN. |
| 2 | **Auth, Onboarding & Skill Scan (§4–5)** | ❌ Broken / Partial | 50% | [BUG-01](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01), [BUG-05](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-05) | Blocker setelah Skill Scan saat registrasi; pilihan tahun kelulusan hanya `2024–2026` (tanpa `2027`). |
| 3 | **Home / Beranda & Countdown (Home §1–11)** | ⚠️ Partial (Bugged) | 75% | [BUG-06](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-06), [BUG-07](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07), [BUG-21](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-21) | Learning Journey vertikal & Countdown hadir; ketuk `Target kampus` buka Countdown & tanggal UTBK salah (`21 April` vs `20 April`). |
| 4 | **Learning Center (Learning Center §1–7)** | ⚠️ Partial | 70% | [BUG-02](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-02), [BUG-08](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-08), [BUG-09](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-09) | Hanya `UTBK SNBT` aktif (4 kategori lain `Segera`); Bookmark rusak & ketidaksesuaian jumlah soal drill. |
| 5 | **Exercise — 4 Mode Utama** | ⚠️ Partial | 80% | [BUG-13](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-13) | `Mini Tryout`, `Full Tryout` (`TO Akbar`), `Clash`, dan `PawPlay` tersedia; link tantangan teman rusak. |
| 6 | **Oyen Insight (Insight §1–4)** | ✅ Mostly Compliant | 90% | [BUG-11](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-11), [BUG-12](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-12) | `Performa`, `Riwayat`, `Leaderboard`, dan `PTN` sangat sesuai PRD; pencarian Jurusan & auto-switch Minat Bakat bermasalah. |
| 7 | **Premium (Premium §1–9)** | ⚠️ Partial (Divergent) | 65% | [BUG-03](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03)* | Paket langganan termuat pada sesi live ini (`Rp 98rb / 219rb / 319rb`), tetapi `Testimoni` hilang, hadiah `Daily Reward`/`Paw Spin` berubah, & nama AI bukan `Navi`. |
| 8 | **Menu Lainnya & Mini Games** | ⚠️ Partial (Crash) | 75% | [BUG-10](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-10), [BUG-14](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14), [BUG-15](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-15), [BUG-16](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-16), [BUG-17](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-17), [BUG-18](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-18), [BUG-25](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-25) | 16 mini game hadir (melebihi PRD), namun `Oyen Adventure` absen, `Campus Run` crash fatal, teks `Tangkap Ikan` terpotong, serta `Profil komunitas` & `Clan Tanpa PTN` bermasalah. |
| 9 | **Global Gamification System (§1–5)** | ✅ Mostly Compliant | 90% | [BUG-07](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07) | XP, Level, Streak + Freeze, Liga, dan Badge sesuai PRD; strip 7 hari menandai hari sebelum daftar sebagai `terlewat`. |
| 10 | **11 Additional Features (§1–11)** | ⚠️ Implemented (Bugged) | 70% | [BUG-09](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-09), [BUG-14](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14), [BUG-19](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-19), [BUG-20](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-20), [BUG-22](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-22), [BUG-23](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-23) | Seluruh 11 alat belajar tersedia di UI, namun `Timer`, `Sesi fokus`, search `Rumus`, `Kartu ilmu` (Strategi), & `Share` bermasalah. |

> \* **Catatan verifikasi live untuk [BUG-03](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03):** Pada sesi audit live tanggal 24 Des 2026 (`v1.0.0`, `versionCode=7`), menekan `Aktifkan Premium` berhasil memuat 3 paket Google Play Billing (`Bulanan Rp 98.000`, `3 Bulan Rp 219.000`, `6 Bulan Rp 319.000`). Indikasi bahwa `BUG-03` bersifat *environment/account-dependent* (kegagalan fetch SKU Play Billing) atau telah diperbaiki di sisi backend Play Console, namun tetap perlu *error state* / *retry UI* yang jelas.

---

## 3. Audit Detail per Bagian PRD

### 3.1 Arsitektur Informasi & Navigasi Utama (PRD §3.1)

**Spesifikasi PRD:** 5 menu utama (`Home`, `Exercise`, `Insight`, `Premium`, `Menu lainnya`), dengan Home memuat Profile, Learning Journey Map, Target PTN, persentase progres, Timer SNBT, serta Pengaturan & Notifikasi.

**Temuan Live (`uiautomator` XML):**
- ✅ **5 tab navigasi bawah identik** secara struktur pada koordinat `y = 2024..2152`:
  1. `Beranda` `[0,2024][216,2152]`
  2. `Exercise` `[216,2024][432,2152]`
  3. `Insight` `[432,2024][648,2152]`
  4. `Premium` `[648,2024][864,2152]`
  5. `Lainnya` `[864,2024][1080,2152]`
- ⚠️ **Pergeseran penempatan IA minor:** Profil pengguna (`salsabila utami`, `Level 2 · Pemula`), pengaturan (`Pengaturan`), dan manajemen akun (`Keluar`, `Hapus akun`) ditempatkan di tab **`Lainnya`** bukan di dalam **`Beranda`**. Secara UX hal ini rapi, tetapi berbeda sedikit dari rincian §3.1.
- ⚠️ **Inkonsistensi bahasa ([BUG-04](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-04)):** UI mencampur istilah Bahasa Indonesia dan Bahasa Inggris secara tidak konsisten (`Beranda` & `Lainnya` berdampingan dengan `Exercise`, `Insight`, `Premium`; `Kartu ilmu`, `Catatan`, `Coretan` berdampingan dengan `Bookmark`, `Formula Pocket`, `Flashcard`, `Progress`, `Badge`, `Private Challenge`, `Learning Progress`, `Daily PTN`).
- ⚠️ **Defek Navigasi Back Stack ([BUG-24](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-24) — Direproduksi Live):** Menekan tombol **Back** dari sub-fitur/modal tidak mengembalikan pengguna ke fitur terakhir yang dibuka (*recent open feature*), melainkan langsung melompat ke **`Beranda`**.

---

### 3.2 Autentikasi, Onboarding & Oyen Skill Scan (PRD §4–5)

**Spesifikasi PRD:** Splash, Welcome, Register/Login (Email + Google Sign-In), Onboarding (`Personal Information` termasuk tahun kelulusan, `Exam Goal`, `Target University`, `Study Preferences`), `Oyen Skill Scan` & `Diagnostic Test`, `Notification Preferences`, dan `Choose Your Widgets` (`Learning Progress` & `Daily PTN`).

**Temuan Live & QA:**
- ✅ **Data-guard & CTA Skill Scan:** `Beranda` menampilkan CTA `Coba Oyen Skill Scan untuk tahu mulai dari mana` serta mengunci prediksi skor sebelum data cukup (`Prediksi skor terkunci — Jawab 3 soal di tiap subtes 2/7 siap`), selaras dengan aturan PRD agar sistem tidak melabeli kemampuan sebelum data valid.
- ✅ **Widget / Preferensi Notifikasi (§5.8–5.9):** Di `Lainnya -> Pengaturan`, terdapat dua entri sesuai nama PRD: `Learning Progress` (*"Tantangan hari ini, streak, XP, dan progres belajarmu"*) dan `Daily PTN` (*"Kampus impian, target skor, dan seberapa dekat kamu"*), ditambah kontrol `Suara`, `Getar`, dan `Izin AI (Diberikan 23 Desember 2026)`.
- ❌ **Blocker Kritis ([BUG-01](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01)):** Pengguna baru yang menyelesaikan alur Skill Scan saat registrasi tidak dapat melanjutkan ke Beranda (tombol lanjut tidak merespon).
- ❌ **Data Tahun Kelulusan Usang ([BUG-05](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-05)):** Pilihan tahun kelulusan pada registrasi hanya menampilkan `2024`, `2025`, dan `2026` (angkatan `2027` tidak tersedia), melanggar ketentuan 3 angkatan peserta UTBK-SNBT.

---

### 3.3 Home / Beranda — Personalized Learning Journey & Countdown (PRD Home §1–11)

**Spesifikasi PRD:** Peta perjalanan belajar vertikal ala Duolingo (`Program → Subtes → Chapter → Unit → Lesson → Practice`), status node (`Locked`, `Available`, `In Progress`, `Completed`, `Passed by Assessment`, `Mastered`), indikator cakar kucing, Mastery Check untuk skip materi, tombol lanjut belajar, dan Countdown Exam SNBT yang membuka Smart Study Scheduler & sinkronisasi Google Calendar.

**Temuan Live (WinRT OCR + `uiautomator` modal):**
- ✅ **Learning Journey Map vertikal aktif:** Menampilkan urutan node harian & mingguan (`Sabtu`, `Minggu, 27 Des`), kombinasi `Video` + `Latihan` bertingkat kesulitan (`Video 3 Mudah`, `Latihan 2 Mudah`, `Video 4 Sedang`, `Latihan 4 Sedang`, `Latihan 6 Sulit`, `Challenge`), `Peti misi` (`Terbuka besok` / `Terbuka Sabtu, 26 Des` / `Terbuka Minggu, 27 Des`), tombol cepat `Lanjut belajar`, floating `Tanya Oyen`, serta status sinkronisasi offline `Tersinkron 15.42`.
- ✅ **Countdown Exam SNBT (§11) lengkap:** Menampilkan `21 APR · 118 hari lagi` (`H-118`). Saat diketuk, membuka modal **`Menuju UTBK-SNBT`** berisi:
  - `16 minggu 6 hari lagi · Rabu, 21 April 2027`
  - Tombol `Lihat jadwal belajar` (membuka Smart Study Scheduler)
  - Tombol `Ubah tanggal UTBK-ku`
  - Tombol `Tambah hari ujian ke kalender`
  - Tombol `Tambah jadwal belajar (Sen, Sel, Rab, Kam, Jum, Sab, Min, 19:00)`
- ❌ **Defek Target Kampus ([BUG-06](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-06) — Direproduksi Live):** Mengetuk area `Target kampus` pada header Beranda (`[70,275]`, tap di `(350, 290)`) justru memicu modal **`Menuju UTBK-SNBT`** (countdown) alih-alih membuka halaman pengaturan/detail Target Kampus.
- ⚠️ **Defek Tanggal Mulai UTBK ([BUG-21](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-21) — Direproduksi Live):** Tanggal default mulai UTBK ditampilkan sebagai **`21 April`** (`21 APR`, `Rabu, 21 April 2027`) di Beranda, Exercise, dan Jadwal Belajar, padahal seharusnya mulai **`20 April`**.

---

### 3.4 Learning Center (PRD Learning Center §1–7)

**Spesifikasi PRD:** 5 kategori pembelajaran (`UTBK SNBT`, `Ujian Mandiri`, `Kedinasan`, `TKA SMA`, `TKA Mata Pelajaran Pilihan`), modul per subtes, pencarian materi, filter tingkat kesulitan & status penguasaan, riwayat belajar, bookmark, video, catatan, Formula Pocket, dan Flashcards.

**Temuan Live (`tab2_exercise_p1.xml`, `sub_ex_categories.xml`, `sub2_ex_search_pecahan.xml`):**
- ✅ **Struktur Learning Center UTBK-SNBT lengkap:**
  - Header: Dropdown `Kategori pembelajaran: UTBK SNBT`, Countdown `118 hari lagi menuju UTBK, Rabu, 21 April 2027`, tombol `Riwayat belajar`, kolom pencarian `Cari materi UTBK SNBT`.
  - Kartu subtes dengan penghitung progres soal: `Fundamental (0/156)`, `Pengetahuan Kuantitatif (47/898)`, `Penalaran Matematika (15/643)`, `Penalaran Umum (2/410)`, `Literasi Bahasa Indonesia (0/358)`, dst.
  - Filter kesulitan & status: `Semua`, `Mudah`, `Sedang`, `Sulit`, `Belum mulai`.
  - Daftar topik (`Rata-rata & jumlah data 11/63`, `Persamaan linear 11/59`, `Pecahan & desimal 1/36`, `Lihat 15 topik lainnya`).
  - Bar `Alat belajar`: `Bookmark`, `Video`, `Catatan`, `Formula Pocket`.
- ⚠️ **Gap Kategori Ujian (PRD §2):** Di dropdown `Kategori pembelajaran`, 4 dari 5 kategori berstatus **`Segera`**:
  - `UTBK SNBT` (Aktif)
  - `Ujian Mandiri, Segera`
  - `Kedinasan, Segera`
  - `TKA SMA, Segera`
  - `TKA Mata Pelajaran Pilihan, Segera`
- ❌ **Bug Fungsional Terkonfirmasi:**
  - [BUG-02](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-02) (Pencarian materi): Pada tes live kata kunci `"pecahan"`, sistem menampilkan hasil (`Pecahan sebagai bagian`, `Persamaan linear`, `Pecahan & desimal`, `Sifat bilangan, FPB & KPK`) dengan chip filter `Semua`, `Paket soal`, `Topik`; namun hasil masih menyertakan topik yang tidak mengandung kata kunci secara langsung dan laporan QA mencatat kegagalan pencarian pada kata kunci tertentu (seperti `"Logika"`).
  - [BUG-08](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-08): Fitur Drill hanya memuat 10 soal meskipun label UI menyatakan `50 soal`.
  - [BUG-09](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-09): Fitur `Bookmark` tidak berfungsi menyimpan/menampilkan soal yang ditandai.

---

### 3.5 Exercise — 4 Mode Utama (PRD Exercise)

**Spesifikasi PRD:** 4 mode utama (`Mini Tryout`, `Full Tryout` termasuk `TO Akbar`, `Clash`, dan `PawPlay`) dengan cakupan multi-ujian (`UTBK SNBT`, `Ujian Mandiri`, `Kedinasan`, `TKA`).

**Temuan Live (`sub_ex_full_to.xml`, `sub_ex_full_tryout_real.png` OCR, `tab2_exercise_p2.xml`, `sub_ex_pawplay_real.xml`):**
- ✅ **`Mini Tryout`**:
  - **`Daily TO · Kamis, 24 Des`** (`Gratis`): `Pengetahuan Kuantitatif` — `20 soal · 20 menit · tingkat sulit · format dan waktu asli SNBT. Dipilih Oyen sesuai jadwal, sama untuk semua peserta hari ini.` (Sesuai aturan PRD: ditentukan Oyen, percobaan pertama masuk peringkat harian, pengulangan jadi latihan).
  - Jadwal rotasi 7 hari: `Sen PU`, `Sel PPU`, `Rab PBM`, `Kam PK`, `Jum LBI`, `Sab LBE`, `Min PM` + countdown `Berikutnya LBI dibuka dalam 8:18:05`.
  - `Latihan cepat`: `Subject Challenge` (`Sisa 3 dari 3 sesi gratis hari ini · 5 soal`) & `Freestyle` (`Sisa 1 dari 3 sesi gratis hari ini · maks 10 soal`).
- ✅ **`Full Tryout`**:
  - Banner **`TO Akbar · Sedang berlangsung`**: `Tryout Mingguan SNBT #42` dengan timer hitung mundur `02 Hari 08 Jam 16 Menit 04 Detik`.
  - Tab kategori: `UTBK SNBT`, `Ujian Mandiri`, `Kedinasan`, `TKA`.
  - Paket `Premium Oyen` (`1x gratis`): `Simulasi SNBT` (`7 subtes · 160 soal · 3 jam 15 menit`).
- ✅ **`Clash`**:
  - Kartu duel: `Kamu` vs `Rival Oyen` — *"Duel langsung lawan Rival Oyen yang selevel, atau tantang temanmu."* (`10 soal`, `20 dtk per soal`, `+50 bonus cepat`).
- ✅ **`PawPlay`**:
  - Kartu mode: *"Latihan bebas per subtes dan tingkat kesulitan, kumpulkan cakar."*
- ❌ **Defek & Gap:**
  - [BUG-13](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-13): Tautan tantangan teman (`Private Challenge`) gagal memuat soal saat dibuka oleh teman.
  - Paket Full Tryout untuk `Ujian Mandiri`, `Kedinasan`, dan `TKA` belum tersedia secara penuh.

---

### 3.6 Oyen Insight (PRD Insight §1–4)

**Spesifikasi PRD:** 4 sub-menu utama (`Performa`, `Riwayat Aktivitas`, `Leaderboard`, `PTN Insight`) dengan pemisahan ketat antara evaluasi kemampuan akademik (`Performa`) dan log aktivitas (`Riwayat`), pemisahan leaderboard XP vs skor TO, serta rekomendasi jurusan berbasis akademik + Tes Minat Bakat.

**Temuan Live (`tab3_insight_p1..p3.xml`, `sub_ins_riwayat.xml`, `sub_ins_leaderboard.xml`, `sub_ins_ptn.xml`, `sub2_ptn_snbp.xml`, `sub2_ptn_jurusan.xml`):**
- ✅ **`Performa`**:
  - Ringkasan naratif Oyen (bukan sekadar angka, sesuai PRD): *"Akurasimu 60%. Pengetahuan dan Pemahaman Umum masih jadi yang paling perlu diperkuat. Langkah berikutnya: Makna imbuhan & kata turunan (Pengetahuan dan Pemahaman Umum)."* + CTA `Latih topik ini` & `Bahas dengan Tutor Oyen`.
  - Filter periode lengkap: `7 hari`, `30 hari`, `Semua`.
  - Metrik ringkasan: `Akurasi 60%`, `Soal dikerjakan: 40`, `Rata-rata per soal: 15 dtk`, `Penguasaan materi: 25%`, grafik `Akurasi per hari latihan`.
  - `Peta penguasaan materi` seluruh 7 subtes SNBT (`PU 0%`, `PPU 29%`, `PBM 28%`, `PK 28%`, `LBI Belum mulai`, `LBE 42%`, `PM 19%`) + tombol `Detail`.
  - Kartu **`Oyen Insight`** Premium (`0 kekuatan dan 1 area perbaikan ditemukan Oyen`) dan **`Jurnal Soal`** (`Soal salah, benar, ditandai, dan dilewati`).
- ✅ **`Riwayat`**:
  - 4 tab mode sesuai PRD: `Clash`, `PawPlay`, `Mini TO`, `Tryout`.
  - 5 filter periode sesuai PRD: `7 hari`, `30 hari`, `3 bulan`, `6 bulan`, `Semua`.
  - Empty state informatif (*"Belum ada pertandingan Clash"* bukan angka 0 menyesatkan, sesuai aturan PRD halaman 88).
- ✅ **`Leaderboard`**:
  - Kartu liga mingguan (`LIGA MINGGU INI · Liga Kuarsa · Peringkat 4 dari 5 · 113 XP minggu ini` + `Buka Liga`).
  - 5 kategori papan peringkat sesuai PRD: `Global`, `Sekolah`, `Clash`, `Tryout`, `PawPlay` — memisahkan XP dan skor Tryout sesuai PRD.
- ✅ **`PTN`**:
  - Banner `Lanjutkan Tes Minat Bakat (Terjawab 22 dari 30)` + `Lanjut`.
  - 3 sub-tab sesuai PRD:
    - `Kampus`: `Kampus Impian` (`0 DARI 5 PILIHAN`, `Tambah pilihan`).
    - `SNBP`: `Analisis peluang SNBP` (*"Isi minimal 6 nilai dari 2 semester berbeda... Lengkapi nilai rapor semester 1 sampai 5"*).
    - `Jurusan`: `Rekomendasi jurusan` (*"Tes 30 pernyataan (sekitar 5 menit) ini jadi dasar rekomendasi jurusan, dipadukan dengan kemampuan akademikmu."*).
- ❌ **Bug Fungsional Terkonfirmasi:**
  - [BUG-11](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-11): Pencarian Target Jurusan tidak memunculkan hasil.
  - [BUG-12](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-12): Tes Minat Bakat otomatis berpindah ke pernyataan berikutnya tanpa menekan tombol `Selanjutnya`.

---

### 3.7 Premium (PRD Premium §1–9)

**Spesifikasi PRD:** `Paw Spin`, `Daily Reward`, `Premium Benefits`, `Testimoni` (Play Store & alumni PTN), `Subscription Steps`, `Floating AI Support (Navi)`, dan `FAQ` (7 kategori).

**Temuan Live (`sub_prem_top.xml`, `sub_prem_aktifkan.xml`, `tab4_premium_p1..p4.xml`):**
- ✅ **Manfaat & Perbandingan Gratis vs Premium:** Lengkap dan transparan, mencakup `Weekly Challenge`, `Subject Challenge` (3 sesi/5 soal vs unlimited/30 soal), `Freestyle` (3 sesi/10 soal vs unlimited/50 soal), `Full Simulation` (1 percobaan SNBT vs Semua), `Pembahasan & analisis detail tryout`, `Mini game`, `Oyen AI` (1 percakapan/10 balasan vs Tanpa batas), `Video penjelasan personal` (1 video vs Tanpa batas), `Campus Predictor` (1 analisis dasar vs Semua), serta daftar fitur **`Tetap gratis untuk semua`**.
- ✅ **Langkah Berlangganan & Paket Harga (`Aktifkan Premium`):**
  - 3 langkah (`Pilih paket` → `Bayar lewat Google Play` → `Langsung aktif di app dan web`) + `Pulihkan pembelian`, `Syarat`, `Privasi`.
  - Paket yang tampil pada sesi live:
    - `Bulanan`: **`Rp 98.000/bulan`**
    - `3 Bulan`: **`Rp 219.000/3 bulan`** (`≈ Rp73.000/bulan`)
    - `6 Bulan` (*Paling hemat*): **`Rp 319.000/6 bulan`** (`≈ Rp53.200/bulan`)
- ✅ **FAQ (`Pertanyaan umum`):** Hadir lengkap dengan filter chip (`Semua`, `Akun`, `Pembayaran`, `Premium`, `Tryout`, dst.) dan 17+ pertanyaan akordeon termasuk pembatalan, refund, Paw Spin, Hadiah Harian, dan izin AI.
- ✅ **Bonus di luar PRD:** Kartu **`Merch Impian`** (`0/7 terbuka · Berikutnya: Stiker Target`).
- ❌ **Ketidaksesuaian Spesifikasi PRD pada Modul Premium:**

| Komponen Premium | Spesifikasi PRD v1.0 | Implementasi Live (`v1.0.0`) | Status |
| --- | --- | --- | :---: |
| **Testimoni (§6)** | Testimoni Play Store (v1) & cerita alumni PTN dengan foto almamater (v2). | **Tidak ada sama sekali** di seluruh 4 halaman scroll tab `Premium`. | ❌ Missing |
| **Daily Reward (§4)** | Berada di tab `Premium`; hadiah 7 hari berupa benefit trial fitur (`Day 1 unlimited pawplay 24j`, `Day 2 Full TO 1x`, `Day 3 Deep Analysis 1x`, `Day 4 Mini game 24j`, `Day 5 TO 1x`, `Day 6 Premium 6j`, `Day 7 Premium 3j`). | Dipindah ke **`Lainnya -> Hadiah harian`** (bersama modal `Peti misi`); hadiah 7 hari diubah menjadi: `Hari 1: +10 XP`, `Hari 2: +1 putaran Paw Spin`, `Hari 3: +15 XP`, `Hari 4: +1 putaran Paw Spin`, `Hari 5: +20 XP`, `Hari 6: +2 putaran Paw Spin`, `Hari 7: Stiker Epik`. | ⚠️ Relocated & Divergent |
| **Paw Spin (§3)** | Hadiah berupa `Deep Analysis 24j`, `Premium 12j/6j`, `Kupon 10%/30%`, `Oyen AI Tutor +10 chat`. | Menampilkan hadiah stiker kosmetik (`Terakhir: Stiker Oyen Ngedip · LANGKA`). | ⚠️ Divergent |
| **Floating AI Support (§8)** | Asisten chat mengambang bernama **`Navi`**. | Menggunakan tombol **`Tanya Oyen, bantuan Premium`** (konsisten dengan merek Tutor Oyen, tetapi tidak memakai nama `Navi`). | ⚠️ Naming Mismatch |
| **Paket Langganan ([BUG-03](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03))** | Daftar paket harus tampil stabil & dapat dibeli. | Termuat penuh pada sesi uji live ini, tetapi tercatat kosong/loading tanpa henti pada pengujian QA sebelumnya. | ⚠️ Needs Edge-Case Hardening |

---

### 3.8 Menu Lainnya & Mini Games (PRD Mini Games)

**Spesifikasi PRD:** 3 konsep mini game utama: **`Basketball`** (PK–PM), **`Campus Run`** (3-lane endless runner dengan checkpoint soal & power-up), dan **`Oyen Adventure`** (platformer/gerbang/boss lintas seluruh subtes).

**Temuan Live (`tab5_lainnya_p1..p2.xml`, `sub_lain_minigame_p1..p2.xml`, `sub_lain_tutor_ai.xml`, `sub2_komunitas.xml`, `sub2_clan_ptn.xml`):**
- ✅ **Katalog Mini Game (16 game live — melampaui jumlah PRD):**
  - *Panggung Utama*: `Cerdas Cermat vs Oyen` (3 babak: wajib, lompat, rebutan).
  - *PK / PM*: `Warung Oyen` (PK), `Hitung Kilat` (PK), **`Basket Oyen`** (PK — sesuai PRD `Basketball`), `Tebak Kurva` (PM), `Dadu dan Kartu` (PM).
  - *PBM / PPU / LBI / LBE / PU*: `Baku atau Bukan?` (PBM), `Efektif atau Boros` (PBM), `Pasang Sinonim` (PPU), `Boss Mingguan · Kamus Raksasa` (PPU), `Detektif Teks` (LBI), `Tangkap Ikan` (LBE), `Jembatan Connector` (LBE), `Deret Detektif` (PU), `Venn Kuantor` (PU).
  - *Runner*: **`Campus Run`** (sesuai PRD `Campus Run`).
- ✅ **Tutor Oyen AI (`sub_lain_tutor_ai.xml`):** Hadir dengan sidebar riwayat/cari/memori, 6 prompt cepat personal, fitur `Lampirkan soal dari daftar Ulang`, serta batasan kuota gratis (`Percobaan gratismu ada di percakapan sebelumnya. Buka Premium untuk percakapan baru.`).
- ✅ **Komunitas & Clan PTN:** Lengkap dengan `Profil komunitas`, `Peringkat TO` (nasional s.d. sekolah), `Leaderboard sekolah`, `Private Challenge` (kode 48 jam), `Grup belajar` (maks 12 orang), `Clan PTN` (`Ruang fokus` 25/50 menit + `Target misi clan 22 dari 200 soal minggu ini`).
- ❌ **Gap & Defek Kritis:**
  - **`Oyen Adventure` (PRD halaman 109–110) TIDAK ADA** di katalog Mini Game.
  - **[BUG-10](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-10) (Critical):** `Campus Run` mengalami kerusakan deteksi tabrakan (*collision*), *crash* fatal, dan tombol *retry* tidak berfungsi.
  - **[BUG-14](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14) (High):** Tautan berbagi komunitas tidak berfungsi.
  - **[BUG-15](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-15) (Medium):** Pada `Profil komunitas`, pengguna dapat mengisi dan menyimpan Kota/Kabupaten yang tidak sesuai dengan Provinsi yang dipilih (merusak akurasi filter wilayah pada `Peringkat TO`).
  - **[BUG-16](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-16) (High):** Pada `Profil komunitas`, pengguna tidak bisa mengisi Nama Sekolah maupun NPSN (menghambat `Leaderboard sekolah` & `Peringkat TO` tingkat sekolah).
  - **[BUG-17](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-17) (High):** Pada `Profil komunitas`, pengguna tidak dapat menyimpan perubahan profil komunitas.
  - **[BUG-18](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-18) (Medium):** Pada mini game `Tangkap Ikan` (`LBE`), teks pilihan jawaban terpotong sehingga tidak dapat dibaca utuh.
  - **[BUG-25](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-25) (Low — Direproduksi Live):** Penamaan fallback `"Clan Tanpa PTN"` di `Clan PTN` saat Target PTN belum diisi membingungkan pengguna dan tidak menyediakan CTA pilih Target PTN.

---

### 3.9 Global Gamification System (PRD Gamification §1–5)

**Spesifikasi PRD:** Sistem XP (termasuk Daily Quest +30 XP), Level (`1–5 Pemula`, `6–10 Explorer`, dst.), Streak (`3 hari = Bronze Badge`, `7 hari = Silver Badge`, dst.), Liga mingguan terpisah dari skor TO, serta Achievement & Badge Collection yang dapat dipajang di profil.

**Temuan Live (`ui_now.xml`, `tab5_lainnya_p1.xml`, `sub_lain_hadiah_harian.xml`):**
- ✅ **XP & Level:** `Level 2 · Pemula` (`7 XP ke level 3`), sesuai rentang `1–5 Pemula`. Hadiah Daily Quest `Peti misi` = `+30 XP` (tepat sama dengan tabel PRD halaman 111).
- ✅ **Streak & Streak Freeze:** `2 hari streak · 1 hari lagi ke Bronze Badge` (tepat sama dengan PRD: `3 hari = Bronze Badge`), dilengkapi bonus `Streak Freeze siap: bolos 1 hari minggu ini tetap aman`.
- ✅ **Liga Mingguan:** `Liga Kuarsa` (`Peringkat 4 dari 5 · 113 XP minggu ini`), terpisah dari skor TO.
- ✅ **Koleksi Badge (`ui_now.xml`):** `Pilih 3 badge untuk dipajang` + **`Achievement (2/13)`** yang sangat presisi terhadap PRD:
  - *Milestone (6 badge)*: `First Lesson` (unlocked), `Perfect Score` (unlocked), `100 Questions Completed` (`22/100`), `1.000 XP Club` (`113/1000`), `TO Champion` (`0/1`), `Consistency Hero` (`0/7`).
  - *Mastery 7 Subtes SNBT (71 total topik)*: `Logic Master` (0/9 PU), `Word Wizard` (0/7 PPU), `Writing Master` (0/7 PBM), `Quant Master` (0/18 PK), `Reading Master` (0/9 LBI), `English Master` (0/8 LBE), `Math Genius` (0/13 PM).
- ⚠️ **Defek ([BUG-07](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07) — Direproduksi Live):** Strip 7 hari di `Lainnya` menampilkan `Senin: terlewat` dan `Selasa: terlewat` pada akun yang baru mulai aktif pada hari Rabu, melanggar prinsip perhitungan streak adil berbasis tanggal registrasi.

---

### 3.10 Audit 11 Fitur Tambahan (PRD Additional Features §1–11)

Seluruh **11 fitur tambahan** pada halaman 113–114 PRD telah memiliki representasi UI di dalam aplikasi:

| # | Nama Fitur di PRD | Label & Lokasi di Aplikasi Live | Status | Catatan |
| :-: | --- | --- | :---: | --- |
| 1 | **Knowledge Collection** | `Kartu ilmu` (`Lainnya -> Alat belajar`) | ⚠️ Bugged | Card pada bagian `Strategi` tidak dapat dibuka ([BUG-22](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-22)). |
| 2 | **Quick Timer** | `Timer` (`Lainnya -> Alat belajar`) | ⚠️ Bugged | Terkait [BUG-19](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-19): tombol `Selesai` tidak berfungsi & `Mulai lagi` tidak stabil saat akhiri sesi fokus. |
| 3 | **Offline Cache** | Indikator `Tersinkron 15.42` (`Beranda`) | ✅ Hadir | Sinkronisasi data offline/cache aktif. |
| 4 | **Formula Pocket** | `Rumus` (`Lainnya`) & `Formula Pocket` (`Exercise`) | ⚠️ Bugged | Filter search pencarian rumus tidak berfungsi ([BUG-20](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-20)); penamaan juga berbeda antar tab (`BUG-04`). |
| 5 | **FlashCards** | `Flashcard` (`Lainnya -> Alat belajar`) | ✅ Hadir | Kartu pengulangan adaptif. |
| 6 | **Personal Study Notes** | `Catatan` (`Lainnya` & `Exercise`) | ✅ Hadir | Catatan belajar pribadi. |
| 7 | **Focus Session** | `Sesi fokus` (`Lainnya -> Alat belajar`) | ⚠️ Bugged | Mengalami *crash button* / tombol `Selesai` & `Mulai lagi` bermasalah sama seperti `Timer` ([BUG-19](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-19), [BUG-23](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-23)). |
| 8 | **Study Room** | `Ruang fokus` (`Clan PTN`, `25`/`50 menit`) & `Grup belajar` (`Komunitas`, maks 12) | ✅ Hadir | Dilengkapi penghitung peserta aktif live. |
| 9 | **Share My Progress** | `Bagikan` (`Lainnya -> Kemajuan dan teman`) | ⚠️ Bugged | Tautan share komunitas gagal dibuka ([BUG-14](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14)). |
| 10 | **Smart Study Scheduler** | `Jadwal` (`Lainnya`) & modal Countdown (`Beranda`) | ✅ Hadir | 3 fase otomatis (`Drill & kecepatan` → `Simulasi` → `Pemantapan`) + ekspor kalender. |
| 11 | **Quick Scratchpad** | `Coretan` (`Lainnya -> Alat belajar`) | ✅ Hadir | Papan coretan perhitungan cepat. |

---

## 4. Matriks Korelasi Bug QA terhadap Persyaratan PRD

| Bug ID | Modul | Severity | Priority | Persyaratan PRD yang Dilanggar | Status Verifikasi Live (`v1.0.0` / `vC=7`) |
| --- | --- | :---: | :---: | --- | --- |
| [**BUG-01**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01) | Registrasi | 🔴 Critical | **P1** | Onboarding & Oyen Skill Scan (§5.5–5.7) | Terkonfirmasi via QA Report & video bukti ([bug01_mulai_scan_skill.mp4](./evidence/bug01_mulai_scan_skill.mp4)). |
| [**BUG-02**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-02) | Exercise | 🟠 High | **P2** | Learning Center — Pencarian Materi (§5) | Terkonfirmasi via video bukti ([bug02_cari_materi_exercise.mp4](./evidence/bug02_cari_materi_exercise.mp4)); pada tes live `"pecahan"` hasil tampil longgar, perlu perbaikan input & akurasi pencarian. |
| [**BUG-03**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03) | Premium | 🔴 Critical | **P1** | Premium — Subscription Steps (§7) | **Termuat pada sesi live 24 Des 2026** (`Rp 98rb / 219rb / 319rb`), namun gagal dimuat pada pengujian 23 Des 2026 ([bug03_berlangganan_premium.mp4](./evidence/bug03_berlangganan_premium.mp4)) — perlu *error handling* & tombol muat ulang. |
| [**BUG-04**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-04) | Global UI | 🟢 Low | **P3** | Standar Konsistensi UX & Copywriting | **Direproduksi Live** di seluruh 5 tab ([bug04_bahasa_tidak_konsisten.mp4](./evidence/bug04_bahasa_tidak_konsisten.mp4)). |
| [**BUG-05**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-05) | Registrasi | 🟠 High | **P1** | Onboarding — Personal Information (§5.1) | Terkonfirmasi via screenshot bukti ([bug05_tahun_kelulusan.jpeg](./evidence/bug05_tahun_kelulusan.jpeg)): opsi hanya `2026`, `2025`, `2024` (angkatan `2027` tidak tersedia). |
| [**BUG-06**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-06) | Beranda | 🟠 High | **P1** | Home — Target PTN (§3.1) | **Direproduksi Live**: tap area `Target kampus` membuka modal Countdown `Menuju UTBK-SNBT` ([bug06_target_kampus.mp4](./evidence/bug06_target_kampus.mp4)). |
| [**BUG-07**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07) | Beranda | 🟡 Medium | **P2** | Gamification — Streak System (§3) | **Direproduksi Live**: `Senin: terlewat` & `Selasa: terlewat` muncul pada akun baru ([bug07_mapping_misi_terlewat.mp4](./evidence/bug07_mapping_misi_terlewat.mp4)). |
| [**BUG-08**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-08) | Exercise | 🟡 Medium | **P2** | Learning Center & Practice — Akurasi Katalog | Terkonfirmasi via QA Report (label `50 soal`, termuat `10 soal`; evidence *pending upload*). |
| [**BUG-09**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-09) | Exercise | 🟠 High | **P2** | Learning Center (§5) & Oyen Bookmark (Mini TO §5) | Terkonfirmasi via QA Report (evidence *pending upload*). |
| [**BUG-10**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-10) | Mini Game | 🔴 Critical | **P1** | Mini Games — Campus Run (PRD hal. 109) | Terkonfirmasi via QA Report (`Campus Run` crash fatal & collision rusak; evidence *pending upload*). |
| [**BUG-11**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-11) | Target Kampus | 🟠 High | **P1** | PTN Insight — Kampus Impian & Jurusan (§3–4) | Terkonfirmasi via QA Report (evidence *pending upload*). |
| [**BUG-12**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-12) | Registrasi | 🟡 Medium | **P2** | PTN Insight — Tes Minat Bakat (§5) | Terkonfirmasi via QA Report (`Terjawab 22 dari 30` terlihat di `Insight -> PTN`; evidence *pending upload*). |
| [**BUG-13**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-13) | Exercise | 🟠 High | **P1** | Clash — Challenge Friend (§2) | Terkonfirmasi via QA Report (`Private Challenge` aktif di `Komunitas`; evidence *pending upload*). |
| [**BUG-14**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14) | Komunitas | 🟠 High | **P2** | Additional Features — Share My Progress (§9) | Terkonfirmasi via QA Report (evidence *pending upload*). |
| [**BUG-15**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-15) | Komunitas | 🟡 Medium | **P2** | Leaderboard — Filter Tingkat Wilayah (§3) & Integritas Data Lokasi | Terkonfirmasi via QA Report & video bukti ([bug15_kota_tidak_sesuai_provinsi.mp4](./evidence/bug15_kota_tidak_sesuai_provinsi.mp4)). |
| [**BUG-16**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-16) | Komunitas | 🟠 High | **P2** | Leaderboard — Ranking Sekolah (§2–4) & Profil Komunitas | Terkonfirmasi via QA Report & video bukti ([bug16_tidak_bisa_isi_sekolah_npsn.mp4](./evidence/bug16_tidak_bisa_isi_sekolah_npsn.mp4)). |
| [**BUG-17**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-17) | Komunitas | 🟠 High | **P2** | Menu Lainnya — Profil Komunitas & Leaderboard (§3.1, Leaderboard §4) | Terkonfirmasi via QA Report & video bukti ([bug17_tidak_dapat_simpan_profil_komunitas.mp4](./evidence/bug17_tidak_dapat_simpan_profil_komunitas.mp4)). |
| [**BUG-18**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-18) | Mini Game | 🟡 Medium | **P2** | Mini Games — Keterbacaan & UI Gameplay (`Tangkap Ikan`, LBE) | Terkonfirmasi via QA Report (teks jawaban terpotong; evidence *pending upload*). |
| [**BUG-19**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-19) | Alat Belajar | 🟠 High | **P2** | Additional Features — Quick Timer (§2) & Focus Session (§7) | Terkonfirmasi via QA Report & video bukti ([bug19_timer_sesi_fokus_bermasalah.mp4](./evidence/bug19_timer_sesi_fokus_bermasalah.mp4)). |
| [**BUG-20**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-20) | Alat Belajar | 🟠 High | **P2** | Learning Center (§5) & Additional Features — Formula Pocket (§4) | Terkonfirmasi via QA Report & video bukti ([bug20_search_rumus_tidak_berfungsi.mp4](./evidence/bug20_search_rumus_tidak_berfungsi.mp4)). |
| [**BUG-21**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-21) | Beranda | 🟡 Medium | **P2** | Home — Countdown Exam SNBT (§11) & Smart Study Scheduler (§10) | **Direproduksi Live**: menampilkan `21 April` (`21 APR`) di Beranda, Exercise, & Jadwal, seharusnya `20 April` ([bug21_tanggal_utbk_salah.mp4](./evidence/bug21_tanggal_utbk_salah.mp4)). |
| [**BUG-22**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-22) | Alat Belajar | 🟠 High | **P2** | Additional Features — Knowledge Collection (§1) | Terkonfirmasi via QA Report & video bukti ([bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4](./evidence/bug22_kartu_pengetahuan_strategi_tidak_bisa_dibuka.mp4)). |
| [**BUG-23**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-23) | Alat Belajar | 🟠 High | **P2** | Additional Features — Focus Session (§7) | Terkonfirmasi via QA Report & video bukti ([bug23_sesi_fokus_crash_button.mp4](./evidence/bug23_sesi_fokus_crash_button.mp4)); pola *crash button* identik dengan `BUG-19`. |
| [**BUG-24**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-24) | Global UI | 🟡 Medium | **P2** | Arsitektur Informasi & Navigasi (§3.1 — Back Stack) | **Direproduksi Live**: tombol `Back` melompat ke `Beranda` alih-alih kembali ke fitur terakhir dibuka ([bug24_fitur_back_ke_beranda.mp4](./evidence/bug24_fitur_back_ke_beranda.mp4)). |
| [**BUG-25**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-25) | Komunitas | 🟢 Low | **P3** | Additional Features — Study Room (§8) & UX Copywriting | **Direproduksi Live**: menampilkan `"Clan Tanpa PTN"` & *"Teman yang memilih Tanpa PTN otomatis masuk ke sini"* saat Target PTN kosong ([bug25_clan_tanpa_ptn_membingungkan.jpeg](./evidence/bug25_clan_tanpa_ptn_membingungkan.jpeg)). |

---

## 5. Ringkasan Gap Spesifikasi (Keputusan Produk vs Engineering)

Beberapa perbedaan antara aplikasi live dan PRD v1.0 tampak sebagai **evolusi desain produk** (*intentional product pivot*), bukan sekadar bug. Tim Produk dan Engineering perlu menyepakati apakah akan **mengubah aplikasi agar mengikuti PRD** atau **memperbarui PRD ke v1.1**:

| # | Area Perbedaan | PRD v1.0 | Aplikasi Live (`v1.0.0`) | Rekomendasi Keputusan |
| :-: | --- | --- | --- | --- |
| 1 | **Kategori Ujian Non-SNBT** | `Ujian Mandiri`, `Kedinasan`, `TKA SMA`, `TKA Pilihan` aktif. | Berstatus `Segera` (*Coming Soon*). | Tetapkan sebagai *Phase 2 Roadmap* di PRD v1.1 dengan target tanggal rilis jelas. |
| 2 | **Premium — Testimoni** | Wajib ada (review Play Store & alumni PTN). | Belum ada. | Tambahkan seksi `Testimoni` di tab `Premium` untuk konversi berlangganan. |
| 3 | **Daily Reward & Paw Spin** | Di tab `Premium`; hadiah berupa trial fitur Premium & kupon diskon. | `Daily Reward` di tab `Lainnya`; hadiah berupa XP, putaran spin, & stiker kosmetik. | Selaraskan insentif: pertimbangkan menyisipkan minimal 1–2 hadiah *feature trial* di Hari 7 / Paw Spin agar *conversion funnel* Premium tetap kuat, lalu update PRD. |
| 4 | **Nama AI Support** | `Navi` (floating chat khusus Premium). | `Tanya Oyen` (konsisten di seluruh tab). | Perbarui PRD ke **`Tanya Oyen`** agar konsisten dengan branding maskot. |
| 5 | **Oyen Adventure vs 14 Mini Game Baru** | 3 mini game (`Basketball`, `Campus Run`, `Oyen Adventure`). | 16 mini game (`Basket Oyen`, `Campus Run`, + 14 game subtes; tanpa `Oyen Adventure`). | Dokumentasikan ke-16 mini game di PRD v1.1; putuskan apakah `Oyen Adventure` ditunda ke *Phase 2* atau diganti resmi oleh `Cerdas Cermat vs Oyen` + `Boss Mingguan`. |
| 6 | **Merch Impian** | Tidak ada di PRD v1.0. | Hadir di bagian bawah tab `Premium` (`0/7 terbuka`). | Tambahkan spesifikasi `Merch Impian` ke PRD v1.1. |

---

## 6. Rencana Aksi & Prioritas Perbaikan

*(Selaras dengan klasifikasi prioritas `P1 / P2 / P3` pada [BUG_REPORT_OYEN_TEMBUS_PTN.md](./BUG_REPORT_OYEN_TEMBUS_PTN.md#6-rekomendasi-prioritas-perbaikan)).*

### 🔴 Fase 1 — P1 (Immediate Fix / Hotfix · 7 Bug Blocker & Fitur Inti)
1. **Perbaiki [BUG-01](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01) (`Critical`):** Pastikan tombol selesai/lanjut di akhir *Oyen Skill Scan* saat registrasi selalu mengarahkan pengguna ke `Beranda` dengan *fallback state* jika API lambat.
2. **Perkuat [BUG-03](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03) (`Critical`):** Tambahkan *timeout handling*, pesan error informatif, dan tombol `Coba lagi` jika fetch SKU Google Play Billing gagal di perangkat/akun tertentu.
3. **Perbaiki [BUG-10](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-10) (`Critical`):** Perbaiki deteksi *collision*, *null-safety* / *crash* fatal, dan tombol *retry* pada mini game `Campus Run`.
4. **Perbaiki [BUG-05](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-05) (`High`):** Perbarui rentang pilihan tahun kelulusan secara dinamis (`2025, 2026, 2027` sesuai aturan 3 angkatan SNPMB/UTBK).
5. **Perbaiki [BUG-06](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-06) (`High`):** Pisahkan *click listener* kartu `Target kampus` di `Beranda` dari modal `Menuju UTBK-SNBT` (Countdown) agar langsung membuka pengaturan Target Kampus.
6. **Perbaiki [BUG-11](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-11) & [BUG-13](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-13) (`High`):** Perbaiki query & parameter `university_id` pada pencarian `Target Jurusan` serta perbaiki *deep link / App Links* untuk tautan tantangan teman (`Private Challenge`).

### 🟠 Fase 2 — P2 (Sprint / Rilis Berikutnya · 16 Bug Fungsional & Penyelarasan PRD)
7. **Perbaiki [BUG-02](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-02), [BUG-09](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-09), [BUG-14](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-14), [BUG-16](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-16), & [BUG-17](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-17) (`High`):** Perbaiki input/indeks pencarian materi di `Exercise`, aktifkan penyimpanan & pemuatan `Bookmark`, perbaiki *deep link* berbagi `Komunitas`, serta perbaiki input Nama Sekolah/NPSN dan simpan data pada `Profil komunitas`.
8. **Perbaiki [BUG-19](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-19), [BUG-20](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-20), [BUG-22](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-22), & [BUG-23](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-23) (`High`):** Perbaiki *shared controller* tombol `Selesai` / `Mulai lagi` & *crash button* pada `Timer` dan `Sesi fokus`, perbaiki filter pencarian `Rumus` (`Formula Pocket`), serta perbaiki akses buka card kategori `Strategi` di `Kartu ilmu`.
9. **Perbaiki [BUG-07](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07), [BUG-08](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-08), [BUG-12](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-12), [BUG-15](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-15), [BUG-18](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-18), [BUG-21](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-21), & [BUG-24](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-24) (`Medium`):** Jangan tandai hari sebelum tanggal registrasi sebagai `terlewat`, selaraskan jumlah soal drill dengan label UI, wajibkan tombol `Selanjutnya` pada Tes Minat Bakat, terapkan *cascading dropdown* Provinsi–Kota di `Profil komunitas`, perbaiki *wrapping* teks jawaban pada `Tangkap Ikan`, perbaiki tanggal mulai default UTBK dari `21 April` menjadi `20 April`, dan perbaiki navigasi *back stack* tombol `Back`.
10. **Penyelarasan PRD v1.1:** Tambahkan seksi `Testimoni` di tab `Premium` sesuai PRD §6, serta finalisasi pembaruan dokumen **PRD v1.1** untuk `Daily Reward`, `Paw Spin`, `Tanya Oyen`, `Merch Impian`, katalog 16 Mini Game, dan *roadmap* 4 kategori ujian `Segera`.

### 🟢 Fase 3 — P3 (Backlog / UI Polish · 2 Bug UX & Copywriting)
11. **Perbaiki [BUG-04](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-04) & [BUG-25](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-25) (`Low`):** Standarisasi glosarium Bahasa Indonesia/Inggris secara terpusat di seluruh layar aplikasi dan ganti *empty state* `"Clan Tanpa PTN"` dengan pesan informatif + tombol CTA pilih Target PTN.
