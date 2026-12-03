# EMT untuk Statistika
Dalam notebook ini, kita mendemonstrasikan plot statistik utama, uji statistik, dan distribusi di
Euler.


Mari kita mulai dengan beberapa statistika deskriptif. Ini bukan pengantar statistika. Jadi
Anda mungkin memerlukan beberapa pengetahuan dasar untuk memahami detailnya.


Asumsikan pengukuran berikut. Kita ingin menghitung nilai rata-rata (mean) dan simpangan baku
(standar deviasi) yang terukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat memplot diagram kotak-garis (box-and-whiskers plot) untuk data tersebut. Dalam kasus kita,
tidak ada pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/Tugas%207%20minggu%2013-14-001.png](images/Tugas%207%20minggu%2013-14-001.png)

Kita menghitung probabilitas bahwa suatu nilai lebih besar dari 1005,
dengan mengasumsikan nilai yang diukur berasal dari distribusi normal.


Semua fungsi untuk distribusi di Euler diakhiri dengan ...dis dan
menghitung fungsi distribusi probabilitas kumulatif (CPF).


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt. %image% EMT4Statistika-002.png  $$$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$Kita mencetak hasilnya dalam % dengan ketelitian 2 digit menggunakan
fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita asumsikan jumlah pria berikut dalam rentang ukuran yang diberikan.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot dari distribusi tersebut.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/Tugas%207%20minggu%2013-14-004.png](images/Tugas%207%20minggu%2013-14-004.png)

Kita dapat memasukkan data mentah tersebut ke dalam sebuah tabel.


Tabel adalah metode untuk menyimpan data statistik. Tabel kita harus
berisi tiga kolom: Batas awal rentang, batas akhir rentang, dan jumlah pria dalam
rentang tersebut.


Tabel dapat dicetak dengan judul kolom (header). Kita menggunakan vektor string untuk mengatur
judul kolomnya.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari ukuran tersebut, kita perlu menghitung titik tengah
dari rentang tersebut. Kita dapat menggunakan dua kolom pertama dari tabel kita untuk ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable" digunakan untuk menulis
tabel, dengan opsi "labc" untuk menentukan judul kolom.


\>(T[,1]+T[,2])/2 // titik tengah setiap interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun lebih mudah jika melipat (fold) rentang tersebut dengan vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan dari sampel dengan frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke plot batang di atas. Rumus untuk
distribusi normal dengan rata-rata m dan simpangan baku d adalah:


%image% EMT4Statistika-004.png
// latex: y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.


Karena nilainya berada di antara 0 dan 1, untuk memplotnya pada plot batang, nilainya harus dikalikan dengan
4 kali jumlah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/Tugas%207%20minggu%2013-14-005.png](images/Tugas%207%20minggu%2013-14-005.png)

# Tabel

Di direktori notebook ini Anda akan menemukan sebuah file berisi tabel. Data tersebut mewakili hasil
sebuah survei. Berikut adalah empat baris pertama dari file tersebut. Data ini berasal dari buku
daring berbahasa Jerman "Einführung in die Statistik mit R" oleh A. Handl.


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut berisi 7 kolom angka atau token (string). Kita ingin membaca tabel dari
file tersebut. Pertama, kita menggunakan terjemahan kita sendiri untuk token-token tersebut.


Untuk ini, kita mendefinisikan himpunan token. Fungsi strtokens() mengambil vektor string token
dari string yang diberikan.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan ini.


Argumen tok2, tok4, dll. adalah terjemahan dari kolom-kolom tabel. Argumen ini
tidak ada dalam daftar parameter readtable(), sehingga Anda perlu memberikannya dengan ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetaknya, kita perlu menentukan himpunan token yang sama. Kita hanya mencetak empat baris pertama (atau sepuluh baris pertama sesuai kode).


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Titik "." mewakili nilai yang tidak tersedia (not available).


Jika kita tidak ingin menentukan token untuk terjemahan terlebih dahulu,
kita hanya perlu menentukan kolom mana yang berisi token dan bukan
angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan satu set token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel tersebut berisi entri dari file dengan token yang telah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (Tidak Tersedia), dan menjadi NAN (not a number) di
dalam tabel. Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut adalah isi tabel dengan angka yang belum diterjemahkan.


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Untuk kemudahan, Anda dapat memasukkan output dari readtable() ke dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom token yang sama dan token yang dibaca dari file, kita dapat mencetak tabel tersebut. Kita dapat
menentukan ctok, tok, dll. atau menggunakan list Table.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai kolom dari tabel, melewati setiap baris dengan nilai NAN
("." dalam file), beserta indeks kolom yang berisi nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakan ini untuk mengekstrak kolom dari tabel untuk membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja, kita perlu mengekstrak tabel itu sendiri dari list Table dalam kasus ini.


\>MT=Table[1];


Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai rata-rata dari suatu kolom atau nilai
statistik lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen-elemen dalam sebuah vektor beserta jumlah kemunculannya. Kita menerapkannya
pada nilai "m" dan "f" di kolom kedua tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya dalam sebuah tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() mengembalikan tabel baru dengan nilai-nilai dalam satu kolom yang dipilih dari
vektor indeks. Pertama kita mencari indeks dari dua nilai kita di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris tabel yang memiliki salah satu nilai di v pada kolom ke-5 mereka.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel, dengan nilai yang telah diekstrak dan diurutkan pada kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel. Jadi kita mengekstrak kolom 2 dan
4 lalu mengurutkan tabelnya.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat menghubungkan jumlah kemunculan dalam dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam sebuah file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca tabel tersebut dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan menghapus file tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, ada metode yang sangat mudah untuk memplot distribusi data eksperimen.


\>p=normal(1,1000); //1000 sampel acak berdistribusi normal p

\>plot2d(p,distribution=20,style="\\/"); // memplot sampel acak p

