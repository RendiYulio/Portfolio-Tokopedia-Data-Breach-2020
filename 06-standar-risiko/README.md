# Bagian 06 — Standar, Kontrol, Kepatuhan, dan Risiko

Bagian ini menilai kesenjangan keamanan informasi Tokopedia menggunakan tiga lensa yang saling melengkapi: ISO/IEC 27001:2022 sebagai kerangka sistem manajemen, ISO/IEC 27002:2022 sebagai panduan kontrol, dan NIST Cybersecurity Framework 2.0 sebagai kerangka operasional. Penilaian bersifat indikatif karena tidak tersedia akses ke dokumentasi internal, log, atau laporan audit perusahaan.

## 6.1 Kerangka dan Metode

ISO/IEC 27001:2022 menetapkan persyaratan untuk membangun, mengimplementasikan, memelihara, dan terus meningkatkan sistem manajemen keamanan informasi (SMKI). Standar ini menggunakan pendekatan berbasis risiko dan memuat 93 kontrol dalam empat tema: organisasi, manusia, fisik, dan teknologi [9]. ISO/IEC 27002:2022 menyediakan panduan implementasi untuk kontrol tersebut, termasuk kontrol akses (A.5.15, A.8.3), manajemen kerentanan teknis (A.8.8), pencegahan kebocoran data (A.8.12), pencatatan dan pemantauan (A.8.15, A.8.16), kriptografi (A.8.24), manajemen insiden (A.5.24–A.5.28), dan perlindungan data pribadi (A.5.34) [10].

NIST CSF 2.0 menawarkan kerangka hasil (outcome-based) melalui enam fungsi: Govern (GV), Identify (ID), Protect (PR), Detect (DE), Respond (RS), dan Recover (RC) [11]. Jika ISO/IEC 27001 lebih menekankan persyaratan sistem manajemen dan sertifikasi, NIST CSF 2.0 menekankan prioritas fungsi dan komunikasi risiko kepada manajemen. Keduanya saling melengkapi: ISO/IEC 27001 menjadi kerangka tata kelola dan audit, sedangkan NIST CSF 2.0 menjadi kerangka pemetaan kemampuan operasional.

> **SKALA KEMATANGAN INDIKATIF (0–4)**
>
> 0 — Tidak ada: tidak ada bukti kontrol atau kebijakan. 1 — Ad hoc: upaya sporadis, tidak terdokumentasi. 2 — Berkembang: kontrol ada sebagian, belum konsisten. 3 — Terdefinisi: kebijakan dan proses terdokumentasi serta diterapkan. 4 — Terkelola: kontrol diukur, diuji, dan diperbaiki secara berkelanjutan. Penilaian hanya berdasarkan bukti publik; angka yang lebih tinggi tidak dapat diberikan tanpa dokumentasi internal.

## 6.2 Asesmen Kesenjangan

Tabel 9 merangkum kriteria, kondisi yang terungkap, bukti, temuan, dan tingkat kesenjangan. Setiap temuan dikaitkan dengan kontrol ISO/IEC atau fungsi NIST yang relevan.

**Tabel 9. Asesmen kesenjangan terhadap ISO/IEC 27001:2022, ISO/IEC 27002:2022, dan NIST CSF 2.0**

