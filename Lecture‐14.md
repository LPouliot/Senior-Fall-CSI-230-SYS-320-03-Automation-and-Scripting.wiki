# Bash and User-Friendly Scripts

Today we'll be working on the networkchecker.bash script, which demonstrates how to make scripts more robust and professional by adding help menus, argument validation, and option parsing using getopts.

By the end of this lesson, you will be able to:
* Create professional help menus for your Bash scripts
* Validate user input and provide meaningful error messages
* Use the getopts built-in command to parse command-line options
* Implement conditional logic to route user commands to appropriate functions
* Apply the ss utility and nmap for network port analysis

Think about professional command-line tools you use, like git, docker, or aws-cli. When you type git --help or docker run --help, you get clear, structured information. That's what we're learning to build today. These skills are essential for:
* System administrators who need to create automation scripts
* Security professionals building incident response tools
* DevOps engineers creating deployment utilities
* Anyone who wants their scripts to be maintainable and user-friendly

We'll be completing a network checking tool called networkchecker.bash. This script can use either nmap or the ss utility to check which ports are listening on a system, either locally or from the network. This is a common security and troubleshooting task.

Today's lesson builds on everything you've learned about functions, conditionals, and variables. We're adding the professional polish that separates a "script that works for me" from a "tool that works for everyone."

## Remember Getting Args as Input

Before we dive into advanced argument handling, let's review the fundamentals. Understanding positional parameters is critical because getopts builds on this foundation.

When you run a Bash script with arguments, Bash automatically assigns them to special variables called positional parameters:
*  = The script name itself (e.g., "checks.bash")
*  = The first argument
*  = The second argument
*  = The third argument
* etc.

Let's break down what's happening in this example:
* Line 1: The shebang tells the system to use bash to interpret this script
* Lines 4-6: We're capturing the positional parameters into named variables. This is optional but makes code more readable. We could use , ,  directly.
* Lines 8-10: We echo each variable, using curly braces ${} for clarity and to prevent potential parsing issues

When we execute the output shows:
* first
* second
* third

Bash sees three space-separated arguments after the script name

It assigns "first" to $1, "second" to $2, "third" to $3

Our script captures and displays them

This simple mechanism is powerful but has limitations:
* You have to remember which position means what
* There's no built-in validation
* It's hard to make arguments optional

That's why we'll learn getopts, it solves these problems!

If I run bash script.sh hello world, what is the value of $0? What about $2

<img width="534" height="271" alt="image" src="https://github.com/user-attachments/assets/3d333790-5272-45b0-88cb-89ff02818110" />

## Number of Args Provided by User

Now that we understand how to ACCESS arguments, let's learn how to VALIDATE them. This is where amateur scripts become professional tools.

The special variable $# contains the COUNT of arguments provided to your script. It does NOT include $0 (the script name itself).

