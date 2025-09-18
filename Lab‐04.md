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
# Get Login and logoff records from Windows events and save to a variable
# Get the last 14 days 


```

<img width="964" height="531" alt="image" src="https://github.com/user-attachments/assets/895f6c94-1263-4960-84d6-cd2cdddc0e64" />


## 3) (Research how to do this) Use System Security Principle SecurityIdentifier to translate the user id to username. Do this on the user property. The result should look like this:








# Push all files at the end

