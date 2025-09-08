# Overview
The intent of this lab is to give us an introduction to PowerShell cmdlets and members by having us figure out a couple of commands. For this writeup I'm going to talk about what new commands I used and show the deliverable as an example. The second half of the write up will just be the Deliverables.

***

## Get-NetIPAddress 
* Source: [Get-NetIPAddress ~ Learn Microsoft (https://learn.microsoft.com/en-us/powershell/module/nettcpip/get-netipaddress?view=windowsserver2025-ps)     

<img width="650" height="440" alt="image" src="https://github.com/user-attachments/assets/b931d44a-7eae-4ff2-ad88-d1f480804d55" />    
    
* What it does: Gets the IP Address configuration
* ```-AddressFamily``` Specifies what kind of IP Address you're looking for -> ```-AddressFamily IPv4```    
> i.e: Deliverable 1     
>     
> <img width="623" height="95" alt="image" src="https://github.com/user-attachments/assets/4d30e903-a89d-4fbd-b572-7652a88b80d4" />      
>     
* ```Format-Table``` Displays the information in a table 
> i.e: Deliverable 6 (where we use it with a different Get-)    
>    
> <img width="625" height="100" alt="image" src="https://github.com/user-attachments/assets/6c9d819b-380c-4904-ae4e-49bf2217b149" />     
>    

## Get-WmiObject
* Source: [Get-WmiObject ~ Learn Microsoft](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-wmiobject?view=powershell-5.1)    
    
<img width="651" height="438" alt="image" src="https://github.com/user-attachments/assets/bba7b115-1a81-461c-b580-e19bf9419628" />     
     
* What it does: Gets instances of Windows Management Instrumentation (WMI) classes
* ```-List``` -> Displays a list of all of them, you can specify a class so it doesn't display every name registered in the WMI namespace, or you can use Where-Object to filter the results. 
> i.e) Deliverable 3    
>     
> <img width="621" height="166" alt="image" src="https://github.com/user-attachments/assets/9627f16a-7e19-4af4-ac25-8e1a594e74a1" />    
>     

## Sort-Object
* Source: [Sort-Object ~ Learn Microsoft](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/sort-object?view=powershell-7.5) 
     
<img width="654" height="287" alt="image" src="https://github.com/user-attachments/assets/49bd07ec-5ecd-4508-8c57-28fb341739df" />     
     
* What it does: Sorts object by property values
> i.e) Deliverable 4
>      
> <img width="622" height="197" alt="image" src="https://github.com/user-attachments/assets/770b6e3a-dd7e-44d1-87d0-954aae7fa965" />    
>     

## Get-CimInstance 







 





