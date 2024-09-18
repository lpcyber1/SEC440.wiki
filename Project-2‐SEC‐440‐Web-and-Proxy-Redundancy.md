# Project Plan
1. Get networking set up for each VM (Web02, HA1, and HA2)
2. Set up httpd on Web02 and create web page
3. HAProxy Setup
4. KeepAlived for HAProxy
5. Set up DNS and NAT
6. Update/Config anything else in case of errors

# VM Setup

## Web02 Setup

* Networking

![image](https://github.com/user-attachments/assets/3018930f-00c2-4125-87db-c9e5f98fda9e)

* HTTPD 

![image](https://github.com/user-attachments/assets/96835211-387a-4e2c-9ed8-6e7ae1e2c2a1)

![image](https://github.com/user-attachments/assets/6a3eff4f-c4d2-4b79-854d-11c93947c4e0)

* Firewall

![Screenshot 2024-09-15 145125](https://github.com/user-attachments/assets/0b70aaea-79b3-4d3a-8644-e17829ced298)

## HA1 and HA2 Setup

* HA1 Networking

![image](https://github.com/user-attachments/assets/2a38c9e2-d595-41b1-8e4c-be927fc72f72)

* HA2 Networking

![image](https://github.com/user-attachments/assets/4056945d-d12b-47c0-a35f-f40657827e63)

## HAProxy Setup

* Install

![image](https://github.com/user-attachments/assets/00804f4c-97d4-4a04-a6c5-50f4e54c5a99)

* Edit haproxy environment file

![image](https://github.com/user-attachments/assets/48e36f73-2624-4a10-b676-38a7220c8f20)

* Add these lines to the `/etc/haproxy/haproxy.cfg` on HA1 and HA2

![image](https://github.com/user-attachments/assets/300217da-44b4-43f5-bc50-945a8b5a6f0a)

* Restart service

![image](https://github.com/user-attachments/assets/adcc512a-f867-4072-a2d8-b1ad98732e26)

## KeepAlived Setup

* Install 

![image](https://github.com/user-attachments/assets/ffba12cf-f2e2-4457-9665-5ba5819d29a9)

* HA1 Config file

![image](https://github.com/user-attachments/assets/a7df343d-86a9-414c-9e05-e0f93365942b)

* HA2 Config File

![image](https://github.com/user-attachments/assets/333d98ee-d53f-483f-9811-5730102b12f8)

* Restart service

![image](https://github.com/user-attachments/assets/c5f8e803-2cd3-4a86-a4b8-9fcd7a640930)

## NAT for OPT Setup

* Change address for NAT destination rule on vyos01 and vyos02

![image](https://github.com/user-attachments/assets/b3fd67e6-26e2-4847-b739-3c64337774a3)

# Deliverables

* Video for testing 
[Project 2 - Web and Proxy Redundancy](https://drive.google.com/file/d/16ETFwo7Cphf6BQTypYlypaCQpgryPbY4/view?usp=sharing)

