# Scraping Champlain Classes

Put the following html file in your "C:\xampp\htdocs" directory. Make sure your web server is on and you can access to your page from a web browser.

<img width="503" height="176" alt="image" src="https://github.com/user-attachments/assets/1d0e577b-9a61-4e70-b209-ddc332129b35" />

<img width="937" height="395" alt="image" src="https://github.com/user-attachments/assets/8d4bd55b-3f14-4cec-b174-52490e5b3cad" />

Observe the HTML structure of the page (by right click -> inspect) on your web browser. You should see that the data is in table format.

```
<tr>  -> Table Row
<td> -> Table Column
```

<img width="515" height="272" alt="image" src="https://github.com/user-attachments/assets/a3e05788-d3e0-4100-92dd-50992bd9ece5" />


Write a PowerShell function that Scrapes the table from the web page and saves the content to a custom object.

ScrapesTable.ps1

<img width="729" height="455" alt="image" src="https://github.com/user-attachments/assets/a8d85b97-3436-44d8-8859-9ffa197d89d4" />

Call the function from another script file (using dot notation) and print the returned table to make sure it is working. Your results will be similar to this:

CallFunctions.ps1

<img width="428" height="699" alt="image" src="https://github.com/user-attachments/assets/a4252be1-cb3b-46b1-866e-0dd14293d4ed" />

## Improving 

Lets improve on it. Days property does not seem very standard. We can turn it to an array by a translator function. Write a translator function where your first function is.

* A. Takes the table returned from the first function
* B. Replaces Days property with an actual array of days
* C. Returns the renewed table

(Hint: This exercise is intended to get you familiar with Wildcards)


daysTranslator

<img width="653" height="474" alt="image" src="https://github.com/user-attachments/assets/2e481574-8cef-4cd0-9070-86e03d4f28a7" />


Results should be like this:

<img width="1233" height="693" alt="image" src="https://github.com/user-attachments/assets/a1b907e4-1052-4ee8-8f40-58f746c88382" />


## Lets start the queries:

List all the classes of the instructor, Furkan Paligu

<img width="986" height="719" alt="image" src="https://github.com/user-attachments/assets/1f2c1777-3842-4a85-afb1-8934415e0ca9" />


List all the classes of JOYC 310 on Mondays, only display Class Code and Times. Sort by Start Time

<img width="1042" height="431" alt="image" src="https://github.com/user-attachments/assets/786ac4bd-a4fe-46f7-b99f-c86a9f388332" />


Make a list of all the instructors that teach at least 1 course in one of the courses: SYS, NET, SEC, FOR, CSI, DAT. Sort by name and make it unique

<img width="772" height="527" alt="image" src="https://github.com/user-attachments/assets/4ae8c8d3-034c-4822-8f52-febb7a232eb8" />

Group all the instructors by the number of classes they are teaching, sort by the number of classes they are teaching

<img width="867" height="542" alt="image" src="https://github.com/user-attachments/assets/31323903-05a8-4cfb-82b9-29434a6fc37c" />






