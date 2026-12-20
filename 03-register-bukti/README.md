# Bagian 03 — Register dan Peta Bukti Digital

Bagian ini menyajikan register bukti yang menjadi dasar seluruh analisis. Setiap artefak informasi dicatat menurut sumber dan tanggal, jenis pernyataan, tingkat verifikasi, serta kesenjangan yang melekat padanya. Register ini bukan kumpulan fakta yang berdiri sendiri, melainkan alat untuk memisahkan apa yang dapat diuji dari apa yang hanya diklaim atau diinterpretasikan.

## 3.1 Tingkat Keyakinan Bukti

Penelitian ini menetapkan empat tingkat status bukti. Pemisahan ini penting agar analisis hukum tidak mengandalkan asumsi yang belum terbukti.

1. Fakta terkonfirmasi. Informasi yang dikonfirmasi oleh lebih dari satu sumber independen atau pernyataan resmi yang dapat dipertanggungjawabkan.

2. Laporan atau klaim. Informasi yang disampaikan oleh satu sumber kredibel, termasuk pernyataan perusahaan atau aktor ancaman, tetapi belum diverifikasi secara independen.

3. Dugaan atau interpretasi. Inferensi analitis yang tidak dapat diuji dengan data yang tersedia, misalnya dugaan vektor serangan atau penilaian normatif terhadap kelalaian.

4. Kesenjangan bukti. Informasi penting yang tidak tersedia secara publik, seperti log internal, hasil forensik, atau dokumen notifikasi individual.

> **PRINSIP PENILAIAN**
>
> Klaim yang hanya muncul pada satu sumber dan tidak dapat ditriangulasi tidak diberi status fakta terkonfirmasi. Pernyataan resmi perusahaan diperlakukan sebagai bukti bahwa pernyataan itu dibuat, bukan otomatis sebagai bukti bahwa isi pernyataan tersebut benar. Sebaliknya, ketiadaan bukti publik tidak diperlakukan sebagai bukti bahwa suatu kewajiban pasti dilanggar.

## 3.2 Register Bukti

Tabel 3 merangkum empat belas artefak bukti utama. Register ini menjadi rujukan bagi pemetaan pemangku kepentingan, analisis hukum, asesmen kontrol, dan penyusunan rencana tindakan pada bagian berikutnya.

**Tabel 3. Register bukti digital insiden kebocoran data Tokopedia 2020**

