# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik
(eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya ...  
\>    


    Variable or function a not found.
    Error in:
    f(a)   ...
       ^

\>f(7)


    99.9289708044

\>f(99)


    19602.3681713

\>f(1)


    4.31977682472

\>plot2d("f", -3, 3, grid=7, title="Grafik f(x) = 2x^2 + exp(sin(x))", color=blue):


![images/Tugas%205%20minggu%209-10-001.png](images/Tugas%205%20minggu%209-10-001.png)

Silakan Anda plot kurva fungsi di atas!


Berikutnya kita definisikan fungsi:


$$g(x)=\frac{\sqrt{x^2-3x}}{x+1}.$$\> 

\>function g(x) := sqrt(x^2-3\*x)/(x+1)


\>g(3)


    0

\>g(0)


    0

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Silakan Anda plot kurva fungsi di atas!


\>plot2d("g", -10, -1.01, c=-10, d=10, color=blue, grid=7); ...  
\>   plot2d("g", -0.99, 10, color=blue, \>add, title="Grafik g(x) = sqrt(x^2-3x)/(x+1)"):


![images/Tugas%205%20minggu%209-10-003.png](images/Tugas%205%20minggu%209-10-003.png)

\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>function fog(x) := f(g(x))

\>plot2d("fog", -10, -1.05, c=0, d=20, color=red, grid=7);

\>plot2d("fog","f","g", -0.95, 10, color=red, \>add, title="Grafik (f o g)(x) = f(g(x))"):


![images/Tugas%205%20minggu%209-10-004.png](images/Tugas%205%20minggu%209-10-004.png)

\>function gof(x) := g(f(x))

\>plot2d("gof", -5, 5, c=0, d=5, color=green, grid=7, title="Grafik (g o f)(x) = g(f(x))"):


![images/Tugas%205%20minggu%209-10-005.png](images/Tugas%205%20minggu%209-10-005.png)

\>f(0:10)// nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya
hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):


![images/Tugas%205%20minggu%209-10-006.png](images/Tugas%205%20minggu%209-10-006.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$2\,e^{e}$$$$30.30852448295852$$\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/Tugas%205%20minggu%209-10-010.png](images/Tugas%205%20minggu%209-10-010.png)

    

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan
komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik
fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.


\>function f(x) &= x^3 - 3\*x + 1 


    
                                  3
                                 x  - 3 x + 1
    

\>function g(x) &= (2\*x + 1)/(x - 2)


    
                                   2 x + 1
                                   -------
                                    x - 2
    

\>function h(x) &= sqrt(x + 4)


    
                                 sqrt(x + 4)
    

\>function p(x) &= 2\*sin(x) + cos(2\*x)


    
                             cos(2 x) + 2 sin(x)
    

\>function q(x) &= exp(-0.5\*x)


    
                                    - 0.5 x
                                   E
    

\>function fh(x) &= f(h(x))


    
                               3/2
                        (x + 4)    - 3 sqrt(x + 4) + 1
    

\>function qp(x) &= q(p(x))


    
                          - 0.5 (cos(2 x) + 2 sin(x))
                         E
    

\>f(2), g(3), h(5), p(pi/2), q(0)


    3
    7
    3
    1
    1

\>fh(5), qp(pi/4) 


    19
    0.493068691395

\>v = [0, 1, 3, 5] 


    [0,  1,  3,  5]

\>f(v) 


    [1,  -1,  19,  111]

\>g(v) 


    [-0.5,  -3,  7,  3.66667]

\>h(v) 


    [2,  2.23607,  2.64575,  3]

\>p(v)


    [1,  1.2668,  1.24241,  -2.75692]

\>q(v)


    [1,  0.606531,  0.22313,  0.082085]

\>fh (v)


    [3,  5.47214,  11.583,  19]

\>1p(v)


    [1,  1.2668,  1.24241,  -2.75692]
    
    // Grafik masing-masing fungsi (ditampilkan dalam subplot 2x3)

\>figure(0,3);


    Floating point error!
    Try "trace errors" to inspect local variables after errors.
    figure:
        hr=floor(1024/nr);

\>plot2d("f(x)", -2.5, 2.5, title="Polinomial: f(x)"):


![images/Tugas%205%20minggu%209-10-011.png](images/Tugas%205%20minggu%209-10-011.png)

\>plot2d("g(x)", -3, 1.8, title="Rasional: g(x)"):


![images/Tugas%205%20minggu%209-10-012.png](images/Tugas%205%20minggu%209-10-012.png)

\>plot2d("h(x)", -4, 6, title="Irasional: h(x)"):


![images/Tugas%205%20minggu%209-10-013.png](images/Tugas%205%20minggu%209-10-013.png)

\>plot2d("p(x)", -pi, pi, title="Trigonometri: p(x)"):


![images/Tugas%205%20minggu%209-10-014.png](images/Tugas%205%20minggu%209-10-014.png)

\>plot2d("q(x)", -2, 4, title="Eksponensial: q(x)"):


![images/Tugas%205%20minggu%209-10-015.png](images/Tugas%205%20minggu%209-10-015.png)

\>figure(0);

\>figure(1,2);

\>plot2d("fh(x)", -4, 5, color=blue, title="Komposisi (f o h)(x)"):


![images/Tugas%205%20minggu%209-10-016.png](images/Tugas%205%20minggu%209-10-016.png)

\>plot2d("qp(x)", -pi, pi, color=red, title="Komposisi (q o p)(x)"):


![images/Tugas%205%20minggu%209-10-017.png](images/Tugas%205%20minggu%209-10-017.png)

# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun fungsi
yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau pada tak
hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan cara memberi
opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind" (tak tentu
namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap, tidak
hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-020.png](images/Tugas%205%20minggu%209-10-020.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-022.png](images/Tugas%205%20minggu%209-10-022.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$maxima: showev('limit(cot(7*h)/cot(5*h),h,0))


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-024.png](images/Tugas%205%20minggu%209-10-024.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$\>$limit(((x/8)^(1/3)-1)/(x-8),x,8)


$$\frac{1}{24}$$\>plot2d("((x/8)^(1/3)-1)/(x-8)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-027.png](images/Tugas%205%20minggu%209-10-027.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$\>$limit(1/(2\*x-1),x,0)


$$-1$$\>plot2d("1/(2\*x-1)",-0.001,0.001); plot2d(0,1,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-030.png](images/Tugas%205%20minggu%209-10-030.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$\>$limit((x^2-3\*x-10)/(x-5),x,5)


$$7$$\>plot2d("(x^2-3\*x-10)/(x-5)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-033.png](images/Tugas%205%20minggu%209-10-033.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$\>$limit(sqrt(x^2+x)-x,x,inf)


$$\frac{1}{2}$$\>plot2d("sqrt(x^2+x)-x",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-036.png](images/Tugas%205%20minggu%209-10-036.png)

\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-038.png](images/Tugas%205%20minggu%209-10-038.png)

\>$showev('limit(sin(x^3)/x,x,0))

\>$limit(sin(x^3)/x,x,0)


$$0$$\>plot2d("sin(x^3)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/Tugas%205%20minggu%209-10-040.png](images/Tugas%205%20minggu%209-10-040.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/Tugas%205%20minggu%209-10-046.png](images/Tugas%205%20minggu%209-10-046.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))

\>$limit((x^2-9)/(2\*x^2-5\*x-3),x,3)


$$\frac{6}{7}$$\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,2):


![images/Tugas%205%20minggu%209-10-048.png](images/Tugas%205%20minggu%209-10-048.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$\>$limit((1-cos(x))/x,x,0)


$$0$$\>plot2d("(1-cos(x))/x",0,2):


![images/Tugas%205%20minggu%209-10-051.png](images/Tugas%205%20minggu%209-10-051.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$\>$limit((x^2+abs(x))/(x^2-abs(x)),x,0)


$$-1$$\>plot2d("(x^2+abs(x))/(x^2-abs(x))",0,2):


![images/Tugas%205%20minggu%209-10-054.png](images/Tugas%205%20minggu%209-10-054.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/Tugas%205%20minggu%209-10-056.png](images/Tugas%205%20minggu%209-10-056.png)

\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$\>$limit((1+x)^(1/x),x,0)


$$e$$\>plot2d("(1+x)^(1/x)",0,1000):


![images/Tugas%205%20minggu%209-10-059.png](images/Tugas%205%20minggu%209-10-059.png)

\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$\>$limit((E^x-E^2)/(x-2),x,2)


$$e^2$$\>plot2d("(E^x-E^2)/(x-2)",0,10):


![images/Tugas%205%20minggu%209-10-062.png](images/Tugas%205%20minggu%209-10-062.png)

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh sebelumnya.


\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/Tugas%205%20minggu%209-10-065.png](images/Tugas%205%20minggu%209-10-065.png)

# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di EMT pada
baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, hitung
nilai limit fungsi tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.


\>function f(x) &= (x^2 - 4)/(x - 2)


    
                                     2
                                    x  - 4
                                    ------
                                    x - 2
    

\>function g(x) &= (3\*x^2 + 1)/(x^2 - 1)


    
                                      2
                                   3 x  + 1
                                   --------
                                     2
                                    x  - 1
    

\>function h(x) &= sin(3\*x)/x


    
                                   sin(3 x)
                                   --------
                                      x
    

\>function p(x) &= sqrt(x^2 + 4\*x) - x


    
                                    2
                              sqrt(x  + 4 x) - x
    

\>function q(x) &= 2/(1 + exp(-x))


    
                                      2
                                   --------
                                    - x
                                   E    + 1
    
    // --- 1. Limit untuk f(x) = (x^2 - 4)/(x - 2) ---

\>&limit(f(x), x, 2)        // Hasil: 4 (bentuk tak tentu 0/0)


    
                                      4
    

\>&limit(f(x), x, 0)        // Hasil: 2


    
                                      2
    

\>&limit(f(x), x, inf)      // Hasil: inf


    
                                     inf
    

\>&limit(g(x), x, 0)        // Hasil: -1


    
                                     - 1
    

\>&limit(g(x), x, 1, plus)  // Limit kanan di x=1 -\> Hasil: inf


    
                                     inf
    

\>&limit(g(x), x, 1, minus) // Limit kiri di x=1  -\> Hasil: minf


    
                                     minf
    

\>&limit(g(x), x, inf)      // Asimtot datar      -\> Hasil: 3


    
                                      3
    

\>&limit(g(x), x, minf)     // Asimtot datar      -\> Hasil: 3


    
                                      3
    

\>&limit(h(x), x, 0)        // Hasil: 3 (limit dasar trigonometri)


    
                                      3
    

\>&limit(h(x), x, pi/2)     // Hasil: -2/pi


    
                                       2
                                     - --
                                       pi
    

\>&limit(h(x), x, inf)      // Hasil: 0 (berosilasi meredam ke 0)


    
                                      0
    

\>&limit(p(x), x, 0, plus)  // Hasil: 0


    
                                      0
    

\>&limit(p(x), x, 5)        // Hasil: sqrt(45) - 5


    
                                3 sqrt(5) - 5
    

\>&limit(p(x), x, inf)      // Hasil: 2 (bentuk tak tentu inf - inf)


    
                                      2
    

\>&limit(p(x), x, minf)     // Hasil: inf


    
                                     inf
    

\>&limit(q(x), x, 0)        // Hasil: 1


    
                                      1
    

\>&limit(q(x), x, inf)      // Hasil: 2 (asimtot datar atas)


    
                                      2
    

\>&limit(q(x), x, minf)     // Hasil: 0 (asimtot datar bawah)


    
                                      0
    

\>figure(1,1);

\>plot2d("f(x)", -1, 5, title="f(x): lim x-\>2 adalah 4"):


![images/Tugas%205%20minggu%209-10-066.png](images/Tugas%205%20minggu%209-10-066.png)

\>plot2d("g(x)", -1, 5, title="g(x)"):


![images/Tugas%205%20minggu%209-10-067.png](images/Tugas%205%20minggu%209-10-067.png)

\>plot2d([-5, 5], [3, 3], style="--", color=red, add=1):


![images/Tugas%205%20minggu%209-10-068.png](images/Tugas%205%20minggu%209-10-068.png)

\>plot2d("h(x)", -10, 10, title="h(x): lim x-\>0 (3), x-\>inf (0)"):


![images/Tugas%205%20minggu%209-10-069.png](images/Tugas%205%20minggu%209-10-069.png)

\>plot2d(0, 3, points=1, style="o", color=red, add=1):


![images/Tugas%205%20minggu%209-10-070.png](images/Tugas%205%20minggu%209-10-070.png)

\>plot2d("p(x)", 0, 20, title="p(x): lim x-\>inf adalah 2"):


![images/Tugas%205%20minggu%209-10-071.png](images/Tugas%205%20minggu%209-10-071.png)

\>plot2d([0, 20], [2, 2], style="--", color=red, add=1):


![images/Tugas%205%20minggu%209-10-072.png](images/Tugas%205%20minggu%209-10-072.png)

\>plot2d("q(x)", -8, 8, title="q(x): lim +-inf (2 dan 0)"):


![images/Tugas%205%20minggu%209-10-073.png](images/Tugas%205%20minggu%209-10-073.png)

\>plot2d([-8, 8], [2, 2], style="--", color=red, add=1):


![images/Tugas%205%20minggu%209-10-074.png](images/Tugas%205%20minggu%209-10-074.png)

\>figure(0);


# Turunan Fungsi

Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis
penjelasan Anda di komentar ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema
binomial.


Menggunakan teorema binomial:


$$(x+h)^n = \sum_{k=0}^n \binom{n}{k} x^{n-k}h^k = x^n + nx^{n-1}h + \frac{n(n-1)}{2}x^{n-2}h^2 + \dots + h^n$$Sehingga:


$$\lim_{h\to 0}\frac{(x+h)^n - x^n}{h} = \lim_{h\to 0} \left(nx^{n-1} + \frac{n(n-1)}{2}x^{n-2}h + \dots + h^{n-1}\right) = nx^{n-1}$$\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah
dua sudut.


Menggunakan identitas jumlah dua sudut sin(x+h) = sin(x)cos(h) +
cos(x)sin(h):


$$\lim_{h\to 0}\frac{\sin(x+h)-\sin(x)}{h} = \lim_{h\to 0}\frac{\sin(x)\cos(h)+\cos(x)\sin(h)-\sin(x)}{h}$$

%latex: = \sin(x)\lim_{h\to 0}\frac{\cos(h)-1}{h} + \cos(x)\lim_{h\to
0}\frac{\sin(h)}{h} = \sin(x)(0) + \cos(x)(1) = \cos(x)


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada
bagian sebelumnya di atas.


Menggunakan sifat logaritma dan substitusi u = h/x (jika h -&gt; 0, maka
u -&gt; 0):


$$\lim_{h\to 0}\frac{\log(x+h)-\log(x)}{h} = \lim_{h\to 0}\frac{1}{h}\log\left(\frac{x+h}{x}\right) = \lim_{h\to 0}\log\left(1+\frac{h}{x}\right)^{1/h}$$$$= \lim_{u\to 0}\log\left[(1+u)^{1/u}\right]^{1/x} = \log\left(e^{1/x}\right) = \frac{1}{x}$$\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
    $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Maxima bermasalah dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Silakan Anda gambar kurva


$$y=x^x.$$\>plot2d("x^x", 0, 2):


![images/Tugas%205%20minggu%209-10-092.png](images/Tugas%205%20minggu%209-10-092.png)

\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Ubah bentuk x^x = e^(x log(x)), lalu misalkan u(h) = (x+h)log(x+h) - x
log(x):


$$\lim_{h\to 0}\frac{(x+h)^{x+h}-x^x}{h} = e^{x\log x}\lim_{h\to 0}\left(\frac{e^{u(h)}-1}{u(h)} \cdot \frac{u(h)}{h}\right) = x^x \cdot 1 \cdot \lim_{h\to 0}\frac{(x+h)\log(x+h)-x\log x}{h}$$$$= x^x \lim_{h\to 0}\left(\frac{x[\log(x+h)-\log x]}{h} + \log(x+h)\right) = x^x\left(x \cdot \frac{1}{x} + \log x\right) = x^x(\log x + 1)$$\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Misalkan y = arcsin(x) dan k = arcsin(x+h) - y, sehingga sin(y) = x
dan sin(y+k) = x+h (h = sin(y+k) - sin(y)).


Saat h -&gt; 0, maka k -&gt; 0:


$$\lim_{h\to 0}\frac{\arcsin(x+h)-\arcsin(x)}{h} = \lim_{k\to 0}\frac{k}{\sin(y+k)-\sin(y)} = \lim_{k\to 0}\frac{k}{2\cos\left(y+\frac{k}{2}\right)\sin\left(\frac{k}{2}\right)}$$$$= \lim_{k\to 0}\frac{1}{\cos\left(y+\frac{k}{2}\right)} \cdot \lim_{k\to 0}\frac{k/2}{\sin(k/2)} = \frac{1}{\cos(y)} \cdot 1 = \frac{1}{\sqrt{1-\sin^2(y)}} = \frac{1}{\sqrt{1-x^2}}$$\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Ubah tan(x) = sin(x)/cos(x):


$$\lim_{h\to 0}\frac{\tan(x+h)-\tan(x)}{h} = \lim_{h\to 0}\frac{\frac{\sin(x+h)}{\cos(x+h)}-\frac{\sin(x)}{\cos(x)}}{h} = \lim_{h\to 0}\frac{\sin(x+h)\cos(x)-\cos(x+h)\sin(x)}{h\cos(x+h)\cos(x)}$$$$= \left(\lim_{h\to 0}\frac{\sin(h)}{h}\right) \cdot \left(\lim_{h\to 0}\frac{1}{\cos(x+h)\cos(x)}\right) = 1 \cdot \frac{1}{\cos^2(x)} = \frac{1}{\cos^2(x)} $$\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/Tugas%205%20minggu%209-10-104.png](images/Tugas%205%20minggu%209-10-104.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc?


Perbedaan diff dan diffc pada EMT adalah pada metode aproksimasi
numerik yang digunakan:


- diff(f, x) menghitung turunan numerik menggunakan metode beda hingga
(finite difference) pada domain bilangan riil, sehingga memiliki galat
pemotongan yang lebih besar.


- diffc(f, x) menghitung turunan numerik menggunakan metode langkah
kompleks (complex-step derivative) dengan memanfaatkan bagian imajiner
f(x + i*h)/h, sehingga terhindar dari galat pembatalan (cancellation
error) dan hasilnya jauh lebih presisi (mendekati nilai eksak).


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/Tugas%205%20minggu%209-10-108.png](images/Tugas%205%20minggu%209-10-108.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/Tugas%205%20minggu%209-10-113.png](images/Tugas%205%20minggu%209-10-113.png)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut,
kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya
dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan
Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.


1. Fungsi Polinomial: f(x) = x^3 - 4x


\>function f(x) &= x^3 - 4\*x;

\>$showev('limit((f(x+h)-f(x))/h, h, 0)) // Menggunakan definisi limit


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-x^3-4\,\left(x+h
 \right)+4\,x}{h}}=3\,x^2-4$$\>$showev('diff(f(x), x)) // Menggunakan perintah diff


$$\frac{d}{d\,x}\,\left(x^3-4\,x\right)=3\,x^2-4$$\>p &= expand((x+h)^3 - 4\*(x+h) - (x^3 - 4\*x));

\>q &= ratsimp(p/h);

\>$limit(q, h, 0) // Langkah demi langkah dengan Maxima


$$3\,x^2-4$$\>plot2d(["f(x)", "3\*x^2 - 4"], -3, 3, color=[blue, red]):


![images/Tugas%205%20minggu%209-10-117.png](images/Tugas%205%20minggu%209-10-117.png)

2. Fungsi Akar: g(x) = sqrt(2x + 1)


\>function g(x) &= sqrt(2\*x + 1);

\>$showev('limit((g(x+h)-g(x))/h, h, 0)) // Menggunakan definisi limit


$$\lim_{h\rightarrow 0}{\frac{\sqrt{2\,\left(x+h\right)+1}-\sqrt{2\,x
 +1}}{h}}=\frac{1}{\sqrt{2\,x+1}}$$\>$showev('diff(g(x), x)) // Menggunakan perintah diff


$$\frac{d}{d\,x}\,\sqrt{2\,x+1}=\frac{1}{\sqrt{2\,x+1}}$$\>p &= ratsimp(((g(x+h)-g(x))/h) \* ((g(x+h)+g(x))/(g(x+h)+g(x))));

\>$limit(p, h, 0) // Langkah demi langkah dengan Maxima


$$\frac{1}{\sqrt{2\,x+1}}$$\>plot2d(["g(x)", "1/sqrt(2\*x + 1)"], 0, 5, color=[blue, red]):


![images/Tugas%205%20minggu%209-10-121.png](images/Tugas%205%20minggu%209-10-121.png)

3. Fungsi Rasional (Pecahan): r(x) = (x + 1)/(x - 2)


\>function r(x) &= (x + 1)/(x - 2);

\>$showev('limit((r(x+h)-r(x))/h, h, 0)) // Menggunakan definisi limit


$$\lim_{h\rightarrow 0}{\frac{\frac{x+h+1}{x+h-2}-\frac{x+1}{x-2}}{h}
 }=-\frac{3}{x^2-4\,x+4}$$\>$showev('diff(r(x), x)) // Menggunakan perintah diff


$$\frac{d}{d\,x}\,\left(\frac{x+1}{x-2}\right)=\frac{1}{x-2}-\frac{x+
 1}{\left(x-2\right)^2}$$\>p &= ratsimp((r(x+h) - r(x))/h);

\>$limit(p, h, 0) // Langkah demi langkah dengan Maxima


$$-\frac{3}{x^2-4\,x+4}$$\>plot2d(["r(x)", "-3/(x - 2)^2"], -2, 6, color=[blue, red]):


![images/Tugas%205%20minggu%209-10-125.png](images/Tugas%205%20minggu%209-10-125.png)

4. Fungsi Trigonometri: t(x) = cos(2x)


\>function t(x) &= cos(2\*x);

\>$showev('limit((t(x+h)-t(x))/h, h, 0)) // Menggunakan definisi limit


$$\lim_{h\rightarrow 0}{\frac{\cos \left(2\,\left(x+h\right)\right)-
 \cos \left(2\,x\right)}{h}}=-4\,\cos x\,\sin x$$\>$showev('diff(t(x), x)) // Menggunakan perintah diff


$$\frac{d}{d\,x}\,\cos \left(2\,x\right)=-2\,\sin \left(2\,x\right)$$\>p &= trigexpand(cos(2\*(x+h)) - cos(2\*x));

\>$limit(p/h, h, 0) // Langkah demi langkah dengan Maxima


$$-4\,\cos x\,\sin x$$\>plot2d(["t(x)", "-2\*sin(2\*x)"], -pi, pi, color=[blue, red]):


![images/Tugas%205%20minggu%209-10-129.png](images/Tugas%205%20minggu%209-10-129.png)

5. Fungsi Eksponensial: u(x) = e^(-3x)


\>function u(x) &= E^(-3\*x);

\>$showev('limit(factor((u(x+h)-u(x))/h), h, 0)) // Menggunakan definisi limit (dengan faktorisasi)


$$-\lim_{h\rightarrow 0}{\frac{\left(e^{h}-1\right)\,\left(e^{2\,h}+e
 ^{h}+1\right)\,e^{-3\,x-3\,h}}{h}}=-3\,e^ {- 3\,x }$$\>$showev('diff(u(x), x)) // Menggunakan perintah diff


$$\frac{d}{d\,x}\,e^ {- 3\,x }=-3\,e^ {- 3\,x }$$\>p &= factor(E^(-3\*(x+h)) - E^(-3\*x));

\>$limit(p/h, h, 0) // Langkah demi langkah dengan Maxima


$$-3\,e^ {- 3\,x }$$\>plot2d(["u(x)", "-3\*exp(-3\*x)"], -1, 2, color=[blue, red]):


![images/Tugas%205%20minggu%209-10-133.png](images/Tugas%205%20minggu%209-10-133.png)

    

# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan
Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa
fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu
menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan
Teorema Dasar Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk
menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki
antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode
numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$no


\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/Tugas%205%20minggu%209-10-139.png](images/Tugas%205%20minggu%209-10-139.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


maxima: 'integrate(f(x),x,0,pi)


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/Tugas%205%20minggu%209-10-148.png](images/Tugas%205%20minggu%209-10-148.png)

Integral tentu


maxima: 'integrate(f(x),x,0,pi)


dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x)
tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))


Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk
x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar
sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup
semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Tunjukkan kebenaran hasil di atas!


Misalkan latex: I = \int_0^\infty e^{-x^2} dx. Karena variabel
integrasi bersifat dummy, maka:


$$I^2 = \left(\int_{0}^{\infty} e^{-x^2}\,dx\right)\left(\int_{0}^{\infty} e^{-y^2}\,dy\right) = \int_{0}^{\infty}\int_{0}^{\infty} e^{-(x^2+y^2)}\,dx\,dy$$Ubah ke koordinat kutub (polar) dengan x = r cos(\theta), y = r
sin(\theta), x^2 + y^2 = r^2, dan dx dy = r dr d\theta, serta batas 0
\le \theta \le \frac{\pi}{2} dan 0 \le r &lt; \infty:


$$I^2 = \int_{0}^{\pi/2}\int_{0}^{\infty} e^{-r^2} r\,dr\,d\theta = \left(\int_{0}^{\pi/2} d\theta\right) \left(\int_{0}^{\infty} r e^{-r^2}\,dr\right)$$$$I^2 = \left[\theta\right]_{0}^{\pi/2} \cdot \left[-\frac{1}{2}e^{-r^2}\right]_{0}^{\infty} = \frac{\pi}{2} \cdot \left(0 - \left(-\frac{1}{2}\right)\right) = \frac{\pi}{4}$$Karena e^{-x^2} &gt; 0, maka I &gt; 0, sehingga diperoleh:


$$I = \sqrt{\frac{\pi}{4}} = \frac{\sqrt{\pi}}{2}$$Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif,
sehingga integral tentunya hanya dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/Tugas%205%20minggu%209-10-155.png](images/Tugas%205%20minggu%209-10-155.png)

Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))


Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/Tugas%205%20minggu%209-10-157.png](images/Tugas%205%20minggu%209-10-157.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/Tugas%205%20minggu%209-10-161.png](images/Tugas%205%20minggu%209-10-161.png)

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 0.07 , 
 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16 , 0.17
  , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 1 , 
 1.014997750101248 , 1.029982003239722 , 1.044939274599006 , 
 1.05985610364446 , 1.0747190662368 , 1.089514786712912 , 
 1.10422994992305 , 1.118851313213567 , 1.133365718344415 , 
 1.14776010333067 , 1.162021514197434 , 1.176137116637545 , 
 1.190094207561581 , 1.203880226529785 , 1.217482767055615 , 
 1.230889587770742 , 1.244088623441454 , 1.257067995826556 , 
 1.269816024366985 , 1.282321236697518 , 1.294572378971135 , 
 1.306558425986717 , 1.318268591110984 , 1.329692335985737 , 
 1.340819380011667 , 1.351639709600205 , 1.362143587185071 , 
 1.37232155998543 , 1.382164468512753 , 1.391663454813742 , 
 1.400809970441889 , 1.409595784150499 , 1.41801298930026 , 
 1.426054010974682 , 1.433711612797009 , 1.440978903442474 , 
 1.447849342840024 , 1.454316748057942 , 1.460375298868068 , 
 1.466019542983613 , 1.471244400965849 , 1.476045170795258 , 
 1.480417532103036 , 1.484357550059133 , 1.48786167891333 , 
 1.49092676518618 , 1.493550050506925 , 1.495729174095843 , 
 1.49746217488879 , 1.498747493302027 , 1.499583972635738 , 
 1.499970860114983 , 1.499907807567145 , 1.499394871735262 , 
 1.498432514226959 , 1.497021601099038 , 1.495163402078079 , 
 1.492859589417777 , 1.490112236394023 , 1.486923815439098 , 
 1.483297195916649 , 1.479235641539457 , 1.474742807432315 , 
 1.469822736842662 , 1.464479857501934 , 1.458718977640905 , 
 1.4525452816626 , 1.44596432547669 , 1.438982031499539 , 
 1.431604683324436 , 1.423838920066784 , 1.415691730389341 , 
 1.407170446212898 , 1.398282736118043 , 1.38903659844396 , 
 1.379440354090461 , 1.369502639029735 , 1.359232396534563 , 
 1.348638869129968 , 1.337731590275575 , 1.326520375786132 , 
 1.315015314997945 , 1.303226761689157 , 1.29116532476204 , 
 1.278841858695708 , 1.26626745377781 , 1.253453426124026 , 
 1.240411307494323 , 1.227152834915152 , 1.213689940116914 , 
 1.200034738796209 , 1.186199519712527 , 1.172196733629194 , 
 1.158038982108526 , 1.143739006171271 , 1.129309674830555 , 
 1.114763973510631 , 1.100114992360884 , 1.085375914475572 \right] $$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 1 , 
 1.014947000636657 , 1.029776013705529 , 1.044469087191079 , 
 1.059008331806833 , 1.073375947255439 , 1.087554248364218 , 
 1.101525691055367 , 1.11527289811021 , 1.128778684687222 , 
 1.142026083553954 , 1.154998369993414 , 1.16767908634602 , 
 1.180052066148761 , 1.192101457833886 , 1.203811747950136 , 
 1.215167783870255 , 1.226154795949382 , 1.236758419099762 , 
 1.246964713748154 , 1.256760186143285 , 1.266131807981756 , 
 1.275067035321848 , 1.283553826755846 , 1.29158066081265 , 
 1.29913655256367 , 1.306211069406282 , 1.312794346000405 , 
 1.318877098335118 , 1.324450636903608 , 1.329506878966172 , 
 1.334038359882425 , 1.338038243495345 , 1.341500331551311 , 
 1.344419072141793 , 1.346789567153917 , 1.348607578718725 , 
 1.349869534647481 , 1.350572532848044 , 1.350714344714907 , 
 1.350293417488142 , 1.349308875578123 , 1.347760520854542 , 
 1.345648831899879 , 1.342974962229111 , 1.339740737479097 , 
 1.335948651572729 , 1.331601861864506 , 1.326704183275865 , 
 1.321260081430156 , 1.315274664798767 , 1.308753675871437 , 
 1.301703481365363 , 1.294131061489226 , 1.286043998279732 , 
 1.277450463029762 , 1.268359202828647 , 1.25877952623647 , 
 1.248721288115691 , 1.238194873644713 , 1.227211181539273 , 
 1.215781606508839 , 1.203918020976346 , 1.191632756090801 , 
 1.17893858206338 , 1.165848687858719 , 1.152376660274093 , 
 1.138536462440146 , 1.124342411777761 , 1.10980915744646 , 
 1.094951657320579 , 1.079785154530145 , 1.064325153604093 , 
 1.04858739625406 , 1.032587836837555 , 1.0163426175398 , 
 0.999868043313951 , 0.9831805566197906 , 0.9662967120012925 , 
 0.9492331505436565 , 0.932006574250646 , 0.9146337203831 , 
 0.897131335799599 , 0.8795161513401855 , 0.8618048562939812 , 
 0.8440140729913906 , 0.8261603315613344 , 0.8082600448937051 , 
 0.7903294838468643 , 0.7723847527396025 , 0.754441765166499 , 
 0.7365162201750889 , 0.7186235788426429 , 0.7007790412897039 , 
 0.6829975241668103 , 0.6652936386500562 , 0.6476816689803099 , 
 0.6301755515800127 , 0.6127888547805567 , 0.595534759192214 \right] $$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)

\>&remvalue(t);

\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\left[ 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0
  , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0
  , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0
  , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0
  , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0
  , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0 , 0
  , 0 , 0 , 0 , 0 , 0 \right] $$\> 


\>clear x;


Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    Function ds not found.
    Try list ... to find functions!
    Error in expression: ds(x)
    %mapexpression1:
        return expr(x,args());
    Error in map.
    %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

Spiral Logaritmik


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/Tugas%205%20minggu%209-10-165.png](images/Tugas%205%20minggu%209-10-165.png)

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=e^{a\,t}\,\cos t$$\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=e^{a\,t}\,\sin t$$\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


$${\it df}\left(t\right)=\sqrt{a^2+1}\,e^{a\,t}$$\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Persamaan lingkaran berjari-jari r dalam bentuk parametrik untuk 0 \le
t \le 2\pi adalah:


$$x(t) = r\cos(t), \quad y(t) = r\sin(t)$$

Sehingga turunannya: x'(t) = -r\sin(t) dan y'(t) = r\cos(t).


Dengan rumus panjang kurva parametrik:


$$K = \int_{0}^{2\pi} \sqrt{(x'(t))^2 + (y'(t))^2}\,dt = \int_{0}^{2\pi} \sqrt{(-r\sin t)^2 + (r\cos t)^2}\,dt$$$$K = \int_{0}^{2\pi} \sqrt{r^2(\sin^2 t + \cos^2 t)}\,dt = \int_{0}^{2\pi} r\,dt = \Big[rt\Big]_{0}^{2\pi} = 2\pi r$$Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/Tugas%205%20minggu%209-10-173.png](images/Tugas%205%20minggu%209-10-173.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/Tugas%205%20minggu%209-10-176.png](images/Tugas%205%20minggu%209-10-176.png)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/Tugas%205%20minggu%209-10-178.png](images/Tugas%205%20minggu%209-10-178.png)

Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/Tugas%205%20minggu%209-10-179.png](images/Tugas%205%20minggu%209-10-179.png)

Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$l^3\,x^3+x^3-3\,l\,x^2$$$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/Tugas%205%20minggu%209-10-183.png](images/Tugas%205%20minggu%209-10-183.png)

Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+
 36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}
 }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2. 


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/Tugas%205%20minggu%209-10-186.png](images/Tugas%205%20minggu%209-10-186.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)
 ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\sqrt{x^2+1}$$$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{
 2}$$    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/Tugas%205%20minggu%209-10-190.png](images/Tugas%205%20minggu%209-10-190.png)

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$3\,\int_{0}^{\frac{1}{\sqrt{3}}}{x\,\sqrt{9\,x^2+4}\;dx}=3\,\left(
 \frac{7^{\frac{3}{2}}}{27}-\frac{8}{27}\right)$$$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=
 2.337835372767141$$## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
                                r (t - sin(t))
    

