# Pengauditan dan Asurans 2 — Pertemuan 3 (An'nisa Rahmi)

Paket artefak interaktif dan kertas kerja konsolidasi **Pertemuan 3**, disusun mengikuti struktur folder contoh dan menyambung secara konsisten (*single source of truth*) dengan hasil **Pertemuan 1 (PT Nusantara Distribusi Utama)** dan **Pertemuan 2 (PT Solaria Jaya Utama)**.

## Daftar File dalam Paket Ini
1. **`anatomi_1.html`** — Aplikasi web interaktif *Mesin Inspeksi Audit Isometrik* (100% offline single-file HTML/SVG/JS) dengan *switcher* dua kasus:
   - **Kasus P1 (PT Nusantara Distribusi Utama, 31 Des 2023, KKP A.100):** 4 modul inspeksi isometrik (Sham Sales & Cutoff `INV-9903`/`INV-9904`, Completeness `BL-5504` & Unrecorded AP `RR-3168`, Retur Fiktif `MC-402` & Write-off `WO-088`, Lapping Kas Sdri. Rina), toggle AJE-01 s.d. AJE-05, serta *Live Audit Readout* & simulasi opini SA 700.
   - **Kasus P2 (PT Solaria Jaya Utama, 31 Des 2024, SA 530):** Inspeksi sampling atribut ($N=5.760$, $n=80$, $d=3$, SER 3,75%, CUER 9.41% > TER 6,0%), penolakan *replace* sampel, dan verifikasi *tie-in* Piutang Rp 12,5 Miliar.
2. **`Book3D.html`** — *Buku Live 3D Interaktif (الكتاب الحي)* berisi 5 Bab (spread 2 halaman: Lab Pop-Up interaktif di kiri & Teori/Sticky Notes/Pull-Tab *Predict then Reveal* di kanan), lengkap dengan efek suara Web Audio API, Mode Dosen, Kalkulator Sampling Atribut, Kalkulator KKP A.100, dan Kuis Gamifikasi.
3. **`anatomi_interaktif_mesin_inspeksi_audit_siklus_penjualan_pt_ndu.md`** — Arsip kode HTML versi final dari `anatomi_1.html` (menyesuaikan struktur inventaris file contoh).
4. **`audit-data-siklus-penjualan-p3-konsolidasi.xlsx`** — Workbook Excel KKP konsolidasi dengan rumus aktif (`SUM`, `SUMIF`, `IF`, referensi antar-sheet) serta grafik perbandingan Unaudited vs Audited:
   - `Top_Schedule_NDU`: KKP A.100, Matriks Materialitas SA 320 (PM Rp 68,5 jt; TE Rp 51,375 jt; SUM Rp 2,56875 jt), Top Schedule, dan catatan rekonsiliasi EBT Audited (Rp 610.000.000).
   - `Schedule_AJE`: Daftar AJE-01 s.d. AJE-05 (Total Debet = Kredit Rp 1.310.000.000).
   - `WBS_WPL_NDU`: Working Balance Sheet & Working Profit & Loss Audited (Seimbang 100% di Rp 4.590.000.000).
   - `Sampling_PT_Solaria_P2`: Kertas Kerja Sampling Atribut (SER & CUER eksak ARO 5%) dan verifikasi *tie-in* Sub-Ledger Piutang Rp 12,5 Miliar.

## Cara Membuka File Interaktif
- Ekstrak file ZIP terlebih dahulu.
- Klik ganda `anatomi_1.html` atau `Book3D.html` untuk membukanya langsung di browser (Chrome/Edge/Firefox) tanpa memerlukan koneksi internet.
