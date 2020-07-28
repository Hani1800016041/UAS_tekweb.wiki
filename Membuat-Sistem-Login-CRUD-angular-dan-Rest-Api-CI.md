1. Langkah pertama yang dilakukan untuk membuat sistem adalah dengan melakukan **instalasi angular, template, CI, dan rest api**

![awal1 (2)](https://user-images.githubusercontent.com/62321785/88686966-d96ac300-d121-11ea-91b9-950ac9ac721f.png)

2. Selanjutnya adalah cd bukuAlamatuas untuk membuka project dan ng serve untuk masuk kedalam angular

![awal2 (2)](https://user-images.githubusercontent.com/62321785/88686973-db348680-d121-11ea-9159-d82a95828092.png)

3. Dan hasilnya seperti berikut:

![awal3 (2)](https://user-images.githubusercontent.com/62321785/88686979-dcfe4a00-d121-11ea-86f0-26d621ad3d70.png)

4. Selanjutnya memasang komponen-komponen untuk sistem login yang akan dibuat.

![awal4 (2)](https://user-images.githubusercontent.com/62321785/88686982-de2f7700-d121-11ea-906f-da300390dd92.png)
![awal5 (2)](https://user-images.githubusercontent.com/62321785/88686534-64978900-d121-11ea-87bd-9bfba3fcd58d.png)

5. Selanjutnya masuk ke VS Code untuk mengedit komponen

![1](https://user-images.githubusercontent.com/62321785/88686549-67927980-d121-11ea-8104-0fd56196c338.png)

6. Selanjutnya membuat folder material-design dan membuat file material.ts

![2](https://user-images.githubusercontent.com/62321785/88686557-69f4d380-d121-11ea-815b-dfdc11a3efc8.png)

7. Kemudian membuka file app.module.ts dan mengisikan import material design

![3](https://user-images.githubusercontent.com/62321785/88686566-6cefc400-d121-11ea-8521-b9584371fec3.png)

8. Kemudian pada bagian material.ts mengisikan import seperti berikut

![4](https://user-images.githubusercontent.com/62321785/88686584-6f521e00-d121-11ea-96b8-167ac9ea07f1.png)
![5 (2)](https://user-images.githubusercontent.com/62321785/88686599-724d0e80-d121-11ea-8646-974cecc3cee5.png)

9. Selanjutnya mengisikan css pada alamat.componen.css

![7 (2)](https://user-images.githubusercontent.com/62321785/88686616-75e09580-d121-11ea-893c-c77e6ede53b7.png)

10. Kemudian pada alamat component.html mengisikan kode seperti berikut

![8](https://user-images.githubusercontent.com/62321785/88686624-77aa5900-d121-11ea-9373-d3f8051b7427.png)
![9](https://user-images.githubusercontent.com/62321785/88686634-7b3de000-d121-11ea-9417-8691a905a1c2.png)

11. Setelah itu mengisikan kode untuk alamat component.ts seperti berikut

![10](https://user-images.githubusercontent.com/62321785/88686640-7d07a380-d121-11ea-9866-e72062264900.png)
![11](https://user-images.githubusercontent.com/62321785/88686649-7f69fd80-d121-11ea-82b3-ea44a0f622da.png)

12. Kemudian mengisikan pada bagian _detail-alamat_ yaitu detail-alamat.component.html

![12](https://user-images.githubusercontent.com/62321785/88686664-81cc5780-d121-11ea-95ff-07a0fb414bbb.png)
![13](https://user-images.githubusercontent.com/62321785/88686675-855fde80-d121-11ea-83ef-202c1be54694.png)

13. Kemudian pada bagian _dialog-konfirmasi_ untuk mengisikan dialog-konfirmasi.component.html

![14](https://user-images.githubusercontent.com/62321785/88686686-87c23880-d121-11ea-9487-5cd760c05b79.png)

14. Pada bagian login, yaitu menyetting login.component.css 
 
![15](https://user-images.githubusercontent.com/62321785/88686709-8c86ec80-d121-11ea-9f2b-b6d40488ccda.png)

15. Selanjutnya pada bagian login.component.html 

![16](https://user-images.githubusercontent.com/62321785/88686712-8ee94680-d121-11ea-8635-aa27a4714a9c.png)

16. Selanjutnya pada bagian login.component.ts

![17](https://user-images.githubusercontent.com/62321785/88686724-914ba080-d121-11ea-8fba-4d2f7ece40f4.png)

17. Kemudian menyetting bagian _tambah-alamat_ yaitu tambah-alamat.component.html

![18](https://user-images.githubusercontent.com/62321785/88686765-9e688f80-d121-11ea-9ace-379114ac9723.png)
![19](https://user-images.githubusercontent.com/62321785/88686783-a4f70700-d121-11ea-8233-366ade083a76.png)

18. Kemudian pada bagian tambah-alamat.component.ts

![20](https://user-images.githubusercontent.com/62321785/88686800-a88a8e00-d121-11ea-90ed-a570b6d06c5d.png)

19. Selanjutnya adalah pada api.service.ts

![21](https://user-images.githubusercontent.com/62321785/88686812-ad4f4200-d121-11ea-8e24-8d4409c04006.png)

20. Selanjutnya melakukan setting app.routing.module.ts yang berfungsi melakukan link supaya berpindah halaman selanjutnya

![22](https://user-images.githubusercontent.com/62321785/88686821-afb19c00-d121-11ea-876b-8a39361eb01d.png)

21. Maka pada browser hasilnya seperti berikut tampilan awal

![23 (2)](https://user-images.githubusercontent.com/62321785/88686835-b213f600-d121-11ea-88b6-8bdadf60b8a5.png)

22. Apabila salah memasukkan username maka tidak akan berpindah ke halaman selanjutnya. Apabila username benar maka akan lanjut ke halaman berikutnya.

![24 (2)](https://user-images.githubusercontent.com/62321785/88686841-b4765000-d121-11ea-879d-707946f25a39.png)

23. Selanjutnya membuat rest api dengan ci3 dengan dan database
    Dan databasenya sebagai berikut bisa menggunakkan mysql atau phpmyadmin dan jangan lupa menyalakan xampp

![26](https://user-images.githubusercontent.com/62321785/88686873-bb04c780-d121-11ea-9df2-9993a5ef14bd.png)

24. Setelah mendownload kemudian pindahkan ke htdocs dan ubah menjadi nama rest-api

![27](https://user-images.githubusercontent.com/62321785/88686883-bd672180-d121-11ea-94e8-df24679de60b.png)

25. Setelah itu pada rest-api, pada database.php ubah menjadi seperti berikut

![28](https://user-images.githubusercontent.com/62321785/88686893-bfc97b80-d121-11ea-8535-6f5051f81764.png)

26. Kemudian pada autoload.php ubah bagian model menjadi seperti berikut

![29](https://user-images.githubusercontent.com/62321785/88686902-c35d0280-d121-11ea-91c6-786460c46f0a.png)

27. Selanjutnya membuat file api.php pada controllers dan isikan kode sebagai berikut

![30](https://user-images.githubusercontent.com/62321785/88686914-c5bf5c80-d121-11ea-9cf9-378d85960bbe.png)
![31](https://user-images.githubusercontent.com/62321785/88686930-cbb53d80-d121-11ea-8719-8781f3918f2a.png)

28. Setelah itu jalankan pada browser dengan menambahkan alamat . setelah tadi proses login berhasil

![32 (2)](https://user-images.githubusercontent.com/62321785/88686939-d1128800-d121-11ea-8973-5ca072e68929.jpg)

29. Maka hasilnya akan seperti berikut dapat membuka detail, melakukan edit dan hapus data.

![33 (2)](https://user-images.githubusercontent.com/62321785/88686945-d374e200-d121-11ea-880c-bdd102721e43.png)

30. Kemudian hasil detail.

![34 (2)](https://user-images.githubusercontent.com/62321785/88686949-d4a60f00-d121-11ea-964e-f95c12488430.png)

31. Hasil edit.

![35 (2)](https://user-images.githubusercontent.com/62321785/88686959-d66fd280-d121-11ea-9c68-6c0266ebf45a.png)

32. Hasil hapus.

![36 (2)](https://user-images.githubusercontent.com/62321785/88686963-d7a0ff80-d121-11ea-8616-f631d5a66e58.png)

