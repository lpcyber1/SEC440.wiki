## VM Setup
### AD01
* Initially DNS server will be 10.0.5.2 but after forest is created set it to 10.0.5.5

![image](https://github.com/user-attachments/assets/76653b69-625c-4a48-a6df-484f5f8b100f)

### FS01
* Used `sconfig` to set these and join domain

![image](https://github.com/user-attachments/assets/be6baacb-f00f-4c58-b20f-b60c6374ee48)

### WKS1

![image](https://github.com/user-attachments/assets/a464dcef-fde1-4b78-96ad-8e86b44d2dfe)

## DNS/ADDS Setup
* Added ADDS and DNS server features in Server Manager to AD01 along with the management tools needed. 

![image](https://github.com/user-attachments/assets/89441cfb-2dcc-479f-b1a2-93f13075a23b)

* Promoted AD01 to a Domain Controller and created a new forest with the lookup name `liam.local`

![image](https://github.com/user-attachments/assets/1eb37d7c-ba35-4298-817f-4a6f703eec2f)

* Created a domain admin and a standard domain user account as well in Active Directory Users and Computers

## DHCP Setup
* Added DHCP server features and managing tools to AD01 in Server Manager. Created a scope for my LAN (10.0.5.0/24) between .150 - .200
* Scope options

![image](https://github.com/user-attachments/assets/73a1e8db-e05a-40dc-bd82-c67fa04b689e)

## Installing and Setting up Windows Admin Center on FS01
* From WKS1 I browsed to the download page and downloaded the MSI for WAC. I used scp to send it over to FS01.

![image](https://github.com/user-attachments/assets/fa6caec6-b67e-41f0-81e8-cf0e5f5b25b2)

![image](https://github.com/user-attachments/assets/1408a2d4-9094-481f-bc33-c62b037f244c)

* Ran the installer 

![image](https://github.com/user-attachments/assets/4d0362aa-fe53-40fc-9d7f-295bc4429f5b)

![image](https://github.com/user-attachments/assets/9f0a6652-459f-434b-a1f6-d2ebd9217418)

* Browsed to it in WKS1. It prompts for a sign-in from the browser as well. So I signed in as my Domain Admin

![image](https://github.com/user-attachments/assets/f8efa08e-ff9d-4347-bba9-85c946b819c2)

## Deliverables
* Deliverable 1. Screenshot similar to the one below, showing three of your windows systems.

* Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS Provide screenshots similar to the two below.

* Deliverable 3. Figure out how to invoke a remote powershell session with AD01 (MGMT01 in screenshot)

* Deliverable 4: Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC.

