Assalammualaikum warrahmatullahi wabarakatuh

𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan langkah-langkah konfigurasi FTP server

Sebelumnya, apakah anda tau apa itu ftp? FTP (File Transfer Protocol) adalah internet service yang dirancang untuk membuat sambungan ke server internet tertentu atau komputer, sehingga user dapat mengirimkan file ke komputer (download) atau mengirimkan file ke server (upload). FTP saat ini banyak digunakan untuk melakukan pertukaran data, karena lebih mudah daripada menggunakan perangkat kabel atau fisik.

Langkah-langkah:

1. Setting terlebih dahulu network pada adapter 1 dan 2 dengan **Bridged Adapter**

![https://1.bp.blogspot.com/-gjppfoIdqp0/YAEgd3R14NI/AAAAAAAABjY/bVte-vbEvdc_uV2vqsiOPCKKEmG_LKrKACLcBGAsYHQ/s931/Screenshot_1.png](https://1.bp.blogspot.com/-gjppfoIdqp0/YAEgd3R14NI/AAAAAAAABjY/bVte-vbEvdc_uV2vqsiOPCKKEmG_LKrKACLcBGAsYHQ/s931/Screenshot_1.png)

2. Login pada debian

![https://1.bp.blogspot.com/-yfVr2DcC-5s/YAELlJK2gYI/AAAAAAAABhY/5u6yeYSgQJg6wSTkS7VJSmplfzvg_0y_gCLcBGAsYHQ/s522/Screenshot_44.png](https://1.bp.blogspot.com/-yfVr2DcC-5s/YAELlJK2gYI/AAAAAAAABhY/5u6yeYSgQJg6wSTkS7VJSmplfzvg_0y_gCLcBGAsYHQ/s522/Screenshot_44.png)

3. Dan masukkan perintah **ip a** untuk melihat settingan IP Address pada server

![https://1.bp.blogspot.com/-ExOA7rqMbsA/YAELlvid0nI/AAAAAAAABhc/m95LF8NVOM8r2nEKp98vSFtj4ftctkXOgCLcBGAsYHQ/s742/Screenshot_45.png](https://1.bp.blogspot.com/-ExOA7rqMbsA/YAELlvid0nI/AAAAAAAABhc/m95LF8NVOM8r2nEKp98vSFtj4ftctkXOgCLcBGAsYHQ/s742/Screenshot_45.png)

4. Kemudian masukkan perintah **apt-get update** untuk mengunduh paket dari repositorynya

![https://1.bp.blogspot.com/-MNh-G2sBews/YAELmEFMQMI/AAAAAAAABhk/KvAv-U0pBRYf8pwK23b0u9BUMLNdqC35ACLcBGAsYHQ/s903/Screenshot_46.png](https://1.bp.blogspot.com/-MNh-G2sBews/YAELmEFMQMI/AAAAAAAABhk/KvAv-U0pBRYf8pwK23b0u9BUMLNdqC35ACLcBGAsYHQ/s903/Screenshot_46.png)

5. Masukkan perintah **apt-get install proftpd** untuk menginstall proftpdnya

![https://1.bp.blogspot.com/-OwhZP0hCd_E/YAELmXhEIGI/AAAAAAAABho/cLJYQ4icGCAYmkWB6oSR1BGOjpiZjY4eACLcBGAsYHQ/s496/Screenshot_47.png](https://1.bp.blogspot.com/-OwhZP0hCd_E/YAELmXhEIGI/AAAAAAAABho/cLJYQ4icGCAYmkWB6oSR1BGOjpiZjY4eACLcBGAsYHQ/s496/Screenshot_47.png)

6. Lalu masukkan perintah **proftpd -v**

![https://1.bp.blogspot.com/-FfNq3Jw5Oy0/YAELmtsggsI/AAAAAAAABhs/Yj6CWG4FbXE1YS01lOBGsy5zSA1_zYU6ACLcBGAsYHQ/s280/Screenshot_48.png](https://1.bp.blogspot.com/-FfNq3Jw5Oy0/YAELmtsggsI/AAAAAAAABhs/Yj6CWG4FbXE1YS01lOBGsy5zSA1_zYU6ACLcBGAsYHQ/s280/Screenshot_48.png)

7. Lalu kita masukkan perintah **cd /etc/proftpd** untuk masuk ke direktori /etc/proftpd

![https://1.bp.blogspot.com/-pOXtGmf5yGY/YAELoT-HrjI/AAAAAAAABiE/W-x6uUmceXgV40Wi_KJjEuI4DA7hNAKEgCLcBGAsYHQ/s281/Screenshot_54.png](https://1.bp.blogspot.com/-pOXtGmf5yGY/YAELoT-HrjI/AAAAAAAABiE/W-x6uUmceXgV40Wi_KJjEuI4DA7hNAKEgCLcBGAsYHQ/s281/Screenshot_54.png)

8. Lalu kita tambahkan user dengan perintah **adduser (name user)**, lalu masukkan password dan enter lalu pilih y

![https://1.bp.blogspot.com/-R6kF3wycAj0/YAELpPszhNI/AAAAAAAABiI/hF80FQTgOuwAhYuoxf-3LblX7YM0VI8KgCLcBGAsYHQ/s392/Screenshot_55.png](https://1.bp.blogspot.com/-R6kF3wycAj0/YAELpPszhNI/AAAAAAAABiI/hF80FQTgOuwAhYuoxf-3LblX7YM0VI8KgCLcBGAsYHQ/s392/Screenshot_55.png)

9. Lalu masukkan perintah **mkdir ftpserver(name user)** untuk membuat file pada direktori

![https://1.bp.blogspot.com/-Qt-nShHjcRA/YAELpfvxdMI/AAAAAAAABiM/cDXtua8LmF0CSodoTBUim3YHEcRQQu-HACLcBGAsYHQ/s348/Screenshot_56.png](https://1.bp.blogspot.com/-Qt-nShHjcRA/YAELpfvxdMI/AAAAAAAABiM/cDXtua8LmF0CSodoTBUim3YHEcRQQu-HACLcBGAsYHQ/s348/Screenshot_56.png)

10. Masukkan perintah **chmod 655 ftpserver(name user)**

![https://1.bp.blogspot.com/-GtkiymfjtJE/YAELpeobj2I/AAAAAAAABiQ/vKa2L5v_cCAbXoCnx4FcGJBINi_SHDuEgCLcBGAsYHQ/s366/Screenshot_57.png](https://1.bp.blogspot.com/-GtkiymfjtJE/YAELpeobj2I/AAAAAAAABiQ/vKa2L5v_cCAbXoCnx4FcGJBINi_SHDuEgCLcBGAsYHQ/s366/Screenshot_57.png)

11. Dan masukkan perintah **addgroup (name group)**

![https://1.bp.blogspot.com/-Qve9NOQZANo/YAELnQ5FEiI/AAAAAAAABh4/3fC95vSgWLYJ12gx7P8u9ot1j4h1T9UUQCLcBGAsYHQ/s312/Screenshot_50.png](https://1.bp.blogspot.com/-Qve9NOQZANo/YAELnQ5FEiI/AAAAAAAABh4/3fC95vSgWLYJ12gx7P8u9ot1j4h1T9UUQCLcBGAsYHQ/s312/Screenshot_50.png)

12. Lalu restart menggunakan perintah **systemctl restart proftpd**

![https://1.bp.blogspot.com/-J7zQCZE3-Ps/YAELqO8VRaI/AAAAAAAABiY/u-AL9EGCuiUTdukRPp3rSQFaLZbzJlXFQCLcBGAsYHQ/s379/Screenshot_59.png](https://1.bp.blogspot.com/-J7zQCZE3-Ps/YAELqO8VRaI/AAAAAAAABiY/u-AL9EGCuiUTdukRPp3rSQFaLZbzJlXFQCLcBGAsYHQ/s379/Screenshot_59.png)

13. Dan masukkan perintah **systemctl status proftpd** untuk melihat apakah sudah running, jika sudah kita lakukan pengujian

![https://1.bp.blogspot.com/-XUW9YW4plrg/YAELqRKkUBI/AAAAAAAABic/ChsNKVzR0pk65TOud1qvf4FqZs1nIbUUgCLcBGAsYHQ/s750/Screenshot_60.png](https://1.bp.blogspot.com/-XUW9YW4plrg/YAELqRKkUBI/AAAAAAAABic/ChsNKVzR0pk65TOud1qvf4FqZs1nIbUUgCLcBGAsYHQ/s750/Screenshot_60.png)

PENGUJIAN

14. Buka terlebih dahulu WinSCP yang sudah diinstall untuk melakukan pengujian, lalu login dengan memasukan ip, username dan password, dan jangan lupa ubah port menjadi 21

![https://1.bp.blogspot.com/-kLR-btUsbr4/YAELjAy5LQI/AAAAAAAABg0/0ajpwxOTkxYQuHLB0zasYpuRkotiyw8HQCLcBGAsYHQ/s624/Screenshot_37.png](https://1.bp.blogspot.com/-kLR-btUsbr4/YAELjAy5LQI/AAAAAAAABg0/0ajpwxOTkxYQuHLB0zasYpuRkotiyw8HQCLcBGAsYHQ/s624/Screenshot_37.png)

15. Lalu kita coba transfer filenya 

![https://1.bp.blogspot.com/-gWj7jZX99-s/YAELjfySWrI/AAAAAAAABg4/tBkngdMvQf0cZA2n8rCBnFyzCJZzgMfuQCLcBGAsYHQ/s1077/Screenshot_38.png](https://1.bp.blogspot.com/-gWj7jZX99-s/YAELjfySWrI/AAAAAAAABg4/tBkngdMvQf0cZA2n8rCBnFyzCJZzgMfuQCLcBGAsYHQ/s1077/Screenshot_38.png)

                                             Dan jika berhasil maka tampilannya seperti dibawah ini

![https://1.bp.blogspot.com/-K5D4Hz6XxIE/YAELj4RgcwI/AAAAAAAABhA/udwORrHGIkMjznjPNUdQGJlgNVytDZVbgCLcBGAsYHQ/s1073/Screenshot_39.png](https://1.bp.blogspot.com/-K5D4Hz6XxIE/YAELj4RgcwI/AAAAAAAABhA/udwORrHGIkMjznjPNUdQGJlgNVytDZVbgCLcBGAsYHQ/s1073/Screenshot_39.png)

16. Lalu kita masuk ke browser untuk mendownload filenya, kita masukkan **ftp://ip address**, lalu kita akan diminta untuk login dengan memasukkan username dan password

![https://1.bp.blogspot.com/-uViFmIx6vM0/YAELkViY2YI/AAAAAAAABhI/L7BnaiAJARYWAJenfLefO2BS2XUyxyQJgCLcBGAsYHQ/s1098/Screenshot_41.png](https://1.bp.blogspot.com/-uViFmIx6vM0/YAELkViY2YI/AAAAAAAABhI/L7BnaiAJARYWAJenfLefO2BS2XUyxyQJgCLcBGAsYHQ/s1098/Screenshot_41.png)

17. Lalu kita coba klik filenya maka otomatis kedownload

![https://1.bp.blogspot.com/-cqXt2B06cZM/YAELk8PIhlI/AAAAAAAABhM/moUZKSWAytsqm-6xuWiFhejKoE2RlHVPACLcBGAsYHQ/s559/Screenshot_42.png](https://1.bp.blogspot.com/-cqXt2B06cZM/YAELk8PIhlI/AAAAAAAABhM/moUZKSWAytsqm-6xuWiFhejKoE2RlHVPACLcBGAsYHQ/s559/Screenshot_42.png)

                                              Seperti gambar dibawah ini

![https://1.bp.blogspot.com/-cg2cBGWnGkk/YAELlLTiLHI/AAAAAAAABhQ/Ri6mIKOr0TQ9ksLXet28kjVd46k_fYvOQCLcBGAsYHQ/s1306/Screenshot_43.png](https://1.bp.blogspot.com/-cg2cBGWnGkk/YAELlLTiLHI/AAAAAAAABhQ/Ri6mIKOr0TQ9ksLXet28kjVd46k_fYvOQCLcBGAsYHQ/s1306/Screenshot_43.png)

