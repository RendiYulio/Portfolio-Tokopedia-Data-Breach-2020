# Bagian 07 — Rencana Tindakan Korektif dan Preventif

Rencana tindakan disusun menggunakan kerangka corrective and preventive action (CAPA) yang membedakan tindakan korektif untuk mengatasi dampak insiden dan tindakan preventif untuk mencegah terulangnya insiden. Prioritas mengikuti tingkat risiko pada Tabel 10, dengan jadwal implementasi 0–120 hari, pemilik yang jelas, dan indikator verifikasi yang dapat diaudit.

## 7.1 Prinsip CAPA

Empat prinsip menjadi dasar rencana ini. Pertama, lindungi subjek data lebih dahulu: reset kata sandi, notifikasi, dan MFA harus mendahului perbaikan arsitektur jangka panjang. Kedua, perbaiki akar penyebab, bukan hanya gejala: hardening API, enkripsi, dan rotasi hashing harus disertai uji keamanan. Ketiga, bangun kapabilitas deteksi dan respons: SIEM/SOC, DLP, CSIRT, dan latihan tabletop harus dioperasionalkan, bukan hanya didokumentasikan. Keempat, jadikan tata kelola sebagai pengungkit: DPO, DPIA, SOP notifikasi 3×24 jam, dan audit independen memastikan kepatuhan berkelanjutan.

## 7.2 Rencana Tindakan

Tabel 11 merangkum sepuluh tindakan, jenis, prioritas, penanggung jawab, jadwal, dan indikator verifikasi.

**Tabel 11. Rencana tindakan korektif dan preventif**

| Kode | Tindakan | Jenis | Prioritas | PIC | Jadwal | Indikator / verifikasi |
|---|---|---|---|---|---|---|
| A1 | Paksa reset kata sandi dan notifikasi pengguna terdampak. | Korektif | P1 | CISO dan komunikasi | 0–7 hari | Bukti notifikasi dan log reset. |
| A2 | Aktifkan MFA/OTP untuk akun berisiko tinggi. | Korektif/preventif | P1 | Product dan security | 0–30 hari | Cakupan MFA dan laporan adopsi. |
| A3 | Hardening API: autentikasi, rate limiting, validasi input, WAF, OWASP API Top 10. | Preventif | P1 | CTO dan engineering | 30–60 hari | Hasil uji keamanan API. |
| A4 | Enkripsi at-rest dan field-level; rotasi hash ke Argon2id/bcrypt dengan salt. | Preventif | P1 | CISO dan engineering | 60 hari | Inventaris enkripsi dan hasil verifikasi. |
| A5 | SIEM/SOC 24/7, DLP, deteksi anomali, retensi log. | Preventif/detektif | P2 | CISO dan SOC | 60–90 hari | Runbook, alert tervalidasi, laporan pemantauan. |
| A6 | Bentuk CSIRT dan rencana tanggap insiden; tabletop exercise. | Korektif/preventif | P2 | CISO dan manajemen krisis | 30–90 hari | Dokumen IRP dan notulen latihan. |
| A7 | Inventarisasi API dan pihak ketiga; asesmen risiko pemasok. | Preventif | P2 | Vendor risk dan procurement | 60 hari | Register pemasok dan laporan asesmen. |
| A8 | Uji penetrasi independen dan gap assessment ISO/IEC 27001. | Preventif | P2 | CISO dan audit internal | 90–120 hari | Laporan pentest dan rencana remediasi. |
| A9 | Tunjuk DPO, susun DPIA, SOP notifikasi 3×24 jam, privacy by design. | Preventif | P1 | Legal dan DPO | 30–60 hari | SK DPO, DPIA, dan SOP. |
| A10 | Kampanye anti-phishing dan manajemen kata sandi. | Preventif | P3 | HR dan security awareness | 90 hari | Materi, partisipasi, dan hasil simulasi. |

*Sumber: Analisis penulis (2026) berdasarkan [1], [9]–[13], [23], [24].*



## 7.3 Roadmap Implementasi

Gambar 8 merangkum urutan implementasi dalam empat fase. Fase 1 berfokus pada stabilisasi dan perlindungan subjek data; Fase 2 pada hardening teknis; Fase 3 pada deteksi dan respons; Fase 4 pada assurance dan audit independen.

![Gambar 8. Roadmap implementasi CAPA 0–120 hari](../assets/images/fig08-capa-roadmap.png)

*Gambar 8. Roadmap implementasi CAPA 0–120 hari. Setiap fase memiliki keluaran yang dapat diverifikasi dan pemilik yang jelas. Sumber: Analisis penulis (2026).*

## 7.4 KPI dan Verifikasi

Keberhasilan rencana diukur dengan indikator yang terukur, bukan dengan pernyataan kepatuhan. Tabel 12 menyajikan KPI utama, definisi, target, dan bukti verifikasi.

**Tabel 12. KPI dan bukti verifikasi**

