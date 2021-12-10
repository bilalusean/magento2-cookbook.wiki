Pull below docker images as per Magento 2.4.3 system requirements.

    docker pull ubuntu:20.04
    docker pull mysql:8.0
    docker pull elasticsearch:7.9.3

Create a docker network

    docker network create bilal-local-development-network --subnet=172.18.0.0/16

Run elasticsearch docker container
    
    docker run -d --name elasticsearch793 --net bilal-local-development-network --ip 172.18.0.2 -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" elasticsearch:7.9.3

Run Mysql docker container

    docker run --name mysql80 -v /docker-local-setup/mysql80/mysql:/etc/mysql --net bilal-local-development-network --ip 172.18.0.3 -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -d mysql:8.0

Create Magento Mysql User, log in as the root user, and run the below Mysql commands.

    CREATE USER 'magento'@'%' IDENTIFIED BY 'magento'
    GRANT ALL PRIVILEGES ON *.* TO 'magento'@'%'
    FLUSH PRIVILEGES
    CREATE database m243p1

Run **apache + php** container

Before run the below command please download the Magento 2.4.3 zip file from [Magento download page](https://magento.com/tech-resources/download) and extract zip file in `/var/www/html/magento-default-setup/m243p1`
   
    docker run -it -d --name m243p1 -v /var/www/html/magento-default-setup/m243p1:/var/www/html --net bilal-local-development-network --ip 172.18.0.4 -p 80:80 -p 443:443 --privileged ubuntu:20.04

Install apache and PHP in the above created **m243p1** container.

Enter into docker shell.

    docker exec -it m243p1 bash

Install apache and php 7.4

    apt update
    apt install apache2
    apt-get install -y software-properties-common
    add-apt-repository ppa:ondrej/php
    apt-get update
    apt install php7.4 libapache2-mod-php7.4 php7.4-common php7.4-gmp php7.4-curl php7.4-soap php7.4-bcmath php7.4-intl php7.4-mbstring php7.4-xmlrpc php7.4-mysql php7.4-gd php7.4-xml php7.4-cli php7.4-zip
    php -v
    a2enmod php7.4
    a2enmod rewrite
    service apache2 restart

Install composer 2 latest version

    cd /tmp/
    php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
    php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
    php composer-setup.php
    php -r "unlink('composer-setup.php');"
    mv composer.phar /usr/bin/composer
    composer --version

Install VIM editor or Nano

    apt install vim

Configure Apache2

**vi /etc/apache2/sites-available/magento.default.m243p1.conf**

    <VirtualHost *:80>
        ServerAdmin xxxxxxx@xxxxxxxx.com
        ServerName magento.default.m243p1
        ServerAlias magento.default.m243p1
        DocumentRoot /var/www/html/pub
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
        <Directory /var/www/html/pub>
                    Options Indexes FollowSymLinks MultiViews
                    AllowOverride All
                    Order allow,deny
                    allow from all
        </Directory>
    </VirtualHost>

Enable new vhost configuration

    a2ensite magento.default.m243p1
    service apache2 restart

Install Magento 2 via command line

    cd /var/www/html/
    php bin/magento setup:install --base-url=http://magento.default.m243p1/ --db-host=172.18.0.3 --db-name=m243p1 --db-user=magento --db-password=magento --admin-firstname=Magento --admin-lastname=User --admin-email=user@example.com --admin-user=admin --admin-password=admin123 --language=en_US --currency=USD --timezone=America/Chicago --use-rewrites=1 --search-engine=elasticsearch7 --elasticsearch-host=172.18.0.2 --elasticsearch-port=9200

Set permission (777 permission is not recommended for production)

    chmod -R 777 var/ generated/ pub/

The successful installation looks like the below screenshot:

![Successful Magento 2.4.3 Command Line Installation](https://i.ibb.co/KwC1GKm/image.png)

After that add the below entry in the local /etc/hosts file

    172.18.0.4 magento.default.m243p1

Now we can able to see the frontend

![Frontend Default Magento 2.4.3 with sample data](https://i.ibb.co/bJ1Sx8H/image.png)