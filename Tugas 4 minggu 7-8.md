# Menggambar Plot 3D dengan EMT
Ini adalah pengantar plot 3D di Euler. Kita memerlukan plot 3D untuk
memvisualisasikan fungsi dua variabel.


Euler menggambar fungsi-fungsi tersebut menggunakan algoritma
pengurutan untuk menyembunyikan bagian-bagian di latar belakang.
Secara umum, Euler menggunakan proyeksi sentral. 


Pengaturan default-nya adalah dari kuadran x-y positif menuju titik
asal x=y=z=0, namun angle=0° melihat ke dalam arah sumbu-y. Sudut
pandang dan ketinggiannya dapat diubah.


Euler dapat memplot


* 
permukaan dengan bayangan (shading) dan garis ketinggian (level
* lines) atau rentang ketinggian (level ranges),
*  - awan titik (clouds of points),
*  - kurva parametrik,
*  - permukaan implisit.


Plot 3D dari sebuah fungsi menggunakan plot3d. Cara termudah adalah
memplot ekspresi dalam x dan y. Parameter r mengatur rentang plot di
sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/Tugas%204%20minggu%207-8-001.png](images/Tugas%204%20minggu%207-8-001.png)

\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/Tugas%204%20minggu%207-8-002.png](images/Tugas%204%20minggu%207-8-002.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut
tidak lurus melainkan melengkung/melingkar, 


baik melingkar secara mendatar maupun melingkar turun/naik (seperti
papan peluncur pada kolam renang. Temukan rumusnya.


# Fungsi Dua Variabel

Untuk grafik sebuah fungsi, gunakan


* 
ekspresi sederhana dalam x dan y,
*  - nama fungsi dua variabel,
*  - atau matriks data.


Pengaturan default-nya adalah jaring kawat (wire grid) terisi dengan
warna berbeda di kedua sisinya.


 Perhatikan bahwa jumlah interval grid default adalah 10, tetapi plot
menggunakan jumlah default persegi panjang 40x40 untuk membangun
permukaannya. Ini dapat diubah.


* 
n=40, n=[40,40]: jumlah garis grid di setiap arah
*  - grid=10, grid=[10,10]: jumlah garis grid di setiap arah.


Kita menggunakan pengaturan default n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/Tugas%204%20minggu%207-8-003.png](images/Tugas%204%20minggu%207-8-003.png)

Interaksi pengguna dimungkinkan dengan parameter &gt;user. Pengguna dapat menekan tombol-tombol berikut.


* 
left, right, up, down: memutar sudut pandang
*  - +, -: memperbesar atau memperkecil (zoom in/out)
*  - a: menghasilkan anaglyph (lihat di bawah)
*  - l: beralih memutar sumber cahaya (lihat di bawah)
*  - space: mengatur ulang ke default
*  - return: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/Tugas%204%20minggu%207-8-004.png](images/Tugas%204%20minggu%207-8-004.png)

Rentang plot untuk fungsi dapat ditentukan dengan


* 
a,b: rentang-x
*  - c,d: rentang-y
*  - r: persegi simetris di sekitar (0,0).
*  - n: jumlah sub-interval untuk plot.


Terdapat beberapa parameter untuk menskalakan fungsi atau mengubah tampilan grafik.


fscale: menskalakan nilai fungsi (default-nya adalah &lt;fscale).


 scale: angka atau vektor 1x2 untuk menskalakan ke arah-x dan arah-y.


 frame: jenis bingkai (default 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/Tugas%204%20minggu%207-8-005.png](images/Tugas%204%20minggu%207-8-005.png)

Tampilan pandangan (view) dapat diubah dengan berbagai cara.


* 
distance: jarak pandang ke plot.
*  - zoom: nilai perbesaran (zoom).
*  - angle: sudut terhadap sumbu-y negatif dalam radian.
*  - height: ketinggian pandangan dalam radian.


Nilai default dapat diperiksa atau diubah dengan fungsi view(). Fungsi ini mengembalikan parameter dalam urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan lebih sedikit zoom. Efeknya lebih menyerupai lensa sudut lebar (wide
angle lens).


Pada contoh berikut, angle=0 dan height=0 melihat dari sumbu-y
negatif. Label sumbu untuk y disembunyikan dalam kasus ini.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/Tugas%204%20minggu%207-8-006.png](images/Tugas%204%20minggu%207-8-006.png)

Plot selalu mengarah ke pusat kubus plot. Anda dapat memindahkan pusatnya dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/Tugas%204%20minggu%207-8-007.png](images/Tugas%204%20minggu%207-8-007.png)

