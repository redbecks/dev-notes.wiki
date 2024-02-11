# Dev Workspace

## Install Docker Desktop
[Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Install PHP
- Current Version 8.3
### Windows (WSL2)
First check if PHP is already installed
`php -v` `php8.2 -v` `php8.3 -v` or type `php` and press 2x TAB
It shoul'd be version 8.3 but 8.2 is also ok (EOL 9mo / 1y9mo)

If PHP is not installed:
```
sudo dpkg -l | grep php | tee packages.txt
sudo add-apt-repository ppa:ondrej/php # Press enter when prompted.
sudo apt update
sudo apt install php8.3 php8.3-cli php8.2-{bz2,curl,mbstring,intl}
php -v
```

## Install Composer
### Windows (WSL2)
```
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
sudo composer self-update
composer -v
```

## Create new Laravel project (Sail)
[Laravel installation](https://laravel.com/docs/10.x/installation)
[Laravel Sail](https://laravel.com/docs/10.x/sail)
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


