# Linux Bash Flow Control

## Drive holds further notes

***

# Lets Remember If/Else

## Bash If, ElseIf, Else and exits

If supports the structure:
* Condition
* Then
* Elif
* Then
* Else
* Fi

<img width="621" height="403" alt="image" src="https://github.com/user-attachments/assets/1e2702b2-b887-4e2d-8740-7c75a7cbab37" />


If uses double brackets. Single brackets can be used as well. 

However, single brackets don’t support comparison operators.

<img width="627" height="135" alt="image" src="https://github.com/user-attachments/assets/f9290596-0cfe-4733-aefb-42e667d3fd43" />

<img width="909" height="214" alt="image" src="https://github.com/user-attachments/assets/65aab890-dc4d-40d3-8e37-3a37d12995d3" />

## If/Else “Gotchas”

1. Forgetting spaces around brackets
1. Not quoting variables
1. Confusing string vs numeric comparison
1. Single vs double brackets
1. The semicolon before then
1. Forgetting fi at the end
1. Not checking exit codes properly


Forgetting spaces around brackets
* if [$x -eq 5]  # WRONG - no spaces
* if [ $x -eq 5 ]  # CORRECT
* Those spaces are mandatory. Without them, Bash won't recognize the test command.

Not quoting variables
* if [ $var == "hello" ]  # DANGEROUS - fails if var is empty or has spaces
* if [ "$var" == "hello" ]  # SAFE - always quote your variables
* If $var is empty, the first version becomes if [ == "hello" ] which is a syntax error.

Confusing string vs numeric comparison
* if [ "10" > "9" ]     # String comparison - "10" comes BEFORE "9" alphabetically!
* if [ 10 -gt 9 ]       # Numeric comparison - correct
* Use -eq, -ne, -lt, -gt, -le, -ge for numbers. 
* Use =, !=, <, > for strings.

Single vs double brackets
* Single brackets don’t support all comparison commands. Make sure that you are using single brackets and double brackets appropriately.

The semicolon before then
* if [ condition ]; then  # Semicolon needed if 'then' is on same line
* if [ condition ] # No semicolon because then is on a separate line.
* then

Forgetting fi at the end
* Every if needs a closing fi. Seems obvious, but in long scripts, it's easy to miss.


# String Operations

## String Length

<img width="780" height="384" alt="image" src="https://github.com/user-attachments/assets/616af286-c154-44e5-957d-5410b821a038" />

So let's talk about string length in Bash, because the syntax here might look a little weird at first.