Plot diskalakan agar muat ke dalam kubus satuan untuk dilihat. Jadi tidak perlu mengubah jarak atau zoom bergantung pada
ukuran plot. Namun, labelnya tetap mengacu pada ukuran sebenarnya.


Jika Anda menonaktifkan ini dengan scale=false, Anda perlu memastikan agar plot tetap muat di dalam jendela plotting, dengan
mengubah jarak pandang atau zoom, serta memindahkan pusatnya.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/Tugas%204%20minggu%207-8-008.png](images/Tugas%204%20minggu%207-8-008.png)

Plot polar juga tersedia. Parameter polar=true menggambar plot polar. Fungsinya harus tetap berupa fungsi dari x dan y. Parameter
"fscale" menskalakan fungsi dengan skalanya sendiri. Jika tidak, fungsi akan diskalakan agar muat ke dalam kubus.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/Tugas%204%20minggu%207-8-009.png](images/Tugas%204%20minggu%207-8-009.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/Tugas%204%20minggu%207-8-010.png](images/Tugas%204%20minggu%207-8-010.png)

Parameter rotate memutar sebuah fungsi dalam x mengelilingi sumbu-x.


* 
rotate=1: Menggunakan sumbu-x
*  - rotate=2: Menggunakan sumbu-z


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/Tugas%204%20minggu%207-8-011.png](images/Tugas%204%20minggu%207-8-011.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/Tugas%204%20minggu%207-8-012.png](images/Tugas%204%20minggu%207-8-012.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/Tugas%204%20minggu%207-8-013.png](images/Tugas%204%20minggu%207-8-013.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/Tugas%204%20minggu%207-8-014.png](images/Tugas%204%20minggu%207-8-014.png)

Berikut adalah plot dengan tiga fungsi.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/Tugas%204%20minggu%207-8-015.png](images/Tugas%204%20minggu%207-8-015.png)

# Plot Kontur

Untuk plot ini, Euler menambahkan garis-garis grid. Sebagai gantinya, dimungkinkan untuk menggunakan garis ketinggian (level lines) dan
corak satu warna atau corak warna spektral. Euler dapat menggambar ketinggian fungsi pada sebuah
plot dengan bayangan (shading). Di semua plot 3D, Euler dapat menghasilkan anaglyph merah/cyan.


* 
&gt;hue: Mengaktifkan bayangan cahaya alih-alih jaring kawat.
*  - &gt;contour: Memplot garis kontur otomatis pada plot.
*  - level=... (atau levels): Vektor nilai untuk garis kontur.


Pengaturan default-nya adalah level="auto", yang menghitung beberapa garis ketinggian secara otomatis. Seperti yang Anda
lihat pada plot, ketinggian tersebut sebenarnya adalah rentang ketinggian.


Gaya default dapat diubah. Untuk plot kontur berikut, kita menggunakan grid yang lebih halus
yaitu 100x100 titik, menskalakan fungsi dan plot, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/Tugas%204%20minggu%207-8-016.png](images/Tugas%204%20minggu%207-8-016.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/Tugas%204%20minggu%207-8-017.png](images/Tugas%204%20minggu%207-8-017.png)

Bayangan default menggunakan warna abu-abu. Namun, rentang warna spektral juga tersedia.


* 
&gt;spectral: Menggunakan skema spektral default
*  - color=...: Menggunakan warna khusus atau skema spektral


Untuk plot berikut, kita menggunakan skema spektral default dan menambah jumlah titik untuk mendapatkan tampilan yang sangat halus.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/Tugas%204%20minggu%207-8-018.png](images/Tugas%204%20minggu%207-8-018.png)

Alih-alih garis ketinggian otomatis, kita juga dapat mengatur nilai garis ketinggiannya. Ini akan menghasilkan garis ketinggian yang tipis alih-alih
rentang ketinggian.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/Tugas%204%20minggu%207-8-019.png](images/Tugas%204%20minggu%207-8-019.png)

Pada plot berikut, kita menggunakan dua pita ketinggian yang sangat lebar dari -0.1 hingga 1, dan dari 0.9 hingga 1. Ini dimasukkan sebagai matriks
dengan batas ketinggian sebagai kolomnya.


Selain itu, kita melapisi grid dengan 10 interval di setiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/Tugas%204%20minggu%207-8-020.png](images/Tugas%204%20minggu%207-8-020.png)

Pada contoh berikut, kita memplot himpunan di mana


%image% EMT4Plot3D-021.png
// latex: f(x,y) = x^y-y^x = 0


