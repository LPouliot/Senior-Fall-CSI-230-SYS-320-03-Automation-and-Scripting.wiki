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
:>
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

Alright, so this slide shows you another really handy syntax for looping - the brace expansion with ranges and increments.

Look at the first loop: for i in {1..10}. 
1. The curly braces with two dots create a range from 1 to 10. 
1. So i takes on the values 1, 2, 3, all the way up to 10. 

We're using echo -n here
* The -n flag means "don't add a newline at the end," so all the numbers print on the same line with just a space between them. 
* That's why you see "1 2 3 4 5 6 7 8 9 10" all on one line in the output.

Then we echo a blank line and "---" just to separate our outputs visually.

Now the second loop is where it gets interesting: for j in {0..10..2}. 
* This is brace expansion with an increment. 
* The syntax is {start..end..increment}. 
* So we're starting at 0, going up to 10, but incrementing by 2 each time. 
* That gives us 0, 2, 4, 6, 8, 10 - only the even numbers. 
* Again, echo -n keeps everything on one line.

This is super useful when you need specific numeric sequences without having to use seq or write out all the numbers manually. 
* Want every third number? {0..20..3}. 
* Want to count backwards? {10..1} or {10..1..-1}.

It's a cleaner, more Bash-native way to handle numeric ranges compared to using command substitution with seq. 

Just remember - this is brace expansion, so it's evaluated before the command runs, not during execution.


## Read - xtra

Could use instead of cut

<img width="892" height="429" alt="image" src="https://github.com/user-attachments/assets/292fea5e-be33-49d7-bbd4-a410c2984ca4" />

So this is a really practical example showing how you can read multiple fields from a line at once using the read command.

Look at line 10 - we've got while read first second xtra. 
* Instead of reading the entire line into one variable like we did before, we're splitting it into multiple variables. 
* The read command automatically splits input by whitespace, so the first word goes into first, the second word goes into second, and here's the cool part - everything else goes into xtra.
* Let me show you what's happening in the output. 
>
> We're piping the contents of access.txt into our script. 
>
> Looking at that bottom section, you can see a typical access log entry - it's got an IP address, some dashes, a timestamp in brackets, and then the HTTP request details.
>
> When read processes this line, it takes the first field "172.25.2.69" and puts it in first. 
>
> The second field, which is just a dash "-", goes into second. 
>
> And then everything remaining - all that timestamp and HTTP request info - gets stuffed into xtra.
>
* That's why in the output you see the IP address printed three times (once per line from the file), followed by the dash three times. 
* We're not printing xtra in this example, but it would contain all that remaining log data.

This is super useful for parsing structured data like log files, CSV-ish data, or any text where you know the format and want to grab specific fields. 

You don't have to process the whole line as one blob - you can split it right as you read it.


# Arrays

## Arrays

<img width="908" height="461" alt="image" src="https://github.com/user-attachments/assets/83e10e1b-fcec-4427-b0e2-681fe43e2b25" />


Alright, arrays in Bash - this is where things get a bit more like traditional programming languages.

First, line 3 shows how to create an array: allThreads=(1 2 4 8). 
* Just wrap your values in parentheses with spaces between them. Simple as that.

Now, accessing array elements uses this bracket syntax with the @ symbol. 
* Line 5 shows ${allThreads[@]} - that is the proper way to print all elements in an array.
* Line 6 shows ${allThreads[2]}, which is the third element - that's 4.
* Line 7 is important: ${allThreads} without any index just gives you the first element. 

Now check out the first loop starting at line 10. 
* We're looping with for t in "${allThreads[@]}" - that iterates over each element. 
* So t takes on 1, then 2, then 4, then 8. 
* Each value gets printed on its own line.

The second loop at line 16 is even cooler. 
* We're using "${!allThreads[@]}" - notice that exclamation mark. 
* That gives us the indices of the array, not the values. 
* So i becomes 0, 1, 2, 3. 
* Then inside the loop, we print both the index and the value at that index using ${allThreads[$i]}. 
* That's why you see "0 - 1", "1 - 2", "2 - 4", "3 - 8" in the output.

This is super useful when you need to track position while iterating, or when you're working with arrays that might have gaps in the indices.

## Assoc Array

