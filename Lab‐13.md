# Champlain Courses and Bash

## Pre-Lab

In order to complete the lab, you will need xmlstarlet tool. Use the following command to install:

sudo apt-get install xmlstarlet

If you do not have curl already:

sudo apt-get install curl

<img width="522" height="294" alt="image" src="https://github.com/user-attachments/assets/4e3a0f30-1c64-422c-8afc-2538dc547294" />

*** 

## Lab

Download the two bash scripts

courses.bash scrapes a given web page for Champlain College class schedule from the address:
* [http://10.0.17.6/Courses.html](http://10.0.17.6/Courses.html)

assignment1.bash utilizes the courses.txt file created by courses.bash. It has a menu to process the entries for the user with a menu.


## `Deliverable-1:` Do a little research and explain what the following lines of commands do (separately):

* https://xmlstar.sourceforge.net/doc/xmlstarlet.txt

* xmlstartlet is a set of command-line utilities to query, transform, validate, and edit XML documents.

`xmlstarlet format --html --recover 2>/dev/null`
* https://askubuntu.com/questions/350208/what-does-2-dev-null-mean 
* format = formats XML documents
* --html = input is HTML
* --recover = try to recover what is parsable 
* 2> = redirects stdout to a file
* /dev/null = takes any input and throws it away


`xmlstarlet select --template --copy-of "//html//body//div//div//table//tr"`
* select = select data or query XML documents (XPATH, etc)
* --template = specify what template is going to be used 
* --copy-of = print copy of XPATH expression 
* "//html//body//div//div//table//tr" = Copy of these specific areas 


`(what is --copy-of and how is it different than --value-of)`
* --copy-of prints a copy of the XPATH expression, printing out the text content of the elements selected. Meanwhile --value-of prints a value of the XPATH expression, including tags, attributes, and the entire XML fragment. 

Courses.bash has a problem. Because of this problem, it is not able to scrape Courses.html. 

## `Deliverable-2:` Fix this problem and submit a screenshot of the contents of the courses.txt. It will be similar to this:

<img width="876" height="96" alt="image" src="https://github.com/user-attachments/assets/dc2045be-db5a-46cf-9785-bc51041e6480" />

Hint: 
* Pay attention to `"//html//body//div//div//table//tr"` while right clicking on Courses.html and inspecting its contents.


## `Deliverable-3:` Complete the TODO items in assignment1.bash and submit your code to GitHub. Share your link.

<img width="1650" height="775" alt="image" src="https://github.com/user-attachments/assets/e507bc97-73e6-4739-86e3-8e17752a03ff" />

<img width="1828" height="785" alt="image" src="https://github.com/user-attachments/assets/f570cd54-abf7-4c3e-8506-d8e4aef99b84" />

