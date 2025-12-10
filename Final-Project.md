# Final Assignment

The team that is in charge of determining indicators of compromise (IOC) created a web page that serves on 
10.0.17.6/IOC.html 

Even though the list is short at the moment, they will add more entries over time. 

You are in charge of writing Linux Bash scripts that will scrape their web page and look for Apache access log records that contain these indicators.

## `Challenge-1:` Write a Linux Bash Script that obtains IOC from the given web page and save it to a file called IOC.txt. 



## `Challenge-2:` Write a Linux Bash Script that lists the apache logs that contain indicators of compromise

The script will take two inputs: log file, ioc file 

The script should only output: IP, date/time, and page accessed

The script should save the output to a file called report.txt

Here is the access.log file you can work on: https://drive.google.com/file/d/1Ib6XMUQpsMAvyWwNOBMLIChTM29hcy0t/view?usp=sharing


## `Challenge-3:` Write a Linux Bash Script takes the report.txt from the previous challenge and turns it to a HTML report. The report should then be moved to /var/www/html directory. 

After calling "bash htmlReport.bash", you should be able to reach to report.html from your web browser.

In this section, use a loop

Hint: 
```
You can achieve this by printing <html>, <body>, <table> tags to the beginning of the file. Then printing </table>, </body>, </html> tags to the end of the file. Loops will be in the middle, reading from report.txt and printing <tr><td> content </tr></td> accordingly.
```












