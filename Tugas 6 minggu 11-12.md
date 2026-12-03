# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
   setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
   setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
   plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
   plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
   plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
   plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
   plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
   turnLeft(v):   memutar vektor v ke kiri  
   turnRight(v):  memutar vektor v ke kanan  
   normalize(v): normal vektor v  
   crossProduct(v, w): hasil kali silang vektorv dan w.  
   lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
   lineWithDirection(A,v): garis melalui A searah vektor v  
   getLineDirection(g): vektor arah (gradien) garis g  
   getNormal(g): vektor normal (tegak lurus) garis g  
   getPointOnLine(g):  titik pada garis g  
   perpendicular(A, g):  garis melalui A tegak lurus garis g  
   parallel (A, g):  garis melalui A sejajar garis g  
   lineIntersection(g, h):  titik potong garis g dan h  
   projectToLine(A, g):   proyeksi titik A pada garis g  
   distance(A, B):  jarak titik A dan B  
   distanceSquared(A, B):  kuadrat jarak A dan B  
   quadrance(A, B): kuadrat jarak A dan B  
   areaTriangle(A, B, C):  luas segitiga ABC  
   computeAngle(A, B, C):   besar sudut &lt;ABC  
   angleBisector(A, B, C): garis bagi sudut &lt;ABC  
   circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
   getCircleCenter(c):  pusat lingkaran c  
   getCircleRadius(c):  jari-jari lingkaran c  
   circleThrough(A,B,C):  lingkaran melalui A, B, C  
   middlePerpendicular(A, B): titik tengah AB  
   lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
   circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
   planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
   getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
   sisi positif (kanan/atas) garis  
   quad(A,B): kuadrat jarak AB  
   spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
   alpha sudut yang menghadap sisi a.  
   crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
   triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
   doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarkan titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian gambar tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi geometri mencakup fungsi-fungsi untuk membuat garis dan lingkaran.
Format untuk garis adalah [a,b,c], yang merepresentasikan garis dengan
persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis tegak lurus yang melalui A terhadap BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Serta titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan titik tersebut.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/Tugas%206%20minggu%2011-12-001.png](images/Tugas%206%20minggu%2011-12-001.png)

Hitung luas ABC:


%image% EMT4Geometry-002.png
// latex: L_{\triangle ABC}= \frac{1}{2}AD.BC.


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Besar sudut di titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang buat lingkaran luar segitiga tersebut.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/Tugas%206%20minggu%2011-12-002.png](images/Tugas%206%20minggu%2011-12-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam plot.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/Tugas%206%20minggu%2011-12-003.png](images/Tugas%206%20minggu%2011-12-003.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


 2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


 3. Hitung luas segitiga tersebut.


 4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


 5. Gambar jari-jari lingkaran dalam.


 6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


## Penyelesaian Latihan Bagian 1

\>load geometry


    Numerical and symbolic geometry.

\>A=[1,0]; B=[0,1]; C=[2,2];

\>l=angleBisector(A,C,B);

\>g=angleBisector(C,A,B);

\>P=lineIntersection(l,g);

\>r=norm(P-projectToLine(P,lineThrough(A,B)));


1. Menentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC
Titik singgung adalah proyeksi titik pusat lingkaran dalam (P) ke masing-masing sisi segitiga.


\>T1=projectToLine(P,lineThrough(B,C)) // titik singgung pada sisi a (BC)


    [0.632456,  1.31623]

\>T2=projectToLine(P,lineThrough(A,C)) // titik singgung pada sisi b (AC)


    [1.31623,  0.632456]

\>T3=projectToLine(P,lineThrough(A,B)) // titik singgung pada sisi c (AB)


    [0.5,  0.5]

2. Menggambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut


\>setPlotRange(-0.5,2.5,-0.5,2.5);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,"c"); plotSegment(B,C,"a"); plotSegment(A,C,"b");

\>plotCircle(circleWithCenter(P,r));

\>color(4);

\>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3");

\>plotSegment(T1,T2); plotSegment(T2,T3); plotSegment(T3,T1);

\>color(1):


![images/Tugas%206%20minggu%2011-12-004.png](images/Tugas%206%20minggu%2011-12-004.png)

Segitiga T1T2T3 merupakan segitiga lancip (segitiga kontak/intouch triangle). 
Kita dapat mengecek besar ketiga sudutnya untuk membuktikannya:


\>degprint(computeAngle(T3,T1,T2))


    54°13'2.91''

\>degprint(computeAngle(T1,T2,T3))


    54°13'2.91''

\>degprint(computeAngle(T2,T3,T1))


    71°33'54.18''

3. Menghitung luas segitiga T1T2T3


\>L\_singgung=areaTriangle(T1,T2,T3)


    Variable L not found!
    Error in:
    L_singgung=areaTriangle(T1,T2,T3) ...
              ^

4. Menunjukkan bahwa garis bagi sudut ketiga (&lt;ABC) juga melalui pusat lingkaran dalam P


\>m=angleBisector(A,B,C); // garis bagi sudut di B

\>color(2); plotLine(m):


![images/Tugas%206%20minggu%2011-12-005.png](images/Tugas%206%20minggu%2011-12-005.png)

Jika hasil substitusi P ke persamaan garis bagi m bernilai 0 (atau jarak P ke m = 0), 
maka terbukti P terletak pada garis bagi ketiga:


\>distance(P,projectToLine(P,m))


    0

5. Menggambar jari-jari lingkaran dalam


\>color(3);

\>plotSegment(P,T1,"r");

\>plotSegment(P,T2,"r");

\>plotSegment(P,T3,"r");

\>color(1):


![images/Tugas%206%20minggu%2011-12-006.png](images/Tugas%206%20minggu%2011-12-006.png)

6. Menghitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC


\>cluar=circleThrough(A,B,C);

\>R=getCircleRadius(cluar);

\>LuasLingkaranLuar=pi\*R^2


    4.36332312999

\>LuasLingkaranDalam=pi\*r^2


    0.81601903655

