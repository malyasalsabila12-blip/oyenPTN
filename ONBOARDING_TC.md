# Onboarding, Sign-Up & Login Test Case Report — Oyen Tembus PTN

Dokumen ini berisi **30 Test Case** (*Positive, Negative, Boundary, Edge,* dan *Regression*) yang dirancang dengan pendekatan **Senior QA Engineer** khusus untuk alur **Onboarding (Bagian 1–3), Skill Scan, Sign-Up, dan Login** pada aplikasi Android **Oyen Tembus PTN** (`ai.oyentembusptn.app`), tanpa pengujian trivial buka/tutup aplikasi.

Seluruh hasil eksekusi pada laporan ini dijalankan secara **automated via Python + ADB** di perangkat Android fisik melalui jaringan nirkabel (*wireless debugging*, resolusi `1080×2340`) dan setiap hasil diverifikasi langsung melalui inspeksi visual tangkapan layar di folder [`evidence/onboarding/`](./evidence/onboarding/).

---

## Ringkasan Eksekusi

| Metrik | Jumlah | Persentase |
|---|---:|---:|
| **Total Test Cases** | **30** | 100% |
| **Executed (Automated on Device)** | **25** | 83.3% |
| **PASS** | **20** | 66.7% *(80.0% dari executed)* |
| **FAIL** | **5** | 16.7% *(20.0% dari executed)* |
| **NOT EXECUTED** *(ADB wireless terputus di Bagian 2)* | **5** | 16.7% |
| **Verified Evidence Screenshots** | **60 PNG** | [`evidence/onboarding/`](./evidence/onboarding/) |

### Lingkungan Pengujian
* **Aplikasi:** Oyen Tembus PTN (`ai.oyentembusptn.app`, Android Production)
* **Perangkat:** Android Fisik via Wireless ADB (`1080×2340`)
* **Metode:** Automated UI Execution (`adb shell input` + `adb exec-out screencap`) & Verifikasi Visual
* **Batasan Eksekusi:** Pengujian otomatis terhenti pada layar *Bagian 2 – Tantangan Terbesar* (`60_part2_next_after_method.png`) akibat koneksi wireless ADB terputus, sehingga 5 TC terakhir (`TC-ONB-026` – `TC-ONB-030`) berstatus `NOT EXECUTED`.

---

## Ringkasan Temuan Bug & Verifikasi Regresi

| Bug ID | Severity | Area | Status | Ringkasan Temuan | Evidence |
|---|---|---|---|---|---|
| **BUG-01** *(Regresi)* | High | Skill Scan CTA | **FIXED** | Tombol `"Mulai Skill Scan"` sekarang responsif dan berhasil masuk ke halaman pengerjaan soal Skill Scan. | [05](./evidence/onboarding/05_after_tap_mulai_skill_scan.png), [06](./evidence/onboarding/06_after_tap_mulai_scan_inner.png) |
| **NEW-BUG-01** | **High** | Sign-Up / Account Collision | **OPEN** | Guest onboarding dengan target baru (`IPB - Kedokteran`) lalu mendaftar menggunakan akun Google eksisting (`slsabilatami10@gmail.com`) menampilkan pesan sukses palsu `"Akunmu sudah jadi! Rencanamu tersimpan."`, namun Beranda diam-diam membuang rencana baru dan menampilkan target profil lama (`UI - Pendidikan Dokter`) tanpa dialog konflik/konfirmasi *overwrite*. | [12](./evidence/onboarding/12_after_google_signup_existing_account.png), [13](./evidence/onboarding/13_after_saving_plan.png), [14](./evidence/onboarding/14_home_after_onboarding.png), [15](./evidence/onboarding/15_home_verified_target.png) |
| **NEW-BUG-02** | **Medium** | Onboarding Navigation | **OPEN** | Menekan tombol sistem **Android Hardware Back** (`KEYCODE_BACK`) di tengah langkah onboarding langsung me-minimize aplikasi ke Home Android alih-alih kembali ke langkah onboarding sebelumnya (berbeda dengan tombol in-app `< Kembali`). State layar tetap terjaga saat aplikasi dibuka kembali. | [36](./evidence/onboarding/36_campus_switch_major_reset.png) *(state pasca resume)* |
| **NEW-BUG-03** | **Medium** | Pilihan PTN 1 & 2 | **OPEN** | Tidak ada validasi duplikasi antara Pilihan 1 dan Pilihan 2. Pengguna dapat memilih kampus dan jurusan yang persis sama (`Universitas Indonesia (UI) - S1 Kedokteran`) untuk Pilihan 1 dan Pilihan 2 sekaligus tanpa blokir atau peringatan, melanggar aturan seleksi SNBT. | [38](./evidence/onboarding/38_second_campus_duplicate_ui.png), [40](./evidence/onboarding/40_second_major_duplicate_check.png), [41](./evidence/onboarding/41_second_major_duplicate_selected.png), [42](./evidence/onboarding/42_after_duplicate_choice2_next.png) |
| **NEW-BUG-04** *(BUG-05 Extended)* | **Medium** | Branching `Gap year / Alumni` | **OPEN** | Untuk `Kelas 12`, layar Tahun Lulus kini dilewati. Namun pada cabang `Gap year / Alumni`, layar *"Kapan kamu lulus SMA?"* menampilkan opsi `2025`, `2024`, `2023`, dan `2022 atau sebelumnya`. Memilih **`2022 atau sebelumnya`** (di luar batas resmi 3 tahun kelayakan SNBT) lolos begitu saja tanpa peringatan kelayakan peserta. | [50](./evidence/onboarding/50_gap_year_selected.png), [51](./evidence/onboarding/51_after_gap_year_next.png), [52](./evidence/onboarding/52_grad_year_2022_selected.png), [53](./evidence/onboarding/53_after_grad_year_next.png) |
| **NEW-BUG-05** | **Low** | Bagian 2 – Metode Belajar | **OPEN** | Inkonsistensi logika *mutual exclusivity*. Memilih `"Belum nemu metode yang cocok"` tidak me-deselect opsi metode belajar aktif lain (`Ikut bimbel offline / online`, `Latihan soal mandiri`) sehingga pilihan kontradiktif tersimpan bersamaan—berbeda dengan `"Hanya SNBT saja"` di layar Ujian Tambahan yang sudah melakukan auto-deselect. | [58](./evidence/onboarding/58_study_method_multi.png), [59](./evidence/onboarding/59_study_method_exclusivity_check.png), [60](./evidence/onboarding/60_part2_next_after_method.png) |
| **UX-NOTE-01** | Low | Skill Scan Exit | **INFO** | Menekan tombol `Tutup` di tengah pengerjaan Skill Scan langsung keluar dari kuis tanpa dialog konfirmasi, berisiko menghilangkan progres pengerjaan akibat sentuhan tidak sengaja. | [10](./evidence/onboarding/10_skill_scan_exit_midway.png) |

---

## Matriks Ringkas 30 Test Cases