\>plot2d("qnormal(x,0,1)",add=1): // menambahkan plot distribusi normal standar


![images/Tugas%207%20minggu%2013-14-006.png](images/Tugas%207%20minggu%2013-14-006.png)

Perhatikan perbedaan antara plot batang (sampel) dan kurva normal (distribusi
sebenarnya). Masukkan kembali ketiga perintah tersebut untuk melihat hasil pengambilan sampel lainnya.


Berikut adalah perbandingan dari 10 simulasi terhadap 1000 nilai berdistribusi normal menggunakan yang disebut box
plot (diagram kotak). Plot ini menunjukkan median, kuartil 25% dan 75%, nilai minimum dan maksimum,
serta pencilan (outlier).


\>p=normal(10,1000); boxplot(p):


![images/Tugas%207%20minggu%2013-14-007.png](images/Tugas%207%20minggu%2013-14-007.png)

Untuk menghasilkan bilangan bulat acak, Euler memiliki intrandom. Mari kita simulasikan lemparan dadu dan memplot
distribusinya.


Kita menggunakan fungsi getmultiplicities(v,x), yang menghitung seberapa sering elemen-elemen v muncul di
x. Kemudian kita memplot hasilnya menggunakan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/Tugas%207%20minggu%2013-14-008.png](images/Tugas%207%20minggu%2013-14-008.png)

Sementara intrandom(n,m,k) mengembalikan bilangan bulat yang terdistribusi seragam dari 1 hingga k, dimungkinkan untuk
menggunakan distribusi bilangan bulat lainnya yang diberikan dengan randpint().


Pada contoh berikut, probabilitas untuk 1, 2, 3 masing-masing adalah 0.4, 0.1, 0.5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak distribusi.
Silakan lihat di referensi.


Misalnya, kita mencoba distribusi eksponensial. Variabel acak kontinu
X dikatakan memiliki distribusi eksponensial, jika PDF-nya diberikan
oleh


 latex: f_X(x)=\lambda e^{-\lambda x},\quad x&gt;0,\quad \lambda&gt;0,
%image% EMT4Statistika-009.png 


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$ dengan parameter  

$$\lambda=\frac{1}{\mu},\quad \mu \text{ is the mean, and denoted by } X \sim \text{Exponential}(\lambda). %image% EMT4Statistika-010.png latex: \lambda=\frac{1}{\mu},\quad \mu \text{ is the mean, and denoted by } X \sim \text{Exponential}(\lambda).$$\>plot2d(randexponential(1,1000,2),\>distribution):


![images/Tugas%207%20minggu%2013-14-011.png](images/Tugas%207%20minggu%2013-14-011.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan inversnya.


\>plot2d("normaldis",-4,4): 


![images/Tugas%207%20minggu%2013-14-012.png](images/Tugas%207%20minggu%2013-14-012.png)

Berikut adalah salah satu cara untuk memplot kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/Tugas%207%20minggu%2013-14-013.png](images/Tugas%207%20minggu%2013-14-013.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt. %image% EMT4Statistika-014.png  $$$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$ Probabilitas berada di area hijau adalah sebagai berikut.  

\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Ini dapat dihitung secara numerik dengan integral berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx. %image% EMT4Statistika-015.png $$$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang memiliki rata-rata dan
simpangan yang sama. Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qdis() adalah kepadatan (densitas) dari distribusi chi-square. Seperti biasa, Euler memetakan
vektor ke fungsi ini. Dengan demikian kita mendapatkan plot dari semua distribusi chi-square dengan derajat 5
hingga 30 dengan mudah melalui cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/Tugas%207%20minggu%2013-14-018.png](images/Tugas%207%20minggu%2013-14-018.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa chidis() dengan sebuah
integral.


Penamaannya diupayakan agar konsisten. Misalnya,


* 
distribusi chi-square adalah chidis(),
*  - fungsi inversnya adalah invchidis(),
*  - kepadatannya (densitas) adalah qchidis().


Komplemen dari distribusi (ekor atas / upper tail) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskrit

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat menggunakan metode berikut.


Pertama kita mengatur fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya adalah bahwa dengan probabilitas wd[i+1]-wd[i] kita menghasilkan nilai acak i.


Ini hampir merupakan distribusi seragam. Mari kita definisikan generator bilangan acak untuk ini. Fungsi
find(v,x) mencari nilai x di dalam vektor v. Ini juga berfungsi untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahannya sangat tipis sehingga kita hanya melihatnya dengan iterasi yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/Tugas%207%20minggu%2013-14-019.png](images/Tugas%207%20minggu%2013-14-019.png)

Berikut adalah fungsi sederhana untuk memeriksa distribusi seragam dari nilai 1...K dalam v. Kita
menerima hasilnya, jika untuk semua frekuensi berlaku


%image% EMT4Statistika-018.png
// latex: \left|f_i-\frac{1}{K}\right| &lt; \frac{\delta}{\sqrt{n}}.


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Benar saja, fungsi tersebut menolak distribusi seragam (pada dadu yang tidak seimbang tadi).


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima generator acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada binomialsum() (atau bindis), yang mengembalikan
probabilitas i atau kurang keberhasilan dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta digunakan untuk menghitung interval kepercayaan Clopper-Pearson untuk
parameter p. Tingkat defaultnya adalah alpha.


