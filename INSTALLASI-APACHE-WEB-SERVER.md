Assalammualaikum warrahmatullahi wabarakatuh

𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan langkah-langkah menginstall apache 

Sebelumnya, apakah anda tau apa itu Apache? Server HTTP Apache atau Server Web/WWW Apache adalah server web yang dapat dijalankan di banyak sistem operasi yang berguna untuk melayani dan memfungsikan situs web. Protokol yang digunakan untuk melayani fasilitas web/www ini menggunakan HTTP.

Langkah-langkah :

1. Login debian terlebih dahulu

![https://1.bp.blogspot.com/-VqY7jNaMekc/X-9AdeW-tgI/AAAAAAAABWQ/Ngtv6MtHir0m0YWy1gQiZAt1pKe0Ed1fgCLcBGAsYHQ/s592/Screenshot_1.png](https://1.bp.blogspot.com/-VqY7jNaMekc/X-9AdeW-tgI/AAAAAAAABWQ/Ngtv6MtHir0m0YWy1gQiZAt1pKe0Ed1fgCLcBGAsYHQ/s592/Screenshot_1.png)


2. Dan masukkan perintah : **ping google.com** untuk memastikan apakah jaringan telah tersambung atau belum 

![https://1.bp.blogspot.com/-HxsTT9AmepQ/X-9AgDvywII/AAAAAAAABW4/e0lpgPPrLVUcQrHNeRrdd-ABoXWDYRgDwCLcBGAsYHQ/s719/Screenshot_3.png](https://1.bp.blogspot.com/-HxsTT9AmepQ/X-9AgDvywII/AAAAAAAABW4/e0lpgPPrLVUcQrHNeRrdd-ABoXWDYRgDwCLcBGAsYHQ/s719/Screenshot_3.png)

3. Kmemudian masukkan perintah : **apt install apache2 -y** untuk menginstall packet apache-nya dan tunggu sampai installasi selesai

![https://1.bp.blogspot.com/-_wz3TC-pRiw/X-9AgqqppkI/AAAAAAAABW8/Y1o3VKpGBgEcicZglxiqPJrpe3tlJ3r8ACLcBGAsYHQ/s799/Screenshot_4.png](https://1.bp.blogspot.com/-_wz3TC-pRiw/X-9AgqqppkI/AAAAAAAABW8/Y1o3VKpGBgEcicZglxiqPJrpe3tlJ3r8ACLcBGAsYHQ/s799/Screenshot_4.png)




4. Setelah installasi selesai kita masukkan perintah **systemctl status apache2** untuk mengecek status apakah sudah siap atau belum untuk melakukan koneksi

![https://1.bp.blogspot.com/-8IyyGHFkLYk/X-9AggPwn2I/AAAAAAAABXA/zfvswxbGZ5QZWlttuSLQkOCUVo2srNQ2QCLcBGAsYHQ/s802/Screenshot_5.png](https://1.bp.blogspot.com/-8IyyGHFkLYk/X-9AggPwn2I/AAAAAAAABXA/zfvswxbGZ5QZWlttuSLQkOCUVo2srNQ2QCLcBGAsYHQ/s802/Screenshot_5.png)

5. Kemudian bukalah browser lalu ketik alamat IP Server kalian, untuk memverifikasi bahwa semuanya berfungsi dengan benar. Dan lihat hasilnya jika seperti pada gambar dibawah maka kita akan dibawa ke halaman awal default apache

![https://1.bp.blogspot.com/-PNi99pFn4Es/X-9AhGL5iJI/AAAAAAAABXE/WYNoic6TMM4qBN8aTchvnSOYio3W2SobACLcBGAsYHQ/s1365/Screenshot_6.png](https://1.bp.blogspot.com/-PNi99pFn4Es/X-9AhGL5iJI/AAAAAAAABXE/WYNoic6TMM4qBN8aTchvnSOYio3W2SobACLcBGAsYHQ/s1365/Screenshot_6.png)

6. Setelah itu masuk kedalam folder apache dengan perintah : **cd /etc/apache2**, dan masukkan perintah : **ls -lah** untuk menampilkan seluruh file yang berada pada folder tersebut

![https://1.bp.blogspot.com/-DMQ2JdNxKI0/X-9Ahm-1TFI/AAAAAAAABXM/89qaIY1bfXcQUxibq572JJcrzc7uhaQ7QCLcBGAsYHQ/s468/Screenshot_8.png](https://1.bp.blogspot.com/-DMQ2JdNxKI0/X-9Ahm-1TFI/AAAAAAAABXM/89qaIY1bfXcQUxibq572JJcrzc7uhaQ7QCLcBGAsYHQ/s468/Screenshot_8.png)

7. Masuk juga kedalam folder yang lainnya dengan perintah : **cd sites-available** dan gunakan perintah : **ls -lah** untuk menampilkan seluruh file yang ada didalam nya

![https://1.bp.blogspot.com/-oWiZMQNPVXk/X-9AhyzW1DI/AAAAAAAABXQ/Q20tEr9rKCYWRtaN3kQWBmAdGf3d8t81wCLcBGAsYHQ/s472/Screenshot_9.png](https://1.bp.blogspot.com/-oWiZMQNPVXk/X-9AhyzW1DI/AAAAAAAABXQ/Q20tEr9rKCYWRtaN3kQWBmAdGf3d8t81wCLcBGAsYHQ/s472/Screenshot_9.png)

8. Lalu masukkan perintah : **less 000-default.conf** untuk menampilkan file dari suatu perintah dalam halaman 000-default.conf

![https://1.bp.blogspot.com/-g85imnK4Wjw/X-9Adi9JZqI/AAAAAAAABWU/d1mWRaASQiEFMr_UJEi9VjjS4DOKVYY9ACLcBGAsYHQ/s664/Screenshot_10.png](https://1.bp.blogspot.com/-g85imnK4Wjw/X-9Adi9JZqI/AAAAAAAABWU/d1mWRaASQiEFMr_UJEi9VjjS4DOKVYY9ACLcBGAsYHQ/s664/Screenshot_10.png)

9. Dan masukkan perintah : **less default-ssl.conf** untuk menampilkan file dari suatu perintah dalam halaman default-ssl.conf

![https://1.bp.blogspot.com/-Z1_v7WQgiIw/X-9AeqMulyI/AAAAAAAABWg/OF-Z9w_9bkIOYTEtDK-4t6t0RCy8lAJnQCLcBGAsYHQ/s557/Screenshot_13.png](https://1.bp.blogspot.com/-Z1_v7WQgiIw/X-9AeqMulyI/AAAAAAAABWg/OF-Z9w_9bkIOYTEtDK-4t6t0RCy8lAJnQCLcBGAsYHQ/s557/Screenshot_13.png)

Dan seperti ini tampilannya

![https://1.bp.blogspot.com/-F2StNh0yyZQ/X-9AesEuDbI/AAAAAAAABWc/d9qd92nWuZkxS6zAb4OV0JVhfBDDWEy0wCLcBGAsYHQ/s697/Screenshot_12.png](https://1.bp.blogspot.com/-F2StNh0yyZQ/X-9AesEuDbI/AAAAAAAABWc/d9qd92nWuZkxS6zAb4OV0JVhfBDDWEy0wCLcBGAsYHQ/s697/Screenshot_12.png)

10. Kita keluar dari folder sites-available dengan perintah : **cd ..** dan masukkan perintah : **ls -lah** untuk menampilkan seluruh file

![https://1.bp.blogspot.com/-p9vukFAN8zQ/X-9Aexk3JkI/AAAAAAAABWk/fEBlf2o0aGwq_17x1RqvR_e3dojePWQuACLcBGAsYHQ/s469/Screenshot_14.png](https://1.bp.blogspot.com/-p9vukFAN8zQ/X-9Aexk3JkI/AAAAAAAABWk/fEBlf2o0aGwq_17x1RqvR_e3dojePWQuACLcBGAsYHQ/s469/Screenshot_14.png)

11. Masuklah kedalam folder sites-enbaled dengan menggunakan perintah : **cd sites-enabled** dan gunakan perintah : **ls -lah** untuk menampilkan seluruh file yang terdapat dalam folder tersebut

![https://1.bp.blogspot.com/-QkX6MIxjC4A/X-9AfaAWtJI/AAAAAAAABWo/OQCKSIuZvWkytQ3LFa-8oXbeKBeFUtsvgCLcBGAsYHQ/s780/Screenshot_16.png](https://1.bp.blogspot.com/-QkX6MIxjC4A/X-9AfaAWtJI/AAAAAAAABWo/OQCKSIuZvWkytQ3LFa-8oXbeKBeFUtsvgCLcBGAsYHQ/s780/Screenshot_16.png)

12. Lihat isi file 000-default.conf dengan menggunakan perintah : **cat 000-default.conf**

![https://1.bp.blogspot.com/-Nfo8wmHZlNY/X-9AflErSAI/AAAAAAAABWw/oUQMYFeoqqsDoZyx0oW049Bvo1gnScALQCLcBGAsYHQ/s661/Screenshot_17.png](https://1.bp.blogspot.com/-Nfo8wmHZlNY/X-9AflErSAI/AAAAAAAABWw/oUQMYFeoqqsDoZyx0oW049Bvo1gnScALQCLcBGAsYHQ/s661/Screenshot_17.png)