# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan berbagai perhitungan
terkait dengan materi atau topik dalam Aljabar. Kegiatan yang harus Anda lakukan adalah
sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara meng-ENTER setiap
* perintah EMT yang ada (pindahkan kursor ke baris perintah);

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya;

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal Aljabar dari file
* PDF yang diberikan;

* 
Memberi catatan hasilnya;

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format LaTeX);

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik dengan format
* LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh Pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$Contoh soal lain:


\>$&showev('expand(((2\*x + 3)^3)))


$${\it expand}\left(\left(2\,x+3\right)^3\right)=8\,x^3+36\,x^2+54\,x
 +27$$\>$&showev('expand(((16\*x\*y^3)\*(9\*x^4\*y^2))))


$${\it expand}\left(144\,x^5\,y^5\right)=144\,x^5\,y^5$$## Baris Perintah (The Command Line)

Baris perintah di Euler terdiri dari satu atau beberapa perintah Euler yang diikuti
oleh titik koma ";" atau koma ",". Titik koma mencegah pencetakan hasil.
Koma setelah perintah terakhir dapat dihilangkan.


Baris perintah berikut hanya akan mencetak hasil dari ekspresi, bukan
penetapan nilai atau perintah format.


\>$& r:=2; h:=4; pi\*r^2\*h/3


    Variable r not found!
    Error in ^
    Error in:
    $&amp; r:=2; h:=4; pi*r^2*h/3 ...
                         ^

Perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak
dua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    Variable r not found!
    Error in:
    pi*2*r*h, %+2*pi*r*h // Ingat tanda % menyatakan hasil perhitu ...
          ^

Baris perintah dieksekusi sesuai urutan pengguna menekan Enter. Jadi Anda mendapatkan
nilai baru setiap kali mengeksekusi baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris akan selalu dieksekusi
secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga merupakan cara yang baik untuk membagi perintah panjang ke dalam dua baris atau lebih. Anda
dapat menekan Ctrl+Return untuk membagi baris menjadi dua pada posisi kursor saat ini,
atau Ctrl+Backspace untuk menggabungkan baris kembali.


Untuk melipat semua baris ganda, tekan Ctrl+L. Baris berikutnya hanya akan
terlihat jika salah satunya fokus. Untuk melipat satu baris ganda, awali
baris pertama dengan "%+ ".


\>%+ x=4+5; ...  
\>    // Baris ini tidak akan terlihat setelah kursor berpindah dari baris tersebut


Baris yang diawali dengan %% akan benar-benar tidak terlihat.


    81

Euler mendukung perulangan (loop) dalam baris perintah, selama muat dalam satu baris tunggal
atau baris ganda. Dalam program, pembatasan ini tentu saja tidak berlaku.
Untuk informasi lebih lanjut, silakan baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Menggunakan baris ganda diperbolehkan. Pastikan baris diakhiri dengan " ...".


\>x := 1.5; // komentar ditulis di sini sebelum ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur pengkondisian (kondisional) juga berfungsi.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat mengeksekusi perintah, kursor dapat berada di posisi mana saja pada baris perintah.
Anda dapat kembali ke perintah sebelumnya atau berpindah ke perintah berikutnya dengan tombol panah.
Atau Anda dapat mengklik bagian komentar di atas perintah untuk berpindah ke perintah tersebut.


Saat menggerakkan kursor di sepanjang baris, pasangan kurung buka dan kurung tutup akan disorot.
Perhatikan juga baris status. Setelah kurung buka dari fungsi sqrt(), baris status akan menampilkan
teks bantuan untuk fungsi tersebut. Eksekusi perintah dengan tombol Enter.


\>sqrt(sin(10Â°)/cos(20Â°))


    Variable Â not found!
    Error in degree
    Error in:
    sqrt(sin(10Â°)/cos(20Â°)) ...
                 ^

Untuk melihat bantuan perintah terbaru, buka jendela bantuan dengan tombol F1.


\> Di sana Anda dapat memasukkan teks yang ingin dicari. Pada baris kosong, bantuan untuk jendela bantuan


    Variable Di not found!
    Error in:
     Di sana Anda dapat memasukkan teks yang ingin dicari. Pada ba ...
        ^

\> akan ditampilkan. Tekan Escape untuk menghapus baris atau menutup jendela bantuan.


    Variable akan not found!
    Error in:
     akan ditampilkan. Tekan Escape untuk menghapus baris atau men ...
          ^

Anda dapat mengklik ganda perintah apa pun untuk membuka bantuan untuk perintah tersebut.


\> Coba klik ganda perintah exp di bawah ini pada baris perintah.


    Variable Coba not found!
    Error in:
     Coba klik ganda perintah exp di bawah ini pada baris perintah ...
          ^

\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan Ctrl-C dan Ctrl-V.


\> Untuk menandai teks, seret tetikus (mouse) atau gunakan Shift bersama dengan tombol panah.


    Variable Untuk not found!
    Error in:
     Untuk menandai teks, seret tetikus (mouse) atau gunakan Shift ...
           ^

\> Selain itu, Anda dapat menyalin tanda kurung yang disorot.


    Variable Selain not found!
    Error in:
     Selain itu, Anda dapat menyalin tanda kurung yang disorot. ...
            ^

## Sintaks Dasar (Basic Syntax)

Euler memahami fungsi-fungsi matematika baku. Seperti yang terlihat di atas, fungsi trigonometri
bekerja dalam radian atau derajat. Untuk mengonversi ke derajat, tambahkan simbol derajat
(dengan tombol F7) pada nilai tersebut, atau gunakan fungsi rad(x). Fungsi akar kuadrat
dinamai sqrt di Euler. Tentu saja, x^(1/2) juga bisa digunakan.


Untuk menetapkan variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini
menggunakan bentuk kedua. Spasi tidak mempengaruhi perhitungan, namun spasi antar perintah tetap diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma menyembunyikan
hasil keluaran perintah. Di akhir baris perintah, tanda "," dianggap berlaku jika ";" tidak ditulis.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


Anda harus mengatur tanda kurung dengan benar dan menggunakan / untuk pecahan. Perhatikan tanda kurung
yang disorot untuk membantu Anda. Catatan: konstanta Euler e dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi rumit seperti


Anda perlu memasukkannya dalam bentuk satu baris.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Letakkan tanda kurung secara teliti di sekitar sub-ekspresi yang perlu dihitung terlebih dahulu.
EMT membantu Anda dengan menyorot ekspresi yang diakhiri oleh kurung tutup tersebut.
Anda juga harus memasukkan nama "pi" untuk huruf Yunani pi ($\pi$).


Hasil perhitungan ini berupa bilangan titik kambang (floating point). Secara bawaan,
hasil dicetak dengan akurasi sekitar 12 digit.
Pada baris perintah berikut, kita juga belajar cara merujuk pada hasil sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Suatu ekspresi
terdiri dari operator dan fungsi. Jika perlu, ekspresi tersebut harus memuat tanda kurung
untuk memaksakan urutan eksekusi yang benar. Jika ragu, menambahkan tanda kurung adalah langkah yang baik.
Perhatikan bahwa EMT menampilkan kurung buka dan tutup saat Anda menyunting baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik di Euler meliputi:


 + tambah unari atau operator tambah  
 - kurang unari atau operator kurang  
 *, /  
 . perkalian matriks  
 a^b pangkat untuk a positif atau b bilangan bulat (a**b juga berfungsi)  
 n! operator faktorial  

dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin Anda perlukan:


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki alias, misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30Â°)


    Variable Â not found!
    Error in degree
    Error in:
    sin(30Â°) ...
            ^

Pastikan untuk menggunakan tanda kurung (kurung lengkung) kapan pun ada keraguan tentang urutan eksekusi!
Bentuk berikut tidak sama dengan (2^3)^4, yang merupakan nilai standar bawaan untuk 2^3^4 di EMT
(beberapa sistem numerik menghitungnya dari arah sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real (Real Numbers)

Tipe data utama di Euler adalah bilangan real. Bilangan real diwakili
dalam format IEEE dengan akurasi sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi ganda internal membutuhkan memori 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String (Teks)

String di Euler didefinisikan dengan "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan operator | atau +. Ini juga berlaku untuk angka,
yang akan dikonversi menjadi string dalam kasus tersebut.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengonversi angka menjadi string. Fungsi ini menerima parameter
jumlah digit dan jumlah tempat desimal (0 untuk tampilan rapat), serta opsi unit.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Terdapat string khusus "none", yang tidak dicetak. Nilai ini dikembalikan oleh beberapa
fungsi ketika hasilnya tidak penting. (Nilai ini dikembalikan secara otomatis jika
fungsi tidak memiliki pernyataan return.)


\>none


Untuk mengonversi string menjadi angka, cukup evaluasi string tersebut. Ini juga berlaku
untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor string dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string ini menggunakan kode UTF-8.
Untuk menghasilkan string tersebut, gunakan u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

Dalam komentar, entitas yang sama seperti α, β, dll. dapat digunakan.
Ini bisa menjadi alternatif cepat untuk LaTeX. (Detail lebih lanjut tentang komentar di bawah).


Terdapat beberapa fungsi untuk membuat atau menganalisis string Unicode.
Fungsi strtochar() akan mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah vektor angka Unicode. Fungsi kebalikannya adalah chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string dengan entitas dalam variabel menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Memungkinkan juga untuk menggunakan entitas numerik.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean (Boolean Values)

Nilai Boolean dinyatakan dengan 1=true (benar) atau 0=false (salah) di Euler.
String dapat dibandingkan, sama seperti angka.


\>2<1, "apel"<"banana"


    0
    1

Operator "and" menggunakan "&amp;&amp;" dan "or" menggunakan "||", seperti pada bahasa C.
(Kata "and" dan "or" hanya dapat digunakan dalam kondisi untuk "if".)


\>2<E && E<3


    1

Operator Boolean mematuhi aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengambil elemen-elemen tertentu dari vektor.
Pada contoh ini, kita menggunakan pengkondisian isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran (Output Formats)

Format keluaran bawaan EMT mencetak 12 digit. Untuk memastikan tampilan standar,
kita mengatur ulang formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan presisi ganda (double)
dengan sekitar 16 digit desimal. Untuk melihat jumlah digit penuh, gunakan perintah
"longestformat", atau operator "longest" untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari bilangan double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Bawaannya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja pada vektor
dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format bawaan untuk skalar adalah format(12). Namun ini bisa diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai rujukan, berikut daftar format keluaran yang paling penting:


 shortestformat, shortformat, longformat, longestformat  
 format(length,digits), goodformat(length)  
 fracformat(length)  
 defformat  

Akurasi internal EMT adalah sekitar 16 tempat desimal (standar IEEE).
Bilangan disimpan dalam format internal ini.


Namun format keluaran EMT dapat diatur dengan cara yang fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format bawaannya adalah defformat().


\>defformat; // default


Terdapat operator singkat yang hanya mencetak satu nilai. Operator "longest"
akan mencetak seluruh digit sah dari suatu angka.


\>longest pi^2/2


          4.934802200544679 

Ada juga operator singkat untuk mencetak hasil dalam format pecahan. Kita
telah menggunakannya di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan sistem biner untuk menyimpan angka, nilai 0.1
tidak dapat diwakili secara eksak. Kesalahan ini akan sedikit terakumulasi,
seperti yang Anda lihat pada perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun dengan "longformat" standar, Anda tidak akan menyadarinya. Demi kenyamanan,
keluaran untuk angka yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi (Expressions)

String atau nama variabel dapat digunakan untuk menyimpan ekspresi matematika, yang dapat dievaluasi
oleh EMT. Untuk melakukan ini, gunakan tanda kurung setelah ekspresi. Jika Anda berniat menggunakan string
sebagai ekspresi, gunakan konvensi penamaan seperti "fx" atau "fxy", dsb. Ekspresi memiliki
prioritas di atas fungsi.


Variabel global dapat digunakan dalam evaluasi ekspresi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditugaskan ke x, y, dan z sesuai urutan tersebut. Parameter tambahan
dapat ditambahkan menggunakan parameter terdistribusi/ditetapkan.


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi akan selalu menggunakan variabel global, meskipun terdapat
variabel di dalam fungsi dengan nama yang sama. (Jika tidak, evaluasi ekspresi
dalam fungsi bisa menghasilkan nilai yang membingungkan bagi pengguna yang memanggil fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // menghitung 4\*3^2, bukan 5\*3^2


    36

Jika Anda ingin menggunakan nilai lain untuk "at" selain nilai global, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai rujukan, kita catat bahwa koleksi panggilan (call collections) dapat
memuat ekspresi. Sehingga kita dapat membuat contoh di atas sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam variabel x sering digunakan seperti fungsi.
Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti ekspresi simbolik global
akan menghapus variabel tersebut untuk menghindari kebingungan antara ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Sesuai konvensi, ekspresi simbolik atau numerik sebaiknya diberi nama fx, fxy, dll.
Skema penamaan ini sebaiknya tidak digunakan untuk nama fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus ekspresi memungkinkan variabel apa pun dijadikan parameter tak bernama
dalam evaluasi ekspresi, tidak hanya "x", "y", dll. Untuk ini, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Ini memungkinkan manipulasi ekspresi dalam variabel lain untuk fungsi EMT
yang memerlukan ekspresi dalam variabel "x".


Cara paling mendasar untuk mendefinisikan fungsi sederhana adalah dengan menyimpan rumusnya
dalam ekspresi simbolik atau numerik. Jika variabel utamanya adalah x, ekspresi tersebut
dapat dievaluasi sama seperti fungsi.


Seperti yang Anda lihat pada contoh berikut, variabel global terlihat selama evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan nilainya dalam evaluasi
menggunakan parameter terdistribusi.


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus berupa ekspresi simbolik. Ini diperlukan jika ekspresi
memuat fungsi-fungsi yang hanya dikenal dalam kernel numerik, bukan di Maxima.


# Matematika Simbolik (Symbolic Mathematics)

EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima. Untuk detailnya, mulailah dengan
tutorial Maxima atau telusuri dokumentasi rujukan Maxima. Bagi yang ahli dalam Maxima,
perhatikan bahwa terdapat perbedaan sintaksis antara sintaksis asli Maxima dan sintaksis bawaan
ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan simbol &amp;. Setiap ekspresi
yang diawali dengan &amp; adalah ekspresi simbolik. Ekspresi tersebut dievaluasi dan dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat menangani
bilangan yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita hitung:


\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (begitu pula bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik ganda pada fungsi tersebut. Contoh, coba klik ganda
pada "&amp;binomial" di baris perintah sebelumnya. Ini akan membuka dokumentasi Maxima seperti yang disediakan
oleh pembuat program tersebut.


Anda akan mempelajari bahwa perintah berikut juga dapat bekerja.


\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti x dengan nilai tertentu, gunakan kata kunci "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara itu, Anda dapat menggunakan solusi dari suatu persamaan ke persamaan lainnya.


Ekspresi simbolik dicetak oleh Maxima dalam format 2D. Alasannya adalah adanya penanda (flag)
simbolik khusus dalam string.


Seperti yang telah Anda lihat pada contoh sebelumnya dan berikutnya, jika Anda menginstal LaTeX,
Anda dapat mencetak ekspresi simbolik dengan LaTeX. Jika tidak, perintah berikut akan
menghasilkan pesan kesalahan.


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp; (atau Anda dapat menghilangkan &amp;)
sebelum perintah. Jangan jalankan perintah Maxima dengan $ jika Anda tidak menginstal LaTeX.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik diurai oleh Euler. Jika Anda memerlukan sintaks rumit dalam satu ekspresi,
Anda dapat mengapit ekspresi tersebut dengan "...". Menggunakan lebih dari satu ekspresi sederhana
dimungkinkan, tetapi sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, kita catat bahwa ekspresi simbolik dapat digunakan dalam program,
tetapi harus diapit dengan tanda petik. Selain itu, jauh lebih efektif untuk memanggil Maxima
pada saat kompilasi jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$x^4+4\,x^3+6\,x^2+4\,x+1$$$$4\,\left(x+1\right)^3$$Sekali lagi, % merujuk pada hasil sebelumnya.


Untuk mempermudah, kita dapat menyimpan solusi ke variabel simbolik.
Variabel simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Input langsung untuk perintah Maxima juga tersedia. Mulai baris perintah
dengan "::". Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda seorang ahli di Maxima, Anda mungkin ingin menggunakan sintaks asli
Maxima. Anda dapat melakukan ini dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel seperti itu dapat digunakan dalam ekspresi simbolik lainnya. Perhatikan bahwa pada perintah
berikut, sisi kanan dari &amp;= dievaluasi sebelum ditugaskan ke Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk evaluasi ekspresi dengan nilai variabel tertentu, Anda dapat menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat mengevaluasi suatu ekspresi
secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode LaTeX dari suatu ekspresi, Anda dapat menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi sama seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, ini tidak bekerja secara langsung karena Maxima tidak mendukungnya.
Sebaliknya, gunakan sintaks "with" (bentuk yang lebih bagus dari perintah at(...) di Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penugasan nilai juga dapat berupa bentuk simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik untuk suatu variabel di Maxima.
Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah "solve" numerik di Euler, yang membutuhkan nilai awal
dan secara opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi hasil simbolik tersebut.
Euler akan membaca penugasan x= dll. Jika Anda tidak memerlukan hasil numerik untuk perhitungan
lebih lanjut, Anda juga dapat membiarkan Maxima menemukan nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, kita dapat menggunakan "with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} \right] $$$$\frac{\sqrt{5}-1}{2}$$Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya adalah
vektor dari solusi-solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$\left[ \left[ x=2 , y=1 \right]  , \left[ x=1 , y=2 \right] 
  \right] $$$$2$$Ekspresi simbolik dapat memiliki penanda (flag), yang menunjukkan penanganan khusus di
Maxima. Beberapa penanda dapat digunakan sebagai perintah juga, yang lain tidak. Penanda
ditambahkan dengan "|" (bentuk yang lebih rapi dari "ev(...,flags)")


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Fungsi (Functions)

Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi dapat berupa
fungsi satu baris atau fungsi banyak baris (multiline).
Fungsi satu baris dapat berupa numerik atau simbolik. Fungsi satu baris numerik
didefinisikan dengan ":=".


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, kita tampilkan semua kemungkinan definisi fungsi satu baris. Fungsi dapat dievaluasi
seperti halnya fungsi bawaan Euler.


\>f(2)


    4.472135955

Fungsi ini juga akan bekerja untuk vektor, mematuhi bahasa matriks
Euler, karena ekspresi yang digunakan dalam fungsi bersifat tervektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat diplot dalam grafik. Alih-alih ekspresi, kita hanya perlu memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
diberikan dalam bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara bawaan, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus menambahkan
kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat menyebabkan
masalah pada fungsi lain yang bergantung padanya.


Anda masih dapat memanggil fungsi bawaan sebagai "_...", jika fungsi tersebut berada di dalam
inti (core) Euler.


\>function overwrite sin (x) := \_sin(xÂ°) // mendefinisikan ulang sin dalam derajat

\>sin(45)


    Variable xÂ not found!
    Use global or local variables defined in function sin.
    Error in degree
    Try "trace errors" to inspect local variables after errors.
    sin:
        useglobal; return _sin(xÂ°)  
    Error in:
    sin(45) ...
           ^

Sebaiknya kita menghapus definisi ulang sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default (Default Parameters)

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Mengabaikan parameter ini akan menggunakan nilai default-nya.


\>f(4)


    16

Menentukan nilainya akan menimpa nilai default.


\>f(4,5)


    80

Parameter terdistribusi juga menimpanya. Ini digunakan oleh banyak fungsi Euler
seperti plot2d, plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan merupakan parameter, variabel tersebut harus bersifat global.
Fungsi satu baris dapat membaca variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun parameter yang ditugaskan akan menimpa nilai global tersebut.


Jika argumen tidak berada dalam daftar parameter yang didefinisikan sebelumnya, argumen harus
dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler dan
Maxima, dan bekerja di kedua lingkungan tersebut. Ekspresi pembuatnya dijalankan melalui
Maxima sebelum pendefinisian.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$x\,e^ {- x }-e^ {- x }+3\,x^2$$$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$Fungsi ini juga dapat digunakan dalam ekspresi numerik. Tentu saja, ini hanya akan
bekerja jika EMT dapat menginterpretasikan seluruh komponen di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat digunakan untuk mendefinisikan fungsi atau ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga bekerja, karena Euler menggunakan ekspresi simbolik pada
fungsi g jika tidak menemukan variabel simbolik g, dan jika ada fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$\left(2\,x-1\right)^4$$$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$\left(2\,x-1\right)^4+\left(x+2\right)^3$$$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$\left(2\,x-1\right)^4-\left(x+2\right)^3$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$$$16\,x^7+64\,x^6+24\,x^5-120\,x^4-15\,x^3+102\,x^2-52\,x+8$$$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$$$\frac{16\,x^4}{x+2}-\frac{32\,x^3}{x+2}+\frac{24\,x^2}{x+2}-\frac{8
 \,x}{x+2}+\frac{1}{x+2}$$$$\frac{\left(2\,x-1\right)^4}{x+2}$$\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;= fungsi bersifat simbolik, dan dapat digunakan dalam ekspresi simbolik lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan := fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi dengan kata kunci "map", fungsi dapat digunakan untuk vektor x.
Secara internal, fungsi dipanggil untuk semua nilai x satu per satu, dan
hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameter.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi tersebut dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, Anda juga dapat menggunakan parameter yang ditugaskan secara eksplisit.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin menggunakan fungsi untuk vektor di satu tempat, dan untuk elemen tunggal
di tempat lain. Ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$b^2-a\,b+b+a^2$$$$y^2-x\,y+y+x^2$$Fungsi simbolik semacam ini dapat digunakan untuk variabel simbolik.


Namun fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat pula fungsi yang murni simbolik, yang tidak dapat digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$y^4-6\,x^2\,y^2+x^4$$$$0$$Tentu saja, fungsi ini dapat digunakan dalam ekspresi simbolik atau dalam definisi
fungsi simbolik lainnya.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasan:


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi murni simbolik.


# Menyelesaikan Ekspresi (Solving Expressions)

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat menggunakan fungsi
solve(). Fungsi ini membutuhkan nilai awal untuk memulai pencarian. Secara internal,
solve() menggunakan metode sekran (secant method).


\>solve("x^2-2",1)


    1.41421356237

Ini juga bekerja untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c
 \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita mencari titik di mana nilai polinomial sama dengan 2. Dalam solve(), nilai
target bawaan y=0 dapat diubah dengan penugasan variabel.
Kita menggunakan y=2 dan mengeceknya dengan mengevaluasi polinomial pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik akan mengembalikan daftar solusi.
Kita menggunakan pemecah simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numerik adalah dengan mengevaluasi solusi tersebut
secara numerik seperti halnya ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik pada ekspresi lain, cara termudah adalah
dengan operator "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$\frac{\left(\sqrt{5}-1\right)^2}{4}$$$$0$$Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan vektor
persamaan dan pemecah simbolik solve(). Jawabannya berupa daftar dari daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  , 
 \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat mengakses variabel global. Namun sering kali kita ingin menggunakan
parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke f() adalah dengan menggunakan daftar berisi
nama fungsi dan parameternya (cara lainnya adalah menggunakan parameter titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Ini juga bekerja pada ekspresi. Namun pada kasus tersebut, elemen daftar yang bernama harus
digunakan. (Penjelasan lebih lanjut tentang daftar ada di tutorial tentang sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak dapat melakukannya sendiri secara langsung,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1
  \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0
  \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\> ...  
\>   $&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)
  \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9
  \right] $$# Bahasa Matriks (The Matrix Language)

Dokumentasi inti EMT memuat pembahasan terperinci mengenai
bahasa matriks Euler.


Vektor dan matriks dimasukkan menggunakan kurung siku, elemen dipisahkan dengan
koma, dan baris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinyatakan dengan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Poin utama dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja
elemen demi elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen. Hal yang sama
berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan berupa vektor atau skalar, operan tersebut diekspansi (dilebarkan)
secara alami.


\>2\*A


                2             4 
                6             8 

Contoh: jika operannya adalah vektor kolom, elemen-elemennya akan diterapkan pada
seluruh baris dari A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operannya adalah vektor baris, operan diterapkan pada seluruh kolom dari A.


\>A\*[2,3]


                2             6 
                6            12 

Seseorang dapat membayangkan perkalian ini seolah-olah vektor baris v telah
diduplikasi untuk membentuk matriks dengan ukuran yang sama seperti A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Ini juga berlaku untuk dua vektor di mana yang satu berupa vektor baris dan yang
lainnya vektor kolom. Kita menghitung i*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5
dengan hasil transposisinya. Bahasa matriks Euler secara otomatis
menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Contohnya, kita dapat menghitung jumlah elemen yang memenuhi kondisi tertentu
dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa kesamaan.


Kita mendapatkan vektor 0 dan 1, di mana 1 menyatakan benar (true).


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor tersebut, fungsi "nonzeros" memilih elemen-elemen yang bukan nol.


Dalam hal ini, kita mendapatkan indeks dari semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan nilai-nilai yang sesuai
pada t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat dari angka 1 sampai 1000, yang
bernilai 5 modulo 11 dan 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat (integer). EMT menggunakan
titik kambang presisi ganda (double precision) secara internal. Namun demikian, ini sangat berguna.


Kita dapat memeriksa keperimaan (apakah bilangan prima). Mari kita cari berapa banyak bentuk kuadrat ditambah 1
yang merupakan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, terdapat fungsi
mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen-elemen yang bukan nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk mengatur elemen-elemen ke suatu nilai tertentu.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengatur elemen-elemen pada indeks tersebut ke nilai entri matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan dimungkinkan untuk mengambil elemen-elemen tersebut ke dalam vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai minimal dan
maksimal pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakannya untuk mengambil nilai maksimal pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Ini tentu saja sama hasilnya dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun dengan mget(), kita dapat mengekstrak indeks dan menggunakan informasi ini
untuk mengambil elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lainnya (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lainnya. Jika keduanya
tidak memiliki jumlah kolom yang sama, matriks yang lebih pendek akan diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menggabungkan matriks di samping matriks lain secara berdampingan, jika keduanya
memiliki jumlah baris yang sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika jumlah baris keduanya tidak sama, matriks yang lebih pendek diisi dengan 0.


Ada pengecualian untuk aturan ini. Bilangan real yang digabungkan ke matriks
akan digunakan sebagai kolom yang diisi dengan bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Dimungkinkan untuk membuat matriks dari vektor baris dan kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama dari hal ini adalah menginterpretasikan vektor ekspresi untuk
vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, terdapat fungsi length().


\>length(2:10)


    9

Terdapat banyak fungsi lain yang menghasilkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan vektor dengan angka selain 1,
gunakan perintah berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks dengan angka acak juga dapat dihasilkan dengan random (distribusi seragam)
atau normal (distribusi Gauss).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut fungsi berguna lainnya yang menyusun ulang elemen-elemen matriks
ke bentuk matriks baru.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan fungsi redim dan dup untuk
menulis fungsi rep(), yang mengulang suatu vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menduplikasi elemen-elemen dari vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalikkan urutan baris atau
kolom dari matriks. Fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen-elemen dengan
indeks pada i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen dalam
v, bukan nilai dari elemen tersebut. Jika Anda ingin menghapus nilai elemen tertentu, Anda
perlu menemukan indeks elemennya terlebih dahulu. Fungsi indexof(v,x) dapat digunakan
untuk mencari elemen x dalam vektor terurut v.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, memasukkan indeks di luar jangkauan (seperti 0),
indeks ganda, atau indeks tidak terurut tidak menyebabkan kesalahan.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Terdapat beberapa fungsi khusus untuk mengatur diagonal atau membuat
matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) dengan nilai 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A secara langsung. Kita mendapatkan matriks baru sebagai
hasil dari setdiag().


Berikut adalah fungsi yang mengembalikan matriks tri-diagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal dari matriks juga dapat diekstrak dari matriks tersebut. Untuk
mensimulasikannya, kita menyusun ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengekstrak diagonal utamanya.


\>d=getdiag(A,0)


    [1,  5,  9]

Contoh: Kita dapat membagi matriks dengan diagonalnya. Bahasa matriks
memastikan bahwa vektor kolom d diterapkan pada matriks baris demi
baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi (Vectorization)

Hampir semua fungsi di Euler dapat bekerja untuk input berupa matriks dan vektor,
kapan pun hal ini memungkinkan.


Contohnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen dari
vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Jadi Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah satu cara untuk membuat plot
fungsi (alternatifnya menggunakan ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi
dapat dihasilkan dengan mudah.


Pada contoh berikut, kita menghasilkan vektor nilai t[i] dengan jarak
0.1 dari -1 sampai 1. Kemudian kita menghasilkan vektor nilai dari fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT mengekspansi operator untuk skalar, vektor, dan matriks secara alami.


Contoh: vektor kolom dikali vektor baris diekspansi menjadi matriks saat suatu operator
diterapkan. Pada contoh berikut, v' adalah vektor transposisi (vektor kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa ini sangat berbeda dengan perkalian matriks. Perkalian
matriks dinyatakan dengan titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara bawaan, vektor baris dicetak dalam format ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A'
menyatakan transposisi. Matriks 1x1 dapat digunakan sama seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk melakukan transposisi matriks, kita menggunakan tanda petik tunggal (apostrof).


\>v=1:4; v'


                1 
                2 
                3 
                4 

Sehingga kita dapat menghitung matriks A dikali vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dengan v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung norma dari v kuadrat untuk vektor baris v. Hasilnya adalah
vektor 1x1, yang bekerja seperti bilangan real.


\>v.v'


    30

Terdapat juga fungsi norm (bersama dengan banyak fungsi Aljabar
Linier lainnya).


\>norm(v)^2


    30

Operator dan fungsi mematuhi bahasa matriks Euler.


Berikut ringkasan aturannya:


* 
Fungsi yang diterapkan pada vektor atau matriks akan diterapkan pada setiap elemen.


* 
Operator yang beroperasi pada dua matriks dengan ukuran sama diterapkan secara berpasangan pada
* elemen-elemen matriks tersebut.


* 
Jika kedua matriks memiliki dimensi yang berbeda, keduanya diekspansi secara rasional
* sehingga memiliki ukuran yang sama.


Contoh: nilai skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen
dari vektor. Atau matriks dikali vektor (dengan *, bukan .) mengekspansi vektor ke
ukuran matriks dengan menduplikasikannya.


Berikut adalah kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih rumit. Vektor baris dikali vektor kolom mengekspansi
keduanya dengan cara menduplikasi.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar menggunakan perkalian matriks, bukan *!


\>v.v'


    14

Terdapat banyak sekali fungsi untuk matriks. Berikut daftar singkatnya. Anda sebaiknya berkonsultasi
dengan dokumentasi untuk informasi lebih lanjut mengenai perintah-perintah ini:


  sum,prod menghitung jumlah dan hasil kali baris  
  cumsum,cumprod melakukan hal yang sama secara kumulatif  
  menghitung nilai ekstrem dari setiap baris  
  extrema mengembalikan vektor berisi informasi ekstrem  
  diag(A,i) mengembalikan diagonal ke-i  
  setdiag(A,i,v) mengatur diagonal ke-i  
  id(n) matriks identitas  
  det(A) determinan  
  charpoly(A) polinomial karakteristik  
  eigenvalues(A) nilai eigen  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris dengan jarak sama, secara opsional dengan ukuran
langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, terdapat operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen matriks dirujuk dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor tersebut. Untuk
matriks, ini mengembalikan seluruh baris ke-i dari matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks dapat pula berupa vektor baris dari indeks. Tanda : menyatakan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah mengosongkan indeks sama sekali.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk tujuan vektorisasi, elemen matriks dapat diakses seolah-olah
berupa vektor.


\>A{4}


    4

Matriks juga dapat diratakan (flattened) menggunakan fungsi redim(). Ini diimplementasikan
dalam fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita atur ulang ke format bawaan, dan
hitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut diukur dalam
radian secara bawaan.


\>defformat; w=0Â°:45Â°:360Â°; w=w'; deg(w)


    Variable Â not found!
    Error in degree
    Error in:
    defformat; w=0Â°:45Â°:360Â°; w=w'; deg(w) ...
                       ^

Sekarang kita menambahkan kolom-kolom ke matriks.


\>M = deg(w)|w|cos(w)|sin(w)


    Wrong argument.
    Cannot use a string matrix here.
    
    Try "trace errors" to inspect local variables after errors.
    deg:
        return x/pi*180;
    Error in:
    M = deg(w)|w|cos(w)|sin(w) ...
              ^

Dengan menggunakan bahasa matriks, kita dapat menghasilkan beberapa tabel untuk beberapa
fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk i dari 1 sampai n. Kita memperoleh matriks,
di mana setiap baris adalah tabel dari t^i untuk satu nilai i. Masing-masing matriks memiliki
elemen:


Fungsi yang tidak bekerja untuk input vektor sebaiknya "divektorisasi". Ini
dapat dicapai dengan kata kunci "map" pada definisi fungsi. Kemudian
fungsi akan dievaluasi untuk setiap elemen dari parameter vektor.


Pengintegralan numerik integrate() hanya bekerja untuk batas interval skalar.
Jadi kita perlu memvektorisasikannya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi. Fungsi sekarang akan bekerja
untuk vektor bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Sub-Matriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses seluruh baris dari matriks.


\>A[2]


    [4,  5,  6]

Dalam kasus vektor baris atau kolom, ini mengembalikan satu elemen dari
vektor tersebut.


\>v=1:3; v[2]


    2

Untuk memastikan Anda mendapatkan baris pertama untuk matriks 1xn maupun mxn,
tentukan seluruh kolom menggunakan indeks kedua yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa vektor indeks, Euler akan mengembalikan
baris-baris yang sesuai dari matriks tersebut.


Di sini kita menginginkan baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks. Secara tepatnya, kita
tidak mengubah A di sini, melainkan menghitung versi A yang diurutkan ulang.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks ini bekerja untuk kolom juga.


Contoh ini memilih semua baris dari A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat memperoleh baris terakhir dari A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan menugaskan suatu nilai ke sub-matriks dari A.
Ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menugaskan suatu nilai ke satu baris dari A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat menugaskan nilai ke sub-matriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks di luar batas akan mengembalikan matriks kosong, atau
pesan kesalahan, tergantung pada pengaturan sistem. Pengaturan bawaannya adalah pesan
kesalahan. Ingatlah bahwa indeks negatif dapat digunakan untuk
mengakses elemen matriks dihitung dari belakang.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan (Sorting and Shuffling)

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks dari vektor yang telah diurutkan pada vektor
aslinya. Ini dapat digunakan untuk mengurutkan ulang vektor lain dengan cara yang
sama.


Mari kita acak suatu vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks memuat urutan v yang sesuai.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Ini bekerja untuk vektor string juga.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang Anda lihat, posisi entri ganda sifatnya agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut dari elemen-elemen unik pada suatu
vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linier (Linear Algebra)

EMT memiliki banyak fungsi untuk menyelesaikan sistem linier, sistem jarang (sparse systems), atau
masalah regresi.


Untuk sistem linier Ax=b, Anda dapat menggunakan algoritma Gauss, matriks invers,
atau pencocokan linier (linear fit). Operator A\b menggunakan versi dari algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita membuat matriks 200x200 dan jumlah baris-barisnya.
Kemudian kita selesaikan Ax=b menggunakan matriks invers. Kita mengukur kesalahan sebagai
deviasi maksimal semua elemen dari 1, yang tentu saja merupakan solusi
yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, pencocokan linier meminimalkan norma dari
kesalahan Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan dari matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik (Symbolic Matrices)

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan untuk masalah aljabar linier sederhana.
Kita dapat mendefinisikan matriks untuk Euler dan Maxima dengan &amp;:=, dan kemudian menggunakannya
dalam ekspresi simbolik.
Bentuk biasa [...] untuk mendefinisikan matriks dapat digunakan di Euler untuk mendefinisikan matriks
simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks ini dapat digunakan dalam ekspresi simbolik
lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai eigen juga dapat dihitung secara otomatis. Hasilnya adalah
vektor dengan dua vektor berisi nilai eigen dan kelipatannya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengekstrak vektor eigen tertentu memerlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi di Euler secara numerik seperti halnya
ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan "with".


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris matriks simbolik bekerja persis seperti pada matriks
numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Ekspresi simbolik dapat memuat penugasan nilai. Dan hal itu akan mengubah
matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Terdapat fungsi-fungsi simbolik di Maxima untuk membuat vektor dan matriks.
Untuk hal ini, silakan merujuk pada dokumentasi Maxima atau pada tutorial
tentang Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut
mengenai Maxima, lihat bagian pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi ampuh xinv(), yang melakukan kalkulasi lebih mendalam
dan memperoleh hasil yang lebih eksak.


Perhatikan bahwa dengan &amp;:= matriks B telah didefinisikan sebagai matriks simbolik pada
ekspresi simbolik dan sebagai numerik pada ekspresi numerik. Sehingga kita
dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Contoh: nilai eigen dari A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial Maxima untuk detail mengenai hal ini.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Nilai Numerik dalam Ekspresi Simbolik

Ekspresi simbolik sejatinya hanyalah string yang memuat suatu ekspresi. Jika kita
ingin mendefinisikan nilai baik untuk ekspresi simbolik maupun untuk ekspresi
numerik, kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih terdapat perbedaan antara bentuk numerik dan simbolik.
Saat mentransfer matriks ke bentuk simbolik, pendekatan pecahan
untuk bilangan real akan digunakan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindari hal ini, terdapat fungsi "mxmset(variable)".


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat menghitung dengan bilangan titik kambang, dan bahkan dengan
bilangan titik kambang presisi tinggi (bigfloat) hingga 32 digit. Namun evaluasi
kinerjanya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.4142135623730950488016887242097_B \times 10^{0}$$$$1.414213562373095$$Presisi dari bilangan bigfloat tersebut dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun menggunakan
"@var".


Perhatikan bahwa hal ini hanya diperlukan jika variabel tersebut telah didefinisikan
dengan ":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Suku Bunga (Interest Rates)

Di bawah ini, kita menggunakan Euler Math Toolbox (EMT) untuk menghitung suku bunga.
Kita melakukannya secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat digunakan untuk
menyelesaikan masalah kehidupan nyata.


Andaikan Anda memiliki modal awal sebesar 5000 (misalnya dalam Dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga sebesar 3% per tahun. Mari kita tambahkan satu tingkat bunga sederhana
dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga memahami sintaks berikut.


\>K+K\*3%


    5150

Namun lebih mudah untuk menggunakan faktor berikut:


\>q=1+3%, K\*q


    1.03
    5150

Untuk jangka waktu 10 tahun, kita dapat mengalikan faktor-faktor tersebut dan mendapatkan nilai akhir
menggunakan bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, kita dapat mengatur format tampilan hingga 2 digit di belakang koma desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil yang telah dibulatkan ke 2 digit desimal dalam kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 hingga tahun ke-9? Untuk
hal ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menuliskan perulangan (looping),
melainkan cukup memasukkan:


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 mengembalikan sebuah vektor
bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat diterapkan pada vektor elemen
demi elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

merupakan vektor faktor dari q^0 hingga q^10. Vektor ini dikalikan dengan K, dan kita memperoleh
vektor nilai modal.


\>VK=K\*q^(0:10);


Tentu saja, cara yang realistis untuk menghitung suku bunga ini adalah dengan
membulatkannya ke sen terdekat setelah setiap tahun. Mari kita tambahkan fungsi untuk hal ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil tersebut, dengan pembulatan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, sehingga kita harus melakukan perulangan untuk
tiap-tiap tahun. Euler menyediakan banyak solusi untuk hal ini.


Cara termudah adalah fungsi iterate, yang mengiterasi fungsi yang diberikan sejumlah
kali tertentu.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan tampilan yang rapi menggunakan format tempat desimal tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mengakses elemen tertentu dari vektor, kita menggunakan indeks dalam kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

# Contoh Contoh Soal

Soal Penyederhanaan Eksponen (No. 45 - 50)


45:


\>$&((3\*m^4)^3)\*((2\*m^(-5))^4)


$$\frac{432}{m^8}$$46:


\>$& (4\*n^(-1))^2 \* (2\*n^3)^3


$$128\,n^7$$47:


\>$& ((2\*x^(-3)\*y^7)/(z^(-1)))^3


$$\frac{8\,y^{21}\,z^3}{x^9}$$48:


\>$& ((3\*x^5\*y^(-8))/(z^(-2)))^4


$$\frac{81\,x^{20}\,z^8}{y^{32}}$$49:


\>$& ((24\*a^10\*b^(-8)\*c^7)/(12\*a^6\*b^(-3)\*c^5))^(-5)


$$\frac{b^{25}}{32\,a^{20}\,c^{10}}$$50:


\>$& ((125\*p^12\*q^(-14)\*r^22)/(25\*p^8\*q^6\*r^(-15)))^(-4)


$$\frac{q^{80}}{223007451985306231415357182726483615059804160000\,p^{
 16}}$$