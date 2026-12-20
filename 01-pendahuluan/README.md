# Bagian 01 — Pendahuluan dan Lingkup

## 1.1 Latar Belakang

Transformasi digital telah menjadikan data pribadi sebagai aset strategis sekaligus sumber risiko bagi perusahaan teknologi. Platform perdagangan elektronik mengumpulkan dan memproses data identitas, kontak, lokasi, hingga riwayat transaksi dalam skala masif untuk mendukung personalisasi layanan, analisis pasar, dan pencegahan penipuan. Ketika data tersebut dikompromikan, dampaknya tidak berhenti pada kerugian finansial jangka pendek, tetapi mencakup risiko penyalahgunaan identitas, phishing, credential stuffing, serta erosi kepercayaan publik terhadap ekosistem digital [12], [13]. Oleh karena itu, kebocoran data merupakan persoalan tata kelola keamanan informasi dan kepatuhan hukum, bukan semata kegagalan teknis.

Tokopedia merupakan salah satu platform e-commerce terbesar di Indonesia dengan lebih dari 91 juta pengguna terdaftar dan sekitar 7 juta merchant [17]. Pada Mei 2020, publik dikejutkan oleh laporan bahwa sekitar 91 juta akun pengguna dijual di forum peretas dan marketplace dark web. Laporan awal menyebut 15 juta akun, tetapi jumlahnya kemudian direvisi menjadi 91 juta akun setelah aktor ancaman mengklaim telah mencuri data yang jauh lebih besar [16], [17]. Data yang ditawarkan mencakup user ID, nama, alamat email, nomor telepon, tanggal lahir, jenis kelamin, dan hash kata sandi [16], [17]. Insiden ini menjadi salah satu pelanggaran data terbesar dalam sejarah e-commerce Indonesia dan memicu perdebatan publik mengenai tanggung jawab platform digital [12], [14].

Secara hukum, insiden terjadi pada periode ketika Undang-Undang Pelindungan Data Pribadi belum berlaku. Kerangka hukum yang berlaku saat itu terutama Undang-Undang Informasi dan Transaksi Elektronik [2], Peraturan Pemerintah Nomor 71 Tahun 2019 tentang Penyelenggaraan Sistem dan Transaksi Elektronik [3], dan Undang-Undang Perlindungan Konsumen [5]. UU Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi baru disahkan pada Oktober 2022 dan berlaku setelah masa transisi dua tahun [1]. Perbedaan kerangka hukum temporal ini penting: penilaian kepatuhan atas peristiwa 2020 harus menggunakan norma yang berlaku pada saat itu, sedangkan penilaian kepatuhan saat ini harus mengacu pada UU PDP dan standar keamanan yang berlaku.

## 1.2 Tujuan dan Pertanyaan Analisis

Portofolio ini bertujuan menjawab empat pertanyaan yang sekaligus mencerminkan empat dimensi kompetensi mata kuliah INF517: investigasi berbasis bukti, analisis hukum dan yurisdiksi, asesmen standar dan risiko, serta perumusan tindakan korektif dan preventif.



> **EMPAT PERTANYAAN YANG DIJAWAB**
>
> 1. Investigasi dan dampak. Apa yang dapat diketahui secara berbasis bukti tentang insiden, termasuk kronologi, aktor, data yang terungkap, pemangku kepentingan, dan dampaknya? (Bagian 2–4)
>
> 2. Hukum dan yurisdiksi. Bagaimana tanggung jawab hukum para pihak dianalisis berdasarkan regulasi yang berlaku pada 2020 dan regulasi saat ini, termasuk isu yurisdiksi lintas negara? (Bagian 5)
>
> 3. Standar dan kepatuhan. Sejauh mana praktik keamanan informasi Tokopedia memenuhi ISO/IEC 27001:2022, ISO/IEC 27002:2022, dan NIST CSF 2.0, serta risiko apa yang timbul dari kesenjangan tersebut? (Bagian 6)
>
> 4. Tindakan. Tindakan korektif dan preventif apa yang perlu diprioritaskan, oleh siapa, dalam jangka waktu apa, dan dengan bukti verifikasi apa? (Bagian 7–8)

## 1.3 Metode dan Sumber

Penelitian ini menggunakan desain studi kasus deskriptif kualitatif dengan pendekatan analisis dokumen. Kasus dipilih karena signifikansinya: kebocoran 91 juta akun Tokopedia merupakan salah satu insiden data pribadi terbesar di Indonesia dan telah dibahas dalam literatur akademik, laporan intelijen ancaman, dan pemberitaan media massa. Fokus kasus adalah peristiwa tahun 2020, dengan pembaruan hukum hingga 2026 untuk menilai implikasi kepatuhan saat ini.

