# Final Assignment

The team that is in charge of determining indicators of compromise (IOC) created a web page that serves on 
10.0.17.6/IOC.html 

Even though the list is short at the moment, they will add more entries over time. 

You are in charge of writing Linux Bash scripts that will scrape their web page and look for Apache access log records that contain these indicators.

## `Challenge-1:` Write a Linux Bash Script that obtains IOC from the given web page and save it to a file called IOC.txt. 

<img width="794" height="157" alt="image" src="https://github.com/user-attachments/assets/9eabb8e5-0e13-4f1e-868e-b03c7261800c" />

<img width="946" height="232" alt="image" src="https://github.com/user-attachments/assets/a6b11e1e-34d9-4c4c-9597-445ad0edfc8d" />



## `Challenge-2:` Write a Linux Bash Script that lists the apache logs that contain indicators of compromise

The script will take two inputs: log file, ioc file 

The script should only output: IP, date/time, and page accessed

The script should save the output to a file called report.txt

Here is the access.log file you can work on: https://drive.google.com/file/d/1Ib6XMUQpsMAvyWwNOBMLIChTM29hcy0t/view?usp=sharing

<img width="925" height="409" alt="image" src="https://github.com/user-attachments/assets/2d62cf7e-6f77-4068-b2dc-c0889c211d88" />

<img width="929" height="360" alt="image" src="https://github.com/user-attachments/assets/04a41a5a-0943-467e-ac9c-a409a8623aae" />


## `Challenge-3:` Write a Linux Bash Script takes the report.txt from the previous challenge and turns it to a HTML report. The report should then be moved to /var/www/html directory. 

After calling "bash htmlReport.bash", you should be able to reach to report.html from your web browser.

In this section, use a loop

Hint: 
```
You can achieve this by printing <html>, <body>, <table> tags to the beginning of the file. Then printing </table>, </body>, </html> tags to the end of the file. Loops will be in the middle, reading from report.txt and printing <tr><td> content </tr></td> accordingly.
```
<img width="692" height="546" alt="image" src="https://github.com/user-attachments/assets/49e2034e-78e5-4d5f-bcdb-fcdf15418bca" />

<img width="881" height="81" alt="image" src="https://github.com/user-attachments/assets/c3464276-f719-4031-9ca6-f48ea30af898" />


<img width="692" height="87" alt="image" src="https://github.com/user-attachments/assets/d328f5d0-9567-4ab4-9c19-4be9f4cb9ff5" />

<img width="475" height="347" alt="image" src="https://github.com/user-attachments/assets/c0486b6a-8d85-4b5d-84f1-cb1260c06b5a" />