| Kriteria / kontrol | Kondisi | Bukti | Temuan dan kesenjangan | Tingkat |
|---|---|---|---|---|
| ISO A.5.15 / A.8.3 — Access control, least privilege | Data pribadi banyak pengguna dapat diakses. | 91 juta akun dieksfiltrasi; kontrol akses lemah [13]. | Pembatasan akses belum efektif; hak istimewa dan segmentasi data perlu ditinjau. | Tinggi |
| ISO A.8.8 — Technical vulnerability management | Endpoint API rentan. | Kerentanan API dilaporkan [12]. | Pemindaian dan uji penetrasi berkala tidak terbukti; prioritas patch tidak jelas. | Tinggi |
| ISO A.8.12 — Data leakage prevention | Eksfiltrasi data massal. | Dataset dijual di dark web [16], [17]. | DLP tidak mencegah eksfiltrasi; tidak ada bukti pembatasan volume unduhan. | Tinggi |
| ISO A.8.15 / A.8.16 — Logging, monitoring | Deteksi dini intrusi. | Insiden baru terungkap sekitar enam minggu setelah peretasan [17]. | Pemantauan dan deteksi tidak memadai; log audit dan alert anomali tidak terbukti. | Tinggi |
| ISO A.8.24 — Use of cryptography | Hash kata sandi dan data pribadi lain. | Hash SHA2-384; data lain diduga terbuka [17], [19]. | Enkripsi parsial; hashing cepat tanpa salt/adaptif kurang kuat. | Sedang |
| ISO A.5.24–A.5.28 — Incident management | Respons insiden formal. | Pernyataan resmi, investigasi, laporan polisi [17], [20]. | Respons ada; laporan akar masalah, pembelajaran, dan notifikasi individual tidak publik. | Sedang |
| ISO A.5.19–A.5.22 — Supplier and API security | Keamanan pihak ketiga dan API. | Endpoint API terekspos [12]. | Inventaris dan asesmen risiko pemasok tidak terbukti; kontrak keamanan perlu diuji. | Sedang–tinggi |
| ISO A.5.34 — Privacy and PII protection | Program perlindungan data pribadi. | Kewajiban UU PDP [1]; DPO dan DPIA tidak terbukti. | Program privasi belum terdokumentasi publik; peran DPO dan DPIA belum jelas. | Sedang |
| NIST CSF DE — Detect | Deteksi berkelanjutan. | Keterlambatan deteksi sekitar enam minggu [17]. | Kapabilitas deteksi belum memadai; tidak ada bukti SIEM/SOC 24/7. | Tinggi |
| NIST CSF RS/RC — Respond / Recover | Rencana respons dan pemulihan. | Perbaikan sistem dan koordinasi [20]. | Rencana formal, tabletop, dan pengujian pemulihan tidak terbukti. | Sedang |

*Sumber: Analisis penulis (2026) berdasarkan [1], [9]–[13], [16], [17], [19], [20].*

## 6.3 Temuan per Fungsi NIST CSF 2.0

Dari perspektif NIST CSF 2.0, fungsi Govern dan Identify tampak paling lemah karena tidak adanya bukti publik mengenai kebijakan keamanan informasi, penilaian risiko, inventarisasi aset data, dan program privasi yang terdokumentasi. Fungsi Protect menunjukkan upaya parsial melalui hashing kata sandi dan OTP, tetapi belum memadai pada kontrol akses dan keamanan API. Fungsi Detect, Respond, dan Recover menunjukkan kesenjangan pada pemantauan berkelanjutan, kapabilitas CSIRT, dan pengujian rencana pemulihan [11].

| Fungsi NIST CSF 2.0 | Penilaian indikatif | Temuan utama |
|---|---|---|
| Govern (GV) | 1/4 | Kebijakan, peran, dan akuntabilitas keamanan informasi tidak terbukti publik. DPO dan program privasi belum terdokumentasi. |
| Identify (ID) | 1/4 | Inventaris aset data, penilaian risiko, dan pemetaan aliran data tidak tersedia. Ketergantungan API dan pihak ketiga belum dipetakan. |
| Protect (PR) | 2/4 | Hash kata sandi dan OTP ada, tetapi kontrol akses, keamanan API, dan enkripsi data non-sandi belum memadai. |
| Detect (DE) | 1/4 | Jeda sekitar enam minggu menunjukkan deteksi lambat. Tidak ada bukti SIEM/SOC, DLP, atau alert eksfiltrasi yang tervalidasi. |
| Respond (RS) | 2/4 | Pernyataan resmi, investigasi, dan laporan polisi ada, tetapi rencana respons formal, CSIRT, dan notifikasi individual tidak terbukti. |
| Recover (RC) | 2/4 | Perbaikan sistem dan koordinasi dengan pemerintah dilaporkan, tetapi pengujian pemulihan dan pembelajaran pasca-insiden tidak publik. |

*Penilaian 0–4 bersifat indikatif berdasarkan bukti publik; lihat skala kematangan pada Bagian 6.1.*

Temuan ini sejalan dengan studi Sari et al. [12] dan Afip et al. [13] yang menyimpulkan bahwa respons Tokopedia lemah pada aspek pencegahan, deteksi, transparansi, dan kepatuhan. Namun, penilaian ini tidak boleh dibaca sebagai audit formal. Ketidaktersediaan bukti publik dapat berarti kontrol tidak ada, kontrol ada tetapi tidak diungkapkan, atau kontrol ada tetapi gagal pada saat insiden. Ketiga kemungkinan tersebut memiliki implikasi hukum dan manajerial yang berbeda.

## 6.4 Register Risiko

Berdasarkan bukti dan kesenjangan kontrol, disusun register risiko dengan skala dampak dan kemungkinan 1–5. Skor risiko merupakan hasil kali dampak dan kemungkinan, dengan kategori: 20–25 sangat tinggi (P1), 12–16 tinggi (P2), 6–10 sedang (P3), dan 1–5 rendah (P4). Tabel 10 menyajikan sepuluh risiko utama beserta prioritas dan pemilik risiko.

