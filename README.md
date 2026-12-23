# Oyen Tembus PTN — QA Bug Report

Dokumentasi hasil pengujian Manual QA (*Quality Assurance*) pada aplikasi mobile **Oyen Tembus PTN** (environment **Production**), mencakup laporan detail temuan bug (**BUG-01 s.d. BUG-07**), langkah reproduksi, hasil yang diharapkan vs. aktual, prioritas perbaikan, serta bukti rekaman layar dan tangkapan layar.

---

## Struktur Repositori

```text
oyenPTN/
├── README.md                              # Ringkasan repositori, struktur, & navigasi cepat
├── BUG_REPORT_OYEN_TEMBUS_PTN.md          # Laporan lengkap QA Bug Report (BUG-01 s.d. BUG-07)
└── evidence/                              # Bukti video & screenshot untuk setiap bug
    ├── bug01_mulai_scan_skill.mp4         # Evidence BUG-01 — Mulai scan skill (Registrasi)
    ├── bug02_cari_materi_exercise.mp4     # Evidence BUG-02 — Cari materi UTBK-SNBT (Exercise)
    ├── bug03_berlangganan_premium.mp4     # Evidence BUG-03 — Berlangganan premium (Premium)
    ├── bug04_bahasa_tidak_konsisten.mp4   # Evidence BUG-04 — Bahasa yang tidak konsisten
    ├── bug05_tahun_kelulusan.jpeg         # Evidence BUG-05 — Ketentuan angkatan UTBK (Registrasi)
    ├── bug06_target_kampus.mp4            # Evidence BUG-06 — Target Kampus (Beranda)
    └── bug07_mapping_misi_terlewat.mp4    # Evidence BUG-07 — Mapping misi terlewat (Beranda)
```

---

## Informasi Environment Pengujian

| Atribut | Detail |
| --- | --- |
| **Aplikasi** | Oyen Tembus PTN (`ai.oyentembusptn.app`, v1.0.0 / `versionCode=7`) |
| **Environment** | Production — Mobile App (Android) |
| **Perangkat** | Realme 5 Pro (`RMX1971`) |
| **Akun Pengujian** | `slsabilatami10@gmail.com` (BUG-01 s.d. BUG-06), `harfymalya@gmail.com` (BUG-07) |
| **Total Temuan** | **7 Bug** (`2 Critical`, `3 High`, `1 Medium`, `1 Low` — `4 P1`, `2 P2`, `1 P3`) |

---

## Ringkasan Temuan Bug

| ID | Judul | Modul | Severity | Priority | Frekuensi | Evidence |
| --- | --- | --- | :---: | :---: | --- | --- |
| [**BUG-01**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-01) | Production – Mulai scan skill – Registrasi | Registrasi | Critical | P1 | Every time | [Video](./evidence/bug01_mulai_scan_skill.mp4) |
| [**BUG-02**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-02) | Production – Cari materi UTBK-SNBT – Exercise | Exercise | High | P2 | Every time | [Video](./evidence/bug02_cari_materi_exercise.mp4) |
| [**BUG-03**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-03) | Production – Berlangganan premium – Premium | Premium | Critical | P1 | Every time | [Video](./evidence/bug03_berlangganan_premium.mp4) |
| [**BUG-04**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-04) | Production – Bahasa yang tidak konsisten – Semua bagian mobile | Semua bagian mobile | Low | P3 | Every time | [Video](./evidence/bug04_bahasa_tidak_konsisten.mp4) |
| [**BUG-05**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-05) | Production – Ketentuan angkatan yang dapat mengikuti UTBK – Registrasi | Registrasi | High | P1 | Every time | [Screenshot](./evidence/bug05_tahun_kelulusan.jpeg) |
| [**BUG-06**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-06) | Production – Target Kampus – Beranda | Beranda | High | P1 | Every time | [Video](./evidence/bug06_target_kampus.mp4) |
| [**BUG-07**](./BUG_REPORT_OYEN_TEMBUS_PTN.md#bug-07) | Production – Mapping misi terlewat – Beranda | Beranda | Medium | P2 | Once | [Video](./evidence/bug07_mapping_misi_terlewat.mp4) |

---

## Distribusi Severity & Priority

- **Severity:** `Critical` (**2** — BUG-01, BUG-03) · `High` (**3** — BUG-02, BUG-05, BUG-06) · `Medium` (**1** — BUG-07) · `Low` (**1** — BUG-04)
- **Priority:** `P1` (**4** — BUG-01, BUG-03, BUG-05, BUG-06) · `P2` (**2** — BUG-02, BUG-07) · `P3` (**1** — BUG-04)

---

## Cara Mengakses Laporan & Evidence

1. Buka dokumen utama [**BUG_REPORT_OYEN_TEMBUS_PTN.md**](./BUG_REPORT_OYEN_TEMBUS_PTN.md) untuk melihat *Steps to Reproduce*, *Expected Result*, *Actual Result*, dan rekomendasi prioritas perbaikan secara lengkap.
2. Klik tautan pada kolom **ID** di atas untuk langsung melompat ke detail bug terkait.
3. Klik tautan pada kolom **Evidence** untuk melihat tangkapan layar (`.jpeg`) atau membuka/mengunduh rekaman layar (`.mp4`) dari folder [`evidence/`](./evidence).
