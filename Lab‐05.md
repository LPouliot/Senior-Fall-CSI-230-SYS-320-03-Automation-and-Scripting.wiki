# Windows Apache Logs

## XAMPP on Windows

1. Start your Windows VM

2. Install XAMPP: https://www.apachefriends.org/ 

UAC warning = OK

Select components: select Apache + MySQL + PHP + phpMyAdmin only

<img width="190" height="187" alt="image" src="https://github.com/user-attachments/assets/6e6a4b95-ad9b-4840-81c6-ee82d346418f" />

Some Next’s to Finish install (also allow access, if asks)

<img width="448" height="276" alt="image" src="https://github.com/user-attachments/assets/c6bfdf23-155c-4846-a35e-239b0276100c" />


## Start XAMPP Control Panel

Click on Start buttons for Apache and MySQL
* When/If asked, allow both services through firewall in Private & Public networks

<img width="443" height="437" alt="image" src="https://github.com/user-attachments/assets/e9730e6b-38b5-4623-8102-ad6889370416" />

Open a browser and type http://localhost
* You should see XAMPP default page

<img width="919" height="349" alt="image" src="https://github.com/user-attachments/assets/41242e71-f143-4303-abec-a339b06e556d" />

Navigate to the folder "c:\xampp\htdocs" (default files of XAMPP are here)
* (default files of XAMPP are here)

<img width="268" height="212" alt="image" src="https://github.com/user-attachments/assets/c2f489ed-5665-4b53-974e-35a61a921d24" />

Delete the files that are there (under "c:\xampp\htdocs")

Create a file here called "index.html"

Note: I suggest checking the option "File name extensions" on file explorer

<img width="452" height="109" alt="image" src="https://github.com/user-attachments/assets/3641f392-fb0b-4b2b-9e54-7da7f0f729a6" />

<img width="547" height="20" alt="image" src="https://github.com/user-attachments/assets/21f844fe-3f53-4e7e-9202-11f10fd13ac8" />

Add the following content:

(Set it as text first by mistake- then changed it to html)

<img width="334" height="284" alt="image" src="https://github.com/user-attachments/assets/3532805a-a671-499e-a75b-7c5d26f81440" />

Add page1, page2, and page3 accordingly. Make sure you have a link back to main page.

Example of page1:

(Set it as text first by mistake- then changed it to html)

<img width="326" height="263" alt="image" src="https://github.com/user-attachments/assets/33bb76c0-93a2-4038-ad5e-35ad27b1957e" />


Get your IP address with "ipconfig" from cmd or PowerShell
* 10.0.17.31

<img width="364" height="141" alt="image" src="https://github.com/user-attachments/assets/a38242f4-fe26-48c3-a649-52a40027003f" />

Access to your webpage through web browser. Make sure you visit every link and every page at least once (index.html, page1.html, page2.html. page3.html)


# Deliverable-1: Screenshot of access to your web page:

<img width="293" height="128" alt="image" src="https://github.com/user-attachments/assets/5722d50f-d841-4365-b278-c9385e5e9476" />

Create some not found logs by accessing to a page that does not exist (Do that at least 5 times)

<img width="504" height="161" alt="image" src="https://github.com/user-attachments/assets/2d27c532-edf6-475d-8d93-f6b1c5ee06a0" />

Ask a friend in the lab to access to your IP address (or use your ubuntu VM) to create 5 (minimum) 404s (not founds) from another IP address


## Inspecting Apache Logs

Start your Windows PowerShell ISE as Administrator

Navigate to the apache logs folder of your XAMPP from blue part of your PowerShell ISE:

<img width="322" height="60" alt="image" src="https://github.com/user-attachments/assets/4c226638-d087-447f-a906-cce6f50856c6" />

## Deliverables 2-8: Screenshot of each item (with code and part of results my screenshots) with full code showing

List all apache logs of XAMPP:

```
#List all of the apache logs of xammp

Get-Content C:\xampp\apache\logs\access.log
```

<img width="921" height="399" alt="image" src="https://github.com/user-attachments/assets/b5833c7e-0bee-4abf-ab01-173eec58f8d4" />

List only last 5 apache logs of XAMPP

```
#List all of the apache logs of xammp

Get-Content C:\xampp\apache\logs\access.log -tail 5
```

<img width="543" height="183" alt="image" src="https://github.com/user-attachments/assets/fabcec16-c3b3-4e33-8511-4c8e82b8420c" />

Display only logs that contain 404 (Not Found) or 400 (Bad Request)

```
#Display only logs that contain 404 (Not Found) or 400 (Bad Request)

Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 ' , ' 400 '
```

<img width="910" height="353" alt="image" src="https://github.com/user-attachments/assets/1148f207-692d-4135-aca2-57409d7a7c20" />


