# Mengoptimalkan Promosi Digital UMKM Kuliner Lokal dengan AI Generatif: Studi Eksperimen Prompt Engineering untuk Copywriting dan Visual Produk

*Tugas Proyek UAS Pengantar Kecerdasan Buatan — Tema: AI untuk Menyelesaikan Masalah di Sekitar Kita*  
*Penulis: Fahmi Rizki Ananda | NIM: 261011700226*

*Dosen Pengampu: IKHWAN FAUZI S.Kom., M.Kom.* _

---

## 1. Pendahuluan: Masalah Nyata UMKM Kuliner di Sekitar Kita

Pelaku Usaha Mikro, Kecil, dan Menengah (UMKM) memegang peranan vital bagi perekonomian Indonesia. Data Kementerian Koperasi dan UKM mencatat jumlah UMKM pada 2024 telah melampaui 65 juta unit, dan hingga Juli 2024 sekitar 25,5 juta UMKM telah masuk ke ekosistem digital (Kemenkop UKM, 2024). Namun, memiliki akun media sosial saja belum cukup; tantangan sesungguhnya terletak pada konsistensi memproduksi konten promosi yang menarik dan mampu mendorong penjualan.

Masalah ini tampak nyata di lingkungan sekitar saya, tepatnya pada kedai mikro Kopi Senja & Jajan Pasar di dekat kawasan kampus. Produk unggulannya adalah Es Kopi Susu Gula Aren (Rp18.000) serta paket Klepon dan Risoles (Rp12.000). Meski cita rasanya diminati mahasiswa, akun Instagram dan katalog WhatsApp Business mereka jarang diperbarui. Pemilik kedai mengelola operasional sekaligus promosi sendirian tanpa anggaran untuk copywriter maupun fotografer, sehingga pesan promosinya sering kaku dan foto produknya kurang menggugah selera.

Artikel ini mendokumentasikan pemanfaatan kecerdasan buatan generatif (Generative AI) secara terencana untuk membantu UMKM tersebut menghasilkan teks promosi dan konsep visual berkualitas tinggi dalam waktu singkat, lengkap dengan eksperimen prompt engineering, evaluasi kuantitatif, dan refleksi etika.

## 2. Perencanaan Solusi AI dan Kriteria Evaluasi

Tahap perencanaan dimulai dengan memetakan kebutuhan informasi. Target audiens Kopi Senja & Jajan Pasar adalah mahasiswa dan pekerja muda berusia 18–30 tahun di Instagram dan WhatsApp. Konten promosi harus bernada hangat, transparan soal harga, dan memiliki ajakan bertindak (call-to-action) yang jelas. Tujuannya adalah memangkas waktu pembuatan draf konten harian menjadi di bawah 15 menit tanpa menghilangkan identitas kuliner lokal.

Saya memilih dua alat AI: (1) Google Gemini untuk copywriting caption media sosial, dan (2) model AI Image Generator berbasis Gemini untuk konsep visual produk. Mengacu pada panduan desain prompt Google Cloud dan Google AI Studio, kualitas keluaran AI sangat ditentukan oleh kejelasan tugas, penetapan peran, konteks, dan batasan format (Google Cloud, 2026). Oleh karena itu, saya merancang lima percobaan bertahap: tiga percobaan teks (Zero-Shot, Role & Context, Structured AIDA) dan dua percobaan visual (Prompt Sederhana dan Prompt Terstruktur).

Setiap hasil dinilai menggunakan skala 1–5 pada lima kriteria: (1) Relevansi, (2) Kejelasan & Struktur, (3) Keakuratan & Konteks Lokal, (4) Kreativitas & Daya Tarik, serta (5) Tingkat Siap Pakai.

## 3. Proses Eksperimen: Iterasi Prompt Teks dan Visual

Pada tahap pertama, saya menguji kemampuan AI menghasilkan caption promosi Instagram melalui tiga iterasi prompt yang semakin spesifik. Pada Percobaan 1 (Zero-Shot Sederhana), saya hanya menuliskan: "Buatkan caption Instagram untuk promosi warung kopi dan kue tradisional." Hasilnya sangat generik—AI sekadar mengajak pembaca mampir tanpa menyebut nama kedai, variasi menu, harga, maupun alasan kuat mengapa pelanggan harus membeli hari itu.

