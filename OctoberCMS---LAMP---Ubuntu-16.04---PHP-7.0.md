### Install composer
```
sudo apt-get update
sudo apt-get install curl php-cli php-mbstring git unzip php7.0-xml php-mbstring php7.0-curl php7.0-zip composer
```

### Make swap (memory issues)
```
/bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=1024
/sbin/mkswap /var/swap.1
/sbin/swapon /var/swap.1
```

### Install OctoberCMS
```
cd /var/www/ && rm -rf html/ && composer create-project october/october html
cd html/
cat ~/.digitalocean_password (copy password)
php artisan october:install
cd ../ && sudo chown -R root:www-data html && sudo chmod -R 775 html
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
