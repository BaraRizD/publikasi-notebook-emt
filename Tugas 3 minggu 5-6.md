# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan grafik 2D dengan
software EMT. EMT menyediakan fungsi plot2d() untuk menggambar berbagai kurva dan grafik
dua dimensi (2D).


 ** Plot Dasar


Terdapat fungsi-fungsi plot yang sangat mendasar. Ada koordinat layar, yang selalu
berkisar dari 0 hingga 1024 pada setiap sumbu, tidak peduli apakah layar berbentuk persegi
atau tidak. Dan ada koordinat plot, yang dapat diatur dengan setplot(). Pemetaan antara
kedua koordinat tersebut bergantung pada jendela plot saat ini. Misalnya, fungsi bawaan
shrinkwindow() menyisakan ruang untuk label sumbu dan judul plot.


Pada contoh berikut, kita hanya menggambar beberapa garis acak dengan berbagai warna.
Untuk detail mengenai fungsi-fungsi ini, pelajari fungsi inti (core functions) dari EMT.


\>clg; // membersihkan layar

\>window(0,0,1024,1024); // menggunakan seluruh jendela

\>setplot(0,1,0,1); // mengatur koordinat plot

\>hold on; // memulai mode timpa (overwrite)

\>n=100; X=random(n,2); Y=random(n,2);  // mendapatkan titik-titik acak

\>colors=rgb(random(n),random(n),random(n)); // mendapatkan warna-warna acak

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // menggambar plot

\>hold off; // mengakhiri mode timpa

\>insimg; // menyisipkan gambar ke notebook


![images/Tugas%203%20minggu%205-6-001.png](images/Tugas%203%20minggu%205-6-001.png)

\>reset;


Grafik perlu ditahan (hold), karena perintah plot() akan membersihkan jendela plot.


Untuk menghapus semua yang telah kita lakukan, kita menggunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah perintah plot2d() diakhiri dengan titik koma (;),
kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan (inset) di dalam plot
lain. Hal ini dilakukan dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan
bahwa jendela ini tidak menyediakan ruang untuk label sumbu di luar jendela plot. Kita
harus menambahkan margin sesuai kebutuhan. Perhatikan bahwa kita menyimpan dan memulihkan
jendela penuh, serta menahan plot saat ini selagi kita menggambar plot sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/Tugas%203%20minggu%205-6-002.png](images/Tugas%203%20minggu%205-6-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar (figure) dicapai dengan cara yang sama. Terdapat fungsi
utilitas figure() untuk keperluan ini.


## Aspek Plot

Plot bawaan menggunakan jendela plot berbentuk persegi. Anda dapat mengubahnya dengan
fungsi aspect(). Jangan lupa untuk mereset aspeknya setelah selesai. Anda juga dapat
mengubah pengaturan bawaan ini di menu dengan "Set Aspect" ke rasio aspek tertentu atau
ke ukuran jendela grafik saat ini.


Namun, Anda juga dapat mengubahnya hanya untuk satu plot. Untuk ini, ukuran area plot
saat ini diubah, dan jendela diatur sedemikian rupa sehingga label memiliki ruang yang
cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/Tugas%203%20minggu%205-6-003.png](images/Tugas%203%20minggu%205-6-003.png)

\>aspect();

\>reset;


Fungsi reset() memulihkan pengaturan bawaan plot termasuk rasio aspeknya.


 * Plot 2D di Euler


EMT Math Toolbox memiliki fitur plot dalam 2D, baik untuk data maupun fungsi. EMT
menggunakan fungsi plot2d. Fungsi ini dapat memplot fungsi dan data.


Dimungkinkan juga untuk melakukan plot di Maxima menggunakan Gnuplot atau di Python
menggunakan Math Plot Lib.


Euler dapat membuat plot 2D dari:


* 
ekspresi
*  - fungsi, variabel, atau kurva berparameter,
*  - vektor nilai x-y,
*  - sebaran titik-titik pada bidang,
*  - kurva implisit dengan level atau daerah level,
*  - fungsi kompleks.


Gaya plot mencakup berbagai gaya untuk garis dan titik, diagram batang (bar plot), dan
plot berarsir (shaded plot).


 * Plot Ekspresi atau Variabel


Sebuah ekspresi tunggal dalam "x" (misalnya "4*x^2") atau nama sebuah fungsi (misalnya "f")
menghasilkan grafik dari fungsi tersebut.


Berikut adalah contoh paling dasar, yang menggunakan rentang bawaan dan mengatur rentang y
yang sesuai agar pas dengan plot fungsi tersebut.


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ":", plot akan disisipkan ke
dalam jendela teks. Jika tidak, tekan TAB untuk melihat plot apabila jendela plot tertutup.


\>plot2d("x^2"):


![images/Tugas%203%20minggu%205-6-004.png](images/Tugas%203%20minggu%205-6-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/Tugas%203%20minggu%205-6-005.png](images/Tugas%203%20minggu%205-6-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 30 baris


![images/Tugas%203%20minggu%205-6-006.png](images/Tugas%203%20minggu%205-6-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot
menggunakan sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah
rentang nilai X dan Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di
belakang ekspresi yang digambar.


Rentang plot diatur dengan parameter yang ditetapkan berikut ini:


* 
a,b: rentang-x (bawaan -2,2)
*  - c,d: rentang-y (bawaan: menyesuaikan skala dengan nilai)
*  - r: sebagai alternatif, radius di sekitar pusat plot
*  - cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/Tugas%203%20minggu%205-6-007.png](images/Tugas%203%20minggu%205-6-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/Tugas%203%20minggu%205-6-008.png](images/Tugas%203%20minggu%205-6-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/Tugas%203%20minggu%205-6-009.png](images/Tugas%203%20minggu%205-6-009.png)

Alternatif selain titik dua adalah perintah insimg(lines), yang menyisipkan plot yang
menempati sejumlah baris teks yang ditentukan.


Di dalam pengaturan opsi, plot dapat diatur agar muncul:


* 
di jendela terpisah yang ukurannya dapat diubah,
*  - di dalam jendela notebook.


Lebih banyak gaya dapat dicapai dengan perintah plot tertentu.


Bagaimanapun, tekan tombol tabulator (TAB) untuk melihat plot, jika tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada contoh ini,
kita memplot x^1 hingga x^4 ke dalam 4 bagian jendela. figure(0) mereset ke jendela bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/Tugas%203%20minggu%205-6-010.png](images/Tugas%203%20minggu%205-6-010.png)

Di dalam plot2d(), tersedia gaya alternatif dengan grid=x. Sebagai gambaran umum, kita
menampilkan berbagai gaya kisi (grid) dalam satu gambar (lihat di bawah untuk perintah
figure()). Gaya grid=0 tidak disertakan. Gaya tersebut tidak menampilkan kisi maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/Tugas%203%20minggu%205-6-011.png](images/Tugas%203%20minggu%205-6-011.png)

Jika argumen untuk plot2d() adalah sebuah ekspresi yang diikuti oleh empat angka, maka
angka-angka tersebut merupakan rentang x dan y untuk plot tersebut.


Sebagai alternatif, a, b, c, d dapat ditentukan sebagai parameter yang ditetapkan seperti
a=... dan seterusnya.


