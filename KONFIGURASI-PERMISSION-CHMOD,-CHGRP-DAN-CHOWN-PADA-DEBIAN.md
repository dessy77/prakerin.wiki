Assalammualaikum warrahmatullahi wabarakatuh

𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan langkah-langkah konfigurasi permission pada debian 

Apa si gunanya permission? Disini lah perlunya hak akses atau permission, dimana permission akan mengatur setiap folder dan file yang ada untuk menjaga file tersebut hanya boleh diakses oleh user yang bersangkutan atau user yang diijinkan.

Jadi didalam Linux kita akan menemukan 3 jenis atau kelas yang berbeda yaitu :
* Owner: User yang membuat atau memiliki file/direktori tersebut.
* Group Owner: Semua user yang masuk dalam group sama dengan owner
* Others: Semua user selain Owner dan Group Owner
Setiap file dan folder di berikan permission yang berbeda terhadap ketiga kelas diatas.

Perintah atau Permission yang diberikan Linux terhadap user meliputi :
* R / Read: Kemampuan agar user bisa melihat isi dari file tersebut
* W / Write: Kemampuan agar user dapat menulis atau mengubah file tersebut
* X / Execute: Kemampuan agar user bisa menjalankan file tersebut
Misalnya untuk Owner mendapat akses “R,W,X”, sedangkan untuk Group mendapat akses “R,X”, dan terakhir untuk Others hanya mendapat akses “R”.
Artinya Owner bisa melihat file, mengubah file, dan menjalankan file tersebut. Lain halnya dengan Group yang hanya bisa Melihat dan Menjalankan File tersebut. Atau Other yang hanya bisa melihat saja tanpa bisa melakukan apapun.

**CHMOD**
Chmod adalah perintah yang digunakan untuk merubah hak akses atau permission dari suatu file atau folder.

Berikut langkah-langkah konfigurasinya :

1. Buatlah sebuah directory dengan perintah **mkdir(namafile)** dan lihat lah daftar direktorinya dengan perintah **ls -lah**

