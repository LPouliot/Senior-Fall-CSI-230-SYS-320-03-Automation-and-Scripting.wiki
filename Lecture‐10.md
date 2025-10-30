# Linux Bash File Access and Into to Functions

## File Access and Log Analysis

Accessing access.log under /var/log/apache2 for access records to our website. 
However, this is hard to read

The tail -f option lets you view the last ten lines of the file. This option is useful for tracking log
 files in real-time as this command will update when new data is added to the same file.

<img width="923" height="335" alt="image" src="https://github.com/user-attachments/assets/b5c6d54c-b96a-4d4f-9d73-f57b6278584e" />

The cut command here helps us see it with Date/Time along with the page that was requested.

HEAD is an HTTP method that is used only to get headers of a web page instead of the whole
web page.

GET and POST are methods to transfer information with HTTP. 
* GET method requests through URL. [www.192.168.241.131/helloworld.html](about:blank) requests the helloworld.html with a GET Request.

--line-buffered option is used for real time monitoring. It tells not to wait on the outputs and instead display them line by line as they are available.

egrep is grep with option –E meaning regex.

<img width="920" height="105" alt="image" src="https://github.com/user-attachments/assets/61db2240-bc85-4e99-ad27-1ee9f6a25d9b" />


Here we are adding a new command, the trim command (tr)
* We are trimming out characters that we don’t want. In this case it is the [] and “.
* This helps us to trim some of the unnecessary characters and make it look nicer.

We can also use cut with individual fields vs. ranges. 
* In the example, we are saying we actually don’t want the -400, which is the timezone for the logs.
* The timezone can be important with logs because all logs for central monitoring should be in the same timezone, or it can be confusing if an attack occurs as to when it actually happened.
* For this example it’s okay. 

So, this is what is happening:
* getting the last 10 logs
* Searching for any HTTP logs where the response code was 404 (file not found)
* Then we are choosing the fields we want using cut with the space delimiter.
* And now we are trimming off unnecessary characters so it is easier to read. 

<img width="934" height="420" alt="image" src="https://github.com/user-attachments/assets/56ff4a66-6fdc-4879-b96a-a668931e557b" />


One of the issues with the previous logs is that we knew when the website was accessed, what status code was received, the method used (GET, POST, etc.), and the page accessed (or attempted).
 
One VERY important thing that we are missing is the IP, which can tell use which computer was accessing the logs. That is field 1, so we added that to the command above.

What if we know exactly when an event occurred? Maybe we might want to limit the logs we are seeing to a specific timeframe!

<img width="920" height="534" alt="image" src="https://github.com/user-attachments/assets/50b11fc5-9d58-41e6-8156-bb1f0ab98341" />


## Bash Functions

## Single Line Function

Alright, let's talk about one of bash's quirky features: the single line function. 

Now, I know some of you are thinking "wait, we can write functions in bash?" - absolutely! And for those of you who've dabbled in bash before, you might not have seen this compact syntax yet.

So what we're looking at here are two different ways to write the exact same function - and they both work identically. The difference is purely stylistic.

The first example shows the more traditional approach: my_function () with the parentheses right after the function name, then our curly braces with the function body.

The second example adds the optional function keyword at the beginning. So it's function my_function () instead of just my_function (). Both are completely valid - it's really just a matter of preference or coding style.

Now, what's this function actually doing? 

* It's capturing the output of echo "Hello World" into a variable called param, then echoing that variable back out and piping it through grep to filter for lines containing "Hello". 
* When we call my_function, we get "Hello World" as output - well, specifically the "Hello" part gets highlighted because grep found it.
* Notice the semicolons separating each command - that's how we write multiple commands on a single line in bash. Without those semicolons, bash wouldn't know where one command ends and the next begins.

These single line functions are super handy when you're working directly in the terminal and need something quick. 

You can just type them right at the command prompt without creating a script file.

But fair warning: if your function gets more complex, break it into multiple lines. Your future self - and anyone else reading your code - will thank you.


<img width="868" height="304" alt="image" src="https://github.com/user-attachments/assets/087599f5-e5f9-4ccf-b4a3-419a92909b36" />

