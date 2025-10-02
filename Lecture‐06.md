# Linux/Unix Programming, Automation and Scripting

## Prompt Strings

```
# `n is for line breaks in a string
$Prompt = "`n"
$Prompt += "Please choose your operation:`n“
$Prompt += "1 – Option 1`n"
$Prompt += "2 – Option 2`n"
….
$Prompt += "n – Exit`n"
```

Here we are trying to build a menu that shows different options a user can choose from.

In PowerShell, a string (represented by “”) is just text — and you can make it show on multiple lines by adding a newline character.

In PowerShell, the newline character is written as `n (that’s a backtick, not an apostrophe).

Every time you add `n, it tells PowerShell: “Move to the next line when displaying this text.”

$Prompt = "`n
* This starts your string with a blank line (because of the newlinen`).

$Prompt += "text here"
* += means add this text onto the end of whatever $Prompt already has.

So after each line, you’re appending more text plus a newline (n). At the end, $Prompt is a single big string that looks like this when printed:

Please choose your operation:
* 1 – Option 1
* 2 – Option 2
* n – Exit

## While Loops

$operation = $true
* This creates a variable called $operation and sets it to true. You’ll use it to control when the loop should keep running.

while($operation){}
* A while loop means: “Keep running everything inside the curly braces as long as $operation is true.”

Write-Host $Prompt | Out-String
* This displays your menu ($Prompt).

$choice = Read-Host
* This pauses the script and waits for the user to type something. Whatever they type gets saved into $choice.

if($choice -eq XX)
* This checks: “Did the user type XX?” (but right now XX isn’t defined, so it’ll cause an error. If we base it on the last slide XX should be "n").

exit & $operation = $false
* Breaks out of the loop and ends the script.
* exit stops the entire script right away.
* $operation = $false only stops the loop and lets the script keep running if there’s more code after it.


<img width="837" height="359" alt="image" src="https://github.com/user-attachments/assets/464aebb7-7fbb-49c2-ac1b-eb72d6454102" />


## Function Calls

The menu loops can have great complexity , in order to obtain modularity, reusability, and maintainability it is recommended to have functions in a separate script file.

<img width="588" height="241" alt="image" src="https://github.com/user-attachments/assets/a7d0b70b-7023-4aa4-98f9-4820be2d9919" />


When menus get more complex, putting everything inside one giant while loop can quickly turn into spaghetti code.

To keep things modular, reusable, and easy to maintain, you use functions and even separate script files.

Functions let you:
* Group related code together.
* Reuse the same logic without rewriting it.
* Keep the main script (like the menu) short and easy to read.

Instead of writing all the logic for “Option 1” inside your menu loop, you can move it to a function called Do-Option1.

. (Join-Path $PSScriptRoot Users.ps1)
* The . (dot) means dot-sourcing
* it runs another script and keeps all its functions/variables available in the current script.
* Join-Path $PSScriptRoot Users.ps1 builds the full file path to Users.ps1.
* $PSScriptRoot is a built-in variable that points to the folder where the current script is located.
* Join-Path safely combines that folder path with Users.ps1.

So this line basically says: "Load the functions from Users.ps1 that’s in the same folder as this script."

```
elseif($choice -eq 1){
    $enabledUsers = getEnabledUsers
    Write-Host ($enabledUsers | Format-Table | Out-String)
}
```

$choice -eq 1
* checks if the user typed 1.

getEnabledUsers 
* Is a function (defined in Users.ps1). It should return a list of enabled users.

$enabledUsers
* stores that list.

$enabledUsers | Format-Table | Out-String
* turns it into a table-formatted string for display.

Write-Host (...)
* prints the formatted result to the console.


## Credential - Operations

Automating is great with PowerShell until you need to pass credentials into a script.

In production scripts, putting your passwords in plain view is a beyond terrifying situation that violates many security principles.

Get familiar with Secure Passwords and Credentials

Plaintext passwords or hardcoded passwords is dangerous for so many reasons…
* Anyone who opens the script sees the password.
* Source control (Git, SVN, etc.) may expose it.
* If the script is on a shared server, anyone can read it.
* Violates compliance rules for most organizations.

PowerShell provides two secure types:
* SecureString – stores a password encrypted in memory.
* PSCredential – a combination of username + SecureString password.

## Credential - Operations

$MyCredential = Get-Credential
* This pops up a GUI asking for username and password.
* The password is stored as a SecureString, not plain text.
* You can use $Cred to authenticate with cmdlets that support -Credential.

Example: Connecting to a remote system or service:
```
		$Cred = Get-Credential  # Prompt for credentials
# Example: Get info from a remote computer
Invoke-Command -ComputerName Server01 -Credential $Cred -ScriptBlock {
    		Get-Process
```

<img width="829" height="400" alt="image" src="https://github.com/user-attachments/assets/817147c7-69ea-4368-858b-984d891e0d01" />

## Credential - Operations

<img width="910" height="431" alt="image" src="https://github.com/user-attachments/assets/071ebc38-afab-407a-896c-813d76fa19bd" />

Sometimes you need a script to run automatically (no GUI). You can encrypt credentials to a file that only your user can read:
* The -AsSecureString parameter is used with Read-Host (and some other cmdlets) to create a SecureString instead of a normal string.
* Normal string = stored in memory as plain text. Anyone or any process reading memory could see it.
* SecureString = stored encrypted in memory, so it’s protected from casual viewing.

## Credential - Operations


* Never hard-code passwords in scripts.
* Use Get-Credential for interactive prompts. 
* Use -AsSecureString if you don’t want the GUI but you want a secure string.
* If possible, use managed identities or service accounts instead of personal passwords.
* Always test scripts under a least-privilege account, never admin unless required.

<img width="909" height="401" alt="image" src="https://github.com/user-attachments/assets/1fd22cbc-de75-411b-8947-c20c115fb140" />

$Secure = Read-Host -AsSecureString
* Prompts the user to type something.
* Input is not displayed on the screen.
* $Secure is a SecureString object, encrypted in memory.

Write-Host $Secure
* You don’t see the actual text. You’ll get System.Security.SecureString because it’s not a plain string

$Encrypted = ConvertFrom-SecureString -SecureString $Secure
* ConvertFrom-SecureString converts the SecureString into a standard string that is encrypted using your Windows user profile key.
* $Encrypted is now a plain-text string in your script, but it’s encrypted.
* You can safely store $Encrypted in a file if you want, and only your user on the same machine can decrypt it.
* In the screenshot the unreadable string is the example output.

$Secure2 = ConvertTo-SecureString -String $Encrypted
* This converts the encrypted string back into a SecureString object.
* $Secure2 now behaves like the original $Secure.

Write-Host $Secure2
* Again, you won’t see the actual password, only System.Security.SecureString
* This is by design — you can’t accidentally reveal secrets.

<img width="824" height="517" alt="image" src="https://github.com/user-attachments/assets/b3d380ee-1462-4b41-b1d7-9a6f63d4a1c8" />


## Convert Plain Text to Secure String

Do n o t recommend but it's an option

* ConvertTo-SecureString "P@ssw0rd!" -AsPlainText -Force takes the plain-text string "P@ssw0rd!" and converts it into a System.Security.SecureString object in memory.
* $Secure_String_Pwd now contains a SecureString (an encrypted-in-memory representation).
* When you output $Secure_String_Pwd, PowerShell shows the object type (e.g. System.Security.SecureString), not the actual password.
* -AsPlainText -Force tells PowerShell you understand you’re giving it plain text. That parameter combination exists so scripts can convert plain text when necessary, but it does not make the plain text safer — it only builds the SecureString object from it.


<img width="925" height="301" alt="image" src="https://github.com/user-attachments/assets/d7c0c258-b5fc-4958-80f4-db258199be6d" />


## Convert Secure String to Plain Text

This is not desired. However, it can be achieved utilizing some libraries
* BSTR  => Basic string or binary string


$myPass = Read-Host -AsSecureString -Prompt "Your Password"
* Get password from user as a secure string.

```
bstr = [System.Runtime.InteropServices.Marshal]::SecureStringToBSTR($myPass)
$plainpassword = [System.Runtime.InteropServices.Marshal]::PtrToStringAuto($bstr)
```
* Convert SecureString -> BSTR -> plain text

<img width="922" height="280" alt="image" src="https://github.com/user-attachments/assets/3d8c709a-1ac5-4ad4-8d2b-9fa2f100c624" />








