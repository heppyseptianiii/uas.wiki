Ok pada kesempat ini kita akan membuat suatu web aplikasi dengan menggunakan **Angular front-end** dan **CodeIgniter (back-end)** dan dilamnya akan ada halaman login untuk awal dan halaman home untuk tampilan utama, jadi sebelum kita ingin masuk ke halaman utama kita akan di tampilkan halaman login dan kita akan mengisi username dan passwordpada halaman login agar kita bisa masuk ke halaman utama tersebut.
 **Berikut langkah-langkah untuk membuat halaman login with CRUD**
**Pertama kita harus mengistal Angular dan Node Js terlebih dahulu**
Kemudian kita membuat projeck angular, seperti perintah  **ng new project**

![11](https://user-images.githubusercontent.com/62324524/88678975-331abf80-d119-11ea-828d-77d3cc48cfb8.PNG)

**Kemudian install material design pada project angular dengan perintah npm install -g @angular/cli **

![10](https://user-images.githubusercontent.com/62324524/88679724-eb486800-d119-11ea-80c1-0cedbedd0081.PNG)

**membuat  component baru hapus, home,login, tambah , seperti perintah berikut **
ng g c login // untuk halaman login
 ng g c home // untuk halaman home 
ng g c tambah // untuk dialog tambah data
.com/62324524/88680230-788bbc80-d11a-11ea-8a8a-def65e2161c2.PNG)
![17](https://user-images.githubusercontent.com/62324524/88681647-fdc3a100-d11b-11ea-9c56-8ba6706a61c8.PNG)

**membuat file material.ts pada folder app seperti kode berikut** : 
![18](https://user-images.githubusercontent.com/62324524/88682063-732f7180-d11c-11ea-8eba-7ef8280a64e7.PNG)
![19](https://user-images.githubusercontent.com/62324524/88682111-7fb3ca00-d11c-11ea-973a-2558b57f8e3b.PNG)

**membuat folder app.module.ts kodenya seperti berikut** : 
![20](https://user-images.githubusercontent.com/62324524/88682753-3e6fea00-d11d-11ea-8461-023db116bbea.PNG)

**Kemudian atur routingnya seperti berikut**
![21](https://user-images.githubusercontent.com/62324524/88683122-ad4d4300-d11d-11ea-9a81-d88c6f7658ca.PNG)

**Kemudian pada app.component.html kita ubah menjadi seperti berikut**
![22](https://user-images.githubusercontent.com/62324524/88683291-d1a91f80-d11d-11ea-9e8a-12c2f782c9da.PNG)

**codingan untuk login.component.html seperti berikut** : 
![23](https://user-images.githubusercontent.com/62324524/88683619-36fd1080-d11e-11ea-9b81-fe9c58be1db6.PNG)

*metambahkan fungsi masuk pada login.component.ts kodenya seperti gambar berikut**
![24](https://user-images.githubusercontent.com/62324524/88683757-58f69300-d11e-11ea-859e-6f579dc6d794.PNG)

**codingan untuk login.component.css seperti berikut** : 
![25](https://user-images.githubusercontent.com/62324524/88683771-5c8a1a00-d11e-11ea-9550-80da81f2aacd.PNG)

** tampilan halaman login l**
![fix1](https://user-images.githubusercontent.com/62324524/88684169-c1457480-d11e-11ea-9ea6-2506057bbfef.PNG)

** tampilan home home**
![fix2](https://user-images.githubusercontent.com/62324524/88685750-7af11500-d120-11ea-958c-dab9e9f7d7ae.PNG)

**tampilan dialog tambah dialog tambah**
![fix4](https://user-images.githubusercontent.com/62324524/88686020-d1f6ea00-d120-11ea-91fd-51d2f76110d0.PNG)

**setelah itu kita mulai membuat rest-api dengan framework codeIgniter, pertama kita buat database  dan sesuaikan kolomnya seperti dibawah ini**
![WhatsApp Image 2020-07-28 at 18 50 17](https://user-images.githubusercontent.com/62324524/88686377-39149e80-d121-11ea-9d09-ac190f9af3e5.jpeg)

**kemudian kita pastikan dulu mysql dan apache pada xampp sudah nyala lalu coba kita jalankan project_uas kita dengan perintah ng serve seperti berikut**
![26](https://user-images.githubusercontent.com/62324524/88687006-eb4c6600-d121-11ea-82d7-76b39e8403eb.PNG)

**Fungsi CRUD**
Create image
![111](https://user-images.githubusercontent.com/62324524/88687763-dc19e800-d122-11ea-80cb-a6d1aa317f74.PNG)

Update image
![2222](https://user-images.githubusercontent.com/62324524/88687925-0ec3e080-d123-11ea-950b-c70128b03415.PNG)

Read image
![4444](https://user-images.githubusercontent.com/62324524/88687934-108da400-d123-11ea-842a-5cc71cbe4207.PNG)

Delete image
![33333](https://user-images.githubusercontent.com/62324524/88687942-11bed100-d123-11ea-9f56-8eb2836363d6.PNG)

dahh alhamdulillah selesai......