\>LuasSegitiga=areaTriangle(A,B,C)


    1.5

Hubungan dengan luas segitiga ABC:
Diketahui rumus geometri segitiga: L = r * s  dan  L = (a * b * c) / (4 * R)
Mari kita verifikasi secara numerik di EMT:


\>a=distance(B,C); b=distance(A,C); c=distance(A,B);

\>s=(a+b+c)/2;

\>r\*s // sama dengan luas segitiga ABC (1.5)


    1.5

\>(a\*b\*c)/(4\*R) // sama dengan luas segitiga ABC (1.5)


    1.5

# Contoh 2: Geometri Smbolik

Kita dapat melakukan perhitungan geometri eksak dan simbolik
menggunakan Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak
lagi) di Maxima. Namun, sekarang kita dapat menggunakan perhitungan
simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja sama seperti fungsi Euler,
tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan garis dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$$$\left[ y=\frac{x}{2}+1 \right]$$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$$$x\,\left(y_{1}-y_{2}\right)+\left(x_{2}-x_{1}\right)\,y=x_{1}\,  \left(y_{1}-y_{2}\right)+\left(x_{2}-x_{1}\right)\,y_{1} $$$$\left[ y=\frac{-\left(x_{1}-x\right)\,y_{2}-\left(x-x_{2}\right)\,  y_{1}}{x_{2}-x_{1}} \right]$$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$$$\left[ \frac{2}{5} , \frac{6}{5} \right]$$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right]$$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2  }{6} \right]$$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat mencari perpotongan garis dengan lingkaran, serta lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan garis dengan lingkaran menghasilkan dua titik dan
jumlah titik potongnya.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/Tugas%206%20minggu%2011-12-031.png](images/Tugas%206%20minggu%2011-12-031.png)

Hal yang sama di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}   , \sqrt{7}+1 \right]  \right]$$Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama
adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/Tugas%206%20minggu%2011-12-034.png](images/Tugas%206%20minggu%2011-12-034.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


 2. Gambar lingkaran dengan pusat B melalui A.


 3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/Tugas%206%20minggu%2011-12-035.png](images/Tugas%206%20minggu%2011-12-035.png)

Selanjutnya, kita lakukan hal yang sama di Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan untuk perpotongannya cukup rumit. Namun kita dapat
menyederhanakannya jika kita menyelesaikannya untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right] $$

Ini memang sama dengan garis sumbu (middle perpendicular), yang
dihitung dengan cara yang sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}  ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}   \right]$$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,  {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] Perhatikan hasil kali gradien garis g dan h adalah:$$$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1. %image% EMT4Geometry-025.png // latex: \frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2, %image% EMT4Geometry-026.png // latex: L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)} %image% EMT4Geometry-027.png // latex: L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y. %image% EMT4Geometry-028.png // latex: L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2. %image% EMT4Geometry-029.png latex: x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/Tugas%206%20minggu%2011-12-047.png](images/Tugas%206%20minggu%2011-12-047.png)

\>&remvalue(a,b,c,x,y);

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

Ambil solusi y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)\,\left(c+b+a\right)}}{2\,a}$$$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a  \right)\,\left(c+b+a\right)}}{2\,a}$$ Kita peroleh rumus Heron.  

\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+  a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$$${\it Luas}=\frac{3\,\sqrt{39}}{4} $$

Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah
sangat dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Dan sudah jelas juga bahwa ini merupakan segitiga dengan luas maksimum
dan memiliki dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


![images/Tugas%206%20minggu%2011-12-054.png](images/Tugas%206%20minggu%2011-12-054.png)

Kasus umum juga berlaku.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$

Sekarang mari kita cari himpunan semua titik di mana b+c=d untuk suatu
konstanta d. Sudah diketahui secara umum bahwa bentuk ini adalah
elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-
 \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c
 \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-  \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c  \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$

Dan buatlah fungsi dari persamaan ini.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,
 \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,  \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} $$

Sekarang kita dapat menggambar himpunan tersebut. Sisi b bervariasi
dari 1 hingga 4. Sudah diketahui secara umum bahwa kita akan
mendapatkan sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/Tugas%206%20minggu%2011-12-062.png](images/Tugas%206%20minggu%2011-12-062.png)

Kita dapat memeriksa persamaan umum untuk elips ini, yaitu


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1, %image% EMT4Geometry-040.png $$$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1,$$di mana (xm,ym) adalah titik pusatnya, dan u serta v adalah setengah
sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$$$1$$ Kita melihat bahwa tinggi dan dengan demikian luas segitiga adalah  

maksimum untuk x=0. Jadi luas segitiga dengan a+b+c=d akan maksimum
jika segitiga tersebut sama sisi. Kita ingin menurunkan hal ini secara
analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{  \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,  \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,  a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$

Kita mendapatkan beberapa nilai minimum, yang dimiliki oleh segitiga
dengan salah satu sisinya 0, dan solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0   , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  ,   \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right]$$ Terdapat juga metode Lagrange, yaitu memaksimumkan H(a,b,c)^2  

terhadap a+b+d=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

Kita dapat membuat plot dari situasi tersebut 


Pertama tentukan titik-titiknya di Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,
 a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,  a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right]$$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$$$\left[ a , 0 \right]$$ Kemudian atur rentang plot, dan gambarkan titik-titiknya.  

\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/Tugas%206%20minggu%2011-12-076.png](images/Tugas%206%20minggu%2011-12-076.png)

Gambarkan ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/Tugas%206%20minggu%2011-12-077.png](images/Tugas%206%20minggu%2011-12-077.png)

Hitung garis sumbu di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Serta titik pusat lingkaran luar.


\>U &= lineIntersection(h,g);


Kita mendapatkan rumus untuk jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c
 +b+a}}$$$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c  +b+a}} $$

Mari kita tambahkan ini ke dalam plot.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/Tugas%206%20minggu%2011-12-080.png](images/Tugas%206%20minggu%2011-12-080.png)

Menggunakan geometri, kita menurunkan rumus sederhana


