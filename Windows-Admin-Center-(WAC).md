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

![image](https://github.com/user-attachments/assets/1ede5025-cdf0-418c-8a35-c78ea5e223dd)

![image](https://github.com/user-attachments/assets/f8efa08e-ff9d-4347-bba9-85c946b819c2)

## Deliverables Setup
* For deliverable 2 I browsed to the extensions tab in WAC on WKS1 and added the DNS and Active Directory extensions in settings. 

![image](https://github.com/user-attachments/assets/ec877810-0c66-4488-8b9a-d3b27b314308)

* For deliverable 4 I went into AD01 and made a new group policy rule setting the following:
 
![image](https://github.com/user-attachments/assets/f625e6ae-fd79-4f67-b2e4-556180340eb9)

![image](https://github.com/user-attachments/assets/a8052516-dcf2-48b7-adf4-85d1e3a59ce3)

![image](https://github.com/user-attachments/assets/bd349694-61b6-455d-a993-03f4a9d71c83)
* Then ran `gpudate /force` and `winrm quickconfig` on WKS1

* To set up RDP for WKS1 I allowed it in the WAC settings and 

![image](https://github.com/user-attachments/assets/01675daa-59fa-4721-a3b9-af4d662d56a5)

## Deliverables
* Deliverable 1. Screenshot similar to the one below, showing three of your windows systems.

![image](https://github.com/user-attachments/assets/f6f67076-b679-4d68-86ca-ee123f9e9673)

* Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS Provide screenshots similar to the two below.

![image](https://github.com/user-attachments/assets/fef1ead3-23d7-4b76-9308-b7686c2f3039)

![image](https://github.com/user-attachments/assets/96a240d0-288e-4f77-ac58-4bbb151e5c66)

* Deliverable 3. Figure out how to invoke a remote powershell session with AD01 (MGMT01 in screenshot)

![image](https://github.com/user-attachments/assets/248aa4f3-1ff8-4bd4-99ec-40f5637fe8b2)

* Deliverable 4: Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC.

![image](https://github.com/user-attachments/assets/4b180505-79bf-4077-9d62-9923b2cf0285)

* Deliverable 5. Tech Journal. Provide a link to the technical documentation required to complete this lab. Depending on how you do this, this could really be just 2-3 commands on fs01 and 2-3 commands on your workstation. No reflection is required on this lab however you should think about the implications of WAC versus traditional remote administration. Is it more secure or just more convenient? **I think WAC can be very useful but at the same time you are opening up more ports and services like WinRM to be exploited by threat actors for a more convenient experience.**
