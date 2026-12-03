# Daftar Software Aplikasi Matematika dan Pendidikan Matematika
Dokumen ini disusun sebagai catatan komprehensif mengenai berbagai perangkat lunak (software) aplikasi matematika dan pendidikan matematika. Struktur dokumen ini mengikuti format standar Euler Math Toolbox (EMT) yang mencakup pengelompokan berdasarkan jenis lisensi (Komersial, Shareware, Freeware/Gratis, dan Open Source), pemetaan kegunaan, serta ulasan mendalam mengenai kegunaan, pembuat, dan sejarah perkembangan masing-masing perangkat lunak.


## Keterangan Simbol Kategori Kegunaan

Dalam pemetaan kegunaan masing-masing perangkat lunak, digunakan indikator tingkat kesesuaian sebagai berikut:


* 
[v]   : Sesuai (Mendukung fitur dasar)

* 
[vv]  : Lebih sesuai (Mendukung fitur menengah hingga lanjut)

* 
[vvv] : Sangat sesuai (Merupakan keunggulan utama perangkat lunak)


Bidang kajian yang dipetakan meliputi:


1. CAS (Computer Algebra System - Analisis Matematika Simbolik)


2. Analisis Numerik (Perhitungan Numerik &amp; Komputasi Matriks)


3. Statistika &amp; Analisis Data


4. Geometri (Dinamis &amp; Visualisasi Ruang)


5. Optimisasi &amp; Riset Operasi


6. Pendidikan (Pembelajaran Matematika Interaktif)


7. Visualisasi &amp; Grafik Tingkat Lanjut


==============================================================================
* BAB I: SOFTWARE KOMERSIAL (COMMERCIAL SOFTWARE)
==============================================================================


Perangkat lunak komersial adalah perangkat lunak yang dikembangkan untuk tujuan bisnis dan memerlukan pembelian lisensi resmi untuk penggunaannya. Software dalam kategori ini umumnya memiliki dukungan teknis profesional, dokumentasi sangat lengkap, serta fitur tingkat industri dan riset akademik tingkat lanjut.


## 1.1. MATLAB

* 
Alamat Web (URL) : https://www.mathworks.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : v (Melalui Symbolic Math Toolbox / MuPAD)


- Analisis Numerik : vvv


- Statistika       : v


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : v


- Simulasi Sistem  : vvv (Melalui Simulink)


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


MATLAB (singkatan dari "Matrix Laboratory") adalah lingkungan komputasi numerik multi-paradigma dan bahasa pemrograman generasi keempat yang dikembangkan oleh perusahaan perangkat lunak asal Amerika Serikat, MathWorks.


Sejarah Perkembangan:


MATLAB awalnya diciptakan pada akhir tahun 1970-an oleh Cleve Moler, seorang profesor ilmu komputer di Universitas New Mexico. Tujuan awal pembuatannya adalah untuk memberikan akses mudah bagi mahasiswanya agar dapat menggunakan pustaka perangkat lunak aljabar linear LINPACK dan EISPACK tanpa harus menulis kode dalam bahasa Fortran. Pada tahun 1983, Jack Little dan Steve Bangert bergabung dengan Cleve Moler untuk menulis ulang MATLAB dalam bahasa C dan mendirikan perusahaan MathWorks pada tahun 1984 guna memasarkannya secara komersial.


Kegunaan Utama:


MATLAB dirancang khusus untuk manipulasi matriks, pemrosesan sinyal dan citra, sistem kontrol, komputasi finansial, hingga kecerdasan buatan (machine learning dan deep learning). Dengan paket tambahan bernama Simulink, pengguna dapat melakukan simulasi multi-domain grafis dan desain berbasis model untuk sistem dinamis. Pada tahun 2020, tercatat lebih dari 4 juta insinyur, ilmuwan, dan ekonom di seluruh dunia menggunakan MATLAB.


*** Ilustrasi Komputasi Matriks Ala MATLAB di EMT


Sebagai ilustrasi bagaimana operasi matriks bekerja mirip dengan sintaks MATLAB, berikut adalah contoh penyelesaian sistem persamaan linear Ax = b dan nilai eigen di EMT:


\>A=[4, -1, 0; -1, 4, -1; 0, -1, 4]; b=[15; 10; 10];

\>x=A\\b


          4.91071 
          4.64286 
          3.66071 

\>eigenvalues(A)


    [ 2.58579+0i ,  4+0i ,  5.41421+0i  ]

## 1.2. Wolfram Mathematica

* 
Alamat Web (URL) : https://www.wolfram.com/mathematica/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv


- Analisis Numerik : vv


- Statistika       : vv


- Geometri         : vv


- Optimisasi       : vv


- Pendidikan       : vv


- Komputasi Pengetahuan : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Wolfram Mathematica adalah sistem perangkat lunak komputasi teknis modern yang mencakup hampir semua bidang komputasi teknis, termasuk jaringan saraf tiruan, pembelajaran mesin, pemrosesan gambar, geometri, ilmu data, dan visualisasi.


Sejarah Perkembangan:


Mathematica dikonsep dan dikembangkan oleh Stephen Wolfram beserta timnya di Wolfram Research, Inc. (yang berbasis di Champaign, Illinois). Pengembangan dimulai pada tahun 1986, dan versi pertama (Mathematica 1.0) resmi dirilis pada tanggal 23 Juni 1988. Sejak awal kemunculannya, Mathematica membawa revolusi besar dengan memperkenalkan antarmuka "Notebook" interaktif yang menggabungkan teks, rumus matematika, kode program, dan grafik dalam satu dokumen. Bahasa pemrograman di baliknya kemudian dinamakan Wolfram Language pada tahun 2014.


Kegunaan Utama:


Kekuatan terbesar Mathematica terletak pada Computer Algebra System (CAS) yang sangat superior untuk manipulasi aljabar simbolik, kalkulus analitik (integral tak tentu, persamaan diferensial simbolik), teori bilangan, serta visualisasi 2D dan 3D berkualitas publikasi ilmiah.


## 1.3. Maple

* 
Alamat Web (URL) : https://www.maplesoft.com/products/maple/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv


- Analisis Numerik : vv


- Statistika       : v


- Geometri         : v


- Optimisasi       : vv


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Maple adalah lingkungan komputasi simbolik dan numerik sekaligus bahasa pemrograman multi-paradigma yang dikembangkan secara komersial oleh Maplesoft (Waterloo Maple Inc.).


Sejarah Perkembangan:


Maple lahir dari proyek penelitian akademik di Symbolic Computation Group di University of Waterloo, Ontario, Kanada, pada bulan November 1980. Proyek ini dipelopori oleh Keith Geddes dan Gaston Gonnet. Nama "Maple" diambil sebagai bentuk kebanggaan nasional Kanada (daun mapel). Pada tahun 1988, didirikan perusahaan Waterloo Maple Inc. (kini Maplesoft) untuk komersialisasi dan pengembangan berkelanjutan.


Kegunaan Utama:


Maple sangat populer di kalangan matematikawan murni, fisikawan, dan insinyur untuk menyelesaikan persamaan aljabar dan diferensial secara eksak (simbolik), pembuktian teorema, pemodelan fisik kompleks (melalui MapleSim), serta pembuatan materi ajar kalkulus dan aljabar linear interaktif.


## 1.4. SPSS (Statistical Package for the Social Sciences)

* 
Alamat Web (URL) : https://www.ibm.com/products/spss-statistics

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


IBM SPSS Statistics adalah paket perangkat lunak statistika yang digunakan secara luas untuk analisis statistik interaktif maupun berbasis batch.


Sejarah Perkembangan:


SPSS pertama kali dikembangkan pada tahun 1968 oleh Norman H. Nie, Dale H. Bent, dan C. Hadlai Hull di Universitas Stanford. Awalnya, singkatan SPSS merujuk pada "Statistical Package for the Social Sciences" karena target penggunanya adalah peneliti ilmu sosial. Pada tahun 1975, perusahaan SPSS Inc. didirikan di Chicago. Setelah berkembang pesat ke bidang kesehatan, pemasaran, dan pendidikan, perusahaan ini diakuisisi oleh raksasa teknologi IBM pada tahun 2009, sehingga namanya berubah menjadi IBM SPSS Statistics.