$$\frac{a}{\sin(\alpha)}=2r %image% EMT4Geometry-051.png $$$$\frac{a}{\sin(\alpha)}=2r$$untuk jari-jarinya. Kita dapat memeriksa apakah ini benar dengan
Maxima. Maxima akan memfaktorkannya hanya jika kita mengkuadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,
 \left(c+b-a\right)\,\left(c+b+a\right)}$$$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,  \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan dari sembarang segitiga yang bukan sama sisi. Garis ini merupakan
garis pusat segitiga, dan melewati beberapa titik penting yang ditentukan dari
segitiga tersebut, termasuk titik tinggi (orthocenter), titik pusat lingkaran luar (circumcenter), titik berat (centroid), titik Exeter, dan
titik pusat lingkaran sembilan titik dari segitiga.


Sebagai demonstrasi, kita akan menghitung dan menggambar garis Euler pada sebuah segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita menggunakan definisi yang terlihat
dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, kita menyiapkan area plot dan menambahkan titik-titik ke
dalamnya. Semua plot objek geometri ditambahkan ke plot saat ini.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/Tugas%206%20minggu%2011-12-085.png](images/Tugas%206%20minggu%2011-12-085.png)

Berikut adalah luas segitiga menggunakan rumus determinan. Tentu
saja, kita harus mengambil nilai mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$$$-\frac{7}{2} $$

Kita dapat menghitung koefisien dari sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Serta mendapatkan rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$$$3\,y-x=-2$$ Untuk bentuk Hesse, kita perlu menentukan sebuah titik sedemikian  

rupa sehingga titik tersebut berada di sisi positif bentuk Hesse.
Memasukkan titik tersebut akan menghasilkan jarak positif ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$

Sekarang kita hitung lingkaran luar ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{  325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$

Gambarkan lingkaran beserta titik pusatnya. Cu dan U bersifat
simbolik. Kita mengevaluasi ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/Tugas%206%20minggu%2011-12-097.png](images/Tugas%206%20minggu%2011-12-097.png)

Kita dapat menghitung perpotongan garis-garis tinggi di ABC (titik
tinggi / orthocenter) secara numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$$$\left[ \frac{11}{7} , \frac{2}{7} \right]$$ Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.  

\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$ Tambahkan garis tersebut ke plot kita.  

\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/Tugas%206%20minggu%2011-12-102.png](images/Tugas%206%20minggu%2011-12-102.png)

Titik pusat gravitasi (titik berat) seharusnya berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/Tugas%206%20minggu%2011-12-105.png](images/Tugas%206%20minggu%2011-12-105.png)

Teori menyatakan bahwa MH=2*MO. Kita perlu menyederhanakannya dengan radcan untuk mencapai hal ini.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$$$2 $$Fungsi-fungsi yang ada juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$

Persamaan untuk titik pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15  \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{  13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$

Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115  \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan lingkaran ini ke dalam plot.


\>color(5); plotCircle(LD()):


![images/Tugas%206%20minggu%2011-12-114.png](images/Tugas%206%20minggu%2011-12-114.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x  \right)^2}=0$$

Persamaan tersebut dapat digambar menjadi satu dengan gambar
sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/Tugas%206%20minggu%2011-12-117.png](images/Tugas%206%20minggu%2011-12-117.png)

Ini seharusnya berupa suatu fungsi, tetapi penyelesai (solver) bawaan Maxima hanya dapat
menemukan solusinya jika kita mengkuadratkan persamaan tersebut. Akibatnya, kita
mendapatkan solusi semu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$

%image% EMT4Geometry-073.png


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$Menambahkan solusi pertama ke plot menunjukkan bahwa kurva tersebut
memang lintasan yang kita cari. Teori menyatakan bahwa kurva tersebut
adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/Tugas%206%20minggu%2011-12-120.png](images/Tugas%206%20minggu%2011-12-120.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,  \sqrt{70}}{10} \right]$$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


    %image% EMT4Geometry-079.png

$$2.135605779339061 $$

Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik
T yang lain dan ulangi perhitungan-perhitungan di atas untuk
menunjukkan bahwa hasilnya juga sama.


\> 


## Penyelesaian Percobaan Contoh 4 (Titik T Lain pada Parabola)

\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];

\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y);

\>function g(x) &= rhs(akar[1]);


Pilih titik lain pada kurva parabola, misalnya pada x = 0 (syarat: 9 - 2x &gt;= 0 -&gt; x &lt;= 4.5)


\>T2 &= [0, g(0)]; $T2


$$\left[ 0 , 26-3\,\sqrt{70} \right] $$\>dT2C &= distance(T2,C); $fullratsimp(dT2C), $float(%) // jarak T2 ke titik C


$$\sqrt{1207-144\,\sqrt{70}}$$$$1.486459481765741$$\>U2 &= projectToLine(T2,lineThrough(A,B)); $U2 // proyeksi T2 pada garis AB


$$\left[ \frac{80-9\,\sqrt{70}}{10} , \frac{20-3\,\sqrt{70}}{10}
  \right] $$\>dT2AB &= distance(T2,U2); $fullratsimp(dT2AB), $float(%) // jarak T2 ke garis AB


$$\sqrt{1207-144\,\sqrt{70}}$$$$1.486459481765741$$Hasil keduanya sama persis (sekitar 2.36947374295), membuktikan definisi tempat kedudukan parabola.


\> 


# Contoh 5: Trigonometri Rasional

Hal ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya "Divine Proportions", Wildberger
mengusulkan untuk mengganti konsep klasik jarak dan sudut dengan kuadrans (quadrance) dan sebaran (spread).
Dengan menggunakan keduanya, dimungkinkan untuk menghindari fungsi trigonometri dalam banyak contoh, dan
tetap "rasional".


Berikut ini, saya memperkenalkan konsep-konsep tersebut, dan menyelesaikan beberapa soal. Saya menggunakan
komputasi simbolik Maxima di sini, yang menyembunyikan keunggulan utama trigonometri rasional bahwa
perhitungannya dapat dilakukan hanya dengan kertas dan pensil. Anda dipersilakan untuk memeriksa hasilnya
tanpa komputer.


