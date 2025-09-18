# Functions and Event Logs


## 1) Get login and logoff records from Windows Events

```
# Get login and logoff records from Windows events 
Get-EventLog system -Source Microsoft-Windows-winlogon
```

<img width="1234" height="387" alt="image" src="https://github.com/user-attachments/assets/7a1b8f96-ec39-41ba-b545-6e114a7114a7" />

## 2) We will create an empty array. Loop over each log returned by Get-Eventlog and process the records one by one to form a new custom return object.

