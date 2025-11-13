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





