# Objective

***

# Lab
## Step 1: Get the login and logoff Records
### Source: [Get-EventLog](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-eventlog?view=powershell-5.1)    
     
<img width="598" height="403" alt="image" src="https://github.com/user-attachments/assets/07a8789f-3395-409b-9376-8aad2728b403" />     
    
### My Script: 
<img width="988" height="385" alt="image" src="https://github.com/user-attachments/assets/31c2449f-17ef-4130-abd4-31cf1085ba5b" />

## Step 2: We will create an empty array. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.

### Part A: 
New object will have 4 properties for display:
1. Time: TimeGenerated obtained originally from event logs
2. Id: InstanceId obtained originally from event logs
3. Event: Depending on the the value of InstanceID it will be Logon or Logoff
4. User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs.

<img width="958" height="207" alt="image" src="https://github.com/user-attachments/assets/9a6e1923-c1db-4de3-94fe-17584ca63982" />     
    
<img width="427" height="70" alt="image" src="https://github.com/user-attachments/assets/8c0c202b-ec97-4db1-bd09-a65b5a96164c" />     
   
* replacement strings are a member of the Get-EventLog Object
* Source: [PSCustomObject](https://learn.microsoft.com/en-us/powershell/scripting/learn/deep-dives/everything-about-pscustomobject?view=powershell-7.5)    
   
<img width="603" height="178" alt="image" src="https://github.com/user-attachments/assets/c0b23f54-c49e-4395-98b5-40a7a1c1bef0" />     
   
### Part B: Event logs will be obtained for the last 14 days
* Source: [Get-EventLog -After](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-eventlog?view=powershell-5.1)
    
<img width="624" height="475" alt="image" src="https://github.com/user-attachments/assets/fd3c1916-7ce0-4916-aeb5-15d89915b07a" />
     
* Source: [Get-Date, Adding and Subtracting Days](https://devblogs.microsoft.com/scripting/adding-and-subtracting-dates-with-powershell/)     
    
<img width="574" height="228" alt="image" src="https://github.com/user-attachments/assets/c3c12dca-46a1-4331-aca1-5a038dc32928" />    
   
## Step 3: System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. 
* Source: [Converting SID to Username](https://tweak.foo/converting-sid-to-username-with-powershell/)

### My Script So Far 
<img width="926" height="459" alt="image" src="https://github.com/user-attachments/assets/a1e76e30-8189-4d29-a257-c44c087b263e" />

## Step 4: Turn your script into a function such that:
A) it will take 1 input variable and return the table of results.
B) The input is the number of days for which you will obtain the logs.
C) Call your function with the parameter and print the results on the screen