\>y &= r\*(1-cos(t))


    
                                r (1 - cos(t))
    

Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


    Error : r*(t-sin(t))-sin(r*(t-sin(t))) does not produce a real or column vector
    
    Error generated by error() command
    
    adaptiveeval:
        error(f$|" does not produce a real or column vector"); 
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        dw/n,dw/n^2,dw/n;args());

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


    Maxima said:
    diff: second argument must be a variable; found r*(t-sin(t))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ds &amp;= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds ...
                                                 ^

\>ds &= trigsimp(ds); $ds

\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


    Maxima said:
    defint: variable of integration must be a simple or subscripted variable.
    defint: found r*(t-sin(t))
    #0: showev(f='integrate(ds,r*(t-sin(t)),0,2*pi))
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    $showev('integrate(ds,x,0,2*pi)) // hitung panjang sikloid sat ...
                                     ^

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    Illegal function result in map.
    %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    Wrong argument!
    
    Cannot combine a symbolic expression here.
    Did you want to create a symbolic expression?
    Then start with &amp;.
    
    Try "trace errors" to inspect local variables after errors.
    romberg:
        if cols(y)==1 then return y*(b-a); endif;
    Error in:
    romberg(mxm("ds"),0,2*pi) // cara lain hitung secara numerik ...
                             ^

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva



Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:


dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


Ini berarti bahwa vektor singgung


memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang
arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):


