# Objective
Create basic PowerShell commands to perform tasks

***

## Deliverable 1: Write a PowerShell script that lists every process for which ProcessName starts with 'C'.
### Source: [Get-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-process?view=powershell-7.5)      
    
<img width="555" height="242" alt="image" src="https://github.com/user-attachments/assets/f0b562c9-214c-48af-aae0-ef769900145f" />    
   
### My Script    
    
<img width="879" height="200" alt="image" src="https://github.com/user-attachments/assets/783b0a18-1d8e-42bb-ac8d-54fff7777889" />
    
***

## Deliverable 2: Write a PowerShell script that lists every process for which the path does not include the string "system32"   
### Source: [Select-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/select-object?view=powershell-7.5)      
     
<img width="560" height="369" alt="image" src="https://github.com/user-attachments/assets/1df199e7-9ec8-4b4b-9965-bce4caa904ef" />
    
### My Script:      
    
<img width="922" height="474" alt="image" src="https://github.com/user-attachments/assets/cc40c032-a30d-4d22-9bfa-dcf9f31e72c0" />
    
***
## Deliverable 3: Write a PowerShell script that lists every stopped service, orders it alphabetically, and saves it to a csv file
### Find Stopped Services -- Source: [Get-Service](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service?view=powershell-7.5)     
    
<img width="540" height="261" alt="image" src="https://github.com/user-attachments/assets/26707d75-1e39-4dcd-bfc1-43eecbfc9aa6" />    
    
<img width="557" height="223" alt="image" src="https://github.com/user-attachments/assets/4a7e2c1e-114d-4b62-8c99-d8e87a79df48" />    
    
### Sort Alphabetically -- Source: [Sort-Object](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/sort-object?view=powershell-7.5)     
     
<img width="547" height="303" alt="image" src="https://github.com/user-attachments/assets/e12228db-4e6a-4c5f-a824-5e23053bd1b6" />      
    
* Default is to sort by name

### Save to a CSV file -- Source: [Export-Csv](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/export-csv?view=powershell-7.5)     
    
<img width="553" height="452" alt="image" src="https://github.com/user-attachments/assets/6531211e-d572-4894-b6e4-2a81621f1369" />     

### My Script:    

<img width="548" height="364" alt="image" src="https://github.com/user-attachments/assets/579d7969-4363-469b-bf3c-304e40f56ae4" />
 
    
***
## Deliverable 4: 
Write a PowerShell script that 
     a) If an instance of it is not running already, it starts Google Chrome web browser and directs it Champlain.edu
     b) If an instance is already running, stops it

### Start a new instance of a process --- Source: [Start-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process?view=powershell-7.5)     
    
<img width="632" height="403" alt="image" src="https://github.com/user-attachments/assets/44995091-6209-47f4-9fee-7f64f532a355" />    
   

### -Argument List     
    
<img width="616" height="408" alt="image" src="https://github.com/user-attachments/assets/b754e95b-8a88-42b6-a303-1589abed001f" />    
    
### Stopping the Process if it exists -- Source: [Stop-Process](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/stop-process?view=powershell-7.5)     
    
<img width="613" height="347" alt="image" src="https://github.com/user-attachments/assets/e9ec82a4-8607-4cfb-ab0f-4fedbe919ca0" />
    
### Id is default but we're going to go by ProcessName
    
<img width="592" height="271" alt="image" src="https://github.com/user-attachments/assets/eeaa15d9-711e-47c3-a066-c7d90190c9a9" />
    
### My Script:     

<img width="956" height="531" alt="image" src="https://github.com/user-attachments/assets/d9f8360d-3557-44b5-9478-dee453db1e90" />





 


