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








