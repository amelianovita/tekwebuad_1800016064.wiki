## Penginstalan angular untuk Windows
1. **`node -v`**<br>
   untuk memastikan versi npm dan bukti bahwa npm telah terinstall  anda dapat menggunakan perintah
<br><br>![image](https://user-images.githubusercontent.com/62319865/77819114-fc9d4b80-710a-11ea-82f0-46610688535a.png)<br>
2. **`npm -v`**
   untuk memastikan versi git dan bukti bahwa git telah terinstall  anda dapat menggunakan perintah
<br><br>![image](https://user-images.githubusercontent.com/62319865/77819119-00c96900-710b-11ea-800c-6c83c4a59b53.png)<br>
3. Kemudian untuk menginstall angular cli maka gunakanlah perintah dibawah ini.
 <br>**`npm install -g @angular/cli`** 
<br><br>![image](https://user-images.githubusercontent.com/62319865/77819120-045cf000-710b-11ea-88f7-9d49a51e7f15.png)<br>
4. Setelah proses installasi pastikan angular cli telah terinstall dengan benar dan cek kembali versinnya dengan menggunakan perintah
<br>**`ng –version`**<br>
 <br>![image](https://user-images.githubusercontent.com/62319865/77819122-0757e080-710b-11ea-8cbb-e1093f9823f1.png)
<br>

***

## Membuat Project Baru di Angular<br>
1. Ketikkan perintah :
<br>**`ng new tekweb1800016064`**<br>
2. Kemudian masuk ke folder projek
<br>**`cd tekweb1800016064`**<br>
3. Lalu run projeknya dengan perintah <br>
  **`ng s`**
 <br> atau 
 <br>**`ng serve`**<br>
 <br>![image](https://user-images.githubusercontent.com/62319865/77819125-0c1c9480-710b-11ea-925a-a6da0f908e8d.png)<br>
4. Untuk melihat hasilnya, buka browser dan masuk ke **http://localhost:4200/**
  <br><br> ![image](https://user-images.githubusercontent.com/62319865/77819127-0f178500-710b-11ea-9824-f77a3698d2c8.png)<br>
5. Selanjutnya kita akan modif isinya dengan membuat file baru dengan nama "halaman-utama.html" yang berisi nama, nim, dan daftar list praktikum. <br>
<br>![image](https://user-images.githubusercontent.com/62319865/77819129-15a5fc80-710b-11ea-82d8-af7b3f103f8f.png)<br>
6. Kemudian buat file baru dan simpan dengan nama halaman-utama.html dalam **namafolder>src>app** <br>
<br>![image](https://user-images.githubusercontent.com/62319865/77819128-12127580-710b-11ea-95d0-8f8562924418.png)<br>
7. Lalu buka app.componen.ts kemudian di bagian templateUrl kita ganti dengan halaman-utama.html Disini kita juga bisa mengatur tampilannya melalui app.component.css<br>
<br>![image](https://user-images.githubusercontent.com/62319865/77819132-1b9bdd80-710b-11ea-9267-2b288d0db835.png)<br>
![image](https://user-images.githubusercontent.com/62319865/77819134-20f92800-710b-11ea-9ee6-af882104b98a.png)<br>
8. Kemudian lihat kembali hasilnya pada **http://localhost:4200/**<br>
<br>![image](https://user-images.githubusercontent.com/62319865/77819141-26567280-710b-11ea-9613-c7d036e0958a.png)

***

## Upload projek melalui git bash
1. Klik kanan pada projek lalu pilih **Get Bash Here**.<br> <br>
![2](https://user-images.githubusercontent.com/62319865/77838860-e9898a80-71a1-11ea-9bd7-3d9190a4494f.png)<br><br>
2. Lalu akan muncul terminal seperti berikut <br><br>
 ![3](https://user-images.githubusercontent.com/62319865/77838822-9dd6e100-71a1-11ea-8dce-c5a3b81f7e8f.png)<br><br>
3. Kemudian ketikan perintah **`git init`**<br><br> 
![4](https://user-images.githubusercontent.com/62319865/77838825-a16a6800-71a1-11ea-9358-c63d7b0c7fc2.png)<br><br>
4. Perintah <tab> **`git status`**<tab> untuk melihat isi file yang belum trackatau belum di staging area <br><br>
![5](https://user-images.githubusercontent.com/62319865/77838832-b7782880-71a1-11ea-96f1-9e1a316a6168.png)<br><br>
5. Selanjutnya ketikkan perintah <tab>**`git add .`**<tab> yang berarti menambahkan semua file dalam project ke staging area. staging area maksudnya kurang lebih yaitu repo local yang berada di komputer kita.<br> <br>
![6](https://user-images.githubusercontent.com/62319865/77840112-c1a02400-71ad-11ea-880c-12264d1caaab.png)<br><br>
6. Ulangi perintah <tab>**`git status`**<tab> pastikan sudah hijau, ang menandakan file berhasil ditambahkan<br><br>
![7](https://user-images.githubusercontent.com/62319865/77840119-cbc22280-71ad-11ea-9012-4608e653bbb4.png)<br><br>
7. Lalu ketikkan perintah <tab>**`git commit -m "projek pertama"`**<br> <br>
![8](https://user-images.githubusercontent.com/62319865/77838834-ba731900-71a1-11ea-954a-acddc1063910.png)<br><br>
8. Jika muncul seperti dibawah ini ini, diminta untuk memberikan data diri. <br><br>
![9](https://user-images.githubusercontent.com/62319865/77838836-bba44600-71a1-11ea-98ea-8950f0bec929.png)<br><br>
Maka gunakan perintah **`git config –global user.email emailmu@gmail.com`** email disini berupa email yang didaftarkan pada github. <br> <br>
![9a](https://user-images.githubusercontent.com/62319865/77838837-bc3cdc80-71a1-11ea-8eed-417bf44ef99a.png)<br>
9. Gunakan perintah **`git config –global user.name namamu`** nama disini berupa nama akun yang didaftarkan pada github. <br><br>
![10](https://user-images.githubusercontent.com/62319865/77838839-c1019080-71a1-11ea-89cb-849ff2256196.png)<br>
10. Kemudian ulang git <br>**`commit -m “projek pertama”`**<br> <br>
![11](https://user-images.githubusercontent.com/62319865/77838853-decef580-71a1-11ea-8776-03bf594ac147.png)<br><br>
11. Selanjutnya adalah langkah penting untuk bagaimana kita mengupload project yang ada ke github, lihat kembali repo yang sudah dibuat di github, dan perhatikan path HTTPS. silahkan ketikan perintah di command line **`git remote add origin https://github.com/namauseranda/namareponya.`**<br><br>
![12](https://user-images.githubusercontent.com/62319865/77838841-c363ea80-71a1-11ea-9201-611987e6a3fa.png)<br><br>
12.	Langkah terakhir, ketikkan perintah **`git push -u origin master`**, lalu akan muncul pop up untuk meminta username dan password kalian.<br>
**Note :dalam password yang diisi / diketik, git tidak akan memunculkan karakter apapun.**<br>
Apabila muncul gambar di bawah seperti ini berarti kalian telah berhasil mengupload project ke github. Silahkan cek di github sobat.<br><br>
![13](https://user-images.githubusercontent.com/62319865/77838843-c6f77180-71a1-11ea-8bf8-6d41405ebb5d.png)


***

                                                     Terima Kasih Telah Membaca

***