## Function Definition

Best practice to use the function command - helps a lot! 

Okay, now let's look at how you'd typically write and use functions in a real script file. This is going to be your bread and butter when you're writing actual bash scripts.

So we've got a file called myfunctions.bash
* Notice that .bash extension. 
* You might also see .sh out there in the wild, both are common. 

We define our function: function dosomething() with the curly braces on separate lines. 
* This is the multi-line format we talked about earlier - much more readable than cramming everything on one line, right? 
* Inside, we're just echoing "Doing Something" - keeping it simple for demonstration purposes.

Now here's the important part: we run this script from the terminal with bash myfunctions.bash.

When we do that, bash reads through the entire script, defines the function dosomething, and then... nothing happens. Wait, what?

Here's the catch that trips up a lot of beginners: just defining a function doesn't execute it. 


<img width="668" height="350" alt="image" src="https://github.com/user-attachments/assets/83ffa51a-acf1-4a25-8ae2-95b53b54e11e" />


This is how you actually write and execute functions in a bash script file.

Here's the critical part: at the bottom of the script, we have dosomething with no parentheses. That's our function call. This is what actually executes the function. 

Without this line, the function would just be defined but never run.

So when we run bash myfunctions.bash from the terminal, bash reads the script top to bottom: it sees the shebang, defines the function, then hits that dosomething call and executes it. That's when we see "Doing Something" printed to our screen.

This is the standard pattern you'll use constantly: define your functions at the top of your script, then call them when and where you need them. Clean, organized, and reusable.


<img width="833" height="413" alt="image" src="https://github.com/user-attachments/assets/2103109b-183e-4bb0-84bc-865637dcbd77" />


## Function Parameters


This slide is really important, and I'm going to be honest, this trips up even experienced programmers when they first start working with bash. 

We're talking about variable scope, and specifically the difference between local and global variables in functions.

Let's walk through this step by step because the output might surprise you.

* At the top of our script, we set var1 to 'A' and var2 to 'B'. These are global variables - they exist throughout the entire script.
* Now look inside our function my_function. We're doing two things: First, we declare var1 with the local keyword and set it to 'C'. Second, we set var2 to 'D' - but notice there's no local keyword here. That's going to make all the difference.
* So let's trace through the execution:

* * Before the function runs, we echo our variables and get var1: A, var2: B. Makes sense, right? Those are our global values.
* * Inside the function, we echo again and get var1: C, var2: D. The function is seeing its own local copy of var1 which is 'C', and it's also seeing var2 as 'D'.
* * Now here's where it gets interesting - after the function executes: var1 is back to 'A', but var2 is now 'D'. Wait, what?

* Here's what happened: Because we used the local keyword with var1, that 'C' value only existed inside the function. It was like a temporary variable that disappeared when the function finished. 
* The global var1 was never touched, so it stayed as 'A'.
* But var2? We didn't use local, so when we set it to 'D' inside the function, we actually modified the global var2. That change persisted after the function finished.

This is a really common source of bugs in bash scripts. If you forget to use local inside your functions, you might accidentally overwrite global variables and cause weird behavior elsewhere in your script.

The rule of thumb: if you're creating a variable inside a function that should only exist in that function, always use the local keyword. It'll save you hours of debugging headaches.

For the CS folks, this is similar to scope in other languages, but bash doesn't enforce it automatically - you have to be explicit with that local keyword.


<img width="907" height="373" alt="image" src="https://github.com/user-attachments/assets/165c91a6-ef6f-4098-9866-3cb9b3951522" />

When a local variable is set inside the function body with the same name as an existing global variable, it will have precedence over the global variable.

Global variables can be changed from within the function.


## Function Return

Alright, now we need to talk about function returns in bash - and this is going to be different from what most folks are used to from languages like Python, Java, or C.

Let's look at what we've got here. 

* We have a simple function called my_function that echoes a message and then has this return 89 statement. 
* We call the function, and when we run the script, we see "Things from the function." printed to the screen. 
* But what about that return 89? Where did it go?

