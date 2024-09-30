# VM Setup

## U1 Setup

![image](https://github.com/user-attachments/assets/a520cafa-7d9b-4c46-be2a-7ab43bb4c910)

## U2 Setup

![image](https://github.com/user-attachments/assets/b2fbdd5b-7fd9-4f61-8209-328a83a739fd)

## U3 Setup

![image](https://github.com/user-attachments/assets/d49f102b-147d-4135-865b-9fe6602bd6f1)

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

## Web Application Setup

# Deliverables