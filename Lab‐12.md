# Emailing Failed Login Incidents

## Installing ssmtp:

sudo apt-get update

sudo apt-get install ssmtp

## Editing ssmtp conf:

sudo nano /etc/ssmtp/ssmtp.conf

Here is the configuration (don't forget to use your own email):
```
root=(email goes here)
mailhub=smtp.gmail.com:587
AuthUser=(email)
AuthPass=(Your Auth Pass - no spaces)
UseSTARTTLS=Yes
```

Sending email (don't forget to use your own email):

* echo "To: fpaligu@champlain.edu" > emailform.txt
* echo "Subject: Security Incident" >> emailform.txt
* echo "Test" >> emailform.txt
* cat emailform.txt | ssmtp [fpaligu@champlain.edu](mailto:fpaligu@champlain.edu)

## `Deliverable-1:` Share a screenshot of your successful email attempt.

<img width="679" height="266" alt="image" src="https://github.com/user-attachments/assets/631e41f2-84c4-4f66-aefd-7f321100d3db" />

## Obtaining Failed Logins

Within userlogs-1.bash file

Have getLogins function implemented. It has Todo items for getFailedLogins function and its email delivery. Complete the Todo items with a little bit of research and experimentation. 

## `Deliverable-2:` Todo - 1 from userlogs.bash 

## `Deliverable-3:` Todo - 2 from userlogs.bash

## `For deliverables 2 and 3` - share screenshots of your script and received emails

<img width="507" height="437" alt="image" src="https://github.com/user-attachments/assets/de709a2f-add5-4f88-8d78-0f9b19f3d7e6" />

<img width="485" height="173" alt="image" src="https://github.com/user-attachments/assets/c5e69b96-d804-4009-b5fd-d9ea63413fff" />

<img width="498" height="92" alt="image" src="https://github.com/user-attachments/assets/aa6a1a69-6e99-40ca-8b27-6ecfb06f0916" />


## Scheduling with cron

Listing scheduled tasks:

`crontab -l`     => Should give "co crontab for ..." in the beginning


## Editing scheduled tasks:

`crontab -e`

For the editor, I have chosen nano. You can choose what you want.
*  -> 1  (for nano) 
* This will open the tasks file.

Read the explanations to get familiar with adding tasks.

<img width="496" height="117" alt="image" src="https://github.com/user-attachments/assets/9d4b8a63-5dd0-4ae7-ab86-9527c2a277f8" />

<img width="552" height="275" alt="image" src="https://github.com/user-attachments/assets/c34f9074-238c-4d2a-b5a6-22ac0dab8a38" />


To run your script everyday at 15:20 (3.20pm) (don't forget to adjust the time and path for yourself)

For me, I set it at 10:45 pm

```
45 22 * * * /bin/bash -c "/home/fpaligu/SYS320-01/week14/userlogs-1.bash"
```

<img width="651" height="298" alt="image" src="https://github.com/user-attachments/assets/407d6aec-15fc-425e-acc6-3ca8ef8314a8" />

To learn how to define tasks better: cat /etc/crontab
* This will give you an example job/task definition

<img width="535" height="282" alt="image" src="https://github.com/user-attachments/assets/e5c463ff-3271-460a-8416-4ade58241a7a" />

You can use "crontab -l" to see if your task has been added successfully.

## Permissions:

You might need to give execute permissions to your script for cron to be able to execute it.

chmod +x userlogs.bash

## `Deliverable-4:` Screenshot of scheduled task listed with "crontab -l"

<img width="643" height="295" alt="image" src="https://github.com/user-attachments/assets/65d497dc-5e93-4a59-bb23-ffdb2895b773" />

## `Deliverable-5:` Screenshots of received emails that match to the scheduled task listed.

<img width="1413" height="97" alt="image" src="https://github.com/user-attachments/assets/bbc3dfeb-2e5d-457d-85a2-c484e3d3dcf1" />