Kita menggunakan satu garis tipis tunggal untuk garis ketinggiannya.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/Tugas%204%20minggu%207-8-021.png](images/Tugas%204%20minggu%207-8-021.png)

Dimungkinkan untuk menampilkan bidang kontur di bawah plot. Warna dan
jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/Tugas%204%20minggu%207-8-022.png](images/Tugas%204%20minggu%207-8-022.png)

Berikut adalah beberapa gaya lainnya. Kita selalu mematikan bingkainya, dan menggunakan
berbagai skema warna untuk plot dan grid.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/Tugas%204%20minggu%207-8-023.png](images/Tugas%204%20minggu%207-8-023.png)

Terdapat beberapa skema spektral lainnya, bernomor dari 1 hingga 9. Namun Anda juga dapat menggunakan color=nilai, di mana nilainya adalah


* 
spectral: untuk rentang dari biru ke merah
*  - white: untuk rentang yang lebih pudar
*  - yellowblue,purplegreen,blueyellow,greenred
*  - blueyellow, greenpurple,yellowblue,redgreen


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/Tugas%204%20minggu%207-8-024.png](images/Tugas%204%20minggu%207-8-024.png)

Sumber cahaya dapat diubah dengan tombol l dan tombol kursor selama interaksi pengguna. Sumber cahaya juga dapat diatur dengan
parameter.


* 
light: arah untuk cahaya
*  - amb: cahaya sekitar (ambient light) antara 0 dan 1


Perhatikan bahwa program ini tidak membedakan sisi-sisi plot. Tidak ada bayangan (shadows). Untuk hal tersebut Anda
memerlukan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/Tugas%204%20minggu%207-8-025.png](images/Tugas%204%20minggu%207-8-025.png)

Parameter color mengubah warna permukaan. Warna garis ketinggian juga dapat diubah.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/Tugas%204%20minggu%207-8-026.png](images/Tugas%204%20minggu%207-8-026.png)

Warna 0 memberikan efek pelangi khusus.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/Tugas%204%20minggu%207-8-027.png](images/Tugas%204%20minggu%207-8-027.png)

Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/Tugas%204%20minggu%207-8-028.png](images/Tugas%204%20minggu%207-8-028.png)

# Plot Implisit

Terdapat juga plot implisit dalam tiga dimensi. Euler menghasilkan irisan melalui objek-objek tersebut. Fitur plot3d
mencakup plot implisit. Plot ini menunjukkan himpunan nol dari fungsi dalam tiga variabel.


 Solusi dari


%image% EMT4Plot3D-030.png
// latex: f(x,y,z) = 0


dapat divisualisasikan dalam irisan yang sejajar dengan bidang x-y, bidang x-z, dan bidang y-z.


* 
implicit=1: irisan sejajar dengan bidang y-z
*  - implicit=2: irisan sejajar dengan bidang x-z
*  - implicit=4: irisan sejajar dengan bidang x-y


Jumlahkan nilai-nilai ini jika Anda mau. Pada contoh ini kita memplot


%image% EMT4Plot3D-031.png
// latex: M = \{ (x,y,z) : x^2+y^3+zy=1 \}


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/Tugas%204%20minggu%207-8-029.png](images/Tugas%204%20minggu%207-8-029.png)

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/Tugas%204%20minggu%207-8-030.png](images/Tugas%204%20minggu%207-8-030.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/Tugas%204%20minggu%207-8-031.png](images/Tugas%204%20minggu%207-8-031.png)

# Memplot Data 3D

Sama seperti plot2d, plot3d menerima data. Untuk objek 3D, Anda perlu menyediakan matriks nilai x, y, dan z, atau tiga
fungsi atau ekspresi fx(x,y), fy(x,y), fz(x,y).


%image% EMT4Plot3D-035.png
// latex: \gamma(t,s) = (x(t,s),y(t,s),z(t,s))


Karena x, y, z adalah matriks, kita mengasumsikan bahwa (t,s) berjalan melalui grid persegi. Hasilnya, Anda dapat memplot bayangan persegi panjang
di dalam ruang.


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan koordinat secara efektif.


Pada contoh berikut, kita menggunakan vektor nilai t dan vektor kolom nilai s untuk memparameterisasi permukaan
bola. Dalam gambar kita dapat menandai wilayah tertentu, dalam kasus kita adalah wilayah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/Tugas%204%20minggu%207-8-032.png](images/Tugas%204%20minggu%207-8-032.png)

