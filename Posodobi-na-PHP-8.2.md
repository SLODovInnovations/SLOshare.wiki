ℹ️ Posodobi na PHP 8.2

```
sudo apt update
```
```
sudo apt -y upgrade
```

Po vsaki nadgradnji je pomemben ponovni zagon.

```
sudo systemctl reboot
```

Po nekaj minutah SSH nazaj v vaš strežnik

```
sudo apt update
```
```
sudo apt install lsb-release ca-certificates apt-transport-https software-properties-common -y
```
```
sudo add-apt-repository ppa:ondrej/php
```

Ko boste pozvani, da dodate repozitorij, pritisnite tipko enter

```
sudo apt update
```
```
sudo apt install php8.2
```
```
sudo apt-get install -qq curl debconf-utils php-pear php8.2-curl php8.2-dev php8.2-gd php8.2-mbstring php8.2-zip php8.2-mysql php8.2-xml php8.2-fpm php8.2-intl php8.2-bcmath php8.2-cli php8.2-opcache
```
```
sudo service apache2 stop
```
```
sudo apt remove apache2
```

Nato uredimo NGINX za uporabo novega PHP 8.2

```
sudo nano /etc/nginx/sites-available/default
```

Najdi `fastcgi_pass unix:/var/run/php/***.sock;`

`***` bo večinoma ime vašega spletnega mesta, SLOshare ali php8.1

Zamenjati `fastcgi_pass unix:/var/run/php/***.sock;` z `fastcgi_pass unix:/var/run/php/php8.2-fpm.sock;`.

Shrani in zapusti.

Testna konfiguracije `sudo nginx -t`

*Če se nisi zamočil, boš videl

```
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```
sudo systemctl restart nginx
```
```
sudo systemctl restart php8.2-fpm
```

```
sudo systemctl stop php8.1-fpm
```
```
sudo apt purge '^php8.1.*'
```
```
sudo apt autoremove
```

Zdaj bi morali izvajati PHP8.2 in to lahko potrdite tako, da preverite nadzorno ploščo osebja.

OPOMBA: Če ste prilagodili PHP 8.1, jih boste morali znova uporabiti za nove konfiguracije PHP 8.2.
```
sudo nano /etc/php/8.2/fpm/pool.d/www.conf
```
```
sudo nano /etc/php/8.2/fpm/php.ini
```