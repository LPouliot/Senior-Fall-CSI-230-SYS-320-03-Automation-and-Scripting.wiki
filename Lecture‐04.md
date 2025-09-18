# PowerShell Flow Control


## Part 1 If/Else and Switches

<img width="905" height="403" alt="image" src="https://github.com/user-attachments/assets/e43a4c36-2cd0-413f-a0f1-a9f60a0d27d7" />

<img width="804" height="395" alt="image" src="https://github.com/user-attachments/assets/8c80ac3c-bf99-4511-b265-0c8440d118d4" />


## PowerShell checking empty/null

<img width="826" height="432" alt="image" src="https://github.com/user-attachments/assets/98d9fce1-cf6a-4390-b0c6-37645742bec0" />


## String Comparisons with -like

<img width="904" height="357" alt="image" src="https://github.com/user-attachments/assets/f602b6f4-7928-4fe7-81d0-0269d7f1fcd0" />


## Wildcard Characters

```
* = Match zero or more characters

a* matches aA, ag, and Apple
a* doesn't match banana
```

```
? = Match one character in that position

?n matches an, in, and on
?n doesn't match ran
```

```
`* = Match any character as a literal (not a wildcard character)

12`*4 matches 12*4 
12`*4 doesn't match 1234
```

```
[ ] = Match a range of characters
[a-l]ook matches book, cook, and look
[a-l]ook doesn't match took
```

```
[ ] = Match specific characters
[bc]ook matches book and cook
[bc]ook doesn't match hook
```

<img width="418" height="333" alt="image" src="https://github.com/user-attachments/assets/620bd744-0a8a-43cb-adbb-a504288289ef" />

## Regex & -match

-match checks if string contains regex:

* 'book' -match 'oo’  => returns true

<img width="659" height="321" alt="image" src="https://github.com/user-attachments/assets/e9cfdd76-a3fb-4e64-8096-afb89152cba0" />


## -contains

-contains checks if a value is in a collection

***

# Part 2 Arrays

## Array Initialization and Count

@ sign is used to define arrays and collections

**Count** gives number of elements

<img width="606" height="303" alt="image" src="https://github.com/user-attachments/assets/43fda8fe-7904-4876-a6f8-983f0c99b9d7" />

<img width="572" height="339" alt="image" src="https://github.com/user-attachments/assets/69de2079-155e-498c-a8f9-61bff41e823f" />


## Array Access

<img width="897" height="211" alt="image" src="https://github.com/user-attachments/assets/09c2317a-195f-4482-a168-6e4feccef031" />

<img width="617" height="332" alt="image" src="https://github.com/user-attachments/assets/fe9d6b31-37de-413a-bec1-3d93eafdd5b8" />

<img width="495" height="274" alt="image" src="https://github.com/user-attachments/assets/81e5dd50-346f-416f-8ddc-440b8104418c" />

<img width="453" height="322" alt="image" src="https://github.com/user-attachments/assets/a33a9db9-9b1e-4e41-be5b-12052e107896" />

<img width="506" height="134" alt="image" src="https://github.com/user-attachments/assets/fb1e4cd3-0ac8-4914-b949-3c532b4a1036" />


## Array Access and Update

<img width="647" height="252" alt="image" src="https://github.com/user-attachments/assets/e528f6d7-17e8-418b-a67f-62dbe8ac958b" />


## Array –join, -contains, -in

<img width="810" height="346" alt="image" src="https://github.com/user-attachments/assets/a7c8263e-aade-4001-b34a-ea35a115afde" />


## [pscustomobject]


<img width="645" height="451" alt="image" src="https://github.com/user-attachments/assets/3c3c6cfe-dc38-4d11-8ff4-4685adc17fb7" />

***

# Part 3 Functions

## Function Definition

<img width="924" height="468" alt="image" src="https://github.com/user-attachments/assets/f44bc30b-f38d-43dc-ac11-3b916bef39dc" />


## Function Call

<img width="933" height="446" alt="image" src="https://github.com/user-attachments/assets/38ff7e39-b123-47db-be2a-bde3245ae0a9" />


## Dot notation

Helps call functions from other script files

After dot notation, the functions in the other script files can be used in the current script file.

<img width="614" height="137" alt="image" src="https://github.com/user-attachments/assets/ba116ee8-0c07-4887-ad97-f8327e418e21" />