Kegunaan Utama:


Digunakan untuk statistik deskriptif, pengujian hipotesis parametrik dan non-parametrik (uji-t, ANOVA, Chi-Square), analisis regresi, analisis faktor, analisis klaster, serta peramalan deret waktu dengan antarmuka menu klik (GUI) yang sangat ramah bagi pengguna non-programmer.


## 1.5. Minitab

* 
Alamat Web (URL) : https://www.minitab.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : vv


- Kontrol Kualitas : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Minitab adalah paket perangkat lunak statistika yang dirancang khusus untuk mempermudah analisis data dalam pengajaran statistika dan pengendalian kualitas industri.


Sejarah Perkembangan:


Minitab dikembangkan di Pennsylvania State University (Penn State) pada tahun 1972 oleh tiga orang peneliti statistika: Barbara F. Ryan, Thomas A. Ryan, Jr., dan Brian L. Joiner. Awalnya Minitab dibuat sebagai versi ringan dari OMNITAB (program analisis statistik milik National Institute of Standards and Technology / NIST) agar lebih mudah digunakan oleh mahasiswa dalam perkuliahan pengantar statistika.


Kegunaan Utama:


Minitab menjadi standar industri global dalam metodologi Lean Six Sigma dan Statistical Process Control (SPC). Fitur unggulannya meliputi diagram kendali (control charts), analisis kapabilitas proses, Design of Experiments (DOE), serta analisis reliabilitas.


## 1.6. SAS (Statistical Analysis System)

* 
Alamat Web (URL) : https://www.sas.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : vv


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : vv


- Pendidikan       : v


- Big Data &amp; BI    : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


SAS adalah rangkaian perangkat lunak terpadu untuk analitik tingkat lanjut, intelijen bisnis (business intelligence), manajemen data, dan analisis prediktif.


Sejarah Perkembangan:


Pengembangan SAS dimulai pada tahun 1966 di North Carolina State University oleh Anthony James Barr, yang kemudian bergabung dengan James Goodnight, John Sall, dan Jane Helwig. Tujuan awalnya adalah menganalisis data penelitian pertanian yang sangat besar untuk Departemen Pertanian Amerika Serikat (USDA). Pada tahun 1976, mereka mendirikan SAS Institute Inc. di Cary, North Carolina, yang kini menjadi salah satu perusahaan perangkat lunak swasta terbesar di dunia.


Kegunaan Utama:


SAS digunakan oleh perusahaan multinasional, perbankan, lembaga pemerintah, dan industri farmasi (uji klinis) untuk mengolah data berskala raksasa (Big Data), pemodelan risiko kredit, deteksi penipuan, dan ekonometrika.


## 1.7. Stata

* 
Alamat Web (URL) : https://www.stata.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : v


- Ekonometrika     : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Stata adalah paket perangkat lunak statistika serbaguna yang memadukan kecepatan antarmuka baris perintah (command-line) dengan kemudahan menu grafis.


Sejarah Perkembangan:


Stata diciptakan oleh William Gould dan Sean Becketti di bawah perusahaan Computing Resource Center (kini StataCorp LLC) di California pada tahun 1985 (versi 1.0 dirilis pada Januari 1985). Nama "Stata" merupakan gabungan dari kata "Statistics" dan "Data". Perusahaan ini kemudian berpindah kantor pusat ke College Station, Texas, pada tahun 1993.


Kegunaan Utama:


Sangat dominan digunakan dalam bidang ekonomi (ekonometrika), epidemiologi, biostatistika, sosiologi, dan ilmu politik. Stata sangat unggul dalam analisis data panel, analisis ketahanan hidup (survival analysis), dan data survei kompleks.


## 1.8. EViews (Econometric Views)

* 
Alamat Web (URL) : https://www.eviews.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vv


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : v


- Analisis Deret Waktu : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


EViews adalah paket statistika untuk Windows yang digunakan terutama untuk analisis ekonometrika yang berorientasi pada data deret waktu (time-series).


Sejarah Perkembangan:


EViews dikembangkan oleh Quantitative Micro Software (QMS) dan pertama kali dirilis pada bulan Maret 1994. Software ini merupakan penerus langsung dari perangkat lunak TSP (Time Series Processor) yang awalnya dikembangkan oleh Robert Hall pada tahun 1965 di MIT. Pada tahun 2010, QMS diakuisisi oleh IHS (sekarang bagian dari S&amp;P Global).


Kegunaan Utama:


Digunakan oleh bank sentral, ekonom, analis keuangan, dan mahasiswa ekonomi untuk peramalan makroekonomi, pemodelan ARIMA, GARCH, Vector Autoregression (VAR), dan analisis data panel finansial.


## 1.9. Mathcad (PTC Mathcad)

* 
Alamat Web (URL) : https://www.mathcad.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : vv


- Analisis Numerik : vv


- Statistika       : v


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : vv


- Dokumentasi Teknik : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Mathcad adalah perangkat lunak rekayasa matematika yang dirancang untuk melakukan, mendokumentasikan, dan membagikan perhitungan teknik dalam format papan tulis digital (WYSIWYG).


Sejarah Perkembangan:


Mathcad pertama kali dirancang dan ditulis oleh Allen Razdow (lulusan MIT) pada tahun 1986 melalui perusahaan Mathsoft yang berpusat di Cambridge, Massachusetts. Mathcad merupakan pelopor perangkat lunak yang memungkinkan pengguna mengetik persamaan matematika persis seperti tulisan tangan di kertas (natural math notation) sekaligus menghitungnya secara otomatis beserta konversi satuan fisika. Pada tahun 2006, Mathsoft diakuisisi oleh Parametric Technology Corporation (PTC) dan produknya berganti nama menjadi PTC Mathcad Prime.


Kegunaan Utama:


Banyak digunakan oleh insinyur sipil, mesin, dan elektro untuk membuat laporan perhitungan struktur atau desain teknis yang transparan, karena rumus, teks penjelasan, satuan ukuran, dan grafik tampil menyatu secara rapi.


## 1.10. LINGO / LINDO

* 
Alamat Web (URL) : https://www.lindo.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : -


- Geometri         : -


- Optimisasi       : vvv


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


LINDO (Linear, Interactive, and Discrete Optimizer) dan LINGO adalah perangkat lunak pemodelan matematika yang dikhususkan untuk menyelesaikan masalah optimisasi.


Sejarah Perkembangan:


Dikembangkan oleh Linus Schrage, seorang profesor di University of Chicago Booth School of Business, pada akhir tahun 1970-an dan didirikan menjadi perusahaan LINDO Systems Inc. pada tahun 1979.


Kegunaan Utama:


Sangat efektif untuk menyelesaikan pemrograman linear (LP), pemrograman bilangan bulat (Integer Programming), pemrograman non-linear (NLP), optimisasi stokastik, masalah transportasi, penjadwalan produksi, dan manajemen rantai pasok (supply chain).


## 1.11. Cabri Geometry (Cabri II Plus & Cabri 3D)

* 
Alamat Web (URL) : https://cabri.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : -


- Geometri         : vvv


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Cabri Geometry adalah salah satu pelopor perangkat lunak geometri dinamis (Dynamic Geometry Software / DGS) interaktif untuk pengajaran matematika.


Sejarah Perkembangan:


Cabri diciptakan pada tahun 1985 di laboratorium penelitian CNRS dan Universitas Joseph Fourier di Grenoble, Prancis, oleh Jean-Marie Laborde dan Franck Bellemain. Nama "Cabri" berasal dari singkatan bahasa Prancis "Cahier de Brouillon Interactif" (Buku Catatan Buram Interaktif). Kemudian didirikan perusahaan Cabrilog untuk mengembangkannya secara komersial, termasuk versi Cabri 3D yang revolusioner pada tahun 2004.


Kegunaan Utama:


Membantu siswa dan guru mengeksplorasi sifat-sifat bangun datar (geometri Euclides dan transformasi) serta bangun ruang tiga dimensi secara visual, manipulatif, dan interaktif.


## 1.12. The Geometer's Sketchpad (GSP)

* 
Alamat Web (URL) : https://www.mheducation.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : -


