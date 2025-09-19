# Functions and Event Logs


## 1) Get login and logoff records from Windows Events

```
# Get login and logoff records from Windows events 
Get-EventLog system -Source Microsoft-Windows-winlogon
```

<img width="1234" height="387" alt="image" src="https://github.com/user-attachments/assets/7a1b8f96-ec39-41ba-b545-6e114a7114a7" />

## 2) We will create an empty array. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.

`A) New object will have 4 properties for display:`

1. Time: TimeGenerated obtained originally from event logs
2. Id: InstanceId obtained originally from event logs
3. Event: Depending on the the value of InstanceID it will be Logon or Logoff
4. User: It will be obtained from the ReplacementStrings (an array) obtained originally from event logs.

`B) Event logs will be obtained for the last 14 days`

```
﻿# Get login and logoff records from Widndows Events and save to a variable
# Get the last 14 days 

$loginouts = Get-EventLog system -Source Microsoft-Windows-winlogon -After (Get-Date).AddDays(-14)

$loginoutsTable = @() #Empty Array to fill customly
for($i=0; $i -lt $loginouts.Count; $i++){

# creating event property value 
$event = ""
if($loginouts[$i].InstanceId -eq "7001") {$event="Logon"}
if($loginouts[$i].InstanceId -eq "7002") {$event="Logoff"}

# Creating user Property value 
$user = $loginouts[$i].ReplacementStrings[1]

# Adding each new line (in form of a custom object) to our empty array
$loginoutsTable += [pscustomobject]@{"Time" = $loginouts[$i].TimeGenerated; `
                                       "Id" = $loginouts[$i].InstanceId; `
                                    "Event" = $event; `
                                     "User" = $user; 
                                     }
} #End of for loop

$loginoutsTable
```

<img width="964" height="531" alt="image" src="https://github.com/user-attachments/assets/895f6c94-1263-4960-84d6-cd2cdddc0e64" />


## 3) (Research how to do this) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. The result should look like this:

```
﻿# Get login and logoff records from Widndows Events and save to a variable
# Get the last 14 days 

$loginouts = Get-EventLog system -Source Microsoft-Windows-winlogon -After (Get-Date).AddDays(-14)

$loginoutsTable = @() #Empty Array to fill customly
for($i=0; $i -lt $loginouts.Count; $i++){

# creating event property value 
$event = ""
if($loginouts[$i].InstanceId -eq "7001") {$event="Logon"}
if($loginouts[$i].InstanceId -eq "7002") {$event="Logoff"}

# Creating user Property valuTe 
# $user = $loginouts[$i].ReplacementStrings[1]
$user = New-Object System.Security.Principal.SecurityIdentifier($loginouts[$i].ReplacementStrings[1])
$account = $user.Translate([System.Security.Principal.NTAccount])
$username = $account.Value


# Adding each new line (in form of a custom object) to our empty array
$loginoutsTable += [pscustomobject]@{"Time" = $loginouts[$i].TimeGenerated; `
                                       "Id" = $loginouts[$i].InstanceId; `
                                    "Event" = $event; `
                                     "User" = $username; 
                                     }
} #End of for loop

$loginoutsTable
```

<img width="1007" height="538" alt="image" src="https://github.com/user-attachments/assets/e548ce64-8f3a-4235-a61f-e88ca47d632a" />

## 4) Turn your script into a function such that:

A) it will take 1 input variable and return the table of results.

B) The input is the number of days for which you will obtain the logs.

C) Call your function with the parameter and print the results on the screen

```
﻿#creating the function to let the user choose the amount of days to look for

function WindowsLoginLogoffInfo {

$chosendays = Read-Host "Fill in the number of days you would like to check for login and logoff events" 

# Get login and logoff records from Widndows Events and save to a variable
$loginouts = Get-EventLog system -Source Microsoft-Windows-winlogon -After (Get-Date).AddDays(-$chosendays)

$loginoutsTable = @() #Empty Array to fill customly
for($i=0; $i -lt $loginouts.Count; $i++){

# creating event property value 
$event = ""
if($loginouts[$i].InstanceId -eq "7001") {$event="Logon"}
if($loginouts[$i].InstanceId -eq "7002") {$event="Logoff"}

# Creating user Property valuTe 
# $user = $loginouts[$i].ReplacementStrings[1]
$user = New-Object System.Security.Principal.SecurityIdentifier($loginouts[$i].ReplacementStrings[1])
$account = $user.Translate([System.Security.Principal.NTAccount])
$username = $account.Value


# Adding each new line (in form of a custom object) to our empty array
$loginoutsTable += [pscustomobject]@{"Time" = $loginouts[$i].TimeGenerated; `
                                       "Id" = $loginouts[$i].InstanceId; `
                                    "Event" = $event; `
                                     "User" = $username; 
                                     }
} #End of for loop

Write-Host "Giving the login and logoff events for the specified days"

return $loginoutsTable

}

#calling the function

WindowsLoginLogoffInfo
```

<img width="782" height="575" alt="image" src="https://github.com/user-attachments/assets/f1b5a8df-383c-47b9-a525-2cd57233a195" />


## 5) Create another function to obtain computer start and shut-down times. The returned object will have the same properties as your first function. Time, Id, Event, User

Note: The EventId you can use for shut-downs is 6006. Find the EventId for start yourself. 
* * The start is 6005 

1. Time: TimeGenerated obtained originally from event logs
2. Id: EventId (Not InstanceId) obtained originally from event logs
3. Event: Assign a custom string value based on EventId
4. User: You can use the constant value: "System" 

```
﻿#creating the function to let the user choose the amount of days to look for

function WindowsComputerStartShutdown {

$chosendays = Read-Host "Fill in the number of days you would like to check for computer start and shutdown times" 

# Get computer start and stop records from Windows Events, then saving them to a variable
# Have to use Where-Object to track system events 
$startstop = Get-EventLog system -After (Get-Date).AddDays(-$chosendays) | `
Where-Object {$_.EventID -eq 6005 -or $_.EventID -eq 6006}

$StartStopTable = @() #Empty Array to fill customly

for($i=0; $i -lt $startstop.Count; $i++){

# creating event property value 
$event = ""
if($startstop[$i].EventID -eq "6005") {$event="Start"}
if($startstop[$i].EventID -eq "6006") {$event="Shutdown"}

# Creating a new user property value using System
$username = "System"


# Adding each new line (in form of a custom object) to our empty array
$StartStopTable += [pscustomobject]@{"Time" = $startstop[$i].TimeGenerated; `
                                       "Id" = $startstop[$i].EventID; `
                                    "Event" = $event; `
                                     "User" = $username; 
                                     }
} #End of for loop

Write-Host "Giving the computer start and shutdown times for the specified days."

return $StartStopTable

}

#calling the function

WindowsComputerStartShutdown
```

<img width="808" height="230" alt="image" src="https://github.com/user-attachments/assets/ed22a4b0-7d6b-4111-bc6b-68c5be1679be" />

## 6) Create another script file and use dot notation to call functions from your first script file. 

P.S. In the example below, two different functions were used to obtain shut-downs and starts. You can use a single function or two functions based on your choice.

```
﻿.(Join-Path $PSScriptRoot Combination.ps1)

clear

# Get Login and Logoffs from the last 15 days.
$loginoutsTable = WindowsandComputers
$loginoutsTable

# Get Shutdowns and Start ups from the last 25 days.
$StartStopTable = WindowsandComputers
$StartStopTable
```

<img width="713" height="467" alt="image" src="https://github.com/user-attachments/assets/5a5665ff-c627-47b5-95ef-594745fced41" />


*** 

# Push all files at the end