Pada contoh berikut, kita mengubah gaya kisi, menambahkan label, dan menggunakan label
vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/Tugas%203%20minggu%205-6-012.png](images/Tugas%203%20minggu%205-6-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/Tugas%203%20minggu%205-6-013.png](images/Tugas%203%20minggu%205-6-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke dalam jendela teks disimpan di direktori
yang sama dengan notebook, secara bawaan di dalam subdirektori bernama "images". Gambar-gambar
tersebut juga digunakan oleh fitur ekspor HTML.


Anda cukup menandai gambar mana pun dan menyalinnya ke papan klip (clipboard) dengan Ctrl-C.
Tentu saja, Anda juga dapat mengekspor grafik saat ini dengan fungsi-fungsi di menu File.


Fungsi atau ekspresi dalam plot2d dievaluasi secara adaptif. Untuk kecepatan lebih tinggi,
matikan plot adaptif dengan &lt;adaptive dan tentukan jumlah subinterval dengan n=... Hal ini
seharusnya hanya diperlukan pada kasus-kasus yang jarang terjadi.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/Tugas%203%20minggu%205-6-014.png](images/Tugas%203%20minggu%205-6-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/Tugas%203%20minggu%205-6-015.png](images/Tugas%203%20minggu%205-6-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d menangkap galat ini, dan
mulai menggambar plot segera setelah fungsi terdefinisi. Hal ini berlaku untuk semua
fungsi yang mengembalikan nilai NAN di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/Tugas%203%20minggu%205-6-016.png](images/Tugas%203%20minggu%205-6-016.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis sehingga hasilnya
adalah jendela plot berbentuk persegi. Perhatikan bahwa secara bawaan, Euler menggunakan
ruang persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/Tugas%203%20minggu%205-6-017.png](images/Tugas%203%20minggu%205-6-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/Tugas%203%20minggu%205-6-018.png](images/Tugas%203%20minggu%205-6-018.png)

Jika Anda membutuhkan lebih banyak ruang untuk label y, panggil shrinkwindow() dengan parameter
smaller, atau tetapkan nilai positif untuk "smaller" di dalam plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/Tugas%203%20minggu%205-6-019.png](images/Tugas%203%20minggu%205-6-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai ekspresi string sederhana.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/Tugas%203%20minggu%205-6-020.png](images/Tugas%203%20minggu%205-6-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // mendefinisikan ekspresi

\>plot2d(expr,-2,2): // memplot dari -2 hingga 2


![images/Tugas%203%20minggu%205-6-021.png](images/Tugas%203%20minggu%205-6-021.png)

\>plot2d(expr,r=1,thickness=2): // memplot dalam persegi di sekitar (0,0)


![images/Tugas%203%20minggu%205-6-022.png](images/Tugas%203%20minggu%205-6-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // menambahkan plot lain


![images/Tugas%203%20minggu%205-6-023.png](images/Tugas%203%20minggu%205-6-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // memplot dalam persegi panjang


![images/Tugas%203%20minggu%205-6-024.png](images/Tugas%203%20minggu%205-6-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // menjaga plot tetap persegi


![images/Tugas%203%20minggu%205-6-025.png](images/Tugas%203%20minggu%205-6-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/Tugas%203%20minggu%205-6-026.png](images/Tugas%203%20minggu%205-6-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/Tugas%203%20minggu%205-6-027.png](images/Tugas%203%20minggu%205-6-027.png)

# Fungsi dalam Satu Parameter

Fungsi pembuat plot terpenting untuk plot bidang datar adalah plot2d(). Fungsi ini
diimplementasikan dalam bahasa Euler di dalam file "plot.e", yang dimuat saat program
dimulai.


Berikut adalah beberapa contoh penggunaan fungsi. Seperti biasa di EMT, pada fungsi yang
bekerja untuk fungsi atau ekspresi lain, Anda dapat meneruskan parameter tambahan (selain x)
yang bukan merupakan variabel global ke fungsi tersebut menggunakan parameter titik koma
atau dengan koleksi panggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // mendefinisikan sebuah fungsi

\>a=0.3; plot2d("f",0,1;a): // memplot dengan a=0.3


![images/Tugas%203%20minggu%205-6-028.png](images/Tugas%203%20minggu%205-6-028.png)

\>plot2d("f",0,1;0.4): // memplot dengan a=0.4


![images/Tugas%203%20minggu%205-6-029.png](images/Tugas%203%20minggu%205-6-029.png)

\>plot2d({{"f",0.2}},0,1): // memplot dengan a=0.2


![images/Tugas%203%20minggu%205-6-030.png](images/Tugas%203%20minggu%205-6-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // memplot dengan b=0.1


![images/Tugas%203%20minggu%205-6-031.png](images/Tugas%203%20minggu%205-6-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/Tugas%203%20minggu%205-6-032.png](images/Tugas%203%20minggu%205-6-032.png)

Berikut adalah ringkasan fungsi-fungsi yang dapat diterima:


* 
ekspresi atau ekspresi simbolik dalam x
*  - fungsi atau fungsi simbolik berdasarkan nama seperti "f"
*  - fungsi simbolik cukup dengan namanya saja f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, namanya saja sudah
dapat digunakan.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/Tugas%203%20minggu%205-6-033.png](images/Tugas%203%20minggu%205-6-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya saja sudah cukup untuk
memplotnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/Tugas%203%20minggu%205-6-034.png](images/Tugas%203%20minggu%205-6-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/Tugas%203%20minggu%205-6-035.png](images/Tugas%203%20minggu%205-6-035.png)

Untuk gaya garis terdapat berbagai pilihan.


* 
style="...". Pilih dari "-", "--", "-.", ".", ".-.", "-.-".
*  - color: Lihat di bawah untuk pilihan warna.
*  - thickness: Nilai bawaannya adalah 1.


Warna dapat dipilih sebagai salah satu warna bawaan, atau sebagai warna RGB.


* 
0..15: indeks warna bawaan.
*  - konstanta warna: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow
*  - rgb(red,green,blue): parameternya adalah bilangan real dalam rentang [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/Tugas%203%20minggu%205-6-036.png](images/Tugas%203%20minggu%205-6-036.png)

Berikut adalah tampilan warna-warna yang telah ditentukan sebelumnya di EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/Tugas%203%20minggu%205-6-037.png](images/Tugas%203%20minggu%205-6-037.png)

Namun Anda dapat menggunakan warna apa saja.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/Tugas%203%20minggu%205-6-038.png](images/Tugas%203%20minggu%205-6-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Memplot lebih dari satu fungsi (multifungsi) ke dalam satu jendela dapat dilakukan dengan
berbagai cara. Salah satu metodenya adalah menggunakan &gt;add untuk beberapa pemanggilan
plot2d pada semua pemanggilan kecuali yang pertama. Kita sudah menggunakan fitur ini pada
contoh-contoh di atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/Tugas%203%20minggu%205-6-039.png](images/Tugas%203%20minggu%205-6-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/Tugas%203%20minggu%205-6-040.png](images/Tugas%203%20minggu%205-6-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/Tugas%203%20minggu%205-6-041.png](images/Tugas%203%20minggu%205-6-041.png)

Kita menambahkan titik potong beserta labelnya (pada posisi "cl" untuk tengah kiri / center
left), dan menyisipkan hasilnya ke dalam notebook. Kita juga menambahkan judul pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/Tugas%203%20minggu%205-6-042.png](images/Tugas%203%20minggu%205-6-042.png)

Pada demo berikut, kita memplot fungsi sinc(x)=sin(x)/x beserta ekspansi Taylor ke-8 dan
ke-16 miliknya. Kita menghitung ekspansi ini menggunakan Maxima melalui ekspresi simbolik.


 Plot ini dilakukan dalam perintah multi-baris berikut dengan tiga kali pemanggilan plot2d().
Pemanggilan kedua dan ketiga memiliki flag &gt;add yang diaktifkan, yang membuat plot-plot
tersebut menggunakan rentang sebelumnya.


Kita menambahkan kotak label yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$// latex: \frac{x^4}{120}-\frac{x^2}{6}+1


\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/Tugas%203%20minggu%205-6-044.png](images/Tugas%203%20minggu%205-6-044.png)

