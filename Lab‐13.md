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

1- xmlstarlet format --html --recover 2>/dev/null

2- xmlstarlet select --template --copy-of "//html//body//div//div//table//tr" 
(what is --copy-of and how is it different than --value-of)










