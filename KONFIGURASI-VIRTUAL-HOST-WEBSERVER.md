Materi ini melanjutkan installasi apache yang sebelumnya saya dokumentasikan

Berikut langkah-langkah konfigurasi virtual host pada debian :

1. Pertama, setting terlebih dahulu network pada adapter 1 dan 2 menjadi **Bridged Adapter**

![https://1.bp.blogspot.com/-fFxUr67PRTA/X_f_Ba9qvII/AAAAAAAABfM/1kHQLONH2tMarvs_lm1QDfFKkjvFNKM_ACLcBGAsYHQ/s931/Screenshot_1.png](https://1.bp.blogspot.com/-fFxUr67PRTA/X_f_Ba9qvII/AAAAAAAABfM/1kHQLONH2tMarvs_lm1QDfFKkjvFNKM_ACLcBGAsYHQ/s931/Screenshot_1.png)

2. Kemudian login pada debian 

![https://1.bp.blogspot.com/-29NM5qzwJWo/X_f8v07di8I/AAAAAAAABdE/8mtj7D8bu3MB4wEYFNmLxomvRWWpYVoYACLcBGAsYHQ/s588/Screenshot_2.png](https://1.bp.blogspot.com/-29NM5qzwJWo/X_f8v07di8I/AAAAAAAABdE/8mtj7D8bu3MB4wEYFNmLxomvRWWpYVoYACLcBGAsYHQ/s588/Screenshot_2.png)

3. Masukkan perintah **ip a** untuk melihat settingan IP Address pada server

![https://1.bp.blogspot.com/-GSOgznQcDZM/X_f8yZ1pG7I/AAAAAAAABdw/Rf4Pq5tECqwvKKZeH955tI7AzLy8eQOjACLcBGAsYHQ/s804/Screenshot_3.png](https://1.bp.blogspot.com/-GSOgznQcDZM/X_f8yZ1pG7I/AAAAAAAABdw/Rf4Pq5tECqwvKKZeH955tI7AzLy8eQOjACLcBGAsYHQ/s804/Screenshot_3.png)

4. Lalu masukkan perintah **cd /var/www** untuk masuk ke direktori /var/www dan perintah **ls -lah** untuk melihat file yang ada pada direktori 

![https://1.bp.blogspot.com/-s8sjjIUpj7w/X_f80CWS8DI/AAAAAAAABeU/g8YKq5YgvOARdUHYaHz7u_9VweucfPSNACLcBGAsYHQ/s393/Screenshot_4.png](https://1.bp.blogspot.com/-s8sjjIUpj7w/X_f80CWS8DI/AAAAAAAABeU/g8YKq5YgvOARdUHYaHz7u_9VweucfPSNACLcBGAsYHQ/s393/Screenshot_4.png)

5. Lalu masukkan perintah **mkdir -p (nama file)** untuk membuat file pada direktori, disini saya membuat file seperti contoh dibawah ini :  

![https://1.bp.blogspot.com/-qtmCb_Lx8E0/X_f80fEOlQI/AAAAAAAABeY/Bkr6YRrWAMoeANJTBvQdGPfp6UBz3OcDACLcBGAsYHQ/s323/Screenshot_5.png](https://1.bp.blogspot.com/-qtmCb_Lx8E0/X_f80fEOlQI/AAAAAAAABeY/Bkr6YRrWAMoeANJTBvQdGPfp6UBz3OcDACLcBGAsYHQ/s323/Screenshot_5.png)
![https://1.bp.blogspot.com/-yG0spZekuzs/X_f80sUPkFI/AAAAAAAABec/uGhPLE4OgrcDRroKSHTrJGdmU1ISsMoEwCLcBGAsYHQ/s317/Screenshot_6.png](https://1.bp.blogspot.com/-yG0spZekuzs/X_f80sUPkFI/AAAAAAAABec/uGhPLE4OgrcDRroKSHTrJGdmU1ISsMoEwCLcBGAsYHQ/s317/Screenshot_6.png)

6. Lalu masukkan perintah **cd /etc/apache2** untuk masuk ke direktori /etc/apache2

![https://1.bp.blogspot.com/-8mopYn3ehcs/X_f8097b3kI/AAAAAAAABeg/SOgGKHcM9nwPqHzA2pzCYFJS-lKnD_XnACLcBGAsYHQ/s314/Screenshot_7.png](https://1.bp.blogspot.com/-8mopYn3ehcs/X_f8097b3kI/AAAAAAAABeg/SOgGKHcM9nwPqHzA2pzCYFJS-lKnD_XnACLcBGAsYHQ/s314/Screenshot_7.png)

7. Lalu masukkan perintah **cd sites-available** untuk masuk ke direktori sites-available dan perintah **ls -lah** untuk melihat file yang ada pada direktori 

![https://1.bp.blogspot.com/-JzeDn1goo2Y/X_f81NgcJOI/AAAAAAAABeo/Nxrf2tu0GvEsbTqO-swX-yTcldBjScb5ACLcBGAsYHQ/s488/Screenshot_9.png](https://1.bp.blogspot.com/-JzeDn1goo2Y/X_f81NgcJOI/AAAAAAAABeo/Nxrf2tu0GvEsbTqO-swX-yTcldBjScb5ACLcBGAsYHQ/s488/Screenshot_9.png)

8. Lalu masukkan perintah **cp 000-default.conf (namafile).conf** seperti contoh dibawah ini :

![https://1.bp.blogspot.com/-sgfZj0wH2-E/X_f8sNuvlWI/AAAAAAAABcg/MbmFPz_KIa09xTdhd2S7EvKEb6tQ676fwCLcBGAsYHQ/s603/Screenshot_10.png](https://1.bp.blogspot.com/-sgfZj0wH2-E/X_f8sNuvlWI/AAAAAAAABcg/MbmFPz_KIa09xTdhd2S7EvKEb6tQ676fwCLcBGAsYHQ/s603/Screenshot_10.png)
![https://1.bp.blogspot.com/-E57WQWzXoqk/X_f8sGdsgUI/AAAAAAAABcY/79IGQQtcx0M29Cy_A8T8tqd3NVgGwue1gCLcBGAsYHQ/s613/Screenshot_11.png](https://1.bp.blogspot.com/-E57WQWzXoqk/X_f8sGdsgUI/AAAAAAAABcY/79IGQQtcx0M29Cy_A8T8tqd3NVgGwue1gCLcBGAsYHQ/s613/Screenshot_11.png)

9. Lalu masukkan perintah **nano (nama file).conf** tambahkan ip address dan ubah html menjadi nama kalian, seperti gambar dibawah ini : 

![https://1.bp.blogspot.com/-MRG4JYpv90c/X_f8tFA8wWI/AAAAAAAABck/7oJ_h9kgHNE9qN8IrPDPDKan-4SJWCrFQCLcBGAsYHQ/s800/Screenshot_12.png](https://1.bp.blogspot.com/-MRG4JYpv90c/X_f8tFA8wWI/AAAAAAAABck/7oJ_h9kgHNE9qN8IrPDPDKan-4SJWCrFQCLcBGAsYHQ/s800/Screenshot_12.png)

10. Lalu masukkan perintah **cd /var/www** untuk masuk ke direktori /var/www

![https://1.bp.blogspot.com/-bMOb5iMkFNY/X_f8tDdQkNI/AAAAAAAABcs/9d-Se6TcbbooTfgJ3bzeWvoWrjvGzd0bACLcBGAsYHQ/s447/Screenshot_14.png](https://1.bp.blogspot.com/-bMOb5iMkFNY/X_f8tDdQkNI/AAAAAAAABcs/9d-Se6TcbbooTfgJ3bzeWvoWrjvGzd0bACLcBGAsYHQ/s447/Screenshot_14.png)

11. Kita ubah hak akses direktori /var/www menjadi 755 dengan menggunakan perintah **chmod -R 755 /var/www**

![https://1.bp.blogspot.com/-g_ZJRRcW8Fw/X_f8t3ULCbI/AAAAAAAABc0/CdBGcqKMnQM6alYsqbQon1xctxdQiGAcQCLcBGAsYHQ/s432/Screenshot_15.png](https://1.bp.blogspot.com/-g_ZJRRcW8Fw/X_f8t3ULCbI/AAAAAAAABc0/CdBGcqKMnQM6alYsqbQon1xctxdQiGAcQCLcBGAsYHQ/s432/Screenshot_15.png)

12. Lalu masukkan perintah **cd (nama file)** untuk masuk ke direktori

![https://1.bp.blogspot.com/-C8mzkO7G3_Y/X_f8twKEf7I/AAAAAAAABcw/iBkUUoZNnx49hvF4a91jB30ACAZbBdbGACLcBGAsYHQ/s276/Screenshot_16.png](https://1.bp.blogspot.com/-C8mzkO7G3_Y/X_f8twKEf7I/AAAAAAAABcw/iBkUUoZNnx49hvF4a91jB30ACAZbBdbGACLcBGAsYHQ/s276/Screenshot_16.png)

13. Lalu masukkan perintah **touch (nama file).txt** untuk membuat file kosong

![https://1.bp.blogspot.com/-hUEcmpX9AHM/X_f8u5b6k1I/AAAAAAAABc8/Gb2ayrnG-44aeU-4caK8V-unOkH2kRE-ACLcBGAsYHQ/s800/Screenshot_18.png](https://1.bp.blogspot.com/-hUEcmpX9AHM/X_f8u5b6k1I/AAAAAAAABc8/Gb2ayrnG-44aeU-4caK8V-unOkH2kRE-ACLcBGAsYHQ/s800/Screenshot_18.png)

14. Lalu masukkan perintah **nano (namafile).txt** untuk mengedit teks

![https://1.bp.blogspot.com/-Y7mpzncRKAg/X_f8vS09O3I/AAAAAAAABdA/gVTOvGtcjVQtHPW8xYkKnpmm78HgJezxACLcBGAsYHQ/s402/Screenshot_19.png](https://1.bp.blogspot.com/-Y7mpzncRKAg/X_f8vS09O3I/AAAAAAAABdA/gVTOvGtcjVQtHPW8xYkKnpmm78HgJezxACLcBGAsYHQ/s402/Screenshot_19.png)

15. Lalu masukkan perintah **cd ..** untuk keluar dari file

![https://1.bp.blogspot.com/-3YTnTKAKQCI/X_f8wOjaOVI/AAAAAAAABdI/YJq2smXuEbk7nhAhpK-BeeTowbD-4k9eQCLcBGAsYHQ/s301/Screenshot_20.png](https://1.bp.blogspot.com/-3YTnTKAKQCI/X_f8wOjaOVI/AAAAAAAABdI/YJq2smXuEbk7nhAhpK-BeeTowbD-4k9eQCLcBGAsYHQ/s301/Screenshot_20.png)

16. Lalu masukkan perintah **cd download** untuk masuk ke direktori

![https://1.bp.blogspot.com/-29xOKeJHa5U/X_f8wTzBETI/AAAAAAAABdM/N_4140olvpI59BOviTx5Iy-NZY_KponxACLcBGAsYHQ/s286/Screenshot_21.png](https://1.bp.blogspot.com/-29xOKeJHa5U/X_f8wTzBETI/AAAAAAAABdM/N_4140olvpI59BOviTx5Iy-NZY_KponxACLcBGAsYHQ/s286/Screenshot_21.png)

17. Lalu masukkan perintah **touch (nama file).txt** untuk membuat file kosong

![https://1.bp.blogspot.com/-29U427SMSAw/X_f8wi3d1tI/AAAAAAAABdQ/MWUFNDODPqMZExuVEvKBzTD_-bS79-gsQCLcBGAsYHQ/s400/Screenshot_22.png](https://1.bp.blogspot.com/-29U427SMSAw/X_f8wi3d1tI/AAAAAAAABdQ/MWUFNDODPqMZExuVEvKBzTD_-bS79-gsQCLcBGAsYHQ/s400/Screenshot_22.png)

18. Lalu masukkan perintah **nano (nama file).txt** untuk mengedit teks

![https://1.bp.blogspot.com/-99By6v2aCPw/X_f8wzuD_MI/AAAAAAAABdU/6Sd2P44gMT0ZNf4A-wLTtIjN_GsqQHG0ACLcBGAsYHQ/s801/Screenshot_23.png](https://1.bp.blogspot.com/-99By6v2aCPw/X_f8wzuD_MI/AAAAAAAABdU/6Sd2P44gMT0ZNf4A-wLTtIjN_GsqQHG0ACLcBGAsYHQ/s801/Screenshot_23.png)

19. Lalu masukkan perintah **cd /etc/apache2/** untuk masuk ke direktori /etc/apache2/ dan perintah **ls** untuk melihat file yang ada pada direktori

![https://1.bp.blogspot.com/-rUg_3Q_EnAw/X_f8xSCxrBI/AAAAAAAABdc/G1HSpCBU9AoHE4IoqvO3LS13yovWzmUzQCLcBGAsYHQ/s609/Screenshot_25.png](https://1.bp.blogspot.com/-rUg_3Q_EnAw/X_f8xSCxrBI/AAAAAAAABdc/G1HSpCBU9AoHE4IoqvO3LS13yovWzmUzQCLcBGAsYHQ/s609/Screenshot_25.png)

20. Lalu masuk ke perintah **nano ports.conf** untuk menambahkan virtual hostnya menjadi Listen 8001

![https://1.bp.blogspot.com/-auAz8Vjfpzg/X_f8xmJLG7I/AAAAAAAABdk/fdVLO1-yCZ4BVx48wofd7dRtPijapjAxQCLcBGAsYHQ/s801/Screenshot_27.png](https://1.bp.blogspot.com/-auAz8Vjfpzg/X_f8xmJLG7I/AAAAAAAABdk/fdVLO1-yCZ4BVx48wofd7dRtPijapjAxQCLcBGAsYHQ/s801/Screenshot_27.png)

21. Lalu masuk ke perintah **cd sites-available** untuk masuk ke direktori sites-available dan **ls -lah** untuk melihat file yang ada pada direktori

![https://1.bp.blogspot.com/-_EGA33kUp48/X_f8x2WnaWI/AAAAAAAABdo/Gx-MOVJNjyk1Lpnpd3SLTOgkKjgC67cxQCLcBGAsYHQ/s468/Screenshot_28.png](https://1.bp.blogspot.com/-_EGA33kUp48/X_f8x2WnaWI/AAAAAAAABdo/Gx-MOVJNjyk1Lpnpd3SLTOgkKjgC67cxQCLcBGAsYHQ/s468/Screenshot_28.png)

22. Lalu masukkan perintah **nano (nama file).conf** tambahkan ip address dan tambahkan 8001 dan ubah html menjadi nama kalian, seperti gambar dibawah ini : 

![https://1.bp.blogspot.com/-ExmvNKzCADI/X_f8x0mZdeI/AAAAAAAABds/CSiNexOFRCwcBYnP8W34ZMsgrSHZbSEZACLcBGAsYHQ/s494/Screenshot_29.png](https://1.bp.blogspot.com/-ExmvNKzCADI/X_f8x0mZdeI/AAAAAAAABds/CSiNexOFRCwcBYnP8W34ZMsgrSHZbSEZACLcBGAsYHQ/s494/Screenshot_29.png)
![https://1.bp.blogspot.com/-UCV917Cj4-k/X_f8yYmscAI/AAAAAAAABd0/Jin1ftKqpvIrai0_5NawMNzLIt5U7f2TgCLcBGAsYHQ/s500/Screenshot_30.png](https://1.bp.blogspot.com/-UCV917Cj4-k/X_f8yYmscAI/AAAAAAAABd0/Jin1ftKqpvIrai0_5NawMNzLIt5U7f2TgCLcBGAsYHQ/s500/Screenshot_30.png)

23. Lalu masukkan perintah **a2ensite (nama file).conf**  untuk mengaktifkan virtual host

![https://1.bp.blogspot.com/-rr6KDqNIPUM/X_f8yt2HnZI/AAAAAAAABd4/Rpm4yP5sF1ECaV1tbOuQTKPQpDGvb2SBACLcBGAsYHQ/s524/Screenshot_31.png](https://1.bp.blogspot.com/-rr6KDqNIPUM/X_f8yt2HnZI/AAAAAAAABd4/Rpm4yP5sF1ECaV1tbOuQTKPQpDGvb2SBACLcBGAsYHQ/s524/Screenshot_31.png)

                                               Lalu aktifkan dengan perintah systemctl reload apache2

![https://1.bp.blogspot.com/-jsTwndIVh20/YAE96FIKyKI/AAAAAAAABow/fleDP44HeGcpAOTdlVLPbGrC8gnqVEjsgCLcBGAsYHQ/s535/Screenshot_23.png](https://1.bp.blogspot.com/-jsTwndIVh20/YAE96FIKyKI/AAAAAAAABow/fleDP44HeGcpAOTdlVLPbGrC8gnqVEjsgCLcBGAsYHQ/s535/Screenshot_23.png)

24. Kemudian bukalah browser dan masukkan ip nya, lalu masuk ke file yang sudah dibuat

![https://1.bp.blogspot.com/-f3Moe7Mi1LY/X_f8y1WTHdI/AAAAAAAABd8/TyEui_g90V42tmr54e4u9eqWBW7IdZbGgCLcBGAsYHQ/s1365/Screenshot_32.png](https://1.bp.blogspot.com/-f3Moe7Mi1LY/X_f8y1WTHdI/AAAAAAAABd8/TyEui_g90V42tmr54e4u9eqWBW7IdZbGgCLcBGAsYHQ/s1365/Screenshot_32.png)
   
                                                      Dan seperti ini tampilannya

![https://1.bp.blogspot.com/-1wwjThH7j90/X_f8zJ38P8I/AAAAAAAABeA/8UKcxKSAynIloVKsyOHNuqiItDBTDfaqACLcBGAsYHQ/s597/Screenshot_33.png](https://1.bp.blogspot.com/-1wwjThH7j90/X_f8zJ38P8I/AAAAAAAABeA/8UKcxKSAynIloVKsyOHNuqiItDBTDfaqACLcBGAsYHQ/s597/Screenshot_33.png)

25. Lalu tambahkan tab pada browser dan masukkan kembali ipnya dan tambahkan host 8001, lalu masuk ke file yang sudah dibuat

![https://1.bp.blogspot.com/-rk8xdni6QQ0/X_f8z0u_pbI/AAAAAAAABeM/7pHW7t-PSTQLrIIluCqjRz-vH0Jm1JEkwCLcBGAsYHQ/s1364/Screenshot_36.png](https://1.bp.blogspot.com/-rk8xdni6QQ0/X_f8z0u_pbI/AAAAAAAABeM/7pHW7t-PSTQLrIIluCqjRz-vH0Jm1JEkwCLcBGAsYHQ/s1364/Screenshot_36.png)

                                                      Dan seperti ini tampilannya

![https://1.bp.blogspot.com/-gx8yVZ2-0b4/X_f8z5h7TII/AAAAAAAABeQ/ou2IFR9JtOwdM07viQTl2oYdQrK7mSpmACLcBGAsYHQ/s462/Screenshot_37.png](https://1.bp.blogspot.com/-gx8yVZ2-0b4/X_f8z5h7TII/AAAAAAAABeQ/ou2IFR9JtOwdM07viQTl2oYdQrK7mSpmACLcBGAsYHQ/s462/Screenshot_37.png)