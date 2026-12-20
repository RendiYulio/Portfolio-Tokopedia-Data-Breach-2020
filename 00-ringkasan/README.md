# Ringkasan Eksekutif

*Apa yang terjadi, apa yang dapat dibuktikan, dan apa yang harus dilakukan*

Pada Mei 2020, publik di Indonesia dikejutkan oleh laporan bahwa sekitar 91 juta akun pengguna Tokopedia dan sekitar 7 juta akun merchant ditawarkan di forum peretas dan marketplace dark web. Data yang dilaporkan mencakup user ID, nama, alamat email, nomor telepon, tanggal lahir, jenis kelamin, dan hash kata sandi. Perusahaan menyatakan bahwa kata sandi terlindungi dan data pembayaran tidak terdampak. Insiden ini menjadi salah satu kebocoran data terbesar dalam sejarah e-commerce Indonesia dan memicu perdebatan tentang tanggung jawab platform digital, kewajiban notifikasi, serta kesiapan tata kelola keamanan informasi.

| 91 juta | 71 juta | 14,9 juta | USD 5.000 |
|---|---|---|---|
| akun pengguna yang dilaporkan terdampak | alamat email unik menurut laporan intelijen | akun yang dapat diunduh menurut klaim pelaku | harga penawaran dataset di pasar gelap |

## Empat temuan kunci

- **Bukti terkonfirmasi, tetapi tidak lengkap.** Keberadaan dataset, jumlah akun, jenis data, dan penawaran komersial dapat ditriangulasi dari pernyataan resmi, pemberitaan, dan laporan intelijen. Namun, vektor serangan yang pasti, identitas fisik pelaku, dan hasil forensik internal tidak tersedia secara publik.
- **Tanggung jawab hukum bersifat potensial, belum final.** Untuk peristiwa 2020, kerangka yang berlaku adalah UU ITE, PP 71/2019, UU Perlindungan Konsumen, dan PP 80/2019. UU PDP 27/2022 berlaku untuk kepatuhan saat ini dan tidak dapat diterapkan secara retroaktif. Tidak ada putusan pengadilan atau sanksi administratif final yang menyatakan Tokopedia melanggar kewajiban tertentu.
- **Kesenjangan kontrol berada pada akses, API, kriptografi, deteksi, dan tata kelola privasi.** Indikasi kerentanan endpoint API, lemahnya kontrol akses, keterlambatan deteksi sekitar enam minggu, serta tidak tersedianya bukti publik mengenai DPO, DPIA, dan notifikasi individual menunjukkan gap yang saling terkait, bukan kegagalan tunggal.
- **Prioritas tindakan sudah jelas.** Reset kata sandi dan MFA, hardening API, enkripsi at-rest dan field-level, rotasi hashing, SIEM/SOC dan DLP, pembentukan CSIRT, penunjukan DPO, DPIA, audit independen, serta pelatihan anti-phishing merupakan sepuluh tindakan yang paling mendesak.

> **PESAN UNTUK PENGAMBIL KEPUTUSAN**
>
> Insiden Tokopedia 2020 bukan sekadar kegagalan teknis. Ia adalah kegagalan tata kelola yang mencakup pencegahan, deteksi, respons, transparansi, dan kepatuhan. Investasi keamanan informasi harus dipandang sebagai kewajiban hukum dan kebutuhan bisnis, bukan biaya opsional. Transparansi yang terukur dan komunikasi krisis yang proaktif adalah bagian dari strategi pemulihan kepercayaan publik.

> **BATAS PENTING**
>
> Analisis ini berbasis sumber terbuka. Kami tidak mengakses log internal, tidak mengunduh atau memeriksa dataset bocoran, dan tidak melakukan atribusi forensik. Seluruh temuan hukum bersifat pemetaan potensi isu dan kesenjangan tata kelola, bukan penetapan kesalahan pidana atau perdata.

[← Daftar Isi](../README.md) · [Selanjutnya: Pendahuluan →](../01-pendahuluan/README.md)
