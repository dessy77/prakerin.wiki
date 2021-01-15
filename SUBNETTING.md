Assalammualaikum warrahmatullahi wabarakatuh

𝓗𝓪𝓲! 𝓷𝓪𝓶𝓪 𝓼𝓪𝔂𝓪 𝓓𝓮𝓼𝓼𝔂 , pada kesempatan kali ini saya akan menuliskan cara menentukan subnetting

Sebelumnya apakah anda tau apa itu Subnetting? Subnetting adalah proses untuk memecahkan atau membagi sebuat network menjadi beberapa network yang lebih kecil. Subnetting hanya dapat dilakukan pada IP Address kelas A, kelas B an kelas C saja. Dan dengan teknik subnetting, maka suatu network dapat menciptakan beberapa network tambahan, tetapi hal itu sayangnya bisa mengurangi jumlah maksimum host yang ada dalam setiap network tersebut.


Rumus menghitung jumlah IP Address/host seluruhnya 

                                  **2^(32-n), dimana n = prefix subnet**

Rumus menghitung subnet
        
                                  **(256-jumlah IP/host seluruhnya)**

Rumus menghitung host aktif

                                  **(jumlah IP/host seluruhnya-2)**

Contoh IP Kelas C :
* Tentukan host seluruhnya, network, broadcast, host minimal, host maximal, host aktif, dan subnetmask pada soal dibawah ini :

1. 192.168.3.5/25

Host seluruhnya = 2^(32-25)=2^7= 128

Network = 192.168.3.0

Broadcast = 192.168.3.127

host minimal = 192.168.3.1

Host maximal = 192.168.3.126

Host aktif = 128-2= 126

Subnetmask = 256-128= 128 , jadi = 255.255.255.128

2. 192.168.5.2/26

Host seluruhnya = 2^(32-26)=2^6= 64

Network = 192.168.5.0

Broadcast = 192.168.5.63

Host minimal = 192.168.5.1

Host maximal = 192.168.5.62

Host aktif = 64-2= 62

Subnetmask = 256-64= 192, jadi = 255.255.255.192

3. 192.168.50.2/27

Host seluruhnya = 2^(32-27)=2^5= 32

Network = 192.168.50.0

Broadcast = 192.168.50.31

Host Minimal = 192.168.50.1

Host maximal = 192.168.50.30

Host aktif = 32-2= 30

Subnetmask = 256-32= 224, jadi = 255.255.255.224

4. 192.168.4.1/25 

Host seluruhnya = 2^(32-25)=2^7= 128

Network = 192.168.4.0

Broadcast = 192.168.50.127

Host minimal = 192.168.50.1

Host maximal = 192.168.50.126

Host aktifnya = 128-2=126

Subnetmask = 256-128= 128, jadi = 255.255.255.128

5. 192.168.6.2/30

Host seluruhnya = 2^(32-30)=2^2= 4

Network = 192.168.6.0

Broadcast = 192.168.6.3

Host minimal = 192.168.6.1

Host maximal = 192.168.6.2

Host aktif = 4-2= 2

Subnetmask = 256-4= 252, jadi = 255.255.255.252

6. 192.168.10.1/26

Host seluruhnya = 2^(32-26)=2^6= 64

Network = 192.168.10.0

Broadcast = 192.168.10.63

Host minimal = 192.168.10.1

Host maximal = 192.168.10.62

Host aktif = 64-2= 62

Subnetmask = 256-64= 192, jadi = 255.255.255.192

7. 192.168.20.1/28

Host seluruhnya = 2^(32-28)=2^4= 16

Network = 192.168.20.0

Broadcast = 192.168.20.15

Host minimal = 192.168.20.1

Host maximal = 192.168.20.14

Host aktif = 16-2= 14

Subnetmask = 256-16= 240, jadi = 255.255.255.240

8. 192.168.10.1/29

Host seluruhnya = 2^(32-29)=2^3= 8

Network = 192.168.10.0

Broadcast = 192.168.10.7

Host minimal = 192.168.10.1

Host maximal = 192.168.10.6

Host aktif = 8-2= 6

Subnetmask = 256-8= 248, jadi = 255.255.255.248

9. 192.168.4.1/25

Host seluruhnya = 2^(32-25)=2^7= 128

Network = 192.168.4.0

Broadcast = 192.168.50.127

Host minimal = 192.168.50.1

Host maximal = 192.168.50.126

Host aktif = 128-2= 126

Subnetmask = 256-128 =128, jadi = 255.255.255.128

10. 192.168.15.1/29

Host seluruhnya = 2^(32-29)=2^3= 8

Network = 192.168.15.0

Broadcast = 192.168.15.7

Host minimal = 192.168.15.1

Host maximal = 192.168.15.6

Host aktif = 8-2= 6

Subnetmask = 256-8= 248, jadi = 255.255.255.248