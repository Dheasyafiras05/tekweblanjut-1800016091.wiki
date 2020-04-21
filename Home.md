# Membuat Buku-Alamat :
Pada praktikum ini akan membuat aplikasi buku alamat dengan fungsi CRUD (Create, Read, Update, Delete).
1. Untuk memulai membuat aplikasi buku alamat, pertama adalah membuka cmd kemudian instal angular dan selanjutnya membuat project baru dengan nama buku-alamat.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/1#issue-603192647
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/2#issue-603193454

2. Jika angular telah terbuat langkah berikutnya adalah menambahkan material desain pada project angular dengan memberikan perintah ng add @angular/material. Dalam menjalankan perintah tersebut kita dapat memilih desain yang ingin digunakan. 
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/3#issue-603195746

3. Setelah tampilan pada angular berhasil diubah maka selanjutnya adalah menambahkan beberapa fitur dalam aplikasi buku-alamat dengan mengedit script yang ada di app.module.ts, app.component.css, dan app.component.html
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/4#issue-603198171
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/5#issue-603199054
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/6#issue-603199649

4. Maka akan menghasilkan tampilan sebagai berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/7#issue-603200878

5. Langkah berikutnya, untuk membuat component baru untuk mendesain dialog tambah alamat dapat menjalankan perintah ng generate component tambah-alamat. Maka secara otomatis component tambah-alamat akan terbuat beserta script nya. 
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/8#issue-603203050

6. Setelah dialog tambah-alamat berhasil dibuat, maka berikutnya adalah menambahkan isi dari app.component.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/9#issue-603309366

7. Kemudian untuk menambahkan detail-alamat dapat menggunakan perintah yang sama seperti membuat dialog tambah-alamat yaitu ng generate component detail-alamat.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/10#issue-603311051

8. Langkah berikutnya yaitu mengisi kode untuk detail-alamat.component.html dan app.module.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/11#issue-603312907
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/12#issue-603313479

9. Pada app.component.ts tambahkan import komponen untuk detail-alamat dan fungsi detailAlamat().
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/13#issue-603317097

10. Tambahkan juga kode untuk memanggil fungsi detailAlamat di list-menu pada app.component.html
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/14#issue-603318528

11. Langkah berikutnya adalah membuat dialog-konfirmasi dengan menjalankan perintah ng g c dialog-konfirmasi
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/15#issue-603320161

12. Pada app.modules.ts tambahkan pada deklarasi untuk DialogKonfirmasiComponent kemudian pada app.component.ts tambahkan juga import komponen DialogKonfirmasiComponent dan fungsi konfirmasihapus()
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/16#issue-603323087
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/17#issue-603323583

13. Tambahkan juga kode untuk dialog-konfirmasi.component.html
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/18#issue-603324454

14. Dalam membuat dialog untuk mengedit data dibutuhkan server sebagai penyimpanan data, maka sebelum membuat dialog edit data perlu menghubungkan antara aplikasi angular dengan server yang akan menggunakan PHP. Sebagai perantaranya kita menggunakan API dan sebelum menjalankan perintah selanjutnya terlebih dahulu kita mengaktifkan XAMPP. Kemudian langkah berikutnya adalah menginstal Codeigniter dan letakan seluruh file dalam folder htdocs XAMPP. 

15. Kemudian untuk menghubungkan aplikasi angular dengan API yaitu dengan menambahkan modul HTTP pada app.module.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/19#issue-603338934

16. Untuk menambahkan komponen API dapat dengan menjalankan perintah ng g service 
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/20#issue-603340189

17. Tambahkan kode pada api.service.ts, kemudian untuk mengambil data pada server dapat menambahkan kode pada app.component.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/21#issue-603342447
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/22#issue-603342966

18. Untuk memastikan berhasil atau tidaknya dapat terlebih dahulu menyalakan apache dan mysql pada xampp, buka localhost pada browser, kemudian buka console dan lihat pada bagian network status. Jika pada preview tampil keterangan OK maka permintaan data dari aplikasi angular ke server telah mendapat respon. 
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/23#issue-603346667

19. Langkah berikutnya yaitu membuat database dengan nama buku_alamat pada phpmyadmin dengan cara membuka link localhost/phpmyadmin pada browser. Kemudian buat nama tabel dan masukan kolom apa saja yang akan dibuat.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/24#issue-603349411
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/25#issue-603349870

20. Pada bagian SQL masukan perintah insert into.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/26#issue-603350702

21. Berikutnya adalah menambahkan nama database yang baru saja dibuat (buku_alamat) pada atribut database di folder rest-api/application/config/database.php
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/27#issue-603823888

22. Sedangkan pada api.service.ts tambahkan kode sebagai berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/28#issue-603824838

23. Lakukan perubahan pada fungsi getData() pada file app.component.ts menjadi seperti berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/29#issue-603825996

24. Untuk memastikan data alamat yang telah disediakan oleh API Codeigniter dapat membuka console network kemudian lihat pada bagian data.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/30#issue-603829061

25. Lakukan perubahan pada script app.component.html menjadi sebagai berikut
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/31#issue-603830564

26. Tambahkan fungsi simpan(data) untuk menyimpan data pada script api.service.ts, kemudian tambahkan import dan script kode pada file tambah-alamat.component.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/32#issue-603832070
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/33#issue-603832578

27. Kemudian lakukan modifikasi pada script tambah-alamat.component.html, tambahkan juga import dan modifikasi script app.component.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/34#issue-603834531
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/35#issue-603835022

28. pada app.component.ts lakukan perubahan pada bagian fungsi buatAlamat(), this.dialogRef.close(true); menjadi this.getData();
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/36#issue-603837092

29. Untuk menampilkan detail data yang tersimpan, dapat dilakukan modifikasi pada file app.component.html sebagai berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/37#issue-603838109

30. Pada script app.component.ts tambahkan kode data:item dalam fungsi detailAlamat()
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/38#issue-603840163

31. Kemudian pada script detail-alamat.component.ts tambahkan kode sebagai berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/39#issue-603840661

32. Tambahkan kode pada script detail-alamat.component.html serta tambahkan fungsi editAlamat(data) pada app.component.ts berturut-turut sebagai berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/40#issue-603842168
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/41#issue-603842573

33. Lakukan modifikasi pada script tambah-alamat.component.ts menjadi sebagai berikut.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/42#issue-603843561

34. Pada app.component.ts tambahkan kode dalam fungsi buatAlamat()
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/43#issue-603849564

35. Kemudian modifikasi atau ambahkan kode sebagai berikut pada app.component.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/44#issue-603850902

36. Pada app.component.html tambahkan parameter id pada bagian button delete
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/45#issue-603854320

37. Tambahkan fungsi sebagai berikut pada api.service.ts
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/46#issue-603855654

38. Terakhir adalah mendistribusikan aplikasi yang telah dibuat ke website yaitu dengan menjalankan perintah ng build-base-href./ pada cmd, kemudian pindahkan folder dist/buku-alamat ke dalam folder htdocs di xampp dan pastikan bahwa nama folder adalah buku-alamat.
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/47#issue-603858069

39. Untuk memastikannya buka pada browser dengan alamat localhost/buku-alamat
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/48#issue-603859109

*Tambahan Screenshot
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/49#issue-603860058
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/50#issue-603860558
https://github.com/Dheasyafiras05/tekweblanjut-1800016091/issues/51#issue-603861006

