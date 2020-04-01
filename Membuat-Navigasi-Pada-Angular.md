##  Membuat Navigasi pada Angular
1. Edit halaman-utama.html yang dibuat kemarin menjadi seperti dibawah<br> 
 ![image](https://user-images.githubusercontent.com/62319865/78154507-8b40fe00-7466-11ea-9ff9-4639e1ef1613.png) <br><br>
2. Run projek dengan menggunakan perintah <tab>`ng s`<tab> atau dengan <tab>`ng serve`<br>
  ![image](https://user-images.githubusercontent.com/62319865/78154769-d78c3e00-7466-11ea-906d-a1e01a618f08.png)
<br><br>
3. Kemudian buka **Git Bash** pada folder projek<br>
 ![3](https://user-images.githubusercontent.com/62319865/78154796-e115a600-7466-11ea-94a8-b15ef4f23900.png) ![image](https://user-images.githubusercontent.com/62319865/78154907-01456500-7467-11ea-858c-bbda70bd9bf6.png) <br><br>
4. Setelahnya dapat membuat component baru untuk halaman bernama praktikum3 pada folder pages dengan menggunakan perintah `ng generate component pages/praktikum3` Akan terlihat seperti berikut jika componen berhasil ditambahkan <br>![image](https://user-images.githubusercontent.com/62319865/78154915-04d8ec00-7467-11ea-8745-205509b54e39.png)
<br><br>
5. Tambahkan <tab> `import { Praktikum3Component } from './pages/praktikum3/praktikum3.component';` 
dan <tab> `const routes: Routes = [{path:'praktikum3',component:Praktikum3Component}` pada **app-routing.module.ts** <br> 
 ![image](https://user-images.githubusercontent.com/62319865/78154927-09050980-7467-11ea-9b85-2c631e514509.png) <br><br>
6. Maka jika diklik hasilnya akan seperti berikut<br> 
![image](https://user-images.githubusercontent.com/62319865/78154991-1b7f4300-7467-11ea-9c5a-b411a6c45ea5.png)
7. Untuk mengubah teksnya dapat  diubah pada <tab> **pages/praktikum3/praktikum3.component.html**<br>
![image](https://user-images.githubusercontent.com/62319865/78155003-2043f700-7467-11ea-87a7-56b19e9084dc.png)<br>
Ubah tulisan praktikum3 work! Menjadi tampilan untuk praktikum 3 atau apapun tulisan yang anda inginkan.<br><br>
![image](https://user-images.githubusercontent.com/62319865/78155019-25a14180-7467-11ea-9223-b8380d70e247.png)<br><br>
Menjadi<br><br>![image](https://user-images.githubusercontent.com/62319865/78155035-29cd5f00-7467-11ea-8946-dc10cdb6c972.png)
<br><br>
8. Maka hasilnya akan seprti ini <br>![image](https://user-images.githubusercontent.com/62319865/78155054-2f2aa980-7467-11ea-93dc-b1c32a97919d.png)
<br><br>
9. Untuk mendapatkan folder praktikum 4,5,6,7,8,9, 10. Terdapat 2 cara yaitu:<br>
    <tab>cara pertama:<br>
   * Salin folder praktikum3 pada **tekweb1800016064>src>app>pages>praktikum3**, Kemudian ganti nama folder <br> ![image](https://user-images.githubusercontent.com/62319865/78155074-35208a80-7467-11ea-9422-e1afba66f413.png)<br>
   * Setelah itu rename nama file didalamnya<br> 
![image](https://user-images.githubusercontent.com/62319865/78155102-3baf0200-7467-11ea-9c9c-1717316fb208.png)<br>
   * Scropt di dalam filenya pun diubah, saya sarankan dengan replace(Ctrl+h) akan lebih cepat. Jangan  lupa menyalakan sensitif case ( ![image](https://user-images.githubusercontent.com/62319865/78155116-4073b600-7467-11ea-8f79-3824d788625e.png) ) yang terletak dikiri bawah setelah membuka replace <br> 
![image](https://user-images.githubusercontent.com/62319865/78155133-449fd380-7467-11ea-93f2-0d164820921d.png)<br>
![image](https://user-images.githubusercontent.com/62319865/78155154-4c5f7800-7467-11ea-966a-5ca9ca487bd6.png)
<br><br> 

  cara kedua<br>
  *   Buka terminal Git Bash yang tadi kemudian ulang perintah `ng generate component pages/praktikum3`, namun praktikum 3 diganti dengan praktikum4 dan seterusnya sampai 10  <br>
![image](https://user-images.githubusercontent.com/62319865/78155169-52555900-7467-11ea-9dfc-8fac52335a2d.png)
<br><br>
10.  Kemudian setelah didapatkan component untuk praktikum 4,5,6,7,8,9,10 maka ulangi lagi untuk pengetikan **import** dan **cost routes**. Jadi **app-routing.modules.ts** akan berisi kode : <br> ![image](https://user-images.githubusercontent.com/62319865/78155202-5b462a80-7467-11ea-9c8e-607b1dc55a32.png)<br>
11.  Berikut tampilan jika telah berhasil   
![image](https://user-images.githubusercontent.com/62319865/78155218-5f724800-7467-11ea-86ce-9900f8863904.png)
![image](https://user-images.githubusercontent.com/62319865/78155232-6436fc00-7467-11ea-8bc6-642751854ee2.png)<br>
![image](https://user-images.githubusercontent.com/62319865/78155252-69944680-7467-11ea-903a-3fafda19320a.png)
![image](https://user-images.githubusercontent.com/62319865/78155261-6d27cd80-7467-11ea-979c-737f66a4005f.png)<br>
![image](https://user-images.githubusercontent.com/62319865/78155274-72851800-7467-11ea-80fb-9ebf425de61b.png)
![image](https://user-images.githubusercontent.com/62319865/78155287-76189f00-7467-11ea-88af-7ca104d020a4.png)<br>
![image](https://user-images.githubusercontent.com/62319865/78155295-79ac2600-7467-11ea-949a-1f17168aa586.png)
<br><br>  
12.  Dan jangan lupa untuk membuat home untuk kembali caranya sperti yang diatas<br>      
![image](https://user-images.githubusercontent.com/62319865/78155326-8466bb00-7467-11ea-85a8-ae6a41a37a7a.png)<br> 
![image](https://user-images.githubusercontent.com/62319865/78155335-8761ab80-7467-11ea-9c29-c4d573ff04dc.png)<br>
![image](https://user-images.githubusercontent.com/62319865/78155349-8b8dc900-7467-11ea-8636-2d0dd18f6f4b.png)<br>
    <br>hasilnya<br>
![image](https://user-images.githubusercontent.com/62319865/78155374-90eb1380-7467-11ea-9008-78a14666e8d0.png)<br>

***

## Upload file 
1.	Buka terminal git bash pada folder projek, dengan cara klik kanan dan pilih git bash. Setelah terbuka ketik `git status` untuk melihat apa saja yang belum ada pada branch master atau update-an terbaru kode yang telah dibuat.<br>
![image](https://user-images.githubusercontent.com/62319865/78155388-95173100-7467-11ea-9592-0766e2ff0289.png)
<br><br>   

2.	Kemudian ketik `git add .` untuk menambahkan semua file untuk dipindahkan pada repo local atau staging area <br>
![image](https://user-images.githubusercontent.com/62319865/78155407-99dbe500-7467-11ea-92f1-ab9bcbda920b.png)<br><br>

3.	Ulangi perintah <tab> `git status` <tab> pastikan sudah hijau, yang menandakan file berhasil ditambahkan<br>
![image](https://user-images.githubusercontent.com/62319865/78155428-a19b8980-7467-11ea-9720-231ec27ae765.png)<br><br> 

4.	Lalu ketikkan perintah <tab>`git commit -m "projek pertama"`<br> 
![image](https://user-images.githubusercontent.com/62319865/78155436-a5c7a700-7467-11ea-9449-c3565841f8d5.png)<br><br>

5.	Selanjutnya adalah langkah penting untuk bagaimana kita mengupload project yang ada ke github, lihat kembali repo yang sudah dibuat di github, dan perhatikan path HTTPS. silahkan ketikan perintah di command line `git remote add origin https://github.com/namauseranda/namareponya.` dalam hal ini adalah `git remote add origin https://github.com /amelianovita/tekwebuad_1800016064.git`<br> 
![image](https://user-images.githubusercontent.com/62319865/78155444-a9f3c480-7467-11ea-83b8-517c1a8f55e3.png)
 <br>Setelah sampai sini pastikan ada internet acces untuk mengupload file<br><br>

6.	Langkah terakhir, ketikkan perintah `git push -u origin master`, lalu akan muncul pop up untuk meminta username dan password kalian.<br>![image](https://user-images.githubusercontent.com/62319865/78155470-b37d2c80-7467-11ea-9bc5-723c4a5234d9.png)<br>
**Note :dalam password yang diisi / diketik, git tidak akan memunculkan karakter apapun.**<br>
Apabila muncul gambar di bawah seperti ini berarti kalian telah berhasil mengupload project ke github. Silahkan cek di github sobat.<br><br> 
![image](https://user-images.githubusercontent.com/62319865/78155458-ae1fe200-7467-11ea-8154-d43c8d0fdacb.png)

