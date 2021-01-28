 Assalammualaikum warrahmatullahi wabarakatuh



𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan Konfigurasi DHCP Server pada Sistem Operasi Debian 9.5 



Apakah anda tau apa itu DHCP Server?

Dynamic Host Configuration Protocol (DHCP) merupakan service yang memungkinkan perangkat dapat mendistribusikan/assign IP Address secara otomatis pada host dalam sebuah jaringan. Cara kerjanya, DHCP Server akan memberikan response terhadap request yang dikirimkan oleh DHCP Client.



Fungsi DHCP (Dynamic Host Configuration Protocol) adalah untuk mendistribusikan IP address secara otomatis kepada setiap komputer client yang ingin terhubung dengan jaringan komputer dan memberikan kemudahan bagi seorang network administrator dalam mengelola jaringan komputer.





Langkah-langkah :

1. Pertama, setting terlerbih dahulu networknya menjadi "Bridged dan internal"
 
![https://1.bp.blogspot.com/-V0KLICU6rJs/X94ZRgKhWLI/AAAAAAAABU4/v796rVpx2VYuQrr3qcjSszXpgI7bigRQQCLcBGAsYHQ/s957/Screenshot_17.png](https://1.bp.blogspot.com/-V0KLICU6rJs/X94ZRgKhWLI/AAAAAAAABU4/v796rVpx2VYuQrr3qcjSszXpgI7bigRQQCLcBGAsYHQ/s957/Screenshot_17.png)

2. Perintah : nano /etc/apt/sources.list untuk memasukkan repository dan tambahkan tanda "#" yang sudah digaris merahi seperti gambar dibawah ini :

![https://1.bp.blogspot.com/-5dXKeqByppI/X94gZfJh_gI/AAAAAAAABVI/91cJIKKvF0wOUxJx3OM9hNCT1bEkQ0XFwCLcBGAsYHQ/s801/Screenshot_18.png](https://1.bp.blogspot.com/-5dXKeqByppI/X94gZfJh_gI/AAAAAAAABVI/91cJIKKvF0wOUxJx3OM9hNCT1bEkQ0XFwCLcBGAsYHQ/s801/Screenshot_18.png)

3. Perintah : apt-get update untuk mengunduh paket dari repositorynya

![https://1.bp.blogspot.com/-S_j3u7dGy3w/X94gaRXbKQI/AAAAAAAABVQ/O_mFubDh5RchgdL55doeZpJjKUtjIGSeACLcBGAsYHQ/s802/Screenshot_20.png](https://1.bp.blogspot.com/-S_j3u7dGy3w/X94gaRXbKQI/AAAAAAAABVQ/O_mFubDh5RchgdL55doeZpJjKUtjIGSeACLcBGAsYHQ/s802/Screenshot_20.png)

4. Perintah : apt install isc-dhcp-server untuk menginstall DHCP server 

![https://lh3.googleusercontent.com/-E7h66jN9rjg/X94YFQ_fQnI/AAAAAAAABUs/HZxOPR7GehwSOYkM3Bb2NFjLFK5PSNBqwCLcBGAsYHQ/image.png](https://lh3.googleusercontent.com/-E7h66jN9rjg/X94YFQ_fQnI/AAAAAAAABUs/HZxOPR7GehwSOYkM3Bb2NFjLFK5PSNBqwCLcBGAsYHQ/image.png)

5. Lalu disable kan bridge adapternya, sehingga yang digunakan hanya "Internal network" saja

![https://1.bp.blogspot.com/-6jp1yhy5RQE/X94jTLelaII/AAAAAAAABV0/0Hyq0vzOLFsI2CcD2B0IHqdny-VkRigBgCLcBGAsYHQ/s860/Screenshot_24.png](https://1.bp.blogspot.com/-6jp1yhy5RQE/X94jTLelaII/AAAAAAAABV0/0Hyq0vzOLFsI2CcD2B0IHqdny-VkRigBgCLcBGAsYHQ/s860/Screenshot_24.png)

6. Perintah : nano /etc/hosts untuk menggantikan hostname lama dengan hostname yang baru.

Disini kita ganti hostnamenya dan ganti IP Address yang sesuai pada PC/Laptop kalian

![https://1.bp.blogspot.com/-9pjhCE7Be3E/X94gazXYyCI/AAAAAAAABVU/wbHcgreiG8wdsGp--ntt8kNh9zFVL6VdACLcBGAsYHQ/s506/Screenshot_21.png](https://1.bp.blogspot.com/-9pjhCE7Be3E/X94gazXYyCI/AAAAAAAABVU/wbHcgreiG8wdsGp--ntt8kNh9zFVL6VdACLcBGAsYHQ/s506/Screenshot_21.png)

7. Perintah : nano /etc/resolv.conf untuk membuat dns server

Lalu, kita sesuaikan lagi IP Addressnya

![https://1.bp.blogspot.com/-98OdseR-wok/X94QygI6w8I/AAAAAAAABSQ/79bCwwONJssF11-CIg4QtLyMUlbU416VACLcBGAsYHQ/s528/Screenshot_41.png](https://1.bp.blogspot.com/-98OdseR-wok/X94QygI6w8I/AAAAAAAABSQ/79bCwwONJssF11-CIg4QtLyMUlbU416VACLcBGAsYHQ/s528/Screenshot_41.png)






8. Perintah : nano /etc/dhcp/dhcpd.conf untuk pemberian alamat IP Address yang akan dibagikan kepada client

Cari > "A slightly different configuration for an internal subnet" pada dhcpd.conf lalu ubah subnet, range, option domain-name-server, option routers dan option broadcast-address
Hilangkan tanda “#” pada awal baris dari mulai subnet sampai tutup kurung

Disini saya menggunakan IP class c dengan prefix /24, berikut contohnya seperti gambar dibawah ini : 

![https://1.bp.blogspot.com/-PxeStAZ8cEk/X94Q0ngeP_I/AAAAAAAABSs/yI620HCGm3kVl25DxjB9yl5k4LeIVctAwCLcBGAsYHQ/s600/Screenshot_60.png](https://1.bp.blogspot.com/-PxeStAZ8cEk/X94Q0ngeP_I/AAAAAAAABSs/yI620HCGm3kVl25DxjB9yl5k4LeIVctAwCLcBGAsYHQ/s600/Screenshot_60.png)






9. Perintah : nano /etc/default/isc-dhcp-server untuk memasukkan nama interface yang dijadikan sebagai dhcp server

Cari > "interfacesv4" ubah menjadi "enp0s3"
Hilangkan tanda “#” pada awal baris tersebut
. Dan tambahkan tanda "#" pada "interfacesv6"

![https://1.bp.blogspot.com/-AScm42wOBjo/X94Qz1AU5EI/AAAAAAAABSg/KxnZl9vcwksnmsmswARRFQ1LbIDugPspwCLcBGAsYHQ/s636/Screenshot_51.png](https://1.bp.blogspot.com/-AScm42wOBjo/X94Qz1AU5EI/AAAAAAAABSg/KxnZl9vcwksnmsmswARRFQ1LbIDugPspwCLcBGAsYHQ/s636/Screenshot_51.png)


10.  Perintah : nano /etc/network/interfaces 

Kita ubah IP Address, gateway dan dns-name servers sesuai PC/Laptop kalian

![https://1.bp.blogspot.com/-nv2ey_9kato/X94gbOhffCI/AAAAAAAABVc/UCXXejMFZoYmU0vGKsSffEM_ZoYRBZvXgCLcBGAsYHQ/s676/Screenshot_23.png](https://1.bp.blogspot.com/-nv2ey_9kato/X94gbOhffCI/AAAAAAAABVc/UCXXejMFZoYmU0vGKsSffEM_ZoYRBZvXgCLcBGAsYHQ/s676/Screenshot_23.png)

11. Perintah : /etc/init.d/networking restart untuk merestart konfigurasi dhcp server

![https://1.bp.blogspot.com/-roBuk46SBVU/YBJc94XTMQI/AAAAAAAAB24/3NdePCEwqMUxMVV7Os7M82wrl2VY7xopACLcBGAsYHQ/s604/Screenshot_39%2B%25281%2529.png](https://1.bp.blogspot.com/-roBuk46SBVU/YBJc94XTMQI/AAAAAAAAB24/3NdePCEwqMUxMVV7Os7M82wrl2VY7xopACLcBGAsYHQ/s604/Screenshot_39%2B%25281%2529.png)

12. Untuk Pengujian Network yang digunakan yaitu "Internal Network", lalu cek pengujian dengan cara, pergi ke setting network dan bisa dilihat hasilnya IP DHCP telah diterima client

![https://1.bp.blogspot.com/-TkelLQm_N2o/YBJd-mkIu0I/AAAAAAAAB3A/WqvNXuN9eb4hBXEOw5IhkAVpe-IrG0FdACLcBGAsYHQ/s461/Screenshot_63.png](https://1.bp.blogspot.com/-TkelLQm_N2o/YBJd-mkIu0I/AAAAAAAAB3A/WqvNXuN9eb4hBXEOw5IhkAVpe-IrG0FdACLcBGAsYHQ/s461/Screenshot_63.png)






Sekian materi yang saya sampaikan

Ilmu yang saya berikan akan bermanfaat jika anda memperhatikan dan mempratikkannya

Mohon maaf jika ada kesalahan

Wassalammualaikum warrahmatullahi wabararakatuh