Display only logs that does NOT contain 200 (OK)

```
#Display only logs that does NOT contain 200 (OK)

Get-Content C:\xampp\apache\logs\access.log | Select-String ' 200 ' -NotMatch
```

<img width="917" height="336" alt="image" src="https://github.com/user-attachments/assets/fbdcb050-fd20-48b9-bebb-4e3db715a661" />


From every file with .log extension in the directory, only get logs that contain the word 'error'

```
# From every file with .log extension in the directory, only get logs that contain the word 'error'
$A = Get-Content C:\xampp\apache\logs\*.log | Select-String -Pattern 'error'

# Display last 5 elements of the result array
$A[-5..-1]
```

<img width="765" height="243" alt="image" src="https://github.com/user-attachments/assets/752aca33-6daa-41a0-bf4d-dd3b88bafb22" />


Display only IP addresses for 404 (Not Found) records

```
# Get only logs that contain 404, save info $notfounds

$notfounds = Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 '

# Define a regex for IP addresses
$regex = [regex] "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"

# Get $notfound's records that match to the regex
$ipsUnorganized = $regex.Matches($notfounds).

# Get IPs as pscustomObject
$ips = @()
for ($i=0; $i -lt $ipsUnorganized.count; $i++){
 $ips += [PSCustomObject]@{ "IP" = $ipsUnorganized[$i].Value; }
 }

$ips | Where-Object { $_.IP -ilike "10.*" }
```

<img width="607" height="333" alt="image" src="https://github.com/user-attachments/assets/8e458001-7cb0-439d-994a-75e29107f88f" />

Count $ips from Number 8

```
# Get only logs that contain 404, save info $notfounds

$notfounds = Get-Content C:\xampp\apache\logs\access.log | Select-String ' 404 '

# Define a regex for IP addresses
$regex = [regex] "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}"

# Get $notfound's records that match to the regex
$ipsUnorganized = $regex.Matches($notfounds).

# Get IPs as pscustomObject
$ips = @()
for ($i=0; $i -lt $ipsUnorganized.count; $i++){
 $ips += [PSCustomObject]@{ "IP" = $ipsUnorganized[$i].Value; }
 }

# Filter IPs that start with 10
$ipsoftens = $ips | Where-Object { $_.IP -like "10.*" }

#Counting Filtered IPs
$counts = $ipsoftens | Group-Object -Property IP | Select-Object Count, Name
```

## Functions

Write a function in a file called Apache-Logs.ps1 that will take 3 inputs:
* A) The page visited or referred from (index.html, page1.html, ...)
* B) HTTP code returned
* C) Name of the web browser

Gives 1 output:
* IP addresses that have visited the given page or referred from, with the given web browser, and got the given HTTP response

Use dot notation to call your function from a file called main.ps1
(Count the IP addresses as you did in Deliverable 8)

Apache_Logs.ps1
```
﻿#Three inputs: The page visted or referred from, the HTTP code returned, and the name of the Web Browser
#One Output: IP addresses that have visited the given or referred from, with the given web browser, and the given HTTP response
#Dot notation to call your function from the file named main.ps1 

function vistedpages($page, $code, $browsername){

# Looks through access logs in apache and filters through the three options
# These were pulled from the main.ps1 file

$accesslogs = Get-Content C:\xampp\apache\logs\access.log | Select-String -Pattern ".+$page.+$code.+$browsername.+"

# Empty array for collected IPs
$IPArray = @()

#For loop for access logs and IPs
foreach ($line in $accesslogs) {
 $IPArray += [regex]::Matches($line.ToString(), "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}")
}

#Change the collected IPs into a custom object with "IP"
# So grouping and couting can be completed 
$ips = @()
foreach ($ip in $IPArray) {
 $ips += [pscustomobject]@{IP=$ip}
 }

 # Filter for only IP addresses with 10
 $ipcount = $ips | Where-Object {$_.IP -ilike "10.*"}

 # Grouping IP and counting
 $ipcount | Group-Object IP | Select-Object Count, Name
}

vistedpages 
```

Main.ps1
```
﻿#using dot notation to call the functioninto the file main.ps1 

#dot notation
. (Join-Path $PSScriptRoot Apache_Logs.ps1)

clear

# Input from user
$page = Read-Host "Enter the page visited (ex: index.html)"
$code = Read-Host "Enter the HTTP response number (ex: 200)"
$browsername = Read-Host "Enter the name of the browser (ex: Chrome)"

# Function call
vistedpages -$page -$code $browsername
```

<img width="565" height="345" alt="image" src="https://github.com/user-attachments/assets/5ae98b67-ad61-4214-878e-bdf8f9bff419" />