Berikut adalah contoh yang merupakan grafik dari sebuah fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/Tugas%204%20minggu%207-8-033.png](images/Tugas%204%20minggu%207-8-033.png)

Namun, kita dapat membuat berbagai macam permukaan. Berikut adalah permukaan yang sama
sebagai sebuah fungsi


\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/Tugas%204%20minggu%207-8-034.png](images/Tugas%204%20minggu%207-8-034.png)

Dengan sedikit usaha lebih, kita dapat menghasilkan banyak permukaan.


Pada contoh berikut kita membuat tampilan berbayang dari bola yang terdistorsi. Koordinat biasa untuk bola adalah


%image% EMT4Plot3D-039.png
// latex: \gamma(t,s) = (\cos(t)\cos(s),\sin(t)\sin(s),\cos(s))


dengan


%image% EMT4Plot3D-040.png
// latex: 0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.


Kita mendistorsinya dengan faktor


%image% EMT4Plot3D-041.png
// latex: d(t,s) = \frac{\cos(4t)+\cos(8s)}{4}.


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/Tugas%204%20minggu%207-8-035.png](images/Tugas%204%20minggu%207-8-035.png)

Tentu saja, awan titik (point cloud) juga dimungkinkan. Untuk memplot data titik di dalam ruang, kita memerlukan tiga vektor untuk koordinat
titik-titik tersebut.


Gayanya sama persis seperti pada plot2d dengan points=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/Tugas%204%20minggu%207-8-036.png](images/Tugas%204%20minggu%207-8-036.png)

Dimungkinkan juga untuk memplot kurva dalam 3D. Dalam kasus ini, lebih mudah untuk menghitung terlebih dahulu
titik-titik kurvanya. Untuk kurva di bidang, kita menggunakan urutan koordinat dan
parameter wire=true.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/Tugas%204%20minggu%207-8-037.png](images/Tugas%204%20minggu%207-8-037.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/Tugas%204%20minggu%207-8-038.png](images/Tugas%204%20minggu%207-8-038.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/Tugas%204%20minggu%207-8-039.png](images/Tugas%204%20minggu%207-8-039.png)

EMT juga dapat memplot dalam mode anaglyph. Untuk melihat plot semacam ini, Anda memerlukan kacamata merah/cyan.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/Tugas%204%20minggu%207-8-040.png](images/Tugas%204%20minggu%207-8-040.png)

Sering kali, skema warna spektral digunakan untuk plot. Ini menekankan ketinggian dari
fungsi.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/Tugas%204%20minggu%207-8-041.png](images/Tugas%204%20minggu%207-8-041.png)

Euler juga dapat memplot permukaan terparameterisasi, ketika parameternya adalah nilai x, y, dan
z dari bayangan grid persegi panjang di dalam ruang.


Untuk demo berikut, kita mengatur parameter u dan v, lalu menghasilkan koordinat ruang
dari parameter tersebut.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/Tugas%204%20minggu%207-8-042.png](images/Tugas%204%20minggu%207-8-042.png)

Berikut adalah contoh yang lebih rumit, yang terlihat megah dengan kacamata merah/cyan.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/Tugas%204%20minggu%207-8-043.png](images/Tugas%204%20minggu%207-8-043.png)

# Plot Statistik

Plot batang (bar plots) juga dimungkinkan. Untuk ini, kita harus menyediakan


* 
x: vektor baris dengan n+1 elemen
*  - y: vektor kolom dengan n+1 elemen
*  - z: matriks nilai nxn.


z boleh lebih besar, tetapi hanya nilai nxn yang akan digunakan.


Pada contoh ini, pertama-tama kita menghitung nilainya. Kemudian kita menyesuaikan x dan y, sehingga vektor-vektor tersebut berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/Tugas%204%20minggu%207-8-044.png](images/Tugas%204%20minggu%207-8-044.png)

Dimungkinkan untuk membagi plot permukaan menjadi dua bagian atau lebih.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/Tugas%204%20minggu%207-8-045.png](images/Tugas%204%20minggu%207-8-045.png)