| Kode | Bukti dan sumber (tanggal) | Jenis | Status verifikasi | Catatan / kesenjangan |
|---|---|---|---|---|
| E1 | Pernyataan resmi Tokopedia: ada upaya pencurian data pengguna; kata sandi terlindungi (CNN Indonesia, 2 Mei 2020 [17]). | Pernyataan resmi | Terkonfirmasi | Tidak merinci jumlah akun terdampak dan vektor serangan. |
| E2 | Laporan Under the Breach: 15 juta akun terdampak, data dari peretasan Maret 2020 (CNN Indonesia, 3 Mei 2020 [17]). | Laporan intelijen ancaman | Terkonfirmasi sebagai laporan awal | Jumlah direvisi menjadi 91 juta akun. |
| E3 | Laporan Hackread: 91 juta akun dijual USD 5.000; sampel data dan tangkapan layar marketplace (Hackread, 2 Mei 2020 [16]). | Jurnalistik dan bukti visual | Terverifikasi sebagian | Autentisitas seluruh dataset tidak dapat diverifikasi publik. |
| E4 | Penjualan 91 juta akun pengguna dan 7 juta akun merchant di Empire Market dengan alias ShinyHunters (CNN Indonesia, 3 Mei 2020 [17], [18]). | Jurnalistik | Terkonfirmasi lintas sumber | Identitas pelaku belum diverifikasi otoritas. |
| E5 | Data yang dijual: user ID, email, nama lengkap, tanggal lahir, jenis kelamin, nomor handphone, password ter-hash; 14.999.896 akun dapat diunduh (CNN Indonesia [17]). | Jurnalistik | Terkonfirmasi lintas sumber | Tidak ada verifikasi forensik independen. |
| E6 | Sekitar 71 juta alamat email unik; kata sandi tersimpan sebagai hash SHA2-384 (SOCRadar [19]). | Intelijen ancaman | Terkonfirmasi sebagian | Metodologi penghitungan tidak dirinci. |
| E7 | Klaim Tokopedia: data pembayaran berupa kartu debit, kartu kredit, rekening, dan OVO aman (CNN Indonesia, 3 Mei 2020 [17]). | Pernyataan resmi | Diklaim perusahaan | Belum diaudit secara independen. |
| E8 | RDPU CEO William Tanuwijaya dengan Komisi VI DPR: praktik terbaik, perbaikan sistem, koordinasi dengan pemerintah (Katadata, 15 September 2021 [20]). | Dokumen resmi dan berita | Terkonfirmasi | Tidak mengungkap akar masalah teknis. |
| E9 | Tokopedia melaporkan insiden ke kepolisian (Katadata [20]). | Berita | Terkonfirmasi | Status dan hasil penyidikan tidak diungkap. |
| E10 | Kerentanan endpoint API; kelemahan pencegahan, deteksi, transparansi, dan kepatuhan (Sari et al. [12]). | Artikel jurnal | Interpretasi akademik | Berbasis data sekunder. |
| E11 | Kontrol akses lemah; deteksi intrusi tidak siap; ISO/IEC 27001 belum optimal (Afip et al. [13]). | Artikel jurnal | Interpretasi akademik | Tanpa data audit internal. |
| E12 | Tokopedia tidak menjalankan kewajiban pencegahan dan penanganan secara optimal menurut UU PDP (Anindya dan Subiyanto [14]; Bestari et al. [15]). | Artikel jurnal | Interpretasi normatif | Belum ada putusan pengadilan. |
| E13 | Siaran Pers Kominfo No. 63/HM/KOMINFO/05/2020: instruksi investigasi internal, penguatan keamanan, dan pemberitahuan pengguna (3 Mei 2020 [21]). | Dokumen resmi | Terkonfirmasi | Implementasi dan bukti notifikasi individual tidak dipublikasikan. |
| E14 | Gugatan perdata perwakilan konsumen No. 235/Pdt.G/2020/PN.Jkt.Pst terhadap Menkominfo dan PT Tokopedia; kasasi ditolak 15 Juni 2022 [22]. | Dokumen pengadilan | Terkonfirmasi secara prosedural | Tidak menghasilkan putusan yang menyatakan Tokopedia bersalah atas kelalaian. |

*Sumber: Analisis penulis (2026) berdasarkan [12]–[22].*

## 3.3 Triangulasi dan Konflik Informasi

Triangulasi mengungkap lima titik yang perlu dibaca kritis. Titik-titik ini bukan sekadar detail teknis, karena masing-masing memengaruhi cara hukum dan risiko dinilai.

### (a) Revisi jumlah dari 15 juta menjadi 91 juta akun

Laporan awal Under the Breach menyebut 15 juta akun, kemudian pelaku mengklaim 91 juta akun dan sekitar 7 juta merchant [16], [17]. Revisi ini tidak dengan sendirinya membuktikan seluruh 91 juta baris berasal dari satu peristiwa atau satu pelaku. Yang dapat disimpulkan adalah bahwa penawaran awal merupakan sampel atau estimasi yang kemudian diperluas, dan angka 91 juta digunakan secara luas dalam pemberitaan serta literatur. Dalam register bukti, angka 91 juta adalah klaim terkonfirmasi lintas sumber, bukan hasil audit independen atas seluruh dataset.

### (b) 91 juta akun pengguna versus 71 juta email unik

