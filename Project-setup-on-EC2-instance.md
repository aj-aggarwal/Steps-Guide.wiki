## Install Apache2. 
### Run the following command to install Apache2.
> - sudo apt update
> - sudo apt install apache2
> - apache2 -version
> - sudo ufw allow 'Apache Full'
> - sudo systemctl status apache2

### Install PHP8
> - sudo add-apt-repository ppa:ondrej/php
> - sudo add-apt-repository ppa:ondrej/apache2
> - sudo apt install php8.0

### Install PHP extensions:
> - sudo apt install php-common php-mysql php-cgi php-mbstring php-curl php-gd php-xml php-xmlrpc php-pear
> - sudo apt install zip unzip php-zip

### Install PHP mongoDb extension
> - sudo apt-get install php8.0-mongo
> - php -v

### Install MongoDB:
* Add the MongoDB GPG key to your system using the following command:
> - sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 9DA31620334BD75D9DCB49F368818C72E52529D4
* Once the key is imported, add the MongoDB repository with:
> - sudo add-apt-repository 'deb [arch=amd64] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/4.0 multiverse'
* Update the packages list and install the mongodb-org meta-package by typing:
> - sudo apt update
> - sudo apt install mongodb-org
* Once the installation is completed, start the MongoDB daemon and enable it to start on boot by typing:
> - sudo systemctl start mongod
> - sudo systemctl enable mongod
* To verify whether the installation has been completed successfully, we will connect to the MongoDB database server using the mongo tool and print the connection status:
> - mongo --eval 'db.runCommand({ connectionStatus: 1 })'
* Creating Administrative MongoDB User 
> - mongo
> - use admin
> - db.createUser(
* Update 'username' and 'password' in the command
> - db.createUser({ user: "username", pwd: "password", roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]})
> - exit;
> - sudo systemctl restart mongod

### Install composer:
> - curl -sS https://getcomposer.org/installer | php
> - sudo mv composer.phar /usr/local/bin/composer

### Install git:
> - sudo apt install git

### Install nodejs and npm
> - curl -sL https://deb.nodesource.com/setup_17.x | sudo -E bash -
> - sudo apt-get install -y nodejs
> - npm install -g npm@latest

* Now all dependencies have been installed. So start project setup.

## Project setup
* Update permissions for work directory
> - sudo chown -R $USER /var/www
* Move to work directory
> - cd /var/www/html/
* git clone from the repository here
* Update permissions for the project directory
> - sudo chown -R www-data:www-data prosal/
> - sudo chmod -R 775 prosal/
* Move into project directory and run "composer install"
> - cd prosal
> - composer install
* Create .env file
> - cp .env.example .env 
> - php artisan key:generate
* Edit .env and update database credentials
> - npm i
> - Run "npm run dev"

### Create virtual host file:
* Create a new virtual host file:
> - sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/dev.prosal.com.conf
* Open virtual host file in edit mode and write content like following:
> - sudo nano /etc/apache2/sites-available/dev.prosal.com.conf
* Update the configurations like this:
```
<VirtualHost *:80>

        ServerName dev.prosal.io
        DocumentRoot /var/www/html/prosal/public

        <Directory />
                Options FollowSymLinks
                AllowOverride None
        </Directory>
        <Directory /var/www/html/prosal/>
                AllowOverride All
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        LogLevel warn
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```
### Enable virtual host file:
> - sudo a2ensite dev.prosal.com.conf
> - sudo a2dissite 000-default.conf
> - sudo a2enmod rewrite
> - sudo systemctl restart apache2

* Update api.js and .env files with public IP or domain

### Optional steps if needed
* Update project storage directory permission
> - sudo chmod -R 777 storage

** Now project will be accessbile using ec2 instance public IP **