Jika memuat atau menghasilkan matriks data M dari sebuah file dan perlu memplotnya dalam
3D, Anda dapat menskalakan matriks ke [-1,1] dengan scale(M), atau menskalakan
matriks dengan &gt;zscale. Ini dapat dikombinasikan dengan faktor penskalaan individual
yang diterapkan sebagai tambahan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/Tugas%204%20minggu%207-8-046.png](images/Tugas%204%20minggu%207-8-046.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/Tugas%204%20minggu%207-8-047.png](images/Tugas%204%20minggu%207-8-047.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/Tugas%204%20minggu%207-8-048.png](images/Tugas%204%20minggu%207-8-048.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$// latex: \left(y^2+x^2-1\right)^3-x^2\,y^3
Kita ingin memutar kurva hati mengelilingi sumbu-y. Berikut adalah ekspresi yang
mendefinisikan hati tersebut:


Selanjutnya kita tetapkan


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$// latex: \left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}
Ini memungkinkan untuk mendefinisikan fungsi numerik, yang menyelesaikan r jika a diberikan. Dengan
fungsi tersebut kita dapat memplot hati yang diputar sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/Tugas%204%20minggu%207-8-051.png](images/Tugas%204%20minggu%207-8-051.png)

Berikut adalah plot 3D dari gambar di atas yang diputar mengelilingi sumbu-z. Kita mendefinisikan
fungsi yang mendeskripsikan objek tersebut.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/Tugas%204%20minggu%207-8-052.png](images/Tugas%204%20minggu%207-8-052.png)

# Plot 3D Khusus

Fungsi plot3d memang bagus untuk dimiliki, tetapi tidak memenuhi semua kebutuhan. Selain rutinitas yang lebih dasar, dimungkinkan untuk mendapatkan
plot berbingkai (framed plot) dari objek apa pun yang Anda suka.


Meskipun Euler bukanlah program 3D, ia dapat menggabungkan beberapa objek dasar. Kita mencoba memvisualisasikan paraboloid dan garis singgungnya.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan bingkai-bingkainya, dan mengatur tampilannya.


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/Tugas%204%20minggu%207-8-053.png](images/Tugas%204%20minggu%207-8-053.png)

Dengan cara yang sama, Anda dapat memplot bidang kontur secara manual. Perhatikan bahwa plot3d() mengatur jendela ke fullwindow() secara default, tetapi
plotcontourplane() mengasumsikan hal tersebut.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/Tugas%204%20minggu%207-8-054.png](images/Tugas%204%20minggu%207-8-054.png)

# Animasi

Euler dapat menggunakan bingkai (frames) untuk menghitung animasi terlebih dahulu.


Salah satu fungsi yang memanfaatkan teknik ini adalah rotate. Fungsi ini dapat
mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi ini memanggil
addpage() untuk setiap plot baru. Akhirnya, ia menganimasikan plot-plot tersebut.


Silakan pelajari sumber dari rotate untuk melihat detail selengkapnya.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/Tugas%204%20minggu%207-8-055.png](images/Tugas%204%20minggu%207-8-055.png)

# Menggambar Povray

Dengan bantuan file Euler povray.e, Euler dapat menghasilkan file Povray. Hasilnya sangat bagus untuk dilihat.


Anda perlu menginstal Povray (32bit atau 64bit) dari http://www.povray.org/, dan memasukkan sub-direktori "bin" dari Povray ke dalam
environment path, atau mengatur variabel "defaultpovray" dengan jalur lengkap (full path) yang mengarah ke "pvengine.exe".


Antarmuka Povray dari Euler menghasilkan file Povray di direktori home pengguna, dan memanggil Povray untuk mengurai (parse)
file-file ini. Nama file default-nya adalah current.pov, dan direktori default-nya adalah eulerhome(), biasanya c:\Users\Username\Euler.
Povray menghasilkan file PNG, yang dapat dimuat oleh Euler ke dalam notebook. Untuk membersihkan file-file ini, gunakan povclear().


Fungsi pov3d memiliki semangat yang sama dengan plot3d. Fungsi ini dapat menghasilkan grafik fungsi f(x,y), atau permukaan dengan
koordinat X,Y,Z dalam matriks, termasuk garis ketinggian opsional. Fungsi ini memulai raytracer secara otomatis, dan
memuat adegan (scene) ke dalam notebook Euler.


Selain pov3d(), terdapat banyak fungsi yang menghasilkan objek Povray. Fungsi-fungsi ini mengembalikan string yang berisi
kode Povray untuk objek tersebut. Untuk menggunakan fungsi-fungsi ini, mulai file Povray dengan povstart(). Kemudian gunakan writeln(...) untuk
menulis objek ke file adegan. Terakhir, akhiri file dengan povend(). Secara default, raytracer akan dimulai, dan
PNG akan dimasukkan ke dalam notebook Euler.


Fungsi objek memiliki parameter yang disebut "look", yang membutuhkan string dengan kode Povray untuk tekstur dan hasil akhir (finish)
dari objek. Fungsi povlook() dapat digunakan untuk menghasilkan string ini. Fungsi ini memiliki parameter untuk warna,
transparansi, Phong Shading, dll.