- Geometri         : vvv


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


The Geometer's Sketchpad adalah perangkat lunak geometri dinamis komersial yang sangat berpengaruh dalam pendidikan matematika di Amerika Utara dan berbagai negara lainnya.


Sejarah Perkembangan:


Dikembangkan oleh Nicholas Jackiw sebagai bagian dari proyek penelitian Visual Geometry Project yang dipimpin oleh Eugene Klotz dan Doris Schattschneider di Swarthmore College, Pennsylvania. Versi komersial pertamanya dirilis pada tahun 1991 oleh penerbit Key Curriculum Press (yang kemudian diakuisisi oleh McGraw-Hill Education pada tahun 2012).


Kegunaan Utama:


Digunakan untuk konstruksi geometri dengan jangka dan penggaris virtual, eksplorasi fungsi trigonometri, kalkulus visual, transformasi geometri, dan pembuktian konjektur matematika di tingkat sekolah menengah hingga perguruan tinggi.


## 1.13. Autograph

* 
Alamat Web (URL) : https://www.completemaths.com/autograph

* 
Kategori Lisensi : Komersial (Kini tersedia versi gratis melalui Complete Mathematics)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vv


- Geometri         : vv


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Autograph adalah perangkat lunak matematika dinamis yang dirancang khusus untuk pengajaran matematika sekolah menengah dan tingkat lanjut (A-Level).


Sejarah Perkembangan:


Diciptakan oleh Douglas Butler, seorang guru matematika di Oundle School, Inggris, pada awal tahun 1990-an melalui perusahaan Eastmond Publishing (sekarang dikelola oleh La Salle Education / Complete Mathematics).


Kegunaan Utama:


Memungkinkan guru mendemonstrasikan konsep koordinat 2D dan 3D, vektor, transformasi matriks, persamaan diferensial, serta distribusi probabilitas dan statistika dengan kecepatan animasi yang dapat dikontrol langkah demi langkah di depan kelas.


## 1.14. GAMS (General Algebraic Modeling System)

* 
Alamat Web (URL) : https://www.gams.com/

* 
Kategori Lisensi : Komersial

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : vv


- Statistika       : -


- Geometri         : -


- Optimisasi       : vvv


- Pendidikan       : v


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


GAMS adalah sistem pemodelan tingkat tinggi untuk pemrograman matematika dan masalah optimisasi berskala besar.


Sejarah Perkembangan:


Ide GAMS lahir di Bank Dunia (World Bank) pada akhir tahun 1970-an oleh Alexander Meeraus dan Johannes Bisschop. Tujuannya adalah membangun bahasa pemodelan ekonomi dan optimisasi yang ringkas, independen dari solver (mesin pemecah masalah) tertentu, dan mudah dibaca oleh para ekonom maupun matematikawan. GAMS Development Corporation didirikan pada tahun 1987 di Washington, D.C.


Kegunaan Utama:


Digunakan secara luas dalam pemodelan sistem energi, perencanaan pembangkit listrik, ekonomi komputasional, teknik kimia, dan logistik global yang melibatkan jutaan variabel dan kendala.


==============================================================================
* BAB II: SOFTWARE SHAREWARE (TRIAL / FREEMIUM)
==============================================================================


Software Shareware adalah perangkat lunak berhak cipta yang didistribusikan secara bebas kepada pengguna untuk dicoba (biasanya memiliki batasan waktu uji coba, batasan fitur tertentu, atau pengingat registrasi) sebelum pengguna memutuskan untuk membeli lisensi penuh.


## 2.1. Graphmatica

* 
Alamat Web (URL) : https://www.graphmatica.com/ (atau https://www.softpile.com/graphmatica/)

* 
Kategori Lisensi : Shareware

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vv


- Grafik Fungsi    : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Graphmatica adalah aplikasi pembuat grafik persamaan matematika yang ringan, handal, dan sangat mudah digunakan dengan dilengkapi fitur kalkulus dan analisis numerik dasar.


Sejarah Perkembangan:


Graphmatica dikembangkan oleh Keith Hertzer (melalui kSoft, Inc.) sejak awal tahun 1990-an. Perangkat lunak ini awalnya dibuat untuk sistem operasi MS-DOS dan Windows 3.1, kemudian terus diperbarui untuk Windows modern, macOS, serta perangkat seluler. Karena ukurannya yang sangat kecil namun responsif, Graphmatica menjadi favorit banyak guru matematika SMA di seluruh dunia.


Kegunaan Utama:


- Menggambar grafik fungsi Kartesius, relasi, dan pertidaksamaan.


- Menggambar grafik persamaan polar, parametrik, serta medan arah persamaan diferensial biasa (ODE).


- Menampilkan hingga 999 grafik dalam satu layar secara bersamaan.


- Melakukan pencocokan kurva (curve fitting) terhadap tabel data baru.


- Menghitung dan menampilkan garis singgung, luas daerah di bawah kurva (integral numerik), titik kritis, akar persamaan, serta titik potong antar dua kurva secara instan.


*** Simulasi Konsep Graphmatica di EMT


Berikut adalah ilustrasi bagaimana memplot kurva fungsi beserta garis singgung dan area integralnya seperti yang dilakukan di Graphmatica:


\>function f(x) := x^3 - 3\*x + 1;

\>plot2d("f(x)", -2.5, 2.5, color=blue, thickness=2, title="Kurva Kubik dan Garis Singgung di x=1"); ...  
\>   plot2d("-2", -2.5, 2.5, color=red, style="--", \>add):


![images/Tugas%201%20minggu%201-2-001.png](images/Tugas%201%20minggu%201-2-001.png)

## 2.2. Winplot (Wplot)

* 
Alamat Web (URL) : https://math.exeter.edu/rparris/winplot.html (Arsip Peanut Software)

* 
Kategori Lisensi : Shareware / Freeware (Donationware)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : -


- Geometri         : v


- Optimisasi       : -


- Pendidikan       : vvv


- Grafik 2D &amp; 3D   : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Winplot adalah program pembuat grafik fungsi 2D dan 3D yang sangat ringan dan ringkas untuk sistem operasi Windows.


Sejarah Perkembangan:


Winplot ditulis dan dikembangkan oleh Richard Parris, seorang guru matematika di Phillips Exeter Academy, New Hampshire, Amerika Serikat, sejak awal tahun 1990-an sebagai bagian dari rangkaian perangkat lunak "Peanut Software". Meskipun Richard Parris telah wafat pada tahun 2016, Winplot tetap diarsipkan dan digunakan secara luas oleh komunitas pendidikan matematika hingga kini.


Kegunaan Utama:


Menggambar grafik fungsi eksplisit, implisit, parametrik, dan polar dalam dimensi 2 maupun dimensi 3. Fitur unggulannya dalam pendidikan kalkulus adalah kemampuannya menganimasikan benda putar (volume benda putar menggunakan metode cakram, cincin, dan kulit tabung) secara langsung.


## 2.3. Derive (Historical / Legacy Shareware-Commercial)

* 
Alamat Web (URL) : https://education.ti.com/

* 
Kategori Lisensi : Shareware (Versi awal) / Komersial

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : vv


- Analisis Numerik : v


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Derive adalah salah satu sistem aljabar komputer (CAS) paling ikonik yang dirancang agar mampu berjalan pada komputer pribadi dengan spesifikasi perangkat keras yang sangat terbatas.


Sejarah Perkembangan:


Derive dikembangkan oleh Albert D. Rich dan David R. Stoutemyer melalui perusahaan Soft Warehouse di Honolulu, Hawaii, sebagai penerus dari program muMATH pada tahun 1988. Pada tahun 1999, Soft Warehouse diakuisisi oleh Texas Instruments (TI), dan teknologi mesin simbolik Derive diintegrasikan ke dalam kalkulator grafik populer seperti TI-89 dan TI-92 sebelum akhirnya pengembangan versi PC-nya dihentikan pada tahun 2007 untuk digantikan oleh TI-Nspire.


Kegunaan Utama:


Menyederhanakan ekspresi aljabar, menghitung turunan dan integral simbolik, manipulasi matriks, serta menggambar grafik 2D dan 3D dengan antarmuka menu yang sangat intuitif bagi siswa sekolah menengah dan mahasiswa tingkat awal.


