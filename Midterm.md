## Midterm

The team that is in charge of determining indicators of compromise (IOC) created a web page that serves on: 
* 10.0.17.6/IOC.html 

Even though the list is short at the moment, they will add more entries over time. 

You are in charge of writing PowerShell scripts that will scrape their web page and look for Apache access log records that contain these indicators.

### `Challenge-1:` Write a PowerShell function that obtains IOC from the given web page. The results should look like this:

<img width="533" height="480" alt="image" src="https://github.com/user-attachments/assets/b363e8c0-0ea0-41e8-b9b1-fd6f91da806d" />


***

### `Challenge-2:` Write a PowerShell function that obtains apache access logs. 

Here is the access.log file you can work on: [https://drive.google.com/file/d/1Ib6XMUQpsMAvyWwNOBMLIChTM29hcy0t/view?usp=sharing](https://drive.google.com/file/d/1Ib6XMUQpsMAvyWwNOBMLIChTM29hcy0t/view?usp=sharing) 

The results should look like this:

<img width="853" height="567" alt="image" src="https://github.com/user-attachments/assets/1c739d17-e326-4760-8e3c-d1b4fe70a4cd" />


*** 

### `Challenge-3:` Write a PowerShell function that takes the logs and indicators as input and return only the logs that contain any of the indicators in the Page property.

The results should look like this:


Share screenshots of both code and results for every challenge. No GitHub submission is required.

If you are not sure how much of the results will fit into the screenshots, look at the example screenshots that I have above. You can share different screenshots for your script and its results. However, for each challenge, there has to be at least 1 script screenshot and 1 results screenshot. 