Pada Percobaan 2 (Role & Context Prompting), saya menambahkan peran sebagai social media specialist, nama UMKM, rincian menu beserta harga, dan segmen mahasiswa. Keluaran AI meningkat signifikan karena bahasanya terasa lebih santai dan menyebutkan keunggulan harga. Meski demikian, alur persuasinya belum terstruktur rapi dan belum menonjolkan insentif promo paket.

Pada Percobaan 3 (Structured Prompting dengan kerangka AIDA), saya menerapkan instruksi terstruktur: menggunakan rumus Attention–Interest–Desire–Action, membatasi panjang maksimal 90 kata, mencantumkan Paket Nugas Hemat Rp25.000 (hemat Rp5.000) untuk hari Senin–Jumat pukul 08.00–17.00 WIB, serta mewajibkan CTA pemesanan via WhatsApp dan lima hashtag lokal. Hasilnya jauh lebih tajam, persuasif, mudah dipindai mata di layar ponsel, dan langsung siap unggah.

![Gambar 1. Bukti tangkapan layar eksperimen copywriting teks pada Percobaan 1, 2, dan 3.](screenshots/eksperimen_1_2_3_teks_gemini.png)
*Gambar 1. Bukti tangkapan layar eksperimen copywriting teks pada Percobaan 1, 2, dan 3.*

### Eksperimen Visual Produk (Percobaan 4A dan 4B)

Eksperimen dilanjutkan ke pembuatan konsep visual promosi. Pada Percobaan 4A (Prompt Sederhana), saya memasukkan instruksi singkat mengenai foto es kopi dan camilan untuk iklan kedai kecil. Temuan yang muncul sangat menarik sekaligus kritis: AI justru menampilkan croissant, blueberry muffin, dan suasana kafe bergaya Barat. Hal ini terjadi karena data latih model gambar umumnya didominasi representasi kafe global jika pengguna tidak menyertakan spesifikasi budaya lokal.

Untuk mengatasi bias tersebut, pada Percobaan 4B (Prompt Terstruktur) saya menuliskan spesifikasi detail: gelas tinggi berisi Es Kopi Susu Gula Aren dengan pola lelehan karamel dan embun dingin, piring anyaman bambu beralas daun pisang yang menyajikan Klepon hijau berbalut kelapa parut dan Risoles renyah, pencahayaan pagi hari yang hangat di atas meja kayu jati, serta ruang kosong di bagian atas untuk teks promo. Hasilnya berubah drastis—visual yang dihasilkan tampak autentik dengan nuansa kuliner Indonesia dan memiliki estetika fotografi komersial yang layak dijadikan materi poster.

![Gambar 2. Perbandingan hasil eksperimen visual AI antara Prompt Sederhana (4A) dan Prompt Terstruktur (4B).](screenshots/eksperimen_4_perbandingan_visual.png)
*Gambar 2. Perbandingan hasil eksperimen visual AI antara Prompt Sederhana (4A) dan Prompt Terstruktur (4B).*

## 4. Evaluasi Hasil Eksperimen

Berdasarkan rubrik penilaian skala 1 hingga 5 yang telah ditetapkan sebelumnya, berikut adalah rekapitulasi skor untuk seluruh percobaan teks dan visual:

| Percobaan & Pendekatan | Relevansi | Kejelasan | Konteks Lokal | Kreativitas | Siap Pakai | Rata-rata |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Percobaan 1 (Teks: Zero-Shot) | 2,5 | 2,5 | 2,0 | 2,0 | 2,0 | 2,2 |
| Percobaan 2 (Teks: Role & Context) | 4,0 | 4,0 | 4,2 | 3,8 | 3,5 | 3,9 |
| Percobaan 3 (Teks: AIDA & Batasan) | 5,0 | 4,8 | 4,8 | 4,7 | 4,7 | 4,8 |
| Percobaan 4A (Visual: Sederhana) | 2,0 | 3,0 | 1,5 | 3,0 | 2,0 | 2,3 |
| Percobaan 4B (Visual: Terstruktur) | 5,0 | 4,8 | 4,9 | 4,8 | 4,5 | 4,8 |