Pada contoh berikut, kita menghasilkan Polinomial Bernstein.


%image% EMT4Plot2D1-045.png
// latex: B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}


\>plot2d("(1-x)^10",0,1); // memplot fungsi pertama

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/Tugas%203%20minggu%205-6-045.png](images/Tugas%203%20minggu%205-6-045.png)

Metode kedua adalah menggunakan sepasang matriks nilai x dan matriks nilai y dengan ukuran
yang sama.


Kita menghasilkan matriks nilai dengan satu Polinomial Bernstein pada setiap barisnya. Untuk
ini, kita cukup menggunakan vektor kolom dari i. Lihatlah pengantar mengenai bahasa matriks
untuk mempelajari detail lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n adalah vektor baris, k adalah vektor kolom

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // sehingga y menjadi sebuah matriks

\>plot2d(x,y):


![images/Tugas%203%20minggu%205-6-046.png](images/Tugas%203%20minggu%205-6-046.png)

Perhatikan bahwa parameter warna (color) dapat berupa vektor. Kemudian setiap warna akan
digunakan untuk masing-masing baris matriks tersebut.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/Tugas%203%20minggu%205-6-047.png](images/Tugas%203%20minggu%205-6-047.png)

Metode lainnya adalah menggunakan vektor ekspresi (string). Anda kemudian dapat menggunakan
larik (array) warna, larik gaya, dan larik ketebalan dengan panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/Tugas%203%20minggu%205-6-048.png](images/Tugas%203%20minggu%205-6-048.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // memplot vektor ekspresi


![images/Tugas%203%20minggu%205-6-049.png](images/Tugas%203%20minggu%205-6-049.png)

Kita bisa mendapatkan vektor semacam itu dari Maxima menggunakan makelist() dan mxm2str().  


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // membuat daftar


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // mendapatkan vektor string dari vektor simbolik


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // memplot fungsi-fungsi


![images/Tugas%203%20minggu%205-6-050.png](images/Tugas%203%20minggu%205-6-050.png)

Alternatif lainnya adalah menggunakan bahasa matriks dari Euler.


Jika sebuah ekspresi menghasilkan matriks fungsi, dengan satu fungsi pada setiap baris,
semua fungsi tersebut akan diplot ke dalam satu plot.


Untuk keperluan ini, gunakan vektor parameter dalam bentuk vektor kolom. Jika larik warna
ditambahkan, warna tersebut akan digunakan untuk setiap baris pada plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/Tugas%203%20minggu%205-6-051.png](images/Tugas%203%20minggu%205-6-051.png)

Ekspresi dan fungsi satu baris dapat membaca variabel global.


Jika Anda tidak dapat menggunakan variabel global, Anda perlu menggunakan fungsi dengan
parameter tambahan, dan meneruskan parameter ini sebagai parameter titik koma.


Berhati-hatilah untuk meletakkan semua parameter yang ditetapkan di bagian akhir perintah
plot2d. Pada contoh ini kita meneruskan a=5 ke fungsi f, yang kita plot dari -10 hingga 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/Tugas%203%20minggu%205-6-052.png](images/Tugas%203%20minggu%205-6-052.png)

Sebagai alternatif, gunakan koleksi yang berisi nama fungsi dan semua parameter tambahan.
Daftar khusus ini disebut koleksi panggilan (call collections), dan merupakan cara yang
disarankan untuk meneruskan argumen ke fungsi yang mana fungsi itu sendiri diteruskan sebagai
argumen ke fungsi lain.


Pada contoh berikut, kita menggunakan perulangan (loop) untuk memplot beberapa fungsi
(lihat tutorial pemrograman mengenai perulangan).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/Tugas%203%20minggu%205-6-053.png](images/Tugas%203%20minggu%205-6-053.png)

Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan bahasa matriks dari EMT.
Setiap baris matriks f(x,a) adalah satu fungsi. Selain itu, kita dapat mengatur warna untuk
setiap baris matriks. Klik dua kali pada fungsi getspectral() untuk melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/Tugas%203%20minggu%205-6-054.png](images/Tugas%203%20minggu%205-6-054.png)

## Label Teks

Dekorasi sederhana dapat berupa:


* 
judul dengan title="..."
*  - label x dan y dengan xl="...", yl="..."
*  - label teks lainnya dengan label("...",x,y)


Perintah label akan memplot teks ke dalam plot saat ini pada koordinat plot (x,y). Perintah
ini juga dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/Tugas%203%20minggu%205-6-055.png](images/Tugas%203%20minggu%205-6-055.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/Tugas%203%20minggu%205-6-056.png](images/Tugas%203%20minggu%205-6-056.png)

Terdapat juga fungsi labelbox(), yang dapat menampilkan daftar fungsi beserta teksnya.
Fungsi ini menerima vektor string dan warna, satu item untuk masing-masing fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/Tugas%203%20minggu%205-6-057.png](images/Tugas%203%20minggu%205-6-057.png)

Kotak label ditambatkan di kanan atas secara bawaan, tetapi &gt;left menambatkannya di kiri
atas. Anda dapat memindahkannya ke tempat mana pun yang Anda suka. Posisi jangkarnya adalah
sudut kanan atas kotak, dan angkanya merupakan pecahan dari ukuran jendela grafik. Lebarnya
bersifat otomatis.


Untuk plot titik, kotak label juga berfungsi. Tambahkan parameter &gt;points, atau vektor
penanda (flag), satu untuk setiap label.


Pada contoh berikut, hanya ada satu fungsi. Jadi kita dapat menggunakan string alih-alih
vektor string. Kita mengatur warna teks menjadi hitam untuk contoh ini.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/Tugas%203%20minggu%205-6-058.png](images/Tugas%203%20minggu%205-6-058.png)

Gaya plot ini juga tersedia di statplot(). Seperti pada plot2d(), warna dapat diatur untuk
setiap baris plot. Terdapat lebih banyak plot khusus untuk keperluan statistik (lihat
tutorial mengenai statistika).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/Tugas%203%20minggu%205-6-059.png](images/Tugas%203%20minggu%205-6-059.png)

Fitur serupa adalah fungsi textbox().


Lebarnya secara bawaan adalah lebar maksimal dari baris-baris teks tersebut. Namun lebarnya
juga dapat diatur oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/Tugas%203%20minggu%205-6-060.png](images/Tugas%203%20minggu%205-6-060.png)

Label teks, judul, kotak label, dan teks lainnya dapat berisi string Unicode (lihat sintaksis
EMT untuk informasi lebih lanjut mengenai string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/Tugas%203%20minggu%205-6-061.png](images/Tugas%203%20minggu%205-6-061.png)

Label pada sumbu x dan y dapat dibuat vertikal, begitu juga dengan sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/Tugas%203%20minggu%205-6-062.png](images/Tugas%203%20minggu%205-6-062.png)

## LaTeX

Anda juga dapat memplot rumus LaTeX jika Anda telah menginstal sistem LaTeX. Saya
merekomendasikan MiKTeX. Jalur (path) ke file biner "latex" dan "dvipng" harus berada di
dalam path sistem, atau Anda harus mengatur LaTeX di menu opsi.


Perhatikan bahwa penguraian (parsing) LaTeX berjalan lambat. Jika Anda ingin menggunakan
LaTeX dalam plot animasi, sebaiknya panggil latex() satu kali sebelum perulangan dan gunakan
hasilnya (berupa gambar dalam matriks RGB).