![https://1.bp.blogspot.com/-ff1J_Av_quM/YBIJR9uj7HI/AAAAAAAAB2M/ZsedrtXeCcQ4rf2PmlZff0KPDGEZTd1ggCLcBGAsYHQ/s527/Screenshot_%2B1%2Byang%2Bbener.png](https://1.bp.blogspot.com/-ff1J_Av_quM/YBIJR9uj7HI/AAAAAAAAB2M/ZsedrtXeCcQ4rf2PmlZff0KPDGEZTd1ggCLcBGAsYHQ/s527/Screenshot_%2B1%2Byang%2Bbener.png)

2. Masuk ke directori yang sudah dibuat dengan perintah **cd (namafile)** dan buat lah file baru dengan perintah **touch (namafile).txt**

![https://1.bp.blogspot.com/-Hn_zgjOhZkQ/YBIH5Orio_I/AAAAAAAAByY/D0eWV3TLYm832uK3Frgc6kFIjc_uoHkgQCLcBGAsYHQ/s373/Screenshot_2%2Byang%2Bbener.png](https://1.bp.blogspot.com/-Hn_zgjOhZkQ/YBIH5Orio_I/AAAAAAAAByY/D0eWV3TLYm832uK3Frgc6kFIjc_uoHkgQCLcBGAsYHQ/s373/Screenshot_2%2Byang%2Bbener.png)

3. Gunakan user kedua dengan perintah **su (user)** dan masuk ke directory yang sudah di buat

![https://1.bp.blogspot.com/-SugqEd8huxk/YBIH9Lh_hXI/AAAAAAAABzM/mL13MLlnhNIIWth7jYPnVs626h4O1EJcQCLcBGAsYHQ/s331/Screenshot_3%2Byang%2Bbener.png](https://1.bp.blogspot.com/-SugqEd8huxk/YBIH9Lh_hXI/AAAAAAAABzM/mL13MLlnhNIIWth7jYPnVs626h4O1EJcQCLcBGAsYHQ/s331/Screenshot_3%2Byang%2Bbener.png)

4. Buatlah sebuah file baru dengan perintah **touch (namafile).txt**

bisa dilihat permission denied karena permission untuk other hanya read dan excute

![https://1.bp.blogspot.com/-ovXEMm2IboU/YBIIBLGWnwI/AAAAAAAABz4/aZ8SsOFhK3cpgZ7YVXS1ZTIZd3f6JlIYQCLcBGAsYHQ/s486/Screenshot_4%2Byang%2Bbener.png](https://1.bp.blogspot.com/-ovXEMm2IboU/YBIIBLGWnwI/AAAAAAAABz4/aZ8SsOFhK3cpgZ7YVXS1ZTIZd3f6JlIYQCLcBGAsYHQ/s486/Screenshot_4%2Byang%2Bbener.png)


5. Gunakan lagi user pertama dengan perintah **su (user)** dan **cd..** untuk keluar directory 

![https://1.bp.blogspot.com/-gFgDRt6nqNI/YBIIFgxvKPI/AAAAAAAAB0s/-BCwGftPTs41mi3Rl7LUPIEPyqNIY3SZACLcBGAsYHQ/s398/Screenshot_5%2Byang%2Bbener.png](https://1.bp.blogspot.com/-gFgDRt6nqNI/YBIIFgxvKPI/AAAAAAAAB0s/-BCwGftPTs41mi3Rl7LUPIEPyqNIY3SZACLcBGAsYHQ/s398/Screenshot_5%2Byang%2Bbener.png)

lalu kita masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-t3f75ba6UDw/YBIH0g6NaCI/AAAAAAAABxw/clVFa_fIPzMauYGZB8G-Ef1PjQznEoGogCLcBGAsYHQ/s539/Screenshot_10.png](https://1.bp.blogspot.com/-t3f75ba6UDw/YBIH0g6NaCI/AAAAAAAABxw/clVFa_fIPzMauYGZB8G-Ef1PjQznEoGogCLcBGAsYHQ/s539/Screenshot_10.png)

Lalu kita coba berikan permission menggunakan metode numbering

**METODE NUMBERING**
* Untuk Owner : r w - (read & write)
* Untuk Group : r - - (read)
* Untuk Others : r - -(read)
Permission dalam linux bisa digambarkan notasi abjad R,W,X dan bisa digambarkan juga dengan Angka :
0 = no permission
1 = — x = execute
2 = -w- = write
3 = -wx = write & execute
4 = r — = read
5 = r-x = read & execute
6 = rw- = read & write
7 = rwx = read, write & execute
Dasar dari Notasi angka diatas adalah berikut agar lebih mudah dihafal :
r (read) — 4
w (write) — 2
x (execute) — 1
artinya semisal anda ingin menggunakan hak akses r,w,x maka tinggal tambahkan saja 4+2+1 = 7
sedangkan misalnya anda ingin akses r,w maka tinggal tambahkan juga 4+2 = 6
Setelah mengetahui dasar diatas, mari kita coba mengubah file tadi untuk merubah permission write untuk other

di gambar diatas bisa kalian lihat, sebelum di ubah file tersebut memiliki permission drwxr-xr-x lalu akan diubah menjadi drwxr-xrwx
Penjelasanya adalah sebagai berikut, 757 merupakan pecahan dari :
1+2+4=7 jika diterjemahkan rwx untuk Owner
1+0+4=5 jika diterjemahkan r-x untuk Group 
1+2+4=7 jika diterjemahkan rwx untuk Others
Oleh karena itu kita tulis chmod 757

masukkan perintah **chmod -R 757 (namafile)** untuk merubah permission write untuk other dan masukkan perintah **ls -lah** untuk melihat daftar direktori, maka akan berubah menjadi drwxr-xrwx

![https://1.bp.blogspot.com/-zTRCkbdv-Ig/YBIH2HityTI/AAAAAAAABx8/EvNBE1JuaQEmCDkOyaYkfcVNswMk5lmrACLcBGAsYHQ/s539/Screenshot_12.png](https://1.bp.blogspot.com/-zTRCkbdv-Ig/YBIH2HityTI/AAAAAAAABx8/EvNBE1JuaQEmCDkOyaYkfcVNswMk5lmrACLcBGAsYHQ/s539/Screenshot_12.png)

6. Gunakan user kedua dengan perintah **su (namafile)**, dan masukkan perintah **cd (namafile)** untuk masuk ke directory 

![https://1.bp.blogspot.com/-YGnrZChChbM/YBIH2GXJwrI/AAAAAAAAByA/XZZG0xiCtOYOR8lrfq6-zCm_nGgsO3THQCLcBGAsYHQ/s342/Screenshot_13.png](https://1.bp.blogspot.com/-YGnrZChChbM/YBIH2GXJwrI/AAAAAAAAByA/XZZG0xiCtOYOR8lrfq6-zCm_nGgsO3THQCLcBGAsYHQ/s342/Screenshot_13.png)

lalu masukkan perintah **touch (namafile).txt** untuk membuat file, masukkan perintah **ls -lah** untuk melihat daftar direktori,dan bisa dilihat file sudah bisa dibuat itu dikarenakan kita sudah memberikan permission write untuk other

![https://1.bp.blogspot.com/-jqpNICZMMOo/YBIH3dkMDuI/AAAAAAAAByE/ysCAWwROm3wvYOHqjYrWzKLVpz2vCtmmgCLcBGAsYHQ/s508/Screenshot_14.png](https://1.bp.blogspot.com/-jqpNICZMMOo/YBIH3dkMDuI/AAAAAAAAByE/ysCAWwROm3wvYOHqjYrWzKLVpz2vCtmmgCLcBGAsYHQ/s508/Screenshot_14.png)

7. Selanjutnya ubah file yang di buat oleh user pertama, kita masukkan perintah **ls -lah** untuk melihat daftar direktorinya

![https://1.bp.blogspot.com/-5__nL4-a1Fk/YBIH3lKizTI/AAAAAAAAByM/FJGtJe0oxk4CLiE0oIbiG1EwhfeTnoxuwCLcBGAsYHQ/s504/Screenshot_15.png](https://1.bp.blogspot.com/-5__nL4-a1Fk/YBIH3lKizTI/AAAAAAAAByM/FJGtJe0oxk4CLiE0oIbiG1EwhfeTnoxuwCLcBGAsYHQ/s504/Screenshot_15.png)

lalu kita masukkan perintah **nano (namafile).txt** untuk mengedit teksnya, dan bisa dilihat bahwa filenya unwritable
![https://1.bp.blogspot.com/-pv9S90yJsz8/YBIH6362w-I/AAAAAAAABys/boiMNvBLAv8D7XW3Num-7CZIPgMrX8GNACLcBGAsYHQ/s935/Screenshot_22.png](https://1.bp.blogspot.com/-pv9S90yJsz8/YBIH6362w-I/AAAAAAAABys/boiMNvBLAv8D7XW3Num-7CZIPgMrX8GNACLcBGAsYHQ/s935/Screenshot_22.png)

lalu kita coba masukkan teksnya

![https://1.bp.blogspot.com/-perYuz86KqE/YBIH7HA6vqI/AAAAAAAAByw/113DZQblmg8cLeS2pnhCQWrjrIHEe97GgCLcBGAsYHQ/s833/Screenshot_23.png](https://1.bp.blogspot.com/-perYuz86KqE/YBIH7HA6vqI/AAAAAAAAByw/113DZQblmg8cLeS2pnhCQWrjrIHEe97GgCLcBGAsYHQ/s833/Screenshot_23.png)

lalu kita save dengan cara ctrl+x lalu pilih y dan enter

![https://1.bp.blogspot.com/-ykpoLuLPKFs/YBIH7LPjNaI/AAAAAAAABy0/-IliBErmfg8Y1YSvkoXsDma6aFkbDCTZQCLcBGAsYHQ/s588/Screenshot_24.png](https://1.bp.blogspot.com/-ykpoLuLPKFs/YBIH7LPjNaI/AAAAAAAABy0/-IliBErmfg8Y1YSvkoXsDma6aFkbDCTZQCLcBGAsYHQ/s588/Screenshot_24.png)

dan bisa dilihat terdapat permission denied itu dikarenakan user dua tidak memiliki access write pada file yang di buat user pertama

![https://1.bp.blogspot.com/-WJoHp92uYqI/YBIH7x5zFFI/AAAAAAAABy4/rERcf18Gf5Ud8SF4ZetUI5jwbXjJsalaACLcBGAsYHQ/s1074/Screenshot_25.png](https://1.bp.blogspot.com/-WJoHp92uYqI/YBIH7x5zFFI/AAAAAAAABy4/rERcf18Gf5Ud8SF4ZetUI5jwbXjJsalaACLcBGAsYHQ/s1074/Screenshot_25.png)

8. Masukkan user pertama dengan perintah **su (user)** 

![https://1.bp.blogspot.com/-1URG5CVnGMc/YBIH8NMK1fI/AAAAAAAABy8/Mw9fcZjxmjQjaibJ2wDBXQSzLx6UaH-HgCLcBGAsYHQ/s300/Screenshot_26.png](https://1.bp.blogspot.com/-1URG5CVnGMc/YBIH8NMK1fI/AAAAAAAABy8/Mw9fcZjxmjQjaibJ2wDBXQSzLx6UaH-HgCLcBGAsYHQ/s300/Screenshot_26.png)

lalu kita masukkan perintah **ls -lah** untuk melihat daftar direktorinya 

![https://1.bp.blogspot.com/-7jM78M0qm7c/YBIH87w-GxI/AAAAAAAABzE/0wIA7pqCYAkX_rVljWpd2DIpY0NE9T5OgCLcBGAsYHQ/s522/Screenshot_29.png](https://1.bp.blogspot.com/-7jM78M0qm7c/YBIH87w-GxI/AAAAAAAABzE/0wIA7pqCYAkX_rVljWpd2DIpY0NE9T5OgCLcBGAsYHQ/s522/Screenshot_29.png)

Lalu kita coba berikan permission menggunakan metode symbol

**METODE SYMBOL**

Symbol untuk operation 
(+) : Untuk menambahkan permission 
(-) : Untuk mengurangi permission 
(=) : Untuk menambah permission dan menimpa permission yang sebelumnya

Symbol untuk tingkatan 
(u) : Owner dari file 
(g) : Users yang merupakan anggota grup 
(o) : Semua pengguna lain 
(a) : Semua user, (owner,grup dan other)

Contoh:

* chmod g+w filename untuk menambah permission write pada grup
* chmod g-wx filename untuk mengurangi permission write pada grup dan hapus izin eksekusi
* chmod o+w filename untuk menambah permission write pada semua pengguna lain
* chmod o-rwx foldername untuk mengurangi permission read, write, dan execute pada semua pengguna lain

Lalu kita masukkan perintah **chmod o+w (namafile).txt** untuk menambah permission write pada semua pengguna lain (other) dan masukkan perintah **ls -lah** untuk melihat daftar direktorinya

![https://1.bp.blogspot.com/-V-dJqoQ9ykQ/YBIH-TxM8TI/AAAAAAAABzU/pTge62nKNqw4yxnPJ4gAKvxZpS57GJecQCLcBGAsYHQ/s518/Screenshot_30.png](https://1.bp.blogspot.com/-V-dJqoQ9ykQ/YBIH-TxM8TI/AAAAAAAABzU/pTge62nKNqw4yxnPJ4gAKvxZpS57GJecQCLcBGAsYHQ/s518/Screenshot_30.png)


9. Masuk ke user kedua dengan perintah **su (user)** 

![https://1.bp.blogspot.com/-lV8yrMbGPio/YBIWVEsjuZI/AAAAAAAAB2g/6tkD90ivAMA2vQH5ARA_mflYOCfCdNyOwCLcBGAsYHQ/s214/Screenshot_59.png](https://1.bp.blogspot.com/-lV8yrMbGPio/YBIWVEsjuZI/AAAAAAAAB2g/6tkD90ivAMA2vQH5ARA_mflYOCfCdNyOwCLcBGAsYHQ/s214/Screenshot_59.png)

lalu masukkan perintah **nano (namafile).txt** 

![https://1.bp.blogspot.com/-xGrCy44exbo/YBIH-lHS60I/AAAAAAAABzc/liEAm__9aeE5AYWP1q8y_I4volTTkNqQwCLcBGAsYHQ/s851/Screenshot_32.png](https://1.bp.blogspot.com/-xGrCy44exbo/YBIH-lHS60I/AAAAAAAABzc/liEAm__9aeE5AYWP1q8y_I4volTTkNqQwCLcBGAsYHQ/s851/Screenshot_32.png)

lalu kita coba ubah file dengan memasukkan teks

![https://1.bp.blogspot.com/-CSpiGC26dM8/YBIH_DfrHiI/AAAAAAAABzg/6wEe5N3XftcSdpksU0yvw9EP_9t81VBaQCLcBGAsYHQ/s804/Screenshot_33.png](https://1.bp.blogspot.com/-CSpiGC26dM8/YBIH_DfrHiI/AAAAAAAABzg/6wEe5N3XftcSdpksU0yvw9EP_9t81VBaQCLcBGAsYHQ/s804/Screenshot_33.png)
 
dan kita save dengan cara ctrl+x pilih y lalu enter

![https://1.bp.blogspot.com/-eH7k63ANtB0/YBIH_AUNj0I/AAAAAAAABzk/Bnmp8izI57khOv8K99MRgFShiFsBHRmaACLcBGAsYHQ/s631/Screenshot_34.png](https://1.bp.blogspot.com/-eH7k63ANtB0/YBIH_AUNj0I/AAAAAAAABzk/Bnmp8izI57khOv8K99MRgFShiFsBHRmaACLcBGAsYHQ/s631/Screenshot_34.png)


lalu kita lakukan pengecekan dengan perintah **cat (namafile).txt** maka teks akan berubah

![https://1.bp.blogspot.com/--VbBdbl6pYc/YBIH_uRHe2I/AAAAAAAABzo/ct3h0S0kzUwf9SPaRPddCWyuwGlitmhnQCLcBGAsYHQ/s358/Screenshot_35.png](https://1.bp.blogspot.com/--VbBdbl6pYc/YBIH_uRHe2I/AAAAAAAABzo/ct3h0S0kzUwf9SPaRPddCWyuwGlitmhnQCLcBGAsYHQ/s358/Screenshot_35.png)

**CHGRP**

CHGRP merupakan perintah untuk mengubah kepemilikan grup file

1. Buatlah suatu directory dengan perintah **mkdir(namafile)** dan lihat lah daftar direktorinya dengan perintah **ls -lah**

![https://1.bp.blogspot.com/-qhhTVazQlYw/YBIH_5VMueI/AAAAAAAABzs/fSVbFVaXM2sa2yFysDEPbNLizOW5h4tGwCLcBGAsYHQ/s528/Screenshot_36.png](https://1.bp.blogspot.com/-qhhTVazQlYw/YBIH_5VMueI/AAAAAAAABzs/fSVbFVaXM2sa2yFysDEPbNLizOW5h4tGwCLcBGAsYHQ/s528/Screenshot_36.png)

2. Lalu buatlah sebuah grup dengan perintah **addgroup (namafile)**

![https://1.bp.blogspot.com/-_PXyZe2ZkeI/YBIH_7XlUwI/AAAAAAAABzw/5kS_ZMFRQD09tVyzv1GxWB8NBG7Whxj_ACLcBGAsYHQ/s385/Screenshot_37.png](https://1.bp.blogspot.com/-_PXyZe2ZkeI/YBIH_7XlUwI/AAAAAAAABzw/5kS_ZMFRQD09tVyzv1GxWB8NBG7Whxj_ACLcBGAsYHQ/s385/Screenshot_37.png)

3. Buat lah sebuah user untuk di masukan kedalam group dengan memasukkan perintah **adduser (user)** lalu masukkan password lalu enter dan pilih y  serta cek lah apakah ada user tersebut di dalam grup

![https://1.bp.blogspot.com/-FkCGg9C0_bo/YBIIASFCkvI/AAAAAAAABz0/MqbImU4umy0X9k8v99dfVmoofVb1Sa_vACLcBGAsYHQ/s485/Screenshot_38.png](https://1.bp.blogspot.com/-FkCGg9C0_bo/YBIIASFCkvI/AAAAAAAABz0/MqbImU4umy0X9k8v99dfVmoofVb1Sa_vACLcBGAsYHQ/s485/Screenshot_38.png)

![https://1.bp.blogspot.com/-Cz_WJq-Cfd8/YBIIBPPcBbI/AAAAAAAABz8/8TFBaMrv6BcOeeWjCWbPdjGicAlv5LahQCLcBGAsYHQ/s502/Screenshot_39.png](https://1.bp.blogspot.com/-Cz_WJq-Cfd8/YBIIBPPcBbI/AAAAAAAABz8/8TFBaMrv6BcOeeWjCWbPdjGicAlv5LahQCLcBGAsYHQ/s502/Screenshot_39.png)

dan masukkan user ke grup menggunakan perintah **usermod -a -G (namafile) (user)**

![https://1.bp.blogspot.com/-thlR1vMzKhM/YBJRbftjbGI/AAAAAAAAB2s/0qpaqBbHIB8LJBDFHHfQmz6ER4jgJgdLgCLcBGAsYHQ/s488/Screenshot_60.png](https://1.bp.blogspot.com/-thlR1vMzKhM/YBJRbftjbGI/AAAAAAAAB2s/0qpaqBbHIB8LJBDFHHfQmz6ER4jgJgdLgCLcBGAsYHQ/s488/Screenshot_60.png)

lalu kita cek apakah ada user tersebut di dalam grup dengan perintah **cat /etc/group**

![https://1.bp.blogspot.com/-2PIbusT04P8/YBIICj55erI/AAAAAAAAB0E/hikd3xmPXEAOaEhI_5d5za3eZkgHazPtwCLcBGAsYHQ/s711/Screenshot_40.png](https://1.bp.blogspot.com/-2PIbusT04P8/YBIICj55erI/AAAAAAAAB0E/hikd3xmPXEAOaEhI_5d5za3eZkgHazPtwCLcBGAsYHQ/s711/Screenshot_40.png)

4. Masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-_UMFMwFxJAQ/YBIIC3IDg1I/AAAAAAAAB0I/91p38BC_ukcTVedfnL1ZjfP92awjMdsCQCLcBGAsYHQ/s521/Screenshot_41.png](https://1.bp.blogspot.com/-_UMFMwFxJAQ/YBIIC3IDg1I/AAAAAAAAB0I/91p38BC_ukcTVedfnL1ZjfP92awjMdsCQCLcBGAsYHQ/s521/Screenshot_41.png)

lalu kita ubah kepemilikan grup directori dengan perintah **chgrp (namafile) (namafile)** dan masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-MjSwrVS29RQ/YBIICzTkc3I/AAAAAAAAB0M/D-l7V92ibkcrXRi-ovLx1PrIIX1fLwrKwCLcBGAsYHQ/s546/Screenshot_42.png](https://1.bp.blogspot.com/-MjSwrVS29RQ/YBIICzTkc3I/AAAAAAAAB0M/D-l7V92ibkcrXRi-ovLx1PrIIX1fLwrKwCLcBGAsYHQ/s546/Screenshot_42.png)

5. Pindahlah ke user yang sudah di buat dengan perintah **su (user)** setelah itu masuk ke directory yang sudah di buat dengan perintah **cd (namafile)**

![https://1.bp.blogspot.com/-ZjdZKnoqIiQ/YBIIDTzSS2I/AAAAAAAAB0Q/OyArXB9UpuklboaGtReN2xeOBk1bXprbwCLcBGAsYHQ/s346/Screenshot_43.png](https://1.bp.blogspot.com/-ZjdZKnoqIiQ/YBIIDTzSS2I/AAAAAAAAB0Q/OyArXB9UpuklboaGtReN2xeOBk1bXprbwCLcBGAsYHQ/s346/Screenshot_43.png)

buatlah sebuah file baru dengan perintah **touch (namafile).txt**
bisa dilihat permission denied ini dikarenakan kita belum memberikan permission untuk grup

![https://1.bp.blogspot.com/-FNKOPnpfPHQ/YBIIENqoJeI/AAAAAAAAB0Y/mNvudZCwNZcHLNazhjirA2I7NYDRv9g9ACLcBGAsYHQ/s473/Screenshot_44.png](https://1.bp.blogspot.com/-FNKOPnpfPHQ/YBIIENqoJeI/AAAAAAAAB0Y/mNvudZCwNZcHLNazhjirA2I7NYDRv9g9ACLcBGAsYHQ/s473/Screenshot_44.png)

6. Ganti lagi user nya menjadi user pemilik directory dengan perintah **su** 

![https://1.bp.blogspot.com/-PohmOCLyFec/YBIIEDl3ELI/AAAAAAAAB0U/NqTAkfyKAP8DkkvNlsIVt3kqMZCRsr0xQCLcBGAsYHQ/s330/Screenshot_45.png](https://1.bp.blogspot.com/-PohmOCLyFec/YBIIEDl3ELI/AAAAAAAAB0U/NqTAkfyKAP8DkkvNlsIVt3kqMZCRsr0xQCLcBGAsYHQ/s330/Screenshot_45.png)

lalu masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-xbfUU8ewlXc/YBIIE7ZWvAI/AAAAAAAAB0g/wJH4g2oVyaICaZUFXBOIsuvnOkLYlldwwCLcBGAsYHQ/s545/Screenshot_47.png](https://1.bp.blogspot.com/-xbfUU8ewlXc/YBIIE7ZWvAI/AAAAAAAAB0g/wJH4g2oVyaICaZUFXBOIsuvnOkLYlldwwCLcBGAsYHQ/s545/Screenshot_47.png)

masukkan perintah **chmod g+w (namafile)** untuk menambah permission write pada grup dan masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-YeLcgPgj2rw/YBIIFCEbFXI/AAAAAAAAB0k/siav8OlOSnUbSpCpKdg8hj0ct6ZfqpHzwCLcBGAsYHQ/s528/Screenshot_48.png](https://1.bp.blogspot.com/-YeLcgPgj2rw/YBIIFCEbFXI/AAAAAAAAB0k/siav8OlOSnUbSpCpKdg8hj0ct6ZfqpHzwCLcBGAsYHQ/s528/Screenshot_48.png)

7. Masukkan lagi user yang ada digrup dengan perintah **su (user)** dan masuk ke directori yang sudah dibuat dengan perintah **cd (namafile)** 

![https://1.bp.blogspot.com/-32KOrTWP_Fo/YBIIFXESxKI/AAAAAAAAB0o/UKBwSpfP6t87pTj2ZJuzEHTcPvUSjL4VgCLcBGAsYHQ/s326/Screenshot_49.png](https://1.bp.blogspot.com/-32KOrTWP_Fo/YBIIFXESxKI/AAAAAAAAB0o/UKBwSpfP6t87pTj2ZJuzEHTcPvUSjL4VgCLcBGAsYHQ/s326/Screenshot_49.png)

lalu cobalah untuk membuat file dengan perintah **touch (namafile).txt** masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-Sal8os-Ubek/YBIIGnsLo5I/AAAAAAAAB00/VfpE-aLWXQ8BU8VJ_e0eUD6Stk9bpwQkACLcBGAsYHQ/s531/Screenshot_50.png](https://1.bp.blogspot.com/-Sal8os-Ubek/YBIIGnsLo5I/AAAAAAAAB00/VfpE-aLWXQ8BU8VJ_e0eUD6Stk9bpwQkACLcBGAsYHQ/s531/Screenshot_50.png)

lalu masukkan perintah **su (user)** untuk masuk ke user yang kedua lalu buat file dengan perintah **touch (namafile).txt** masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-2eA959A7GeU/YBIIGyF45JI/AAAAAAAAB04/EfxgJSLWNps1j4Y7j6XNjvqLtCSomN93QCLcBGAsYHQ/s552/Screenshot_51.png](https://1.bp.blogspot.com/-2eA959A7GeU/YBIIGyF45JI/AAAAAAAAB04/EfxgJSLWNps1j4Y7j6XNjvqLtCSomN93QCLcBGAsYHQ/s552/Screenshot_51.png)

8. Lalu kita coba buat file dengan user lain yang tidak termasuk ke dalam grup dengan perintah **su (userlain)** lalu buat filenya dengan perintah **touch (namafile).txt**

bisa dilihat permission denied itu di karena kan permission tidak diizinkan

![https://1.bp.blogspot.com/-qoeokNcsU5M/YBIIHKVx1QI/AAAAAAAAB08/hZwWHeMo4GgLhoMsGbtCQ-N2304kvH3ywCLcBGAsYHQ/s455/Screenshot_52.png](https://1.bp.blogspot.com/-qoeokNcsU5M/YBIIHKVx1QI/AAAAAAAAB08/hZwWHeMo4GgLhoMsGbtCQ-N2304kvH3ywCLcBGAsYHQ/s455/Screenshot_52.png)

**CHOWN** 

Chown merupakan perintah untuk mengubah kepemilikan dari directory

1. Gunakan user yang bukan pemilik dari suatu folder dengan perintah **su (user)** dan masukkan perintah **cd ..** untuk keluar directory

![https://1.bp.blogspot.com/-JeqUBMHae6c/YBIIHfojnYI/AAAAAAAAB1A/a74T8ltiThIyXgP5HV8HNhVL_Pw77-RkwCLcBGAsYHQ/s383/Screenshot_53.png](https://1.bp.blogspot.com/-JeqUBMHae6c/YBIIHfojnYI/AAAAAAAAB1A/a74T8ltiThIyXgP5HV8HNhVL_Pw77-RkwCLcBGAsYHQ/s383/Screenshot_53.png)

lalu kita masukkan perintah **ls -lah** untuk melihat daftar direktori, dan bisa dilihat kepemilikannya root

![https://1.bp.blogspot.com/-HpHrLHsPiDo/YBIIIjLwECI/AAAAAAAAB1I/LqFn7UvXgmk3mOqtHUNFbiajAndm5wqvwCLcBGAsYHQ/s535/Screenshot_54.png](https://1.bp.blogspot.com/-HpHrLHsPiDo/YBIIIjLwECI/AAAAAAAAB1I/LqFn7UvXgmk3mOqtHUNFbiajAndm5wqvwCLcBGAsYHQ/s535/Screenshot_54.png)

2. Lalu kita ubah kepemilikan nya menjadi chown dengan perintah **chmod 755 (namafile)**

bisa dilihat permission chown tidak bisa dilakukan itu dikarena kan user yang saya gunakan bukan user pemilik dari directory tersebut

![https://1.bp.blogspot.com/-2oDO8SaYcTE/YBIIIdPJJ1I/AAAAAAAAB1E/IWPor5T4oP4HINVfFPnYueH1A8qMuwHlwCLcBGAsYHQ/s614/Screenshot_55.png](https://1.bp.blogspot.com/-2oDO8SaYcTE/YBIIIdPJJ1I/AAAAAAAAB1E/IWPor5T4oP4HINVfFPnYueH1A8qMuwHlwCLcBGAsYHQ/s614/Screenshot_55.png)

3. Gunakan user yang memiliki kepemilikan directory dengan perintah **su** lalu ubah kepemilikan nya menjadi user yang di inginkan dengan perintah **chown (user) (namafile)** dan masukkan perintah **ls -lah** untuk melihat daftar direktori

bisa dilihat kepemilikan nya sudah di ubah

![https://1.bp.blogspot.com/-yDP_krtysqc/YBIII4_MLwI/AAAAAAAAB1M/lA2iWK3q3eYjVi3G4-_nA1emU9v3tzqwQCLcBGAsYHQ/s528/Screenshot_56.png](https://1.bp.blogspot.com/-yDP_krtysqc/YBIII4_MLwI/AAAAAAAAB1M/lA2iWK3q3eYjVi3G4-_nA1emU9v3tzqwQCLcBGAsYHQ/s528/Screenshot_56.png)

4. Selanjutnya tes menggunakan user yang tadi kepimilikan nya di ubah dengan perintah **su (user)** dan masukkan perintah **ls -lah** untuk melihat daftar direktori

![https://1.bp.blogspot.com/-vUO-QVZ8qfw/YBIIJquLg_I/AAAAAAAAB1Q/ZlADeWoeAagm8ztHA8rHl61w-63eA5tTQCLcBGAsYHQ/s533/Screenshot_57.png](https://1.bp.blogspot.com/-vUO-QVZ8qfw/YBIIJquLg_I/AAAAAAAAB1Q/ZlADeWoeAagm8ztHA8rHl61w-63eA5tTQCLcBGAsYHQ/s533/Screenshot_57.png)

lalu lakukan perintah **chmod 755 (namafile)** dan masukkan perintah **ls -lah** untuk melihat daftar direktori

bisa dilihat kepemilikan nya sudah berubah dan sudah bisa melakukan chmod terhadap directory

![https://1.bp.blogspot.com/-mGUjM1O3-DY/YBIIJqCzpvI/AAAAAAAAB1U/dcAMA4c0rhAb5i-OSI9IvpLBcEC5aRu6QCLcBGAsYHQ/s530/Screenshot_58.png](https://1.bp.blogspot.com/-mGUjM1O3-DY/YBIIJqCzpvI/AAAAAAAAB1U/dcAMA4c0rhAb5i-OSI9IvpLBcEC5aRu6QCLcBGAsYHQ/s530/Screenshot_58.png)
