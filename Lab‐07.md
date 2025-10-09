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
