Intinya adalah komputasi rasional simbolik sering kali menghasilkan hasil yang sederhana. Sebaliknya,
trigonometri klasik menghasilkan hasil trigonometri yang rumit, yang hanya dapat dievaluasi menjadi
hampiran numerik.


\>load geometry;


Sebagai pengenalan awal, kita menggunakan segitiga siku-siku dengan
perbandingan Mesir yang terkenal yaitu 3, 4, dan 5. Perintah berikut adalah
perintah Euler untuk menggambar geometri bidang yang terdapat dalam file Euler
"geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/Tugas%206%20minggu%2011-12-137.png](images/Tugas%206%20minggu%2011-12-137.png)

Tentu saja,


$$\sin(w_a)=\frac{a}{c}, %image% EMT4Geometry-082.png$$$$\sin(w_a)=\frac{a}{c},$$di mana wa adalah sudut di A. Cara biasa untuk menghitung sudut ini
adalah dengan mengambil invers dari fungsi sinus. Hasilnya adalah
sudut yang sulit dicerna, yang hanya dapat dicetak secara hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional mencoba menghindari hal ini.


Konsep pertama dari trigonometri rasional adalah kuadrans (quadrance), yang
menggantikan jarak. Sebenarnya, ini hanyalah kuadrat dari jarak. Dalam
pembahasan berikut, a, b, dan c menyatakan kuadrans dari sisi-sisinya.


Teorema Pythagoras pun menjadi sangat sederhana yaitu a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua dari trigonometri rasional adalah sebaran (spread).
Sebaran mengukur bukaan antar garis. Nilainya 0 jika garis-garisnya
sejajar, dan 1 jika garis-garisnya tegak lurus. Nilai ini merupakan
kuadrat dari sinus sudut antara kedua garis tersebut.


Sebaran dari garis AB dan AC pada gambar di atas didefinisikan sebagai


$$s_a = \sin(\alpha)^2 = \frac{a}{c}, %image% EMT4Geometry-083.png latex: s_a = \sin(\alpha)^2 = \frac{a}{c},$$di mana a dan c adalah kuadrans dari sembarang segitiga siku-siku
dengan salah satu sudutnya di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$$$\frac{9}{25} $$

Tentu saja ini lebih mudah dihitung daripada sudut. Namun Anda
kehilangan sifat bahwa sudut dapat dijumlahkan dengan mudah.


Tentu saja, kita dapat mengonversi nilai hampiran untuk sudut wa
menjadi sebaran, dan mencetaknya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik diterjemahkan menjadi "hukum
silang" (cross law) berikut.


$$(c+b-a)^2 = 4 b c \, (1-s_a) %image% EMT4Geometry-085.png$$$$(c+b-a)^2 = 4 b c \, (1-s_a)$$Di sini a, b, dan c adalah kuadrans dari sisi-sisi segitiga, dan sa
adalah sebaran di sudut A. Sisi a, seperti biasa, berhadapan dengan
sudut A.


Hukum-hukum ini diimplementasikan dalam file geometry.e yang kita muat
ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$$$\left({\it cc}+{\it bb}-{\it aa}\right)^2=4\,{\it bb}\,{\it cc}\,  \left(1-{\it saa}\right) $$

Dalam kasus kita, diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$$$1024=1024 $$

Mari kita gunakan hukum silang ini untuk mencari sebaran di A. Untuk
melakukannya, kita membuat hukum silang untuk kuadrans a, b, dan c,
lalu menyelesaikannya untuk sebaran sa yang tidak diketahui.


Anda dapat melakukannya dengan tangan secara mudah, tetapi saya
menggunakan Maxima. Tentu saja, kita mendapatkan hasil yang sudah kita
miliki sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$$$\left[ x=\frac{9}{25} \right] $$

Kita sudah mengetahui hal ini. Definisi sebaran adalah kasus khusus
dari hukum silang.


Kita juga dapat menyelesaikannya untuk a, b, c secara umum. Hasilnya
adalah rumus yang menghitung sebaran suatu sudut segitiga jika
diketahui kuadrans ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$$$\left[ x=\frac{-{\it cc}^2-\left(-2\,{\it bb}-2\,{\it aa}\right)\,  {\it cc}-{\it bb}^2+2\,{\it aa}\,{\it bb}-{\it aa}^2}{4\,{\it bb}\,  {\it cc}} \right] $$

Kita dapat membuat fungsi dari hasil tersebut. Fungsi semacam itu
sudah didefinisikan dalam file geometry.e di Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$$$\frac{9}{25} Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut segitiga dengan sisi-sisi$$$$a, \quad a, \quad \frac{4a}{7} %image% EMT4Geometry-092.png $$$$a, \quad a, \quad \frac{4a}{7}$$Hasilnya rasional, yang tidak mudah diperoleh jika kita menggunakan
trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$$$\frac{6}{7} $$

Ini adalah sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/Tugas%206%20minggu%2011-12-160.png](images/Tugas%206%20minggu%2011-12-160.png)

Menggunakan Pythagoras, mudah untuk menghitung jarak antara dua
titik. Pertama saya menggunakan fungsi distance dari file Euler untuk
geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$$$\sqrt{10} $$

Euler juga memuat fungsi untuk kuadrans antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut
bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$$$17 $$

Pertama, mari kita hitung sudut tradisional. Fungsi computeAngle
menggunakan metode biasa berdasarkan hasil kali titik dua vektor.
Hasilnya berupa hampiran titik mengambang (floating point).


$$A=<1,2>\quad B=<4,3>,\quad C=<0,4> %image% EMT4Geometry-099.png latex: A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC %image% EMT4Geometry-100.png $$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta %image% EMT4Geometry-101.png $$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}} %image% EMT4Geometry-102.png $$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right) $$

Menggunakan pensil dan kertas, kita dapat melakukan hal yang sama
dengan hukum silang. Kita masukkan kuadrans a, b, dan c ke dalam hukum
silang dan menyelesaikannya untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$$$\left[ x=\frac{49}{50} \right] $$

