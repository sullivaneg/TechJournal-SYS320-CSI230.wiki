# Objective
Scrape a College class html file with tables in it.

***
# Lab
## Prep
> Downloaded the file and put it into C:\xampp\htdocs
> Inspected the file to see what the HTML looked like

## Step 1
Write a PowerShell function that Scrapes the table from the web page and saves the content to a custom object.     

<img width="729" height="571" alt="image" src="https://github.com/user-attachments/assets/3ba39e08-e20c-43b5-80e9-c2b3018e3c6e" />

## Step 2
Call the function from another script file (using dot notation) and print the returned table to make sure it is working. Your results will be similar to this     

<img width="678" height="598" alt="image" src="https://github.com/user-attachments/assets/cd13f3d5-f3cc-4de8-afa4-c2ad82e5e1dc" />

## Step 3
Turn Days into an array by using a translator function. Write a translator function where your first function is.
> A. Takes the table returned from the first function
> B. Replaces Days property with an actual array of days
> C. Returns the renewed table

<img width="708" height="517" alt="image" src="https://github.com/user-attachments/assets/6ba440cf-c0a5-4736-aab6-2783424822d7" />

### Changes to main.py
<img width="398" height="127" alt="image" src="https://github.com/user-attachments/assets/e5d5827d-1ca6-4701-903c-fb7ca181b1d4" />

***
# Queries
## List all the classes of the instructor Furkan Paligu
<img width="843" height="461" alt="image" src="https://github.com/user-attachments/assets/55bc1202-7997-4b0c-8935-ce57fe6211a1" />

## List all the classes of JOYC 310 on Mondays, only display Class Code and Times. Sort by Start Time
<img width="809" height="237" alt="image" src="https://github.com/user-attachments/assets/b6e33952-afc3-454b-81fb-bf956673535f" />

## Make a list of all the instructors that teach at least 1 course in one of the courses: SYS, NET, SEC, FOR, CSI, DAT. Sort by name and make it unique
<img width="799" height="501" alt="image" src="https://github.com/user-attachments/assets/c5e86f5b-a64b-43d1-b617-118a47a1dc94" />

## Group all the instructors by the number of classes they are teaching, sort by the number of classes they are teaching
<img width="823" height="437" alt="image" src="https://github.com/user-attachments/assets/ddc8545c-b5ae-43b4-aaec-926ee4895f9a" />




