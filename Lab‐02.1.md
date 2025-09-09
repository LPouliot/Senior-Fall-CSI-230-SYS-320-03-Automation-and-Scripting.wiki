# Process Management - 1


## Objective: Create basic PowerShell commands to perform tasks

## Deliverables: Take screenshot for every command running and returning the results as intended for 1 through 4. Upload your code to GitHub and share link for 4 only.

***

### Write a PowerShell script that lists every process for which ProcessName starts with 'C'.

```
Get-Process | Where-Object { $_.Name -ilike "C*" }
```

<img width="1510" height="334" alt="image" src="https://github.com/user-attachments/assets/8ccfcbc2-3c44-4bdc-b0f7-efee22039f7d" />


### Write a PowerShell script that lists every process for which the path does not include the string "system32"

```
Get-Process | Where-Object {(!)$_.Name -notlike "system32*" }
```

<img width="1571" height="1067" alt="image" src="https://github.com/user-attachments/assets/12b4bb26-9c34-4d1f-8df6-06857cf07c9e" />

<img width="852" height="918" alt="image" src="https://github.com/user-attachments/assets/9dc84a26-9cea-41dc-9ecd-a811558d363f" />

<img width="1499" height="323" alt="image" src="https://github.com/user-attachments/assets/1f60909d-db0f-4d04-8c5e-ad3f318c0af3" />


### Write a PowerShell script that lists every stopped service, orders it alphabetically, and saves it to a csv file

```
$folderpath = "C:\Users\champuser\Downloads"
$filepath = Join-Path $folderpath "Q3Output.csv"
$files = Get-Service

$files | Where-Object {$_.Status -eq "Stopped" } | sort-object | `
Export-Csv -Path $filepath 
```

<img width="1599" height="348" alt="image" src="https://github.com/user-attachments/assets/9642cc9e-c868-40f8-b137-f6a27b156c13" />

<img width="542" height="358" alt="image" src="https://github.com/user-attachments/assets/3fd1200e-7ba8-4981-a99f-53e84d2d1151" />

(was moved from downloads to my weeks folder)

### Write a PowerShell script that 
* If an instance of it is not running already, it starts Google Chrome web browser and directs it Champlain.edu
* If an instance is already running, stops it

```
if (Get-Process chrome -ErrorAction SilentlyContinue {
    Write-Host "Chrome is currently on, shutting down..."
    Stop-Process -Name chrome 
} else {
    Write-Host "Chrome is currently off, turning on.."
    Write-Host "Moving to Champlain.edu"
    Start-Process chrome "https://champlain.edu"
}
```

<img width="1096" height="295" alt="image" src="https://github.com/user-attachments/assets/8fea236b-3539-4856-a902-2ddef76222c0" />

<img width="436" height="231" alt="image" src="https://github.com/user-attachments/assets/2ab5ba21-95e9-4ee8-98b1-ac29a05e2150" />

<img width="1097" height="367" alt="image" src="https://github.com/user-attachments/assets/2d9ea752-330b-4c7f-aa95-98b6fe1cbac9" />

***

Don't forget to push!

<img width="751" height="617" alt="image" src="https://github.com/user-attachments/assets/04668594-0310-4341-b148-1c09af53e39e" />








