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



### Write a PowerShell script that lists every stopped service, orders it alphabetically, and saves it to a csv file



### Write a PowerShell script that 
* If an instance of it is not running already, it starts Google Chrome web browser and directs it Champlain.edu
* If an instance is already running, stops it