## 2.4. FX Draw & FX Stat (Efofex Software)

* 
Alamat Web (URL) : https://www.efofex.com/

* 
Kategori Lisensi : Shareware (Trial 30 hari / Lisensi Pendidikan)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : vv


- Geometri         : vv


- Optimisasi       : -


- Pendidikan       : vvv


- Ilustrasi Soal   : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


FX Draw adalah perangkat lunak menggambar teknis yang dirancang khusus bagi guru matematika untuk membuat diagram, grafik, dan ilustrasi soal ujian berkualitas tinggi dengan cepat.


Sejarah Perkembangan:


Dikembangkan oleh Efofex Software (perusahaan yang didirikan oleh seorang guru matematika di Australia Barat pada tahun 1992). Perangkat lunak ini lahir dari kebutuhan praktis para guru yang kesulitan menggambar bangun geometri, diagram Venn, kurva normal, dan grafik fungsi secara akurat di dalam pengolah kata seperti Microsoft Word.


Kegunaan Utama:


Membuat diagram geometri dengan penanda sudut dan sisi otomatis, grafik fungsi, diagram statistik (box plot, histogram, kurva normal), dan menyisipkannya langsung ke dalam dokumen soal ujian atau bahan ajar.


## 2.5. XLSTAT

* 
Alamat Web (URL) : https://www.xlstat.com/

* 
Kategori Lisensi : Shareware (Trial 14 hari / Berbayar)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : v


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


XLSTAT adalah perangkat lunak tambahan (add-in) analisis data dan statistika terkemuka untuk Microsoft Excel.


Sejarah Perkembangan:


Diciptakan pada tahun 1993 oleh Thierry Fahmy di Paris, Prancis, di bawah bendera perusahaan Addinsoft (kini bergabung dengan Lumivero). Tujuannya adalah memperluas kemampuan analisis statistik Microsoft Excel yang terbatas menjadi setara dengan paket statistik profesional tanpa memaksa pengguna meninggalkan lingkungan spreadsheet yang sudah akrab bagi mereka.


Kegunaan Utama:


Menyediakan lebih dari 200 fitur statistik standar dan lanjutan di dalam Excel, termasuk analisis multivariat (PCA, PLS), analisis sensori, pemodelan ekonometrika, dan pembelajaran mesin.


## 2.6. Origin / OriginPro

* 
Alamat Web (URL) : https://www.originlab.com/

* 
Kategori Lisensi : Shareware (Trial 21 hari / Komersial)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : vv


- Statistika       : vv


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : v


- Grafik Ilmiah    : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Origin adalah perangkat lunak analisis data dan pembuatan grafik ilmiah interaktif yang sangat populer di kalangan ilmuwan laboratorium dan peneliti.


Sejarah Perkembangan:


Dikembangkan oleh OriginLab Corporation (sebelumnya Microcal Software) yang didirikan oleh Dr. C.P. Yang di Northampton, Massachusetts, Amerika Serikat, pada tahun 1991. Versi pertama dirilis pada tahun 1992 khusus untuk sistem operasi Windows.


Kegunaan Utama:


Mengolah data eksperimen ilmiah, pencocokan kurva non-linear (nonlinear curve fitting), pemrosesan puncak (peak analysis) pada spektroskopi, analisis sinyal FFT, serta menghasilkan grafik 2D dan 3D berkualitas tinggi untuk publikasi jurnal ilmiah internasional.


## 2.7. MathType

* 
Alamat Web (URL) : https://www.wiris.com/en/mathtype/

* 
Kategori Lisensi : Shareware (Trial 30 hari / Berbayar)

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vvv


- Editor Notasi    : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


MathType adalah editor persamaan matematika interaktif yang memungkinkan pembuatan notasi matematika untuk pengolah kata, halaman web, penerbitan desktop, dan presentasi.


Sejarah Perkembangan:


Pertama kali dikembangkan pada tahun 1987 oleh perusahaan Design Science yang berbasis di Long Beach, California. Microsoft melisensikan versi sederhana dari MathType untuk disertakan sebagai "Equation Editor" bawaan dalam Microsoft Office selama bertahun-tahun. Pada tahun 2017, Design Science diakuisisi oleh perusahaan teknologi pendidikan asal Spanyol, Wiris.


Kegunaan Utama:


Mempermudah penulisan simbol, rumus, matriks, integral, dan notasi matematika kompleks menggunakan antarmuka visual maupun pintasan papan ketik, serta mendukung konversi ke format LaTeX dan MathML.


==============================================================================
* BAB III: SOFTWARE GRATIS (FREEWARE)
==============================================================================


Software Freeware adalah perangkat lunak yang tersedia untuk digunakan secara gratis tanpa biaya lisensi dan tanpa batasan waktu penggunaan, meskipun kode sumbernya (source code) tidak selalu dibuka untuk umum (proprietary freeware).


## 3.1. GeoGebra

* 
Alamat Web (URL) : https://www.geogebra.org/

* 
Kategori Lisensi : Gratis (Freeware untuk penggunaan non-komersial / pendidikan)

* 
Pengalaman       : Menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : v


- Analisis Numerik : -


- Statistika       : v


- Geometri         : vvv


- Optimisasi       : -


- Pendidikan       : vvv


- Grafik &amp; 3D      : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


GeoGebra adalah perangkat lunak matematika dinamis untuk semua jenjang pendidikan yang menyatukan geometri, aljabar, spreadsheet, grafik, statistika, dan kalkulus dalam satu paket terpadu yang mudah digunakan.


Sejarah Perkembangan:


GeoGebra diciptakan oleh Markus Hohenwarter pada tahun 2001/2002 sebagai bagian dari tesis masternya dalam bidang pendidikan matematika dan ilmu komputer di Universitas Salzburg, Austria. Nama "GeoGebra" merupakan gabungan dari "Geometry" dan "Algebra", yang mencerminkan ide utamanya: menghubungkan representasi geometris (visual) dengan representasi aljabar (simbolik/persamaan) secara dua arah secara real-time. Proyek ini terus berkembang di Florida Atlantic University dan kini berpusat di Linz, Austria, dengan komunitas lebih dari 100 juta pengguna di seluruh dunia.


Kegunaan Utama:


Mendukung pembelajaran STEM (Science, Technology, Engineering, and Mathematics) secara interaktif. Guru dan siswa dapat membuat applet simulasi matematika, mengeksplorasi geometri 2D dan 3D, menggambar grafik fungsi, melakukan analisis statistik dasar, hingga menggunakan mode kalkulator ujian (Exam Mode).


## 3.2. Desmos Graphing Calculator

* 
Alamat Web (URL) : https://www.desmos.com/

* 
Kategori Lisensi : Gratis (Freeware berbasis Web &amp; Aplikasi Seluler)

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : v


- Geometri         : vv


- Optimisasi       : -


- Pendidikan       : vvv


- Grafik Interaktif: vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Desmos adalah kalkulator grafik canggih berbasis peramban web dan aplikasi seluler yang terkenal karena kecepatan rendering grafiknya dan antarmukanya yang sangat modern.


Sejarah Perkembangan:


Desmos didirikan oleh Eli Luberoff (lulusan matematika dan fisika dari Universitas Yale) pada tahun 2011. Awalnya dikembangkan sebagai alat bimbingan belajar, Desmos segera bertransformasi menjadi kalkulator grafik web berbasis HTML5/JavaScript yang cepat dan intuitif. Desmos telah bermitra dengan berbagai lembaga ujian standar (seperti SAT dan ACT) serta penerbit kurikulum untuk menyediakan kalkulator gratis yang dapat diakses oleh seluruh siswa.


Kegunaan Utama:


Menggambar grafik fungsi, pertidaksamaan, titik data, regresi, serta membuat animasi kurva dengan menggunakan parameter penggeser (slider) yang sangat halus. Desmos juga menyediakan platform kelas interaktif (Desmos Classroom) bagi guru untuk memantau pekerjaan siswa secara langsung.


## 3.3. Wolfram Alpha

* 
Alamat Web (URL) : https://www.wolframalpha.com/