Itulah yang dilakukan oleh fungsi spread yang didefinisikan dalam
"geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$$$\frac{49}{170} $$

Maxima mendapatkan hasil yang sama menggunakan trigonometri biasa,
jika kita memaksanya. Maxima menyelesaikan suku sin(arccos(...))
menjadi hasil pecahan. Kebanyakan siswa tidak dapat melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$$$\frac{49}{170} $$

Setelah kita memiliki sebaran di B, kita dapat menghitung tinggi ha
pada sisi a. Ingat bahwa


$$s_b=\frac{h_a}{c} %image% EMT4Geometry-108.png $$$$s_b=\frac{h_a}{c}$$berdasarkan definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$$$\frac{49}{17} $$

Gambar berikut dibuat dengan program geometri C.a.R., yang dapat
menggambar kuadrans dan sebaran.


image: (20) Rational_Geometry_CaR.png


Berdasarkan definisi, panjang ha adalah akar kuadrat dari kuadransnya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$$$\frac{7}{\sqrt{17}} $$

Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa kita sedang berurusan dengan kuadrans!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$$$\frac{7}{2} $$

Rumus determinan biasa menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$$$\frac{7}{2} $$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung sebaran di B untuk segitiga dengan sisi-sisi a, b, dan
c. Kemudian kita hitung kuadrat luasnya ("kuadrea"?), memfaktorkannya dengan
Maxima, dan kita mendapatkan rumus Heron yang terkenal.


Harus diakui, hal ini sulit dilakukan dengan pensil dan kertas.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,  \left(c+b+a\right)}{16} $$## Aturan Sebaran Rangkap Tiga (Triple Spread Rule)

Kelemahan dari sebaran adalah sebaran tidak lagi dapat dijumlahkan
secara sederhana seperti sudut.


Namun, ketiga sebaran dari sebuah segitiga memenuhi aturan "sebaran
rangkap tiga" (triple spread) berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+  {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$

Aturan ini berlaku untuk sembarang tiga sudut yang jumlahnya 180°.


$$\alpha+\beta+\gamma=\pi %image% EMT4Geometry-116.png$$$$\alpha+\beta+\gamma=\pi$$Karena sebaran dari


$$\alpha, \pi-\alpha %image% EMT4Geometry-117.png$$$$\alpha, \pi-\alpha$$adalah sama, aturan sebaran rangkap tiga juga berlaku jika


$$\alpha+\beta=\gamma %image% EMT4Geometry-118.png$$$$\alpha+\beta=\gamma$$Karena sebaran dari sudut negatif adalah sama, aturan sebaran rangkap
tiga juga berlaku jika


$$\alpha+\beta+\gamma=0 %image% EMT4Geometry-119.png $$$$\alpha+\beta+\gamma=0$$Sebagai contoh, kita dapat menghitung sebaran dari sudut 60°. Hasilnya
adalah 3/4. Namun, persamaan tersebut memiliki solusi kedua, di mana
semua sebarannya bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$$$\left[ x=\frac{3}{4} , x=0 \right] $$

Sebaran dari 90° jelas adalah 1. Jika dua sudut berjumlah 90°,
sebarannya memenuhi persamaan sebaran rangkap tiga dengan a,b,1.
Melalui perhitungan berikut kita mendapatkan a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$$$\left[ x=1-y \right] $$

Karena sebaran dari 180°-t sama dengan sebaran dari t, rumus sebaran
rangkap tiga juga berlaku jika satu sudut merupakan jumlah atau
selisih dari dua sudut lainnya.


Jadi kita dapat menemukan sebaran dari sudut ganda. Perhatikan bahwa
terdapat dua solusi lagi. Kita jadikan ini sebagai sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$## Garis Bagi Sudut

Ini adalah situasi yang sudah kita ketahui sebelumnya.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/Tugas%206%20minggu%2011-12-213.png](images/Tugas%206%20minggu%2011-12-213.png)

Mari kita hitung panjang garis bagi sudut di A. Namun kita ingin
menyelesaikannya untuk a, b, c secara umum.


\>&remvalue(a,b,c);


Jadi pertama-tama kita hitung sebaran dari sudut yang dibagi dua di A, menggunakan
rumus sebaran rangkap tiga.


Masalah dengan rumus ini muncul lagi. Rumus ini memiliki dua solusi. Kita
harus memilih solusi yang tepat. Solusi lainnya mengacu pada
sudut terbagi dua 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} $$

Mari kita periksa untuk segitiga siku-siku Mesir tersebut.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$$$\frac{1}{10} $$

Kita dapat mencetak sudut tersebut di Euler, setelah mengubah sebaran
ke radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah perpotongan garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/Tugas%206%20minggu%2011-12-220.png](images/Tugas%206%20minggu%2011-12-220.png)

Mari kita periksa sudut-sudut pada contoh spesifik kita ini.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita menggunakan aturan sinus pada segitiga APC. Teorema ini
menyatakan bahwa


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)} %image% EMT4Geometry-130.png$$$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku pada sembarang segitiga. Jika dikuadratkan, aturan ini
diterjemahkan menjadi apa yang disebut "hukum sebaran"


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b} %image% EMT4Geometry-131.png $$$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$di mana a, b, c menyatakan kuadrans.


Karena sebaran CPA adalah 1-sa2, kita memperoleh bisa/1=b/(1-sa2) dan
dapat menghitung bisa (kuadrans dari garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a} $$

Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P menggunakan rumus sebaran.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+  a}+b+a} $$

Nilainya sama dengan yang kita dapatkan menggunakan rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur

Perhatikan situasi berikut ini.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/Tugas%206%20minggu%2011-12-229.png](images/Tugas%206%20minggu%2011-12-229.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus sebaran rangkap tiga untuk sudut-sudut di
titik pusat O terhadap r. Dengan demikian kita memperoleh rumus untuk kuadrat jari-jari
lingkaran luar dalam bentuk kuadrans sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks, yang kita abaikan saja.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2} $$