Sumber data terdiri atas tiga kategori. Pertama, empat artikel jurnal yang membahas insiden Tokopedia dari perspektif keamanan informasi, manajemen, dan hukum [12]–[15]. Kedua, lima sumber berita dan intelijen ancaman, yaitu laporan Hackread [16], CNN Indonesia [17], [18], SOCRadar [19], dan Katadata [20], ditambah dokumen resmi Kominfo [21] dan putusan pengadilan [22] untuk konteks proses hukum. Ketiga, peraturan perundang-undangan Indonesia [1]–[6] serta instrumen internasional dan standar [7]–[11], [23], [24]. Kriteria inklusi sumber adalah relevansi langsung dengan insiden Tokopedia atau kerangka hukum/standar yang digunakan; sumber tanpa tanggal atau tanpa atribusi yang jelas tidak dijadikan dasar utama.

Data dianalisis melalui empat tahap. Pertama, ekstraksi fakta ke dalam register bukti berdasarkan sumber, tanggal, jenis pernyataan, dan tingkat verifikasi. Kedua, triangulasi sumber untuk menguji konsistensi klaim; klaim yang hanya muncul pada satu sumber dan tidak dapat diverifikasi diklasifikasikan sebagai dugaan. Ketiga, pemetaan regulasi dan standar terhadap fakta yang terverifikasi untuk mengidentifikasi kewajiban, potensi pelanggaran, dan kesenjangan kontrol. Keempat, penyusunan register risiko dan rencana tindakan korektif dan preventif berdasarkan prioritas risiko.

1. **Ekstraksi.** Fakta ke register: sumber, tanggal, jenis, status verifikasi, dan kesenjangan dicatat untuk setiap artefak.
2. **Triangulasi.** Uji konsistensi: klaim yang tidak konsisten atau hanya berasal dari satu sumber diturunkan statusnya.
3. **Pemetaan.** Hukum dan kontrol: kewajiban regulasi dan kontrol ISO/NIST dipetakan ke fakta yang terverifikasi.
4. **Prioritisasi.** Risiko dan CAPA: risiko diberi skor, pemilik, jadwal, dan indikator verifikasi yang dapat diaudit.



## 1.4 Batas Analisis

Penelitian ini menetapkan empat batas agar kesimpulan tidak melampaui bukti yang tersedia:

- Tidak menetapkan akar masalah teknis. Ketiadaan akses terhadap log sistem, API gateway, dan rekaman firewall membuat analisis tidak dapat memastikan secara forensik vektor masuk yang dimanfaatkan pelaku.

- Tidak menetapkan atribusi pelaku. Informasi dari tangkapan layar forum dan laporan sekunder hanya mengaitkan insiden dengan alias daring. Tanpa korelasi alamat IP, infrastruktur jaringan, dan penyidikan aparat, identitas fisik pelaku maupun keterlibatan orang dalam tidak dapat disimpulkan.

- Tidak memvalidasi efektivitas kontrol secara langsung. Evaluasi terhadap kelemahan pemantauan dini dan ketiadaan enkripsi at-rest pada kolom identitas non-kata sandi merupakan sintesis dari literatur dan pemberitaan, bukan hasil audit teknis internal.

- Tidak menetapkan kesalahan hukum final. Seluruh temuan bersifat pemetaan potensi isu hukum dan kesenjangan tata kelola, bukan penetapan kesalahan pidana maupun perdata di luar putusan pengadilan yang berkekuatan hukum tetap.

> **ETIKA DAN LEGALITAS**
>
> Kami tidak mengunduh, menyimpan, atau memeriksa langsung dataset bocoran di dark web. Pemeriksaan terhadap data pribadi tanpa dasar hukum berpotensi melanggar UU ITE dan UU PDP serta etika penelitian. Analisis visual dilakukan terhadap tangkapan layar yang telah dipublikasikan oleh media dan peneliti, dengan memperhatikan konteks dan keterbatasannya.

Dengan batas tersebut, portofolio ini tidak dimaksudkan sebagai laporan audit forensik atau pendapat hukum yang mengikat. Nilainya terletak pada transparansi metode, pemisahan tegas antara fakta dan interpretasi, serta keterkaitan antara temuan, risiko, dan tindakan yang dapat diverifikasi.

[← Daftar Isi](../README.md) · [Selanjutnya: Kronologi →](../02-kronologi/README.md)
