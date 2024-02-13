# Dev Workspace

## Install Docker Desktop
[Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Install PHP
- Current Version 8.3
First check if PHP is already installed
`php -v` `php8.2 -v` `php8.3 -v` or type `php` and press 2x TAB
It shoul'd be version 8.3 but 8.2 is also ok (EOL 9mo / 1y9mo)

### Windows (WSL2)
If PHP is not installed:
```
sudo dpkg -l | grep php | tee packages.txt
sudo add-apt-repository ppa:ondrej/php # Press enter when prompted.
sudo apt update
sudo apt install php8.3 php8.3-cli php8.2-{bz2,curl,mbstring,intl}
php -v
```

### MacOS
If PHP is not installed:
**Check if Homebrew is already installed**
```
brew -v
## or
brew help
```
**Install Homebrew if not installed**
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
**Update Homebrew if installed**
```
brew update
```

**Update PHP**
```
brew upgrade php
```

**Install PHP**
```
brew install php
```

## Install Composer
### Windows (WSL2)
```
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
sudo composer self-update
composer -V
```
### MacOS
```
curl -sS https://getcomposer.org/installer | php
mkdir -p /usr/local/bin
mv composer.phar /usr/local/bin/composer
chmod +x /usr/local/bin/composer
sudo composer self-update
composer -V
```

## Create new Laravel project (Sail)
[Laravel installation](https://laravel.com/docs/10.x/installation)
[Laravel Sail](https://laravel.com/docs/10.x/sail)
```
curl -s "https://laravel.build/example-app?with=mariadb,redis,meilisearch,mailpit" | bash
cd example-app
./vendor/bin/sail up -d
```
[http://localhost](http://localhost)

## Install Git if not

## Install git-flow
### Ubuntu
`apt-get install git-flow`

### MacOS
´brew install git-flow´

### Initial Git push
```
cd my/project
git commit -am "Initial commit"
git remote add origin git@github.com:username/Project-Name.git
git push -u origin main
```

### Prepare for development
```
git checkout -b develop
git push -u origin develop
```

### Setup git-flow
```
git flow init [-d]
# Which branch should be used for bringing forth production releases?
#    - develop
#    - main
# Branch name for production releases: [main]

# Which branch should be used for integration of the "next release"?
#    - develop
# Branch name for "next release" development: [develop]

# How to name your supporting branch prefixes?
# Feature branches? [feature/]
# Release branches? [release/]
# Hotfix branches? [hotfix/]
# Support branches? [support/]
# Version tag prefix? []
```

## First Steps in Laravel
### Database migration
```
php artisan migrate
```
##FAQ
### Open `http://localhost` shows permission error
**Temp fix**
- Tear down the containers `./vendor/bin/sail down`.
- Make sure you are using the Ubuntu user you intend to use `whoami`
- Add your Ubuntu user to the 'docker' group so you don't have to use sudo for Docker. `sudo usermod -a -G docker myusername`.
### There is an another webserver for http://localhost
**Add in the `.env`**
`APP_PORT=8080`