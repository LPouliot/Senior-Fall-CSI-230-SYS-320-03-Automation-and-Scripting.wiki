# Scheduled Email Reports of At Risk Users

## Configuration Management

We will have a configuration file called configuration.txt

There will be 2 entries in this file:

* **Number of days for which the logs will be evaluated**

* **The automated execution time of the string**
* * **e.g. if the execution time is  1:12 PM , it will indicate that the script will be automatically run at 1:12 PM everyday.**

Here is an example of contents for the configuration.txt file:

<img width="262" height="160" alt="image" src="https://github.com/user-attachments/assets/2f382227-8cbc-4345-af52-284df11ff899" />

## Write a PowerShell script called Configuration.ps1. This script will provide a menu with 3 options.

> Option-1: Show configuration (configuration should be displayed as pscustomobject)
>
> Option-2: Change configuration (This option will ask the user for new configuration and replace the old configuration with new)
>
> Option-3: Exit (to exit the menu)


You are responsible for input filtering. 
* The days should be taken only as digits. 
* The execution time should only be taken in the format: digit:digitdigit AM/PM

Menu should not accept any input other than 1, 2, or 3

Display the proper messages to the users

There will be 3 functions in your script
* readConfiguration
* changeConfiguration
* configurationMenu

## `Deliverable-1: `Screenshot of your script running with option-1, option-2, and option-3. No GitHub link is required. Like the screenshot given here:

<img width="388" height="562" alt="image" src="https://github.com/user-attachments/assets/03799164-41c3-40f6-a3af-0f80625dc03d" />

## PowerShell Email

We will have a configuration file called configuration.txt

Use the following link to create an app password: 
* [https://security.google.com/settings/security/apppasswordsLinks to an external site.](https://security.google.com/settings/security/apppasswords)

named it PowerShellApp.

Keep Password safe!!

Create a script file called Email.ps1. Have a function called SendAlertEmail in this script file that will take 1 parameter called $Body.

<img width="817" height="183" alt="image" src="https://github.com/user-attachments/assets/dc2a75ce-c86c-497b-bec7-b9e1cea54992" />


## `Deliverable-2:` A screenshot of the email you received. No GitHub link is required.  Like the one here:

<img width="831" height="193" alt="image" src="https://github.com/user-attachments/assets/ae86b4cf-679d-4814-a12e-80d12432442c" />


<img width="651" height="32" alt="image" src="https://github.com/user-attachments/assets/2ef2e70d-aeec-48b9-99fd-0d2af3c7a13c" />

## Scheduler

Create a script file called Scheduler.ps1. Add the following content in it.

<img width="1044" height="748" alt="image" src="https://github.com/user-attachments/assets/a3ccf2d8-7e58-4280-8693-9db6c38b8016" />

Make sure you inspect and understand your functions.


## Putting it all Together

Create a script file called main.ps1. Use dot notation to include the script files Email.ps1, Scheduler.ps1, Configuration.ps1, and Event-Logs.ps1 (from last week). 

<img width="927" height="336" alt="image" src="https://github.com/user-attachments/assets/537f2791-a75f-456c-a11a-aca117cb29f1" />

You need to get 2 emails. 1st at the moment of running the script. 2nd at the scheduled time. 

## `Deliverable-3:` A screenshot of your current configuration

<img width="212" height="88" alt="image" src="https://github.com/user-attachments/assets/ec5ebd12-b4b9-45dd-b9ee-7dc070bb1afc" />

## `Deliverable-4:` A screenshot similar to the one below, showing at risk users emailed at the scheduled time:

<img width="556" height="478" alt="image" src="https://github.com/user-attachments/assets/503a9173-a1b4-4574-97c3-771122691ee4" />






