Arti dari interval ini adalah bahwa jika p berada di luar interval, hasil pengamatan 410
dalam 1000 adalah hal yang jarang terjadi.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut adalah cara langsung untuk mendapatkan hasil di atas. Namun untuk n yang besar, penjumlahan
langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Ngomong-ngomong, invbinsum() (atau invbindis) menghitung invers dari binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, kita asumsikan 5 kartu yang tersisa (dari 52) berada di dua tangan (26 kartu). Mari kita hitung
probabilitas distribusi yang lebih buruk dari 3:2 (misalnya 0:5, 1:4, 4:1, atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Ada juga simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 
              373           109           518 

# Memplot Data

Untuk memplot data, kita mencoba hasil pemilu Jerman sejak tahun 1990, yang diukur dalam jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk partai-partainya, kita menggunakan string nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama kita ekstrak kolom-kolom yang diperlukan. Kolom 3 hingga 7 adalah kursi masing-masing partai, dan kolom
2 adalah jumlah total kursi. Kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita mencetak statistik dalam bentuk tabel. Kita menggunakan nama partai sebagai judul kolom, dan tahun
sebagai judul baris. Lebar default untuk kolom adalah wc=10, tetapi kita lebih memilih output yang lebih
padat. Kolom akan diperlebar untuk label kolom jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengekstrak jumlah persentase dari dua partai besar
yang menunjukkan bahwa partai-partai kecil telah mendapatkan pijakan di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada juga plot statistik sederhana. Kita menggunakannya untuk menampilkan garis dan titik secara bersamaan.
Alternatifnya adalah memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/Tugas%207%20minggu%2013-14-020.png](images/Tugas%207%20minggu%2013-14-020.png)

Menentukan beberapa warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilu 2009 dan perubahannya ke dalam satu plot menggunakan figure.
Kita dapat menambahkan vektor kolom ke setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/Tugas%207%20minggu%2013-14-021.png](images/Tugas%207%20minggu%2013-14-021.png)

Plot data menggabungkan baris-baris data statistik dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/Tugas%207%20minggu%2013-14-022.png](images/Tugas%207%20minggu%2013-14-022.png)

Plot kolom 3D menampilkan baris data statistik dalam bentuk kolom. Kita memberikan label untuk
baris dan kolom. angle adalah sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/Tugas%207%20minggu%2013-14-023.png](images/Tugas%207%20minggu%2013-14-023.png)

Representasi lainnya adalah plot mosaik. Perhatikan bahwa kolom plot mewakili
kolom matriks di sini. Karena panjangnya label CDU/CSU, kita menggunakan jendela yang lebih kecil
dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/Tugas%207%20minggu%2013-14-024.png](images/Tugas%207%20minggu%2013-14-024.png)

Kita juga dapat membuat diagram lingkaran (pie chart). Karena hitam dan kuning membentuk koalisi, kita menyusun ulang elemen-elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/Tugas%207%20minggu%2013-14-025.png](images/Tugas%207%20minggu%2013-14-025.png)

Berikut adalah jenis plot lainnya.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/Tugas%207%20minggu%2013-14-026.png](images/Tugas%207%20minggu%2013-14-026.png)

Beberapa plot di plot2d bagus untuk statistika. Berikut adalah plot impuls dari data acak yang terdistribusi
seragam di [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/Tugas%207%20minggu%2013-14-027.png](images/Tugas%207%20minggu%2013-14-027.png)

Namun untuk data yang terdistribusi eksponensial, kita mungkin memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/Tugas%207%20minggu%2013-14-028.png](images/Tugas%207%20minggu%2013-14-028.png)

Fungsi columnsplot() lebih mudah digunakan, karena hanya membutuhkan vektor nilai. Selain itu,
ia dapat mengatur labelnya menjadi apa pun yang kita inginkan, seperti yang sudah kita demonstrasikan dalam tutorial ini.


Berikut adalah aplikasi lain, di mana kita menghitung karakter dalam sebuah kalimat dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/Tugas%207%20minggu%2013-14-029.png](images/Tugas%207%20minggu%2013-14-029.png)

Dimungkinkan juga untuk mengatur sumbu secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/Tugas%207%20minggu%2013-14-030.png](images/Tugas%207%20minggu%2013-14-030.png)

Berikut adalah cara untuk memplot frekuensi angka dalam sebuah vektor.


Kita membuat vektor bilangan bulat acak 1 hingga 10 (tertulis 1 hingga 6 di komentar asli).


\>v:=intrandom(1,10,10)


    [8,  4,  1,  8,  5,  10,  2,  10,  2,  5]

Kemudian mengekstrak angka-angka unik dalam v.


\>vu:=unique(v)


    [1,  2,  4,  5,  8,  10]

Dan memplot frekuensinya dalam plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/Tugas%207%20minggu%2013-14-031.png](images/Tugas%207%20minggu%2013-14-031.png)

Kita ingin mendemonstrasikan fungsi untuk distribusi empiris dari nilai-nilai.


\>x=normal(1,20);


Fungsi empdist(x,vs) membutuhkan array nilai yang sudah terurut. Jadi kita harus mengurutkan x sebelum dapat
menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan beberapa batang densitas ke dalam satu plot. Alih-alih plot
batang untuk distribusi, kali ini kita menggunakan plot gigi gergaji (sawtooth plot).


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/Tugas%207%20minggu%2013-14-032.png](images/Tugas%207%20minggu%2013-14-032.png)

Plot pencar (scatter plot) mudah dibuat di Euler dengan plot titik biasa. Grafik
berikut menunjukkan bahwa X dan X+Y jelas berkorelasi
positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/Tugas%207%20minggu%2013-14-033.png](images/Tugas%207%20minggu%2013-14-033.png)

Sering kali, kita ingin membandingkan dua sampel dari distribusi yang berbeda. Ini dapat dilakukan dengan
quantile-quantile-plot (plot Q-Q).


Sebagai pengujian, kita mencoba distribusi student-t dan distribusi normal (tertulis eksponensial di komentar asli).


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/Tugas%207%20minggu%2013-14-034.png](images/Tugas%207%20minggu%2013-14-034.png)

Plot tersebut dengan jelas menunjukkan bahwa nilai yang terdistribusi normal cenderung lebih kecil di ujung-ujung
ekstrem.


