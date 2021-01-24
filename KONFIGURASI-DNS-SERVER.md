Assalammualaikum warrahmatullahi wabarakatuh

𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan langkah-langkah konfigurasi DNS server

Sebelumnya, apakah anda tau apa itu DNS? Domain Name System atau biasa disingkat dengan DNS Server merupakan sebuah sistem yang berfungsi menterjemahkan alama IP ke nama domain atau sebaliknya, dari nama domain ke alamat IP. DNS Server bertujuan agar alamat IP mudah diingat dengan nama saja ketimbang no IP nya oleh para pengguna Internet

Langkah-langkah:

1. Setting terlebih dahulu network pada adapter 1 dan 2 dengan **Bridged Adapter dan Internal Network**

![https://1.bp.blogspot.com/-_Sk0916whf0/YA0bvE05JJI/AAAAAAAABuI/-CSrZg44-8Mw7W9nVdJPnyaxdstd0wkLgCLcBGAsYHQ/s935/Screenshot_3.png](https://1.bp.blogspot.com/-_Sk0916whf0/YA0bvE05JJI/AAAAAAAABuI/-CSrZg44-8Mw7W9nVdJPnyaxdstd0wkLgCLcBGAsYHQ/s935/Screenshot_3.png)

2. Login pada debian

![https://1.bp.blogspot.com/-q4HMg_geyQQ/YA0dBgtw_vI/AAAAAAAABww/V5LQgqe-gVYCnz-mryhJhJ8N8rPA5johQCLcBGAsYHQ/s671/Screenshot_23.png](https://1.bp.blogspot.com/-q4HMg_geyQQ/YA0dBgtw_vI/AAAAAAAABww/V5LQgqe-gVYCnz-mryhJhJ8N8rPA5johQCLcBGAsYHQ/s671/Screenshot_23.png)

3. Kemudian masukkan perintah **apt-get update** untuk mengunduh paket dari repositorynya

![https://1.bp.blogspot.com/-fnkn7j9bEsg/YA0eApRThmI/AAAAAAAABxY/TKG9gclaYTwr-P3fS8EOe19jqxAiRO4MQCLcBGAsYHQ/s817/Screenshot_11.png](https://1.bp.blogspot.com/-fnkn7j9bEsg/YA0eApRThmI/AAAAAAAABxY/TKG9gclaYTwr-P3fS8EOe19jqxAiRO4MQCLcBGAsYHQ/s817/Screenshot_11.png)

4. Masukkan perintah **apt-get install bind9** untuk menginstall dnsnya

![https://1.bp.blogspot.com/-fLeo_HReo_A/YA0bq4AqRaI/AAAAAAAABuE/yyD5wKhdgjsXduhhq0smqARDk7swcEbPwCLcBGAsYHQ/s640/Screenshot_1.png](https://1.bp.blogspot.com/-fLeo_HReo_A/YA0bq4AqRaI/AAAAAAAABuE/yyD5wKhdgjsXduhhq0smqARDk7swcEbPwCLcBGAsYHQ/s640/Screenshot_1.png)

5. Dan masukkan perintah **ifconfig** untuk melihat settingan IP Address pada server 

![https://1.bp.blogspot.com/-xMlfTjKkIsQ/YA0ctyPrDcI/AAAAAAAABv4/IdZAFFgwErAE-Unkgw_QlK4dwJmrZC3EQCLcBGAsYHQ/s698/Screenshot_14.png](https://1.bp.blogspot.com/-xMlfTjKkIsQ/YA0ctyPrDcI/AAAAAAAABv4/IdZAFFgwErAE-Unkgw_QlK4dwJmrZC3EQCLcBGAsYHQ/s698/Screenshot_14.png)

6. Lalu kita masukkan enp0s8 dengan perintah **ifconfig enp0s8 (masukkan ipnya)/24**, dan masukkan perintah **ifconfig -a** dan akan muncul ipnya di enp0s8

![https://1.bp.blogspot.com/-ByYDC8F2s4w/YA0c_Duaw9I/AAAAAAAABwg/KfxaDUHirDE6FnZFDuWcngO-a8AIOXXHgCLcBGAsYHQ/s690/Screenshot_17.png](https://1.bp.blogspot.com/-ByYDC8F2s4w/YA0c_Duaw9I/AAAAAAAABwg/KfxaDUHirDE6FnZFDuWcngO-a8AIOXXHgCLcBGAsYHQ/s690/Screenshot_17.png)

7. Lalu masukkan perintah **cd /etc/bind** dan perintah **ls** untuk masuk ke directory /etc/bind

![https://1.bp.blogspot.com/-0qPQpIXB6-o/YA0dB6MzOEI/AAAAAAAABw0/eKdnmDkCLIgf4SXJR9hbYgN32C3hz9R8QCLcBGAsYHQ/s1046/Screenshot_25.png](https://1.bp.blogspot.com/-0qPQpIXB6-o/YA0dB6MzOEI/AAAAAAAABw0/eKdnmDkCLIgf4SXJR9hbYgN32C3hz9R8QCLcBGAsYHQ/s1046/Screenshot_25.png)

8. Masukkan perintah **nano /etc/hostname** untuk membuat hostnya

![https://1.bp.blogspot.com/-MtABB-M7NhM/YA0bv8JKtiI/AAAAAAAABuQ/aGJJJHxNY2oWPwkRYHqAZYMMIK5yoovTwCLcBGAsYHQ/s797/Screenshot_4.png](https://1.bp.blogspot.com/-MtABB-M7NhM/YA0bv8JKtiI/AAAAAAAABuQ/aGJJJHxNY2oWPwkRYHqAZYMMIK5yoovTwCLcBGAsYHQ/s797/Screenshot_4.png)

9. Dan masukkan perintah **nano /etc/hosts** untuk menambahkan host dan ipnya

![https://1.bp.blogspot.com/-jUDFS0PM5JA/YA0cu1iBC-I/AAAAAAAABwE/Fkj6frFxnR8-lwf1zXzNqJnBHzEe2dGUQCLcBGAsYHQ/s779/Screenshot_9.png](https://1.bp.blogspot.com/-jUDFS0PM5JA/YA0cu1iBC-I/AAAAAAAABwE/Fkj6frFxnR8-lwf1zXzNqJnBHzEe2dGUQCLcBGAsYHQ/s779/Screenshot_9.png)

10. Masukkan perintah **nano /etc/network/interfaces** untuk menambahkan ip pada enp0s8

![https://1.bp.blogspot.com/-Nmh7iJLwfiw/YA0bxp95ksI/AAAAAAAABuU/x0X-q1YrKy8f4s6hBm4jMrYZfwXE7Z3fQCLcBGAsYHQ/s867/Screenshot_5.png](https://1.bp.blogspot.com/-Nmh7iJLwfiw/YA0bxp95ksI/AAAAAAAABuU/x0X-q1YrKy8f4s6hBm4jMrYZfwXE7Z3fQCLcBGAsYHQ/s867/Screenshot_5.png)

11. Lalu masukkan perintah **nano /etc/named.conf.default-zones** untuk menambahkan domain name dan ip nya

![https://1.bp.blogspot.com/-SxEsfyIRI-I/YA0byH7mJhI/AAAAAAAABuY/a47sm_sTpyEVOABCuDXlXMHHAH8GGbL-QCLcBGAsYHQ/s846/Screenshot_6.png](https://1.bp.blogspot.com/-SxEsfyIRI-I/YA0byH7mJhI/AAAAAAAABuY/a47sm_sTpyEVOABCuDXlXMHHAH8GGbL-QCLcBGAsYHQ/s846/Screenshot_6.png)

12. Masukkan perintah cp db.127 db.192 dan perintah cp db.local db.(domain name)

![https://1.bp.blogspot.com/-1qgvcm6dk4k/YA0dCjrmyyI/AAAAAAAABw8/izswvu0SerwsPWmc1AL5jhUD4wQc2RSzgCLcBGAsYHQ/s437/Screenshot_26.png](https://1.bp.blogspot.com/-1qgvcm6dk4k/YA0dCjrmyyI/AAAAAAAABw8/izswvu0SerwsPWmc1AL5jhUD4wQc2RSzgCLcBGAsYHQ/s437/Screenshot_26.png)

13. Lalu masukkan perintah nano db.192

![https://1.bp.blogspot.com/-yYT2NoFJgtg/YA0bySZyRyI/AAAAAAAABuc/EwEUnpa_4w8tqslzLJx5MqSy8pGqIs4AwCLcBGAsYHQ/s778/Screenshot_7.png](https://1.bp.blogspot.com/-yYT2NoFJgtg/YA0bySZyRyI/AAAAAAAABuc/EwEUnpa_4w8tqslzLJx5MqSy8pGqIs4AwCLcBGAsYHQ/s778/Screenshot_7.png)

14. Dan masukkan perintah nano db.(domain name)

![https://1.bp.blogspot.com/-0Cjf2voz6UU/YA0by4WaPMI/AAAAAAAABug/ag-0JbJzjFIcRjdEWT0r9PWkJxWQSJgswCLcBGAsYHQ/s792/Screenshot_8.png](https://1.bp.blogspot.com/-0Cjf2voz6UU/YA0by4WaPMI/AAAAAAAABug/ag-0JbJzjFIcRjdEWT0r9PWkJxWQSJgswCLcBGAsYHQ/s792/Screenshot_8.png)

15. Lalu masukkan perintah nano /etc/resolv.conf untuk mengubah ip yang sesuai

![https://1.bp.blogspot.com/-gs9rxIAP8mg/YA0cjf-qk8I/AAAAAAAABvg/Jxjg6BNyJogeNRp8OA0_zTTQzr1KjbC2gCLcBGAsYHQ/s823/Screenshot_10.png](https://1.bp.blogspot.com/-gs9rxIAP8mg/YA0cjf-qk8I/AAAAAAAABvg/Jxjg6BNyJogeNRp8OA0_zTTQzr1KjbC2gCLcBGAsYHQ/s823/Screenshot_10.png)

16. Dan restart dengan masukkan perintah /etc/init.d/networking restart

![https://1.bp.blogspot.com/-s4a94AqwBjM/YA0c8-LhQsI/AAAAAAAABwQ/0PHJk-cc8BUoXS-rouW-9koRNBw53JW7ACLcBGAsYHQ/s605/Screenshot_18.png](https://1.bp.blogspot.com/-s4a94AqwBjM/YA0c8-LhQsI/AAAAAAAABwQ/0PHJk-cc8BUoXS-rouW-9koRNBw53JW7ACLcBGAsYHQ/s605/Screenshot_18.png)

17. Lalu kita tes apakah sudah LISTEN atau belum dengan perintah netstat -tulpen

![https://1.bp.blogspot.com/-eLM79BwI1Kk/YA0c_LANxaI/AAAAAAAABwk/eIV0FM4O5AgOCm3dGAONqrAa142GNj_hACLcBGAsYHQ/s1108/Screenshot_20.png](https://1.bp.blogspot.com/-eLM79BwI1Kk/YA0c_LANxaI/AAAAAAAABwk/eIV0FM4O5AgOCm3dGAONqrAa142GNj_hACLcBGAsYHQ/s1108/Screenshot_20.png)

PENGUJIAN 

18. Masukkan perintah nslookup (domain name), jika sudah muncul name, server, dan addressnya berarti pengujian sudah berhasil

![https://1.bp.blogspot.com/-dqVyMHgj5H4/YA0c_maPR2I/AAAAAAAABwo/L2NIweEPMs02VRoFgjLCnjGJd3485VaXgCLcBGAsYHQ/s381/Screenshot_21.png](https://1.bp.blogspot.com/-dqVyMHgj5H4/YA0c_maPR2I/AAAAAAAABwo/L2NIweEPMs02VRoFgjLCnjGJd3485VaXgCLcBGAsYHQ/s381/Screenshot_21.png)

19. Dan perintah nslookup (ip), jika sudah muncul name, server, dan addressnya berarti pengujian sudah berhasil

![https://1.bp.blogspot.com/-1lHJPOO7nI4/YA0c_vW3qVI/AAAAAAAABws/xa82BaEk4WEcaOsgjKkINMuEPMFj4ck5QCLcBGAsYHQ/s495/Screenshot_22.png](https://1.bp.blogspot.com/-1lHJPOO7nI4/YA0c_vW3qVI/AAAAAAAABws/xa82BaEk4WEcaOsgjKkINMuEPMFj4ck5QCLcBGAsYHQ/s495/Screenshot_22.png)