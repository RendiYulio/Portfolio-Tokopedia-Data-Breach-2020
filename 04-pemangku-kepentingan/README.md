# Bagian 04 — Pemangku Kepentingan, Dampak, dan Akuntabilitas

Insiden kebocoran data berskala masif melibatkan interaksi aktor internal dan eksternal dengan kepentingan, dampak, dan dasar tanggung jawab yang berbeda. Bagian ini memetakan pemangku kepentingan, mengelompokkan dampak dalam empat lapis, dan memisahkan tanggung jawab operasional dari tanggung jawab hukum.

## 4.1 Peta Pemangku Kepentingan

Tabel 4 memetakan sepuluh kelompok pemangku kepentingan berdasarkan peran, kepentingan, dampak aktual atau potensial, tanggung jawab operasional, dan potensi tanggung jawab hukum. Pemetaan ini menunjukkan bahwa tanggung jawab operasional tidak selalu berimplikasi pada tanggung jawab hukum.

**Tabel 4. Pemetaan pemangku kepentingan: kepentingan, dampak, dan tanggung jawab**

| Pemangku kepentingan | Peran dan kepentingan | Dampak aktual / potensial | Tanggung jawab operasional | Potensi tanggung jawab hukum |
|---|---|---|---|---|
| Tokopedia | Pengendali data pribadi dan penyelenggara sistem elektronik; menjaga layanan dan kepercayaan pengguna. | Kerugian reputasi, biaya remediasi, potensi gugatan dan sanksi. | Melindungi data, mencegah akses tidak sah, memberitahukan kegagalan, memulihkan layanan. | PP 71/2019 [3]; UU ITE [2]; UU 8/1999 [5]; UU PDP [1] untuk peristiwa setelah berlaku. |
| Pengguna | Pemilik data pribadi; memperoleh layanan yang aman. | Phishing, pengambilalihan akun, penyalahgunaan identitas. | Menjaga kerahasiaan kredensial, mengganti kata sandi, melapor. | Hak atas perlindungan dan ganti rugi [1], [2], [5]. |
| Merchant | Mitra usaha; data usaha dan kontak. | Penipuan, gangguan operasional, kerugian bisnis. | Menjaga keamanan akun dan kredensial. | Subjek data [1]; hubungan kontraktual dengan platform. |
| Mitra pembayaran dan OVO | Pemroses data pembayaran. | Risiko reputasi dan kepatuhan bila data pembayaran terdampak. | Menjaga keamanan data pembayaran. | Kontrak dan regulasi sektoral; klaim Tokopedia: tidak terdampak [17]. |
| Kominfo/Komdigi | Regulator dan pengawas sistem elektronik. | Kepercayaan publik dan penegakan aturan. | Pengawasan, koordinasi, penyusunan regulasi. | Mandat pengawasan PP 71/2019 [3]; UU PDP [1]. |
| Kepolisian dan BSSN | Penegakan hukum dan keamanan siber. | Kebutuhan investigasi dan koordinasi lintas lembaga. | Penyidikan dan mitigasi ancaman. | UU ITE [2]; KUHP [6]. |
| DPR RI | Pembentuk undang-undang dan pengawas. | Dorongan percepatan regulasi perlindungan data pribadi. | Pengawasan melalui RDPU. | Fungsi konstitusional; konteks RDPU [20]. |
| Pelaku (Whysodank/ShinyHunters) | Aktor ancaman yang memperoleh dan menjual data. | Keuntungan ilegal dan risiko pidana. | Tidak ada. | UU ITE [2]; UU PDP [1]; KUHP [6]. |
| Pembeli data di dark web | Pihak ketiga yang memperoleh data. | Potensi penyalahgunaan data. | Tidak ada. | Potensi pidana [1], [2]. |
| Peneliti dan media | Pemantau dan penyebar informasi (Under the Breach, Hackread, SOCRadar, CNN, Katadata). | Kredibilitas dan peran pengawasan publik. | Verifikasi dan diseminasi informasi. | Tidak ada kewajiban hukum utama. |

*Sumber: Analisis penulis (2026) berdasarkan [1]–[6], [12]–[15], [17], [19], [20].*



## 4.2 Dampak Berlapis

Dampak insiden dapat dikelompokkan menjadi empat lapis yang saling terkait. Lapis pertama bersifat langsung terhadap subjek data; lapis kedua berdampak pada perusahaan; lapis ketiga menjalar ke ekosistem mitra; dan lapis keempat memengaruhi tata kelola publik.

### Lapis 1 — Subjek data (pengguna dan merchant)

Data seperti nama, email, nomor telepon, tanggal lahir, jenis kelamin, dan hash kata sandi dapat digunakan untuk phishing, smishing, credential stuffing, pengambilalihan akun, dan penipuan identitas [17], [19]. Risiko meningkat karena kombinasi beberapa elemen data membuat pesan penipuan lebih meyakinkan. Pengguna juga menanggung beban tindakan korektif, seperti mengganti kata sandi dan mengaktifkan autentikasi multifaktor.

### Lapis 2 — Tokopedia

Perusahaan menghadapi biaya investigasi internal, perbaikan sistem, komunikasi krisis, pelaporan, dan potensi litigasi. Terdapat pula kerusakan reputasi dan penurunan kepercayaan publik yang dapat memengaruhi retensi pengguna dan merchant [12], [14]. Dampak finansial langsung tidak dapat dihitung tanpa data internal, tetapi jelas mencakup biaya remediasi dan opportunity cost manajemen.

### Lapis 3 — Ekosistem mitra