Jika kita memiliki dua distribusi dengan ukuran berbeda, kita dapat memperluas yang lebih kecil atau menyusutkan
yang lebih besar. Fungsi berikut bagus untuk keduanya. Fungsi ini mengambil nilai median dengan
persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/Tugas%207%20minggu%2013-14-035.png](images/Tugas%207%20minggu%2013-14-035.png)

# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi pencocokan (fit) lainnya.


Sebagai permulaan kita mencari garis regresi untuk data univariat dengan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan pencocokan tanpa bobot (non-weighted) dan berbobot (weighted). Pertama koefisien dari pencocokan linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita memasukkan semuanya ke dalam satu plot untuk titik-titik dan garis regresi, serta untuk bobot
yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/Tugas%207%20minggu%2013-14-036.png](images/Tugas%207%20minggu%2013-14-036.png)

Untuk contoh lain kita membaca survei mahasiswa, usia mereka, usia orang tua mereka, dan
jumlah saudara kandung dari sebuah file.


Tabel ini berisi "m" dan "f" di kolom kedua. Kita menggunakan variabel tok2 untuk mengatur
terjemahan yang tepat alih-alih membiarkan readtable() mengumpulkan terjemahannya.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

Bagaimana usia-usia tersebut saling bergantung satu sama lain? Kesan pertama didapat dari plot pencar berpasangan (pairwise scatterplot).


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/Tugas%207%20minggu%2013-14-037.png](images/Tugas%207%20minggu%2013-14-037.png)

Jelas bahwa usia ayah dan ibu saling bergantung satu sama lain. Mari kita tentukan dan
plot garis regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Ini jelas merupakan model yang salah. Garis regresinya akan menjadi s=17+0.74t, di mana t adalah usia
ibu dan s adalah usia ayah. Perbedaan usia mungkin sedikit bergantung pada
usia, tetapi tidak sebanyak itu.


Sebaliknya, kita menduga fungsi seperti s=a+t. Maka a adalah rata-rata dari s-t. Itu adalah selisih usia
rata-rata antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita plot ini ke dalam satu plot pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/Tugas%207%20minggu%2013-14-038.png](images/Tugas%207%20minggu%2013-14-038.png)

Berikut adalah diagram kotak (box plot) dari kedua usia tersebut. Ini hanya menunjukkan bahwa usia keduanya berbeda.


\>boxplot(cs,["mothers","fathers"]):


![images/Tugas%207%20minggu%2013-14-039.png](images/Tugas%207%20minggu%2013-14-039.png)

Menarik bahwa selisih mediannya tidak sebesar selisih rata-ratanya.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat (rank correlation) adalah ukuran kesamaan urutan dalam kedua vektor. Nilainya juga cukup
positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Membuat Fungsi Baru

Tentu saja, bahasa EMT dapat digunakan untuk memprogram fungsi baru.
Misalnya, kita mendefinisikan fungsi kemencengan (skewness).


$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}} %image% EMT4Statistika-039.png $$$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$di mana m adalah rata-rata dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang Anda lihat, kita dapat dengan mudah menggunakan bahasa matriks untuk mendapatkan implementasi yang sangat
singkat dan efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.206651526591

Berikut adalah fungsi lain, yang disebut koefisien kemencengan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    0.591827339217

# Simulasi Monte Carlo

Euler dapat digunakan untuk menyimulasikan kejadian acak. Kita sudah melihat contoh sederhana di atas. Berikut
adalah contoh lainnya, yang menyimulasikan 1000 kali lemparan 3 dadu, dan menanyakan distribusi dari
jumlah mata dadunya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [4,  12,  24,  51,  68,  101,  118,  119,  131,  94,  112,  73,  42,
    30,  18,  3]

Kita dapat memplotnya sekarang.


\>columnsplot(fs,lab=3:18):


![images/Tugas%207%20minggu%2013-14-042.png](images/Tugas%207%20minggu%2013-14-042.png)

Menentukan distribusi yang diharapkan tidaklah begitu mudah. Kita menggunakan rekursi tingkat lanjut untuk ini.


Fungsi berikut menghitung banyaknya cara angka k dapat direpresentasikan sebagai jumlah dari
n angka dalam rentang 1 hingga m. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasil untuk tiga kali lemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita menambahkan nilai yang diharapkan (expected values) ke dalam plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/Tugas%207%20minggu%2013-14-043.png](images/Tugas%207%20minggu%2013-14-043.png)

Untuk simulasi lainnya, simpangan dari nilai rata-rata n variabel acak berdistribusi normal 0-1
adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa ini dengan simulasi. Kita menghasilkan 10000 kali 10 vektor acak.


