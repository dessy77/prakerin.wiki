 Assalammualaikum warrahmatullahi wabarakatuh



𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan Konfigurasi DHCP Server pada Sistem Operasi Debian 9.5 



Apakah anda tau apa itu DHCP Server?

Dynamic Host Configuration Protocol (DHCP) merupakan service yang memungkinkan perangkat dapat mendistribusikan/assign IP Address secara otomatis pada host dalam sebuah jaringan. Cara kerjanya, DHCP Server akan memberikan response terhadap request yang dikirimkan oleh DHCP Client.



Fungsi DHCP (Dynamic Host Configuration Protocol) adalah untuk mendistribusikan IP address secara otomatis kepada setiap komputer client yang ingin terhubung dengan jaringan komputer dan memberikan kemudahan bagi seorang network administrator dalam mengelola jaringan komputer.





Langkah-langkah :

1. Pertama, setting terlerbih dahulu networknya menjadi "Bridged dan internal"
 
![https://1.bp.blogspot.com/-V0KLICU6rJs/X94ZRgKhWLI/AAAAAAAABU4/v796rVpx2VYuQrr3qcjSszXpgI7bigRQQCLcBGAsYHQ/s957/Screenshot_17.png](https://1.bp.blogspot.com/-V0KLICU6rJs/X94ZRgKhWLI/AAAAAAAABU4/v796rVpx2VYuQrr3qcjSszXpgI7bigRQQCLcBGAsYHQ/s957/Screenshot_17.png)



2. Perintah : apt install isc-dhcp-server untuk menginstall DHCP server 

![https://lh3.googleusercontent.com/-E7h66jN9rjg/X94YFQ_fQnI/AAAAAAAABUs/HZxOPR7GehwSOYkM3Bb2NFjLFK5PSNBqwCLcBGAsYHQ/image.png](https://lh3.googleusercontent.com/-E7h66jN9rjg/X94YFQ_fQnI/AAAAAAAABUs/HZxOPR7GehwSOYkM3Bb2NFjLFK5PSNBqwCLcBGAsYHQ/image.png)


3. Perintah : nano /etc/hosts untuk menggantikan hostname lama dengan hostname yang baru.

Disini kita ganti hostnamenya dan ganti IP Address yang sesuai pada PC/Laptop kalian

![https://1.bp.blogspot.com/-h7JVAW-NMT0/X94QyaCxPnI/AAAAAAAABSM/5uq4tpSBYSw8zSxn0WfDcbj0ZbcrjgtSgCLcBGAsYHQ/s567/Screenshot_40.png](https://1.bp.blogspot.com/-h7JVAW-NMT0/X94QyaCxPnI/AAAAAAAABSM/5uq4tpSBYSw8zSxn0WfDcbj0ZbcrjgtSgCLcBGAsYHQ/s567/Screenshot_40.png)

4. Perintah : nano /etc/resolv.conf untuk membuat dns server

Lalu, kita sesuaikan lagi IP Addressnya

![https://1.bp.blogspot.com/-98OdseR-wok/X94QygI6w8I/AAAAAAAABSQ/79bCwwONJssF11-CIg4QtLyMUlbU416VACLcBGAsYHQ/s528/Screenshot_41.png](https://1.bp.blogspot.com/-98OdseR-wok/X94QygI6w8I/AAAAAAAABSQ/79bCwwONJssF11-CIg4QtLyMUlbU416VACLcBGAsYHQ/s528/Screenshot_41.png)






 6. Perintah : nano /etc/dhcp/dhcpd.conf untuk pemberian alamat IP Address yang akan dibagikan kepada client

Cari > "A slightly different configuration for an internal subnet" pada dhcpd.conf lalu ubah subnet, range, option domain-name-server, option routers dan option broadcast-address
Hilangkan tanda “#” pada awal baris dari mulai subnet sampai tutup kurung

![https://1.bp.blogspot.com/-PxeStAZ8cEk/X94Q0ngeP_I/AAAAAAAABSs/yI620HCGm3kVl25DxjB9yl5k4LeIVctAwCLcBGAsYHQ/s600/Screenshot_60.png](https://1.bp.blogspot.com/-PxeStAZ8cEk/X94Q0ngeP_I/AAAAAAAABSs/yI620HCGm3kVl25DxjB9yl5k4LeIVctAwCLcBGAsYHQ/s600/Screenshot_60.png)






7. Perintah : nano /etc/default/isc-dhcp-server untuk memasukkan nama interface yang dijadikan sebagai dhcp server

Cari > "interfacesv4" ubah menjadi "enp0s3"
Hilangkan tanda “#” pada awal baris tersebut
Dan tambahkan tanda "#" pada "interfacesv6"

![https://1.bp.blogspot.com/-AScm42wOBjo/X94Qz1AU5EI/AAAAAAAABSg/KxnZl9vcwksnmsmswARRFQ1LbIDugPspwCLcBGAsYHQ/s636/Screenshot_51.png](https://1.bp.blogspot.com/-AScm42wOBjo/X94Qz1AU5EI/AAAAAAAABSg/KxnZl9vcwksnmsmswARRFQ1LbIDugPspwCLcBGAsYHQ/s636/Screenshot_51.png)


8.  Perintah : nano /etc/network/interfaces 

Kita ubah IP Address, gateway dan dns-name servers sesuai PC/Laptop kalian



9. Perintah : /etc/init.d/networking restart untuk merestart konfigurasi dhcp server

![https://1.bp.blogspot.com/-tsP1Xu4nj6s/X94Qxtxi2PI/AAAAAAAABSA/3of6r0Anfg0QaJB5RQlQWNUE39uB3Ts_wCLcBGAsYHQ/s666/Screenshot_3.png](https://1.bp.blogspot.com/-tsP1Xu4nj6s/X94Qxtxi2PI/AAAAAAAABSA/3of6r0Anfg0QaJB5RQlQWNUE39uB3Ts_wCLcBGAsYHQ/s666/Screenshot_3.png)


10. Untuk Pengujian Network yang digunakan yaitu "Internal Network", lalu cek pengujian dengan cara, pergi ke setting network dan bisa dilihat hasilnya IP DHCP telah diterima client

![https://1.bp.blogspot.com/-65wAxqFbuZ8/X94Q0yPEP-I/AAAAAAAABSw/-iqjTOB3zDM71WNDYin1ne_tIsLNuCStwCLcBGAsYHQ/s461/Screenshot_63.png](https://1.bp.blogspot.com/-65wAxqFbuZ8/X94Q0yPEP-I/AAAAAAAABSw/-iqjTOB3zDM71WNDYin1ne_tIsLNuCStwCLcBGAsYHQ/s461/Screenshot_63.png)






Sekian materi yang saya sampaikan

Ilmu yang saya berikan akan bermanfaat jika anda memperhatikan dan mempratikkannya

Mohon maaf jika ada kesalahan

Wassalammualaikum warrahmatullahi wabararakatuh