| KPI | Definisi | Target | Bukti verifikasi |
|---|---|---|---|
| Cakupan MFA | Persentase akun berisiko tinggi yang menggunakan MFA/OTP. | ≥ 95% dalam 30 hari | Dasbor adopsi dan log autentikasi. |
| MTTD | Mean time to detect aktivitas eksfiltrasi atau anomali akses data. | < 24 jam | Log SIEM, tiket alert, laporan SOC. |
| MTTR | Mean time to respond dan containment insiden kritis. | < 72 jam | Catatan insiden dan laporan post-mortem. |
| Patch kritis | Persentase kerentanan kritis yang ditutup sesuai SLA. | ≥ 90% dalam 30 hari | Tiket remediasi dan laporan pemindaian. |
| Pentest closure | Persentase temuan uji penetrasi yang ditutup. | ≥ 85% dalam 60 hari | Laporan pentest dan bukti regression testing. |
| Notifikasi | Kepatuhan notifikasi kegagalan perlindungan data. | 100% dalam 3×24 jam | SOP, log notifikasi, dan tanda terima. |
| Phishing simulation | Penurunan tingkat klik dan pelaporan simulasi phishing. | Klik < 5%; lapor > 70% | Hasil simulasi dan materi pelatihan. |
| Audit closure | Persentase temuan audit ISO/IEC 27001 yang ditutup. | ≥ 90% per tahun | Laporan audit dan rencana tindak lanjut. |

*Sumber: Analisis penulis (2026) berdasarkan [9]–[11], [23], [24].*

## 7.5 Executive Legal Brief

Ringkasan berikut dirancang untuk dibaca dalam 90 detik oleh pengambil keputusan yang tidak memiliki latar belakang teknis.



> **FAKTA**
>
> Berdasarkan sumber terbuka, sekitar 91 juta akun pengguna Tokopedia dan sekitar 7 juta akun merchant dilaporkan terekspos dan dipasarkan di forum peretas pada Mei 2020. Data yang dilaporkan beredar meliputi identitas dasar pengguna dan kata sandi dalam bentuk hash, sementara perusahaan menyatakan data pembayaran aman.
>
> **ISU**
>
> Pertanyaan utama tata kelola adalah bagaimana akses ilegal diperoleh, serta apakah kontrol perlindungan data, pemantauan dini, dan pemberitahuan kepada pengguna telah berjalan sesuai kewajiban penyelenggara sistem elektronik.
>
> **HUKUM**
>
> Untuk peristiwa 2020, UU ITE (Pasal 26, 30, 32, 46, dan 48), PP 71/2019, UU 8/1999, dan PP 80/2019 merupakan kerangka yang relevan. UU PDP 27/2022 menjadi tolok ukur kepatuhan saat ini, bukan dasar hukum retroaktif. Sejak 2 Januari 2026, Pasal 30 dan 46 UU ITE dialihkan ke Pasal 332 KUHP untuk perbuatan setelah tanggal tersebut.
>
> **KESENJANGAN**
>
> Log akses internal, bukti vektor eksploitasi spesifik, korelasi perangkat dan akun pelaku, serta catatan lengkap pengiriman notifikasi individual belum tersedia dalam catatan publik. Tidak ada putusan atau sanksi final yang menyatakan Tokopedia melanggar kewajiban tertentu.
>
> **TINDAKAN**
>
> Manajemen direkomendasikan mengambil lima keputusan prioritas: (1) mengamankan dan mengorelasikan bukti forensik secara sah; (2) menerapkan enkripsi menyeluruh pada seluruh kolom PII; (3) meninjau ulang kontrol IAM dan otorisasi API; (4) mengoptimalkan pemantauan SIEM/SOC 24/7; serta (5) membakukan prosedur notifikasi pelanggaran data dan respons insiden yang terdokumentasi.

## 7.6 Komunikasi dan Transparansi

Komunikasi krisis adalah bagian dari tanggung jawab hukum dan strategi pemulihan kepercayaan. Respons awal yang defensif atau penundaan pemberitahuan dapat memperbesar kerugian reputasi dan mempersulit pemenuhan kewajiban notifikasi. Tiga prinsip berikut perlu dipegang:

- Akurat dan tepat waktu. Sampaikan fakta yang sudah terverifikasi, bedakan yang diketahui dari yang masih diinvestigasi, dan hindari istilah teknis yang menyesatkan seperti menyebut hash sebagai “enkripsi” tanpa penjelasan.

- Berpusat pada subjek data. Berikan langkah konkret yang harus dilakukan pengguna, jelaskan risiko, dan sediakan kanal bantuan. Notifikasi harus dapat dipahami, bukan sekadar pemenuhan formal.

- Koordinasi dengan regulator. Libatkan Kominfo/Komdigi, BSSN, dan aparat penegak hukum secara transparan, serta dokumentasikan setiap komunikasi sebagai bukti kepatuhan.

Untuk insiden setelah UU PDP berlaku, pertanyaan auditnya jelas: apakah notifikasi tertulis dikirim kepada subjek data dan lembaga dalam 3×24 jam, apakah isinya mencakup data yang terpapar, dampak, dan langkah mitigasi, serta apakah ada bukti penerimaan? Tanpa dokumentasi ini, klaim kepatuhan tidak dapat dipertahankan.

[← Standar dan Risiko](../06-standar-risiko/README.md) · [Daftar Isi](../README.md) · [Selanjutnya: Kesimpulan →](../08-kesimpulan/README.md)