\>M=normal(10000,10); dev(mean(M)')


    0.316190835185

\>plot2d(mean(M)',\>distribution):


![images/Tugas%207%20minggu%2013-14-044.png](images/Tugas%207%20minggu%2013-14-044.png)

Median dari 10 bilangan acak berdistribusi normal 0-1 memiliki simpangan yang lebih besar.


\>dev(median(M)')


    0.371693514749

Karena kita dapat dengan mudah menghasilkan langkah acak (random walk), kita dapat menyimulasikan proses Wiener. Kita mengambil 1000
langkah dari 1000 proses. Kita kemudian memplot simpangan baku dan rata-rata dari langkah ke-n dari
proses-proses ini bersama dengan nilai yang diharapkan dalam warna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/Tugas%207%20minggu%2013-14-045.png](images/Tugas%207%20minggu%2013-14-045.png)

# Pengujian (Tests)

Pengujian adalah alat penting dalam statistika. Di Euler, banyak pengujian telah diimplementasikan. Semua
pengujian ini mengembalikan galat (p-value) yang kita terima jika kita menolak hipotesis nol.


Sebagai contoh, kita menguji lemparan dadu untuk distribusi seragam. Pada 600 lemparan, kita mendapatkan
nilai berikut, yang kita masukkan ke dalam uji chi-square.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji chi-square juga memiliki mode yang menggunakan simulasi Monte Carlo untuk menguji
statistik. Hasilnya seharusnya hampir sama. Parameter &gt;p menafsirkan vektor-y sebagai
vektor probabilitas.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.502

Galat ini terlalu besar. Jadi kita tidak dapat menolak distribusi seragam. Ini tidak membuktikan
bahwa dadu kita adil, tetapi kita tidak dapat menolak hipotesis kita.


Selanjutnya kita menghasilkan 1000 lemparan dadu menggunakan generator bilangan acak, dan melakukan pengujian yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.593661619845

Mari kita uji nilai rata-rata 100 (atau 200 sesuai kode) dengan uji-t (t-test).


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0508207655504

Fungsi ttest() membutuhkan nilai rata-rata, simpangan, jumlah data, dan nilai rata-rata
yang akan diuji.


Sekarang mari kita periksa dua pengukuran untuk rata-rata yang sama. Kita menolak hipotesis bahwa keduanya memiliki
rata-rata yang sama jika hasilnya &lt;0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.280157297076

Jika kita menambahkan bias pada salah satu distribusi, kita mendapatkan lebih banyak penolakan. Ulangi simulasi ini beberapa
kali untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    0.000211856028985

Pada contoh berikutnya, kita menghasilkan 20 lemparan dadu acak sebanyak 100 kali dan menghitung kemunculan angka satu di dalamnya.
Seharusnya ada 20/6=3.3 angka satu secara rata-rata.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.41

Kita sekarang membandingkan jumlah angka satu dengan distribusi binomial. Pertama kita memplot
distribusi dari angka satu tersebut.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/Tugas%207%20minggu%2013-14-046.png](images/Tugas%207%20minggu%2013-14-046.png)

\>t=count(R,21);


Kemudian kita menghitung nilai yang diharapkan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus mengumpulkan beberapa angka untuk mendapatkan kategori yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-square menolak hipotesis bahwa distribusi kita adalah distribusi binomial
jika hasilnya &lt;0.05.


\>chitest(t1,b1)


    0.743564090463

Contoh berikut berisi hasil dua kelompok orang (katakanlah pria dan wanita) yang memilih
salah satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji independensi pilihan suara terhadap jenis kelamin. Uji tabel chi^2 melakukan hal ini.
Hasilnya terlalu besar untuk menolak independensi. Jadi kita tidak dapat mengatakan bahwa pilihan suara bergantung pada
jenis kelamin dari data ini.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel yang diharapkan, jika kita mengasumsikan frekuensi pemilihan yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat dekat dengan 0, kita menyimpulkan
bahwa pilihan suara tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Pengujian Lainnya

Selanjutnya kita menggunakan analisis varians (uji-F) untuk menguji tiga sampel data berdistribusi normal
terhadap nilai rata-rata yang sama. Metode ini disebut ANOVA (analysis of variance). Di Euler, fungsi
varanalysis() digunakan.


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis nilai rata-rata yang sama. Kita melakukannya dengan probabilitas galat
sebesar 1,3%.


Ada juga uji median (median test), yang menolak sampel data dengan distribusi rata-rata berbeda dengan
menguji median dari sampel gabungan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Pengujian kesamaan lainnya adalah uji peringkat (rank test). Pengujian ini jauh lebih tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.303525132013

Sekarang mari kita coba menyimulasikan dua perlakuan a dan b yang diterapkan pada orang yang
berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signum test) memutuskan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Ini merupakan galat yang terlalu besar. Kita tidak dapat menolak bahwa a sama baiknya dengan b.


Uji Wilcoxon lebih tajam daripada pengujian ini, tetapi bergantung pada nilai kuantitatif dari
selisihnya.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua pengujian lagi menggunakan deret yang dihasilkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.000389796628766

\>wilcoxon(normal(1,20),normal(1,20))


    0.147938761335

# Bilangan Acak

Berikut adalah pengujian untuk generator bilangan acak. Euler menggunakan generator yang sangat baik, sehingga
kita tidak perlu mengkhawatirkan masalah apa pun.


Pertama kita menghasilkan sepuluh juta bilangan acak dalam [0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya kita menghitung jarak antara dua bilangan yang kurang dari 0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita memplot berapa kali setiap jarak muncul, dan membandingkannya dengan nilai
yang diharapkan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/Tugas%207%20minggu%2013-14-047.png](images/Tugas%207%20minggu%2013-14-047.png)

Hapus data tersebut.


\>remvalue n;


# Pengantar untuk Pengguna Proyek R

Jelas, EMT tidak bersaing dengan R sebagai paket statistik. Namun, ada banyak
prosedur dan fungsi statistik yang tersedia di EMT juga. Jadi EMT dapat memenuhi kebutuhan dasar.
Bagaimanapun, EMT dilengkapi dengan paket numerik dan sistem aljabar komputer (CAS).


Notebook ini ditujukan untuk Anda jika Anda terbiasa dengan R, tetapi perlu mengetahui perbedaan
sintaksis EMT dan R. Kami mencoba memberikan gambaran umum tentang hal-hal yang jelas maupun kurang jelas yang perlu
Anda ketahui.


Selain itu, kita melihat cara-cara untuk bertukar data di antara kedua sistem tersebut.


Perhatikan bahwa ini adalah dokumen yang masih dalam proses pengembangan.


# Sintaksis Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di EMT, perbedaan utamanya adalah operator :
dapat mengambil ukuran langkah (step size). Selain itu, operator ini memiliki daya ikat (binding power) yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Dimungkinkan untuk menggunakan vektor untuk menggabungkan beberapa hal.


