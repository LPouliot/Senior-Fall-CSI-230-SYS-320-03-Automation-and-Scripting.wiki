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








