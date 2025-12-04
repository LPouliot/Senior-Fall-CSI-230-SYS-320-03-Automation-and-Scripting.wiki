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
















