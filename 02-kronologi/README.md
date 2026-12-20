# Bagian 02 — Kronologi, Aktor, dan Data yang Terdampak

## 2.1 Rekonstruksi Kronologi

Kronologi insiden direkonstruksi dari laporan media, laporan intelijen ancaman, pernyataan resmi perusahaan, dan dokumen regulator. Tanggal pasti intrusi tidak pernah dikonfirmasi secara resmi oleh Tokopedia. Menurut pemberitaan CNN Indonesia, pelaku mengklaim peretasan terjadi pada 20 Maret 2020, sedangkan laporan awal kebocoran baru muncul pada 2 Mei 2020 [17]. Selisih sekitar enam minggu antara klaim intrusi dan publikasi dataset menjadi salah satu indikasi awal keterlambatan deteksi yang dibahas pada Bagian 6.

**Tabel 1. Kronologi insiden kebocoran data Tokopedia 2020**

| Waktu | Peristiwa | Status bukti |
|---|---|---|
| 20 Mar 2020 | Pelaku mengklaim telah meretas sistem Tokopedia dan memperoleh dump data pengguna. | Klaim pelaku; tidak dikonfirmasi resmi |
| 2 Mei 2020, pagi | Akun Whysodank di Raid Forums mengunggah penawaran 15 juta akun pengguna Tokopedia. | Laporan awal; terkonfirmasi sebagai penawaran |
| 2 Mei 2020, 16.15 WIB | Akun @underthebreach mencuitkan laporan tersebut disertai tangkapan layar sampel data. | Terkonfirmasi lintas sumber |
| 2 Mei 2020, malam | Tokopedia mengakui adanya upaya pencurian data pengguna dan menyatakan kata sandi terlindungi. | Pernyataan resmi perusahaan |
| 3 Mei 2020 | Whysodank mengklaim menjual 91 juta akun pengguna dan sekitar 7 juta akun merchant melalui Empire Market seharga USD 5.000; 14.999.896 akun dapat diunduh. | Klaim pelaku; diberitakan lintas sumber |
| 3 Mei 2020 | Kominfo menerbitkan Siaran Pers No. 63/HM/KOMINFO/05/2020 dan meminta Tokopedia melakukan investigasi internal, memperkuat keamanan, serta memberitahukan pengguna. | Dokumen resmi regulator [21] |
| 3 Mei 2020 | Tokopedia menyatakan data pembayaran (kartu debit, kartu kredit, rekening, dan OVO) aman serta melaporkan insiden ke kepolisian. | Pernyataan resmi; belum diaudit independen |
| 3–4 Mei 2020 | Sampel data dan tangkapan layar marketplace dark web beredar di media dan forum. | Bukti visual; autentisitas sebagian |
| 15 Sep 2021 | CEO Tokopedia William Tanuwijaya menghadiri RDPU dengan Komisi VI DPR RI dan menjelaskan langkah penanganan insiden. | Dokumen resmi dan pemberitaan [20] |

*Sumber: Analisis penulis (2026) berdasarkan [16]–[21].*

![Gambar 1. Profil akun Whysodank di Raid Forums](../assets/images/fig01-whysodank-profile.jpg)

*Gambar 1. Profil akun Whysodank di Raid Forums yang menjadi titik awal publikasi penawaran data Tokopedia. Sumber: CNN Indonesia [17], 2 Mei 2020.*

![Gambar 2. Unggahan Whysodank yang menawarkan 15 juta akun](../assets/images/fig02-whysodank-post.jpg)

*Gambar 2. Unggahan Whysodank yang menawarkan 15 juta akun pengguna Tokopedia dan menyebut data berasal dari peretasan Maret 2020. Sumber: CNN Indonesia [17], 2 Mei 2020.*

Pada Sabtu, 2 Mei 2020, akun Whysodank memublikasikan hasil peretasan di Raid Forums dan menawarkan 15 juta akun pengguna Tokopedia. Pada sore harinya pukul 16.15 WIB, akun @underthebreach mencuitkan laporan tersebut dan menyertakan tangkapan layar sebagian data pengguna [17]. Pada malam harinya, Tokopedia mengakui adanya upaya pencurian data pengguna [17], [18]. Urutan ini menunjukkan bahwa publikasi pihak ketiga mendahului pernyataan resmi perusahaan, sebuah pola yang memengaruhi kualitas komunikasi krisis dan kepercayaan publik.

## 2.2 Profil Aktor Ancaman

