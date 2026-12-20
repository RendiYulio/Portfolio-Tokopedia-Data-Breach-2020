# Bagian 08 — Kesimpulan dan Rekomendasi

## 8.1 Kesimpulan

Berdasarkan register bukti, analisis hukum, asesmen standar, dan register risiko, empat kesimpulan utama dapat ditarik.

Pertama, insiden terkonfirmasi secara memadai, tetapi tidak lengkap. Sekitar 91 juta akun pengguna dan 7 juta akun merchant dilaporkan terekspos; data mencakup identitas dasar dan hash kata sandi; dataset ditawarkan seharga USD 5.000; dan publikasi terjadi pada awal Mei 2020. Namun, vektor serangan yang pasti, identitas fisik pelaku, dan hasil forensik internal tidak tersedia secara publik. Kesimpulan yang dapat dipertahankan adalah kesimpulan tentang apa yang dilaporkan dan diklaim, bukan tentang bagaimana secara teknis insiden terjadi.

Kedua, tanggung jawab hukum bersifat potensial dan belum final. Untuk peristiwa 2020, kerangka yang berlaku adalah UU ITE, PP 71/2019, UU Perlindungan Konsumen, dan PP 80/2019. UU PDP 27/2022 berlaku untuk kepatuhan saat ini dan tidak dapat diterapkan secara retroaktif. Tidak ada putusan pengadilan atau sanksi administratif final yang menyatakan Tokopedia melanggar kewajiban tertentu. Kewajiban notifikasi tertulis sudah ada dalam PP 71/2019, tetapi bukti pelaksanaannya tidak tersedia publik.

Ketiga, kesenjangan kontrol bersifat sistemik. Indikasi kerentanan endpoint API, lemahnya kontrol akses, enkripsi yang parsial, keterlambatan deteksi sekitar enam minggu, serta tidak tersedianya bukti publik mengenai DPO, DPIA, dan notifikasi individual menunjukkan gap yang saling terkait. Dari lensa NIST CSF 2.0, fungsi Govern dan Identify paling lemah, diikuti Detect; Protect, Respond, dan Recover menunjukkan upaya parsial tetapi belum memadai. Temuan ini sejalan dengan literatur [12], [13], tetapi diperkuat dengan pemisahan bukti dan pemetaan standar yang lebih rinci.

Keempat, prioritas tindakan sudah jelas dan dapat diurutkan. Sepuluh tindakan CAPA memberikan peta jalan 0–120 hari: reset kata sandi dan MFA, hardening API, enkripsi at-rest dan field-level, rotasi hashing, SIEM/SOC dan DLP, CSIRT, inventaris pihak ketiga, pentest independen, DPO/DPIA/SOP notifikasi, serta pelatihan anti-phishing. Keberhasilan harus diukur dengan KPI yang dapat diaudit, bukan dengan pernyataan kepatuhan.

> **KONTRIBUSI UTAMA**
>
> Portofolio ini menawarkan model investigasi yang memisahkan fakta terkonfirmasi, klaim, interpretasi, dan kesenjangan bukti; memetakan hukum secara temporal; menilai kontrol dengan standar yang berlaku; serta menghubungkan temuan dengan risiko dan tindakan. Model ini dapat digunakan untuk kasus kebocoran data lain di sektor e-commerce, keuangan, dan layanan publik.

## 8.2 Rekomendasi per Aktor

Rekomendasi disusun menurut aktor yang memiliki kewenangan dan sumber daya untuk bertindak. Tabel 13 merangkum rekomendasi utama dan ukuran keberhasilan.



**Tabel 13. Rekomendasi per aktor dan ukuran keberhasilan**

| Aktor | Rekomendasi utama | Ukuran keberhasilan |
|---|---|---|
| Tokopedia | Jalankan CAPA A1–A10; bentuk CSIRT; tunjuk DPO; lakukan DPIA; terapkan enkripsi menyeluruh; audit independen; publikasikan ringkasan pembelajaran pasca-insiden yang tidak membahayakan keamanan. | Cakupan MFA ≥95%; MTTD <24 jam; notifikasi 100% dalam 3×24 jam; temuan audit ditutup ≥90% per tahun. |
| Regulator (Kominfo/Komdigi, BSSN) | Perkuat pengawasan proaktif dan panduan teknis notifikasi; lakukan uji kepatuhan berkala; bangun mekanisme pelaporan insiden yang aman; dorong harmonisasi dengan Konvensi Budapest dan kerja sama MLA. | Panduan teknis terbit; audit kepatuhan tahunan; waktu respons regulator terukur; kasus lintas negara tertangani. |
| Pengguna dan merchant | Ganti kata sandi yang sama di layanan lain; aktifkan MFA; waspadai phishing dan smishing; laporkan dugaan penyalahgunaan; gunakan kata sandi unik dan pengelola kata sandi. | Adopsi MFA meningkat; laporan penipuan menurun; insiden pengambilalihan akun berkurang. |
| Akademisi dan peneliti | Lakukan penelitian dengan data primer; kembangkan model atribusi dan forensik; evaluasi efektivitas UU PDP; bandingkan kasus lintas sektor; ukur dampak ekonomi dan sosial kebocoran data. | Publikasi peer-reviewed; dataset dan metodologi terbuka; rekomendasi kebijakan berbasis bukti. |

*Sumber: Analisis penulis (2026) berdasarkan [1]–[3], [8]–[13], [21]–[24].*

## 8.3 Agenda Lanjutan dan Penutup

Penelitian ini memiliki tiga keterbatasan utama: ketergantungan pada data sekunder, tidak adanya akses ke informasi forensik internal, dan perubahan rezim hukum setelah 2022. Perbedaan angka korban dan ketidakjelasan vektor serangan menunjukkan perlunya investigasi independen yang melibatkan otoritas, ahli forensik digital, dan pihak ketiga. Penelitian selanjutnya dapat menggunakan data primer, seperti wawancara dengan praktisi keamanan dan pejabat regulator, atau menganalisis kasus serupa di sektor lain untuk menguji generalisasi temuan.

Bagi praktisi, temuan ini menegaskan bahwa keamanan informasi bukan proyek sekali selesai. Kontrol harus diuji, dipantau, dan diperbaiki secara berkelanjutan. Bagi regulator, temuan ini mendukung pengawasan yang lebih proaktif dan panduan teknis yang lebih spesifik. Bagi publik, insiden ini mengingatkan bahwa perlindungan data pribadi adalah tanggung jawab bersama: platform wajib menjaga data, regulator wajib mengawasi, dan pengguna wajib menjaga kredensial.

> **PESAN PENUTUP**
>
> Kebocoran 91 juta akun Tokopedia adalah cermin tata kelola keamanan informasi Indonesia pada awal dekade digital. Ia menunjukkan bahwa data pribadi memiliki nilai ekonomi yang tinggi, bahwa aktor ancaman bergerak lintas yurisdiksi, dan bahwa kepercayaan publik dibangun melalui transparansi serta akuntabilitas. Pelajaran terpentingnya bukan sekadar “perkuat sistem”, tetapi “bangun tata kelola yang mampu membuktikan bahwa sistem benar-benar terlindungi”.

[← CAPA](../07-capa/README.md) · [Daftar Isi](../README.md) · [Selanjutnya: Referensi dan Glosarium →](../09-referensi-glosarium/README.md)