Pada plot berikut, kita menggunakan LaTeX untuk label x dan y, sebuah label, kotak label,
dan judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/Tugas%203%20minggu%205-6-063.png](images/Tugas%203%20minggu%205-6-063.png)

Sering kali, kita menginginkan jarak yang tidak seragam (non-conformal) dan label teks pada
sumbu x. Kita dapat menggunakan xaxis() dan yaxis() seperti yang akan kita tunjukkan nanti.


Cara termudah adalah membuat plot kosong dengan bingkai menggunakan grid=4, lalu menambahkan
kisi-kisi dengan ygrid() dan xgrid(). Pada contoh berikut, kita menggunakan tiga string LaTeX
untuk label pada sumbu x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/Tugas%203%20minggu%205-6-064.png](images/Tugas%203%20minggu%205-6-064.png)

Tentu saja, fungsi juga dapat digunakan.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu agar fungsi dapat digunakan untuk vektor. Untuk keperluan plot,


 hal ini sebenarnya tidak wajib. Namun untuk menunjukkan bahwa vektorisasi sangat berguna,


 kita menambahkan beberapa titik penting ke plot pada x=-1, x=0, dan x=1.


Pada plot berikut, kita juga memasukkan beberapa kode LaTeX. Kita menggunakannya untuk


 dua label dan sebuah kotak teks. Tentu saja, Anda hanya dapat menggunakan LaTeX jika


 Anda telah menginstal LaTeX dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/Tugas%203%20minggu%205-6-065.png](images/Tugas%203%20minggu%205-6-065.png)

## Interaksi Pengguna

Saat memplot sebuah fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna untuk
memperbesar/memperkecil (zoom) dan menggeser plot menggunakan tombol kursor atau mouse.
Pengguna dapat:


* 
memperbesar/memperkecil dengan + atau -
*  - menggeser plot dengan tombol kursor
*  - memilih jendela plot dengan mouse
*  - mereset tampilan dengan tombol spasi
*  - keluar dengan tombol return (Enter)


Tombol spasi akan mereset plot kembali ke jendela plot semula.


Saat memplot data, flag &gt;user hanya akan menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/Tugas%203%20minggu%205-6-066.png](images/Tugas%203%20minggu%205-6-066.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/Tugas%203%20minggu%205-6-067.png](images/Tugas%203%20minggu%205-6-067.png)

Berikut ini menunjukkan cara interaksi pengguna tingkat lanjut (lihat tutorial mengenai
pemrograman untuk detailnya).


Fungsi bawaan mousedrag() menunggu kejadian mouse atau keyboard. Fungsi ini melaporkan saat
tombol mouse ditekan, mouse digerakkan, atau tombol mouse dilepas, serta penekanan tombol
keyboard. Fungsi dragpoints() memanfaatkan fitur ini, dan memungkinkan pengguna menyeret
(drag) titik mana pun di dalam plot.


Kita memerlukan fungsi plot terlebih dahulu. Sebagai contoh, kita melakukan interpolasi
pada 5 titik dengan polinomial. Fungsi tersebut harus memplot ke dalam area plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma di dalam plot2d (d dan xp), yang diteruskan ke evaluasi
fungsi interp(). Tanpa ini, kita harus menulis fungsi plotinterp() terlebih dahulu dan
mengakses nilainya secara global.


Sekarang kita menghasilkan beberapa nilai acak, dan membiarkan pengguna menyeret titik-titik
tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/Tugas%203%20minggu%205-6-068.png](images/Tugas%203%20minggu%205-6-068.png)

Ada juga fungsi yang memplot fungsi lain yang bergantung pada vektor parameter, dan
memungkinkan pengguna menyesuaikan parameter-parameter tersebut.


Pertama kita membutuhkan fungsi plotnya.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita membutuhkan nama untuk parameter-parameter tersebut, nilai awal, dan matriks
rentang berukuran nx2, serta baris judul (heading) secara opsional.


 Terdapat penggeser (slider) interaktif, yang nilainya dapat diatur oleh pengguna. Fungsi
dragvalues() menyediakan fitur ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/Tugas%203%20minggu%205-6-069.png](images/Tugas%203%20minggu%205-6-069.png)

Dimungkinkan juga untuk membatasi nilai yang digeser hanya pada bilangan bulat. Sebagai
contoh, kita menulis fungsi plot yang memplot polinomial Taylor berderajat n untuk fungsi
kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita mengizinkan derajat n bervariasi dari 0 hingga 20 dalam 20 langkah. Hasil dari
dragvalues() digunakan untuk memplot sketsa dengan nilai n ini, dan menyisipkan plot ke
dalam notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/Tugas%203%20minggu%205-6-070.png](images/Tugas%203%20minggu%205-6-070.png)

Berikut adalah demonstrasi sederhana dari fungsi tersebut. Pengguna dapat menggambar di
atas jendela plot, meninggalkan jejak titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan, EMT menghitung tanda skala (tick) sumbu secara otomatis dan menambahkan label
pada setiap tanda skala. Hal ini dapat diubah dengan parameter grid. Gaya bawaan sumbu dan
label dapat dimodifikasi. Selain itu, label dan judul dapat ditambahkan secara manual. Untuk
mereset ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(1,1);

\> plot2d("x^3-x",grid=0): // tanpa kisi, bingkai, atau sumbu


![images/Tugas%203%20minggu%205-6-071.png](images/Tugas%203%20minggu%205-6-071.png)

\>plot2d("x^3-x",grid=1): // sumbu x-y


![images/Tugas%203%20minggu%205-6-072.png](images/Tugas%203%20minggu%205-6-072.png)

\>plot2d("x^3-x",grid=2): // tanda skala bawaan


![images/Tugas%203%20minggu%205-6-073.png](images/Tugas%203%20minggu%205-6-073.png)

\>plot2d("x^3-x",grid=3): // sumbu x-y dengan label di dalam


![images/Tugas%203%20minggu%205-6-074.png](images/Tugas%203%20minggu%205-6-074.png)

\>plot2d("x^3-x",grid=4): // tanpa tanda skala, hanya label


![images/Tugas%203%20minggu%205-6-075.png](images/Tugas%203%20minggu%205-6-075.png)

\> plot2d("x^3-x",grid=5): // bawaan, tetapi tanpa margin


![images/Tugas%203%20minggu%205-6-076.png](images/Tugas%203%20minggu%205-6-076.png)

\>plot2d("x^3-x",grid=6): // hanya sumbu


![images/Tugas%203%20minggu%205-6-077.png](images/Tugas%203%20minggu%205-6-077.png)

\>plot2d("x^3-x",grid=7): // hanya sumbu, tanda skala pada sumbu


![images/Tugas%203%20minggu%205-6-078.png](images/Tugas%203%20minggu%205-6-078.png)

\>plot2d("x^3-x",grid=9): // bawaan, tanda skala kecil di dalam


![images/Tugas%203%20minggu%205-6-079.png](images/Tugas%203%20minggu%205-6-079.png)

\>plot2d("x^3-x",grid=10): // tanpa tanda skala, hanya sumbu


![images/Tugas%203%20minggu%205-6-080.png](images/Tugas%203%20minggu%205-6-080.png)

\> figure(0):