<img width="835" height="306" alt="image" src="https://github.com/user-attachments/assets/7ef785c4-85a2-4db5-9ce7-ed8188917846" />

So now we're moving into associative arrays, which are incredibly powerful. 
* Think of them like dictionaries or hash maps in other programming languages.

Line 6 shows the declaration: declare -A cnt. 
* That -A flag is critical - it tells Bash "this is going to be an associative array, not a regular indexed array." 
* Without that flag, you'd just have a normal array with numeric indices.

The key difference here is that associative arrays let you use strings as keys instead of just numbers. 
* So instead of accessing elements like array[0] or array[1], you could do something like cnt["apple"] or cnt["banana"]. 
* You're using meaningful names as your indices.

The comments mention this is also known as a hash table or dictionary - those are the same concept from other languages. 

The -A option is what allows you to say "I want to use words or phrases as my keys, not just sequential numbers."

This is super useful for counting occurrences of things. 
* Say you're processing a log file and want to count how many times each IP address appears - an associative array is perfect for that. 
* You'd do something like cnt[$ip_address]++ and Bash would automatically track the count for each unique IP.


## ! - @

<img width="895" height="434" alt="image" src="https://github.com/user-attachments/assets/733d508b-4ca2-4716-af96-e0320d3d12ed" />

Alright, so this is where we see the associative array in action, and there's some advanced Bash syntax here that's really powerful but can be confusing.

Starting at line 12, we're reading from input with while read id xtra. 
* Remember, id gets the first field and xtra gets everything else. 
* Then on line 14, we've got let cnt[$id]++. 
* * This is the magic of associative arrays - we're using whatever's in id (which is an IP address) as the key, and we're incrementing its count. 
* * So if we see the same IP multiple times, its count goes up
* * The let command tells Bash to do arithmetic.
* Now line 18 shows direct access: ${cnt[192.168.241.1]}. 
* * We're literally using that IP address string as the key to look up its count.
* * Line 19 shows ${cnt[@]} - that's getting all the values from the array, which is why the output shows "4 6 5" - those are the counts for each unique IP.
* Here's where it gets really interesting. Line 20 shows ${!cnt[@]} - notice the exclamation mark. 
* * Just like with regular arrays, that gives us the keys instead of the values. 
* * So the output shows "192.168.241.1 172.25.2.69 127.0.0.1" - those are the IP addresses we counted.

The comments at the bottom are explaining some advanced parameter expansion. 

That $@ expands to all positional parameters, and the exclamation mark does indirect expansion - it treats the value as a variable name and gives you what's in that variable. 

It's meta - you're using a variable to reference another variable's name.

Bottom line: we're counting occurrences of IP addresses using their actual strings as keys. That's the power of associative arrays.

## All Together

<img width="919" height="429" alt="image" src="https://github.com/user-attachments/assets/220bf02f-a476-4774-b01b-63357d31dd14" />

Okay, so this slide brings everything together - it's the complete counter script that shows the full workflow.

We start with declare -A cnt to create our associative array. 

Then we've got the while read id xtra loop that's reading from standard input - notice we're not specifying a file here with redirection inside the loop. 
* Instead, we're piping data into the script from the command line, which you can see at the top right: cat access.txt | bash counter.bash.

Here's something really important that the yellow note points out - we didn't need to redirect input or define any files inside the script itself. 
* The while read loop just reads from whatever's being piped into it. 
* That makes the script more flexible - you can feed it data from any source: a file with cat, output from another command, whatever. 
* It's the Unix philosophy - write tools that work with standard input and output.


So as the loop processes each line, it increments the count for each IP address using let cnt[$id]++. 
* After the loop finishes, we've got our associative array fully populated with counts.

Then lines 14-17 show the output section. 
* We're looping through the keys of the array with for id in "${!cnt[@]}" and using printf to format the output nicely. 
* The format string '%d %s\n' means "print a decimal number, then a space, then a string, then a newline." 
* So we get that clean output: "4 192.168.241.1", "6 172.25.2.69", "5 127.0.0.1".

This is a complete, functional script that counts occurrences - classic data processing with Bash.



# Further Reflections on Log Analysis

## Merge Log Files and Move Them to Working Directory

<img width="891" height="370" alt="image" src="https://github.com/user-attachments/assets/98ab496b-5a0b-464e-968e-4f1cdd2fe013" />


