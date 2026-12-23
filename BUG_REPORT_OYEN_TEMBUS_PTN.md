# QA Bug Report — Oyen Tembus PTN (Mobile App)

## 1. Informasi Pengujian

| Atribut | Detail |
| --- | --- |
| **Aplikasi** | Oyen Tembus PTN (`ai.oyentembusptn.app`, v1.0.0 / `versionCode=7`) |
| **Environment** | Production — Mobile App (Android) |
| **Perangkat** | Realme 5 Pro (`RMX1971`) |
| **Akun Pengujian** | `slsabilatami10@gmail.com` (BUG-01 s.d. BUG-06), `harfymalya@gmail.com` (BUG-07) |
| **Total Temuan** | **7 Bug** |

---

## 2. Ringkasan Statistik Bug

### Berdasarkan Severity

| Severity | Jumlah | ID Bug |
| --- | :---: | --- |
| **Critical** | 2 | BUG-01, BUG-03 |
| **High** | 3 | BUG-02, BUG-05, BUG-06 |
| **Medium** | 1 | BUG-07 |
| **Low** | 1 | BUG-04 |
| **Total** | **7** | |

### Berdasarkan Priority

| Priority | Jumlah | ID Bug |
| --- | :---: | --- |
| **P1** | 4 | BUG-01, BUG-03, BUG-05, BUG-06 |
| **P2** | 2 | BUG-02, BUG-07 |
| **P3** | 1 | BUG-04 |
| **Total** | **7** | |

---

## 3. Daftar Ringkas Seluruh Bug

| ID | Judul | Modul / Halaman | Severity | Priority | Frekuensi | Evidence |
| --- | --- | --- | :---: | :---: | --- | --- |
| **BUG-01** | Production – Mulai scan skill – Registrasi | Registrasi | Critical | P1 | Every time | [Video](./evidence/bug01_mulai_scan_skill.mp4) |
| **BUG-02** | Production – Cari materi UTBK-SNBT – Exercise | Exercise | High | P2 | Every time | [Video](./evidence/bug02_cari_materi_exercise.mp4) |
| **BUG-03** | Production – Berlangganan premium – Premium | Premium | Critical | P1 | Every time | [Video](./evidence/bug03_berlangganan_premium.mp4) |
| **BUG-04** | Production – Bahasa yang tidak konsisten – Semua bagian mobile | Semua bagian mobile | Low | P3 | Every time | [Video](./evidence/bug04_bahasa_tidak_konsisten.mp4) |
| **BUG-05** | Production – Ketentuan angkatan yang dapat mengikuti UTBK – Registrasi | Registrasi | High | P1 | Every time | [Screenshot](./evidence/bug05_tahun_kelulusan.jpeg) |
| **BUG-06** | Production – Target Kampus – Beranda | Beranda | High | P1 | Every time | [Video](./evidence/bug06_target_kampus.mp4) |
| **BUG-07** | Production – Mapping misi terlewat – Beranda | Beranda | Medium | P2 | Once | [Video](./evidence/bug07_mapping_misi_terlewat.mp4) |

---

## 4. Detail Temuan Bug (BUG-01 s.d. BUG-07)

### BUG-01

- **Title:** Production – Mulai scan skill – Registrasi
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `slsabilatami10@gmail.com`
- **Severity:** Critical
- **Priority:** P1
- **Related test:** -
- **How often:** Every time

**Steps to reproduce:**
1. Buka mobile app.
2. Pilih **"Mulai"**.
3. Ikuti alur registrasi.
4. Di bagian terakhir **Skill Scan**, klik ikon/tombol tersebut.

**Expected result:**
Ketika tombol/ikon Skill Scan diklik, pengguna diarahkan ke halaman daftar.

**Actual result:**
Ketika mengklik ikon, tidak ada respon apapun.