Contoh berikut, seperti banyak contoh lainnya, berasal dari "Introduction to R" yang disertakan bersama
proyek R. Jika Anda membaca PDF ini, Anda akan mendapati bahwa saya mengikuti alurnya dalam tutorial ini.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi seq() di R. Kita dapat menulis
fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak tersedia di EMT. Untuk input vektor, fungsi tersebut dapat ditulis sebagai
berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" digunakan untuk penetapan nilai (assignment). Operator "-&gt;" digunakan untuk satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Lagipula, operator "&lt;-" untuk penetapan nilai bersifat menyesatkan, dan bukan ide yang baik dari R. Perintah berikut
akan membandingkan a dan -4 di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" berfungsi, tetapi "a&lt;-4&lt;-3" tidak. Saya juga mengalami ambiguitas serupa di EMT, tetapi mencoba
menghilangkannya secara bertahap.


EMT dan R memiliki vektor bertipe boolean. Namun di EMT, angka 0 dan 1 digunakan untuk mewakili
false (salah) dan true (benar). Di R, nilai true dan false tetap dapat digunakan dalam aritmatika biasa
sama seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memunculkan galat (error) atau menghasilkan NAN bergantung pada flag "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String sama di R dan EMT. Keduanya berada dalam lokal saat ini (current locale), bukan dalam Unicode.


Di R terdapat paket untuk Unicode. Di EMT, sebuah string dapat berupa string Unicode. String Unicode
dapat diterjemahkan ke pengkodean lokal dan sebaliknya. Selain itu, u"..." dapat berisi entitas
HTML.


\>u"© Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Karakter berikut mungkin tampil atau tidak tampil dengan benar di sistem Anda sebagai huruf A dengan titik dan garis di atasnya.
Hal ini bergantung pada font yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan dengan "+" atau "|". Penggabungan ini dapat menyertakan
angka, yang akan dicetak dalam format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan (Indexing)

Sebagian besar waktu, hal ini akan bekerja seperti di R.


Namun EMT akan menafsirkan indeks negatif dari belakang vektor, sedangkan R menafsirkan x[n] (atau x[-n])
sebagai x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R dapat dicapai di EMT dengan drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara berbeda sebagai indeks di EMT, berbeda dengan R. Anda perlu
mengekstrak elemen bukan nol terlebih dahulu di EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti di R, vektor indeks dapat berisi pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

# Tipe Data

EMT memiliki tipe data yang lebih tetap dibandingkan R. Jelas, di R terdapat vektor yang dapat bertumbuh. Anda dapat mengatur
vektor numerik kosong v dan menetapkan nilai ke elemen v[17]. Hal ini tidak dimungkinkan di
EMT.


Kode berikut agak tidak efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT sekarang akan membuat vektor dengan v dan i yang ditambahkan pada stack dan menyalin vektor tersebut kembali
ke variabel global v.


Cara yang lebih efisien adalah mendefinisikan ukuran vektor terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat menggunakan fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Format saat ini digunakan
untuk penggabungan string sederhana. Namun ada fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi Anda sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk berkomunikasi dengan Maxima, terdapat fungsi convertmxm(), yang juga dapat digunakan untuk
memformat vektor untuk output.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX perintah tex dapat digunakan untuk mendapatkan perintah LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam pengantar R terdapat contoh dengan apa yang disebut faktor (factors).


Berikut adalah daftar wilayah dari 30 negara bagian.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Asumsikan, kita memiliki pendapatan yang sesuai di setiap negara bagian.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang, kita ingin menghitung rata-rata pendapatan di wilayah-wilayah tersebut. Sebagai program statistik, R
memiliki factor() dan tapply() untuk ini.


EMT dapat melakukan ini dengan mencari indeks wilayah dalam daftar unik wilayah.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik tersebut, kita dapat menulis fungsi perulangan kita sendiri untuk melakukan hal-hal bagi satu faktor saja.


Atau kita dapat meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Ini agak tidak efisien, karena menghitung wilayah unik untuk setiap i, tetapi cara ini berhasil.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa ini berfungsi untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Sekarang, paket statistik EMT mendefinisikan tabel sama seperti di R. Fungsi readtable() dan
writetable() dapat digunakan untuk input dan output.


Jadi kita dapat mencetak rata-rata pendapatan negara bagian di wilayah-wilayah tersebut dengan cara yang mudah dibaca.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R sepenuhnya.


Faktor-faktor tersebut jelas harus disimpan dalam sebuah koleksi (collection) beserta tipe dan kategorinya (negara bagian
dan wilayah dalam contoh kita). Untuk EMT, kita menambahkan indeks yang telah dihitung sebelumnya.


\>function makef (t) ...


    ## Data faktor
    ## Mengembalikan koleksi berisi data t, data unik, dan indeks.
    ## Lihat: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga dari koleksi tersebut akan berisi indeks-indeksnya.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini akan mengembalikan tabel sebagai koleksi dari
data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Membuat tabel dari data dan faktor
    ## tf : output dari makef()
    ## Lihat: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Kita tidak menambahkan banyak pemeriksaan tipe di sini. Satu-satunya pencegahan menyangkut kategori (faktor) yang
tidak memiliki data. Namun sebaiknya tetap dilakukan pemeriksaan terhadap panjang t yang benar dan kebenaran
koleksi tf.


Tabel ini dapat dicetak sebagai tabel dengan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Array

EMT hanya memiliki dua dimensi untuk array. Tipe datanya disebut matriks. Namun, akan mudah untuk
menulis fungsi untuk dimensi yang lebih tinggi atau pustaka C untuk hal ini.


