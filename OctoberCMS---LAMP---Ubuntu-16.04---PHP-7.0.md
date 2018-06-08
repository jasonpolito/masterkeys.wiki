### Install composer
```
sudo apt-get update
sudo apt-get install curl php-cli php-mbstring git unzip php7.0-xml php-mbstring php7.0-curl php7.0-zip
cd ~
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

### Enable rewrite
```
sudo a2enmod rewrite
sudo service apache2 restart
```

### LetsEncrypt SSL
```
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-apache
sudo certbot --apache -d example.com -d www.example.com
sudo certbot renew --dry-run
```