DNS (Domain Name Server) adalah server yang digunakan untuk mengetahui IP Address suatu host lewat host name-nya. Dalam dunia internet, komputer berkomunikasi satu sama lain dengan mengenali IP Address nya. Sebelum adanya DNS jaringan komputer menggunakan file HOSTS yang berisi nama komputer dan alamat IP dari komputer tersebut. File HOSTS ini sangat menyulitkan user karena selain user harus menghafal IP dan nama komputer, user juga harus copy versi terbaru dari file HOSTS disetiap lokasi jaringan internet. Untuk ini DNS diciptakan untuk menggantikan peran dari file HOSTS.

Langkah-Langkah Konfigurasi DNS Server:

1. Langkah pertama anda masuk terlebih dahulu ke debian yang sudah terinstall lalu login sebagai user root dan masukkan perintah su.
2. Kemudian siapakan repository dan update menggunakan perintah apt-get update.

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_28.png) 

3. Setelah itu kita install paket bind9 dengan menggunakan perintah apt-get install bind9 Jika muncul pemberitahuan y/n

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_1.png)

seperti ini maka ketik y untuk yes.
4. Lalu masukkan perintah nano /etc/hostname dan edit file dengan mengisi hostname yang ingin dipakai untuk DNS. Jangan lupa untuk save dengan cara tekan ctrl+x, y dan enter

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_2.png)

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_3.png)

5. Kemudian kita masuk ke file hosts menggunakan perintah nano /etc/hosts dan edit menjadi IP Address dns dan juga hostname dns.

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_4.png)

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_5.png)

6. Setelah itu ketikkan perintah nano/etc/network/interfaces dan isi interface enp0s8 dengan ip address yang sesuai.

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_6.png)

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_7.png)

7. Lalu pindah ke direktori bind dengan menggunakan perintah cd /etc/bind dan masukkan perintah ls guna untuk melihat file yang ada.

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_8.png)

8. Kemudian kita copy file db.127 dan file db.local dengan menggunakan perintah cp db.127 namafile cp db.local namafile

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_9.png)

9. Setelah itu kita masukkan perintah nano named.conf.default-zones dan ubah 3 oktet IP nya menjadi 3 oktet pertama dari IP dns kita dan ubah menjadi hostname dns menjadi file yang telah di copy.

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_11.png)

![](https://github.com/desfitriilaura/prakerin/raw/a47d6173c9f77ce02161af02fa10ca363ca907e4/Screenshot_12.png)

10. Lalu masukkan perintah nano db.23 dan ubah localhost menjadi hostname domain. Disini saya mengubah oktet terakhir dari ip address saya menjadi 1.

![](https://github.com/desfitriilaura/prakerin/raw/11959a01796394c8f8e9bf10bbebdb418b8a4190/db23.png)

![](https://github.com/desfitriilaura/prakerin/raw/11959a01796394c8f8e9bf10bbebdb418b8a4190/lauracom.png)

11. Kemudian masukkan perintah nano db.domain, ubah localhost menjadi nama domain dan ip menjadi ip address dns.

![](https://github.com/desfitriilaura/prakerin/raw/a36c8c0409293f4a5348aaff446c189088376db0/nanodbdomain.png)

![](https://github.com/desfitriilaura/prakerin/raw/a36c8c0409293f4a5348aaff446c189088376db0/laura%20root.png)

12. Masukkan juga perintah nano /etc/resolv.conf, ubah nameserver menjadi ip address dan search menjadi domain.

![](https://github.com/desfitriilaura/prakerin/raw/0a1f1f2ee845cc912e6949179435b1578b72bdd9/resolv.png)

![](https://github.com/desfitriilaura/prakerin/raw/0a1f1f2ee845cc912e6949179435b1578b72bdd9/nameserver.png)

13. Setelah itu kita restart network dengan perintah /etc/init.d/networking restart hingga statusnya berubah menjadi OK. Jika status anda filed atau gagal, silahkan cek pada konfigurasi sebelumnya dan masukkan perintah journalctl -x untuk  melihat letak error nya ada dimana.

![](https://github.com/desfitriilaura/prakerin/raw/c7ad53c577fe98d5a1fe83972013429ae7185dbc/init.png)

14. Kemudian kita cek apakah dns telah berubah menjadi listen dengan memasukkan perintah netstat -tulpen. Jika belum muncul, silahkan anda coba untuk reboot terlebih dahulu dengan memasukkan perintah reboot.

![](https://github.com/desfitriilaura/prakerin/raw/c7ad53c577fe98d5a1fe83972013429ae7185dbc/netstat.png)

15. Lalu kita install paket dnsutils dmenggunakan perintah apt-get install dnsutils.

![](https://github.com/desfitriilaura/prakerin/raw/c7ad53c577fe98d5a1fe83972013429ae7185dbc/dnsutils.png)

16. Setelah itu kita cek apakah dns sudah berhasil terpasang atau belum dengan cara menggunakan perintah nslookup ip address

![](https://github.com/desfitriilaura/prakerin/raw/c7ad53c577fe98d5a1fe83972013429ae7185dbc/nslookup.png)

17. Langkah terakhir, kita cek kembali dengan menggunakan perintah nslookup domain name. Jika sudah menampilkan hasil seperti gambar dibawah ini maka DNS telah berhasil dipasang.
![](https://github.com/desfitriilaura/prakerin/raw/c7ad53c577fe98d5a1fe83972013429ae7185dbc/nslookup%20juga.png)




