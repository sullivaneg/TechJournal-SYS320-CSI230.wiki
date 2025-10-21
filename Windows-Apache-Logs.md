# Objective
Write PowerShell scripts that parse Apache logs.

***
# Lab
## Download XAMPP
> 1. Install XAMPP from apachefriends.org
> 2. OK UAC warning
> 3. Select Apache + MySQL + PHP + phpMyAdmin
> 4. Finish Installing
> 5. Allow HTTP on Private and public networks
> 6. Start XAMPP -> Start Apache and MySQL

## Housekeeping
> 1. Open a web browser and go to http://localhost
> 2. Navigate to "c:\xampp\htdocs" and delete everything
> 3. Create index.html      
>     
> <img width="425" height="317" alt="image" src="https://github.com/user-attachments/assets/f951ae6e-ebb0-4483-8578-7db87122273e" />    
>     
> 4. Create page1, page2, and page3 like below:    
>    
> <img width="427" height="295" alt="image" src="https://github.com/user-attachments/assets/6ae0a635-b614-43bb-9983-4954e6310c93" />      
>    

## Create some logs
> 1. Find Ip and navigate to it in your web browser.
> 2. Navigate to each of your page links at least one.
> 3. Try to access a page that doesn't exist at least 5 times.
> > i.e) 10.0.17.39/Zelda
> 4. Connect to your ubuntu VMs and create 5 404s

## Inspecting Apache Logs
### Housekeeping
* Start Windows PowerShell ISE as Administrator
* cd to c:\xampp\apache\logs

### Deliverable 2: List all Apache Logs
* Get-Content    

<img width="880" height="276" alt="image" src="https://github.com/user-attachments/assets/dade3ca8-81d5-4afc-9808-4f061a36925d" />     

### Deliverable 3: Display Last 5 Logs
* Source: [Get-Content](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-content?view=powershell-7.5)
* <img width="467" height="243" alt="image" src="https://github.com/user-attachments/assets/3c7963ba-a1b1-433c-beb6-8d82dc778d10" />    

<img width="880" height="237" alt="image" src="https://github.com/user-attachments/assets/80458763-e878-4690-8a5e-ae698d1550c5" />

### Deliverable 4: Display only logs that contain 404 (Not Found) or 400 (Bad Request)
<img width="882" height="271" alt="image" src="https://github.com/user-attachments/assets/0cd62f84-7f3b-4f5e-9130-008c2859017c" />

### Deliverable 5: Display only logs that contain 404 (Not Found) or 400 (Bad Request)
<img width="875" height="244" alt="image" src="https://github.com/user-attachments/assets/843a2553-1af8-43a2-bc53-70f375a27556" />

### Deliverable 6: From every file with .log extension in the directory, only get logs that contain the word 'error'
* Source: [about_Arrays](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_arrays?view=powershell-7.5)
     
<img width="885" height="279" alt="image" src="https://github.com/user-attachments/assets/42693ddf-e594-4c27-82e9-13fc8ea60f53" />

### Deliverable 7: 






