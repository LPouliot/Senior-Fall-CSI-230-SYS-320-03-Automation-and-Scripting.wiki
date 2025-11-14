# Emailing Access to Sensitive File


The following tutorial teaches how to use Incron on Debian

https://www.howtoforge.com/tutorial/trigger-commands-on-file-or-directory-changes-with-incron/

Create an IN-ACCESS rule for the file userlogs.bash , such that:
* When the file is accessed, a script called access.bash will be executed.
* access.bash will log the file access to file called fileaccesslog.txt and
* email user the contents of fileaccesslog.txt