Perhatikan bahwa alam semesta Povray memiliki sistem koordinat lain. Antarmuka ini menerjemahkan semua koordinat ke sistem
Povray. Jadi Anda dapat tetap berpikir dalam sistem koordinat Euler dengan z mengarah vertikal ke atas, serta sumbu x,y,z dalam
aturan tangan kanan.


 Anda perlu memuat file povray.


\>load povray;


Pastikan direktori bin Povray berada di dalam path. Jika tidak, edit variabel berikut agar berisi jalur
ke file eksekusi povray.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Untuk kesan pertama, kita memplot sebuah fungsi sederhana. Perintah berikut menghasilkan file povray di direktori pengguna Anda,
dan menjalankan Povray untuk melakukan ray tracing pada file ini.


Jika Anda memulai perintah berikut, GUI Povray akan terbuka, menjalankan file, dan menutup secara otomatis. Karena alasan
keamanan, Anda akan ditanya apakah ingin mengizinkan file exe dijalankan. Anda dapat menekan cancel untuk menghentikan pertanyaan lebih lanjut. Anda
mungkin harus menekan OK di jendela Povray untuk menyetujui dialog start-up Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/Tugas%204%20minggu%207-8-056.png](images/Tugas%204%20minggu%207-8-056.png)

\>pov3d("x^2+y^2",zoom=3);


![images/Tugas%204%20minggu%207-8-057.png](images/Tugas%204%20minggu%207-8-057.png)

Kita dapat membuat fungsi menjadi transparan dan menambahkan hasil akhir (finish) lainnya. Kita juga
dapat menambahkan garis ketinggian ke plot fungsi.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/Tugas%204%20minggu%207-8-058.png](images/Tugas%204%20minggu%207-8-058.png)

Terkadang perlu untuk mencegah penskalaan fungsi, dan menskalakan fungsi secara manual.


Kita memplot himpunan titik pada bidang kompleks, di mana hasil kali jarak ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/Tugas%204%20minggu%207-8-059.png](images/Tugas%204%20minggu%207-8-059.png)

# Memplot dengan Koordinat

Alih-alih menggunakan fungsi, kita dapat memplot dengan koordinat. Seperti pada plot3d, kita memerlukan tiga matriks untuk mendefinisikan objek.


Pada contoh ini kita memutar sebuah fungsi mengelilingi sumbu-z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/Tugas%204%20minggu%207-8-060.png](images/Tugas%204%20minggu%207-8-060.png)

Pada contoh berikut, kita memplot gelombang teredam. Kita menghasilkan gelombang tersebut dengan bahasa matriks Euler.


Kita juga menunjukkan bagaimana objek tambahan dapat ditambahkan ke adegan pov3d. Untuk pembuatan objek, lihat contoh-contoh
berikut. Perhatikan bahwa plot3d menskalakan plot sehingga muat ke dalam kubus satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/Tugas%204%20minggu%207-8-061.png](images/Tugas%204%20minggu%207-8-061.png)

Dengan metode bayangan (shading) canggih dari Povray, titik yang sangat sedikit pun dapat
menghasilkan permukaan yang sangat halus. Hanya pada bagian batas dan di dalam bayangan
trik tersebut mungkin terlihat jelas.


Untuk ini, kita perlu menambahkan vektor normal di setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaannya adalah [x,y,Z]. Kita menghitung dua turunan
terhadap x dan y dari persamaan ini lalu mengambil hasil kali silangnya sebagai normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan normal sebagai hasil kali silang dari turunan-turunan ini, dan
mendefinisikan fungsi koordinatnya.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kita hanya menggunakan 25 titik.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/Tugas%204%20minggu%207-8-062.png](images/Tugas%204%20minggu%207-8-062.png)

Berikut adalah simpul Trefoil yang dibuat oleh A. Busser di Povray. Terdapat
versi yang telah disempurnakan dari ini di dalam contoh.


Lihat: Examples\Trefoil Knot | Trefoil Knot


Untuk tampilan yang bagus dengan titik yang tidak terlalu banyak, kita menambahkan vektor normal di sini.
Kita menggunakan Maxima untuk menghitung normalnya bagi kita. Pertama, tiga
fungsi untuk koordinat sebagai ekspresi simbolis.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan terhadap x dan y.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang normalnya, yang merupakan hasil kali silang dari kedua turunan tersebut.


\>dn &= crossproduct(dx,dy);