Alright, so this is a practical script for finding and filtering log files, which is something you'll do all the time in system administration.

We start by defining our log directory on line 3: logDir="/var/log/apache2/". 
* That's where Apache keeps its logs on most Linux systems.

Now line 6 is where the real work happens. 
* We're building up a command using command substitution with $(). 
* Let me break down what's going on inside those parentheses.
* * First, we run ls "${logDir}" to list all files in that directory. 
* * Then we pipe that through a series of grep commands to filter what we want. 
* * We're looking for files that contain "access.log" in the name.

Then we use grep -v multiple times - that -v flag means "inverse match" or "exclude." 
* So grep -v "other_vhosts" means "filter out any lines containing 'other_vhosts'", and grep -v "gz" means "exclude any gzipped files." 
We're basically saying "give me the access log files, but not the archived ones, and not the virtual host files."

The result gets stored in the allLogs variable, and when we echo it on line 7, we see just the files we care about: "access.log" and "access.log.1".

This pattern of chaining greps together to progressively filter down to exactly what you want is super common in Bash scripting. 

You start broad with ls, then narrow it down step by step until you've got exactly the files you need to work with.

<img width="931" height="377" alt="image" src="https://github.com/user-attachments/assets/086382b2-f882-4477-bf5c-c8a9ea0037e0" />

Alright, so now we're taking those filtered log files and merging them into a single working file.

Line 11 shows :> access.txt - this is that trick I mentioned earlier. 
* The colon is a no-op command that does nothing, and we're redirecting its nothing output to access.txt. 
* This creates an empty file or clears it if it already exists. 
* So every time we run this script, we start fresh.

Now here's something important on line 13 - the comment says "${allLogs}" doesn't work here. 
* That's because allLogs is a string with space-separated filenames, not an actual array. 
* When you try to loop over it with quotes, Bash treats the whole thing as one item instead of splitting it into separate filenames. 
* So we need to use ${allLogs} without quotes on line 14, which lets Bash do word splitting and treat each filename as a separate item in the loop.

Inside the loop on line 16, we're doing cat "${logDir}${i}" >> access.txt. 
* So we're taking each log file, concatenating the directory path with the filename using ${i}, and then appending its contents to access.txt using that double greater-than. 
* By the end of the loop, access.txt contains all the logs merged together.

Line 19 shows tail access.txt - we're just displaying the last few lines to verify it worked. 
* And you can see in the output at the bottom, we've got actual Apache log entries with timestamps, HTTP requests, all merged into one file.

This is a typical ETL pattern - extract the files you need, transform them by merging, and now they're ready for whatever processing you want to do next.

<img width="719" height="388" alt="image" src="https://github.com/user-attachments/assets/aae0f99a-ebd5-4eb7-8711-f7ece93f5633" />

So this script builds on what we just did - it's checking if our merged log file exists before trying to process it, which is good defensive programming.

Line 4 sets our log file variable to "access.txt". 

Then on line 6, we've got an if statement with a file test: if [[ ! -f "${logFile}" ]]. Let me break that down. 
* The -f tests if a file exists and is a regular file. 
* The exclamation mark negates it, so we're saying "if this file does NOT exist." 
* The double brackets give us that more forgiving Bash syntax we talked about earlier.

If the file doesn't exist, line 8 runs our previous script: bash getLogs.bash. 
* This is calling that merge script we just looked at to create the access.txt file. 
* Smart automation - don't assume the file is there, check first and create it if needed.

Then after the fi on line 9, we move to line 12 where we actually process the data. 
* This is a beautiful Unix pipeline: cut -d' ' -f 1 access.txt | sort | uniq.
* The cut command extracts fields from each line. 
* We're using -d' ' to say "split on spaces as the delimiter," and -f 1 means "give me the first field" - which is the IP address in Apache logs. 
* So we're extracting just the IPs.
* Then we pipe that to sort to alphabetically sort all the IPs. 
* Finally, uniq removes duplicate consecutive lines - but it only works on sorted data, which is why we need that sort first. 
* The result is a list of unique IP addresses from the logs.

This is classic Unix philosophy - chain together simple tools to do complex data processing.

## Working with Pre-Determined Rules

<img width="919" height="304" alt="image" src="https://github.com/user-attachments/assets/8d82f459-799b-437c-ad83-7e2021355d97" />