Mitra pembayaran, logistik, dan penyedia layanan pihak ketiga dapat terkena risiko reputasi atau penyalahgunaan data kontak konsumen. Tokopedia mengklaim data pembayaran aman [17], tetapi klaim tersebut belum diaudit secara independen. Ketergantungan pada API dan mitra eksternal juga memperluas permukaan serangan dan menuntut tata kelola risiko pihak ketiga [12].

### Lapis 4 — Tata kelola publik

Insiden mendorong percepatan pembahasan Rancangan Undang-Undang Pelindungan Data Pribadi yang akhirnya disahkan pada 2022 [1], [15]. RDPU DPR RI pada 2021 menunjukkan bahwa kebocoran data telah menjadi isu pengawasan publik [20]. Dalam jangka panjang, insiden menjadi preseden bagi pembentukan kewajiban notifikasi, standar keamanan, dan mekanisme akuntabilitas pengendali data di Indonesia.

## 4.3 Matriks Tanggung Jawab

Analisis akuntabilitas memisahkan empat lapisan tanggung jawab yang memiliki standar pembuktian berbeda. Pemisahan ini tidak dimaksudkan sebagai pembagian persentase kesalahan, melainkan sebagai kerangka untuk menentukan siapa yang harus menjawab pertanyaan apa dan dengan bukti apa.

**Tabel 5. Matriks lapisan tanggung jawab dan status asesmen**

| Lapisan tanggung jawab | Pertanyaan kunci tata kelola | Subjek dan asesmen berdasarkan bukti saat ini |
|---|---|---|
| 1. Tanggung jawab pidana (criminal liability) | Siapa yang secara sengaja dan tanpa hak mengakses, menyalin, memindahkan, atau mengungkapkan data elektronik? | Pelaku ancaman eksternal berpotensi memikul tanggung jawab pidana berdasarkan UU ITE apabila identitas dan bukti digital terverifikasi melalui penyidikan. Atribusi individu masih belum final dan memerlukan bukti forensik tambahan. |
| 2. Tanggung jawab ketenagakerjaan (employment / internal) | Apakah terdapat pegawai, administrator, atau kontraktor yang menyalahgunakan hak akses yang dipercayakan? | Personel internal atau vendor TI: tidak ada bukti publik yang menetapkan peran orang dalam (insider threat). Tanggung jawab ini merupakan objek peninjauan audit internal atas kepatuhan SOP dan manajemen akses istimewa. |
| 3. Tata kelola organisasi (organizational governance) | Apakah pengendali data merancang dan menjalankan kontrol keamanan data, pemantauan, notifikasi, dan audit secara efektif? | PT Tokopedia (manajemen dan direksi) berkewajiban menyelenggarakan sistem elektronik secara andal dan melindungi data pribadi [3]. Literatur menyoroti kelemahan deteksi dini, enkripsi data non-sandi, dan transparansi komunikasi awal, meski gugatan perdata tidak berakhir dengan putusan yang menetapkan Tokopedia bersalah [12], [14], [22]. |
| 4. Tanggung jawab ekosistem dan regulasi (ecosystem / regulatory) | Apakah regulator dan penyedia layanan terkait memiliki pengawasan, catatan, dan kerja sama yang memadai? | Kominfo/Komdigi dan BSSN: Kominfo telah menjalankan fungsi pengawasan awal dengan menginstruksikan pengamanan sistem, pemberitahuan pengguna, dan investigasi internal [21]. Pada tingkat kebijakan nasional, insiden ini mendorong penguatan kerangka hukum melalui UU PDP 2022 [1]. |

*Sumber: Analisis penulis (2026) berdasarkan [1]–[6], [12]–[15], [21], [22].*

Dari perspektif tanggung jawab hukum, terdapat perbedaan antara tanggung jawab preventif (kewajiban melindungi data sebelum insiden) dan tanggung jawab responsif (kewajiban memberitahukan dan menangani insiden setelah diketahui). Anindya dan Subiyanto [14] berpendapat bahwa Tokopedia tidak menjalankan kewajibannya secara optimal baik pada aspek pencegahan maupun penanganan pasca-kejadian. Namun, penilaian tersebut merupakan penilaian normatif yang menggunakan UU PDP sebagai lensa. Untuk peristiwa 2020, dasar kewajiban preventif dan responsif adalah UU ITE, PP 71/2019, dan UU Perlindungan Konsumen [2], [3], [5].

> **BATAS AKUNTABILITAS**
>
> Tidak adanya putusan pengadilan atau sanksi administratif final berarti tanggung jawab hukum Tokopedia, pelaku, atau pihak lain belum dapat dinyatakan sebagai pelanggaran yang terbukti. Portofolio ini memetakan potensi tanggung jawab dan kesenjangan bukti; penetapan kesalahan tetap berada pada kewenangan lembaga yang berwenang.

Bagi pengguna dan merchant, tanggung jawab utama yang dapat dilakukan adalah menjaga kerahasiaan kredensial, mengganti kata sandi, mengaktifkan autentikasi multifaktor, dan melaporkan dugaan penyalahgunaan. Bagi regulator, tanggung jawabnya adalah memastikan pengawasan yang proaktif, bukan hanya merespons pada siklus pemberitaan. Bagi pelaku dan pembeli data, potensi pidana tetap ada meskipun penegakan lintas yurisdiksi menghadapi hambatan.

[← Register Bukti](../03-register-bukti/README.md) · [Daftar Isi](../README.md) · [Selanjutnya: Hukum dan Regulasi →](../05-hukum-regulasi/README.md)
