# Ubuntu Apache Logs

## Creating Ubuntu Apache Logs:

Steps: 
* Update Ubtunu 
* Install Apaceh2
* Start Apache2
* Check Status
* Get IP address and take note 
>
> 10.0.17.24
> 
* Open a web browser via IP address to verify 

## `Deliverable-1:` Screenshot similar to the one above, showing access to the default apache2 page (with IP address showing at URL).

<img width="1030" height="722" alt="image" src="https://github.com/user-attachments/assets/5a62a69a-4a6f-4db9-8d86-203f6b98129f" />

Let's create a few pages. Remove the default index.html in /var/www/html and create your own index.html with the following content:


Index.html: 

<img width="393" height="226" alt="image" src="https://github.com/user-attachments/assets/3222abcd-3b2e-4c7d-9c59-a3687ddbd17d" />

page1.html

<img width="387" height="230" alt="image" src="https://github.com/user-attachments/assets/ee56a2c1-1a95-490d-8743-cb7a936e5257" />


page2.html

<img width="375" height="231" alt="image" src="https://github.com/user-attachments/assets/1e3c65e7-2fa4-4ab9-85b3-ed4ef7575010" />


Browse through your pages from your web browser by clicking on the links a few times (this will create logs):


<img width="142" height="125" alt="image" src="https://github.com/user-attachments/assets/fe35c339-43e2-4e88-a7a1-0f75e0974f84" />

<img width="170" height="133" alt="image" src="https://github.com/user-attachments/assets/6723a70d-ffb7-408b-b57a-9c0237a62533" />

<img width="187" height="130" alt="image" src="https://github.com/user-attachments/assets/d0e4a020-94c4-4c3c-9eba-8e52aad2b67b" />


Install curl 

Access to your web page using curl

<img width="378" height="232" alt="image" src="https://github.com/user-attachments/assets/d4280bc9-8901-4d61-90e4-9e6f6d7bd217" />


Create a script called basic_access_intruder.bash that will access to the web page 20 times in a row:

Create the basic_access_intruder.bash file in week11 directory of your working directory

1. It will have a for loop that will execute 20 times.

1. In your for loop, call curl (from the screenshot above but with your ip address)

## `Deliverable-2:` Share screenshot of the contents of your basic_access_intruder.bash and screenshot of it running like one below:

<img width="448" height="334" alt="image" src="https://github.com/user-attachments/assets/bf16e965-f421-4f27-8824-edfd6e73fc62" />

<img width="1447" height="871" alt="image" src="https://github.com/user-attachments/assets/e46ecf83-59e6-4b08-9914-819018533458" />

## Accessing Ubuntu Apache Logs:

Your Apache logs will be under /var/log/apache2/

<img width="547" height="29" alt="image" src="https://github.com/user-attachments/assets/d02a43ae-f3ed-4a21-8104-c31afbae051b" />

You can use cat, tail, head and similar terminal commands to obtain the contents of a file

<img width="213" height="82" alt="image" src="https://github.com/user-attachments/assets/15c6681e-9bc8-4e50-8517-b263b859f90f" />

<img width="536" height="70" alt="image" src="https://github.com/user-attachments/assets/d284c335-b02b-41bb-b4cf-5097d600d9dd" />

You can use grep, awk and similar commands to filter the contents of a file

<img width="222" height="145" alt="image" src="https://github.com/user-attachments/assets/6d4b2d3b-8fdd-4daf-b818-482249e915fb" />

<img width="577" height="130" alt="image" src="https://github.com/user-attachments/assets/dec77bce-c686-41a4-a4e2-5439613f8f8e" />

The following script separates the lines (cuts) by space (' ') and only displays 1st and 4th. trim (tr) by delimeter "[" gets rid of the character "["

<img width="296" height="182" alt="image" src="https://github.com/user-attachments/assets/e0de4625-16ca-48cb-b0b1-69bb20fc4b36" />

<img width="533" height="95" alt="image" src="https://github.com/user-attachments/assets/19bedc73-be3b-4437-9bad-912de64bca47" />

## `Deliverable-3:` Utilizing a series of pipes (using "|") with cut, grep, and trim to display only IP address and page name, for records that indicate access to page2.html. Share a screenshot of the contents of your bash file and a screenshot of your script running the one below (but for page2.html):

<img width="662" height="264" alt="image" src="https://github.com/user-attachments/assets/a73d0aa2-821e-40a7-b582-05491628d888" />

<img width="538" height="63" alt="image" src="https://github.com/user-attachments/assets/3a4fbaf5-cadf-4188-8ddb-50a579a4de44" />

## Function Processing Ubuntu Apache Logs:

You can create functions to access content in specific ways

<img width="598" height="350" alt="image" src="https://github.com/user-attachments/assets/df48688e-0699-41cc-8f0f-c540e1b2afbc" />

You can further process the results of one function by using echo on the variable where the results are saved:

<img width="303" height="200" alt="image" src="https://github.com/user-attachments/assets/cfdb5e0f-6fff-40b6-b554-396c4118b099" />

<img width="612" height="180" alt="image" src="https://github.com/user-attachments/assets/3a9554fd-37a9-4269-815e-700d55aa1df6" />


## `Deliverable-4:` Create a function that is called pageCount. This function will return how many times each page was accessed. Share a screenshot of your script. Share a screenshot of your script running like the one below:

**Hint:** You can list only the pages accessed. Then research what "sort, and uniq" commands do in bash. 

<img width="496" height="276" alt="image" src="https://github.com/user-attachments/assets/37b832b1-628e-4830-8637-50d48d644b16" />

<img width="603" height="73" alt="image" src="https://github.com/user-attachments/assets/e03f6c77-c2b2-4718-a5bd-99256ece1272" />















