# Local User Management Menu

The menu consists of 4 script files:
* main.ps1
* Event-Log.ps1
* String-Helper.ps1
* Users.ps1 

### `main.ps1` 
Has a command line menu that loops till the user chooses the option "Exit". It uses functions from other script files


### `Event-Log.ps1` 
Has a function you have previously developed before: getLogInAndOffs. It also has an additional function called getFailedLogins which displays the failed logins. getFailedLogins also uses a function called getMatchingLines from String-Helper.ps1 (Read the instructions of the function) in order to parse the account name and account domain from the Message property of the failed login logs. 

### `Users.ps1` 
Has functions that are related to users of the local system.


## **Instructions**

* main.ps1 has TODO items that are waiting to be implemented. Implement them.

* Make sure that the final scripts works by testing it.

* Test the flow, inputs validation, return of results

* Create a new user and generate some logs with that user for testing

* Upload your final scripts to GitHub and share the link.


(((( You might want to get the file contents copy pasted to a notepad first and then copy pasted back into scripts files of your choosing (in order to get rid of the special characters that might have been added by GitHub) ))))

***

# RUN POWERSHELL AS ADMIN - WILL SAVE A LOT OF GRIEF

## String helper:

`function - getMatchingLines`
* Global Variables - $contents, $lookline  
* Input - Text with multiple lines 
* Keyword 
* Output - Array of lines that contain that keyword 
* Returns - $allines 

## Event Logs:

`function - getLogInAndOffs`
* Global Variables - $timeback 
* Output - A table of all login and outs information by time generated, ID, type, and user
* Returns - $loginoutsTable 

`function - getFailedLogins`
* Global Variables - $timeback 
* Output - A table of all failed login information by time generated, ID, failed event, and user
* Returns - $failedloginsTable

## Users: 

`function - getEnabledUsers`
* Output - Gets all local users with Name, SID
* Returns - $enabledUsers 


`function - getNotEnabledUsers`
* Output - Gets all non-local users with Name, SID
* Returns - $notEnabledUsers 

`function - createAUser`
* Global Variables - $name, $password 
* Output - Creates a new user, has to make a new password, and should be disabled  
* Ends - $newUser 

`function - removeAUser`
* Global Variables - $name
* Output - Removes a user  
* Ends - $userToBeDeleted

`function - disableAUser` 
* Global Variables - $name 
* Output - Disables a user  
* Ends - $userToBeDeleted 

`function - enableAUser` 
* Global Variables - $name 
* Output - Enables a user   
* Ends - $userToBeEnabled  


*** 

## To allow logins from other users

https://learn.microsoft.com/en-us/answers/questions/3756428/windows-10-the-other-user-option-on-login-screen-i?forum=windows-all&referrer=answers



      