R memiliki lebih dari dua dimensi. Di R array adalah vektor dengan field dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah menjadi matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom, atau sub-matriks, sangat mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun, di R dimungkinkan untuk mengatur daftar indeks spesifik dari vektor ke suatu nilai. Hal
yang sama dimungkinkan di EMT hanya dengan perulangan (loop).


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita mendemonstrasikan ini untuk menunjukkan bahwa matriks diteruskan berdasarkan referensi (by reference) di EMT. Jika Anda tidak ingin
mengubah matriks asli M, Anda perlu menyalinnya di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Hasil kali luar (outer product) di EMT hanya dapat dilakukan antarvektor. Ini bersifat otomatis karena bahasa
matriksnya. Satu vektor harus berupa vektor kolom dan yang lainnya vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Dalam PDF pengantar untuk R terdapat contoh yang menghitung distribusi ab-cd
untuk a,b,c,d yang dipilih dari 0 hingga n secara acak. Solusi di R adalah membentuk matriks 4-dimensi dan
menjalankan table() di atasnya.


Tentu saja, ini dapat dicapai dengan perulangan. Namun perulangan tidak efektif di EMT maupun R. Di EMT,
kita dapat menulis perulangan dalam C dan itu akan menjadi solusi tercepat.


Namun kita ingin meniru perilaku R. Untuk ini, kita perlu meratakan (flatten) perkalian ab
dan membuat matriks ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/Tugas%207%20minggu%2013-14-048.png](images/Tugas%207%20minggu%2013-14-048.png)

Selain multiplisitas yang tepat, EMT dapat menghitung frekuensi dalam
vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara termudah untuk memplot ini sebagai distribusi adalah sebagai berikut.


\>plot2d(q,distribution=11):


![images/Tugas%207%20minggu%2013-14-049.png](images/Tugas%207%20minggu%2013-14-049.png)

Namun dimungkinkan juga untuk menghitung jumlahnya terlebih dahulu pada interval yang dipilih. Tentu saja,
kode berikut menggunakan getfrequencies() secara internal.


Karena fungsi histo() mengembalikan frekuensi, kita perlu menskalakannya agar integral
di bawah grafik batang bernilai 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/Tugas%207%20minggu%2013-14-050.png](images/Tugas%207%20minggu%2013-14-050.png)

# List (Daftar)

EMT memiliki dua jenis list. Satu adalah list global yang bersifat mutable (dapat diubah), dan yang lainnya adalah tipe
list yang bersifat immutable (tidak dapat diubah). Kita tidak membahas list global di sini.


Tipe list yang immutable disebut koleksi (collection) di EMT. Ini berperilaku seperti struktur (struct) di C, tetapi
elemen-elemennya hanya diberi nomor dan tidak diberi nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tersebut tidak memiliki nama, meskipun nama dapat diatur untuk tujuan khusus. Elemen-elemen
diakses menggunakan nomor.


\>(L[4])[2]


    1992

# Input dan Output File (Membaca dan Menulis Data)

Anda akan sering ingin mengimpor matriks data dari sumber lain ke EMT. Tutorial ini memberi tahu
Anda tentang banyak cara untuk mencapainya. Fungsi sederhananya adalah writematrix() dan readmatrix().


Mari kita demonstrasikan cara membaca dan menulis vektor bilangan real ke sebuah file.


\>a=random(1,100); mean(a), dev(a),


    0.48143
    0.29737

Untuk menulis data ke file, kita menggunakan fungsi writematrix().


Karena pengantar ini kemungkinan besar berada di direktori tempat pengguna tidak memiliki akses tulis, kita
menulis data ke direktori home pengguna. Untuk notebook sendiri, hal ini tidak perlu, karena
file data akan ditulis ke direktori yang sama.


\>filename="test.dat";


Sekarang kita menulis vektor kolom a' ke dalam file. Ini menghasilkan satu angka di setiap baris
file.


\>writematrix(a',filename);


Untuk membaca data, kita menggunakan readmatrix().


\>a=readmatrix(filename)';


Dan menghapus file tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.48143
    0.29737

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk bahasa lain.


Misalnya, jika Anda memiliki sistem bahasa Indonesia (tanda desimal dengan koma), Excel Anda memerlukan nilai
dengan koma desimal yang dipisahkan oleh titik koma dalam file csv (defaultnya adalah nilai yang dipisahkan koma).
File "test.csv" berikut akan muncul di folder Anda saat ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Anda sekarang dapat membuka file ini dengan Excel versi Indonesia secara langsung.


\>fileremove(filename);


Terkadang kita memiliki string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memecahnya menjadi token, kita mendefinisikan vektor token.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap token muncul dalam string, dan memasukkan hasilnya
ke dalam sebuah tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Menulis tabel dengan judul kolom token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Isi filenya terlihat seperti ini.


\>printfile(file)


    A,B,C
    0.4332344261114142,0.7551493990177749,0.1333934801344042
    0.5521474699175614,0.3843975703575618,0.1455128888453336
    0.1566325599857455,0.957680856530961,0.5971259641254819
    

Fungsi readtable() dalam bentuk paling sederhananya dapat membaca ini dan mengembalikan koleksi nilai
dan baris judul.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke notebook, atau ke file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.43323   0.75515   0.13339
       0.55215    0.3844   0.14551
       0.15663   0.95768   0.59713

Matriks nilai adalah elemen pertama dari L. Perhatikan bahwa mean() di EMT menghitung nilai
rata-rata dari baris-baris sebuah matriks.


\>mean(L[1])


      0.44059 
      0.36069 
      0.57048 

# File CSV

Pertama, mari kita tulis sebuah matriks ke dalam file. Untuk output, kita menghasilkan file di
direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut adalah isi dari file ini.


\>printfile(file)


    0.9247665533819966,0.5010180131469533,0.6767209710186731
    0.8826356199681887,0.06275663540433814,0.7017508692335449
    0.7736853271551676,0.7941317453520365,0.677405332019298
    

CSV ini dapat dibuka pada sistem berbahasa Inggris ke dalam Excel dengan klik ganda. Jika Anda mendapatkan file semacam ini
pada sistem berbahasa Jerman, Anda perlu mengimpor data ke Excel dengan memperhatikan tanda titik desimal.


Namun titik desimal juga merupakan format default untuk EMT. Anda dapat membaca matriks dari file dengan
readmatrix().


\>readmatrix(file)


      0.92477   0.50102   0.67672 
      0.88264  0.062757   0.70175 
      0.77369   0.79413   0.67741 

Dimungkinkan untuk menulis beberapa matriks ke satu file. Perintah open() dapat membuka file untuk
penulisan dengan parameter "w". Defaultnya adalah "r" untuk pembacaan.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh baris kosong. Untuk membaca matriks, buka file dan panggil
readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         1         0         1         0 
            0         1         1         1         0 
            0         1         0         1         1 

Di Excel atau spreadsheet serupa, Anda dapat mengekspor matriks sebagai CSV (comma separated values). Di
Excel 2007, gunakan "save as" dan "other formats", lalu pilih "CSV". Pastikan tabel saat ini
hanya berisi data yang ingin Anda ekspor.


Berikut adalah contohnya.


\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

Seperti yang Anda lihat, sistem Jerman saya menggunakan titik koma sebagai pemisah dan koma desimal. Anda
dapat mengubah ini di pengaturan sistem atau di Excel, tetapi hal itu tidak diperlukan untuk membaca
matriks ke dalam EMT.


Cara termudah untuk membaca ini ke dalam Euler adalah readmatrix(). Semua koma diganti dengan titik melalui
parameter &gt;comma. Untuk CSV berbahasa Inggris, cukup abaikan parameter ini.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Mari kita plot ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/Tugas%207%20minggu%2013-14-051.png](images/Tugas%207%20minggu%2013-14-051.png)

