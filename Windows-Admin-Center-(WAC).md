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
* Ran the command on the Microsoft website about WAC `
## Deliverables
* Deliverable 1. Screenshot similar to the one below, showing three of your windows systems.

* Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS Provide screenshots similar to the two below.

* Deliverable 3. Figure out how to invoke a remote powershell session with AD01 (MGMT01 in screenshot)

* Deliverable 4: Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC.