Profil pelaku yang menggunakan alias Whysodank di Raid Forums dan ShinyHunters di Empire Market menunjukkan pola khas pasar gelap data: penjualan dilakukan secara bertahap, dimulai dengan sampel atau data sebagian untuk membangun reputasi, kemudian dilanjutkan dengan penjualan seluruh basis data [17], [18]. Pada 3 Mei 2020, Whysodank mengumumkan telah menjual seluruh 91 juta akun pengguna dan sekitar 7 juta akun merchant melalui Empire Market dengan harga USD 5.000 atau sekitar Rp74 juta, serta melaporkan bahwa 14.999.896 akun dapat diunduh [17]. SOCRadar mencatat bahwa ShinyHunters muncul pada 2020 dan dikenal memublikasikan serta menjual data curian di berbagai forum dan marketplace dark web [19].

![Gambar 3. Profil ShinyHunters di Raid Forums](../assets/images/fig03-shinyhunters-profile.png)

*Gambar 3. Profil ShinyHunters di Raid Forums. SOCRadar mengaitkan kelompok ini dengan penjualan data curian, termasuk data Tokopedia yang dilaporkan memuat sekitar 71 juta alamat email unik dengan hash kata sandi SHA2-384. Sumber: SOCRadar [19].*

Alias ganda tersebut tidak dengan sendirinya membuktikan bahwa Whysodank dan ShinyHunters adalah entitas yang sama atau berbeda. Atribusi aktor ancaman memerlukan analisis teknis dan intelijen yang lebih dalam, seperti korelasi infrastruktur, pola waktu unggahan, metadata, dan riwayat transaksi di marketplace. Dalam register bukti, identitas fisik pelaku dan hubungan antara kedua alias tetap diklasifikasikan sebagai kesenjangan bukti, bukan fakta terkonfirmasi.

> **CATATAN ATRIBUSI**
>
> Nama Whysodank dan ShinyHunters adalah alias daring. Penyebutan keduanya dalam portofolio ini mengikuti sumber publik dan tidak dimaksudkan sebagai penetapan identitas hukum. Atribusi yang dapat dipertahankan secara forensik memerlukan bukti yang dikumpulkan melalui prosedur penyidikan yang sah, termasuk chain of custody dan kerja sama lintas yurisdiksi.

## 2.3 Data yang Dilaporkan Terekspos

Data yang ditawarkan mencakup identitas dasar dan kredensial. SOCRadar melaporkan bahwa dataset berisi sekitar 71 juta alamat email unik dengan kata sandi yang disimpan sebagai hash SHA2-384 [19]. Tokopedia menyatakan bahwa informasi penting seperti kata sandi terlindungi di balik enkripsi dan data pembayaran aman [17], [18]. Kedua pernyataan tersebut perlu dibaca bersama: hash merupakan bentuk penyimpanan satu arah, bukan enkripsi yang dapat dibalik, sehingga istilah “enkripsi” berpotensi menimbulkan kesan yang menyesatkan mengenai tingkat perlindungan yang sebenarnya.

**Tabel 2. Data yang dilaporkan terekspos dan implikasi risikonya**

| Elemen data | Keterangan dan risiko | Status verifikasi | Catatan |
|---|---|---|---|
| User ID | Identitas unik akun; membantu pemetaan akun lintas layanan. | Terkonfirmasi dari laporan | Dapat menjadi kunci enumerasi |
| Nama lengkap | Dapat meningkatkan kredibilitas phishing dan rekayasa sosial. | Terkonfirmasi dari laporan | Data identitas dasar |
| Alamat email | Sasaran phishing, spam, dan credential stuffing; sekitar 71 juta email unik dilaporkan. | Terkonfirmasi sebagian | Metodologi penghitungan tidak dirinci |
| Nomor telepon | Dapat digunakan untuk smishing, penipuan via WhatsApp, dan pengambilalihan OTP bila kredensial lain bocor. | Terkonfirmasi dari laporan | Perlu kewaspadaan pengguna |
| Tanggal lahir & jenis kelamin | Data demografis yang mempermudah rekayasa sosial dan pemulihan akun palsu. | Terkonfirmasi dari laporan | Kombinasi identitas kuat |
| Hash kata sandi | SHA2-384 dilaporkan; hash cepat tanpa salt dan fungsi derivasi adaptif rentan offline cracking. | Terkonfirmasi sebagian | Tidak tersedia plaintext |
| Data pembayaran | Kartu debit, kartu kredit, rekening, dan OVO diklaim tidak terdampak. | Klaim perusahaan | Belum diaudit independen |

