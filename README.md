# Portofolio Analisis Insiden Kebocoran Data 91 Juta Akun Tokopedia (2020)

**Investigasi Berbasis Bukti, Tanggung Jawab Hukum, dan Kepatuhan Keamanan Informasi**

![Mata Kuliah](https://img.shields.io/badge/Mata%20Kuliah-INF517%20Cybersecurity%20Law%20and%20Policy-0f766e)
![Status](https://img.shields.io/badge/Status-Final%20%C2%B7%20Publik-1d4ed8)
![Lisensi Teks](https://img.shields.io/badge/Lisensi%20Teks-CC%20BY--NC%204.0-64748b)

**Rendi Yulio Pramudita** · NIM 2023071047  
**Fadil Muhamad Prasetya** · NIM 2023071068

Program Studi Informatika · Fakultas Teknologi dan Desain · Universitas Pembangunan Jaya  
INF517 Cybersecurity Law and Policy · Tahun Akademik 2025/2026 · Versi 1.0 (2026)

---

![Pratinjau sampul portofolio](assets/images/cover-preview.png)

## Ringkasan

Pada Mei 2020, sekitar **91 juta akun pengguna** Tokopedia dan **7 juta akun merchant** dilaporkan ditawarkan di forum peretas dan marketplace dark web. Data yang dilaporkan mencakup identitas dasar, alamat email, nomor telepon, tanggal lahir, dan hash kata sandi. Portofolio ini memisahkan fakta terkonfirmasi dari klaim, interpretasi, dan kesenjangan bukti; menganalisis hukum secara temporal; menilai kontrol dengan ISO/IEC 27001:2022, ISO/IEC 27002:2022, dan NIST CSF 2.0; serta menyusun register risiko dan rencana tindakan korektif–preventif.

| Metrik | Nilai |
|---|---|
| Akun pengguna terdampak | 91 juta (klaim lintas sumber) |
| Akun merchant terdampak | 7 juta (klaim lintas sumber) |
| Email unik menurut laporan intelijen | 71 juta |
| Akun dapat diunduh menurut klaim pelaku | 14,9 juta |
| Harga penawaran dataset | USD 5.000 |
| Jumlah bukti yang diregistrasi | 14 artefak (E1–E14) |
| Tabel analisis | 13 tabel |
| Gambar | 8 gambar |
| Referensi | 24 rujukan |

> **Batas analisis.** Portofolio ini berbasis sumber terbuka. Kami tidak mengakses log internal, tidak mengunduh atau memeriksa dataset bocoran, dan tidak melakukan atribusi forensik. Seluruh temuan hukum bersifat pemetaan potensi isu dan kesenjangan tata kelola, bukan penetapan kesalahan pidana atau perdata.

## PDF Lengkap

📄 **[Unduh portofolio lengkap (PDF, 37 halaman)](pdf/portofolio-tokopedia-2020-redacted.pdf)**

Versi PDF di repositori ini adalah **versi publik yang telah diredaksi**. Gambar 4 dan PDF terkait tidak memuat nilai data pribadi dari dataset bocoran.

## Struktur Repositori

```text
tokopedia-2020-portfolio/
├── README.md
├── CITATION.cff
├── LICENSE
├── NOTICE.md
├── pdf/
│   └── portofolio-tokopedia-2020-redacted.pdf
├── assets/
│   └── images/
│       ├── fig01-whysodank-profile.jpg
│       ├── fig02-whysodank-post.jpg
│       ├── fig03-shinyhunters-profile.png
│       ├── fig04-sample-data-redacted.png
│       ├── fig05-darkweb-listing.jpg
│       ├── fig06-rdpu-ceo.jpg
│       ├── fig07-risk-heatmap.png
│       ├── fig08-capa-roadmap.png
│       ├── cover-preview.png
│       └── SOURCES.md
├── 00-ringkasan/README.md
├── 01-pendahuluan/README.md
├── 02-kronologi/README.md
├── 03-register-bukti/README.md
├── 04-pemangku-kepentingan/README.md
├── 05-hukum-regulasi/README.md
├── 06-standar-risiko/README.md
├── 07-capa/README.md
├── 08-kesimpulan/README.md
└── 09-referensi-glosarium/README.md
```

## Daftar Isi

| Bagian | Isi |
|---|---|
| [00 · Ringkasan Eksekutif](00-ringkasan/README.md) | Temuan kunci, metrik, pesan untuk pengambil keputusan, batas penting |
| [01 · Pendahuluan dan Lingkup](01-pendahuluan/README.md) | Latar belakang, empat pertanyaan, metode, batas analisis |
| [02 · Kronologi, Aktor, dan Data](02-kronologi/README.md) | Timeline, profil aktor, data terdampak, respons Tokopedia dan publik |
| [03 · Register dan Peta Bukti](03-register-bukti/README.md) | Tingkat keyakinan bukti, register E1–E14, triangulasi, batas kesimpulan |
| [04 · Pemangku Kepentingan](04-pemangku-kepentingan/README.md) | Peta pemangku kepentingan, dampak berlapis, matriks tanggung jawab |
| [05 · Hukum, Regulasi, dan Yurisdiksi](05-hukum-regulasi/README.md) | Prinsip temporal, rezim 2020 vs UU PDP, matriks regulasi, GDPR, proses hukum |
| [06 · Standar, Kontrol, dan Risiko](06-standar-risiko/README.md) | ISO/IEC 27001:2022, NIST CSF 2.0, kesenjangan, register risiko, peta panas |
| [07 · Rencana CAPA](07-capa/README.md) | Prinsip CAPA, rencana A1–A10, roadmap, KPI, executive legal brief |
| [08 · Kesimpulan dan Rekomendasi](08-kesimpulan/README.md) | Empat kesimpulan, rekomendasi per aktor, agenda lanjutan |
| [09 · Referensi, Glosarium, dan Pernyataan](09-referensi-glosarium/README.md) | Daftar referensi IEEE [1]–[24], glosarium, pernyataan orisinalitas |

## Cara Membaca Portofolio

1. **Bukti** — kumpulkan dan klasifikasikan setiap artefak berdasarkan sumber, tanggal, jenis, dan status verifikasi.
2. **Hukum** — petakan kewajiban dengan memisahkan rezim 2020 dan rezim saat ini agar tidak terjadi anakronisme hukum.
3. **Kontrol** — uji kesenjangan dengan ISO/IEC 27001:2022, ISO/IEC 27002:2022, dan NIST CSF 2.0.
4. **Tindakan** — prioritaskan remediasi melalui risiko, CAPA, pemilik, jadwal, dan indikator verifikasi.

## Redaksi PII dan Etika Publikasi

Repositori ini dipublikasikan untuk kepentingan akademik. Karena Gambar 4 asli memuat email, nomor telepon, nama, tanggal lahir, dan ID toko yang masih terbaca:

- seluruh baris data pada Gambar 4 ditutup dengan blok solid, bukan blur;
- gambar asli dihapus dari PDF redacted dan tidak disertakan dalam repositori;
- gambar pihak ketiga tetap milik pemiliknya masing-masing dan hanya digunakan untuk kritik, kajian, dan pendidikan;
- lihat [NOTICE.md](NOTICE.md) untuk kredit sumber, pengecualian lisensi, dan ketentuan penggunaan.

## Sitasi

Jika menggunakan repositori ini, gunakan format berikut:

> R. Y. Pramudita and F. M. Prasetya, *Portofolio Analisis Insiden Kebocoran Data 91 Juta Akun Tokopedia (2020): Investigasi Berbasis Bukti, Tanggung Jawab Hukum, dan Kepatuhan Keamanan Informasi*, versi 1.0, Program Studi Informatika, Universitas Pembangunan Jaya, 2026. [Online]. Tersedia: [URL repositori].

Metadata sitasi tersedia dalam [CITATION.cff](CITATION.cff).

## Lisensi

- **Teks, tabel, dan analisis:** [CC BY-NC 4.0](LICENSE) — boleh digunakan untuk kepentingan nonkomersial dengan atribusi.
- **Gambar pihak ketiga:** tidak dilisensikan ulang di bawah CC BY-NC 4.0; seluruh hak tetap milik sumber asli. Lihat [NOTICE.md](NOTICE.md).
- **Kode dan konfigurasi repositori:** bebas digunakan untuk keperluan akademik dengan atribusi.

---

*Dipersiapkan untuk INF517 Cybersecurity Law and Policy · Universitas Pembangunan Jaya · 2026.*