* 
Kategori Lisensi : Gratis (Freeware berbasis Web / Tersedia versi Pro)

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv


- Analisis Numerik : vv


- Statistika       : vv


- Geometri         : v


- Optimisasi       : v


- Pendidikan       : vvv


- Mesin Penjawab   : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Wolfram Alpha adalah "mesin pengetahuan komputasional" (computational knowledge engine) yang menjawab pertanyaan faktual dan matematika secara langsung dengan menghitung jawaban dari data terkurasi.


Sejarah Perkembangan:


Diluncurkan pada tanggal 18 Mei 2009 oleh Stephen Wolfram dan Wolfram Research. Wolfram Alpha dibangun di atas fondasi bahasa pemrograman Mathematica, namun dilengkapi dengan pemrosesan bahasa alami (Natural Language Processing) sehingga pengguna dapat mengetikkan soal matematika dalam bahasa sehari-hari maupun notasi matematika biasa.


Kegunaan Utama:


Menyelesaikan persamaan aljabar, menghitung turunan, integral, limit, deret Taylor, faktorisasi polinom, plot grafik, hingga menampilkan solusi langkah demi langkah (step-by-step solutions) yang sangat membantu siswa dan mahasiswa belajar mandiri.


## 3.4. Microsoft Mathematics (dan Microsoft Math Solver)

* 
Alamat Web (URL) : https://math.microsoft.com/

* 
Kategori Lisensi : Gratis (Freeware)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : v


- Analisis Numerik : v


- Statistika       : -


- Geometri         : v


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Microsoft Mathematics adalah program pendidikan gratis yang dirancang untuk sistem operasi Windows (dan kini berlanjut sebagai Microsoft Math Solver di web dan perangkat seluler).


Sejarah Perkembangan:


Awalnya dirilis oleh Microsoft pada tahun 2006 dengan nama "Microsoft Math" sebagai produk komersial dalam paket Microsoft Student. Pada tahun 2011 (versi 4.0), Microsoft mengubahnya menjadi perangkat lunak gratis (freeware) untuk mendukung pendidikan. Pada tahun 2019, teknologinya diperbarui dengan kecerdasan buatan (AI) pemindai tulisan tangan menjadi Microsoft Math Solver.


Kegunaan Utama:


Membantu siswa menyelesaikan masalah pra-aljabar, aljabar, trigonometri, fisika, kimia, dan kalkulus dasar dengan tampilan kalkulator grafik 2D/3D, penyelesai segitiga, serta konverter satuan.


## 3.5. Euler Math Toolbox (EMT)

* 
Alamat Web (URL) : http://euler.rene-grothmann.de/

* 
Kategori Lisensi : Gratis (Freeware / Open Source GPL untuk inti program)

* 
Pengalaman       : Menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv (Terintegrasi penuh dengan Maxima)


- Analisis Numerik : vvv


- Statistika       : vv


- Geometri         : vv (Terintegrasi dengan CaR / C.a.R.)


- Optimisasi       : vv


- Pendidikan       : vvv


- Visualisasi 3D   : vvv (Mendukung Povray &amp; Anaglyph)


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Euler Math Toolbox (EMT) adalah perangkat lunak komputasi matematika terpadu yang menggabungkan bahasa pemrograman matriks numerik yang cepat dengan sistem aljabar komputer simbolik dalam satu antarmuka notebook yang bersih.


Sejarah Perkembangan:


EMT dikembangkan oleh Prof. Dr. Rene Grothmann, seorang profesor matematika di Universitas Katolik Eichstatt-Ingolstadt, Jerman. Pengembangan pertama dimulai pada tahun 1988 untuk sistem operasi Atari ST, kemudian dikembangkan untuk OS/2, Linux, dan Microsoft Windows. Salah satu terobosan terpentingnya adalah integrasi mulus dengan sistem aljabar komputer open-source Maxima, bahasa pemrograman Python, dan mesin rendering 3D fotorealistik POV-Ray.


Kegunaan Utama:


Sangat ideal untuk pengajaran matematika perguruan tinggi maupun riset karena menggabungkan perhitungan numerik berpresisi tinggi, manipulasi simbolik Maxima (ditandai simbol `&amp;`), penulisan rumus LaTeX langsung di dalam catatan, serta pembuatan grafik 2D dan 3D yang sangat kaya fitur.


*** Demonstrasi Integrasi Numerik dan Simbolik di EMT


Berikut adalah contoh bagaimana EMT menggabungkan komputasi simbolik (Maxima) dan komputasi numerik dalam satu lingkungan yang sama:


\>expr &= x^3 \* exp(-x);

\>deriv &= diff(expr, x); $deriv


$$3\,x^2\,e^ {- x }-x^3\,e^ {- x }$$\>integ &= integrate(expr, x, 0, inf); $integ


$$6$$\>romberg("x^3\*exp(-x)", 0, 50)


    5.99999999999

## 3.6. Photomath

* 
Alamat Web (URL) : https://photomath.com/

* 
Kategori Lisensi : Gratis (Freeware / Tersedia langganan Plus)

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : vv


- Analisis Numerik : v


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Photomath adalah aplikasi pendidikan seluler yang menggunakan kamera ponsel pintar untuk mengenali dan menyelesaikan persamaan matematika secara instan.


Sejarah Perkembangan:


Dikembangkan oleh perusahaan teknologi asal Kroasia, Microblink (yang didirikan oleh Damir Sabol), dan diluncurkan pada tahun 2014 di London. Photomath menggunakan teknologi Optical Character Recognition (OCR) khusus untuk tulisan matematika (baik cetakan buku maupun tulisan tangan). Pada tahun 2023, Photomath resmi diakuisisi oleh Google.


Kegunaan Utama:


Memindai soal aritmetika, pecahan, aljabar linear, persamaan kuadrat, logaritma, trigonometri, dan kalkulus dasar, lalu menyajikan penjelasan langkah demi langkah yang mudah dipahami siswa.


## 3.7. JASP (Jeffreys's Amazing Statistics Program)

* 
Alamat Web (URL) : https://jasp-stats.org/

* 
Kategori Lisensi : Gratis (Freeware &amp; Open Source)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vvv


- Statistika Bayesian : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


JASP adalah program statistika gratis dengan antarmuka grafis modern yang dirancang sebagai alternatif bebas biaya bagi SPSS.


Sejarah Perkembangan:


Dikembangkan oleh tim peneliti dan pengembang yang dipimpin oleh Prof. Eric-Jan Wagenmakers di Universitas Amsterdam, Belanda, sejak tahun 2013. Nama JASP merupakan penghormatan kepada Sir Harold Jeffreys, pelopor statistika Bayesian modern. Di balik layar, JASP menggunakan bahasa R untuk melakukan semua perhitungan statistiknya.


Kegunaan Utama:


Menyediakan analisis statistik klasik (Frequentist) dan statistik Bayesian secara berdampingan dengan tampilan tabel berstandar APA (American Psychological Association) yang langsung siap disalin ke dalam karya ilmiah.


## 3.8.jamovi

* 
Alamat Web (URL) : https://www.jamovi.org/

* 
Kategori Lisensi : Gratis (Freeware &amp; Open Source)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


jamovi adalah spreadsheet statistika gratis generasi ketiga yang dibangun di atas bahasa pemrograman statistik R.


Sejarah Perkembangan:


Didirikan pada tahun 2016 oleh Jonathon Love, Damian Dropmann, dan Ravi Selker (yang sebelumnya merupakan pengembang utama di proyek JASP) di Australia dan Jerman. Tujuannya adalah menciptakan jembatan antara kemudahan antarmuka spreadsheet seperti SPSS dengan kekuatan sintaks bahasa R.


Kegunaan Utama:


Sangat populer dalam pengajaran statistika di universitas karena setiap klik menu secara otomatis menghasilkan sintaks kode R di latar belakang, sehingga mahasiswa dapat belajar statistika secara visual sekaligus memahami pemrograman R secara bertahap.


## 3.9. GAP (Groups, Algorithms, Programming)

* 
Alamat Web (URL) : https://www.gap-system.org/