**Evidence:**
- [bug01_mulai_scan_skill.mp4](./evidence/bug01_mulai_scan_skill.mp4) — Rekaman layar BUG-01 (Mulai scan skill pada Registrasi)

---

### BUG-02

- **Title:** Production – Cari materi UTBK-SNBT – Exercise
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `slsabilatami10@gmail.com`
- **Severity:** High
- **Priority:** P2
- **Related test:** -
- **How often:** Every time

**Steps to reproduce:**
1. Buka mobile app.
2. Pilih halaman **"Exercise"**.
3. Klik button/kolom **"Cari materi UTBK/SNBT"**.
4. Ketik apapun.

**Expected result:**
Ketika mengetik, terdapat huruf/teks yang muncul pada kolom pencarian.

**Actual result:**
Ketika mengetik pada kolom/ikon pencarian, tidak ada respon apapun.

**Evidence:**
- [bug02_cari_materi_exercise.mp4](./evidence/bug02_cari_materi_exercise.mp4) — Rekaman layar BUG-02 (Cari materi UTBK-SNBT pada halaman Exercise)

---

### BUG-03

- **Title:** Production – Berlangganan premium – Premium
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `slsabilatami10@gmail.com`
- **Severity:** Critical
- **Priority:** P1
- **Related test:** -
- **How often:** Every time

**Steps to reproduce:**
1. Buka mobile app.
2. Pilih halaman **"Premium"**.
3. Klik ikon/tombol **"Aktifkan Premium"**.
4. Amati informasi yang muncul (`"Paket tidak dapat dimuat"`).

**Expected result:**
Ketika masuk ke halaman Premium, aplikasi memuat informasi daftar harga dan paket langganan.

**Actual result:**
Tidak ada informasi daftar harga dan paket apapun; muncul pesan `"Paket tidak dapat dimuat"`.

**Evidence:**
- [bug03_berlangganan_premium.mp4](./evidence/bug03_berlangganan_premium.mp4) — Rekaman layar BUG-03 (Berlangganan Premium — "Paket tidak dapat dimuat")

---

### BUG-04

- **Title:** Production – Bahasa yang tidak konsisten – Semua bagian mobile
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `slsabilatami10@gmail.com`
- **Severity:** Low
- **Priority:** P3
- **Related test:** -
- **How often:** Every time

**Steps to reproduce:**
1. Buka mobile app.
2. Buka bagian **Exercise**, bagian **Premium**, serta bagian **Insight**.

**Expected result:**
Menggunakan bahasa yang konsisten di semua bagian dan fitur aplikasi.

**Actual result:**
Terdapat inkonsistensi bahasa (pencampuran Bahasa Indonesia dan Bahasa Inggris) di dalam beberapa fitur.

**Evidence:**
- [bug04_bahasa_tidak_konsisten.mp4](./evidence/bug04_bahasa_tidak_konsisten.mp4) — Rekaman layar BUG-04 (Inkonsistensi bahasa pada beberapa fitur)

---

### BUG-05

- **Title:** Production – Ketentuan angkatan yang dapat mengikuti UTBK – Registrasi
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `slsabilatami10@gmail.com`
- **Severity:** High
- **Priority:** P1
- **Related test:** -
- **How often:** Every time

**Steps to reproduce:**
1. Buka mobile app.
2. Klik ikon/tombol **"Mulai"**.
3. Pada bagian pilih **Tahun Kelulusan**, periksa pilihan tahun yang tersedia.

**Expected result:**
Tahun kelulusan yang ditampilkan memuat tahun **2025, 2026, dan 2027** (sesuai ketentuan angkatan peserta UTBK).

**Actual result:**
Tahun kelulusan yang ditampilkan memuat tahun **2024, 2025, dan 2026**.

**Evidence:**
- [bug05_tahun_kelulusan.jpeg](./evidence/bug05_tahun_kelulusan.jpeg) — Tangkapan layar pilihan Tahun lulus (`2026`, `2025`, `2024`)