Ada cara yang lebih mendasar untuk membaca data dari sebuah file. Anda dapat membuka file dan membaca
angka baris demi baris. Fungsi getvectorline() akan membaca angka dari satu baris data. Secara
default, fungsi ini mengharapkan titik desimal. Namun fungsi ini juga dapat menggunakan koma desimal, jika Anda memanggil
setdecimaldot(",") sebelum menggunakan fungsi ini.


Fungsi berikut adalah contoh untuk hal ini. Fungsi ini akan berhenti di akhir file atau pada baris
kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.92477         0   0.50102         0   0.67672 
      0.88264         0  0.062757         0   0.70175 
      0.77369         0   0.79413         0   0.67741 

Dimungkinkan juga untuk membaca semua angka dalam file tersebut dengan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.92477         0   0.50102 
            0   0.67672   0.88264 
            0  0.062757         0 

Dengan demikian sangat mudah untuk menyimpan vektor nilai, satu nilai di setiap baris, dan membaca kembali
vektor ini.


\>v=random(1000); mean(v)


    0.5049

\>writematrix(v',file); mean(readmatrix(file)')


    0.5049

# Menggunakan Tabel

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai contoh, kita menulis tabel dengan
judul baris dan kolom ke sebuah file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.96,      0.42,      0.67
          0.55,      0.16,      0.39
          0.58,      0.73,      0.48

Ini dapat diimpor ke dalam Excel.


Untuk membaca file di EMT, kita menggunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.96      0.42      0.67
          0.55      0.16      0.39
          0.58      0.73      0.48

# Menganalisis Satu Baris

Anda bahkan dapat mengevaluasi setiap baris secara manual. Misalkan, kita memiliki baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama kita dapat memecah baris tersebut menjadi token.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita dapat mengevaluasi setiap elemen baris menggunakan evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Menggunakan ekspresi reguler (regular expressions), dimungkinkan untuk mengekstrak hampir semua informasi dari sebaris
data.


Asumsikan kita memiliki baris berikut dalam dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstraknya, kita menggunakan ekspresi reguler, yang mencari


 - tanda kurung tutup &gt;,  
  - string apa pun yang tidak berisi tanda kurung dengan sub-pencocokan "(...)",  
  - tanda kurung buka dan tutup menggunakan solusi terpendek,  
  - lagi string apa pun yang tidak berisi tanda kurung,  
  - dan tanda kurung buka &lt;.  

Ekspresi reguler agak sulit dipelajari tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string untuk
sub-pencocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut adalah fungsi yang membaca semua item numerik di antara &lt;td&gt; dan
&lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Situs web atau file dengan URL dapat dibuka di EMT dan dapat dibaca baris demi baris.


Dalam contoh ini, kita membaca versi terbaru dari situs EMT. Kita menggunakan ekspresi reguler untuk
memindai "Version ..." di dalam judul (heading).


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input dan Output Variabel

Anda dapat menulis variabel dalam bentuk definisi Euler ke sebuah file atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai pengujian, kita menghasilkan file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.8072288616627703, 0.5775217693715126;
    0.08664631255200904, 0.08943091919721483];

Sekarang kita dapat memuat file tersebut. Ini akan mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.80723   0.57752 
     0.086646  0.089431 

Ngomong-ngomong, jika writevar() digunakan pada suatu variabel, fungsi ini akan mencetak definisi variabel beserta
nama variabel tersebut.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.8072288616627703, 0.5775217693715126;
    0.08664631255200904, 0.08943091919721483];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan ke file yang sudah ada. Dalam contoh ini kita menambahkan ke
file yang dihasilkan sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.56567   0.64539 
      0.47867   0.36876 
    M2 = 
      0.90654 
       0.6906 
      0.68627 

Untuk menghapus file apa pun, gunakan fileremove().


\>fileremove(file);


Vektor baris dalam sebuah file tidak memerlukan koma, jika setiap angka berada di baris baru. Mari kita hasilkan
file semacam itu, dengan menulis setiap baris satu per satu menggunakan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.403290334288
    0.189295504284
    0.956515560999
    0.780118489782
    0.0451237502673
    ];

\>load(file); M


    [0.40329,  0.1893,  0.95652,  0.78012,  0.045124]

