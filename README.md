# 🚀 PROJECT MTCRE – KONFIGURASI OSPF 2 ROUTER MIKROTIK
OSPF (Open Shortest Path First) adalah protokol routing dinamis yang digunakan router untuk mencari jalur terbaik dalam mengirimkan data ke jaringan lain secara otomatis.

Fungsi OSPF:
1. Menghubungkan beberapa router.
2. Menentukan jalur terbaik pengiriman data.
3. Bertukar informasi jaringan secara otomatis.
4. Memperbarui rute jika terjadi perubahan jaringan.
Contoh: Router 1 dan Router 2 menggunakan OSPF agar komputer di kedua jaringan dapat saling berkomunikasi tanpa harus mengatur rute secara manual.

# TOPOLOGI❤️❤️❤️❤️

<img width="529" height="316" alt="image" src="https://github.com/user-attachments/assets/e9347ecd-ff06-461a-af3a-928e0f74f24d" />

# KONFIGURASI ⚒️⚒️⛏️⛏️
[konfigurasi.txt](https://github.com/user-attachments/files/35546601/konfigurasi.txt)
# R1

/system identity set name=R1
/ip address
add address=10.10.10.1/30 interface=ether1
add address=192.168.10.1/24 interface=ether2
/routing ospf instance
set [ find default=yes ] router-id=1.1.1.1
/routing ospf area
add name=backbone area-id=0.0.0.0
/routing ospf network
add network=10.10.10.0/30 area=backbone
add network=192.168.10.0/24 area=backbone


R2 
/system identity set name=R2
/ip address
add address=10.10.10.2/30 interface=ether1
add address=192.168.20.1/24 interface=ether2
/routing ospf instance
set [ find default=yes ] router-id=2.2.2.2
/routing ospf area
add name=backbone area-id=0.0.0.0
/routing ospf network
add network=10.10.10.0/30 area=backbone
add network=192.168.20.0/24 area=backbone

pc-1
IP Address : 192.168.10.2
Subnet Mask: 255.255.255.0
Gateway    : 192.168.10.1

pc-2
IP Address : 192.168.20.2
Subnet Mask: 255.255.255.0
Gateway    : 192.168.20.1

# CARA NGETESTNYA 👌👌👌
jika sudah konfignya kalian jangan lupa untuk mengecek disetiap router bahwa router ospfnya sudah berhasil,lalu kalo sudah selesai kalian harus ping kerouter satu sama lain sudah

# PENUTUP

Saya fatih rifqy musyaffa izin pamit sekian terima kasih jikalau ada salah tolong maafin soalnya manusia tempatnya salah 


<img width="558" height="549" alt="image" src="https://github.com/user-attachments/assets/e95f563d-551f-4c01-9259-dfda4a6aeb83" />