*Sumber: Analisis penulis (2026) berdasarkan [16]–[19].*

![Gambar 4. Sampel data pengguna Tokopedia yang diredaksi](../assets/images/fig04-sample-data-redacted.png)

*Gambar 4. Sampel data pengguna Tokopedia yang ditawarkan pelaku. Kolom memperlihatkan struktur data identitas dan kredensial; seluruh nilai data pribadi diredaksi untuk repo publik. Sumber: Hackread [16], 2 Mei 2020.*

Sampel data pada Gambar 4 memperlihatkan bahwa dataset memiliki struktur tabel yang rapi dengan kolom identitas dan kredensial. Bagi analisis risiko, hal ini berarti data tidak hanya bersifat tekstual acak, tetapi dapat diolah dan digabungkan dengan dataset lain. Kombinasi email, nomor telepon, tanggal lahir, dan hash kata sandi menurunkan biaya bagi penyerang untuk melakukan serangan bertarget, termasuk credential stuffing ke layanan lain yang memakai kata sandi serupa.

![Gambar 5. Penawaran dataset di marketplace dark web](../assets/images/fig05-darkweb-listing.jpg)

*Gambar 5. Tangkapan layar marketplace dark web yang menawarkan “Tokopedia 91M” dengan harga USD 5.000, kuantitas tak terbatas, dan status penjual sejak Mei 2020. Sumber: Hackread [16], 2 Mei 2020.*

## 2.4 Respons Tokopedia dan Publik

Respons Tokopedia berlangsung dalam beberapa tahap. Pada Sabtu malam, 2 Mei 2020, Tokopedia mengakui adanya upaya pencurian data pengguna dan menyatakan bahwa informasi penting seperti kata sandi terlindungi di balik enkripsi [17], [18]. Pada 3 Mei 2020, Tokopedia menyatakan bahwa data pembayaran berupa kartu debit, kartu kredit, rekening, dan OVO aman [17]. Tokopedia juga menyatakan terus melakukan investigasi dan berkoordinasi dengan pihak terkait, serta melaporkan insiden ke kepolisian [20].

Regulator bergerak pada 3 Mei 2020 melalui Siaran Pers Kominfo No. 63/HM/KOMINFO/05/2020. Kominfo meminta Tokopedia melakukan tiga langkah: investigasi internal atas dugaan kebocoran, penguatan sistem keamanan, dan pemberitahuan kepada pengguna terdampak [21]. Instruksi tersebut menunjukkan bahwa regulator merespons cepat pada tingkat pernyataan dan pengawasan administratif, meskipun pada saat itu belum ada rezim notifikasi kegagalan perlindungan data yang setara dengan UU PDP.

Pada 15 September 2021, CEO Tokopedia William Tanuwijaya menghadiri rapat dengar pendapat umum (RDPU) dengan Komisi VI DPR RI untuk menjelaskan penanganan insiden. Dalam forum tersebut, Tokopedia menyampaikan bahwa perusahaan menerapkan praktik terbaik, memperkuat sistem, dan berkoordinasi dengan pemerintah [20]. RDPU tersebut menunjukkan bahwa insiden telah menjadi isu tata kelola dan pengawasan publik, bukan sekadar persoalan teknis internal.

![Gambar 6. CEO Tokopedia dalam RDPU Komisi VI DPR RI](../assets/images/fig06-rdpu-ceo.jpg)

*Gambar 6. CEO Tokopedia, William Tanuwijaya, dalam rapat dengar pendapat umum dengan Komisi VI DPR RI. Forum ini menjadi ruang akuntabilitas publik atas penanganan insiden. Sumber: Katadata [20], 15 September 2021.*

Meskipun demikian, hingga penelitian ini dilakukan, tidak tersedia laporan publik yang merinci akar penyebab insiden, hasil forensik independen, atau status proses hukum atas laporan Tokopedia [20]. Tidak terdapat pula bukti publik bahwa Tokopedia menyampaikan notifikasi tertulis individual kepada seluruh subjek data yang terdampak dalam periode kritis tersebut, sebagaimana diwajibkan oleh PP 71/2019 Pasal 14 ayat (5) untuk kegagalan perlindungan data pribadi [3]. Ketidaklengkapan informasi publik ini bukan bukti bahwa kewajiban tersebut dilanggar, tetapi merupakan kesenjangan bukti yang harus dicatat secara eksplisit.

[← Pendahuluan](../01-pendahuluan/README.md) · [Daftar Isi](../README.md) · [Selanjutnya: Register Bukti →](../03-register-bukti/README.md)
