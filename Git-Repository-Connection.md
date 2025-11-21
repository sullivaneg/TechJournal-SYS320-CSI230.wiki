# Overview
In this lab we will be connecting our Git Repository to both our Ubuntu and Windows VM's. 


***
# Windows
### Step 1: Sign into Proxmox Windows VM
### Step 2: Download and install Git
> 1. <img width="936" height="421" alt="image" src="https://github.com/user-attachments/assets/c125ef5a-8364-4df4-81e8-8bd391a63209" />    
>     
> 2. Make sure Git Bash is checked   
>    
> <img width="495" height="348" alt="image" src="https://github.com/user-attachments/assets/2247c31f-79fd-487b-b7a1-5cfe350f4399" />    
>    
> 3. Choose default editor for Git (I like Vim sue me)      
>      
> <img width="498" height="204" alt="image" src="https://github.com/user-attachments/assets/6891392a-ef43-4e24-ac5c-d7fb6f568a1e" />     
>    
> 4. Allow Git from the command line and also from 3rd-party software     
>    
> <img width="495" height="351" alt="image" src="https://github.com/user-attachments/assets/13eeef15-3343-4a1d-a9f3-a2fc04df2323" />      
>    
> 5. Continue with defaults and install    
>    

### Step 3: Clone your repository
> 1. Check your present working directory '''pwd'''    
>    
> 2. Navigate to your github in a web browser    
>    
> 3. Git Clone    
>    
> <img width="948" height="579" alt="image" src="https://github.com/user-attachments/assets/0c479fdb-0e5b-47c3-bf49-37e0da2b8293" />    
>    
> 4. cd into githup repo    
>    
> <img width="516" height="73" alt="image" src="https://github.com/user-attachments/assets/892c6448-3df2-4e34-ac06-e3be4b92044e" />    
>    

### Step 4: Make first file
> 1. Create a new folder and put a file in it    
>     
> <img width="545" height="163" alt="image" src="https://github.com/user-attachments/assets/3fbcf73f-b739-4852-83c3-b3b7281fa71e" />    
>    
> <img width="459" height="117" alt="image" src="https://github.com/user-attachments/assets/6852360a-7191-4c31-917d-4b0dbc43642e" />    
>   

### Step 5: Add, add identity, commit, push
> 1. git add, git commit, git config    
>    
> <img width="598" height="388" alt="image" src="https://github.com/user-attachments/assets/7a77694b-50d9-4585-893d-3e08fad778bd" />    
>    
> 2. git push    
>     
> <img width="508" height="279" alt="image" src="https://github.com/user-attachments/assets/86336817-41ff-4fc2-a4c0-69de9f965287" />    
> 

***
# Ubuntu

## Install Git
<img width="952" height="442" alt="image" src="https://github.com/user-attachments/assets/b2ec81a4-d4e4-42f3-84cd-32a540468fdd" />


# Authentication Github without password
### Using SSH
1. ```ssh-keygen -t rsa -b 4096 -C "emma.sullivan@mymail.champlain.edu"```
2. Copy the SSH public key ```cat ~/.ssh/id_rsa.pub```
3. Go to GitHub and add a new SSH key
4. ```git remote set-url origin git@github.com:sullivaneg/TechJournal-SYS320-CSI230.git```