![images/Tugas%203%20minggu%205-6-081.png](images/Tugas%203%20minggu%205-6-081.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mengatur warna bingkai menjadi biru.


Jika Anda menginginkan tanda skala sendiri, Anda dapat menggunakan style=0, dan menambahkan
semuanya nanti.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // memplot

\>frame; xgrid([-1,0,1]); ygrid(0): // menambahkan bingkai dan kisi


![images/Tugas%203%20minggu%205-6-082.png](images/Tugas%203%20minggu%205-6-082.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // mengatur warna teks menjadi hitam

\>title(latex("y=e^x")); // judul di atas plot

\>xlabel(latex("x")); // "x" untuk sumbu-x

\>ylabel(latex("y"),\>vertical); // "y" vertikal untuk sumbu-y

\>label(latex("(0,1)"),0,1,color=blue): // memberi label pada titik


![images/Tugas%203%20minggu%205-6-083.png](images/Tugas%203%20minggu%205-6-083.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/Tugas%203%20minggu%205-6-084.png](images/Tugas%203%20minggu%205-6-084.png)

Teks pada plot dapat diatur dengan label(). Pada contoh berikut, "lc" berarti tengah bawah
(lower center). Ini mengatur posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // menghitung titik minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // menambahkan label di sana


![images/Tugas%203%20minggu%205-6-085.png](images/Tugas%203%20minggu%205-6-085.png)

Terdapat juga kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // fungsi

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // turunan

\>labelbox(["f","f'"],["-","--"],[black,red]): // kotak label


![images/Tugas%203%20minggu%205-6-086.png](images/Tugas%203%20minggu%205-6-086.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/Tugas%203%20minggu%205-6-087.png](images/Tugas%203%20minggu%205-6-087.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/Tugas%203%20minggu%205-6-088.png](images/Tugas%203%20minggu%205-6-088.png)

Untuk kontrol yang lebih leluasa, sumbu x dan sumbu y dapat dibuat secara manual.


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi membutuhkan tempat
untuk label di luar jendela plot. Gunakan shrinkwindow() atau reset() untuk kembali ke
pengaturan bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/Tugas%203%20minggu%205-6-089.png](images/Tugas%203%20minggu%205-6-089.png)

Berikut adalah contoh lain, di mana string Unicode digunakan dan sumbu-sumbu berada di
luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/Tugas%203%20minggu%205-6-090.png](images/Tugas%203%20minggu%205-6-090.png)

# Memplot Data 2D

Jika x dan y adalah vektor data, data ini akan digunakan sebagai koordinat x dan y dari
sebuah kurva. Dalam hal ini, a, b, c, dan d, atau radius r dapat ditentukan, atau jendela
plot akan menyesuaikan secara otomatis dengan data. Sebagai alternatif, &gt;square dapat
diatur untuk mempertahankan rasio aspek persegi.


Memplot sebuah ekspresi hanyalah singkatan dari plot data. Untuk plot data, Anda memerlukan
satu atau lebih baris nilai x, dan satu atau lebih baris nilai y. Dari rentang dan nilai x
tersebut, fungsi plot2d akan menghitung data yang akan diplot, secara bawaan dengan evaluasi
fungsi secara adaptif. Untuk plot titik gunakan "&gt;points", untuk campuran garis dan titik
gunakan "&gt;addpoints".


Namun Anda dapat memasukkan data secara langsung.


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi.
*  - Matriks untuk x dan y diplot baris demi baris.


Berikut adalah contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/Tugas%203%20minggu%205-6-091.png](images/Tugas%203%20minggu%205-6-091.png)

Data juga dapat diplot sebagai titik-titik. Gunakan points=true untuk ini. Plot ini bekerja
seperti poligon, tetapi hanya menggambar titik-titik sudutnya saja.


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#",
* "..#", "#", "|".


Untuk memplot himpunan titik gunakan &gt;points. Jika warnanya berupa vektor warna, setiap titik


 mendapatkan warna yang berbeda. Untuk matriks koordinat dan vektor kolom, warna tersebut
berlaku untuk baris-baris matriks.


 Parameter &gt;addpoints menambahkan titik pada segmen garis untuk plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // garis

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // menambahkan titik


![images/Tugas%203%20minggu%205-6-092.png](images/Tugas%203%20minggu%205-6-092.png)

\>p=polyfit(xdata,ydata,1); // mendapatkan garis regresi

\>plot2d("polyval(p,x)",\>add,color=red): // menambahkan plot garis


![images/Tugas%203%20minggu%205-6-093.png](images/Tugas%203%20minggu%205-6-093.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga dapat memplot kurva atau kurva yang diisi
warna (filled curves).


* 
filled=true mengisi area plot.
*  - style="...": Pilih dari "#", "/", "\", "\/".
*  - fillcolor: Lihat di atas untuk warna yang tersedia.


Warna isian ditentukan oleh argumen "fillcolor", dan parameter opsional &lt;outline mencegah
penggambaran garis batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter untuk kurva

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) dan y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // memplot kurva

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // mengisi kurva

\>figure(0):


![images/Tugas%203%20minggu%205-6-094.png](images/Tugas%203%20minggu%205-6-094.png)

Pada contoh-contoh berikut, kita memplot elips terisi dan dua segi enam terisi menggunakan
kurva tertutup dengan 6 titik dengan gaya isian yang berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/Tugas%203%20minggu%205-6-095.png](images/Tugas%203%20minggu%205-6-095.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/Tugas%203%20minggu%205-6-096.png](images/Tugas%203%20minggu%205-6-096.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/Tugas%203%20minggu%205-6-097.png](images/Tugas%203%20minggu%205-6-097.png)

Contoh lainnya adalah segi tujuh (septagon), yang kita buat dengan 7 titik pada lingkaran
satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/Tugas%203%20minggu%205-6-098.png](images/Tugas%203%20minggu%205-6-098.png)

Berikut ini adalah himpunan nilai maksimal dari empat kondisi linear yang kurang dari atau
sama dengan 3. Ini adalah A[k].v&lt;=3 untuk semua baris A. Untuk mendapatkan sudut yang bagus,
kita menggunakan n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/Tugas%203%20minggu%205-6-099.png](images/Tugas%203%20minggu%205-6-099.png)

Poin utama dari bahasa matriks adalah kemampuannya untuk menghasilkan tabel fungsi dengan
mudah.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


 Sekarang kita memiliki vektor nilai x dan y. plot2d() dapat memplot nilai-nilai ini  
 sebagai kurva yang menghubungkan titik-titik tersebut. Plot ini juga dapat diisi. Dalam  
 kasus ini, hasilnya tampak bagus karena aturan lilitan (winding rule) yang digunakan untuk  
 pengisian warna.  

\>plot2d(x,y,<grid,<frame,\>filled):


![images/Tugas%203%20minggu%205-6-100.png](images/Tugas%203%20minggu%205-6-100.png)

Vektor interval diplot terhadap nilai x sebagai daerah terisi di antara nilai batas bawah


 dan batas atas dari interval tersebut.


Hal ini dapat berguna untuk memplot galat (error) perhitungan. Namun, ini juga dapat


 digunakan untuk memplot galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/Tugas%203%20minggu%205-6-101.png](images/Tugas%203%20minggu%205-6-101.png)

Jika x adalah vektor terurut, dan y adalah vektor interval, maka plot2d akan memplot rentang
interval yang terisi di dalam bidang. Gaya isiannya sama dengan gaya pada poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/Tugas%203%20minggu%205-6-102.png](images/Tugas%203%20minggu%205-6-102.png)

Dimungkinkan untuk mengisi daerah nilai untuk fungsi tertentu. Untuk keperluan ini, level


 harus berupa matriks 2xn. Baris pertama berisi batas bawah dan baris kedua berisi batas


 atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // mendefinisikan ekspresi f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/Tugas%203%20minggu%205-6-103.png](images/Tugas%203%20minggu%205-6-103.png)

 Kita juga dapat mengisi rentang nilai seperti  

