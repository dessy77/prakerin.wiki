Assalammualaikum warrahmatullahi wabarakatuh

𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan Konfigurasi SFTP pada Debian 9.5 

Apakah anda tau apa itu SFTP?

SFTP (Secure File Transfer Protocol), SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.

Tujuan SFTP adalah untuk Mengamankan proses transfer dan copy file dengan menggunakkan fitur yang ada pada ssh, baik secara enkripsi,kompersi dan public key.

Langkah - langkah :

1. Login terlebih dahulu pada debian dengan perintah **su**

![https://1.bp.blogspot.com/-1dD_rNuDZtc/YBUE6yNKQ5I/AAAAAAAAB5Y/yG2XQ6No5pkV0pyl0PGti1uZuD7DuUbEgCLcBGAsYHQ/s674/Screenshot_11.png](https://1.bp.blogspot.com/-1dD_rNuDZtc/YBUE6yNKQ5I/AAAAAAAAB5Y/yG2XQ6No5pkV0pyl0PGti1uZuD7DuUbEgCLcBGAsYHQ/s674/Screenshot_11.png)

2. Masukkan perintah **groupadd (namagroup)** untuk group sftp

![https://1.bp.blogspot.com/-hZccVvH4R6U/YBUCyukXh3I/AAAAAAAAB4c/Wj4siDFyTogz_e84KTy40RvLPvYA3x5lQCLcBGAsYHQ/s431/Screenshot_5.png](https://1.bp.blogspot.com/-hZccVvH4R6U/YBUCyukXh3I/AAAAAAAAB4c/Wj4siDFyTogz_e84KTy40RvLPvYA3x5lQCLcBGAsYHQ/s431/Screenshot_5.png)

3. Buat dua user baru dengan perintah **adduser (namauser)** untuk di masukan kedalam group yang telah di buat

![https://1.bp.blogspot.com/-_eWdMr3wqbU/YBUCzSEUqGI/AAAAAAAAB4k/jCQ_8ZwRNHkmqqHc-gaxeBMz2EY5McQNgCLcBGAsYHQ/s503/Screenshot_6.png](https://1.bp.blogspot.com/-_eWdMr3wqbU/YBUCzSEUqGI/AAAAAAAAB4k/jCQ_8ZwRNHkmqqHc-gaxeBMz2EY5McQNgCLcBGAsYHQ/s503/Screenshot_6.png)

![https://1.bp.blogspot.com/-J1ToiyKmqHQ/YBUCzaSd0NI/AAAAAAAAB4o/KUTxCmyHza0BdLxEna1A_mZ7iDbrQzL6wCLcBGAsYHQ/s506/Screenshot_7.png](https://1.bp.blogspot.com/-J1ToiyKmqHQ/YBUCzaSd0NI/AAAAAAAAB4o/KUTxCmyHza0BdLxEna1A_mZ7iDbrQzL6wCLcBGAsYHQ/s506/Screenshot_7.png)

4. Masukkan user tadi kedalam grup yang sudah di buat dengan perintah **usermod -a -G (namagroup) (nama user)** 

![https://1.bp.blogspot.com/-qFUTtoj6Rxs/YBUCzV7_EcI/AAAAAAAAB4s/LTqVR8N7zYoRT2_tauX1GtnY5M_ouuMGgCLcBGAsYHQ/s523/Screenshot_8.png](https://1.bp.blogspot.com/-qFUTtoj6Rxs/YBUCzV7_EcI/AAAAAAAAB4s/LTqVR8N7zYoRT2_tauX1GtnY5M_ouuMGgCLcBGAsYHQ/s523/Screenshot_8.png)

![https://1.bp.blogspot.com/-tnengyUaZQM/YBUCzxUh85I/AAAAAAAAB4w/SdGVPBIbqYEZU90d8YTsAz1VI8MbRdtcACLcBGAsYHQ/s530/Screenshot_9.png](https://1.bp.blogspot.com/-tnengyUaZQM/YBUCzxUh85I/AAAAAAAAB4w/SdGVPBIbqYEZU90d8YTsAz1VI8MbRdtcACLcBGAsYHQ/s530/Screenshot_9.png)

5. Lalu kita cek apakah user sudah masuk kedalam grup atau belum dengan perintah **cat /etc/group**

![https://1.bp.blogspot.com/-ARxH34Tk5pw/YBUCuMRQFCI/AAAAAAAAB3U/c-G5D-c493g3wQcEA0SyVxKWbw33Vq_rwCLcBGAsYHQ/s372/Screenshot_10.png](https://1.bp.blogspot.com/-ARxH34Tk5pw/YBUCuMRQFCI/AAAAAAAAB3U/c-G5D-c493g3wQcEA0SyVxKWbw33Vq_rwCLcBGAsYHQ/s372/Screenshot_10.png)

![https://1.bp.blogspot.com/-Q8S3qVWXx-Y/YBUCuAu1eMI/AAAAAAAAB3Q/jXaqj7a6OZgzYRjEleSN_ENzv7kjFHDyQCLcBGAsYHQ/s325/Screenshot_11.png](https://1.bp.blogspot.com/-Q8S3qVWXx-Y/YBUCuAu1eMI/AAAAAAAAB3Q/jXaqj7a6OZgzYRjEleSN_ENzv7kjFHDyQCLcBGAsYHQ/s325/Screenshot_11.png)

6. Buat file directory untuk root file grup sftp,buat directory pada user directory yang kalian buat tadi dengan perintah **mkdir -p /home/fluffy/upload**

![https://1.bp.blogspot.com/-LaKrB1cbCk8/YBUCu7rbaVI/AAAAAAAAB3c/CSNYTIRwAkkDzis94nQpntD5YtiK__y3gCLcBGAsYHQ/s493/Screenshot_12.png](https://1.bp.blogspot.com/-LaKrB1cbCk8/YBUCu7rbaVI/AAAAAAAAB3c/CSNYTIRwAkkDzis94nQpntD5YtiK__y3gCLcBGAsYHQ/s493/Screenshot_12.png)

7. Masuk ke directory yang tadi telah di buat file dengan perintah **cd /home/(namauser)** dan masukkan perintah **ls -lah** untuk melihat apakah file berhasil di buat atau tidak

![https://1.bp.blogspot.com/-WfLoWcmT3sQ/YBUCvElHtgI/AAAAAAAAB3g/aFYMomPKCacAjKxOM0eng9znHkiLEtUeQCLcBGAsYHQ/s527/Screenshot_13.png](https://1.bp.blogspot.com/-WfLoWcmT3sQ/YBUCvElHtgI/AAAAAAAAB3g/aFYMomPKCacAjKxOM0eng9znHkiLEtUeQCLcBGAsYHQ/s527/Screenshot_13.png)

8. Ubah kepemilikan dari directory yang tadi dibuat dengan perintah **chown (namauser).(namagroup) (namafile)** 

![https://1.bp.blogspot.com/-xs1hXivy688/YBUCvY08z9I/AAAAAAAAB3o/fnJJFPskLAoBG-zD4YZFYr9_iQTH92KOgCLcBGAsYHQ/s577/Screenshot_14.png](https://1.bp.blogspot.com/-xs1hXivy688/YBUCvY08z9I/AAAAAAAAB3o/fnJJFPskLAoBG-zD4YZFYr9_iQTH92KOgCLcBGAsYHQ/s577/Screenshot_14.png)

9. Berikan permission pada direcotry tersebut agar hanya anggota dari group itu saja yang dapat merubah dan mengoprasikan directory tersebut, berikan permission dengan perintah **chmod 775 (namafile)** dan masukkan perintah ls -lah untuk melihat daftar direktorinya

![https://1.bp.blogspot.com/-DTQclEuULC4/YBUCvY0-KTI/AAAAAAAAB3k/inrT8O6ptZ0haDi8ltcNiXook3S6BcApgCLcBGAsYHQ/s571/Screenshot_15.png](https://1.bp.blogspot.com/-DTQclEuULC4/YBUCvY0-KTI/AAAAAAAAB3k/inrT8O6ptZ0haDi8ltcNiXook3S6BcApgCLcBGAsYHQ/s571/Screenshot_15.png)


10. Copy lah file sshd_config menjadi sshd_config.backup dengan perintah **cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup**

![https://1.bp.blogspot.com/-MdIbSd0Tv6o/YBUCv66-xiI/AAAAAAAAB3s/9mEbcVhiNi4vIkGaP__GTS-MfbnbqfA8QCLcBGAsYHQ/s711/Screenshot_16.png](https://1.bp.blogspot.com/-MdIbSd0Tv6o/YBUCv66-xiI/AAAAAAAAB3s/9mEbcVhiNi4vIkGaP__GTS-MfbnbqfA8QCLcBGAsYHQ/s711/Screenshot_16.png)

11. Masukkan perintah **nano /etc/ssh/sshd_config** lalu tambahkan konfigurasi sebagai berikut:

Match Group namagrup
X11Forwarding no
Allowforwarding no
ChrootDirectory /home
ForceCommand internal-sftp

![https://1.bp.blogspot.com/-YMTYi0VXNxs/YBUCwuArjTI/AAAAAAAAB34/J3MbBm9HGi8jOGzg07HPiaaJwoMptqN-gCLcBGAsYHQ/s822/Screenshot_19.png](https://1.bp.blogspot.com/-YMTYi0VXNxs/YBUCwuArjTI/AAAAAAAAB34/J3MbBm9HGi8jOGzg07HPiaaJwoMptqN-gCLcBGAsYHQ/s822/Screenshot_19.png)


12. Restart sshd dengan perintah systemctl restart sshd

![https://1.bp.blogspot.com/-Fczq7asZbK8/YBUCwNar9II/AAAAAAAAB30/6eiZiH2pdskWlGjMgPkbJZYnpAOuHuVGACLcBGAsYHQ/s446/Screenshot_18.png](https://1.bp.blogspot.com/-Fczq7asZbK8/YBUCwNar9II/AAAAAAAAB30/6eiZiH2pdskWlGjMgPkbJZYnpAOuHuVGACLcBGAsYHQ/s446/Screenshot_18.png)

PENGUJIAN MENGGUNAKAN WINSCP

1. Pilih file protocol SFTP lalu masukan ip server kalian login menggunakan user yang telah tadi dibuat dan yang telah dimasukan kedalam grup

![https://1.bp.blogspot.com/-AXjbUkhhRTA/YBUJJcnzz9I/AAAAAAAAB5o/Y8_vX9awvHgmVOTKYOMYCvVz0mimV6_XACLcBGAsYHQ/s625/Screenshot_26.png](https://1.bp.blogspot.com/-AXjbUkhhRTA/YBUJJcnzz9I/AAAAAAAAB5o/Y8_vX9awvHgmVOTKYOMYCvVz0mimV6_XACLcBGAsYHQ/s625/Screenshot_26.png)

2. Masuk ke direcotriy yang telah di buat tadi dan coba lah upload file disana

![https://1.bp.blogspot.com/-zF5TGcaN_Ek/YBUCw-D_3KI/AAAAAAAAB4A/B06RoGIgQVAe-hp2tTfh0c2gh-JBTlHqACLcBGAsYHQ/s1072/Screenshot_20.png](https://1.bp.blogspot.com/-zF5TGcaN_Ek/YBUCw-D_3KI/AAAAAAAAB4A/B06RoGIgQVAe-hp2tTfh0c2gh-JBTlHqACLcBGAsYHQ/s1072/Screenshot_20.png)

bisa dilihat gambar di bawah file berhasil di trasnfer

![https://1.bp.blogspot.com/-jFBELOrNPZE/YBUCxVbJ2PI/AAAAAAAAB4I/80PBLpHNswcCpMpsln_0diFRdnmWosE2ACLcBGAsYHQ/s1077/Screenshot_21.png](https://1.bp.blogspot.com/-jFBELOrNPZE/YBUCxVbJ2PI/AAAAAAAAB4I/80PBLpHNswcCpMpsln_0diFRdnmWosE2ACLcBGAsYHQ/s1077/Screenshot_21.png)


3.  Sekarang uji coba menggunakan user yang tidak tergabung dalam grup tersebut untuk melakukan transfer file

![https://1.bp.blogspot.com/--W8h8D6KwCE/YBUCx8AIhSI/AAAAAAAAB4Q/B4VfD9OinUIviusu5KPf4sSeBqxC55NEACLcBGAsYHQ/s1079/Screenshot_25.png](https://1.bp.blogspot.com/--W8h8D6KwCE/YBUCx8AIhSI/AAAAAAAAB4Q/B4VfD9OinUIviusu5KPf4sSeBqxC55NEACLcBGAsYHQ/s1079/Screenshot_25.png)

bisa dilihat gambar dibawah permission denaid itu artinya user yang bukan / tidak terdaftar dalam grup tersebut tifak dapat mentransfer file

![https://1.bp.blogspot.com/-L9-hoAvz6B8/YBUCwrkn14I/AAAAAAAAB38/5NNmUPk4J98JfLRfnLYRbGF8MHQMHm8aACLcBGAsYHQ/s469/Screenshot_2.png](https://1.bp.blogspot.com/-L9-hoAvz6B8/YBUCwrkn14I/AAAAAAAAB38/5NNmUPk4J98JfLRfnLYRbGF8MHQMHm8aACLcBGAsYHQ/s469/Screenshot_2.png)

Jadi untuk user yang tidak tergabung dalam group tidak dapat metransfer file ke dalam direktori, itulah fungsi mengubah kepemilikan group pada konfigurasi untuk membatasi user yang bisa mengakses direktori tersebut