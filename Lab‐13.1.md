# Reading Tables

10.0.17.6/Assignment.html serves a website that gathers readings from two different sensors and displays them to the user in two different tables:

<img width="441" height="721" alt="image" src="https://github.com/user-attachments/assets/cc44669a-6630-4354-be64-68c5be47e2ec" />

Research and choose a tool for web scraping (Or manually process the results yourself).

`Will be using xmlstarlet - since it is already installed within the VM`
* _Or should be_ 

Write a script that scrapes the given website and merges the tables in the output.

## Notes:

Expect different number of rows for grading. However, 1st and 2nd table will always have the same number of columns.

if you are having difficulty, ask for hints to instructor. If this assignment is very difficult for you, it means you are not doing it right.


## Proff's Method: 

Obtain 3 different table columns to 3 different variables (3 instead of 4 because date is same in both tables).

Count the number of lines in one of the outputs

Loop and print values one after another.

```
echo .... head -n $i | tail -n 1  => allows you to print specific line of a variable
```

### [How to Parse XML File in Bash Script?](https://www.tutorialspoint.com/how-to-parse-xml-file-in-bash-script)

## [XmlStarlet Command Line XML Toolkit User's Guide](https://xmlstar.sourceforge.net/doc/UG/xmlstarlet-ug.html)

## [how to? xmlstarlet to extract HTML data by id](https://stackoverflow.com/questions/22021494/how-to-xmlstarlet-to-extract-html-data-by-id)

## Move the website information onto a HTML page

```
curl -s http://10.0.17.6/Assignment.html > Assingment.html
```

## parce xmlstarlet through the new file

```
xmlstarlet sel -t -m "//table" -v "." Assignment.html
```

## `Deliverable-1:` Upload your script to GitHub and share the link.

When the script is run, the output should be similar to this:

<img width="1634" height="418" alt="image" src="https://github.com/user-attachments/assets/f6a9dc7e-9a42-4969-857f-e91f40782473" />