%image% EMT4Plot2D1-095.png
// latex: -1 \le (x^2+y^2)^2-x^2+y^2 \le 0.


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/Tugas%203%20minggu%205-6-104.png](images/Tugas%203%20minggu%205-6-104.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/Tugas%203%20minggu%205-6-105.png](images/Tugas%203%20minggu%205-6-105.png)

# Grafik Fungsi Parametrik

Nilai x tidak perlu diurutkan. (x,y) cukup mendeskripsikan sebuah kurva. Jika x diurutkan,
kurva tersebut merupakan grafik dari sebuah fungsi.


Pada contoh berikut, kita memplot spiral


%image% EMT4Plot2D1-098.png
// latex: \gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))


Kita perlu menggunakan titik yang sangat banyak untuk tampilan yang halus atau menggunakan
fungsi adaptive() untuk mengevaluasi ekspresi tersebut (lihat fungsi adaptive() untuk
detail lebih lanjut).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/Tugas%203%20minggu%205-6-106.png](images/Tugas%203%20minggu%205-6-106.png)

Sebagai alternatif, dimungkinkan untuk menggunakan dua ekspresi untuk kurva. Berikut ini
memplot kurva yang sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/Tugas%203%20minggu%205-6-107.png](images/Tugas%203%20minggu%205-6-107.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/Tugas%203%20minggu%205-6-108.png](images/Tugas%203%20minggu%205-6-108.png)

Pada contoh berikutnya, kita memplot kurva


%image% EMT4Plot2D1-102.png
// latex: \gamma(t) = (r(t) \cos(t), r(t) \sin(t))


dengan


%image% EMT4Plot2D1-103.png
// latex: r(t) = 1 + \dfrac{\sin(3t)}{2}.


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/Tugas%203%20minggu%205-6-109.png](images/Tugas%203%20minggu%205-6-109.png)

# Menggambar Grafik Bilangan Kompleks

Larik (array) bilangan kompleks juga dapat diplot. Titik-titik kisinya kemudian akan
dihubungkan. Jika jumlah garis kisi ditentukan (atau vektor 1x2 dari garis kisi) dalam
argumen cgrid, hanya garis kisi tersebut yang akan terlihat.


Matriks bilangan kompleks secara otomatis akan diplot sebagai kisi pada bidang kompleks.


Pada contoh berikut, kita memplot bayangan lingkaran satuan di bawah fungsi eksponensial.
Parameter cgrid menyembunyikan beberapa kurva kisi.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/Tugas%203%20minggu%205-6-110.png](images/Tugas%203%20minggu%205-6-110.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/Tugas%203%20minggu%205-6-111.png](images/Tugas%203%20minggu%205-6-111.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/Tugas%203%20minggu%205-6-112.png](images/Tugas%203%20minggu%205-6-112.png)

Vektor bilangan kompleks secara otomatis diplot sebagai kurva pada bidang kompleks dengan
bagian real dan bagian imajiner.


Pada contoh ini, kita memplot lingkaran satuan dengan


%image% EMT4Plot2D1-108.png
// latex: \gamma(t) = e^{it}


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/Tugas%203%20minggu%205-6-113.png](images/Tugas%203%20minggu%205-6-113.png)

# Plot Statistika

Terdapat banyak fungsi yang dikhususkan untuk plot statistika. Salah satu plot yang sering
digunakan adalah plot kolom (column plot).


Jumlah kumulatif dari nilai-nilai berdistribusi normal 0-1 menghasilkan jalan acak (random walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/Tugas%203%20minggu%205-6-114.png](images/Tugas%203%20minggu%205-6-114.png)

Menggunakan dua baris menunjukkan jalan acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/Tugas%203%20minggu%205-6-115.png](images/Tugas%203%20minggu%205-6-115.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/Tugas%203%20minggu%205-6-116.png](images/Tugas%203%20minggu%205-6-116.png)

Fungsi ini juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/Tugas%203%20minggu%205-6-117.png](images/Tugas%203%20minggu%205-6-117.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/Tugas%203%20minggu%205-6-118.png](images/Tugas%203%20minggu%205-6-118.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/Tugas%203%20minggu%205-6-119.png](images/Tugas%203%20minggu%205-6-119.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/Tugas%203%20minggu%205-6-120.png](images/Tugas%203%20minggu%205-6-120.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/Tugas%203%20minggu%205-6-121.png](images/Tugas%203%20minggu%205-6-121.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/Tugas%203%20minggu%205-6-122.png](images/Tugas%203%20minggu%205-6-122.png)

Untuk memplot distribusi statistik eksperimental, Anda dapat menggunakan distribution=n dengan
plot2d.


\>w=randexponential(1,1000); // distribusi eksponensial

\>plot2d(w,\>distribution): // atau distribution=n dengan n interval


![images/Tugas%203%20minggu%205-6-123.png](images/Tugas%203%20minggu%205-6-123.png)

Atau Anda dapat menghitung distribusinya dari data dan memplot hasilnya dengan &gt;bar di
plot3d, atau dengan plot kolom.


\>w=normal(1000); // distribusi normal 0-1

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // batas interval v

\>plot2d(x,y,\>bar):


![images/Tugas%203%20minggu%205-6-124.png](images/Tugas%203%20minggu%205-6-124.png)

Fungsi statplot() mengatur gayanya dengan string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/Tugas%203%20minggu%205-6-125.png](images/Tugas%203%20minggu%205-6-125.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/Tugas%203%20minggu%205-6-126.png](images/Tugas%203%20minggu%205-6-126.png)

Selain itu, data dapat diplot sebagai batang (bars). Dalam hal ini, x harus diurutkan dan
satu elemen lebih panjang daripada y. Batang akan membentang dari x[i] hingga x[i+1] dengan
nilai y[i]. Jika x memiliki ukuran yang sama dengan y, ukurannya akan diperpanjang satu
elemen dengan jarak terakhir.


Gaya isian dapat digunakan persis seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/Tugas%203%20minggu%205-6-127.png](images/Tugas%203%20minggu%205-6-127.png)

Data untuk diagram batang (bar=1) dan histogram (histogram=1) dapat diberikan secara
eksplisit dalam xv dan yv, atau dapat dihitung dari distribusi empiris dalam xv dengan
&gt;distribution (atau distribution=n). Histogram dari nilai xv akan dihitung secara otomatis
dengan &gt;histogram. Jika &gt;even ditentukan, nilai xv akan dihitung dalam interval bilangan
bulat.


\>plot2d(normal(10000),distribution=50):


![images/Tugas%203%20minggu%205-6-128.png](images/Tugas%203%20minggu%205-6-128.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/Tugas%203%20minggu%205-6-129.png](images/Tugas%203%20minggu%205-6-129.png)

\>columnsplot(m,k):


![images/Tugas%203%20minggu%205-6-130.png](images/Tugas%203%20minggu%205-6-130.png)

\>plot2d(random(600)\*6,histogram=6):


![images/Tugas%203%20minggu%205-6-131.png](images/Tugas%203%20minggu%205-6-131.png)

Untuk distribusi, terdapat parameter distribution=n, yang menghitung nilai secara otomatis
dan mencetak distribusi relatif dengan n sub-interval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/Tugas%203%20minggu%205-6-132.png](images/Tugas%203%20minggu%205-6-132.png)

Dengan parameter even=true, ini akan menggunakan interval bilangan bulat.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/Tugas%203%20minggu%205-6-133.png](images/Tugas%203%20minggu%205-6-133.png)

Perhatikan bahwa ada banyak plot statistika yang mungkin berguna. Lihatlah tutorial
mengenai statistika.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/Tugas%203%20minggu%205-6-134.png](images/Tugas%203%20minggu%205-6-134.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/Tugas%203%20minggu%205-6-135.png](images/Tugas%203%20minggu%205-6-135.png)

