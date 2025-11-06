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