Sekarang kita mengevaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal adalah evaluasi dari ekspresi simbolis dn[i]
untuk i=1,2,3. Sintaks untuk ini adalah &amp;"expression"(parameters). Ini adalah
alternatif dari metode pada contoh sebelumnya, di mana kita mendefinisikan
ekspresi simbolis NX, NY, NZ terlebih dahulu.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/Tugas%204%20minggu%207-8-063.png](images/Tugas%204%20minggu%207-8-063.png)

Kita juga dapat menghasilkan grid dalam 3D.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/Tugas%204%20minggu%207-8-064.png](images/Tugas%204%20minggu%207-8-064.png)

Dengan povgrid(), kurva dimungkinkan untuk dibuat.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/Tugas%204%20minggu%207-8-065.png](images/Tugas%204%20minggu%207-8-065.png)

# Objek Povray

Di atas, kita menggunakan pov3d untuk memplot permukaan. Antarmuka povray di Euler juga dapat menghasilkan objek Povray. Objek-objek ini
disimpan sebagai string di Euler, dan perlu ditulis ke file Povray.


Kita memulai output dengan povstart().


\>povstart(zoom=4);


Pertama kita mendefinisikan tiga silinder, dan menyimpannya dalam string di Euler.


Fungsi povx() dll. cukup mengembalikan vektor [1,0,0], yang dapat digunakan sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut berisi kode Povray, yang belum perlu kita pahami pada tahap
ini.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kita menambahkan tekstur pada objek dalam tiga warna berbeda.


Hal itu dilakukan oleh povlook(), yang mengembalikan string dengan kode
Povray yang relevan. Kita dapat menggunakan warna default Euler, atau mendefinisikan warna kita
sendiri. Kita juga dapat menambahkan transparansi, atau mengubah cahaya sekitar (ambient light).


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek perpotongan (intersection), dan menulis hasilnya ke
file.


\>writeln(povintersection([c1,c2,c3]));


Perpotongan tiga silinder sulit untuk divisualisasikan jika Anda belum pernah
melihatnya sebelumnya.


\>povend;


![images/Tugas%204%20minggu%207-8-066.png](images/Tugas%204%20minggu%207-8-066.png)

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif.


Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray sederhana. Fungsi
povbox() mengembalikan string yang berisi koordinat kotak,
tekstur, dan hasil akhirnya (finish).


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/Tugas%204%20minggu%207-8-067.png](images/Tugas%204%20minggu%207-8-067.png)

Selisih (differences) memungkinkan pemotongan satu objek dari objek lainnya. Seperti
perpotongan, ini adalah bagian dari objek CSG Povray.


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan sebuah objek di Povray, alih-alih
menggunakan string di Euler. Definisi ditulis ke file
secara langsung.


Koordinat kotak -1 hanya berarti [-1,-1,-1].


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini dalam povobject(), yang mengembalikan string seperti
biasa.


\>c1=povobject("mycube",povlook(red));


Kita menghasilkan kubus kedua, lalu memutar dan menskalakannya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita mengambil selisih dari kedua objek tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/Tugas%204%20minggu%207-8-068.png](images/Tugas%204%20minggu%207-8-068.png)

# Fungsi Implisit

Povray dapat memplot himpunan di mana f(x,y,z)=0, sama seperti parameter implisit di plot3d. Namun, hasilnya terlihat
jauh lebih baik.


Sintaks untuk fungsinya sedikit berbeda. Anda tidak dapat menggunakan output dari ekspresi Maxima atau Euler.


%image% EMT4Plot3D-076.png
// latex: ((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d


\>povstart(angle=70°,height=50°,zoom=4);

\>c=0.1; d=0.1;

\>writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red),povbox(-1.5,1.5,""))):


![images/Tugas%204%20minggu%207-8-069.png](images/Tugas%204%20minggu%207-8-069.png)

\>povend();


    Error : Povray error!
    
    Error generated by error() command
    
    povray:
        error("Povray error!");
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/Tugas%204%20minggu%207-8-070.png](images/Tugas%204%20minggu%207-8-070.png)

\>povstart(angle=70°,height=50°,zoom=4);


Buat permukaan implisit. Perhatikan sintaks yang berbeda dalam
ekspresi tersebut.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/Tugas%204%20minggu%207-8-071.png](images/Tugas%204%20minggu%207-8-071.png)

# Objek Mesh

Pada contoh ini, kita menunjukkan cara membuat objek mesh, dan menggambarnya dengan informasi tambahan.