Terdapat juga banyak plot khusus untuk statistika. Diagram kotak garis (boxplot) menunjukkan
kuartil dari distribusi ini beserta banyak pencilan (outlier). Menurut definisi, pencilan
dalam boxplot adalah data yang melebihi 1,5 kali rentang 50% tengah dari plot tersebut.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/Tugas%203%20minggu%205-6-136.png](images/Tugas%203%20minggu%205-6-136.png)

# Fungsi Implisit

Plot implisit menunjukkan garis ketinggian (level lines) yang menyelesaikan f(x,y)=level, di
mana "level" dapat berupa nilai tunggal atau vektor nilai. Jika level="auto", akan ada nc
garis ketinggian yang tersebar secara merata antara nilai minimum dan maksimum fungsi. Warna
yang lebih gelap atau lebih terang dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai
fungsi. Untuk fungsi implisit, xv harus berupa fungsi atau ekspresi dari parameter x dan y,
atau sebagai alternatif, xv dapat berupa matriks nilai.


Euler dapat menandai garis ketinggian


%image% EMT4Plot2D1-133.png
// latex: f(x,y) = c


dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c, Anda dapat menggunakan
plot2d() dengan plot implisitnya pada bidang datar. Parameter untuk c adalah level=c, di mana
c dapat berupa vektor garis ketinggian. Selain itu, skema warna dapat digambar di latar
belakang untuk menunjukkan nilai fungsi pada setiap titik di dalam plot. Parameter "n"
menentukan kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/Tugas%203%20minggu%205-6-137.png](images/Tugas%203%20minggu%205-6-137.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // mendefinisikan ekspresi f(x,y)

\>plot2d(expr,level=0): // Solusi dari f(x,y)=0


![images/Tugas%203%20minggu%205-6-138.png](images/Tugas%203%20minggu%205-6-138.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // bagus


![images/Tugas%203%20minggu%205-6-139.png](images/Tugas%203%20minggu%205-6-139.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // lebih bagus


![images/Tugas%203%20minggu%205-6-140.png](images/Tugas%203%20minggu%205-6-140.png)

Ini juga berfungsi untuk plot data. Namun Anda harus menentukan rentang untuk label sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/Tugas%203%20minggu%205-6-141.png](images/Tugas%203%20minggu%205-6-141.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/Tugas%203%20minggu%205-6-142.png](images/Tugas%203%20minggu%205-6-142.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/Tugas%203%20minggu%205-6-143.png](images/Tugas%203%20minggu%205-6-143.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/Tugas%203%20minggu%205-6-144.png](images/Tugas%203%20minggu%205-6-144.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/Tugas%203%20minggu%205-6-145.png](images/Tugas%203%20minggu%205-6-145.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/Tugas%203%20minggu%205-6-146.png](images/Tugas%203%20minggu%205-6-146.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/Tugas%203%20minggu%205-6-147.png](images/Tugas%203%20minggu%205-6-147.png)

Dimungkinkan juga untuk mengisi himpunan


%image% EMT4Plot2D1-145.png
// latex: a \le f(x,y) \le b


dengan rentang level.


Dimungkinkan untuk mengisi daerah nilai untuk fungsi tertentu. Untuk keperluan ini, level
harus berupa matriks 2xn. Baris pertama adalah batas bawah dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/Tugas%203%20minggu%205-6-148.png](images/Tugas%203%20minggu%205-6-148.png)

Plot implisit juga dapat menunjukkan rentang level. Maka level harus berupa matriks 2xn
dari interval level, di mana baris pertama berisi awal dan baris kedua berisi akhir dari
setiap interval. Sebagai alternatif, vektor baris sederhana dapat digunakan untuk level, dan
parameter dl memperluas nilai level menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/Tugas%203%20minggu%205-6-149.png](images/Tugas%203%20minggu%205-6-149.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/Tugas%203%20minggu%205-6-150.png](images/Tugas%203%20minggu%205-6-150.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/Tugas%203%20minggu%205-6-151.png](images/Tugas%203%20minggu%205-6-151.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/Tugas%203%20minggu%205-6-152.png](images/Tugas%203%20minggu%205-6-152.png)

Dimungkinkan juga untuk menandai daerah


%image% EMT4Plot2D1-151.png
// latex: a \le f(x,y) \le b.


Ini dilakukan dengan menambahkan level dengan dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/Tugas%203%20minggu%205-6-153.png](images/Tugas%203%20minggu%205-6-153.png)

Dimungkinkan untuk menentukan level tertentu. Misalnya, kita dapat memplot solusi dari
persamaan seperti


%image% EMT4Plot2D1-153.png
// latex: x^3-xy+x^2y^2=6


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/Tugas%203%20minggu%205-6-154.png](images/Tugas%203%20minggu%205-6-154.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada kisi atau tanda skala sumbu di sini. Selain itu, kita menggunakan jendela penuh
untuk plot ini.


Kita memanggil reset sebelum menguji plot ini untuk memulihkan pengaturan bawaan grafik.
Hal ini tidak diperlukan jika Anda yakin plot Anda berfungsi.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/Tugas%203%20minggu%205-6-155.png](images/Tugas%203%20minggu%205-6-155.png)

Terkadang, Anda mungkin ingin memplot sesuatu yang tidak dapat dilakukan oleh plot2d, tetapi
hampir bisa.


Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat membuat plot
logaritmik, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai-nilai yang berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/Tugas%203%20minggu%205-6-156.png](images/Tugas%203%20minggu%205-6-156.png)

Mari kita menganimasikan kurva 2D menggunakan plot langsung. Perintah plot(x,y) cukup memplot
kurva ke dalam jendela plot. setplot(a,b,c,d) mengatur jendela ini.


Fungsi wait(0) memaksa plot untuk muncul di jendela grafik. Jika tidak, penggambaran ulang
terjadi dalam interval waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa saja untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Plot Logaritmik

EMT menggunakan parameter "logplot" untuk skala logaritmik.


 Plot logaritmik dapat diplot baik menggunakan skala logaritmik pada y dengan logplot=1,
atau menggunakan skala logaritmik pada x dan y dengan logplot=2, atau pada x dengan logplot=3.


 - logplot=1: logaritmik-y  
  - logplot=2: logaritmik-x-y  
  - logplot=3: logaritmik-x  

\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/Tugas%203%20minggu%205-6-157.png](images/Tugas%203%20minggu%205-6-157.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/Tugas%203%20minggu%205-6-158.png](images/Tugas%203%20minggu%205-6-158.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/Tugas%203%20minggu%205-6-159.png](images/Tugas%203%20minggu%205-6-159.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/Tugas%203%20minggu%205-6-160.png](images/Tugas%203%20minggu%205-6-160.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/Tugas%203%20minggu%205-6-161.png](images/Tugas%203%20minggu%205-6-161.png)

Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/Tugas%203%20minggu%205-6-162.png](images/Tugas%203%20minggu%205-6-162.png)

# Rujukan Lengkap Fungsi plot2d()

   function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
   logplot, grid, frame, framecolor, square, color, thickness, style, ..  
   auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
   distribution, even, steps, own, adaptive, hue, level, contour,  ..  
   nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
   contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
   cgrid, vertical, smaller, dl, niveau, levels)  

Fungsi plot serbaguna untuk plot pada bidang datar (plot 2D). Fungsi ini dapat membuat
plot fungsi satu variabel, plot data, kurva pada bidang datar, diagram batang, kisi
bilangan kompleks, dan plot implisit dari fungsi dua variabel.