Tabel dan grafik evaluasi menunjukkan pola yang konsisten pada kedua modalitas. Penambahan konteks spesifik dan kerangka kerja meningkatkan skor rata-rata teks dari 2,2 (Percobaan 1) menjadi 4,8 (Percobaan 3), atau melonjak lebih dari dua kali lipat. Lonjakan paling tajam pada eksperimen visual terjadi di aspek Konteks Lokal, yakni dari skor 1,5 pada Percobaan 4A menjadi 4,9 pada Percobaan 4B. Temuan ini membuktikan bahwa kecerdasan AI bukan pengganti pemikiran strategis; kualitas jawaban AI sangat bergantung pada kualitas pemahaman pengguna terhadap masalah bisnisnya sendiri.

![Gambar 3. Grafik perbandingan skor evaluasi seluruh percobaan teks dan visual.](screenshots/grafik_evaluasi_eksperimen.png)
*Gambar 3. Grafik perbandingan skor evaluasi seluruh percobaan teks dan visual.*

## 5. Pembahasan: Manfaat, Keterbatasan, Risiko, dan Aspek Etika

Dari sisi manfaat, penerapan AI generatif memberikan efisiensi waktu dan biaya yang sangat nyata bagi pelaku UMKM. Penyusunan satu paket konten promosi (caption terstruktur plus konsep visual) yang sebelumnya membutuhkan waktu berjam-jam atau biaya jasa eksternal kini dapat diselesaikan dalam hitungan menit. UMKM juga dapat bereksperimen dengan berbagai variasi sudut pandang promosi secara cepat tanpa takut kehabisan ide.

Meski demikian, eksperimen ini juga menyingkap sejumlah keterbatasan dan risiko penting. Pertama, adanya bias budaya pada data latih, sebagaimana terlihat jelas pada Percobaan 4A ketika istilah 'camilan kedai kopi' otomatis diterjemahkan menjadi pastri Barat. Kedua, risiko ketidaksesuaian ekspektasi pelanggan (misleading marketing) jika foto hasil AI terlihat jauh lebih sempurna daripada produk asli yang diterima pembeli. Ketiga, risiko halusinasi informasi, misalnya AI mengarang promo atau klaim bahan yang tidak sesuai apabila pengguna lupa melakukan verifikasi sebelum mengunggah.

Oleh sebab itu, penerapan aspek etika menjadi syarat mutlak. Sejalan dengan panduan UNESCO mengenai penggunaan AI generatif yang berpusat pada manusia (human-centred approach), AI harus diposisikan sebagai alat bantu penguat kapasitas manusia, bukan pengganti akuntabilitas manusia (UNESCO, 2023). Dalam konteks UMKM kuliner, ada tiga prinsip etis yang wajib diterapkan: (1) Transparansi dan kejujuran visual—gambar AI sebaiknya digunakan sebagai inspirasi tata letak, moodboard, atau ilustrasi latar, sedangkan foto produk utama tetap menggunakan foto asli agar tidak menipu konsumen; (2) Verifikasi manusia (human-in-the-loop) untuk mengecek akurasi harga, jam operasional, dan klaim kehalalan; serta (3) Privasi data—tidak memasukkan data pribadi pelanggan atau catatan keuangan sensitif ke dalam prompt AI publik.

## 6. Kesimpulan

Eksperimen ini membuktikan bahwa AI generatif dapat menjadi solusi praktis dan terjangkau untuk membantu UMKM lokal mengatasi hambatan promosi digital. Kunci keberhasilannya terletak pada teknik prompt engineering yang iteratif—menggabungkan penetapan peran, konteks lokal, kerangka komunikasi seperti AIDA, dan spesifikasi visual yang rinci—yang terbukti menaikkan skor evaluasi dari kisaran 2,2–2,3 menjadi 4,8 dari skala 5,0. Dengan tetap menempatkan manusia sebagai pengambil keputusan utama, menjaga kejujuran visual kepada pelanggan, serta melindungi privasi data, teknologi AI dapat memberdayakan pelaku usaha kecil di sekitar kita agar semakin berdaya saing di era digital.

## Sumber Referensi

- Google Cloud. (2026). *Introduction to prompting — Gemini Platform Documentation*. Google Cloud Documentation.
- Google AI Studio. (2026). *Prompt design strategies — Gemini API Documentation*. Google.
- Kementerian Koperasi dan UKM Republik Indonesia (Kemenkop UKM). (2024). *Capaian Transformasi Digital UMKM Indonesia hingga Juli 2024 (25,5 Juta UMKM Go Digital dari >65 Juta Unit UMKM)*.
- Miao, F., & Holmes, W. (2023). *Guidance for generative AI in education and research*. Paris: UNESCO.