**Tabel 10. Register risiko (dampak × kemungkinan, skala 1–5)**

| Kode | Risiko | Dampak | Kemungkinan | Skor | Prioritas | Pemilik risiko |
|---|---|---|---|---|---|---|
| R1 | Credential stuffing dan pengambilalihan akun. | 5 | 5 | 25 | P1 – sangat tinggi | CISO/CTO |
| R2 | Phishing dan rekayasa sosial. | 4 | 5 | 20 | P1 – sangat tinggi | CISO dan SDM |
| R3 | Penipuan identitas dan kerugian finansial pengguna. | 5 | 4 | 20 | P1 – sangat tinggi | Risiko dan kepatuhan |
| R4 | Penurunan kepercayaan publik dan reputasi. | 4 | 5 | 20 | P1 – sangat tinggi | CEO dan komunikasi |
| R5 | Sanksi administratif dan gugatan perdata. | 5 | 3 | 15 | P2 – tinggi | Legal dan kepatuhan |
| R6 | Eksfiltrasi lanjutan dan infeksi ulang. | 4 | 3 | 12 | P2 – tinggi | CISO dan SOC |
| R7 | Kompromi rantai pasok dan pihak ketiga. | 4 | 3 | 12 | P2 – tinggi | Vendor risk owner |
| R8 | Kerugian bisnis dan biaya remediasi. | 4 | 3 | 12 | P2 – tinggi | CFO dan COO |
| R9 | Penurunan kualitas layanan dan gangguan operasional. | 4 | 3 | 12 | P2 – tinggi | COO dan engineering |
| R10 | Ketidakpatuhan notifikasi 3×24 jam. | 4 | 4 | 16 | P2 – tinggi | DPO dan legal |

*Sumber: Analisis penulis (2026) berdasarkan [1], [11]–[13], [19].*

Risiko tertinggi adalah credential stuffing dan pengambilalihan akun (skor 25) karena kombinasi email, hash kata sandi, dan data identitas memungkinkan penyerang melakukan serangan terhadap akun Tokopedia maupun layanan lain yang menggunakan kredensial serupa. Risiko phishing dan rekayasa sosial juga tinggi (skor 20) karena data seperti nama, tanggal lahir, dan nomor telepon dapat digunakan untuk meningkatkan kredibilitas pesan penipuan. Risiko reputasi dan penurunan kepercayaan publik memiliki dampak tinggi dengan kemungkinan tinggi, terutama karena insiden ini telah menjadi perhatian media dan DPR [12], [20].

Risiko hukum dan kepatuhan memiliki skor 15 (kategori tinggi) karena potensi sanksi administratif dan gugatan perdata belum terjadi, tetapi dapat meningkat apabila ada temuan baru atau perubahan regulasi. Risiko eksfiltrasi lanjutan dan kompromi rantai pasok juga perlu diperhitungkan karena Tokopedia bergantung pada mitra pembayaran, logistik, dan penyedia layanan pihak ketiga. Penilaian risiko ini bersifat indikatif dan perlu divalidasi dengan data internal, termasuk hasil audit, log insiden, dan penilaian kerentanan.

## 6.5 Peta Panas Risiko

Gambar 7 memvisualisasikan sebaran risiko pada matriks 5×5. Peta panas ini membantu manajemen melihat konsentrasi risiko pada area dampak dan kemungkinan tinggi, serta memprioritaskan sumber daya remediasi.



![Gambar 7. Peta panas risiko 5×5](../assets/images/fig07-risk-heatmap.png)

*Gambar 7. Peta panas risiko berdasarkan skor dampak × kemungkinan. Warna menunjukkan kategori rendah (hijau), sedang (kuning), tinggi (oranye), dan sangat tinggi (merah). Sumber: Analisis penulis (2026) berdasarkan Tabel 10.*

> **CATATAN VALIDASI**
>
> Register risiko dan peta panas ini disusun dari bukti publik dan bersifat indikatif. Validasi memerlukan data internal: hasil audit keamanan, log insiden, penilaian kerentanan, inventaris aset, serta wawancara dengan pemilik risiko. Tanpa validasi tersebut, skor risiko tidak boleh digunakan sebagai dasar tunggal untuk keputusan investasi atau hukum.

[← Hukum dan Regulasi](../05-hukum-regulasi/README.md) · [Daftar Isi](../README.md) · [Selanjutnya: CAPA →](../07-capa/README.md)