So this slide is about security - specifically, creating a file with indicators of compromise or attack patterns that we want to look for in our logs.

We're building a file called ioc.txt - IOC stands for "Indicators of Compromise." 
* These are patterns that security folks know are signs of malicious activity.

Look at what we're adding to this file. 
* First, "etc/passwd" - attackers often try to access the password file to get user information. 
* Then "/bin/sh" and "/bin/bash" - these are shell access attempts, which could indicate someone trying to execute commands on your server. 
* The "../" pattern is directory traversal - that's when attackers use ".." to navigate up directory structures and access files they shouldn't be able to reach.
* And at the bottom, "cmd.exe" - that's a Windows command prompt indicator. 
* * If you see that in web server logs on a Linux system, someone's probably running automated scanning tools that don't even know what OS you're running.

The yellow note says these are indicators of attempted attacks, and that's exactly right. 
* When you see these patterns in HTTP requests to a web server, they're red flags. 
Legitimate users don't try to access /etc/passwd through a web browser or navigate with directory traversal.

So we're creating this rules file that we can use to scan our access logs and identify suspicious activity. 

It's like building a watchlist - if we see any of these patterns showing up in requests, we know something fishy is going on and we should investigate that IP address or block it.


<img width="894" height="384" alt="image" src="https://github.com/user-attachments/assets/4f40f361-2b35-4e10-ba11-8af3c1940acb" />


So now we're creating another rules file, but this time it's for legitimate traffic - our allowlist of normal user agents.

We're building useragents.txt with common browser identifiers: Firefox, Chrome, Safari, and Edge. 
* These are the user agent strings that legitimate visitors would send when they access your website. 
* When you browse the web, your browser identifies itself, and these are the normal ones you'd expect to see.

The yellow note makes an important point - any agent that's NOT in this list will be considered an anomaly. 
* So if we see user agents like automated scrapers, bots, or weird custom tools, they'll stand out as suspicious. 
* This is a whitelist approach to security - define what's normal, and anything else is potentially problematic.

Now here's a critical warning at the bottom: "Don't count on -f positions." 
* This is really important when working with Apache logs. 
* The field positions can vary depending on your log format configuration.

Look at the two examples shown. When we use cut -d' ' -f 19 on one log file, we get the Firefox user agent string. 
* But on another log with the same command using -f 22, we get the Chrome user agent. 
* The user agent isn't always in the same field position because log formats can differ - some include extra fields, some don't.
* So if you're writing a script that needs to extract user agents, you can't just hardcode field 19 or field 22. 
* You need to be smarter about it - maybe search for the pattern in the line, or use more sophisticated parsing. 
* Field positions in logs are unreliable, especially if your log format changes or you're processing logs from different sources.

## Simulated Attack

<img width="911" height="359" alt="image" src="https://github.com/user-attachments/assets/986bb4f2-6bd2-48ba-9d39-848816d5c6b0" />


Alright, so this is showing a simulated attack in action - someone trying to exploit the server by requesting "/bin/bash" through their web browser.

Look at the URL bar at the top. 
* They're trying to access "172.25.2.104/bin/bash" - that's attempting to execute the Bash shell through the web server, which obviously shouldn't be possible. 
* The server correctly returns a 404 "Not Found" error because, thankfully, the web server isn't configured to let you just execute shell commands through HTTP requests.

But here's the key - even though the attack failed, it still shows up in the logs. 
* Look at the bottom section. 
* We're using tail access.txt | egrep -i -f ioc.txt - let me break that down. 
* * We're looking at the end of the access log with tail, then piping it through egrep, which is extended grep. 
* * The -i flag makes it case-insensitive, and -f ioc.txt tells it to use the patterns from our IOC file that we created earlier.

And boom - there's the log entry showing the attempted attack. 
* You can see "GET /bin/bash HTTP/1.1" with a 404 response code. 
* The IP address 172.25.2.69 is the attacker. 
* Even though the request failed, we caught it because "/bin/bash" was in our IOC rules file.

This is exactly why we create those indicator files - so we can quickly scan logs and identify malicious activity. 

The attack didn't succeed, but now we know that IP address is probing for vulnerabilities and we can take action - maybe block it, investigate further, or at least keep an eye on it.






