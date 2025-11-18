# Emailing Access to Sensitive File


The following tutorial teaches how to use Incron on Debian

https://www.howtoforge.com/tutorial/trigger-commands-on-file-or-directory-changes-with-incron/

Incron is similar to cron, but instead of running commands based on time, it can trigger commands when file or directory events occur (e.g. a file modification, changes of permissions, etc.).

To ensure champuser and root can use incron:

```
sudo /etc/incron.allow
```

<img width="707" height="81" alt="image" src="https://github.com/user-attachments/assets/b608e32e-c762-4932-82e2-bb2557520968" />


Create an IN-ACCESS rule for the file userlogs.bash , such that:
* When the file is accessed, a script called access.bash will be executed.
* access.bash will log the file access to file called fileaccesslog.txt and
* email user the contents of fileaccesslog.txt


## `Deliverable-1:` Screenshot of the output of incrontab -l

<img width="942" height="37" alt="image" src="https://github.com/user-attachments/assets/fc011531-5061-48f1-a04e-6a9d65631587" />


## `Deliverable-2:` Screenshot of the email you have received after accessing the file.


Unsure why it is still not working to send an email and produce content within the txt file

I attempted to change the script a few times, even deleting and redoing to ensure it was a typo, but it doesn't seem to want to put information within the text file and send it out.



