# VM Setup

## U1 Setup

![image](https://github.com/user-attachments/assets/a520cafa-7d9b-4c46-be2a-7ab43bb4c910)

## U2 Setup

![image](https://github.com/user-attachments/assets/b2fbdd5b-7fd9-4f61-8209-328a83a739fd)

## U3 Setup

![image](https://github.com/user-attachments/assets/d49f102b-147d-4135-865b-9fe6602bd6f1)

## HAProxy Setup
* Edit your `/etc/haproxy/haproxy.cfg` to reflect the following to bind your galera cluster to a virtual IP

![image](https://github.com/user-attachments/assets/07ec9eb5-81a3-4d6b-b49f-86cf11407090)

## MariaDB and Galera Setup
* Following [MariaDB 10.6 : Install](https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=1) and [MariaDB 10.6 : Galera Cluster](https://www.server-world.info/en/note?os=Ubuntu_22.04&p=mariadb&f=5)

* **Note: I ran the install as `root`**
* `apt install -y mariadb-server`
* `nano /etc/mysql/mariadb.conf.d/50-server.cnf` to check default charset

![image](https://github.com/user-attachments/assets/e42f2033-b156-4aa9-94de-af0d6e8c065e)

* `mysql_secure_installation` 
* **Answers to install**

`Switch to unix_socket authentication [Y/n] n`

`Change the root password? [Y/n] y`

`Remove anonymous users? [Y/n] y`

`Disallow root login remotely? [Y/n] n`

`Remove test database and access to it? [Y/n] y`

`Reload privilege tables now? [Y/n] y`

* On u1: `systemctl stop mariadb` then `nano /etc/mysql/mariadb.conf.d/50-server.cnf`
* Add the following to the bottom of the file and comment out `127.0.0.1`

![image](https://github.com/user-attachments/assets/f5d6fdff-df5a-4a1c-bcaf-032ec131a0d5)

* `galera_new_cluster`
* `nano /etc/mysql/mariadb.conf.d/50-server.cnf` again to add the other nodes

![image](https://github.com/user-attachments/assets/bd33b0e0-6ab5-4f5b-a92c-bc3437f1beab)

* On u2 and u3 as root, `apt install -y mariadb-server` and run `mysql_secure_installation` answering the questions the same as before

* Then `nano /etc/mysql/mariadb.conf.d/50-server.cnf`
* u2 config

![image](https://github.com/user-attachments/assets/0df862de-5f09-4918-95e2-52a67eed49c0)

* u3 config

![image](https://github.com/user-attachments/assets/bc58522e-9188-441d-93f8-3fc0dde4277d)

* To check if each have joined the galera cluster run

![image](https://github.com/user-attachments/assets/a4b6e516-262e-4dfa-9eae-157592f137a0)

## Wordpress Setup
* Following this [guide](https://www.tecmint.com/install-wordpress-on-rocky-linux/) to install Wordpress to Web01 and Web02

* First on Web01 and Web02 `sudo dnf install install php-gd php-soap php-intl php-mysqlnd php-pdo php-pecl-zip php-fpm php-opcache php-curl php-zip php-xmlrpc wget`

* Head over to u1 (everything will sync to u2 and u3) and set up the wordpress user/database

* As root, `mysql` then `CREATE DATABASE wordpress;` 

* Create the wordpress user with `CREATE USER 'wordpress_user'@'10.0.5.%' IDENTIFIED BY 'password;` so anyone in the LAN can access

* Also run this again to add a user for the OPT network `CREATE USER 'wordpress_user'@'10.0.6.%' IDENTIFIED BY 'password;`

* Grant access with `GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress_user'@'10.0.5.%';`

* Again for OPT `GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress_user'@'10.0.6.%';`

* Finally `FLUSH PRIVILEGES;`

* On Web01 and Web02 download the latest version with `cd /var/www/` and `wget https://wordpress.org/latest.tar.gz` then extract it with `sudo unzip latest.zip`

* Move all of the wordpress files into the `html` directory with `sudo mv wordpress/* /var/www/html/`

* Configure Apache for wordpress adding the following with `sudo nano /etc/httpd/conf.d/wordpress.conf`

![image](https://github.com/user-attachments/assets/ebe5dfb5-813c-4c43-a38d-c29d68759d83)

* Restart httpd with `sudo systemctl restart httpd` and enable it if you haven't already

* Configure SELinux for wordpress with the following commands on web01 and web02

`sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/html(/.*)?"`

`sudo restorecon -Rv /var/www/html/`

`sudo setsebool -P httpd_can_network_connect_db 1`

* Configure wordpress to use the galera cluster by running `sudo cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php`

* Edit the `wp-config.php` file accordingly on web01 and web02

![image](https://github.com/user-attachments/assets/e7fcc722-5da9-487b-8751-0b1e60fe9d63)

* Make sure to restart any services like httpd and haproxy to stage changes made

* Finally head over to xubuntu-lan and browse to both your web01 and web02 IPs and finish the wordpress install in the web ui. You should end up at your dashboard after signing in

![image](https://github.com/user-attachments/assets/0e586426-e5bd-43a6-9a03-b705fec05d4f)

## RSync Setup on Web01 
* In order to synchronize wordpress content we will utilize `rsync` from Web01 to Web02

* First install with `sudo dnf install rsync` if it isn't installed already

* Then run `rsync -avz /var/www/html/wp-content/ liam@10.0.5.101:/var/www/html/wp-content/`

* Run `crontab -e` and add `*/2 * * * * rsync -avz /var/www/html/wp-content/ liam@10.0.5.101:/var/www/html/wp-content/` to the file to run rsync every 2 minutes to keep files synchronized across wordpress

![image](https://github.com/user-attachments/assets/e1c2702c-8b21-4b55-a201-740dbecb54c0)

# Deliverable
* Link to video