We've got a variable called mystring with the value "Hello Bash". 
* Now, when we want to get the length of that string, we use the pound sign or hash symbol - #. 
* So ${#mystring} gives us the length, which in this case is 10 characters.


Now here's where it gets interesting. Look at line 7 - we're doing some arithmetic. 
* We want to subtract from the length, right? We're taking 8 minus the length of the string. 
* To do arithmetic operations in Bash, you need to wrap the expression in $(( )) - that's the double parentheses with a dollar sign in front. 
* That tells Bash "hey, treat this as a mathematical operation, not just a string."
* Without those double parentheses, Bash would just treat it as literal text. But with $(( )), it actually calculates 8 minus 10 and gives us -2.


So remember: accessing the length uses the hash symbol - ${#variable}. 

And if you want to do any kind of math with that length or any numbers, you need the $(( )) syntax to be operational. It's one of those Bash quirks you just have to memorize.

The output at the bottom shows exactly what we'd expect: the string itself, its length of 10, then 8 minus 10 which is -2.


## Looping Over Strings

<img width="804" height="287" alt="image" src="https://github.com/user-attachments/assets/a528a25b-6c28-436e-9653-245431b3d480" />

Alright, this is a really cool example of looping through a string character by character in Bash.

So we've got our "Hello Bash" string from before, and now we want to iterate through each character. 
* We set up a for loop that starts at position 1 - and yes, Bash starts counting at 0, but we're using 1 here because of how the substring extraction works. 
* The loop continues while i is less than or equal to the length of the string, which we get using that ${#mystring} syntax we just talked about.
* Now here's the important part - look at line 15. 
>
> We're using ${mystring:0:$i}. This is Bash's substring syntax, and it works like this: the first number after the colon is the starting position, and the second number is the length. So ${mystring:0:$i} means "start at position 0 and give me the first i characters."
>
> Look at what happens in the output on the right. First iteration, i is 1, so we get just "H". Then i is 2, we get "He". Then "Hel", then "Hell", and so on. 
>
> Each time through the loop, we're extracting one more character from the beginning of the string until we've built up the entire "Hello Bash" string.

* It's basically showing you how the string grows character by character. Pretty neat way to visualize string manipulation in Bash.

What do you think would happen if I changed the 0 in my substring to 3? “{mystring:3:$i}”


## Decimal / Binary

<img width="661" height="360" alt="image" src="https://github.com/user-attachments/assets/97a0df06-fe9d-41df-a606-28c1a75f9d47" />

Alright, so now we're dealing with binary and decimal conversions in Bash, which can be really useful for certain scripting scenarios.

Starting at line 19, we've got a binary number stored as a string - "11011". 

Now, to convert that binary to decimal, we use this syntax: `$((2#${newVarBinary})).` 
* Let me break that down. The double parentheses tell Bash we're doing arithmetic. 
* The 2# prefix tells Bash "hey, interpret what comes next as base-2," which is binary. 
* So we're saying "take this binary number and convert it to decimal." The result is 27, which you can see in the output.

Then on line 23, we're using substring extraction again - ${newVarBinary:0:2}. 
* We're grabbing the first two characters of our binary string, which gives us "11". 
* When we echo that, we just get "11" as a string.

Now here's where printf comes in handy. 
* On line 27, we're using printf '%08d\n' with that "11" value. 
* The %08d is a format specifier - it means "print this as a decimal number, and pad it with leading zeros until it's 8 digits long." 
* So "11" becomes "00000011".
* This is super useful when you need consistent formatting, like when you're working with binary representations or need fixed-width numbers. printf gives you way more control over output formatting than echo does.

So bottom line: use 2# prefix for binary to decimal conversion, and use printf with format specifiers when you need precise output formatting.


# Loops

## Looping Over

<img width="681" height="421" alt="image" src="https://github.com/user-attachments/assets/df7426be-93ec-4a17-bc5e-a8ab42b8f138" />


So let's talk about different ways to loop in Bash, because there's more flexibility here than you might think.

First example at the top - this is straightforward. We're looping over a list of numbers: 1, 2, 3, 5, 6. 
* Notice we just list them out with spaces between them. 
* The loop variable i takes on each value in sequence, and we print it with leading zeros using that printf format we just talked about. 
* You can see in the output we get 01, 02, 03, 05, 06 - all nicely formatted.


Now the second example is where it gets interesting. 
* We're using $(seq 1 4 20) - and this is key. 
* The seq command generates a sequence of numbers. 
* The syntax is seq start increment end. 
* So seq 1 4 20 means "start at 1, increment by 4 each time, and stop when you reach or pass 20." 
* That gives us 1, 5, 9, 13, 17.

And here's the important part - see how we wrapped seq in $(). 
* That's command substitution. 
* We're saying "run this command and use its output as the list to loop over." 
* So instead of manually typing out numbers, we're using the output of the seq command.
* This pattern is super powerful. 
* You can use $() to loop over the output of any command - could be file names from ls, lines from a file with cat, results from grep, whatever. 
* If a command produces output, you can loop over it. That's what makes Bash scripting so flexible for automation.


## Programming Style Loops

<img width="872" height="267" alt="image" src="https://github.com/user-attachments/assets/371ad5ac-3c9e-4b8d-b631-ecf63f02e641" />


So this is really cool - Bash actually supports C-style for loops, which is great if you're coming from a programming background in C, Java, or similar languages.

Look at the syntax here. 
* We've got the double parentheses with three parts separated by semicolons: initialization, condition, and increment. So for (( i=1; i<=${#mystring}; i++ ))
* We're initializing i to 1, checking if i is less than or equal to the length of our string, and then incrementing i by one each time through the loop with that i++.
* This is the exact same loop we saw earlier when we were looping over strings, but now it's written in this programming style instead of the traditional Bash for i in style. 
* Some people find this more intuitive, especially if they're used to C-style languages.
* The output is identical - we're still building up "Hello Bash" character by character using that substring extraction ${mystring:0:$i}. Same result, just a different syntax to get there.
* The key thing to remember is you need the double parentheses for this style. 
* That tells Bash "hey, treat this like C-style arithmetic and looping syntax."
* So if you're more comfortable with traditional for loops from other languages, this is your friend. Use what makes sense to you.


**Writing to files in loop**
```
> Overwrites
```

```
>> Appends
```

Refresh
```
;>>
```

You can use
```
:> tmpfile.txt
```
Instead of touch to refresh the file everytime

<img width="713" height="519" alt="image" src="https://github.com/user-attachments/assets/0a6f6628-0970-4631-8ec0-afc449d08526" />


Alright, so now we're combining loops with file I/O - writing to files within a loop, which is super common in scripting.

First, we use touch tmpfile.txt to create an empty file. 

Then we loop through our string character by character like we've been doing, but now instead of just echoing to the screen, we're redirecting the output to a file using >>.
* This is crucial - the double greater-than sign >> means append. 
* Each time through the loop, we're adding a new line to the file without erasing what was already there. 
* So iteration one writes "H", iteration two adds "He", iteration three adds "Hel", and so on. 
* By the end, our file contains all those progressive substrings, one per line.
* When we cat the file at the end, you can see all our accumulated lines - that's the power of >> for appending.


Now, if we had used a single > instead of >>, that would overwrite the file each time. 
* So we'd only end up with the last line "Hello Bash" in the file because each iteration would wipe out the previous content. 
* That's usually not what you want in a loop.


```
:> tmpfile.txt
```
* is a neat little trick!\
* Here’s what’s happening step by step:
* * `:` is the null command in Bash — it basically means “do nothing successfully.”
* * `>` is redirection, which sends output to a file.
* * tmpfile.txt is the file being written to.
* So when you run :> tmpfile.txt, you’re saying:
* * “Run a command that does nothing, but redirect its (empty) output to this file.”

* Result:
* * If the file doesn’t exist, it’s created (just like touch tmpfile.txt).
* * If the file already exists, it’s emptied (truncated) — cleared to size 0 bytes.
* * Essentially, :> tmpfile.txt “refreshes” or “clears” the file every time, whereas touch tmpfile.txt just updates its timestamp but keeps the content.

<img width="804" height="459" alt="image" src="https://github.com/user-attachments/assets/ebf3f9be-8260-472a-9f1c-6ff9ac6a28db" />

Okay, so now we're doing the opposite - reading from a file inside a loop. 

This is a really common pattern you'll use all the time.
* First, we create and populate the file just like before using > tmpfile.txt to initialize it, then our loop appends all those progressive substrings.
* Now here's the new part - the while read loop at the bottom. 
* * This is the standard way to read a file line by line in Bash. 
* * The syntax is while read -r line. 
> The -r flag is important - it tells read to treat backslashes literally instead of as escape characters. 
>
> Without it, you could lose data if your file has backslashes in it. 
>
> The variable line will hold each line of the file as we iterate through.

<img width="906" height="522" alt="image" src="https://github.com/user-attachments/assets/0d400739-8816-4ba3-be61-96313127bd60" />












