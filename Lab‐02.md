# PowerShell Basic Lab - 1

### `Objective:` Complete the commands to obtain the results given

### `Deliverables:` Take screenshot for every command returning the results as intended (showing full command)

***

## Part-1 Networking

### `Get IPv4 Address from Ethernet Interface`

```
(Get-NetIPAddress -AddressFamily  IPV4 | -Where-Object {$_.InterfaceAlias -ilike "Ethernet"} ).IPAddress
```

<img width="1624" height="59" alt="image" src="https://github.com/user-attachments/assets/8be27bf6-a692-4524-a167-e53b5b44af5a" />


### `Get IPv4 PrefixLength from Ethernet Interface`

```
(Get-NetIPAddress -AddressFamily  IPV4 | -Where-Object {$_.InterfaceAlias -ilike "Ethernet"} ).PrexixLength
```

<img width="1648" height="68" alt="image" src="https://github.com/user-attachments/assets/3d457d71-0000-4312-9415-5c03128fa9d1" />

###  `Show me what classes (List) there is of Win32 library that starts with net | Sort alphabetically`

```
Get-WmiObject -list | Where-Object { $_.Name -ilike "Win32_Net*" } | Sort-Object 
```

<img width="1356" height="357" alt="image" src="https://github.com/user-attachments/assets/f11b06d7-989a-4f24-9303-320341eca01b" />


### `Get DHCP Server IP | Hide the table headers`

```
Get-CimInstance Win32_NetworkAdapterConfiguration -Filter "DHCPEnabled=$true" | Select DHCPServer | Format-Table -HideTableHeaders
```

<img width="1741" height="138" alt="image" src="https://github.com/user-attachments/assets/4a91484e-cb4f-4dc1-8266-e4daedc7a732" />


### `Get DNS Server IPs for Ethernet interface and only display the first one`

```
(Get-DnsClientServerAddress -AddressFamily IPV4 | `
Where-Object { $_.InterfaceAlias -ilike "Ethernet*" }).ServerAddress[0]
```

<img width="959" height="75" alt="image" src="https://github.com/user-attachments/assets/ac9401ff-ba84-4b4b-94f6-072e4a8e03c9" />


*** 

## Part-2 Directory Listings

## `RemoteSigned Execution Policy`

(This is here since there may be problems with the computer wanting a digital signature to use scripts.) 

Command so the computer doesn't require a digital signature on scripts that are written on the local computer

```
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope LocalMachine
```

## `Adding the scripts`

The scripts must be added to github

Within File Explorer
* This PC > Users > Champuser > Senoior-Fall-CSI... 


### `List all the files in your working directory (or any other directory that has .ps1 files) that has the extension ".ps1"`

(This works, but for some reason it doesn't go to the correct file directory) 

```
cd $PSScriptRoot

$files=(Get-ChildItem)
for ($j=0; $j -le $Length; $j++){

    if ($files[$j].Name -ilike "*ps1"){
        Write-Host $files[$j].Name
    }
} 
```

<img width="1275" height="600" alt="image" src="https://github.com/user-attachments/assets/46027957-0a9d-4060-bd10-0973cc9d2f4b" />




