Kita dapat menjadikannya sebagai fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang bernilai 1.


\>periradius(a,b,c)


    1

Faktanya adalah, sebaran CBA hanya bergantung pada b dan c. Ini adalah
teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$$$\frac{b}{4} $$Sebenarnya sebarannya adalah b/(4r), dan kita melihat bahwa sudut tali
busur dari tali busur b adalah setengah dari sudut pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Catatan pendahuluan

Fungsi yang memasangkan suatu titik M pada bidang dengan jarak AM antara titik tetap
A dan M, memiliki garis-garis ketinggian (level lines) yang cukup sederhana: lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/Tugas%206%20minggu%2011-12-236.png](images/Tugas%206%20minggu%2011-12-236.png)

dan grafiknya juga cukup sederhana: bagian atas dari sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/Tugas%206%20minggu%2011-12-237.png](images/Tugas%206%20minggu%2011-12-237.png)

Tentu saja nilai minimum 0 dicapai di titik A.


## Dua titik

Sekarang kita tinjau fungsi MA+MB di mana A dan B adalah dua titik (tetap). Merupakan "fakta yang sudah
diketahui umum" bahwa kurva ketinggiannya berbentuk elips, dengan titik fokusnya adalah A dan B; kecuali untuk
nilai minimum AB yang bernilai konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/Tugas%206%20minggu%2011-12-238.png](images/Tugas%206%20minggu%2011-12-238.png)

Grafiknya terlihat lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/Tugas%206%20minggu%2011-12-239.png](images/Tugas%206%20minggu%2011-12-239.png)

Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/Tugas%206%20minggu%2011-12-240.png](images/Tugas%206%20minggu%2011-12-240.png)

## Tiga titik

Sekarang keadaannya tidak sesederhana itu: Sedikit kurang diketahui bahwa MA+MB+MC mencapai nilai minimumnya
di satu titik pada bidang, tetapi menentukannya tidaklah mudah:


1) Jika salah satu sudut segitiga ABC lebih besar dari 120° (misalnya di A), maka nilai minimumnya
dicapai tepat di titik ini (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/Tugas%206%20minggu%2011-12-241.png](images/Tugas%206%20minggu%2011-12-241.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/Tugas%206%20minggu%2011-12-242.png](images/Tugas%206%20minggu%2011-12-242.png)

2) Namun jika semua sudut segitiga ABC kurang dari 120°,
nilai minimumnya berada di suatu titik F di bagian dalam segitiga, yang merupakan
satu-satunya titik yang menghadap sisi-sisi ABC dengan sudut yang sama besar (masing-masing
sebesar 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/Tugas%206%20minggu%2011-12-243.png](images/Tugas%206%20minggu%2011-12-243.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/Tugas%206%20minggu%2011-12-244.png](images/Tugas%206%20minggu%2011-12-244.png)

Merupakan kegiatan yang menarik untuk merealisasikan gambar di atas dengan perangkat lunak geometri; misalnya,
saya mengetahui ada perangkat lunak yang ditulis dalam Java yang memiliki instruksi "garis kontur" (contour lines)...


Semua hal di atas ditemukan oleh seorang hakim asal Prancis bernama Pierre de Fermat; ia menulis
surat kepada para amatir matematika lainnya seperti pendeta Marin Mersenne dan Blaise Pascal yang bekerja di
kantor pajak penghasilan. Jadi titik unik F sedemikian rupa sehingga FA+FB+FC minimum disebut titik Fermat
dari segitiga. Namun tampaknya beberapa tahun sebelumnya, ilmuwan Italia Torricelli telah
menemukan titik ini sebelum Fermat! Bagaimanapun, tradisinya adalah menamai titik ini F...


## Empat titik

Langkah selanjutnya adalah menambahkan titik ke-4 yaitu D dan mencoba meminimumkan MA+MB+MC+MD; katakanlah Anda adalah
operator TV kabel dan ingin mencari di lahan mana Anda harus meletakkan antena agar dapat
menyuplai empat desa dan menggunakan panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/Tugas%206%20minggu%2011-12-245.png](images/Tugas%206%20minggu%2011-12-245.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/Tugas%206%20minggu%2011-12-246.png](images/Tugas%206%20minggu%2011-12-246.png)

Masih terdapat nilai minimum dan nilai tersebut tidak dicapai di salah satu titik sudut A,
B, C maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya dalam kasus ini, koordinat titik optimalnya adalah
bilangan rasional atau mendekati rasional...


Sekarang ABCD adalah sebuah persegi, kita perkirakan bahwa titik optimalnya adalah
titik pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/Tugas%206%20minggu%2011-12-247.png](images/Tugas%206%20minggu%2011-12-247.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/Tugas%206%20minggu%2011-12-248.png](images/Tugas%206%20minggu%2011-12-248.png)

# Contoh 7: Bola Dandelin dengan Povray

Anda dapat menjalankan demonstrasi ini jika Anda telah menginstal Povray, dan pvengine.exe berada di dalam
jalur (path) program. 


Pertama kita hitung jari-jari dari bola-bola tersebut.


Jika Anda melihat gambar di bawah, Anda akan melihat bahwa kita memerlukan dua lingkaran yang menyinggung dua garis
pembentuk kerucut, dan satu garis pembentuk bidang yang memotong kerucut.


Kita menggunakan file geometry.e dari Euler untuk hal ini.


\>load geometry;


Pertama dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita gambarkan semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/Tugas%206%20minggu%2011-12-249.png](images/Tugas%206%20minggu%2011-12-249.png)

Sekarang kita ambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a  ^2+1\right)^2}} $$

Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{  25}} $$

Dan temukan titik pusat dari kedua lingkaran, di mana jarak-jarak
tersebut sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=  \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$

Terdapat dua solusi.


Kita evaluasi solusi simboliknya, dan menemukan kedua titik pusat,
serta kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan lingkaran-lingkaran tersebut ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/Tugas%206%20minggu%2011-12-256.png](images/Tugas%206%20minggu%2011-12-256.png)