Let's analyze this example in detail:
* Lines 4-6: Capture arguments (same as before)
* Line 8: echo -n prints WITHOUT a newline at the end, so the next output appears on the same line
* Line 9: echo "${#}" displays how many arguments were provided
* Lines 11-21: 
* * If at least 1 argument exists, show the first one
* * If MORE than 1 argument exists, show the second one
* * If EXACTLY 3 arguments exist, show the third one
* When we run with 3 arguments:
* * Number of args: 3
* * Arg-1: CSI
* * Arg-2: 230
* * Arg-3: 01
* * ${#} equals 3
>
> 3 ≥ 1 (true) prints Arg-1
>
> 3 > 1 (true) prints Arg-2
>
> 3 = 3 (true) prints Arg-3
>
* When we run with 4 arguments:
* * Number of args: 4
* * Arg-1: CSI
* * Arg-2: 230
* * ${#} equals 4
> 4 ≥ 1 (true) prints Arg-1
>
> 4 > 1 (true) prints Arg-2
>
> 4 = 3 (FALSE!) does NOT print Arg-3
>
* * The last check used -eq 3 but 4 was provided. This demonstrates exact validation. We're checking for EXACTLY 3 arguments, not "at least 3."

Imagine you're writing a script to create a user account that requires exactly 3 arguments: username, full name, and email. You'd want to reject both too few AND too many arguments.

Without validation, your script might:
* Try to access variables that don't exist ( when only 1 arg provided)
* Produce confusing error messages later in execution
* Silently fail or produce incorrect results
* Leave users frustrated and confused

ALWAYS validate arguments before using them. It's like input validation in any programming language, never trust user input!

<img width="204" height="283" alt="image" src="https://github.com/user-attachments/assets/d6829030-0ee1-4a5a-bc8d-c1104a98828a" />

<img width="394" height="168" alt="image" src="https://github.com/user-attachments/assets/bb0c8f7d-2eab-497a-b10c-a228d5bf5a44" />

## Print Help Function

Excellent! Now we know how to validate arguments. But what happens when validation fails? Do we just print 

"Error"? Absolutely not! Professional scripts provide helpful guidance. That's where help functions come in.
Think about the last time you used a new command-line tool. What did you do when you didn't know how to use it? Probably typed --help or -h, right? Help functions serve as:
* Built-in documentation
* Usage examples
* A safety net for confused users
* A reference that's always available (no internet needed!)

Let's dissect this script line by line:
* First we create the Help function from lines 5-9. Here we are just echoing the appropriate syntax to run the command to the user. If they get the help function, it means they’ve tried to run the script with too few argos.
* Line 11
* * The ! operator means "NOT"
* * So [ ! ${#} -eq 3 ] reads as "if the number of args is NOT equal to 3"
* * Alternative way to write it: [ ${#} -ne 3 ] (ne = not equal)
* * Both work! Use whichever is more readable to you
* Line 12
* * This executes all the echo statements inside the function when the number of args passed is not equal to three.
* * Functions must be DEFINED before they're CALLED (put them at the top!)
* Line 13 is the exit command
* * Immediately terminates the script
* * Prevents any code after this block from running

<img width="608" height="295" alt="image" src="https://github.com/user-attachments/assets/1afc36de-5cca-4841-98f2-ecad850c1d2b" />

Great! We've learned positional parameters, validation, and help functions. Now we're ready for the most powerful technique: getopts. This is where scripts transform from simple tools into professional command-line utilities.

Imagine you're using a backup script: bash backup.sh /home/user monday full
* Which position is the path? The day? The type?
* What if you want to make "full" optional?
* How do you add a "verbose" flag?
* What about a --help option?
* Positional parameters become unmanageable as scripts grow. Enter: getopts!

In this script, we have a similar help function to what we’ve done previously. The biggest difference is that we are using $0 instead of hard coding the name. This is a best practice thing so that if you rename the file you aren’t giving incorrect information to the user.

The while getopts "hv" option loop parses options:
* h means “horizontal”
* v means “vertical”
* The highlighted note “getopts will get options v, or h” is explaining that the script EXPECTS only these two options.

A case statement is a conditional control structure that allows a selection to be made between several sets of program statements.
* Here we are saying while -h or -v are used, print the output according to this statement.
* For h, we are using echo -n which prints the arguments without a new line, meaning horizontal.
* For v, we are using echo with no switch so it will print each argument on it’s own line.
* NOTE: ;; ends that particular option.
* We have also added a ? which will run our help function to provide information on how to use the script.
* esac is case spelled backwards and closes the whole case statement.

Choose if for complex logical conditions or simple true/false checks. Choose case for matching a single value against multiple patterns, especially when dealing with options or structured input where pattern matching is beneficial. case statements often offer better readability and maintainability in these specific scenarios.

Can think of case statements like switch statements.

<img width="1162" height="658" alt="image" src="https://github.com/user-attachments/assets/3ba6eab1-f465-4d29-ab13-a4277483ea90" />

Perfect! We've mastered basic options like -h and -v. But what about options that need additional information? Like -f filename or -u username or -p 8080? This is where getopts becomes truly powerful with option arguments and the special variable $OPTARG.

Imagine a deployment script that needs:
* A configuration file: -c config.txt
* An environment: -e production
* A version number: -v 2.1.4
* We need the option (-c) AND its value (config.txt). getopts handles this elegantly!

Notice the colons after h and v? This is the game-changer! This requires that the option is provided in order to run the script.
* Letter alone (h) = Option doesn't require an argument
* Letter with colon (h:) = Option REQUIRES an argument

Examples:
* hv" - Both -h and -v standalone options
* "h:v" - -h requires argument, -v doesn't
* "h:v:" - Both require arguments
* "h:v:o:" - All three require arguments
* "hvo:" - -h and -v standalone, -o requires argument

The Magic Variable: $OPTARG. When an option requires an argument, getopts automatically captures it in $OPTARG. $OPTARG only exists in the context of the case statement where an argument is expected!

Line-by-line:
* while getopts "h:v:" option
* * The colons tell getopts: "both h and v need arguments"
* * getopts will expect something to follow -h and -v
* case $option in
* * Standard case statement start
* h) case:
* * When -h is found, this code runs
* * ${OPTARG} contains whatever came after -h
* * The spaces around "Argument of h:" are for readability
* * (Remember, in a Bash case statement, a double semicolon (;;) at the end of a pattern clause serves as a terminator)
* v) case:
* * When -v is found, this code runs
* * ${OPTARG} contains whatever came after -v

When we ran it, this is what happened step-by-step:
* Command executed: bash lecture2.bash -v myV
* Script starts
* while getopts "h:v:" option - Enter loop
* getopts processes command line:
* * Finds -v option
* * Because of the colon in "h:v:", knows to look for an argument
* * Finds myV immediately after -v
* * Sets option="v" and OPTARG="myV"
* Case $option in - Evaluates to "v"
* v) case matches
* echo " Argument of v: ${OPTARG} " - Prints "Argument of v: myV"
* ;; - Case ends
* done - Back to while
* No more options - Loop ends

<img width="610" height="312" alt="image" src="https://github.com/user-attachments/assets/d14f8a4f-f9e1-42bd-95f0-e3327504b6bd" />

(((https://www.sans.org/blog/linux-incident-response-using-ss-for-network-analysis/)))

Before we dive into completing the lab, let's understand the tools we're working with: ss and nmap. These are essential network analysis utilities that security professionals and system administrators use daily.

The ss Utility stands for Socket Statistics
* Modern replacement for the deprecated netstat command
* Shows information about network sockets
* Part of the iproute2 package (standard on most Linux systems)
* Much faster than netstat for large systems

<img width="546" height="532" alt="image" src="https://github.com/user-attachments/assets/a9a853ec-ba06-47ad-beab-60c7e304698a" />

(((https://www.sans.org/blog/linux-incident-response-using-ss-for-network-analysis/)))

<img width="1076" height="145" alt="image" src="https://github.com/user-attachments/assets/ede7c448-16a0-4b70-b00c-f705a09a2400" />

(((https://nmap.org/)))

<img width="948" height="270" alt="image" src="https://github.com/user-attachments/assets/fe27611e-c543-46ff-901d-3a3b5c1a6523" />