Kita ingin memaksimalkan xy di bawah syarat x+y=1 dan mendemonstrasikan persinggungan tangensial dari garis ketinggiannya.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek dalam string seperti sebelumnya, karena terlalu besar. Jadi kita mendefinisikan objek dalam file Povray menggunakan
#declare. Fungsi povtriangle() melakukan ini secara otomatis. Fungsi ini dapat menerima vektor normal sama seperti pov3d().


Berikut ini mendefinisikan objek mesh, dan langsung menulisnya ke dalam file.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram (discs), yang akan dipotongkan dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi dua cakram tersebut.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis kedua perpotongannya.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis sebuah titik pada nilai maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/Tugas%204%20minggu%207-8-072.png](images/Tugas%204%20minggu%207-8-072.png)

# Anaglyph di Povray

Untuk menghasilkan anaglyph bagi kacamata merah/cyan, Povray harus dijalankan dua kali
dari posisi kamera yang berbeda. Ini menghasilkan dua file Povray dan dua
file PNG, yang dimuat dengan fungsi loadanaglyph().


Tentu saja, Anda memerlukan kacamata merah/cyan untuk melihat contoh-contoh berikut
dengan benar.


Fungsi pov3d() memiliki sakelar sederhana untuk menghasilkan anaglyph.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/Tugas%204%20minggu%207-8-073.png](images/Tugas%204%20minggu%207-8-073.png)

Jika Anda membuat adegan dengan objek, Anda perlu memasukkan pembuatan
adegan ke dalam sebuah fungsi, dan menjalankannya dua kali dengan nilai yang berbeda untuk
parameter anaglyph.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
Fungsi povanaglyph() melakukan semua ini. Parameternya seperti gabungan dari
povstart() dan povend().


\>povanaglyph("myscene",zoom=4.5);


![images/Tugas%204%20minggu%207-8-074.png](images/Tugas%204%20minggu%207-8-074.png)

# Mendefinisikan Objek Sendiri

Antarmuka povray dari Euler berisi banyak sekali objek. Namun Anda
tidak terbatas pada objek-objek ini saja. Anda dapat membuat objek sendiri, yang menggabungkan
objek lain, atau merupakan objek yang sepenuhnya baru.


Kita mendemonstrasikan sebuah torus. Perintah Povray untuk ini adalah "torus". Jadi kita
mengembalikan string dengan perintah ini beserta parameternya. Perhatikan bahwa
torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Berikut adalah torus pertama kita.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua, yang ditranslasikan dan
diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita menempatkan objek-objek ini ke dalam sebuah adegan. Untuk tampilannya, kita menggunakan Phong
Shading.


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

memanggil program Povray. Namun, jika terjadi kesalahan (error), ia tidak
menampilkan pesan kesalahannya. Oleh karena itu Anda sebaiknya menggunakan


 &gt;povend(&lt;exit);  

jika ada sesuatu yang tidak berfungsi. Ini akan membiarkan jendela Povray tetap terbuka.


\>povend(h=320,w=480);


![images/Tugas%204%20minggu%207-8-075.png](images/Tugas%204%20minggu%207-8-075.png)

Berikut adalah contoh yang lebih rumit. Kita menyelesaikan


%image% EMT4Plot3D-082.png
// latex: Ax \le b, \quad x \ge 0, \quad c.x \to \text{Max.}


dan menampilkan titik-titik layak (feasible points) serta titik optimum dalam plot 3D.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi sama sekali.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, ada solusinya.


Selanjutnya kita mendefinisikan dua objek. Yang pertama adalah bidang


%image% EMT4Plot3D-083.png
// latex: a \cdot x \le b


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita mendefinisikan perpotongan dari semua setengah ruang (half spaces) dan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita dapat memplot adegan tersebut.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah lingkaran di sekitar titik optimum.


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan sebuah panah ke arah titik optimum.


\>writeln(povarrow(x,c\*0.5,povlook(red)));


Kita menambahkan teks ke layar. Teks hanyalah sebuah objek 3D. Kita perlu menempatkan
dan memutarnya sesuai dengan pandangan kita.


\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/Tugas%204%20minggu%207-8-076.png](images/Tugas%204%20minggu%207-8-076.png)

# Contoh Lainnya

Anda dapat menemukan beberapa contoh lainnya untuk Povray di Euler pada file-file
berikut.


Lihat: Examples/Dandelin Spheres


 Lihat: Examples/Donat Math


 Lihat: Examples/Trefoil Knot


 Lihat: Examples/Optimization by Affine Scaling


