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