* * Here's the thing that catches everyone off guard: In bash, the return keyword doesn't return a value like you'd expect in other programming languages. Instead, it returns an exit status or return code.
* * These are integers from 0 to 255, where by convention, 0 means success and anything non-zero indicates some kind of error or specific status condition. 
* * So return 89 isn't giving us back the number 89 as data - it's setting an exit code of 89.

Those exit codes are really important when you're chaining commands together or writing automated scripts. A non-zero exit code can trigger error handling, stop a pipeline, or alert you that something went wrong.

Think of return in bash as more like "here's how things went" rather than "here's your answer." It's status information, not data.


<img width="743" height="466" alt="image" src="https://github.com/user-attachments/assets/62570167-f124-41d3-a423-f20ff033b818" />

The return status can be specified by using the return keyword, and it is assigned to the variable $?. The return statement terminates the function.

Now, how do you actually access that exit code? You use the special variable `?` immediately after the function runs. 

If we had added `echo $?` right after calling `my_function`, we'd see 89 printed out. 

But here's the catch - `?` only holds the exit status of the *most recent* command or function. If you run another command before checking it, that value is gone.

So you might be thinking, "Wait, if I can't return actual data with return, how do I get values out of my functions?" Great question! In bash, you typically do one of three things:

* Echo the value - your function outputs the data, and you capture it with command substitution like result=$(my_function)
* Use global variables - have the function modify a global variable (though we just talked about why you need to be careful with this)
* Use the return code - if you just need to signal success/failure or a simple status

<img width="401" height="307" alt="image" src="https://github.com/user-attachments/assets/dd552bd7-85dc-4573-a963-d9eb420bbe54" />

<img width="606" height="115" alt="image" src="https://github.com/user-attachments/assets/440d6cdf-e473-446b-a47b-57eafdb8fbef" />

Using a parameter for return 

This example really drives home what we were just talking about with variable scope and how to actually get data out of bash functions.

So we've got our function my_function that does one thing: it sets a variable called intAssignedHere to 77. Notice anything missing? There's no local keyword here. Then we call the function, and immediately after, we echo that variable - and we get 77 printed out.

* This works because intAssignedHere is a global variable. 
* Even though we assigned it inside the function, since we didn't use local, it's accessible from anywhere in the script after the function runs.
* Now, this is one of the common patterns for "returning" data from bash functions - you just set a global variable inside the function and then access it afterward. It works, and you'll see this pattern in a lot of bash scripts out in the wild.
* But - and this is important - remember what we talked about earlier with var2 changing unexpectedly? 
* This is that same behavior, just used intentionally. You're modifying global state from inside your function.

Is this bad? Not necessarily. It depends on your use case.
 
* If you're writing a small, simple script and you need to get a value out of a function, this is straightforward and clear. 
* But as your scripts get more complex, having functions modify global variables can make your code harder to reason about and debug. 
* You have to remember which functions modify which globals, and in what order things happen.


<img width="374" height="324" alt="image" src="https://github.com/user-attachments/assets/6fbe335d-e946-43d5-9b3f-f0edce745bd7" />

<img width="844" height="117" alt="image" src="https://github.com/user-attachments/assets/c7b96bb0-2387-4dd8-bfa1-d94c0d8f2629" />


Sending the value to stdout using echo or printf

Now we're looking at what many consider the "cleaner" way to return data from bash functions - using echo or printf to send values to standard output and capturing them with command substitution.

* Inside my_function, we create a local variable called func_result set to 77 - notice that local keyword, so this variable only exists inside the function. 
* Then we echo a message that includes that value: "From func: 77".
* Now here's the key line: func_result="$(my_function)". Those dollar sign and parentheses - $(...) - that's command substitution. 
* It runs the function and captures everything that function sends to stdout (standard output). 
* So whatever gets echoed inside the function gets stored in our outer func_result variable.

The advantage over the global variable approach? Your function is more self-contained and predictable. It doesn't have side effects on global state. Anyone reading your code can see exactly what goes in (the function call) and what comes out (whatever's captured in the variable).

<img width="426" height="321" alt="image" src="https://github.com/user-attachments/assets/eb5bd9e4-1808-47bd-b68b-5c2d25d7f9d4" />