| TC ID | Modul | Judul Test Case | Kategori | Status | Bug / Catatan | Evidence |
|---|---|---|---|---|---|---|
| [TC-ONB-001](#tc-onb-001) | Auth / Sign-Up | Tampilan Auth Bottom Sheet pasca penyelesaian Onboarding | Positive | **PASS** | — | [01](./evidence/onboarding/01_auth_bottom_sheet.png) |
| [TC-ONB-002](#tc-onb-002) | Auth / Sign-Up | Pemicu Google Account Picker saat Sign-Up | Positive | **PASS** | — | [02](./evidence/onboarding/02_google_account_picker.png) |
| [TC-ONB-003](#tc-onb-003) | Auth / Sign-Up | Pembatalan (*Cancel*) Google Account Picker saat Sign-Up | Negative | **PASS** | — | [03](./evidence/onboarding/03_after_google_cancel.png) |
| [TC-ONB-004](#tc-onb-004) | Auth / Sign-Up | Dismiss Auth Bottom Sheet & retensi layar latar | Edge | **PASS** | — | [04](./evidence/onboarding/04_after_dismiss_auth_sheet.png) |
| [TC-ONB-005](#tc-onb-005) | Skill Scan | Regresi BUG-01: Responsivitas tombol `"Mulai Skill Scan"` | Regression | **PASS** | BUG-01 Fixed | [05](./evidence/onboarding/05_after_tap_mulai_skill_scan.png), [06](./evidence/onboarding/06_after_tap_mulai_scan_inner.png) |
| [TC-ONB-006](#tc-onb-006) | Skill Scan | Pemilihan jawaban, tingkat keyakinan & navigasi ke Soal 2 | Positive | **PASS** | — | [07](./evidence/onboarding/07_skill_scan_answer_selected.png), [08](./evidence/onboarding/08_skill_scan_confidence_selected.png), [09](./evidence/onboarding/09_skill_scan_q2.png) |
| [TC-ONB-007](#tc-onb-007) | Skill Scan | Keluar di tengah Skill Scan (`Tutup`) & jalur `Lewati` | Edge | **PASS** | UX-NOTE-01 | [10](./evidence/onboarding/10_skill_scan_exit_midway.png), [11](./evidence/onboarding/11_after_lewati_skill_scan.png) |
| [TC-ONB-008](#tc-onb-008) | Auth / Sign-Up | Account Collision: Sign-Up guest plan memakai akun Google eksisting | Edge | **FAIL** | **NEW-BUG-01** | [12](./evidence/onboarding/12_after_google_signup_existing_account.png), [13](./evidence/onboarding/13_after_saving_plan.png), [14](./evidence/onboarding/14_home_after_onboarding.png), [15](./evidence/onboarding/15_home_verified_target.png) |
| [TC-ONB-009](#tc-onb-009) | Auth / Session | Logout bersih dari akun aktif kembali ke layar Welcome | Positive | **PASS** | — | [16](./evidence/onboarding/16_welcome_after_logout.png) |
| [TC-ONB-010](#tc-onb-010) | Auth / Login | Alur Login `"Hai, balik lagi!"` & pembatalan Google Picker | Negative | **PASS** | — | [17](./evidence/onboarding/17_login_screen.png), [18](./evidence/onboarding/18_login_google_picker.png), [19](./evidence/onboarding/19_login_google_cancel.png) |
| [TC-ONB-011](#tc-onb-011) | Auth / Login | Login sukses dengan akun eksisting menuju Beranda | Positive | **PASS** | — | [20](./evidence/onboarding/20_login_success_home.png) |
| [TC-ONB-012](#tc-onb-012) | Onboarding Header | Switch Login → Sign-Up baru & Toggle Audio OFF/ON | Positive / Edge | **PASS** | — | [21](./evidence/onboarding/21_login_to_signup_switch.png), [22](./evidence/onboarding/22_sound_toggle_off.png), [23](./evidence/onboarding/23_sound_toggle_on.png) |
| [TC-ONB-013](#tc-onb-013) | Part 1 – Step 1 | Validasi CTA `Lanjut` nonaktif & pergantian pilihan ujian | Negative / Positive | **PASS** | — | [24](./evidence/onboarding/24_exam_lanjut_disabled.png), [25](./evidence/onboarding/25_exam_switch_selection.png) |
| [TC-ONB-014](#tc-onb-014) | Part 1 – Step 2 | Opsi jenjang pendidikan & pemilihan `Kelas 12` | Positive | **PASS** | — | [26](./evidence/onboarding/26_education_level_options.png) |
| [TC-ONB-015](#tc-onb-015) | Part 1 – Step 3 | Pencarian Kampus 1: Gibberish, karakter spesial & boundary 1 char | Negative / Boundary | **PASS** | — | [27](./evidence/onboarding/27_step3_campus_search.png), [28](./evidence/onboarding/28_campus_search_gibberish.png), [29](./evidence/onboarding/29_campus_search_special_chars.png), [30](./evidence/onboarding/30_campus_search_1char_boundary.png) |
| [TC-ONB-016](#tc-onb-016) | Part 1 – Step 3–4 | Pencarian Kampus 1 & Jurusan 1 (Positive + Negative Search) | Positive / Negative | **PASS** | — | [31](./evidence/onboarding/31_campus_search_ugm_result.png), [32](./evidence/onboarding/32_campus_ugm_selected.png), [33](./evidence/onboarding/33_major_search_ugm_initial.png), [34](./evidence/onboarding/34_major_search_negative.png), [35](./evidence/onboarding/35_major_search_positive_ugm.png) |
| [TC-ONB-017](#tc-onb-017) | Part 1 – Step 3–4 | Integritas data: Ganti Kampus 1 (`UGM` → `UI`) mereset daftar Jurusan 1 | Edge / Boundary | **PASS** | — | [36](./evidence/onboarding/36_campus_switch_major_reset.png), [37](./evidence/onboarding/37_second_campus_initial.png) |
| [TC-ONB-018](#tc-onb-018) | Part 1 – Navigasi | Perilaku tombol Android Hardware Back di tengah alur onboarding | Edge | **FAIL** | **NEW-BUG-02** | [36](./evidence/onboarding/36_campus_switch_major_reset.png) |
| [TC-ONB-019](#tc-onb-019) | Part 1 – Step 5–6 | Validasi duplikasi Pilihan 1 & Pilihan 2 (Kampus & Jurusan identik) | Negative / Edge | **FAIL** | **NEW-BUG-03** | [38](./evidence/onboarding/38_second_campus_duplicate_ui.png), [39](./evidence/onboarding/39_second_campus_duplicate_next.png), [40](./evidence/onboarding/40_second_major_duplicate_check.png), [41](./evidence/onboarding/41_second_major_duplicate_selected.png), [42](./evidence/onboarding/42_after_duplicate_choice2_next.png) |
| [TC-ONB-020](#tc-onb-020) | Part 1 – Step 7 | Pencarian Asal Sekolah (Negative fiktif & Positive valid) | Negative / Positive | **PASS** | — | [43](./evidence/onboarding/43_school_search_negative.png), [44](./evidence/onboarding/44_school_search_positive.png), [45](./evidence/onboarding/45_after_school_next.png) |
| [TC-ONB-021](#tc-onb-021) | Part 1 – Step 8 | Ujian Tambahan: Multi-Select & Mutual Exclusivity (`"Hanya SNBT saja"`) | Positive / Edge | **PASS** | — | [46](./evidence/onboarding/46_additional_exams_multiselect.png), [47](./evidence/onboarding/47_additional_exams_mutual_exclusivity.png), [48](./evidence/onboarding/48_referral_source.png) |
| [TC-ONB-022](#tc-onb-022) | Part 1 – State | Navigasi mundur 7 langkah (`< Kembali`) & State Preservation lintas layar | Edge | **PASS** | — | [49](./evidence/onboarding/49_back_to_education_level.png), [53](./evidence/onboarding/53_after_grad_year_next.png), [54](./evidence/onboarding/54_back_at_referral_source.png) |
| [TC-ONB-023](#tc-onb-023) | Part 1 – Branching | Branching `Gap year / Alumni` & Boundary kelayakan Tahun Lulus SNBT (`BUG-05`) | Boundary / Regression | **FAIL** | **NEW-BUG-04** | [50](./evidence/onboarding/50_gap_year_selected.png), [51](./evidence/onboarding/51_after_gap_year_next.png), [52](./evidence/onboarding/52_grad_year_2022_selected.png), [53](./evidence/onboarding/53_after_grad_year_next.png) |
| [TC-ONB-024](#tc-onb-024) | Part 1 → Part 2 | Sumber Referral, Ringkasan Bagian 1 & Validasi Level Kesiapan Bagian 2 | Positive / Negative | **PASS** | — | [54](./evidence/onboarding/54_back_at_referral_source.png), [55](./evidence/onboarding/55_part1_result_summary.png), [56](./evidence/onboarding/56_part2_skill_level.png) |
| [TC-ONB-025](#tc-onb-025) | Part 2 – Metode | Metode Belajar: Kontradiksi Multi-Select & konsistensi Mutual Exclusivity | Negative / Edge | **FAIL** | **NEW-BUG-05** | [57](./evidence/onboarding/57_part2_math_warmup.png), [58](./evidence/onboarding/58_study_method_multi.png), [59](./evidence/onboarding/59_study_method_exclusivity_check.png), [60](./evidence/onboarding/60_part2_next_after_method.png) |
| [TC-ONB-026](#tc-onb-026) | Part 2 – Warmup | Tantangan Terbesar & Soal Pemanasan Matematika (Salah, Lock, Benar) | Positive / Negative | **NOT EXECUTED** | ADB Disconnected | — |
| [TC-ONB-027](#tc-onb-027) | Part 2 – Asesmen | Asesmen Fundamental, opsi skip & Ringkasan Bagian 2 | Positive / Edge | **NOT EXECUTED** | ADB Disconnected | — |
| [TC-ONB-028](#tc-onb-028) | Part 3 – Gaya Belajar | Gaya Belajar & Boundary Deselect semua hari belajar (0 hari) | Boundary / Negative | **NOT EXECUTED** | ADB Disconnected | — |
| [TC-ONB-029](#tc-onb-029) | Part 3 – Study Plan | Estimasi Skor, Study Plan & Toggle Reminder Notifikasi (ON/OFF) | Positive / Edge | **NOT EXECUTED** | ADB Disconnected | — |
| [TC-ONB-030](#tc-onb-030) | Part 3 – Finalisasi | Home Card Selection & Edge Case Rapid Double-Tap tombol `Lanjut` | Edge / Stress | **NOT EXECUTED** | ADB Disconnected | — |

---

## Detail Test Cases (`TC-ONB-001` – `TC-ONB-030`)

### TC-ONB-001
* **Judul:** Tampilan Auth Bottom Sheet pasca penyelesaian Onboarding
* **Kategori:** Positive | **Modul:** Auth / Sign-Up | **Status:** **PASS**
* **Prasyarat:** Pengguna telah menyelesaikan alur onboarding guest hingga langkah terakhir (CTA simpan rencana belajar).
* **Langkah Pengujian:**
  1. Selesaikan seluruh langkah onboarding hingga tombol pendaftaran muncul.
  2. Verifikasi tampilan Auth Bottom Sheet (opsi Google Sign-In, judul, dan tombol aksi).
* **Hasil Diharapkan:** Auth Bottom Sheet muncul rapi dengan opsi pendaftaran via Google dan teks dalam Bahasa Indonesia yang konsisten.
* **Hasil Aktual:** Auth Bottom Sheet tampil dengan benar dan responsif.
* **Evidence:** [`01_auth_bottom_sheet.png`](./evidence/onboarding/01_auth_bottom_sheet.png)

### TC-ONB-002
* **Judul:** Pemicu Google Account Picker saat Sign-Up
* **Kategori:** Positive | **Modul:** Auth / Sign-Up | **Status:** **PASS**
* **Prasyarat:** Berada pada layar Auth Bottom Sheet (`TC-ONB-001`).
* **Langkah Pengujian:**
  1. Tap tombol `"Lanjutkan dengan Google"`.
  2. Amati dialog pemilihan akun Google dari sistem Android.
* **Hasil Diharapkan:** Google Account Picker terbuka dan menampilkan daftar akun Google aktif di perangkat.
* **Hasil Aktual:** Google Account Picker tampil normal dan siap dipilih.
* **Evidence:** [`02_google_account_picker.png`](./evidence/onboarding/02_google_account_picker.png)

### TC-ONB-003
* **Judul:** Pembatalan (*Cancel*) Google Account Picker saat Sign-Up
* **Kategori:** Negative | **Modul:** Auth / Sign-Up | **Status:** **PASS**
* **Prasyarat:** Google Account Picker sedang terbuka dari layar Sign-Up (`TC-ONB-002`).
* **Langkah Pengujian:**
  1. Tekan area luar / Back pada dialog Google Account Picker untuk membatalkan autentikasi.
  2. Verifikasi kondisi aplikasi pasca pembatalan.
* **Hasil Diharapkan:** Aplikasi tidak crash/freeze, tidak memunculkan error mentah, dan kembali aman ke layar Auth Bottom Sheet.
* **Hasil Aktual:** Aplikasi kembali mulus ke layar Auth tanpa crash atau pesan error tak tertangani.
* **Evidence:** [`03_after_google_cancel.png`](./evidence/onboarding/03_after_google_cancel.png)

### TC-ONB-004
* **Judul:** Dismiss Auth Bottom Sheet & retensi layar latar
* **Kategori:** Edge | **Modul:** Auth / Sign-Up | **Status:** **PASS**
* **Prasyarat:** Auth Bottom Sheet sedang terbuka di atas layar hasil akhir onboarding.
* **Langkah Pengujian:**
  1. Tutup / dismiss Auth Bottom Sheet (tap scrim luar atau tombol tutup).
  2. Verifikasi apakah layar hasil onboarding/Skill Scan di belakangnya tetap utuh.
* **Hasil Diharapkan:** Bottom Sheet tertutup rapi tanpa menghapus progres onboarding dan menampilkan layar sebelumnya secara utuh.
* **Hasil Aktual:** Bottom Sheet tertutup bersih dan layar penawaran Skill Scan tetap tampil utuh.
* **Evidence:** [`04_after_dismiss_auth_sheet.png`](./evidence/onboarding/04_after_dismiss_auth_sheet.png)

### TC-ONB-005
* **Judul:** Regresi BUG-01: Responsivitas tombol `"Mulai Skill Scan"`
* **Kategori:** Regression | **Modul:** Skill Scan | **Status:** **PASS (BUG-01 FIXED)**
* **Prasyarat:** Berada di layar intro Skill Scan pasca onboarding.
* **Langkah Pengujian:**
  1. Tap tombol `"Mulai Skill Scan"`.
  2. Tap CTA mulai di layar instruksi dalam Skill Scan.
  3. Verifikasi apakah layar berpindah ke Soal 1 Skill Scan.
* **Hasil Diharapkan:** Tombol responsif (tidak macet seperti pada laporan `BUG-01`) dan langsung memuat Soal 1 Skill Scan.
* **Hasil Aktual:** Tombol responsif sepenuhnya; layar berhasil masuk ke instruksi dan lanjut ke Soal 1 Skill Scan. **BUG-01 terkonfirmasi sudah diperbaiki.**
* **Evidence:** [`05_after_tap_mulai_skill_scan.png`](./evidence/onboarding/05_after_tap_mulai_skill_scan.png), [`06_after_tap_mulai_scan_inner.png`](./evidence/onboarding/06_after_tap_mulai_scan_inner.png)

### TC-ONB-006
* **Judul:** Pemilihan jawaban, tingkat keyakinan & navigasi ke Soal 2 Skill Scan
* **Kategori:** Positive | **Modul:** Skill Scan | **Status:** **PASS**
* **Prasyarat:** Berada pada Soal 1 Skill Scan (`TC-ONB-005`).
* **Langkah Pengujian:**
  1. Pilih salah satu opsi jawaban pada Soal 1.
  2. Pilih tingkat keyakinan (*confidence level*).
  3. Tap tombol lanjut ke soal berikutnya.
* **Hasil Diharapkan:** Opsi jawaban dan keyakinan ter-highlight dengan jelas, tombol lanjut aktif, dan layar berpindah ke Soal 2 dengan indikator progres terbarui.
* **Hasil Aktual:** Jawaban dan tingkat keyakinan terpilih normal dan berhasil berpindah ke Soal 2.
* **Evidence:** [`07_skill_scan_answer_selected.png`](./evidence/onboarding/07_skill_scan_answer_selected.png), [`08_skill_scan_confidence_selected.png`](./evidence/onboarding/08_skill_scan_confidence_selected.png), [`09_skill_scan_q2.png`](./evidence/onboarding/09_skill_scan_q2.png)

### TC-ONB-007
* **Judul:** Keluar di tengah Skill Scan (`Tutup`) & jalur `Lewati`
* **Kategori:** Edge | **Modul:** Skill Scan | **Status:** **PASS (dengan UX-NOTE-01)**
* **Prasyarat:** Sedang berada pada Soal 2 Skill Scan (`TC-ONB-006`).
* **Langkah Pengujian:**
  1. Tap tombol `Tutup` di tengah pengerjaan Skill Scan.
  2. Amati apakah muncul dialog konfirmasi keluar.
  3. Tap opsi `Lewati` pada layar Skill Scan untuk melewati diagnostik.
* **Hasil Diharapkan:** Pengguna dapat keluar dan melewati Skill Scan dengan aman menuju Auth/Beranda (idealnya disertai konfirmasi keluar agar progres tidak hilang tak sengaja).
* **Hasil Aktual:** Jalur keluar dan `Lewati` berfungsi tanpa error dan mengarahkan ke langkah autentikasi. *(Catatan UX: `Tutup` keluar langsung tanpa konfirmasi dialog — dicatat sebagai `UX-NOTE-01`).*
* **Evidence:** [`10_skill_scan_exit_midway.png`](./evidence/onboarding/10_skill_scan_exit_midway.png), [`11_after_lewati_skill_scan.png`](./evidence/onboarding/11_after_lewati_skill_scan.png)

### TC-ONB-008
* **Judul:** Account Collision: Sign-Up guest plan memakai akun Google eksisting
* **Kategori:** Edge / Data Integrity | **Modul:** Auth / Sign-Up | **Status:** **FAIL (`NEW-BUG-01`)**
* **Prasyarat:** Pengguna guest telah menyelesaikan onboarding dengan target baru (`IPB - Kedokteran`), lalu masuk ke Auth Bottom Sheet. Akun Google `slsabilatami10@gmail.com` sudah terdaftar sebelumnya dengan profil lama (`UI - Pendidikan Dokter`).
* **Langkah Pengujian:**
  1. Pilih `"Lanjutkan dengan Google"` dari alur Sign-Up guest onboarding.
  2. Pilih akun Google eksisting `slsabilatami10@gmail.com`.
  3. Amati layar konfirmasi penyimpanan rencana belajar.
  4. Masuk ke Beranda dan periksa target PTN/Jurusan yang ditampilkan.
* **Hasil Diharapkan:** Sistem mendeteksi akun sudah terdaftar dan menampilkan dialog konflik (*"Gunakan profil lama"* vs *"Timpa dengan rencana baru"*), ATAU secara akurat menyimpan rencana baru sesuai pesan konfirmasi.
* **Hasil Aktual:** Layar menampilkan pesan sukses menyesatkan **`"Akunmu sudah jadi, salsabila! Rencanamu tersimpan."`**, tetapi ketika masuk Beranda, rencana baru (`IPB - Kedokteran`) **dibuang diam-diam** dan Beranda memuat target lama (`UI - Pendidikan Dokter`).
* **Evidence:** [`12_after_google_signup_existing_account.png`](./evidence/onboarding/12_after_google_signup_existing_account.png), [`13_after_saving_plan.png`](./evidence/onboarding/13_after_saving_plan.png), [`14_home_after_onboarding.png`](./evidence/onboarding/14_home_after_onboarding.png), [`15_home_verified_target.png`](./evidence/onboarding/15_home_verified_target.png)

### TC-ONB-009
* **Judul:** Logout bersih dari akun aktif kembali ke layar Welcome
* **Kategori:** Positive | **Modul:** Auth / Session | **Status:** **PASS**
* **Prasyarat:** Pengguna dalam kondisi sudah login di Beranda (`TC-ONB-008`).
* **Langkah Pengujian:**
  1. Masuk ke menu Pengaturan / Lainnya dan pilih Logout.
  2. Konfirmasi logout dan verifikasi layar tujuan.
* **Hasil Diharapkan:** Sesi pengguna dibersihkan dan aplikasi mengarahkan kembali ke layar Welcome dengan opsi `"Mulai"` dan `"Sudah punya akun? Masuk"`.
* **Hasil Aktual:** Logout berhasil bersih dan layar Welcome tampil normal.
* **Evidence:** [`16_welcome_after_logout.png`](./evidence/onboarding/16_welcome_after_logout.png)

### TC-ONB-010
* **Judul:** Alur Login `"Hai, balik lagi!"` & pembatalan Google Picker
* **Kategori:** Negative | **Modul:** Auth / Login | **Status:** **PASS**
* **Prasyarat:** Berada di layar Welcome setelah logout (`TC-ONB-009`).
* **Langkah Pengujian:**
  1. Tap `"Sudah punya akun? Masuk"` untuk membuka layar Login.
  2. Tap `"Masuk dengan Google"` hingga Google Account Picker muncul.
  3. Batalkan pemilihan akun pada Google Account Picker.
* **Hasil Diharapkan:** Layar Login `"Hai, balik lagi!"` tampil, Google Picker muncul, dan pembatalan mengembalikan pengguna ke layar Login tanpa error/crash.
* **Hasil Aktual:** Seluruh transisi dan pembatalan berjalan bersih tanpa crash.
* **Evidence:** [`17_login_screen.png`](./evidence/onboarding/17_login_screen.png), [`18_login_google_picker.png`](./evidence/onboarding/18_login_google_picker.png), [`19_login_google_cancel.png`](./evidence/onboarding/19_login_google_cancel.png)

### TC-ONB-011
* **Judul:** Login sukses dengan akun eksisting menuju Beranda
* **Kategori:** Positive | **Modul:** Auth / Login | **Status:** **PASS**
* **Prasyarat:** Berada di layar Login (`TC-ONB-010`).
* **Langkah Pengujian:**
  1. Tap `"Masuk dengan Google"` dan pilih akun Google eksisting (`slsabilatami10@gmail.com`).
  2. Verifikasi redirect ke Beranda dengan data profil pengguna terpulihkan.
* **Hasil Diharapkan:** Login berhasil tanpa mengulang onboarding dan langsung menampilkan Beranda sesuai profil akun.
* **Hasil Aktual:** Login berhasil dan langsung masuk ke Beranda dengan profil akun tersinkronisasi.
* **Evidence:** [`20_login_success_home.png`](./evidence/onboarding/20_login_success_home.png)

### TC-ONB-012
* **Judul:** Switch Login → Sign-Up baru & Toggle Audio OFF/ON pada header Onboarding
* **Kategori:** Positive / Edge | **Modul:** Onboarding Header | **Status:** **PASS**
* **Prasyarat:** Logout kembali ke layar Welcome → buka layar Login.
* **Langkah Pengujian:**
  1. Dari layar Login, tap tautan daftar/mulai baru untuk berpindah ke alur onboarding.
  2. Pada header onboarding, tap ikon suara untuk mematikan audio (OFF).
  3. Tap kembali ikon suara untuk mengaktifkan audio (ON).
* **Hasil Diharapkan:** Perpindahan dari Login ke onboarding berjalan mulus; ikon audio berubah visual secara akurat antara status OFF dan ON.
* **Hasil Aktual:** Transisi ke onboarding berhasil dan toggle audio OFF/ON merespons akurat pada ikon header.
* **Evidence:** [`21_login_to_signup_switch.png`](./evidence/onboarding/21_login_to_signup_switch.png), [`22_sound_toggle_off.png`](./evidence/onboarding/22_sound_toggle_off.png), [`23_sound_toggle_on.png`](./evidence/onboarding/23_sound_toggle_on.png)

### TC-ONB-013
* **Judul:** Validasi CTA `Lanjut` nonaktif & pergantian pilihan ujian (Step 1)
* **Kategori:** Negative / Positive | **Modul:** Part 1 – Step 1 | **Status:** **PASS**
* **Prasyarat:** Berada pada Step 1 Onboarding (Pemilihan Ujian) dalam kondisi belum memilih opsi apa pun.
* **Langkah Pengujian:**
  1. Verifikasi kondisi tombol `Lanjut` saat belum ada pilihan, lalu coba tap tombol tersebut.
  2. Pilih satu jenis ujian, lalu ganti pilihan ke `UTBK-SNBT`.
  3. Tap `Lanjut`.
* **Hasil Diharapkan:** Tombol `Lanjut` nonaktif (abu-abu) dan tidak melompat ke langkah berikutnya saat belum ada pilihan; pergantian single-select mengganti highlight secara eksklusif dan mengaktifkan `Lanjut`.
* **Hasil Aktual:** CTA terblokir saat kosong, pergantian pilihan bekerja eksklusif, dan `Lanjut` berfungsi normal.
* **Evidence:** [`24_exam_lanjut_disabled.png`](./evidence/onboarding/24_exam_lanjut_disabled.png), [`25_exam_switch_selection.png`](./evidence/onboarding/25_exam_switch_selection.png)

### TC-ONB-014
* **Judul:** Opsi jenjang pendidikan & pemilihan `Kelas 12` (Step 2)
* **Kategori:** Positive | **Modul:** Part 1 – Step 2 | **Status:** **PASS**
* **Prasyarat:** Telah memilih `UTBK-SNBT` di Step 1.
* **Langkah Pengujian:**
  1. Verifikasi seluruh opsi jenjang pendidikan yang tersedia pada layar *"Kamu sekarang di kelas berapa?"*.
  2. Pilih `Kelas 12` dan tap `Lanjut`.
* **Hasil Diharapkan:** Opsi jenjang lengkap (termasuk `Kelas 10`, `Kelas 11`, `Kelas 12`, `Gap year / Alumni`) tampil jelas dan navigasi ke pencarian kampus utama berhasil.
* **Hasil Aktual:** Opsi jenjang tampil lengkap dan pemilihan `Kelas 12` melanjutkan ke Step 3 (Pencarian Kampus).
* **Evidence:** [`26_education_level_options.png`](./evidence/onboarding/26_education_level_options.png)

### TC-ONB-015
* **Judul:** Pencarian Kampus 1: Gibberish, karakter spesial & boundary 1 karakter
* **Kategori:** Negative / Boundary | **Modul:** Part 1 – Step 3 | **Status:** **PASS**
* **Prasyarat:** Berada pada layar *"Kampus impian utamamu?"*.
* **Langkah Pengujian:**
  1. Ketik kata acak/gibberish (mis. `xyzqwerty999`) pada kolom pencarian kampus.
  2. Hapus, lalu ketik karakter spesial (mis. `@#$%^&*`).
  3. Hapus, lalu ketik 1 karakter (boundary minimum search, mis. `U`).
* **Hasil Diharapkan:** Input gibberish dan karakter spesial ditangani dengan *empty state* bersih tanpa crash; input 1 karakter tidak memicu error dan memfilter secara stabil.
* **Hasil Aktual:** Seluruh input negatif dan batas 1 karakter ditangani stabil dengan pesan hasil kosong yang rapi.
* **Evidence:** [`27_step3_campus_search.png`](./evidence/onboarding/27_step3_campus_search.png), [`28_campus_search_gibberish.png`](./evidence/onboarding/28_campus_search_gibberish.png), [`29_campus_search_special_chars.png`](./evidence/onboarding/29_campus_search_special_chars.png), [`30_campus_search_1char_boundary.png`](./evidence/onboarding/30_campus_search_1char_boundary.png)

### TC-ONB-016
* **Judul:** Pencarian Kampus 1 & Jurusan 1 (Positive + Negative Search)
* **Kategori:** Positive / Negative | **Modul:** Part 1 – Step 3–4 | **Status:** **PASS**
* **Prasyarat:** Berada pada layar pencarian kampus (`TC-ONB-015`).
* **Langkah Pengujian:**
  1. Cari `"UGM"`, pilih `Universitas Gadjah Mada (UGM)`, dan tap `Lanjut`.
  2. Pada layar Jurusan 1, ketik nama jurusan fiktif (negative search).
  3. Hapus, lalu cari jurusan valid di UGM dan pilih hasilnya.
* **Hasil Diharapkan:** Daftar jurusan dinamis sesuai kampus terpilih (`UGM`), pencarian jurusan fiktif menampilkan empty state rapi, dan pencarian valid menampilkan prodi UGM terkait.
* **Hasil Aktual:** Pencarian kampus UGM dan jurusan terkait (negatif & positif) berjalan akurat.
* **Evidence:** [`31_campus_search_ugm_result.png`](./evidence/onboarding/31_campus_search_ugm_result.png), [`32_campus_ugm_selected.png`](./evidence/onboarding/32_campus_ugm_selected.png), [`33_major_search_ugm_initial.png`](./evidence/onboarding/33_major_search_ugm_initial.png), [`34_major_search_negative.png`](./evidence/onboarding/34_major_search_negative.png), [`35_major_search_positive_ugm.png`](./evidence/onboarding/35_major_search_positive_ugm.png)

### TC-ONB-017
* **Judul:** Integritas data: Ganti Kampus 1 (`UGM` → `UI`) mereset daftar Jurusan 1
* **Kategori:** Edge / Boundary | **Modul:** Part 1 – Step 3–4 | **Status:** **PASS**
* **Prasyarat:** Pengguna telah memilih `UGM` dan jurusan di UGM (`TC-ONB-016`).
* **Langkah Pengujian:**
  1. Kembali ke layar Kampus 1 menggunakan tombol in-app `< Kembali`.
  2. Ganti pilihan kampus dari `UGM` menjadi `Universitas Indonesia (UI)` dan tap `Lanjut`.
  3. Verifikasi apakah pilihan jurusan UGM sebelumnya ter-reset dan daftar jurusan berubah menjadi milik UI (`S1 - Kedokteran`), lalu lanjut ke Pilihan Kampus 2.
* **Hasil Diharapkan:** Tidak terjadi *stale/orphan data* jurusan UGM pada kampus UI; pilihan jurusan di-reset dan menampilkan daftar prodi UI.
* **Hasil Aktual:** Pilihan jurusan lama ter-reset bersih dan menampilkan prodi milik UI, lalu lanjut ke layar Kampus Pilihan 2.
* **Evidence:** [`36_campus_switch_major_reset.png`](./evidence/onboarding/36_campus_switch_major_reset.png), [`37_second_campus_initial.png`](./evidence/onboarding/37_second_campus_initial.png)

### TC-ONB-018
* **Judul:** Perilaku tombol Android Hardware Back di tengah alur onboarding
* **Kategori:** Edge | **Modul:** Part 1 – Navigasi | **Status:** **FAIL (`NEW-BUG-02`)**
* **Prasyarat:** Pengguna berada di tengah langkah onboarding Part 1 (mis. Step 4 Jurusan 1).
* **Langkah Pengujian:**
  1. Tekan tombol sistem **Android Hardware Back** (`KEYCODE_BACK` / gesture back sistem).
  2. Amati respons navigasi aplikasi.
* **Hasil Diharapkan:** Aplikasi mundur 1 langkah ke layar onboarding sebelumnya (konsisten dengan tombol in-app `< Kembali` dan standar navigasi Android).
* **Hasil Aktual:** Menekan Android Hardware Back langsung **me-minimize aplikasi ke layar Home Android** alih-alih kembali ke langkah sebelumnya. Saat aplikasi dibuka kembali, state layar terakhir tetap terjaga.
* **Evidence:** [`36_campus_switch_major_reset.png`](./evidence/onboarding/36_campus_switch_major_reset.png) *(verifikasi layar pasca resume dari background)*

### TC-ONB-019
* **Judul:** Validasi duplikasi Pilihan 1 & Pilihan 2 (Kampus & Jurusan identik)
* **Kategori:** Negative / Edge | **Modul:** Part 1 – Step 5–6 | **Status:** **FAIL (`NEW-BUG-03`)**
* **Prasyarat:** Pilihan 1 sudah ditetapkan ke `Universitas Indonesia (UI)` – `S1 Kedokteran`, dan pengguna berada di layar Kampus Pilihan 2 (`37`).
* **Langkah Pengujian:**
  1. Pilih kembali `Universitas Indonesia (UI)` sebagai Kampus Pilihan 2 dan tap `Lanjut`.
  2. Pada layar *"Jurusan kedua di Universitas Indonesia (UI)?"*, cari `"Kedokteran"`.
  3. Pilih `S1 - Kedokteran` (identik dengan Pilihan 1) dan tap `Lanjut`.
* **Hasil Diharapkan:** Sistem memblokir atau menampilkan peringatan validasi bahwa kombinasi Kampus + Jurusan Pilihan 2 tidak boleh sama persis dengan Pilihan 1 (sesuai aturan seleksi SNBT).
* **Hasil Aktual:** Aplikasi **menerima Pilihan 1 dan Pilihan 2 yang 100% identik** (`UI - Kedokteran` & `UI - Kedokteran`) tanpa peringatan atau blokir apa pun, lalu langsung melaju ke layar *"Kamu sekolah di mana?"*.
* **Evidence:** [`38_second_campus_duplicate_ui.png`](./evidence/onboarding/38_second_campus_duplicate_ui.png), [`39_second_campus_duplicate_next.png`](./evidence/onboarding/39_second_campus_duplicate_next.png), [`40_second_major_duplicate_check.png`](./evidence/onboarding/40_second_major_duplicate_check.png), [`41_second_major_duplicate_selected.png`](./evidence/onboarding/41_second_major_duplicate_selected.png), [`42_after_duplicate_choice2_next.png`](./evidence/onboarding/42_after_duplicate_choice2_next.png)

### TC-ONB-020
* **Judul:** Pencarian Asal Sekolah (Negative fiktif & Positive valid)
* **Kategori:** Negative / Positive | **Modul:** Part 1 – Step 7 | **Status:** **PASS**
* **Prasyarat:** Berada di layar *"Kamu sekolah di mana?"* (`42`).
* **Langkah Pengujian:**
  1. Ketik nama sekolah fiktif `"SekolahFiktif999"` pada kolom pencarian.
  2. Hapus input, lalu ketik `"SMAN 1 Jakarta"`.
  3. Pilih `"SMAN 1 JAKARTA — KOTA JAKARTA PUSAT, DKI JAKARTA"` dan tap `Lanjut`.
* **Hasil Diharapkan:** Pencarian fiktif menampilkan pesan `"Sekolah tidak ditemukan"`; pencarian valid menampilkan data sekolah + kota/provinsi dan lanjut ke langkah Ujian Tambahan (untuk `Kelas 12`, layar Tahun Lulus dilewati).
* **Hasil Aktual:** Empty state tampil rapi, hasil sekolah valid terpilih akurat, dan layar langsung berlanjut ke *"Selain SNBT, ikut ujian lain juga?"*.
* **Evidence:** [`43_school_search_negative.png`](./evidence/onboarding/43_school_search_negative.png), [`44_school_search_positive.png`](./evidence/onboarding/44_school_search_positive.png), [`45_after_school_next.png`](./evidence/onboarding/45_after_school_next.png)

### TC-ONB-021
* **Judul:** Ujian Tambahan: Multi-Select & Mutual Exclusivity (`"Hanya SNBT saja"`)
* **Kategori:** Positive / Edge | **Modul:** Part 1 – Step 8 | **Status:** **PASS**
* **Prasyarat:** Berada di layar *"Selain SNBT, ikut ujian lain juga?"* (`45`).
* **Langkah Pengujian:**
  1. Pilih lebih dari satu opsi: `Ujian Mandiri PTN` dan `SNBP`.
  2. Verifikasi kedua opsi aktif bersamaan.
  3. Tap opsi eksklusif `"Hanya SNBT saja"`.
  4. Tap `Lanjut`.
* **Hasil Diharapkan:** Multi-select mengizinkan pemilihan ganda, dan memilih `"Hanya SNBT saja"` secara otomatis me-deselect opsi lain sebelumnya sebelum lanjut ke Sumber Referral.
* **Hasil Aktual:** Multi-select bekerja normal, `"Hanya SNBT saja"` otomatis me-deselect `Ujian Mandiri PTN` & `SNBP`, dan berhasil masuk ke *"Kamu tahu Oyen dari mana?"*.
* **Evidence:** [`46_additional_exams_multiselect.png`](./evidence/onboarding/46_additional_exams_multiselect.png), [`47_additional_exams_mutual_exclusivity.png`](./evidence/onboarding/47_additional_exams_mutual_exclusivity.png), [`48_referral_source.png`](./evidence/onboarding/48_referral_source.png)

### TC-ONB-022
* **Judul:** Navigasi mundur 7 langkah (`< Kembali`) & State Preservation lintas layar
* **Kategori:** Edge | **Modul:** Part 1 – State | **Status:** **PASS**
* **Prasyarat:** Berada di layar Sumber Referral (`48`) setelah mengisi seluruh langkah Bagian 1.
* **Langkah Pengujian:**
  1. Tekan tombol in-app `< Kembali` sebanyak 7 kali berturut-turut hingga kembali ke layar Jenjang Pendidikan (`Step 2`).
  2. Verifikasi status pilihan `Kelas 12` masih tersimpan.
  3. Navigasi maju kembali melalui seluruh langkah Bagian 1 (Kampus 1, Jurusan 1, Kampus 2, Jurusan 2, Sekolah, Ujian Tambahan) menuju Sumber Referral.
* **Hasil Diharapkan:** Tidak ada data yang hilang saat mundur 7 langkah maupun saat kembali melangkah maju hingga Sumber Referral.
* **Hasil Aktual:** Pilihan `Kelas 12`, `Universitas Indonesia (UI)`, jurusan, sekolah, dan ujian tambahan tetap tersimpan utuh hingga kembali ke layar Sumber Referral.
* **Evidence:** [`49_back_to_education_level.png`](./evidence/onboarding/49_back_to_education_level.png), [`53_after_grad_year_next.png`](./evidence/onboarding/53_after_grad_year_next.png), [`54_back_at_referral_source.png`](./evidence/onboarding/54_back_at_referral_source.png)

### TC-ONB-023
* **Judul:** Branching `Gap year / Alumni` & Boundary kelayakan Tahun Lulus SNBT (`BUG-05`)
* **Kategori:** Boundary / Regression | **Modul:** Part 1 – Branching | **Status:** **FAIL (`NEW-BUG-04`)**
* **Prasyarat:** Berada di layar Jenjang Pendidikan (`49`) dengan ujian utama `UTBK-SNBT`.
* **Langkah Pengujian:**
  1. Ganti pilihan dari `Kelas 12` menjadi `Gap year / Alumni`, lalu tap `Lanjut`.
  2. Periksa daftar opsi tahun pada layar kondisional *"Kapan kamu lulus SMA?"*.
  3. Pilih boundary terbawah **`2022 atau sebelumnya`** (melewati batas resmi 3 tahun kelayakan SNBT) dan tap `Lanjut`.
* **Hasil Diharapkan:** Cabang `Gap year / Alumni` memunculkan layar Tahun Lulus dengan rentang tahun yang akurat dan memberikan informasi/peringatan kelayakan jika pengguna memilih lulusan di luar batas syarat resmi SNBT (3 tahun terakhir).
* **Hasil Aktual:** Cabang kondisional menampilkan `2025`, `2024`, `2023`, dan `2022 atau sebelumnya`. Memilih **`2022 atau sebelumnya`** lolos langsung ke layar berikutnya **tanpa peringatan atau info batas kelayakan SNBT**.
* **Evidence:** [`50_gap_year_selected.png`](./evidence/onboarding/50_gap_year_selected.png), [`51_after_gap_year_next.png`](./evidence/onboarding/51_after_gap_year_next.png), [`52_grad_year_2022_selected.png`](./evidence/onboarding/52_grad_year_2022_selected.png), [`53_after_grad_year_next.png`](./evidence/onboarding/53_after_grad_year_next.png)

### TC-ONB-024
* **Judul:** Sumber Referral, Ringkasan Bagian 1 & Validasi Level Kesiapan Bagian 2
* **Kategori:** Positive / Negative | **Modul:** Part 1 → Part 2 | **Status:** **PASS**
* **Prasyarat:** Berada di layar *"Kamu tahu Oyen dari mana?"* (`54`).
* **Langkah Pengujian:**
  1. Verifikasi tombol `Lanjut` nonaktif sebelum sumber referral dipilih.
  2. Pilih `TikTok` dan tap `Lanjut` menuju layar *"Bagian 1 selesai!"*.
  3. Tap `Lanjut Bagian 2` untuk masuk ke *"Seberapa siap kamu buat SNBT?"*.
  4. Coba tap tombol `Lanjut` dalam kondisi nonaktif (belum memilih), lalu pilih `Baru mulai persiapan` dan tap `Lanjut`.
* **Hasil Diharapkan:** Kedua layar memblokir CTA saat kosong, layar ringkasan Bagian 1 menampilkan progres `1/3 → 2/3` dengan benar, dan pemilihan level kesiapan melanjutkan ke langkah Metode Belajar.
* **Hasil Aktual:** Validasi disabled CTA di Sumber Referral dan Level Kesiapan bekerja akurat; transisi ke Bagian 2 berjalan lancar.
* **Evidence:** [`54_back_at_referral_source.png`](./evidence/onboarding/54_back_at_referral_source.png), [`55_part1_result_summary.png`](./evidence/onboarding/55_part1_result_summary.png), [`56_part2_skill_level.png`](./evidence/onboarding/56_part2_skill_level.png)

### TC-ONB-025
* **Judul:** Metode Belajar: Kontradiksi Multi-Select & konsistensi Mutual Exclusivity
* **Kategori:** Negative / Edge | **Modul:** Part 2 – Metode Belajar | **Status:** **FAIL (`NEW-BUG-05`)**
* **Prasyarat:** Berada di layar *"Biasanya pakai metode belajar apa?"* (`57`).
* **Langkah Pengujian:**
  1. Pilih 2 metode belajar aktif: `Ikut bimbel offline / online` dan `Latihan soal mandiri`.
  2. Tap opsi **`Belum nemu metode yang cocok`**.
  3. Amati apakah kedua metode sebelumnya otomatis ter-deselect, lalu tap `Lanjut`.
* **Hasil Diharapkan:** Memilih `"Belum nemu metode yang cocok"` otomatis me-deselect metode aktif lain (konsisten dengan perilaku `"Hanya SNBT saja"` pada `TC-ONB-021`) agar data preferensi belajar tidak kontradiktif.
* **Hasil Aktual:** Ketiga opsi (`Ikut bimbel offline / online`, `Latihan soal mandiri`, dan `Belum nemu metode yang cocok`) **tetap tercentang bersamaan** dan diterima oleh tombol `Lanjut` menuju layar *"Tantangan terbesar kamu apa?"*.
* **Evidence:** [`57_part2_math_warmup.png`](./evidence/onboarding/57_part2_math_warmup.png), [`58_study_method_multi.png`](./evidence/onboarding/58_study_method_multi.png), [`59_study_method_exclusivity_check.png`](./evidence/onboarding/59_study_method_exclusivity_check.png), [`60_part2_next_after_method.png`](./evidence/onboarding/60_part2_next_after_method.png)

### TC-ONB-026
* **Judul:** Tantangan Terbesar & Soal Pemanasan Matematika (Salah, Lock Jawaban, Benar)
* **Kategori:** Positive / Negative / Edge | **Modul:** Part 2 – Warmup | **Status:** **NOT EXECUTED** *(Koneksi wireless ADB terputus di layar `60`)*
* **Prasyarat:** Berada di layar *"Tantangan terbesar kamu apa?"* (`60`).
* **Langkah Pengujian:**
  1. Pilih ≥1 tantangan belajar dan tap `Lanjut` menuju Soal Pemanasan Matematika.
  2. Pilih jawaban salah dan verifikasi feedback salah serta kunci pilihan (tidak dapat diubah setelah submit).
  3. Lanjutkan ke soal berikutnya dan pilih jawaban benar; verifikasi akurasi kunci jawaban dan feedback.
* **Hasil Diharapkan:** Feedback salah/benar akurat, opsi terkunci pasca submit, dan perhitungan kunci jawaban sesuai kaidah matematika.
* **Hasil Aktual:** *Belum dieksekusi (ADB wireless terputus).*

### TC-ONB-027
* **Judul:** Asesmen Fundamental, opsi skip & Ringkasan Bagian 2
* **Kategori:** Positive / Edge | **Modul:** Part 2 – Asesmen | **Status:** **NOT EXECUTED** *(ADB Disconnected)*
* **Prasyarat:** Menyelesaikan Soal Pemanasan Matematika (`TC-ONB-026`).
* **Langkah Pengujian:**
  1. Uji pengisian atau opsi lewati pada layar Asesmen Fundamental.
  2. Verifikasi layar Ringkasan *"Bagian 2 selesai!"* dan transisi ke Bagian 3.
* **Hasil Diharapkan:** Data asesmen/skip tersimpan tanpa error dan progres berpindah ke `3 / 3`.
* **Hasil Aktual:** *Belum dieksekusi (ADB wireless terputus).*

### TC-ONB-028
* **Judul:** Gaya Belajar & Boundary Deselect semua hari belajar (0 hari)
* **Kategori:** Boundary / Negative | **Modul:** Part 3 – Gaya Belajar | **Status:** **NOT EXECUTED** *(ADB Disconnected)*
* **Prasyarat:** Memasuki Bagian 3 Onboarding (*Gaya belajar & rencana*).
* **Langkah Pengujian:**
  1. Pada layar pemilihan jadwal hari belajar, nonaktifkan (deselect) seluruh hari hingga terpilih `0 hari`.
  2. Verifikasi apakah tombol `Lanjut` menjadi nonaktif atau menampilkan peringatan minimum 1 hari belajar.
  3. Pilih kembali minimal 1 hari (boundary valid) dan lanjutkan.
* **Hasil Diharapkan:** Sistem mencegah pengguna menyimpan jadwal 0 hari belajar dan mengaktifkan CTA saat ≥1 hari dipilih.
* **Hasil Aktual:** *Belum dieksekusi (ADB wireless terputus).*

### TC-ONB-029
* **Judul:** Estimasi Skor, Study Plan & Toggle Reminder Notifikasi (ON/OFF)
* **Kategori:** Positive / Edge | **Modul:** Part 3 – Study Plan | **Status:** **NOT EXECUTED** *(ADB Disconnected)*
* **Prasyarat:** Menyelesaikan layar Gaya Belajar (`TC-ONB-028`).
* **Langkah Pengujian:**
  1. Verifikasi perhitungan/tampilan Estimasi Skor dan Study Plan sesuai target PTN yang dipilih di Bagian 1.
  2. Uji toggle pengingat belajar (Reminder) dari ON → OFF → ON dan respons prompt izin notifikasi Android.
* **Hasil Diharapkan:** Estimasi skor dan study plan konsisten dengan target, serta toggle reminder merespons akurat tanpa crash meskipun izin ditolak/dimatikan.
* **Hasil Aktual:** *Belum dieksekusi (ADB wireless terputus).*

### TC-ONB-030
* **Judul:** Home Card Selection & Edge Case Rapid Double-Tap tombol `Lanjut`
* **Kategori:** Edge / Stress | **Modul:** Part 3 – Finalisasi | **Status:** **NOT EXECUTED** *(ADB Disconnected)*
* **Prasyarat:** Berada pada tahap akhir Bagian 3 (pemilihan Home Card / finalisasi sebelum Auth).
* **Langkah Pengujian:**
  1. Pilih variasi Home Card dan verifikasi state terpilih.
  2. Lakukan *rapid double-tap* (2 ketukan cepat <200 ms) pada tombol `Lanjut`.
* **Hasil Diharapkan:** Mekanisme debounce/guard mencegah lompatan layar ganda (*double navigation*) atau request duplikat, dan mengarah tepat ke layar akhir onboarding / Auth.
* **Hasil Aktual:** *Belum dieksekusi (ADB wireless terputus).*

