# QA Bug Report — Oyen Tembus PTN (Mobile App)

> **Status Laporan:** Final — Manual QA (Production)  
> **Aplikasi:** Oyen Tembus PTN (`ai.oyentembusptn.app`, v1.0.0 / `versionCode=7`)  
> **Perangkat Uji:** Realme 5 Pro (`RMX1971`) — Android  
> **Total Temuan:** **7 Bug** (`2 Critical` · `3 High` · `1 Medium` · `1 Low` | `4 P1` · `2 P2` · `1 P3`)

---

## Daftar Isi

1. [Ringkasan Eksekutif](#1-ringkasan-eksekutif)
2. [Informasi Pengujian](#2-informasi-pengujian)
3. [Statistik & Distribusi Bug](#3-statistik--distribusi-bug)
4. [Daftar Ringkas Seluruh Bug](#4-daftar-ringkas-seluruh-bug)
5. [Detail Temuan Bug (BUG-01 s.d. BUG-07)](#5-detail-temuan-bug-bug-01-sd-bug-07)
6. [Rekomendasi Prioritas Perbaikan](#6-rekomendasi-prioritas-perbaikan)
7. [Referensi Kriteria Severity & Priority](#7-referensi-kriteria-severity--priority)

---

## 1. Ringkasan Eksekutif

Berdasarkan hasil pengujian **Manual QA** terhadap aplikasi mobile **Oyen Tembus PTN** pada environment **Production**, ditemukan **7 defect** yang tersebar di modul *Registrasi*, *Beranda*, *Exercise*, *Premium*, serta konsistensi bahasa global.

- **Risiko Utama (Release Blockers — P1):**
  - **Alur Onboarding Terhambat (`BUG-01` — Critical / P1):** Tombol *Skill Scan* di akhir proses registrasi tidak merespons sehingga menghambat pengguna baru masuk ke halaman daftar.
  - **Monetisasi Tidak Berfungsi (`BUG-03` — Critical / P1):** Halaman *Premium* gagal memuat daftar paket & harga (`"Paket tidak dapat dimuat"`), berdampak langsung pada konversi pelanggan berbayar.
  - **Ketidaksesuaian Aturan Bisnis & Navigasi Inti (`BUG-05`, `BUG-06` — High / P1):** Pilihan tahun kelulusan UTBK masih menampilkan `2024–2026` (seharusnya `2025–2027`), dan menu *Target Kampus* di Beranda menampilkan informasi yang tidak sesuai.
- **Kesimpulan QA:** Disarankan melakukan **hotfix segera** untuk 4 temuan **P1** (`BUG-01`, `BUG-03`, `BUG-05`, `BUG-06`) sebelum mendorong akuisisi pengguna baru atau kampanye berlangganan Premium, diikuti penyelesaian 2 temuan **P2** (`BUG-02`, `BUG-07`) pada sprint berikutnya dan 1 temuan **P3** (`BUG-04`) di backlog.

---

## 2. Informasi Pengujian

| Atribut | Detail |
| --- | --- |
| **Nama Aplikasi** | Oyen Tembus PTN |
| **Package / Versi** | `ai.oyentembusptn.app` — v1.0.0 (`versionCode=7`) |
| **Environment** | Production — Mobile App (Android) |
| **Perangkat Pengujian** | Realme 5 Pro (`RMX1971`) |
| **Tipe Pengujian** | Manual Functional & Exploratory QA |
| **Akun Pengujian** | `slsabilatami10@gmail.com` (`BUG-01` s.d. `BUG-06`)<br>`harfymalya@gmail.com` (`BUG-07`) |
| **Kelengkapan Evidence** | **7 / 7 Bug** terverifikasi dengan bukti (6 video `.mp4`, 1 screenshot `.jpeg`) |

---

## 3. Statistik & Distribusi Bug

### Berdasarkan Severity

| Severity | Jumlah | Persentase | ID Bug |
| --- | :---: | :---: | --- |
| 🔴 **Critical** | 2 | 28.6% | [BUG-01](#bug-01), [BUG-03](#bug-03) |
| 🟠 **High** | 3 | 42.9% | [BUG-02](#bug-02), [BUG-05](#bug-05), [BUG-06](#bug-06) |
| 🟡 **Medium** | 1 | 14.3% | [BUG-07](#bug-07) |
| 🟢 **Low** | 1 | 14.3% | [BUG-04](#bug-04) |
| **Total** | **7** | **100%** | |

### Berdasarkan Priority

| Priority | Jumlah | Persentase | ID Bug | Target Penanganan |
| --- | :---: | :---: | --- | --- |
| **P1** | 4 | 57.1% | [BUG-01](#bug-01), [BUG-03](#bug-03), [BUG-05](#bug-05), [BUG-06](#bug-06) | Immediate Fix / Hotfix |
| **P2** | 2 | 28.6% | [BUG-02](#bug-02), [BUG-07](#bug-07) | Sprint / Rilis Berikutnya |
| **P3** | 1 | 14.3% | [BUG-04](#bug-04) | Backlog / UI Polish |
| **Total** | **7** | **100%** | | |

### Berdasarkan Modul / Area Fitur

| Modul / Halaman | Jumlah Bug | ID Bug | Severity Tertinggi |
| --- | :---: | --- | :---: |
| **Registrasi** | 2 | [BUG-01](#bug-01), [BUG-05](#bug-05) | 🔴 Critical |
| **Beranda** | 2 | [BUG-06](#bug-06), [BUG-07](#bug-07) | 🟠 High |
| **Premium** | 1 | [BUG-03](#bug-03) | 🔴 Critical |
| **Exercise** | 1 | [BUG-02](#bug-02) | 🟠 High |
| **Global UI (Semua Bagian)** | 1 | [BUG-04](#bug-04) | 🟢 Low |

---

## 4. Daftar Ringkas Seluruh Bug

| ID | Judul | Modul | Severity | Priority | Frekuensi | Status | Evidence |
| --- | --- | --- | :---: | :---: | --- | :---: | :---: |
| [**BUG-01**](#bug-01) | Production – Mulai scan skill – Registrasi | Registrasi | 🔴 Critical | **P1** | Every time | Open | [Video](./evidence/bug01_mulai_scan_skill.mp4) |
| [**BUG-02**](#bug-02) | Production – Cari materi UTBK-SNBT – Exercise | Exercise | 🟠 High | **P2** | Every time | Open | [Video](./evidence/bug02_cari_materi_exercise.mp4) |
| [**BUG-03**](#bug-03) | Production – Berlangganan premium – Premium | Premium | 🔴 Critical | **P1** | Every time | Open | [Video](./evidence/bug03_berlangganan_premium.mp4) |
| [**BUG-04**](#bug-04) | Production – Bahasa yang tidak konsisten – Semua bagian mobile | Global UI | 🟢 Low | **P3** | Every time | Open | [Video](./evidence/bug04_bahasa_tidak_konsisten.mp4) |
| [**BUG-05**](#bug-05) | Production – Ketentuan angkatan yang dapat mengikuti UTBK – Registrasi | Registrasi | 🟠 High | **P1** | Every time | Open | [Screenshot](./evidence/bug05_tahun_kelulusan.jpeg) |
| [**BUG-06**](#bug-06) | Production – Target Kampus – Beranda | Beranda | 🟠 High | **P1** | Every time | Open | [Video](./evidence/bug06_target_kampus.mp4) |
| [**BUG-07**](#bug-07) | Production – Mapping misi terlewat – Beranda | Beranda | 🟡 Medium | **P2** | Once | Open | [Video](./evidence/bug07_mapping_misi_terlewat.mp4) |

---

## 5. Detail Temuan Bug (BUG-01 s.d. BUG-07)

<a id="bug-01"></a>
### BUG-01 — Production – Mulai scan skill – Registrasi

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-01` | **Severity** | 🔴 Critical |
| **Modul** | Registrasi | **Priority** | **P1** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Every time |
| **Account** | `slsabilatami10@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
Menghambat penyelesaian alur *onboarding* pengguna baru sehingga berpotensi menyebabkan *drop-off* tinggi sebelum pengguna berhasil mendaftar.

**Prasyarat (Preconditions):**  
Aplikasi terpasang dan pengguna berada di halaman awal sebelum registrasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Pilih tombol **"Mulai"**.
3. Ikuti seluruh tahapan alur registrasi hingga tahap akhir.
4. Pada bagian terakhir **Skill Scan**, ketuk ikon/tombol tersebut.

| Expected Result | Actual Result |
| --- | --- |
| Ketika tombol/ikon **Skill Scan** diklik, pengguna langsung diarahkan ke halaman daftar. | Ketika mengklik ikon/tombol tersebut, **tidak ada respon apapun** (navigasi tidak berjalan). |

**Saran Investigasi Teknis:**  
Periksa *event handler* (`onPress`) dan rute navigasi pada langkah terakhir wizard registrasi/Skill Scan; pastikan tidak ada *disabled state* atau *unhandled exception* yang memblokir perpindahan layar.

**Evidence:**
- 🎥 [bug01_mulai_scan_skill.mp4](./evidence/bug01_mulai_scan_skill.mp4) — Rekaman layar tombol Skill Scan tidak merespons pada alur Registrasi.

---

<a id="bug-02"></a>
### BUG-02 — Production – Cari materi UTBK-SNBT – Exercise

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-02` | **Severity** | 🟠 High |
| **Modul** | Exercise | **Priority** | **P2** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Every time |
| **Account** | `slsabilatami10@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
Pengguna tidak dapat mencari topik atau materi UTBK-SNBT secara cepat pada halaman *Exercise* sehingga harus menelusuri daftar materi secara manual.

**Prasyarat (Preconditions):**  
Pengguna sudah login ke aplikasi dengan akun aktif.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Pilih halaman **"Exercise"**.
3. Ketuk tombol/kolom pencarian **"Cari materi UTBK/SNBT"**.
4. Ketik kata atau karakter apapun melalui keyboard perangkat.

| Expected Result | Actual Result |
| --- | --- |
| Kolom pencarian aktif menerima input dan menampilkan huruf/teks yang diketik oleh pengguna. | Saat mengetik pada kolom/ikon pencarian, **tidak ada respon apapun** dan teks tidak muncul. |

**Saran Investigasi Teknis:**  
Periksa komponen input pencarian (*TextInput*): pastikan `editable={true}`, *state binding* (`value` & `onChangeText`) terhubung dengan benar, serta tidak tertutup oleh *touchable overlay* yang menyerap fokus sentuhan.

**Evidence:**
- 🎥 [bug02_cari_materi_exercise.mp4](./evidence/bug02_cari_materi_exercise.mp4) — Rekaman layar kolom "Cari materi UTBK-SNBT" pada halaman Exercise tidak menerima input.

---

<a id="bug-03"></a>
### BUG-03 — Production – Berlangganan premium – Premium

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-03` | **Severity** | 🔴 Critical |
| **Modul** | Premium | **Priority** | **P1** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Every time |
| **Account** | `slsabilatami10@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
**Revenue blocker.** Pengguna yang berniat berlangganan tidak dapat melihat harga maupun melakukan pembelian paket Premium di environment Production.

**Prasyarat (Preconditions):**  
Pengguna sudah login ke aplikasi dengan koneksi internet aktif.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Pilih halaman **"Premium"**.
3. Ketuk ikon/tombol **"Aktifkan Premium"**.
4. Amati tampilan informasi yang muncul pada layar.

| Expected Result | Actual Result |
| --- | --- |
| Halaman **Premium** memuat informasi daftar paket langganan beserta harganya secara lengkap. | Tidak ada daftar harga maupun paket yang dimuat; aplikasi hanya menampilkan pesan **`"Paket tidak dapat dimuat"`**. |

**Saran Investigasi Teknis:**  
Periksa konfigurasi produk *In-App Purchase (Google Play Billing)* / *endpoint* API paket langganan di Production, pastikan SKU produk berstatus aktif dan *error handling* menyediakan mekanisme *retry* yang jelas.

**Evidence:**
- 🎥 [bug03_berlangganan_premium.mp4](./evidence/bug03_berlangganan_premium.mp4) — Rekaman layar halaman Premium menampilkan `"Paket tidak dapat dimuat"`.

---

<a id="bug-04"></a>
### BUG-04 — Production – Bahasa yang tidak konsisten – Semua bagian mobile

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-04` | **Severity** | 🟢 Low |
| **Modul** | Semua bagian mobile (Global UI) | **Priority** | **P3** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Every time |
| **Account** | `slsabilatami10@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
Menurunkan kualitas pengalaman pengguna (UX) dan kesan profesionalitas aplikasi akibat pencampuran Bahasa Indonesia dan Bahasa Inggris pada label menu maupun konten antarhalaman.

**Prasyarat (Preconditions):**  
Pengguna sudah login ke aplikasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Navigasi dan periksa teks/label pada bagian **Exercise**, **Premium**, serta **Insight**.

| Expected Result | Actual Result |
| --- | --- |
| Seluruh fitur dan bagian aplikasi menggunakan satu bahasa secara konsisten (misalnya Bahasa Indonesia sesuai target pengguna UTBK). | Ditemukan **inkonsistensi bahasa** (pencampuran istilah Bahasa Indonesia dan Bahasa Inggris) di dalam beberapa fitur. |

**Saran Investigasi Teknis:**  
Lakukan audit *copywriting* & sentralisasi seluruh string UI ke dalam satu berkas lokalisasi (*i18n*) dengan glosarium istilah resmi produk.

**Evidence:**
- 🎥 [bug04_bahasa_tidak_konsisten.mp4](./evidence/bug04_bahasa_tidak_konsisten.mp4) — Rekaman layar inkonsistensi bahasa pada halaman Exercise, Premium, dan Insight.

---

<a id="bug-05"></a>
### BUG-05 — Production – Ketentuan angkatan yang dapat mengikuti UTBK – Registrasi

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-05` | **Severity** | 🟠 High |
| **Modul** | Registrasi | **Priority** | **P1** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Every time |
| **Account** | `slsabilatami10@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
Melanggar ketentuan eligibilitas peserta UTBK-SNBT (batas 3 angkatan kelulusan yang berlaku). Siswa angkatan **2027** tidak dapat memilih tahun kelulusannya secara akurat saat registrasi.

**Prasyarat (Preconditions):**  
Pengguna berada di alur registrasi pengguna baru.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Ketuk ikon/tombol **"Mulai"**.
3. Pada tahap pengisian profil, lihat opsi pada bagian pilih **Tahun Kelulusan**.

| Expected Result | Actual Result |
| --- | --- |
| Opsi **Tahun Kelulusan** memuat tahun **2025, 2026, dan 2027** (sesuai ketentuan angkatan peserta UTBK yang berlaku). | Opsi **Tahun Kelulusan** masih menampilkan tahun **2024, 2025, dan 2026** (angkatan 2027 tidak tersedia). |

**Saran Investigasi Teknis:**  
Ganti nilai tahun yang bersifat *hardcoded* (`2024, 2025, 2026`) menjadi daftar dinamis berbasis konfigurasi periode UTBK aktif (`2025, 2026, 2027`) agar tidak kadaluarsa setiap pergantian tahun ajaran.

**Evidence:**
- 🖼️ [bug05_tahun_kelulusan.jpeg](./evidence/bug05_tahun_kelulusan.jpeg) — Tangkapan layar opsi *Tahun lulus* yang hanya menampilkan `2026`, `2025`, dan `2024`.

<p align="left">
  <img src="./evidence/bug05_tahun_kelulusan.jpeg" alt="BUG-05 Pilihan Tahun Kelulusan 2026, 2025, 2024" width="280" />
</p>

---

<a id="bug-06"></a>
### BUG-06 — Production – Target Kampus – Beranda

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-06` | **Severity** | 🟠 High |
| **Modul** | Beranda | **Priority** | **P1** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Every time |
| **Account** | `slsabilatami10@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
Pengguna tidak dapat melihat atau mengubah informasi kampus/PTN impian dari pintu akses utama di Beranda karena tampilan/aksi mengarah ke informasi yang tidak sesuai ekspektasi.

**Prasyarat (Preconditions):**  
Pengguna sudah memiliki akun dan masuk ke halaman utama aplikasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Login menggunakan akun yang sudah terdaftar.
3. Ketuk ikon **Beranda** pada navigasi utama.
4. Ketuk bagian **Target Kampus**.

| Expected Result | Actual Result |
| --- | --- |
| Menampilkan **target kampus** yang sudah diinput atau membuka halaman untuk **mengubah informasi kampus target**. | Menampilkan informasi **hitung mundur hari-H UTBK** dan **target belajar**, bukan detail/pengaturan target kampus. |

**Saran Investigasi Teknis:**  
Periksa *mapping route* dan *component handler* pada kartu **Target Kampus** di halaman Beranda agar terhubung ke modal/halaman pengaturan Target Kampus yang benar.

**Evidence:**
- 🎥 [bug06_target_kampus.mp4](./evidence/bug06_target_kampus.mp4) — Rekaman layar aksi klik Target Kampus pada Beranda.

---

<a id="bug-07"></a>
### BUG-07 — Production – Mapping misi terlewat – Beranda

| Atribut | Nilai | Atribut | Nilai |
| --- | --- | --- | --- |
| **Bug ID** | `BUG-07` | **Severity** | 🟡 Medium |
| **Modul** | Beranda | **Priority** | **P2** |
| **Environment** | Mobile app (Realme 5 Pro) | **Frekuensi** | Once |
| **Account** | `harfymalya@gmail.com` | **Related Test** | `-` |

**Dampak (Impact):**  
Menimbulkan kebingungan pengguna terhadap akurasi pelacakan progres belajar (*learning journey*) serta berpotensi memengaruhi motivasi/streak harian pengguna.

**Prasyarat (Preconditions):**  
Pengguna memiliki akun terdaftar dan baru melakukan login kembali ke aplikasi.

**Langkah Reproduksi (Steps to Reproduce):**
1. Buka aplikasi mobile **Oyen Tembus PTN**.
2. Login menggunakan akun terdaftar (`harfymalya@gmail.com`).
3. Pilih menu **"Beranda"**.
4. Amati status hari pada bagian **mapping perjalanan**.

| Expected Result | Actual Result |
| --- | --- |
| Tidak ada misi/mapping yang langsung ditandai terlewat ketika pengguna baru saja login kembali. | Terdapat **mapping 2 hari yang langsung berstatus terlewat**. |

**Saran Investigasi Teknis:**  
Tinjau logika sinkronisasi tanggal server vs. *timezone* perangkat serta inisialisasi status misi harian pada *learning journey* saat sesi login baru dimulai.

**Evidence:**
- 🎥 [bug07_mapping_misi_terlewat.mp4](./evidence/bug07_mapping_misi_terlewat.mp4) — Rekaman layar status 2 hari misi terlewat pada mapping perjalanan di Beranda.

---

## 6. Rekomendasi Prioritas Perbaikan

### Fase 1 — P1 (Immediate Fix / Hotfix)
1. **[BUG-01](#bug-01) (`Critical`) — Registrasi / Mulai Skill Scan:** Perbaiki navigasi klik akhir *Skill Scan* agar alur pendaftaran pengguna baru tidak terblokir (*onboarding blocker*).
2. **[BUG-03](#bug-03) (`Critical`) — Premium / Berlangganan:** Perbaiki integrasi pemuatan paket & harga Premium di Production (*revenue blocker*).
3. **[BUG-05](#bug-05) (`High`) — Registrasi / Tahun Kelulusan UTBK:** Perbarui opsi tahun kelulusan menjadi `2025, 2026, 2027` agar sesuai ketentuan resmi UTBK.
4. **[BUG-06](#bug-06) (`High`) — Beranda / Target Kampus:** Arahkan kartu *Target Kampus* ke tampilan detail/ubah kampus target yang seharusnya.

### Fase 2 — P2 (Sprint / Rilis Berikutnya)
5. **[BUG-02](#bug-02) (`High`) — Exercise / Cari Materi UTBK-SNBT:** Perbaiki input pencarian agar menerima ketikan dan memfilter materi secara normal.
6. **[BUG-07](#bug-07) (`Medium`) — Beranda / Mapping Misi Terlewat:** Perbaiki sinkronisasi tanggal/status misi pada *mapping perjalanan* saat pengguna baru login kembali.

### Fase 3 — P3 (Backlog / UI Polish)
7. **[BUG-04](#bug-04) (`Low`) — Global UI / Lokalisasi:** Standarisasi konsistensi bahasa di seluruh modul aplikasi (*Exercise*, *Premium*, *Insight*, dan halaman lainnya).

---

## 7. Referensi Kriteria Severity & Priority

| Level Severity | Definisi |
| --- | --- |
| 🔴 **Critical** | Memblokir alur inti bisnis/pengguna (*onboarding*, *monetisasi*, *crash*, atau kehilangan data) tanpa *workaround*. |
| 🟠 **High** | Fitur utama tidak berfungsi sesuai spesifikasi atau melanggar aturan bisnis, namun aplikasi masih dapat digunakan (*ada workaround*). |
| 🟡 **Medium** | Fungsi terganggu sebagian atau menampilkan status/data yang kurang akurat tanpa memblokir fitur inti. |
| 🟢 **Low** | Isu kosmetik, UI minor, tipografi, atau inkonsistensi bahasa yang tidak memengaruhi fungsionalitas. |

| Level Priority | Definisi |
| --- | --- |
| **P1** | Wajib diperbaiki segera (*hotfix* / prioritas tertinggi sebelum atau saat rilis aktif). |
| **P2** | Dijadwalkan untuk diperbaiki pada sprint atau pembaruan rilis berikutnya. |
| **P3** | Dimasukkan ke backlog untuk peningkatan kualitas dan konsistensi jangka menengah. |