<img width="713" height="101" alt="image" src="https://github.com/user-attachments/assets/c1f1a10f-57f0-4a48-9d31-53f152f4350d" />

## Some HTTP


404 Not Found
* Everyone's seen this one, right? You click a broken link, you get "404 - Page Not Found." At its core, this means the server can't find what you're asking for. The URL doesn't exist, the endpoint isn't there, or the specific resource you're requesting is gone.
* In a browser, it usually just means "this page doesn't exist" - maybe it never did, or maybe it was deleted.

200 OK
* This is the "everything's fine" status code. Your request worked, and you're getting what you asked for. But the actual meaning of "success" varies depending on what HTTP method you used:
> 
> GET requests - This is the most common. You asked for a resource, and here it is in the response body. You request a webpage, you get the HTML. You query an API endpoint, you get the JSON data back. Everything worked as expected.
>
> HEAD requests - For those who haven't used HEAD before, it's like GET but you only get the headers back, not the actual body content. It's useful when you just want metadata - like checking if a file exists or how large it is, without downloading the whole thing. A 200 with HEAD means "yes, this exists and here's the info about it."
>
> POST requests - POST is typically used to create something or submit data. A 200 response means "I received your data, processed it successfully, and here's information about what happened." The response body usually contains details about the created resource or the result of the operation.


400 Bad Request
* The server cannot or will not process the request due to something that is perceived to be a client error (e.g., malformed request syntax, invalid request message framing, or deceptive request routing).

401 Unauthorized
* Although the HTTP standard specifies "unauthorized", semantically this response means "unauthenticated". That is, the client must authenticate itself to get the requested response.

403 Forbidden
* The client does not have access rights to the content; that is, it is unauthorized, so the server is refusing to give the requested resource. Unlike 401 Unauthorized, the client's identity is known to the server.


## ufw Firewall

This screenshot shows a system administrator working with UFW, Ubuntu's firewall management tool. Let's break down what's happening and why it matters.

ufw status numbered
* The first command checks the firewall's current state. 
* The output shows "Status: inactive",  meaning the firewall rules are configured but not actually protecting the system yet. Think of it like having a security system installed but switched off.

ufw enable
* This activates the firewall. 
* The system will be inactive first, so you need to enable it. Once executed, we see the confirmation: "Firewall is active and enabled on system startup"
* Now it's both running and will automatically start whenever the server reboots.

<img width="922" height="451" alt="image" src="https://github.com/user-attachments/assets/215a97a7-eaee-423f-af67-6ed481625a6c" />


This screenshot demonstrates the immediate effect of firewall rules. Let's walk through the cause and effect relationship here.
ufw deny from 192.168.241.1 to any port 80
* This command creates a new firewall rule that says: "Block any traffic coming from IP address 192.168.241.1 that's trying to reach port 80 on this server." 
* The system confirms with "Rules updated".

The browser window shows the result - a connection failure when trying to access 192.168.241.131/helloworld.html. 

<img width="838" height="489" alt="image" src="https://github.com/user-attachments/assets/098a8720-1a50-40eb-95ed-d6818b60f762" />

ufw delete 2
* This demonstrates UFW's numbered rule management system. Remember from the first screenshot that each rule has a number - this command removes rule #2 from the firewall configuration.

<img width="858" height="509" alt="image" src="https://github.com/user-attachments/assets/24e89a55-00f4-42ad-9a02-46232bb94db7" />


Here's something important to know: UFW is actually a frontend for iptables. When you use UFW commands, under the hood it's configuring iptables rules for you. UFW makes things simpler and more user-friendly, but iptables gives you much more granular control and power.

Think of it like this: UFW is the automatic transmission, iptables is the manual transmission. UFW gets you where you need to go easily, but iptables lets you fine-tune everything.

Another way is block is to use iptables.

iptables –A INPUT –s <IP Address> -j DROP     🡺 this till block the IP address

iptables –L INPUT –v –n       🡺 to see your list

You can use      iptables –F       🡺 to reset

<img width="909" height="235" alt="image" src="https://github.com/user-attachments/assets/3fa10062-e680-440a-8d43-1a8ed28d2477" />








