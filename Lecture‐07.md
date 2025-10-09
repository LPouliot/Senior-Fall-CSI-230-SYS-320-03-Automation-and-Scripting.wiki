# Scheduled Tasks

## Windows Task Scheduler

Windows Task Scheduler is a built-in feature that allows users to automate tasks, programs, and scripts at specific events or intervals. Users can schedule tasks to run daily, weekly, monthly, or at custom intervals.

<img width="260" height="97" alt="image" src="https://github.com/user-attachments/assets/67340ef4-77fb-4c08-adab-181318d60002" />

<img width="1013" height="694" alt="image" src="https://github.com/user-attachments/assets/a1bf8b38-e790-4030-ae63-7b5594524f92" />

Built-in Windows tool for automating tasks, programs, or scripts

Helps users run actions automatically without manual input

Tasks can be scheduled:
* Daily, weekly, or monthly
* At system startup or logon
* Based on custom triggers (like a specific event)


Useful for system maintenance, backups, updates, or running security scripts

Supports detailed configurations such as:
* Setting conditions (e.g., only when on AC power)
* * They help ensure the task only runs under specific circumstances — useful for managing system resources and avoiding conflicts.
* * Common condition types include:
* * * Power Conditions. For example, you can tell the computer to stop the task if the computer switches to battery power.
* * * Idle Conditions. For example, start the task only if the computer is idle for a set period.
* * * Network Conditions. For example, run only if a specific network connection is available.
* * Combining conditions provides more precise control — for example, running backups only when plugged in, idle, and connected to the company network.
* Adding multiple actions per task
* * For example, you can schedule a disk cleanup, followed by a backup (so you don’t backup a bunch of temp files), and then an email to let the admin know the backup was completed.
* Running tasks with or without user login

This is great for increasing efficiency and ensuring consistency in routine operations


## Scheduled Tasks

How to display scheduled tasks through PowerShell 

<img width="921" height="251" alt="image" src="https://github.com/user-attachments/assets/a99de775-696e-4da4-9ce3-8d687f0f1ed9" />


Displays all scheduled tasks on a Windows system.

Lets administrators view task names, states, triggers, and actions directly from PowerShell — no need to open the GUI.

Use cases and examples:
* ‘Get-ScheduledTask -TaskName "BackupLogs"’ will give details for a specific task.
* ‘Get-ScheduledTask -TaskPath "\Microsoft\Windows\Defrag\"’ shows tasks within a particular folder in the Task Scheduler Library.
* ‘Get-ScheduledTask | Where-Object {$_.State -eq "Ready"}’ lists only tasks that are currently in the “Ready” state.

Why it’s useful:
* Helps verify that tasks are set up correctly.
* Enables remote management and auditing of scheduled tasks.
* Useful for scripting or automating system checks.

## None Microsoft Tasks

Most tasks are created by Microsoft itself for updates, security checks, etc.

If you filter Microsoft out, you can see custom scheduled tasks

<img width="918" height="209" alt="image" src="https://github.com/user-attachments/assets/565a38af-1c96-4af6-a277-b3aba5d954fd" />


Most scheduled tasks on Windows are created by Microsoft for system functions like updates, telemetry, and maintenance.

These built-in tasks are usually stored under paths like \Microsoft\Windows\....

To focus on user-created or third-party tasks, you can filter out Microsoft’s tasks.

This helps identify tasks added by users, software, or potentially suspicious programs.

```
Get-ScheduledTask | Where-Object {($_.State -ilike "Ready") -and ($_.TaskPath -inotlike "*Microsoft*")}
``` 
* Shows only active, custom tasks created by users or third-party programs.
* Helps identify what tasks are actually set to run and not part of Windows’ built-in maintenance.
* Excellent for system audits, forensics, or cybersecurity labs to check for persistence mechanisms.


Get-ScheduledTask retrieves all scheduled tasks on the system.

Where-Object filters the results using custom conditions.

($_.State -ilike "Ready") selects tasks that are in the Ready state (case-insensitive).

-and combines multiple conditions.

($_.TaskPath -inotlike "*Microsoft*") excludes tasks located in any Microsoft folders.


## Creating Scheduled Tasks

<img width="922" height="358" alt="image" src="https://github.com/user-attachments/assets/d43f7176-4feb-4c7b-b00d-4acdd4cdf899" />


$action
* Defines what the task will do — here, it runs PowerShell and executes the script Lecture.ps1.

$trigger
* Schedules the task to run daily at 9:23 PM.

$principal
* Specifies the user account and run level.
* -Run-Level Highest lets the task run with admin privileges.

$settings applies the conditions:
* -RunOnlyIfNetworkAvailable so that the task will only run if the computer is currently connected to a network
* -WakeToRun so that the computer will wake up to run the task at the scheduled time.

$task is used to combine all task components into a single object.

Register-ScheduledTask registers the tast with Windows Task Scheduled with the name “ANewTask” HINT: for classWork, try AtRiskUsers 

“Get-ScheduledTask | Where-Object { $_.TaskName -ilike "ANewTask" }” verifies that the task was created successfully and retrieves its details.


## Creating Scheduled Tasks

`TYPO - ‘myTask’ should be “ANewTask”! I don’t have a task named myTask, because we named our task “ANewTask”.`

<img width="927" height="275" alt="image" src="https://github.com/user-attachments/assets/f23fd74e-4061-4e35-9a94-9518547b99cd" />

Get-ScheduledTask | Where-Object { $_.TaskName -ilike "ANewTask" }
* Checks if the task named "ANewTask" exists (case-insensitive).

if ($scheduledTasks -ne $null)
* Runs the unregister code only if the task exists.

Unregister-ScheduledTask -Confirm:$false
* Deletes the task without prompting for confirmation.


Why Unregister a Scheduled Task?
* To remove unnecessary tasks. Tasks that are no longer needed can clutter Task Scheduler.
* To prevent unwanted execution. Stops scripts or programs from running automatically when they’re not needed.
* To free system resources. Each scheduled task consumes a small amount of memory and CPU when triggered.
* To correct mistakes or updates. If a task was created with incorrect parameters or a wrong script path, unregistering allows you to recreate it correctly.
* For security and compliance. Removing outdated or potentially unsafe tasks prevents unauthorized scripts from running.
* To clean up after testing or labs. Helps maintain a tidy environment in teaching or demo setups.