Nilai


disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


\>fx &= r\*cos(t); fy &=r\*sin(t);

\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    
                                     r t
    

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


$$\frac{1}{r}$$Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


(Silakan Anda turunkan rumus tersebut!)


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$r\,\left(1-\cos t\right)=b\,r\,\left(t-\sin t\right)+a\,r^2\,\left(
 t-\sin t\right)^2+c$$\>&remvalue(x,y);

\>clear x;

\>clear y;

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=0$$\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


$$y=x^2+x+1$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{
 \frac{3}{2}}}$$Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/Tugas%205%20minggu%209-10-199.png](images/Tugas%205%20minggu%209-10-199.png)

Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


(Silakan Anda turunkan sendiri!)


Contoh 1:


Parabola 


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+a\,x^2+b\,x+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    
                                  2 a x + b
    
    
                                     2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


# Latihan

* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah integral tentu dengan batas-batas yang menarik (Anda
* tentukan sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar
* kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y= f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b,
* yakni


(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar
benda hasil perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari x=a sampai x=b dengan menggunakan rumus:


(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t), r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian
dengan t=t1, maka rumus di atas akan menjadi:


* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
*   a. koordinat Kartesius (persamaan y=f(x))
*   b. koordinat kutub ( r=r(theta))
*   c. persamaan parametrik x=x(t), y=y(t)
*   d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.


\>x=1 //5 Fungsi yang Dapat Diintegralkan (Antiturunan, Integral Tentu, & Grafik)


    1

\>clear x;


1. Fungsi Polinomial: f1(x) = 3x^2 - 2x + 1 pada [0, 2]


\>function f1(x) &= 3\*x^2 - 2\*x + 1;

\>$showev('integrate(f1(x), x))


$$\int {3\,x^2-2\,x+1}{\;dx}=x^3-x^2+x$$\>$showev('integrate(f1(x), x, 0, 2))


$$\int_{0}^{2}{3\,x^2-2\,x+1\;dx}=6$$\>plot2d("f1(x)", -0.5, 2.5, \>filled, style="/", fillcolor=cyan):


![images/Tugas%205%20minggu%209-10-204.png](images/Tugas%205%20minggu%209-10-204.png)

2. Fungsi Trigonometri: f2(x) = sin(2x) + cos(x) pada [0, pi/2]


\>function f2(x) &= sin(2\*x) + cos(x);

\>$showev('integrate(f2(x), x))


$$\int {\sin \left(2\,x\right)+\cos x}{\;dx}=\sin x-\frac{\cos \left(
 2\,x\right)}{2}$$\>$showev('integrate(f2(x), x, 0, pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\sin \left(2\,x\right)+\cos x\;dx}=2$$\>plot2d("f2(x)", 0, pi/2, \>filled, style="/", fillcolor=green):


![images/Tugas%205%20minggu%209-10-207.png](images/Tugas%205%20minggu%209-10-207.png)

3. Fungsi Eksponensial: f3(x) = x * e^(-x) pada [0, 3]


\>function f3(x) &= x\*exp(-x);

\>$showev('integrate(f3(x), x))


$$\int {x\,e^ {- x }}{\;dx}=\left(-x-1\right)\,e^ {- x }$$\>$showev('integrate(f3(x), x, 0, 3))


$$\int_{0}^{3}{x\,e^ {- x }\;dx}=1-4\,e^ {- 3 }$$\>plot2d("f3(x)", 0, 3, \>filled, style="/", fillcolor=yellow):


![images/Tugas%205%20minggu%209-10-210.png](images/Tugas%205%20minggu%209-10-210.png)

4. Fungsi Rasional: f4(x) = 4 / (1 + x^2) pada [0, 1]


\>function f4(x) &= 4/(1 + x^2);

\>$showev('integrate(f4(x), x))


$$4\,\int {\frac{1}{x^2+1}}{\;dx}=4\,\arctan x$$\>$showev('integrate(f4(x), x, 0, 1))


$$4\,\int_{0}^{1}{\frac{1}{x^2+1}\;dx}=\pi$$\>plot2d("f4(x)", 0, 1, \>filled, style="/", fillcolor=red):


![images/Tugas%205%20minggu%209-10-213.png](images/Tugas%205%20minggu%209-10-213.png)

5. Fungsi Irasional (Akar): f5(x) = x * sqrt(x^2 + 9) pada [0, 4]


\>function f5(x) &= x\*sqrt(x^2 + 9);

\>$showev('integrate(f5(x), x))


$$\int {x\,\sqrt{x^2+9}}{\;dx}=\frac{\left(x^2+9\right)^{\frac{3}{2}}
 }{3}$$\>$showev('integrate(f5(x), x, 0, 4))


$$\int_{0}^{4}{x\,\sqrt{x^2+9}\;dx}=\frac{98}{3}$$\>plot2d("f5(x)", 0, 4, \>filled, style="/", fillcolor=blue):


![images/Tugas%205%20minggu%209-10-216.png](images/Tugas%205%20minggu%209-10-216.png)

1. Fungsi g1(x) = sin(x^2) (Integral Fresnel) pada [0, 2]


\>function g1(x) &= sin(x^2);

\>$showev('integrate(g1(x), x))


$$\int {\sin x^2}{\;dx}=\frac{\sqrt{\pi}\,\left(\left(\sqrt{2}\,i+
 \sqrt{2}\right)\,\mathrm{erf}\left(\frac{\left(\sqrt{2}\,i+\sqrt{2}
 \right)\,x}{2}\right)+\left(\sqrt{2}\,i-\sqrt{2}\right)\,
 \mathrm{erf}\left(\frac{\left(\sqrt{2}\,i-\sqrt{2}\right)\,x}{2}
 \right)+\left(\sqrt{2}-\sqrt{2}\,i\right)\,\mathrm{erf}\left(\sqrt{-
 i}\,x\right)+\left(\sqrt{2}\,i+\sqrt{2}\right)\,\mathrm{erf}\left(
 \left(-1\right)^{\frac{1}{4}}\,x\right)\right)}{16}$$\>integrate("g1(x)", 0, 2) // Perhitungan numerik EMT


    0.804776489344

\>plot2d("g1(x)", 0, 2, \>filled, style="/", fillcolor=cyan):


![images/Tugas%205%20minggu%209-10-218.png](images/Tugas%205%20minggu%209-10-218.png)

2. Fungsi g2(x) = sin(x)/x (Integral Sinus) pada [0.1, pi]


\>function g2(x) &= sin(x)/x;

\>$showev('integrate(g2(x), x))


$$\int {\frac{\sin x}{x}}{\;dx}=\frac{i\,{\it gamma\_\_incomplete}
 \left(0 , -i\,x\right)-i\,{\it gamma\_\_incomplete}\left(0 , i\,x
 \right)}{2}$$\>integrate("g2(x)", 0.1, pi)


    1.75199259087

\>plot2d("g2(x)", 0.1, pi, \>filled, style="/", fillcolor=green):


![images/Tugas%205%20minggu%209-10-220.png](images/Tugas%205%20minggu%209-10-220.png)

3. Fungsi g3(x) = sqrt(1 + x^3) pada [0, 2]


\>function g3(x) &= sqrt(1 + x^3);

\>$showev('integrate(g3(x), x))


$$\int {\sqrt{x^3+1}}{\;dx}=\int {\sqrt{x^3+1}}{\;dx}$$\>integrate("g3(x)", 0, 2)


    3.2413092632

\>plot2d("g3(x)", 0, 2, \>filled, style="/", fillcolor=red):


![images/Tugas%205%20minggu%209-10-222.png](images/Tugas%205%20minggu%209-10-222.png)

\>function c1(x) &= 4 - x^2; function c2(x) &= x^2 - 2\*x;

\>titik &= solve(c1(x) = c2(x), x); $titik // Titik potong di x = -1 dan x = 2


$$\left[ x=2 , x=-1 \right] $$\>$showev('integrate(c1(x) - c2(x), x, -1, 2)) // Luas daerah eksak = 9


$$\int_{-1}^{2}{-2\,x^2+2\,x+4\;dx}=9$$\>x = linspace(-1, 2, 200); xi = flipx(x); ...  
\>   plot2d("c1(x)", -2, 3); plot2d("c2(x)", \>add); ...  
\>   plot2d(x|xi, c1(x)|c2(xi), \>filled, style="/", fillcolor=yellow, \>add):


![images/Tugas%205%20minggu%209-10-225.png](images/Tugas%205%20minggu%209-10-225.png)

\>function vp(x) &= sqrt(x) + 1;

\>$showev('integrate(pi \* vp(x)^2, x, 0, 4)) // Volume eksak = 68\*pi/3


$$\pi\,\int_{0}^{4}{\left(\sqrt{x}+1\right)^2\;dx}=\frac{68\,\pi}{3}$$\>$float(%)


$$3.141592653589793\,\int_{0.0}^{4.0}{\left(\sqrt{x}+1.0\right)^2\;dx
 }=71.20943348136865$$\>plot3d("x", "vp(x)\*cos(y)", "vp(x)\*sin(y)", a=0, b=4, c=0, d=2\*pi, n=80, \>hue, \>user):


![images/Tugas%205%20minggu%209-10-228.png](images/Tugas%205%20minggu%209-10-228.png)

1. Panjang kurva Kartesius: y = (2/3)*(x^2 + 1)^(3/2) dari x = 0 sampai x = 2


\>function pk(x) &= (2/3)\*(x^2 + 1)^(3/2);

\>dspk &= radcan(sqrt(1 + diff(pk(x), x)^2)); $ds\_pk


$${\it ds\_\_pk}$$\>$showev('integrate(ds\_pk, x, 0, 2)) // Panjang eksak = 14/3


$$2\,{\it ds\_\_pk}=2\,{\it ds\_\_pk}$$\>plot2d("pk(x)", 0, 2, color=blue):


![images/Tugas%205%20minggu%209-10-231.png](images/Tugas%205%20minggu%209-10-231.png)

2. Panjang kurva Koordinat Kutub (Kardioida): r(t) = 1 + cos(t) untuk t \in [0, 2*pi]


\>function rk(t) &= 1 + cos(t);

\>function xk(t) &= rk(t)\*cos(t); function yk(t) &= rk(t)\*sin(t);

\>dskutub &= trigsimp(radcan(sqrt(diff(xk(t), t)^2 + diff(yk(t), t)^2))); $ds\_kutub


$${\it ds\_\_kutub}$$\>$showev('integrate(ds\_kutub, t, 0, 2\*pi)) // Panjang eksak = 8


$$2\,\pi\,{\it ds\_\_kutub}=2\,\pi\,{\it ds\_\_kutub}$$\>t = linspace(0, 2\*pi, 400); plot2d(xk(t), yk(t), square=1, color=red):


![images/Tugas%205%20minggu%209-10-234.png](images/Tugas%205%20minggu%209-10-234.png)

Kurva Elips: x^2/9 + y^2/4 = 1 (pada kuadran I / setengah atas y &gt; 0)
a. Koordinat Kartesius: y = f(x) = 2*sqrt(1 - x^2/9)


\>function fkart(x) &= 2\*sqrt(1 - x^2/9);

\>kkart &= radcan(abs(diff(f\_kart(x), x, 2)) / (1 + diff(f\_kart(x), x)^2)^(3/2)); $k\_kart


$${\it k\_\_kart}$$b. Koordinat Kutub: r(theta) = 6 / sqrt(4*cos(theta)^2 + 9*sin(theta)^2)


\>function rpol(theta) &= 6 / sqrt(4\*cos(theta)^2 + 9\*sin(theta)^2);

\>kpol &= trigsimp(radcan(abs(r\_pol(theta)^2 + 2\*diff(r\_pol(theta), theta)^2 - r\_pol(theta)\*diff(r\_pol(theta), theta, 2)) / (r\_pol(theta)^2 + diff(r\_pol(theta), theta)^2)^(3/2))); $k\_pol


$${\it k\_\_pol}$$c. Persamaan Parametrik: x(t) = 3*cos(t), y(t) = 2*sin(t)


\>function xp(t) &= 3\*cos(t); function yp(t) &= 2\*sin(t);

\>kparam &= trigsimp(radcan(abs(diff(xp(t), t)\*diff(yp(t), t, 2) - diff(yp(t), t)\*diff(xp(t), t, 2)) / (diff(xp(t), t)^2 + diff(yp(t), t)^2)^(3/2))); $k\_param


$${\it k\_\_param}$$d. Persamaan Implisit: F(x,y) = 4x^2 + 9y^2 - 36 = 0


\>function F(x, y) &= 4\*x^2 + 9\*y^2 - 36;

\>Fx &= diff(F(x,y), x); Fy &= diff(F(x,y), y);

\>Fxx &= diff(F(x,y), x, 2); Fxy &= diff(diff(F(x,y), x), y); Fyy &= diff(F(x,y), y, 2);

\>kimp &= radcan(abs(Fy^2\*Fxx - 2\*Fx\*Fy\*Fxy + Fx^2\*Fyy) / (Fx^2 + Fy^2)^(3/2)); $k\_imp


$${\it k\_\_imp}$$Verifikasi nilai kurvatur di titik puncak atas (0, 2) -&gt; t = pi/2:
Kartesius (x=0): 4/9 | Kutub (theta=pi/2): 4/9 | Parametrik (t=pi/2): 4/9 | Implisit (x=0, y=2): 4/9


\>$kkart with x=0, $k\_param with t=pi/2, $k\_imp with [x=0, y=2]


$$\frac{\left| {\it \%at}\left(\frac{d^2}{d\,x^2}\,{\it f\_\_kart}
 \left(x\right) , x=0\right)\right| }{\left({\it \%at}^2\left(\frac{d
 }{d\,x}\,{\it f\_\_kart}\left(x\right) , x=0\right)+1\right)^{\frac{
 3}{2}}}$$$${\it k\_\_param}$$$${\it k\_\_imp}$$Plot Kurva Asli (Biru) dan Lingkaran Oskulasi di titik (0, 2) (Merah)
Di titik (0, 2), kappa = 4/9, maka radius R = 9/4 = 2.25, pusat lingkaran di (0, 2 - 2.25) = (0, -0.25)


\>t = linspace(0, 2\*pi, 400);

\>plot2d(3\*cos(t), 2\*sin(t), a=-3.5, b=3.5, c=-3, d=3, square=1, color=blue); ...  
\>   plot2d(2.25\*cos(t), -0.25 + 2.25\*sin(t), \>add, color=red, style="--"); ...  
\>   plot2d([0], [2], \>add, \>points, color=black, style="o"):


![images/Tugas%205%20minggu%209-10-242.png](images/Tugas%205%20minggu%209-10-242.png)

Plot Kurva Kurvatur kappa(t) (Merah) dan Kurva Radius Kelengkungan R(t) (Hijau)


\>function kap(t) &= 6 / (9\*sin(t)^2 + 4\*cos(t)^2)^(3/2);

\>plot2d("kap(x)", 0, 2\*pi, c=0, d=5, color=red); ...  
\>   plot2d("1/kap(x)", 0, 2\*pi, \>add, color=green):


![images/Tugas%205%20minggu%209-10-243.png](images/Tugas%205%20minggu%209-10-243.png)

# Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh pengguanaan EMT dan
Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga
suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
* (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan
* simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik
maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/Tugas%205%20minggu%209-10-244.png](images/Tugas%205%20minggu%209-10-244.png)

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan
habis diambil oleh bank dengan ketentuan bunga dan biaya administrasi
seperti di atas.


Agar saldo tabungan tidak berkurang (konstan), bunga bersih bulanan
(setelah pajak 20%) minimal harus sama dengan biaya administrasi
bulanan:


$$0.8 \cdot r \cdot A \ge a$$Dengan bunga bulanan r = 0.005 (0.5%) dan biaya administrasi a =
10.000:


\>$solve(0.8\*0.005\*A = 10000, A)


$$\left[ A=2500000 \right] $$Diperoleh tabungan minimal adalah Rp2.500.000 (2,5 juta).
Berikut verifikasi iterasinya selama 120 bulan (10 tahun):


\>r=0.005;

\>plot2d(iterate("(1+0.8\*r)\*x-10000", 2400000, n=120), color=red); ... // Kurang dari 2,5 juta (lama-kelamaan habis)

\>plot2d(iterate("(1+0.8\*r)\*x-10000", 2500000, n=120), color=blue, \>add); ... // Tepat 2,5 juta (saldo konstan/aman)

\>plot2d(iterate("(1+0.8\*r)\*x-10000", 2600000, n=120), color=green, \>add): // Lebih dari 2,5 juta (saldo terus bertambah)


![images/Tugas%205%20minggu%209-10-247.png](images/Tugas%205%20minggu%209-10-247.png)

Berikut adalah perhitungan minimal tabungan agar aman di bank dengan
bunga sebesar r dan biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


$$\left[ A=\frac{5\,a}{4\,r} \right] $$$$\left[ A=2500.0 \right] $$Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/Tugas%205%20minggu%209-10-251.png](images/Tugas%205%20minggu%209-10-251.png)

Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/Tugas%205%20minggu%209-10-252.png](images/Tugas%205%20minggu%209-10-252.png)

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/Tugas%205%20minggu%209-10-253.png](images/Tugas%205%20minggu%209-10-253.png)

\> 


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


![images/Tugas%205%20minggu%209-10-254.png](images/Tugas%205%20minggu%209-10-254.png)

# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


Satu-satunya solusi adalah


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.


Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal. 


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil
iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/Tugas%205%20minggu%209-10-255.png](images/Tugas%205%20minggu%209-10-255.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh
iterasi di dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir
iterasi dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


![images/Tugas%205%20minggu%209-10-256.png](images/Tugas%205%20minggu%209-10-256.png)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal. 


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai
matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


![images/Tugas%205%20minggu%209-10-258.png](images/Tugas%205%20minggu%209-10-258.png)

# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


$$\left[ 1+x , 1+x+\frac{x^2}{2} , 1+x+\frac{x^2}{2}+\frac{x^3}{6}
  \right] $$Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi
mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar
vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


![images/Tugas%205%20minggu%209-10-260.png](images/Tugas%205%20minggu%209-10-260.png)

Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.


\>$deret[3]


$$1+x+\frac{x^2}{2}+\frac{x^3}{6}$$\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/Tugas%205%20minggu%209-10-262.png](images/Tugas%205%20minggu%209-10-262.png)

\>$sum(sin(k\*x)/k,k,1,5)


$$\sin x+\frac{\sin \left(2\,x\right)}{2}+\frac{\sin \left(3\,x
 \right)}{3}+\frac{\sin \left(4\,x\right)}{4}+\frac{\sin \left(5\,x
 \right)}{5}$$Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/Tugas%205%20minggu%209-10-264.png](images/Tugas%205%20minggu%209-10-264.png)

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/Tugas%205%20minggu%209-10-265.png](images/Tugas%205%20minggu%209-10-265.png)

# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom. 


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/Tugas%205%20minggu%209-10-266.png](images/Tugas%205%20minggu%209-10-266.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{
 1}{k+3^{k}}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1
 }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1
 }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{x^{k}}{k!}}=\sum_{k=0}^{\infty }{\frac{x
 ^{k}}{k!}}$$\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


$$e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120
 }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{
 362880}+\frac{x^{10}}{3628800}$$\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{
 3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-
 \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{
 \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1
 +x\right)^{10}}{10}+x$$# Eksplorasi Barisan, Deret, dan Deret Taylor

1. Limit Barisan
Menghitung limit barisan a_n = (3n^2 + 2n - 1)/(5n^2 - 4) dan b_n = (1 + 3/n)^n saat n -&gt; tak hingga:


\>$showev('limit((3\*n^2 + 2\*n - 1)/(5\*n^2 - 4), n, inf))


$$\lim_{n\rightarrow \infty }{\frac{-1+2\,n+3\,n^2}{-4+5\,n^2}}=
 \frac{3}{5}$$\>$showev('limit((1 + 3/n)^n, n, inf))


$$\lim_{n\rightarrow \infty }{\left(1+\frac{3}{n}\right)^{n}}=e^3$$2. Jumlah Parsial dan Jumlah Tak Hingga Deret Teleskopik &amp; Geometri
Menghitung jumlah parsial ke-n dan jumlah tak hingga dari deret \sum_{k=1}^{\infty} \frac{1}{k(k+1)}:


\>$'sum(1/(k\*(k+1)), k, 1, n) = factor(ev(sum(1/(k\*(k+1)), k, 1, n), simpsum=true))


$$\sum_{k=1}^{n}{\frac{1}{k\,\left(1+k\right)}}=\sum_{k=1}^{n}{\frac{
 1}{k\,\left(1+k\right)}}$$\>$'sum(1/(k\*(k+1)), k, 1, inf) = ev(sum(1/(k\*(k+1)), k, 1, inf), simpsum=true)


$$\sum_{k=1}^{\infty }{\frac{1}{k\,\left(1+k\right)}}=\sum_{k=1}^{
 \infty }{\frac{1}{k+k^2}}$$3. Deret Taylor Fungsi Trigonometri dan Visualisasi Hampiran Polinomialnya
Deret Taylor sin(x) di sekitar x = 0 sampai orde ke-9:


\>$'sin(x) = taylor(sin(x), x, 0, 9)


$$\sin x=x-\frac{x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040}+\frac{x^9}{
 362880}$$Visualisasi hampiran deret Taylor orde 1, 3, 5, dan 7 terhadap kurva asli y = sin(x):


\>deretsin &= makelist(taylor(sin(x), x, 0, 2\*k-1), k, 1, 4); $deret\_sin


$${\it deret\_\_sin}$$\>plot2d("sin(x)", -2\*pi, 2\*pi, color=black, thickness=2);

\>plot2d(mxm2str("deretsin"), \>add, color=2:5):


![images/Tugas%205%20minggu%209-10-287.png](images/Tugas%205%20minggu%209-10-287.png)

