# Sistem Akademik UML Diagram (Modul Minggu 3–12)

Repositori ini berisi artefak pemodelan UML dan dokumentasi arsitektur untuk **Sistem Informasi Akademik (SIAKAD)** yang mengintegrasikan modul dari **Minggu ke-3 hingga Minggu ke-12** sebagai bagian dari dokumentasi Ujian Tengah Semester (UTS).

## Informasi Penyusun
- **Nama**: Dira Rassya Alfatih
- **NIM**: 251635006
- **Program Studi**: Sistem Informasi

## Cakupan Modul Terintegrasi
- **PMB & Hierarki Pengguna**: `User`, `CalonMahasiswa`, `Mahasiswa`, `Dosen`, dan `AdminAkademik` (alur pendaftaran, pembayaran biaya pendaftaran, verifikasi admin, hingga aktivasi akun/NIM).
- **KRS & Mesin Validasi**: `Enrollment`, `Course`, `ValidationResult`, serta `IKrsValidationRule` (`CreditLimitRule`, `PrerequisiteRule`, `ScheduleConflictRule`, dan `PaymentStatusRule`) dengan penerapan **SRP**, **OCP**, serta pola **Strategy / Chain of Responsibility**.
- **Penjadwalan & Notifikasi**: `Schedule` dan `ScheduleObserver` (deteksi bentrok jadwal dan notifikasi perubahan jadwal menggunakan pola **Observer**).
- **Penilaian, Transkrip & Audit**: `Grade`, `Transcript`, dan `AuditLog` (penginputan nilai, perhitungan IPK, ekspor transkrip, serta pencatatan log perubahan nilai).
- **Keuangan (SPP) & Presensi QR**: `BillingPayment` dan `AttendanceQR` (status tagihan/pembayaran serta pembuatan dan pemindaian token QR sesi perkuliahan).

## Daftar File Diagram
- `usecase-diagram.mmd` — Use Case Diagram sistem akademik.
- `class-diagram.mmd` — Class Diagram terintegrasi Minggu 3–12 (orientasi vertikal `TB`).
- `sequence-pmb.mmd` — Sequence Diagram alur pendaftaran dan verifikasi PMB.
- `sequence-krs.mmd` — Sequence Diagram alur pengajuan, validasi, dan persetujuan KRS.

## Cara Membuka & Merender Diagram
1. Buka file berekstensi `.mmd` menggunakan editor teks atau **Visual Studio Code** (disarankan menggunakan ekstensi *Markdown Preview Mermaid Support* / *Mermaid*).
2. Alternatif lain, salin isi file `.mmd` ke **Mermaid Live Editor** untuk melihat tampilan visual dan mengekspor gambar ke format PNG atau SVG.

## Repositori & Dokumentasi Terkait
- Repositori PMB: `https://github.com/alfatih25222/sistem-pmb-api.git`
- Repositori KRS (Minggu 5–6): `https://github.com/alfatih25222/modul-krs-5-6.git`
- Repositori Diagram UML: `https://github.com/alfatih25222/sistem-akademik-uml-diagram.git`