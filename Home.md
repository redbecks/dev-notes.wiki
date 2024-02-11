# Dev Workspace

## Install Docker Desktop
[Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Install PHP
- Current Version 8.3
```
sudo dpkg -l | grep php | tee packages.txt
sudo add-apt-repository ppa:ondrej/php # Press enter when prompted.
sudo apt update
sudo apt install php8.2 php8.3-cli php8.2-{bz2,curl,mbstring,intl}
php -v
```

## Install Composer
```
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
sudo composer self-update
composer -v
```

## Create new Laravel project (Sail)
### Windows (WSL2)
```
curl -s https://laravel.build/example-app | bash
cd example-app
./vendor/bin/sail up
```
[http://localhost](http://localhost)
### MacOS
```
curl -s "https://laravel.build/example-app" | bash
cd example-app
./vendor/bin/sail up
```
[http://localhost](http://localhost)