![BUG-05 Tahun Kelulusan](./evidence/bug05_tahun_kelulusan.jpeg)

---

### BUG-06

- **Title:** Production – Target Kampus – Beranda
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `slsabilatami10@gmail.com`
- **Severity:** High
- **Priority:** P1
- **Related test:** -
- **How often:** Every time

**Steps to reproduce:**
1. Buka mobile app.
2. Pastikan sudah memiliki akun dan masuk ke aplikasi.
3. Klik ikon **Beranda**.
4. Klik bagian **Target Kampus**.

**Expected result:**
Menampilkan target kampus yang sudah diinput atau menyediakan akses untuk mengubah informasi kampus target.

**Actual result:**
Menampilkan informasi terkait berapa lama lagi hari-H UTBK dan target belajar, bukan informasi/pengaturan target kampus yang diharapkan.

**Evidence:**
- [bug06_target_kampus.mp4](./evidence/bug06_target_kampus.mp4) — Rekaman layar BUG-06 (Target Kampus pada Beranda)

---

### BUG-07

- **Title:** Production – Mapping misi terlewat – Beranda
- **Environment:** Mobile app (Realme 5 pro)
- **Account:** `harfymalya@gmail.com`
- **Severity:** Medium
- **Priority:** P2
- **Related test:** -
- **How often:** Once

**Steps to reproduce:**
1. Buka mobile app.
2. Pastikan memiliki akun ketika masuk.
3. Pilih **"Beranda"**.
4. Lihat bagian **mapping perjalanan**.

**Expected result:**
Tidak ada mapping yang terlewat ketika baru login kembali, dikarenakan baru login.

**Actual result:**
Ada mapping 2 hari yang terlewat.

**Evidence:**
- [bug07_mapping_misi_terlewat.mp4](./evidence/bug07_mapping_misi_terlewat.mp4) — Rekaman layar BUG-07 (Mapping misi terlewat pada Beranda)

---

## 5. Rekomendasi Prioritas Perbaikan

1. **P1 (Prioritas Utama — Immediate Fix / Hotfix):**
   - **Registrasi — Mulai Skill Scan (BUG-01, Critical):** Perbaiki aksi klik pada bagian terakhir Skill Scan agar pengguna baru dapat melanjutkan ke halaman daftar (*onboarding blocker*).
   - **Monetisasi — Berlangganan Premium (BUG-03, Critical):** Perbaiki pemuatan informasi daftar harga dan paket pada halaman Premium agar tidak menampilkan `"Paket tidak dapat dimuat"` (*revenue blocker*).
   - **Registrasi — Ketentuan Tahun Kelulusan UTBK (BUG-05, High):** Perbarui daftar pilihan tahun kelulusan pada alur registrasi dari `2024, 2025, 2026` menjadi `2025, 2026, 2027` sesuai ketentuan angkatan UTBK.
   - **Beranda — Target Kampus (BUG-06, High):** Perbaiki navigasi/tampilan saat mengklik bagian Target Kampus di Beranda agar menampilkan atau memungkinkan perubahan informasi kampus target.
2. **P2 (Prioritas Menengah — Sprint / Rilis Berikutnya):**
   - **Exercise — Pencarian Materi UTBK-SNBT (BUG-02, High):** Perbaiki kolom pencarian `"Cari materi UTBK/SNBT"` agar menerima input teks dan menampilkan huruf saat diketik.
   - **Beranda — Mapping Misi Terlewat (BUG-07, Medium):** Perbaiki logika sinkronisasi tanggal/status pada mapping perjalanan agar tidak menandai misi terlewat (2 hari) saat pengguna baru login kembali.
3. **P3 (Prioritas Rendah — Backlog):**
   - **Lokalisasi Bahasa (BUG-04, Low):** Lakukan standarisasi penggunaan bahasa yang konsisten di seluruh fitur aplikasi mobile (termasuk Exercise, Premium, dan Insight).
