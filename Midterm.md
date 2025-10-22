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

<img width="838" height="568" alt="image" src="https://github.com/user-attachments/assets/50c0ccb0-b2eb-47fb-a03e-bfa0bb9668b5" />


*** 

### `Challenge-3:` Write a PowerShell function that takes the logs and indicators as input and return only the logs that contain any of the indicators in the Page property.

The results should look like this:


Share screenshots of both code and results for every challenge. No GitHub submission is required.

If you are not sure how much of the results will fit into the screenshots, look at the example screenshots that I have above. You can share different screenshots for your script and its results. However, for each challenge, there has to be at least 1 script screenshot and 1 results screenshot. 


<img width="1104" height="1004" alt="image" src="https://github.com/user-attachments/assets/8a390c2d-f8d0-4fbb-ae6d-b941ee4a26c4" />

<img width="1557" height="1013" alt="image" src="https://github.com/user-attachments/assets/b7a7260a-7e61-4a00-a401-df8f486e90a2" />