Tokopedia dan pemberitaan menyebut 91 juta akun, sedangkan SOCRadar melaporkan sekitar 71 juta alamat email unik [19]. Perbedaan ini dapat disebabkan oleh akun ganda, akun tanpa email, akun tidak aktif, atau perbedaan metodologi deduplikasi. Tidak tersedia penjelasan publik yang memadai. Karena itu, angka 91 juta dan 71 juta tidak boleh dipertukarkan tanpa kualifikasi; keduanya mengukur hal yang berbeda.



### (c) “Enkripsi” kata sandi versus hash SHA2-384

Tokopedia menyatakan kata sandi terlindungi “di balik enkripsi” [17], sedangkan laporan intelijen menyebut kata sandi tersimpan sebagai hash SHA2-384 [19]. Secara teknis, hash adalah fungsi satu arah, sedangkan enkripsi adalah transformasi dua arah yang dapat didekripsi dengan kunci. Hash SHA2-384 lebih baik daripada plaintext, tetapi merupakan fungsi cepat yang, tanpa salt dan fungsi derivasi kunci yang adaptif, rentan terhadap cracking offline untuk kata sandi lemah. Istilah “enkripsi” berpotensi menimbulkan kesan perlindungan yang lebih kuat daripada kenyataan.

### (d) Klaim 20 Maret 2020 versus publikasi 2 Mei 2020

Jika klaim tanggal peretasan benar, terdapat jeda sekitar enam minggu antara intrusi dan publikasi dataset. Jeda ini menunjukkan kemungkinan keterlambatan deteksi, tetapi tidak dapat dijadikan bukti final tanpa log pemantauan internal. Dalam asesmen kontrol, jeda ini diperlakukan sebagai indikator risiko, bukan bukti pelanggaran.

### (e) Ketiadaan bukti notifikasi individual

Tokopedia menyampaikan pernyataan publik dan Kominfo meminta pemberitahuan kepada pengguna [17], [21]. Namun, tidak tersedia bukti publik mengenai isi, tanggal, dan cakupan notifikasi tertulis individual sebagaimana diatur PP 71/2019 Pasal 14 ayat (5) [3]. Ketiadaan ini dicatat sebagai kesenjangan bukti; diperlukan audit atau dokumen resmi untuk menyimpulkannya.

## 3.4 Batas Kesimpulan

Berdasarkan register di atas, empat kesimpulan berikut tidak dapat ditarik secara sah dari bukti publik:

- Akar masalah teknis. Tidak dapat ditetapkan apakah intrusi terjadi melalui eksploitasi endpoint API, kredensial yang dikompromikan, kesalahan konfigurasi cloud, atau jalur lain.

- Atribusi individu. Tidak dapat ditetapkan siapa orang di balik alias Whysodank/ShinyHunters, apakah keduanya entitas yang sama, atau apakah terdapat keterlibatan orang dalam.

- Efektivitas kontrol internal. Tidak dapat dinilai secara langsung apakah kontrol akses, enkripsi, pemantauan, dan manajemen insiden Tokopedia efektif atau tidak efektif pada saat insiden.

- Kesalahan hukum final. Tidak dapat dinyatakan bahwa Tokopedia melanggar Pasal tertentu atau pelaku terbukti melakukan tindak pidana tanpa proses hukum yang berakhir dengan putusan berkekuatan hukum tetap.

> **IMPLIKASI BAGI ANALISIS HUKUM**
>
> Karena unsur-unsur pidana harus dibuktikan secara sah, analisis pada Bagian 5 menggunakan bahasa “potensi”, “kewajiban”, dan “kesenjangan”, bukan “terbukti”. Register ini juga mencegah penggunaan angka 91 juta atau klaim “enkripsi” secara dangkal untuk menyimpulkan tanggung jawab hukum. Sebaliknya, register ini justru memperkuat argumen bahwa tata kelola bukti dan transparansi merupakan bagian dari kepatuhan.

[← Kronologi](../02-kronologi/README.md) · [Daftar Isi](../README.md) · [Selanjutnya: Pemangku Kepentingan →](../04-pemangku-kepentingan/README.md)
