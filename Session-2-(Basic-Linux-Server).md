Materi Basic Linux Server : 
1. [Basic Command Line](https://github.com/agung3wi/panduan-kelasdevops/wiki/Session-2-(Basic-Linux-Server)#basic-command-line)
2. [Install & Konfigurasi Webserver](https://github.com/agung3wi/panduan-kelasdevops/wiki/Session-2-(Basic-Linux-Server)#install--konfigurasi-webserver)

3. [Install Database Server](https://github.com/agung3wi/panduan-kelasdevops/wiki/Session-2-(Basic-Linux-Server)#install-database-server)
4. [Install PHP & Library Extension](https://github.com/agung3wi/panduan-kelasdevops/wiki/Session-2-(Basic-Linux-Server)#install-php--library-extension)
5. [Install & Konfigurasi Firewall](https://github.com/agung3wi/panduan-kelasdevops/wiki/Session-2-(Basic-Linux-Server)#install--konfigurasi-firewall)
6. [Menggunakan Rsync untuk Deploy Aplikasi](https://github.com/agung3wi/panduan-kelasdevops/wiki/Session-2-(Basic-Linux-Server)#menggunakan-rsync-untuk-deploy-aplikasi)


***


# Basic Command Line
Berikut adalah command-command yang penting di linux untuk dipelajari

### ls
```
ls
```
Command ls digunakan untuk menampilkan daftar file dan folder di dalam folder.

### cd
```
cd
```
Command untuk menjelajahi file dan direktori Linux. Command ini memerlukan path penuh atau nama direktori, tergantung pada direktori yang digunakan saat ini.
Beberapa shorcut untuk memudahkan navigasi.
- **cd** => ingin langsung membuka folder.
- **cd ..** => untuk memindahkan satu direktori ke atas.
- **cd-** => untuk berpindah ke direktori sebelumnya.

### cat 
```
cat
```
Kependekan dari *concatenate*. Command untuk membuat file, melihat isi file, menggabungkan file dan mengarahkan output di terminal atau file. Penggunaan command cat diikuti dengan nama dan ekstensi file.
- **cat** => untuk membuat file baru.
- **cat filename1 filename2>filename3** => untuk menggabungkan beberapa *(file 1 dan file 2)* dan menyimpan outputnya di file baru *(file 3)*.
- **cat filename | tr a-z A-Z >output.txt** => untuk mengonversi file ke penggunaan huruf besar atau huruf kecil.

### grep
```
grep
```
Command untuk mencari teks dalam file.

### pwd
```
pwd
```
Command pwd digunakan untuk melihat directory (folder) saat ini.

### su / sudo
```
sudo
```
Command ini berfungsi untuk menjalankan task yang memerlukan hak akses (permission) administrative atau root. 
- su => **Super User** atau *root*
- sudo => singkatan dari **Super User Do** atau user biasa dapat bertindak sebagai super user. 
- sudo su => hanya dapat dilakukan jika user memiliki akses root. Berbeda dengan sudo, sudo su akan terus berlaku hingga user menutup terminal, sehingga user tidak perlu untuk memasukkan password berkali-kali.

### passwd
```
passwd 
```
Command untuk mengubah password user. User biasa hanya bisa mengubah passwordnya sendiri, sedangkan root dapat mengubah password pengguna lain juga.

### nano
```
nano
```
Command ini digunakan untuk membuat file. 
Editor teks nano biasanya sudah diinstal pada macOS dan di sebagian besar distro Linux. Untuk mengecek apakah nano sudah terinstall dapat menggunakan command 
```
nano --version
```

### cp
```
cp
```
Command untuk menyalin file dari direktori saat ini ke direktori yang berbeda. 

### mv
```
mv
```
Command untuk memindah file ke direktori lain. Penggunaan command ini dengan mengetikkan **mv nama_file direktori_tujuan**.

### mkdir
```
mkdir
```
Command untuk membuat direktori.

### rmdir
```
rmdir
```
Command untuk menghapus direktori, namun hanya boleh digunakan untuk menghapus direktori kosong.

### rm
```
rm
```
Command untuk menghapus file dalam direktori atau direktori.
- **rm filename** => menghapus file
- **rm –r** => menghapus direktori beserta file didalamnya.

### chmod
```
chmod
```
Command untuk mengganti izin akses terhadap suatu file atau direktori. Urutan perintahnya adalah **chmod opsi_izin_akses nama_file**. Contoh: *chmod 744 script.sh*
- Angka pertama untuk pengguna yang terkait dengan file.
- Angka kedua untuk group yang terkait dengan file.
- Angka ketiga untuk semua yang bukan merupakan bagian dari user atau grup.

Lebih lanjut mengenai chmod silahkan baca [disini] (https://www.computerhope.com/unix/uchmod.htm)

### chown
```
chown
```
Command untuk mengubah atau mentransfer kepemilikan file atau folder untuk user atau grup tertentu.

### echo
```
echo
```
Command untuk menampilkan teks atau string ke output standar atau file. Selain itu command echo dapat digunakan untuk memasukkan data (yang biasanya berbentuk teks) ke dalam file.
- **echo kalimat_yang_ditulis** => menampilkan teks.
- **echo kalimat_yang_ditulis > nama_file.txt** => menambahkan teks pada sebuah file

### wc
```
wc
```
Command untuk mengetahui jumlah baris baru, jumlah kata, jumlah byte dan karakter dalam file.
- **wc -l** => Mencetak jumlah baris dalam file.
- **wc -w** => Mencetak jumlah kata dalam file.
- **wc -c** => Mencetak jumlah byte dalam file.
- **wc -m** => Mencetak jumlah karakter dalam file.
- **wc -L** => Mencetak panjang baris terpanjang dalam file.

### man
```
man
```
Command untuk melihat referensi dari sebuah command.

### history
```
history
```
Command untuk menampilkan perintah yang digunakan sebelumnya.

### Command Lainnya
**Referensi commmand lainnya dapat dilihat [disini](https://hackr.io/blog/basic-linux-commands)**


***


# Install & konfigurasi webserver

### nginx
> Nginx adalah salah satu server web terpopuler di dunia dan berperan sebagai hos dari sebagian situs terbesar dan situs yang memiliki lalu lintas tertinggi di jagad internet. [Referensi](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-20-04-id)

#### Instalasi nginx
```
sudo apt update
sudo apt install nginx
```

#### Memeriksa Server web
Dengan sistem init *systemd* untuk memastikan layanan sedang berjalan dengan command 
```
systemctl status nginx
```

> untuk mengecek apakah server web sudah berjalan dapat dilakukan juga dengan mengakses ip publiknya.
![image](https://user-images.githubusercontent.com/68054503/165980295-978f5299-0b98-489c-8120-881c68250815.png)
**Cek IP** `curl ip.me`

Untuk menghentikan server web
```
sudo systemctl stop nginx
```

Untuk menjalankan server web
```
sudo systemctl start nginx
```

Untuk menghentikan lalu menjalankan layanan lagi
```
sudo systemctl restart nginx
```

#### Konfigurasi Server
* **/etc/nginx** => Direktori konfigurasi nginx. Semua berkas konfigurasi nginx ada disini.
* **/etc/nginx/nginx.conf** => Berkas konfigurasi nginx utama.
* **/etc/nginx/sites-enabled/** => Direktori tempat blok server yang diaktifkan per situs disimpan.
* **/etc/nginx/sites-available/** => Direktori tempat blok server per situs dapat disimpan.
* **/etc/nginx/snippets** => Direktoriberisi fragmen konfigurasi yang dapat disertakan di tempat lain dalam konfigurasi nginx.

#### Konten web
* **/var/www/html** => Direktori tempat konten web.

#### Menyiapkan Blok Server
1. Masuk ke direktori **/etc/nginx/sites-enabled/**.
2. Buat file sesuai dengan nama host atau subdomain yang dibuat
`nano domain_kamu.com`
3. Masukkan konfigurasi berikut kedalam file yang dibuat tadi
```
server {
        listen 80;
        listen [::]:80;

        root /var/www/domain_kamu/public;
        index index.html index.htm index.nginx-debian.html;

        server_name domain_kamu www.domain_kamu;

        location / {
                try_files $uri $uri/ =404;
        }
}
```

4. Restart kembali nginx 
```
sudo systemctl restart nginx
```

5. Buat direktori untuk domain/subdomain yang dibuat tadi (sesuai dengan yang ada di konfigurasi tadi).
```
mkdir /var/www/domain_kamu/public
```

6. Buat dan isi file index.html.
```
nano index.html
```


### PHP Apache

> [Referensi](https://www.digitalocean.com/community/tutorials/how-to-install-php-7-4-and-set-up-a-local-development-environment-on-ubuntu-20-04)

#### Instalasi PHP Apache
1. Masuk ke root `sudo su`
2. Install repository `ppa:ondrej/php`.  
```
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
```
> Bagi yang menggunakan vps aws, bisa melewati step ini (menambah repository).

3. Install php 7.4
```
sudo apt install php7.4-fpm
```

4. Mengecek versi yang terinstall
```
php -v
```

#### Instalasi PHP Module
Selain menginstall PHP, beberapa tambahan PHP modules juga dapat ditambahkan atau diinstall. `sudo apt-get install php7.4-PACKAGE_NAME`. Ubah **PACKAGE_NAME** dengan package yang ingin diinstall.
```
sudo apt-get install -y php7.4-cli php7.4-json php7.4-common php7.4-mysql php7.4-zip php7.4-gd php7.4-mbstring php7.4-curl php7.4-xml php7.4-bcmath
```

Untuk melihat modul-modul yang telah terinstal
```
php -m
```

#### Konfigurasi
Tambahkan script dibawah ini ke file konfigurasi nginx yang sebelumnya dibuat **(/etc/nginx/sites-enabled/)**
> Tambahkan `index.php`, menjadi 
```
index index.php index.html index.htm;
```
> Tambahkan juga script dibawah ini
```
location ~ \.php$ {
     include snippets/fastcgi-php.conf;
     fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
}
```

#### Testing
Untuk menguji konfigurasi PHP yang telah diatur, buat PHP script dengan fungsi **phpinfo()** *(atau fungsi PHP lain)* pada file index.php
Contoh :
```
<?php
    echo 'Hello World!';
?>
```


***


# Install Database Server

### MySQL
> MySQL adalah sebuah DBMS (Database Management System) menggunakan perintah SQL (Structured Query Language) yang banyak digunakan saat ini dalam pembuatan aplikasi berbasis website.

#### Instalasi MySQL
```
sudo apt install mysql-server
```
Untuk menjalankan SQL 
```
sudo systemctl start mysql.service
```

#### Konfigurasi MySQL
```
sudo mysql_secure_installation
```

> Untuk masuk ke MySQL
```
mysql -u root
```

#### Membuat User MySQL dan mengatur privileges
```
CREATE USER 'username'@'host' IDENTIFIED WITH BY 'password';
```
> **contoh** : `CREATE USER 'bambang'@'%' IDENTIFIED BY 'inipasswordnya';`

Untuk mengatur privileges user
```
GRANT PRIVILEGE ON database.table TO 'username'@'host';
```

#### Mengamankan nginx dengan Let’s Encrypt
1. Instalasi Certbot
> Certbot adalah sertifikat SSL gratis yang disediakan oleh Let’s Encrypt
```
sudo apt install certbot python3-certbot-nginx
```

2. Memperoleh sertifikat SSL
```
sudo certbot --nginx -d example.com -d www.example.com
```


***


#