## Plot dengan Povray

Selanjutnya kita gambarkan semuanya dengan Povray. Perhatikan bahwa Anda dapat mengubah perintah apa pun dalam
urutan perintah Povray berikut, dan menjalankan ulang semua perintah dengan Shift-Return.


Pertama kita muat fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur pemandangan (scene) secara tepat.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita tuliskan kedua bola tersebut ke file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat sebuah bidang yang dibatasi pada kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran, tempat bola-bola menyentuh
kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola-bola menyentuh bidang.
Titik-titik ini adalah titik fokus dari elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita hitung perpotongan P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik tersebut dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu, tempat bola-bola menyentuh kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/Tugas%206%20minggu%2011-12-257.png](images/Tugas%206%20minggu%2011-12-257.png)

Untuk mendapatkan gambar Anaglyph dari ini, kita perlu memasukkan semuanya ke dalam fungsi
scene. Fungsi ini akan digunakan dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/sian (red/cyan) untuk menikmati efek berikut ini.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/Tugas%206%20minggu%2011-12-258.png](images/Tugas%206%20minggu%2011-12-258.png)

# Contoh 8: Geometri Bumi

Dalam notebook ini, kita ingin melakukan beberapa perhitungan bola (sferis). Fungsi-fungsinya terdapat dalam
file "spherical.e" di folder examples. Kita perlu memuat file tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan vektor dengan dua koordinat dalam radian (utara dan
timur, nilai negatif untuk selatan dan barat). Berikut adalah koordinat untuk Kampus
FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama kita hitung vektor dari satu titik ke titik lainnya pada bola ideal. Vektor ini berupa
[arah (heading), jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan dengan
jari-jari bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah hampiran yang baik. Rutin-rutin berikut menggunakan hampiran yang bahkan lebih
baik lagi. Pada jarak yang pendek seperti ini hasilnya hampir
sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Terdapat fungsi untuk arah (heading), yang memperhitungkan bentuk elips
bumi. Sekali lagi, kita mencetaknya dengan cara yang lebih canggih.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut segitiga melebihi 180° pada permukaan bola.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk segitiga
kecil, cara ini tidak akurat karena adanya galat pengurangan pada
asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Terdapat fungsi untuk ini, yang menggunakan rata-rata garis lintang dari
segitiga untuk menghitung jari-jari bumi, dan menangani galat
pembulatan untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor berisi arah
dan jarak, keduanya dalam radian. Untuk mendapatkan vektor, kita menggunakan svector. Untuk
menambahkan vektor ke posisi, kita menggunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Hal yang sama pada bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, Tugu Jogja dan Monas Jakarta (menggunakan Google Earth
untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Kita mendapatkan hampiran yang
baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arahnya sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi mendapatkan posisi target yang tepat jika kita menambahkan
arah dan jarak ke posisi awal. Hal ini terjadi karena kita tidak
menghitung fungsi invers secara eksak, melainkan mengambil hampiran dari
jari-jari bumi di sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, galatnya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah yang sama dari satu tujuan
ke tujuan lain jika kita ingin mengambil lintasan terpendek. Bayangkan Anda terbang ke arah Timur Laut (NE)
mulai dari titik mana pun di bumi. Maka Anda akan bergerak spiral menuju kutub
utara. Lingkaran besar (great circles) tidak mengikuti arah yang konstan!


Perhitungan berikut menunjukkan bahwa kita melenceng jauh dari tujuan yang
benar jika kita menggunakan arah yang sama selama perjalanan kita.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh dari jarak tersebut, menggunakan arah ke Monas yang kita peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya melenceng jauh.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di bumi pada garis
lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukanlah lingkaran garis lintang 30°,
melainkan lintasan yang lebih pendek yang dimulai 10° lebih ke utara di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita akan berputar spiral menuju kutub
utara! Jadi kita harus menyesuaikan arah kita di sepanjang jalan. Untuk tujuan kasar,
kita menyesuaikannya setiap 1/10 dari total jarak.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya tidak tepat, karena kita akan menambahkan sedikit galat jika kita
mengikuti arah yang sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita mendapatkan hampiran yang baik jika kita menyesuaikan arah setiap 1/100 dari total jarak
dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk tujuan navigasi, kita dapat memperoleh urutan posisi GPS di sepanjang lingkaran besar menuju
Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita menulis sebuah fungsi yang menggambar bumi, kedua posisi tersebut, dan
posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambarkan semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/Tugas%206%20minggu%2011-12-259.png](images/Tugas%206%20minggu%2011-12-259.png)

Atau gunakan plot3d untuk mendapatkan tampilan anaglyph-nya. Ini terlihat sangat bagus
dengan kacamata merah/sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/Tugas%206%20minggu%2011-12-260.png](images/Tugas%206%20minggu%2011-12-260.png)

# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke
titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah (360/n).
*  - Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n dan garis-garis yang
* melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).
*  - Untuk n ganjil, pilih salah satu titik sudut adalah di atas.
*  - Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.
*  - Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


 - Misalkan persamaan parabolanya y= ax^2+bx+c.


 - Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut.


 - Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya, misalnya A, B, C, D.


    - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisinya-sisintya
merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).


    - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya
bertemu di satu titik.


    - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.


    - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung apabila hasil kali
panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jarak ke P dan
ke Q selalu sama (konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang selisih jarak ke P dan
ke Q selalu sama (konstan).


# Penyelesaian Latihan Akhir

## 1. Menggambar Segi-n Beraturan

Fungsi untuk menggambar segi-n beraturan dengan pusat O, banyak sisi n, dan jari-jari luar r


\>function gambarSegiN(O, n, r) ...


      setPlotRange(O[1]-r-1, O[1]+r+1, O[2]-r-1, O[2]+r+1);
      aspect(1);
      plotPoint(O, "O");
      plotCircle(circleWithCenter(O, r));
      // Menentukan sudut awal sesuai petunjuk soal:
      // Jika n ganjil, salah satu titik di atas (sudut 90 derajat = pi/2)
      // Jika n genap, titik di kanan dan kiri lurus pusat (sudut 0 derajat = 0)
      if mod(n,2)==1 then sudut0=pi/2; else sudut0=0; endif;
      dtheta = 2*pi/n;
      titik = zeros(n,2);
      loop 1 to n;
        theta = sudut0 + (#-1)*dtheta;
        titik[#] = [O[1] + r*cos(theta), O[2] + r*sin(theta)];
        plotPoint(titik[#]);
      end;
      loop 1 to n-1;
        plotSegment(titik[#], titik[#+1]);
      end;
      plotSegment(titik[n], titik[1]);
    endfunction
</pre>
Contoh pemanggilan untuk segi-5 (ganjil) dan segi-6 (genap):


\>gambarSegiN([0,0], 5, 3):


![images/Tugas%206%20minggu%2011-12-261.png](images/Tugas%206%20minggu%2011-12-261.png)

\>gambarSegiN([0,0], 6, 3):


![images/Tugas%206%20minggu%2011-12-262.png](images/Tugas%206%20minggu%2011-12-262.png)

## 2. Menggambar Parabola yang Melalui 3 Titik yang Diketahui

Misalkan 3 titik yang diketahui adalah P1=(1,2), P2=(3,4), dan P3=(5,14)


\>P1=[1,2]; P2=[3,4]; P3=[5,14];


Substitusi ke persamaan y = a*x^2 + b*x + c membentuk SPL: A_mat * [a;b;c] = Y_vec


\>Amat = [P1[1]^2, P1[1], 1; P2[1]^2, P2[1], 1; P3[1]^2, P3[1], 1];

\>Yvec = [P1[2]; P2[2]; P3[2]];

\>koef = Amat \\ Yvec; // menyelesaikan SPL

\>ap = koef[1]; bp = koef[2]; cp = koef[3];

\>ap, bp, cp // menampilkan nilai a, b, c


    1
    -3
    4

Menggambar kurva parabola dan ketiga titik tersebut:


\>plot2d("ap\*x^2 + bp\*x + cp",);

\>plotPoint(P1,"P1"); plotPoint(P2,"P2"); plotPoint(P3,"P3"):


![images/Tugas%206%20minggu%2011-12-263.png](images/Tugas%206%20minggu%2011-12-263.png)

## 3. Segi-4 Garis Singgung (Tangential Quadrilateral)

Misalkan titik-titik sudut segi-4 adalah A=(0,0), B=(4,0), C=(4,3), dan D=(0,3) (contoh: persegi/layang-layang/belah ketupat)
Kita gunakan layang-layang agar lebih umum: A=(0,0), B=(3,-2), C=(6,0), D=(3,2)


\>A=[0,0]; B=[3,-2]; C=[6,0]; D=[3,2];

\>setPlotRange(-1,7,-3,3); aspect(1);

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,D); plotSegment(D,A);


Menentukan keempat garis bagi sudut:


\>bA=angleBisector(D,A,B);

\>bB=angleBisector(A,B,C);

\>bC=angleBisector(B,C,D);

\>bD=angleBisector(C,D,A);

\>color(5); plotLine(bA); plotLine(bB); plotLine(bC); plotLine(bD); color(1);


Cek apakah keempat garis bagi bertemu di satu titik:


\>I1=lineIntersection(bA,bB);

\>I2=lineIntersection(bC,bD);

\>I1, I2 // Jika I1 == I2, maka segi-4 tersebut adalah segi-4 garis singgung


    [3,  0]
    [3,  0]

Menggambar lingkaran dalam jika I1 == I2:


\>rin=distance(I1, projectToLine(I1, lineThrough(A,B)));

\>plotPoint(I1,"I");

\>color(2); plotCircle(circleWithCenter(I1, rin)); color(1):


![images/Tugas%206%20minggu%2011-12-264.png](images/Tugas%206%20minggu%2011-12-264.png)

Catatan Teorema Pitot: Syarat segi-4 garis singgung adalah JUMLAH (bukan hasil kali) 
panjang sisi yang berhadapan sama (AB + CD = BC + AD). Mari kita verifikasi:


\>AB=distance(A,B); BC=distance(B,C); CD=distance(C,D); DA=distance(D,A);

\>AB + CD, BC + DA


    7.21110255093
    7.21110255093

## 4. Menggambar Elips dengan Kedua Titik Fokus P dan Q

Elips adalah tempat kedudukan titik X dengan d(X,P) + d(X,Q) = konstanta (2a)


\>P=[-2,0]; Q=[2,0];

\>konstantaelips = 6; // harus lebih besar dari jarak PQ (PQ = 4)

\>function felips(x,y) := sqrt((x-P[1])^2+(y-P[2])^2) + sqrt((x-Q[1])^2+(y-Q[2])^2) - konstantaelips

\>aspect(1);

\>plot2d("felips", level=0, contourcolor=2);

\>plotPoint(P,"P"); plotPoint(Q,"Q"):


![images/Tugas%206%20minggu%2011-12-265.png](images/Tugas%206%20minggu%2011-12-265.png)

## 5. Menggambar Hiperbola dengan Kedua Titik Fokus P dan Q

Hiperbola adalah tempat kedudukan titik X dengan |d(X,P) - d(X,Q)| = konstanta (2a)


\>P=[-3,0]; Q=[3,0];

\>konstantahiperbola = 4; // harus lebih kecil dari jarak PQ (PQ = 6)

\>function fhiperbola(x,y) := abs(sqrt((x-P[1])^2+(y-P[2])^2) - sqrt((x-Q[1])^2+(y-Q[2])^2)) - konstantahiperbola

\>aspect(1);

\>plot2d("fhiperbola", level=0, contourcolor=4);

\>plotPoint(P,"P"); plotPoint(Q,"Q"):


![images/Tugas%206%20minggu%2011-12-266.png](images/Tugas%206%20minggu%2011-12-266.png)