Parameter


 x,y       : persamaan, fungsi, atau vektor data  
 a,b,c,d   : Area plot (bawaan a=-2,b=2)  
 r         : jika r diatur, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r  
             r dapat berupa vektor [rx,ry] atau vektor [rx1,rx2,ry1,ry2].  
 xmin,xmax : rentang parameter untuk kurva  
 auto      : Menentukan rentang-y secara otomatis (bawaan)  
 square    : jika true, mencoba menjaga rentang x-y tetap persegi  
 n         : jumlah interval (bawaannya adaptif)  
 grid      : 0 = tanpa kisi dan label,  
             1 = hanya sumbu,  
             2 = kisi normal (lihat di bawah untuk jumlah garis kisi)  
             3 = sumbu di dalam  
             4 = tanpa kisi  
             5 = kisi penuh termasuk margin  
             6 = tanda skala pada bingkai  
             7 = hanya sumbu  
             8 = hanya sumbu, sub-tanda skala  
 frame     : 0 = tanpa bingkai  
 framecolor: warna bingkai dan kisi  
 margin    : angka antara 0 dan 0,4 untuk margin di sekitar plot  
 color     : Warna kurva. Jika berupa vektor warna,  
             akan digunakan untuk setiap baris matriks plot. Dalam kasus  
             plot titik, ini harus berupa vektor kolom. Jika vektor baris atau  
             matriks warna penuh digunakan untuk plot titik, warna akan digunakan untuk  
             setiap titik data.  
 thickness : ketebalan garis untuk kurva  
             Nilai ini bisa lebih kecil dari 1 untuk garis yang sangat tipis.  
 style     : Gaya plot untuk garis, penanda, dan isian.  
             Untuk titik gunakan  
             "[]", "&lt;&gt;", "o", ".", "..", "...",  
             "*", "+", "|", "-", "o"  
             "[]#", "&lt;&gt;#", "o#" (bentuk terisi)  
             "[]w", "&lt;&gt;w", "ow" (tidak transparan)  
             Untuk garis gunakan  
             "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"  
             Untuk poligon terisi atau diagram batang gunakan  
             "#", "#O", "O", "/", "\", "\/",  
             "+", "|", "-", "t"  
 points    : memplot titik tunggal alih-alih segmen garis  
 addpoints : jika true, memplot segmen garis dan titik  
 add       : menambahkan plot ke plot yang sudah ada  
 user      : mengaktifkan interaksi pengguna untuk fungsi  
 delta     : ukuran langkah untuk interaksi pengguna  
 bar       : diagram batang (x adalah batas interval, y nilai interval)  
 histogram : memplot frekuensi dari x dalam n sub-interval  
 distribution=n : memplot distribusi dari x dengan n sub-interval  
 even      : menggunakan nilai bilangan bulat untuk histogram otomatis.  
 steps     : memplot fungsi sebagai fungsi tangga (steps=1,2)  
 adaptive  : menggunakan plot adaptif (n adalah jumlah langkah minimal)  
 level     : memplot garis ketinggian dari fungsi implisit dua variabel  
 outline   : menggambar garis batas dari rentang level.  

 Jika nilai level adalah matriks 2xn, rentang level akan digambar  
 dalam warna tersebut menggunakan gaya isian yang diberikan. Jika outline bernilai true,  
 garis batas akan digambar dalam warna kontur. Dengan fitur ini, daerah dari  
 f(x,y) di antara batas-batas tertentu dapat ditandai.  

 hue       : menambahkan warna rona (hue) pada plot level untuk menunjukkan nilai  
             fungsi  
 contour   : Menggunakan plot level dengan level otomatis  
 nc        : jumlah garis level otomatis  
 title     : judul plot (bawaan "")  
 xl, yl    : label untuk sumbu x dan y  
 smaller   : jika &gt;0, akan ada lebih banyak ruang di sebelah kiri untuk label.  
 vertical  :  
   Mengaktifkan atau menonaktifkan label vertikal. Ini mengubah variabel global  
   verticallabels secara lokal untuk satu plot. Nilai 1 hanya mengatur teks vertikal,  
   nilai 2 menggunakan label numerik vertikal pada sumbu y.  
 filled    : mengisi area plot dari sebuah kurva  
 fillcolor : warna isian untuk batang dan kurva terisi  
 outline   : garis batas untuk poligon terisi  
 logplot   : mengatur plot logaritmik  
             1 = logplot pada y,  
             2 = logplot pada xy,  
             3 = logplot pada x  
 own       :  
   Sebuah string yang menunjuk ke rutin plot milik sendiri. Dengan &gt;user, Anda mendapatkan  
   interaksi pengguna yang sama seperti di plot2d. Rentang akan diatur  
   sebelum setiap pemanggilan fungsi Anda.  
 maps      : memetakan ekspresi (0 lebih cepat), fungsi selalu dipetakan.  
 contourcolor : warna garis kontur  
 contourwidth : ketebalan garis kontur  
 clipping  : mengaktifkan/menonaktifkan pemotongan (clipping) (bawaan true)  
 title     :  
   Dapat digunakan untuk mendeskripsikan plot. Judul akan muncul di atas  
   plot. Selain itu, label untuk sumbu x dan y dapat ditambahkan dengan  
   xl="string" atau yl="string". Label lain dapat ditambahkan dengan  
   fungsi label() atau labelbox(). Judul dapat berupa string unicode  
   atau gambar rumus LaTeX.  
 cgrid     :  
   Menentukan jumlah garis kisi untuk plot kisi kompleks.  
   Harus berupa pembagi dari ukuran matriks dikurangi 1 (jumlah  
   sub-interval). cgrid dapat berupa vektor [cx,cy].  

Ikhtisar


Fungsi ini dapat memplot:


* 
ekspresi, koleksi panggilan, atau fungsi satu variabel,
*  - kurva parametrik,
*  - data x terhadap data y,
*  - fungsi implisit,
*  - diagram batang,
*  - kisi bilangan kompleks,
*  - poligon.


Jika fungsi atau ekspresi untuk xv diberikan, plot2d() akan menghitung


 nilai dalam rentang yang diberikan menggunakan fungsi atau ekspresi tersebut.


 Ekspresi harus berupa ekspresi dalam variabel x. Rentang harus


 didefinisikan dalam parameter a dan b kecuali rentang bawaan


 [-2,2] yang ingin digunakan. Rentang y akan dihitung secara otomatis,


 kecuali c dan d ditentukan, atau radius r, yang menghasilkan rentang


 [-r,r] untuk x dan y. Untuk plot fungsi, plot2d akan menggunakan


 evaluasi fungsi secara adaptif secara bawaan. Untuk mempercepat


 plot bagi fungsi yang rumit, matikan fitur ini dengan &lt;adaptive, dan


 secara opsional kurangi jumlah interval n. Selain itu, plot2d()


 secara bawaan akan menggunakan pemetaan (mapping). Artinya, fungsi akan menghitung plot


 elemen demi elemen. Jika ekspresi atau fungsi Anda dapat menangani


 vektor x, Anda dapat mematikannya dengan &lt;maps untuk evaluasi yang lebih cepat.


Perhatikan bahwa plot adaptif selalu dihitung elemen demi elemen.


 Jika fungsi atau ekspresi untuk xv dan yv keduanya ditentukan,


 plot2d() akan menghitung kurva dengan nilai xv sebagai koordinat x


 dan nilai yv sebagai koordinat y. Dalam hal ini, rentang harus


 didefinisikan untuk parameter menggunakan xmin, xmax. Ekspresi yang terdapat


 di dalam string harus selalu berupa ekspresi dalam variabel parameter x.