* 
Kategori Lisensi : Gratis (Freeware / Open Source GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv (Aljabar Abstrak)


- Analisis Numerik : -


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : v


- Teori Grup &amp; Diskrit : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


GAP adalah sistem khusus untuk aljabar diskrit komputasional, dengan penekanan utama pada Teori Grup Komputasional (Computational Group Theory).


Sejarah Perkembangan:


Pengembangan GAP dimulai pada tahun 1986 di RWTH Aachen University, Jerman, di bawah pimpinan Prof. Joachim Neubuser. Pada tahun 1997, koordinasi pengembangan berpindah ke University of St Andrews di Skotlandia, dan kini dikelola secara kolaboratif oleh berbagai pusat riset matematika di Jerman, Skotlandia, dan Amerika Serikat.


Kegunaan Utama:


Digunakan oleh para matematikawan peneliti untuk mempelajari struktur grup, gelanggang (ring), aljabar Lie, teori representasi, teori pengkodean (coding theory), dan kriptografi aljabar.


==============================================================================
* BAB IV: SOFTWARE OPEN SOURCE (SUMBER TERBUKA)
==============================================================================


Software Open Source adalah perangkat lunak yang kode sumbernya tersedia secara terbuka bagi siapa saja untuk dipelajari, dimodifikasi, ditingkatkan, dan didistribusikan ulang di bawah lisensi bebas seperti GNU General Public License (GPL), BSD, atau MIT.


## 4.1. GNU Octave

* 
Alamat Web (URL) : https://www.gnu.org/software/octave/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : v (Melalui paket Symbolic)


- Analisis Numerik : vvv


- Statistika       : v


- Geometri         : -


- Optimisasi       : vv


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


GNU Octave adalah bahasa pemrograman tingkat tinggi yang terutama ditujukan untuk komputasi numerik dan dirancang agar sebagian besar kompatibel dengan sintaks MATLAB.


Sejarah Perkembangan:


Proyek Octave dimulai sekitar tahun 1988 sebagai perangkat lunak pendamping untuk buku teks desain reaktor kimia yang ditulis oleh James B. Rawlings (University of Wisconsin-Madison) dan John G. Ekerdt (University of Texas). Pada tahun 1992, John W. Eaton mengambil alih pengembangan penuh dan merilisnya sebagai bagian dari proyek GNU di bawah Free Software Foundation. Nama "Octave" diambil dari nama Octave Levenspiel, seorang profesor teknik kimia yang terkenal dengan kemampuannya melakukan perhitungan estimasi cepat ("back-of-the-envelope calculations").


Kegunaan Utama:


- Memecahkan masalah aljabar linear numerik secara efisien menggunakan pustaka standar industri seperti LAPACK dan BLAS.


- Menemukan akar persamaan non-linear, mengintegrasikan fungsi biasa, dan memanipulasi polinomial.


- Mengintegrasikan persamaan diferensial biasa (ODE) dan persamaan diferensial-aljabar (DAE).


- Menjalankan skrip dan fungsi buatan pengguna yang kompatibel dengan MATLAB tanpa memerlukan biaya lisensi komersial, serta dapat diperluas dengan modul bahasa C++, C, dan Fortran.


## 4.2. Scilab

* 
Alamat Web (URL) : https://www.scilab.org/

* 
Kategori Lisensi : Open Source (CeCILL / GNU GPL kompatibel)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : vvv


- Statistika       : v


- Geometri         : -


- Optimisasi       : vv


- Pendidikan       : vv


- Simulasi Dinamis : vvv (Melalui Xcos)


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Scilab adalah perangkat lunak komputasi numerik lintas platform yang menyediakan lingkungan komputasi canggih untuk aplikasi teknik dan ilmiah.


Sejarah Perkembangan:


Scilab dikembangkan sejak tahun 1990 oleh para peneliti di INRIA (Institut National de Recherche en Informatique et en Automatique) dan ENPC di Prancis. Pada tahun 2003, Konsorsium Scilab dibentuk untuk mengawal pengembangannya, dan sejak tahun 2012 hingga sekarang dikelola oleh Scilab Enterprises / Dassault Systemes.


Kegunaan Utama:


Mirip dengan MATLAB, Scilab unggul dalam pemrosesan sinyal, analisis statistik, optimisasi numerik, dan memiliki modul simulasi sistem dinamis grafis bernama Xcos (yang merupakan alternatif open-source untuk Simulink).


## 4.3. Maxima (dan wxMaxima)

* 
Alamat Web (URL) : https://maxima.sourceforge.io/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Menguasai (Digunakan di dalam EMT)


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv


- Analisis Numerik : v


- Statistika       : v


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Maxima adalah sistem aljabar komputer (Computer Algebra System) lengkap yang ditulis dalam bahasa pemrograman Common Lisp untuk manipulasi ekspresi simbolik dan numerik.


Sejarah Perkembangan:


Maxima merupakan keturunan langsung dari proyek legendaris Macsyma yang dikembangkan di Massachusetts Institute of Technology (MIT) antara tahun 1968 hingga 1982 dengan dukungan Departemen Energi AS. Prof. William Schelter dari University of Texas at Austin memelihara kode sumber versi Departemen Energi tersebut dari tahun 1982 hingga memperoleh izin resmi untuk merilisnya sebagai perangkat lunak bebas (open source) di bawah lisensi GPL pada tahun 1998. Antarmuka grafisnya yang paling populer saat ini adalah wxMaxima.


Kegunaan Utama:


Melakukan diferensiasi dan integrasi simbolik, ekspansi deret Taylor, transformasi Laplace, penyelesaian persamaan diferensial biasa secara analitik, manipulasi matriks simbolik, serta menjadi mesin CAS utama di balik Euler Math Toolbox (EMT) dan SageMath.


## 4.4. SageMath

* 
Alamat Web (URL) : https://www.sagemath.org/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv


- Analisis Numerik : vvv


- Statistika       : vv


- Geometri         : vv


- Optimisasi       : vv


- Pendidikan       : vv


- Riset Matematika : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


SageMath (sebelumnya bernama SAGE: System for Algebra and Geometry Experimentation) adalah sistem perangkat lunak matematika open-source raksasa yang mengintegrasikan hampir 100 paket matematika open-source ke dalam satu antarmuka berbasis bahasa Python.


Sejarah Perkembangan:


SageMath diciptakan oleh William Stein, seorang profesor matematika di Universitas Washington (sebelumnya di Universitas Harvard), dan dirilis pertama kali pada tanggal 24 Februari 2005. Filosofi di balik SageMath adalah "membangun mobil daripada menciptakan kembali roda", yakni menyatukan Maxima, GAP, SymPy, NumPy, SciPy, R, Pari/GP, dan Singular agar dapat bekerja sama secara mulus melalui notebook Jupyter.


Kegunaan Utama:


Menjadi alternatif open-source paling komprehensif bagi Magma, Maple, Mathematica, dan MATLAB untuk penelitian aljabar, geometri aljabar, teori bilangan, kriptografi, kombinatorika, dan kalkulus tingkat lanjut.


## 4.5. Bahasa Pemrograman R (dan RStudio)

* 
Alamat Web (URL) : https://www.r-project.org/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : vv


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : vv


- Pendidikan       : vv


- Ilmu Data (Data Science) : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


R adalah bahasa pemrograman dan lingkungan perangkat lunak bebas untuk komputasi statistika dan grafik data.


Sejarah Perkembangan:


R diciptakan oleh Ross Ihaka dan Robert Gentleman di Departemen Statistika Universitas Auckland, Selandia Baru, sebagai implementasi sumber terbuka dari bahasa pemrograman S (yang dikembangkan oleh John Chambers di Bell Labs). Proyek ini dimulai pada tahun 1992, versi beta pertama dirilis pada tahun 1995, dan versi stabil 1.0.0 dirilis pada tanggal 29 Februari 2000. Kini R didukung oleh ribuan paket di CRAN (Comprehensive R Archive Network) serta IDE populer RStudio (Posit).


Kegunaan Utama:


Menjadi standar emas global dalam riset statistika, bioinformatika, ilmu data (Data Science), visualisasi data tingkat lanjut (melalui paket ggplot2), pembelajaran mesin, dan analisis big data.


## 4.6. Python (Ekosistem NumPy, SciPy, SymPy, Matplotlib)

* 
Alamat Web (URL) : https://www.python.org/ &amp; https://scipy.org/

* 
Kategori Lisensi : Open Source (PSF / BSD License)

* 
Pengalaman       : Sudah menguasai


Pemetaan Kegunaan:


- CAS (Simbolik)   : vv (Melalui SymPy)


- Analisis Numerik : vvv (Melalui NumPy &amp; SciPy)


- Statistika       : vvv (Melalui Pandas &amp; Statsmodels)


- Geometri         : v


- Optimisasi       : vv (Melalui SciPy.optimize &amp; PuLP)


- Pendidikan       : vv


- Kecerdasan Buatan: vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Python adalah bahasa pemrograman tujuan umum yang telah berkembang menjadi platform utama untuk komputasi ilmiah dan matematika modern melalui ekosistem pustaka ilmiahnya.


Sejarah Perkembangan:


Bahasa Python diciptakan oleh Guido van Rossum di Belanda pada akhir tahun 1980-an dan dirilis pada tahun 1991. Transformasi Python menjadi kekuatan komputasi matematika dimulai dengan lahirnya Numeric pada tahun 1995 oleh Jim Hugunin, yang kemudian disatukan dan disempurnakan menjadi NumPy pada tahun 2005 oleh Travis Oliphant. Disusul oleh SciPy (Eric Jones, Travis Oliphant, Pearu Peterson), Matplotlib (John D. Hunter, 2003), dan SymPy (Ondrej Certik, 2007).


Kegunaan Utama:


Digunakan di hampir semua disiplin ilmu untuk aljabar linear numerik, integrasi dan persamaan diferensial, aljabar simbolik, simulasi fisika, visualisasi data interaktif, serta menjadi bahasa utama dalam kecerdasan buatan (AI) dan pembelajaran mendalam (Deep Learning).


## 4.7. Julia

* 
Alamat Web (URL) : https://julialang.org/

* 
Kategori Lisensi : Open Source (MIT License)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : v (Melalui Symbolics.jl)


- Analisis Numerik : vvv


- Statistika       : vv


- Geometri         : -


- Optimisasi       : vvv (Melalui JuMP.jl)


- Pendidikan       : v


- Komputasi Kinerja Tinggi : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Julia adalah bahasa pemrograman dinamis tingkat tinggi yang dirancang khusus untuk memenuhi kebutuhan komputasi numerik dan ilmu komputasi berkinerja tinggi (high-performance computing).


Sejarah Perkembangan:


Pengembangan Julia dimulai pada tahun 2009 oleh empat orang peneliti: Jeff Bezanson, Stefan Karpinski, Viral B. Shah, dan Alan Edelman di MIT. Bahasa ini resmi diperkenalkan ke publik pada tahun 2012 dengan tujuan memecahkan "masalah dua bahasa" (two-language problem), yakni memberikan kemudahan penulisan kode seperti Python/MATLAB namun memiliki kecepatan eksekusi setara bahasa C atau Fortran berkat kompilasi Just-In-Time (JIT) berbasis LLVM.


Kegunaan Utama:


Pemodelan iklim, simulasi astrofisika, pemodelan farmakometrik, optimisasi skala besar (dengan JuMP), dan persamaan diferensial ilmiah (DifferentialEquations.jl).


## 4.8. FreeMat

* 
Alamat Web (URL) : http://freemat.sourceforge.net/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : vv


- Statistika       : v


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


FreeMat adalah lingkungan rekayasa dan pembuatan prototipe ilmiah bebas yang mirip dengan perangkat lunak komersial seperti MATLAB dan IDL.


Sejarah Perkembangan:


Dikembangkan oleh Samit Basu sejak awal tahun 2000-an sebagai proyek open-source ringan yang menawarkan kompatibilitas sintaks MATLAB dan dukungan pemanggilan langsung kode eksternal berbahasa C, C++, dan Fortran tanpa memerlukan pembungkus (wrapper) yang rumit.


Kegunaan Utama:


Komputasi matriks dasar, pemrosesan sinyal digital, visualisasi grafik 2D dan 3D, serta pembelajaran pemrograman numerik di laboratorium komputer sekolah atau kampus dengan spesifikasi komputer rendah.


## 4.9. C.a.R. (Compass and Ruler / Z.u.L.)

* 
Alamat Web (URL) : http://car.rene-grothmann.de/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : -


- Geometri         : vvv


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


C.a.R. (singkatan dari "Compass and Ruler", atau dalam bahasa Jerman "Zirkel und Lineal" / Z.u.L.) adalah program geometri dinamis yang ditulis dalam bahasa Java sehingga dapat berjalan di berbagai sistem operasi.


Sejarah Perkembangan:


Diciptakan dan dikembangkan oleh Prof. Dr. Rene Grothmann (pembuat Euler Math Toolbox) pada akhir tahun 1990-an di Universitas Katolik Eichstatt-Ingolstadt, Jerman. Perangkat lunak ini juga dapat dijalankan langsung dari dalam lingkungan Euler Math Toolbox.


Kegunaan Utama:


Melakukan konstruksi geometri Euclides dan non-Euclides (geometri hiperbolik), melacak tempat kedudukan titik (locus), membuat animasi geometri interaktif untuk halaman web, serta melatih penalaran pembuktian geometri siswa.


## 4.10. Dr. Geo

* 
Alamat Web (URL) : http://www.drgeo.eu/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : -


- Geometri         : vvv


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Dr. Geo adalah perangkat lunak geometri interaktif yang dirancang khusus untuk pendidikan matematika tingkat dasar hingga menengah.


Sejarah Perkembangan:


Dikembangkan oleh Hilaire Fernandes di Prancis sejak tahun 1996 (awalnya ditulis dalam C++ menggunakan pustaka GTK+, kemudian ditulis ulang menggunakan bahasa pemrograman Smalltalk / Pharo). Dr. Geo merupakan bagian resmi dari proyek GNU.


Kegunaan Utama:


Memungkinkan siswa mengkonstruksi sketsa geometri interaktif dan memanipulasinya secara langsung, serta mendukung pemrograman skrip geometri menggunakan bahasa Smalltalk untuk melatih berpikir algoritmik.


## 4.11. Kig (KDE Interactive Geometry)

* 
Alamat Web (URL) : https://apps.kde.org/kig/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : -


- Statistika       : -


- Geometri         : vvv


- Optimisasi       : -


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Kig adalah aplikasi pembelajaran geometri interaktif sumber terbuka yang menjadi bagian dari paket pendidikan KDE Education Project pada sistem operasi Linux.


Sejarah Perkembangan:


Dikembangkan oleh Dominique Devriese bersama komunitas pengembang KDE pada awal tahun 2000-an untuk menggantikan program KGeo dengan arsitektur yang lebih modern, mendukung ekspor ke format LaTeX/PSTricks, serta mendukung skrip bahasa Python.


Kegunaan Utama:


Membantu siswa mengeksplorasi geometri bidang, irisan kerucut (konik), transformasi geometri, dan membuat gambar vektor geometri yang tajam untuk disisipkan ke dalam dokumen LaTeX.


## 4.12. KmPlot

* 
Alamat Web (URL) : https://apps.kde.org/kmplot/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vvv


- Grafik Fungsi    : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


KmPlot adalah program pembuat grafik fungsi matematika untuk desktop KDE di sistem operasi berbasis Unix/Linux.


Sejarah Perkembangan:


Dikembangkan oleh Klaus-Dieter Moller dan Matthias Messmer sebagai bagian dari KDE Education Project sejak awal tahun 2000-an.


Kegunaan Utama:


Memplot berbagai jenis fungsi (Kartesius, parametrik, polar, implisit, dan diferensial) secara bersamaan, menghitung turunan pertama dan kedua secara visual, serta mengarsir luas daerah integral di bawah kurva dengan sangat mudah bagi pelajar.


## 4.13. CantLab / Cantor

* 
Alamat Web (URL) : https://apps.kde.org/cantor/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : vv (Sebagai antarmuka)


- Analisis Numerik : vv (Sebagai antarmuka)


- Statistika       : vv (Sebagai antarmuka)


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Cantor adalah aplikasi antarmuka lembar kerja (worksheet) terpadu yang memungkinkan pengguna mengoperasikan berbagai mesin matematika open-source dari satu jendela yang seragam.


Sejarah Perkembangan:


Dikembangkan oleh Alexander Rieder pada tahun 2009 sebagai bagian dari proyek Google Summer of Code untuk komunitas KDE, dan dinamai dari matematikawan pencetus teori himpunan, Georg Cantor.


Kegunaan Utama:


Menyediakan antarmuka notebook yang ramah pengguna untuk menjalankan Maxima, Octave, R, Python, SageMath, Julia, dan Scilab tanpa harus berganti-ganti aplikasi.


## 4.14. Pari/GP

* 
Alamat Web (URL) : https://pari.math.u-bordeaux.fr/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv (Teori Bilangan)


- Analisis Numerik : v


- Statistika       : -


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : v


- Teori Bilangan   : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


PARI/GP adalah sistem aljabar komputer yang dirancang khusus untuk perhitungan cepat dalam teori bilangan (faktorisasi, teori bilangan aljabar, kurva eliptik, bentuk modular).


Sejarah Perkembangan:


Awalnya dikembangkan pada tahun 1985 oleh tim peneliti yang dipimpin oleh Henri Cohen di Universitas Bordeaux, Prancis (dengan nama awal PARI sebagai penghormatan kepada Blaise Pascal dan mesin penghitungnya). Sejak tahun 2000-an, proyek ini dikelola oleh Karim Belabas dan tim pengembang internasional.


Kegunaan Utama:


Riset mendalam di bidang teori bilangan komputasional, aritmetika kurva eliptik, dan pengujian algoritma kriptografi kunci publik.


## 4.15. Giac / Xcas

* 
Alamat Web (URL) : https://www-fourier.ujf-grenoble.fr/~parisse/giac.html

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : vvv


- Analisis Numerik : vv


- Statistika       : v


- Geometri         : vv


- Optimisasi       : v


- Pendidikan       : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Giac/Xcas adalah sistem aljabar komputer bebas dan open-source yang menggabungkan kemampuan CAS, geometri dinamis, spreadsheet, dan pemrograman dalam satu aplikasi.


Sejarah Perkembangan:


Dikembangkan sejak tahun 2000 oleh Bernard Parisse di Universitas Joseph Fourier, Grenoble, Prancis (yang juga mengembangkan perangkat lunak CAS untuk kalkulator HP 49G dan HP Prime). Mesin inti C++-nya bernama Giac, sedangkan antarmuka grafisnya bernama Xcas. Selain itu, mesin Giac juga diadopsi sebagai mesin CAS bawaan di dalam perangkat lunak GeoGebra sejak versi 4.2.


Kegunaan Utama:


Menyelesaikan manipulasi aljabar, kalkulus simbolik, geometri analitik 2D/3D, serta menyediakan mode kompatibilitas sintaks dengan Maple, MuPAD, dan kalkulator TI-89.


## 4.16. PSPP (GNU PSPP)

* 
Alamat Web (URL) : https://www.gnu.org/software/pspp/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Sudah tahu tetapi belum pernah menggunakan


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : -


- Pendidikan       : vv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


GNU PSPP adalah program open-source untuk analisis statistik data sampel yang dirancang sebagai pengganti bebas biaya bagi perangkat lunak berpemilik IBM SPSS.


Sejarah Perkembangan:


Proyek PSPP dimulai pada akhir tahun 1990-an oleh Ben Pfaff sebagai bagian dari proyek GNU. Nama PSPP sengaja dipilih sebagai kebalikan huruf dari SPSS untuk menunjukkan perannya sebagai alternatif perangkat lunak bebas yang kompatibel dengan format file `.sav` dan sintaks perintah SPSS.


Kegunaan Utama:


Statistik deskriptif, uji-t, ANOVA, regresi linear, analisis reliabilitas (Cronbach's alpha), dan uji non-parametrik bagi mahasiswa, dosen, dan peneliti yang membutuhkan alat analisis statistik tanpa biaya lisensi.


## 4.17. Gretl (Gnu Regression, Econometrics and Time-series Library)

* 
Alamat Web (URL) : https://gretl.sourceforge.net/

* 
Kategori Lisensi : Open Source (GNU GPL)

* 
Pengalaman       : Baru tahu


Pemetaan Kegunaan:


- CAS (Simbolik)   : -


- Analisis Numerik : v


- Statistika       : vvv


- Geometri         : -


- Optimisasi       : v


- Pendidikan       : vv


- Ekonometrika     : vvv


*** Penjelasan Singkat, Pembuat, dan Sejarah Perkembangan


Gretl adalah paket perangkat lunak lintas platform untuk analisis ekonometrika yang ditulis dalam bahasa pemrograman C.


Sejarah Perkembangan:


Dikembangkan oleh Allin Cottrell (profesor ekonomi di Wake Forest University, AS) dan Riccardo "Jack" Lucchetti (Universitas Politeknik Marche, Italia) sejak tahun 2000. Gretl dibangun di atas fondasi pustaka ESL (Econometrics Software Library) karya Ramu Ramanathan.


Kegunaan Utama:


Menjadi alternatif open-source yang sangat ringan dan akurat bagi EViews dan Stata dalam pembelajaran dan penelitian ekonometrika, mendukung metode kuadrat terkecil (OLS), Maximum Likelihood, GMM, model ARIMA, GARCH, dan kointegrasi.


==============================================================================
* BAB V: RINGKASAN PERBANDINGAN DAN REKOMENDASI PEMILIHAN SOFTWARE
==============================================================================


Berdasarkan ulasan 45 perangkat lunak matematika dan pendidikan matematika di atas, pemilihan perangkat lunak yang tepat bergantung pada tujuan penggunaan, tingkat pendidikan, serta ketersediaan anggaran:


1. Untuk Pembelajaran Matematika Sekolah (SD, SMP, SMA):


   GeoGebra (Gratis) dan Desmos (Gratis) merupakan pilihan terbaik karena antarmukanya yang visual, interaktif, dan mendukung eksplorasi konsep geometri serta fungsi secara dinamis. Graphmatica (Shareware) sangat cocok untuk latihan menggambar grafik fungsi dan kalkulus dasar secara cepat pada komputer dengan spesifikasi rendah.


2. Untuk Perkuliahan Matematika &amp; Komputasi Terpadu (Aljabar, Kalkulus, Numerik):


   Euler Math Toolbox (Gratis/Open Source) memberikan keseimbangan luar biasa antara komputasi numerik matriks, manipulasi simbolik Maxima, penulisan catatan ilmiah LaTeX, serta visualisasi 2D/3D. Untuk skala riset yang lebih luas, SageMath dan Python (SymPy/NumPy) menjadi standar terbuka yang sangat kuat.


3. Untuk Rekayasa Teknik, Simulasi Industri, dan Komputasi Numerik Berat:


   MATLAB (Komersial) adalah standar industri utama, sedangkan GNU Octave dan Scilab (Open Source) menawarkan alternatif bebas biaya yang sangat handal dengan kompatibilitas sintaks yang tinggi.


4. Untuk Statistika, Analisis Data Penelitian, dan Ekonometrika:


   SPSS, Minitab, Stata, dan EViews mendominasi lingkungan komersial dengan kemudahan menu klik. Di sisi open-source, Bahasa R, JASP, jamovi, PSPP, dan Gretl menyediakan kemampuan analisis statistik yang setara bahkan lebih fleksibel untuk riset modern.


*** Visualisasi Perbandingan Jumlah Software per Kategori Lisensi


Sebagai penutup catatan ini, berikut adalah grafik batang di EMT yang memvisualisasikan distribusi jumlah software yang telah dibahas berdasarkan empat kategori lisensi utamanya:


\>kategori = ["Komersial", "Shareware", "Freeware", "Open Source"];

\>jumlah = [14, 7, 9, 17];

\>columnsplot(jumlah, kategori, color=blue); title("Distribusi Software Matematika Berdasarkan Kategori Lisensi"):


![images/Tugas%201%20minggu%201-2-004.png](images/Tugas%201%20minggu%201-2-004.png)

