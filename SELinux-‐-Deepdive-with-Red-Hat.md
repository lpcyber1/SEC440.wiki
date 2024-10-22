## Guided lab #1 
* Changed selinux setting to permissive
![image](https://github.com/user-attachments/assets/d7653c5d-c7cc-46c1-929f-e9c48f636466)

* Changed it back to enforcing
![image](https://github.com/user-attachments/assets/599252c2-82a7-4c63-9bec-c8ff3582cfa3)

* Rebooted to check setting again
![image](https://github.com/user-attachments/assets/7011c9d6-003a-4afc-9c12-ff8ba5ae7af6)

![image](https://github.com/user-attachments/assets/be3d8dfa-deab-4393-afce-d38a38d1ec86)

## Guided lab #2
* Start lab
![image](https://github.com/user-attachments/assets/120a84ed-16fd-4bae-b67e-c1f3991a8b75)

* Made custom directory and index file
![image](https://github.com/user-attachments/assets/4af37f89-382e-407d-8948-f7fa62435cb6)

* Edit http.conf file
![image](https://github.com/user-attachments/assets/b9585f99-6dc2-4a3e-87ed-ee1371585b25)

* Enabled httpd
![image](https://github.com/user-attachments/assets/b3fd00fe-1c42-4726-bf0b-38bd46f0048a)

* No permissions
![image](https://github.com/user-attachments/assets/e735a279-48e0-469b-bc74-e5aed4359ca7)

* Added permissions
![image](https://github.com/user-attachments/assets/5c5d1d36-1b83-4029-9623-03fc6aae13b1)

* Browsed to the page
![image](https://github.com/user-attachments/assets/e64c5d92-192f-4dba-86d6-509edc26c657)

![image](https://github.com/user-attachments/assets/019330db-63b7-47ef-8804-6a608ff3c609)

## Guided lab #3
* Started lab
![image](https://github.com/user-attachments/assets/7bcce7ca-2774-412e-a4de-5d046560d787)

* Edited Apache feature for editing content from home directory
![image](https://github.com/user-attachments/assets/ff51e12c-e11b-43bc-87dd-21c46ff9955f)

* Created student index.html file
![image](https://github.com/user-attachments/assets/919b9377-4241-4edc-bd64-21e48e1b2e28)

* Edited permissions for home directory
![image](https://github.com/user-attachments/assets/9e74606a-dc40-4d40-af31-b9352146c741)

* No access
![image](https://github.com/user-attachments/assets/7cf9d6d4-7d90-4019-9bcb-c910fc269df9)

* Changed selinx settings to allow access
![image](https://github.com/user-attachments/assets/91a5a7a5-08ac-4f8d-bb12-026f636a071d)

* Allowed access
![image](https://github.com/user-attachments/assets/3933c21c-e737-4d31-9195-5767d7ed5d0c)

![image](https://github.com/user-attachments/assets/3a1cf25a-5f42-4281-a876-82e9522f4bd2)

## Guided lab #4
* Started lab
![image](https://github.com/user-attachments/assets/a39b2f62-281c-41bb-b597-7866118ed73a)

* No access

![image](https://github.com/user-attachments/assets/67f6e4a9-e49b-4a6a-abf1-fd76b6d90992)

* Found error and command to run 
![image](https://github.com/user-attachments/assets/03b8e4f7-692b-4986-b6b0-9fdb40eb9749)

* Set selinux properly to allow access
![image](https://github.com/user-attachments/assets/77da1822-c081-4ed6-a088-a29810fa2cee)

![image](https://github.com/user-attachments/assets/c2711790-b6e7-4a21-98f3-1ffdb7a66716)

* Access 
![image](https://github.com/user-attachments/assets/0fbe2b51-dd09-4cc4-a9e6-f59749eecdc8)

![image](https://github.com/user-attachments/assets/f845df14-9428-4a86-b550-4a06c236ded2)

## Module Lab
* Started lab, no permissions 
![image](https://github.com/user-attachments/assets/1035864f-0f68-4e86-ad12-4c134dda7e34)

* Finding reason, and latest instance of error with `less /var/log/messages` and searching for `sealert`
![image](https://github.com/user-attachments/assets/fa403714-88ee-47c4-8304-631df7c6ba50)

* Ran the proper commands to add access so httpd content can be served
![image](https://github.com/user-attachments/assets/acdc74b6-bb7a-4edf-92a8-8dc5ff28ce24)

* Have access
![image](https://github.com/user-attachments/assets/33d34811-f425-4298-9fdf-5478c7cb30f0)

* Grade 
![image](https://github.com/user-attachments/assets/d288e448-b8b3-44fe-a739-82650d4968e8)

## Reflection
* I feel like this was a great lab for many reasons. I haven't had many issues with selinux permissions or erros from it in general in previous classes. This was the first class where I had to change things with it so it is great experience to understand how to track down errors it could have through logs. I also got to see other selinux content outside of relation to this lab within my system specifically other settings related to it. So I have an idea of what selinux could hold in the future.