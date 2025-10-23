# Introduction to Linux Bash

## Bash Comments

You do comments by using
```
#
```

* Or

```
: ‘
‘
```

<img width="688" height="308" alt="image" src="https://github.com/user-attachments/assets/e55852af-8736-419c-b3a5-c9f083cbc6a8" />

<img width="500" height="77" alt="image" src="https://github.com/user-attachments/assets/e7a74a8a-4009-4652-96d8-c8cbf289ba8b" />



However, if we were to change one space:

<img width="624" height="284" alt="image" src="https://github.com/user-attachments/assets/9242b815-1cc9-4e74-b763-a795b592ec06" />


We would get an error:

<img width="692" height="84" alt="image" src="https://github.com/user-attachments/assets/99a6ed1e-69a6-43b6-b977-6c76aa30b079" />


Use your comments for creation of tasks in the beginning.

<img width="654" height="388" alt="image" src="https://github.com/user-attachments/assets/93308eb0-f802-470b-aa93-72a79e58d7d1" />


## Bash Variables

You should put shell variables inside quotation marks to ensure that they are interpreted correctly by the shell. When you use a variable in a shell command or script without quotation marks, **the shell will expand the variable**, which means it will replace the variable with its value.

" " - makes it a string 
* without quotes, would try to execute it as a command

<img width="835" height="283" alt="image" src="https://github.com/user-attachments/assets/c2da2847-5ba3-41fc-8d43-97db8e749051" />


‘ ‘ indicates to use the literal value
* use the one on the bottom
* * help clearly define where a variable is, especially with text

<img width="279" height="396" alt="image" src="https://github.com/user-attachments/assets/fe545453-e938-4c3a-a937-cf886f77ab44" />


## Bash Variables Keeping Results

While assigning values to variables, you cannot have spaces. It needs to be touching.

The opening and closing parentheses tell bash to run this as a command and save the value as the variable i:


<img width="466" height="149" alt="image" src="https://github.com/user-attachments/assets/6cd97a17-425f-4ced-b7cc-7521c5972447" />

We are assigning the variable i a value with the = operator without spaces.

=$(  )  runs the command inside brackets and returns the result to the variable. 
 
Running the IP address (ip addr) command:
*  | = pipe 
* -o = only match 
* -E = regular expressions 

The smaller picture shows the results, and why "${i}" is better 

<img width="909" height="395" alt="image" src="https://github.com/user-attachments/assets/b3c209dd-ec02-48d9-b03d-5c38bba61367" />


## Bash Variable in Execution

Why $i is b a d

<img width="752" height="297" alt="image" src="https://github.com/user-attachments/assets/cf4beec8-f1a7-4608-9f34-f1a4568555e8" />


Why "$i" is eh- but doesn't work all the time 

<img width="539" height="284" alt="image" src="https://github.com/user-attachments/assets/f38a7b65-0f86-49c3-9338-438714fe5d1d" />

using the **head** command to only get one IP at a time 

* for troubleshooting - use loopback address (for us it's 127.0.0.1)

<img width="765" height="296" alt="image" src="https://github.com/user-attachments/assets/b4456cc4-5def-45db-9652-da8f9164b519" />


## Bash User Input

echo prints your output on a new line by default. You can omit trailing newlines by using the n option.

Read will get user input and save it to the the_input parameter.

-n = eliminates the first line 

<img width="580" height="336" alt="image" src="https://github.com/user-attachments/assets/0d065c7d-5892-425c-acbd-c11fe27b10cf" />

<img width="759" height="73" alt="image" src="https://github.com/user-attachments/assets/d63121ba-8551-44a1-813c-842346ca0d37" />


## Bash If & If File Exists

If uses double square brackets. Single brackets can be used as well. 

However, single brackets don’t support comparison operators.

<img width="625" height="138" alt="image" src="https://github.com/user-attachments/assets/5b3a4a1a-e504-4cde-9b28-e6257b17115d" />

<img width="897" height="212" alt="image" src="https://github.com/user-attachments/assets/bc69d705-667c-400c-a44a-6cc1f7cc631c" />


## Bash If, ElseIf, Else and exits

If supports the structure:

1. Condition

1. Then

1. Elif

1. Then

1. Else

1. Fi

|| = or 

==  = equal to 

Else = kinda the checker 

fi = end/finish 

<img width="618" height="398" alt="image" src="https://github.com/user-attachments/assets/dc0adcb4-eb76-4954-ac4c-c648d7b0ca68" />


## Command Line Arguments


<img width="692" height="444" alt="image" src="https://github.com/user-attachments/assets/574f8ceb-3c18-48b8-b868-25ad128be6b8" />

<img width="446" height="238" alt="image" src="https://github.com/user-attachments/assets/2cc8a2eb-dbc3-4825-b02a-7e3ab7a3c995" />

<img width="915" height="149" alt="image" src="https://github.com/user-attachments/assets/3b25dcb7-079d-4efa-b101-a09e6d789e26" />























