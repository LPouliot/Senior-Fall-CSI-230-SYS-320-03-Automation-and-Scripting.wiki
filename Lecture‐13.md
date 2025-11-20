# Web Scraping with Bash

## Curl it?

You can obtain web pages with network communication tools such as curl

Then process the information yourself 

```

Let's start with the basics - how do you actually GET a web page from the command line?

Meet curl - this is your web browser for the terminal

The -s flag means 'silent', so don't show me the progress bar, just give me the content

Look at what we got back; raw HTML!

Everything you see in your browser is built from this HTML code

The <html>, <head>, <body> tags structure the page

The <a href='index.html'> is a hyperlink. The href attribute tells you where it points

Now here's the thing, this is great, but it's just raw data

We need to PROCESS this to extract the information we actually want

That's what web scraping is; pulling out the useful bits from all this HTML noise

```

For some of you, you may have used wget before. curl is like wget, but more powerful and flexible. You can use it for GET requests, POST requests, authentication, cookies, etc. It's incredibly versatile


<img width="605" height="170" alt="image" src="https://github.com/user-attachments/assets/bc1ac883-9c68-4049-8858-edb526e98478" />


## Curl it!


```
# Basic GET request
curl https://example.com

# Save output to a file
curl -o page.html https://example.com

# Follow redirects
curl -L https://bit.ly/demo

# Send POST request with data
curl -X POST -d "name=John&age=25" https://api.example.com/users
```

Supports multiple protocols (HTTP, HTTPS, FTP, etc.)

Often used for API testing or downloading files

Can send GET, POST, PUT, DELETE requests


Let's look at common curl patterns you'll use all the time

Basic GET request,  just curl https://example.com. Simplest form, fetches the page

Save to file with -o. This is useful when you want to cache the page or process it later

Follow redirects with -L. Many URLs redirect (like bit.ly links), -L follows them automatically

Send POST requests with -X POST -d - this is how you submit forms or send data to APIs

Curl supports tons of protocols, like HTTP, HTTPS, FTP, and even more obscure ones

You'll use curl constantly for API testing, downloading files, and of course web scraping

For some of you, you may have used wget before. curl is like wget, but more powerful and flexible. You can use it for GET requests, POST requests, authentication, cookies, etc. It's incredibly versatile.

## Curl it!

```
# Send JSON data
curl -X POST -H "Content-Type: application/json" \
     -d '{"user":"alex","role":"admin"}' https://api.example.com/add

# Add authorization header
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/data

# Display request and response headers
curl -v https://example.com

# Download multiple files
curl -O https://example.com/file1.txt -O https://example.com/file2.txt
```

Include custom headers or authentication

Combine with JSON data for APIs

Now let's look at more advanced curl features

Sending JSON data, notice the -H flag sets the Content-Type header
* Modern APIs expect JSON format, not form data
* You need to tell the server 'hey, I'm sending JSON' with the header

Authorization header - many APIs require authentication
* Bearer $TOKEN is a common pattern - the token proves you're authorized
* You'd get this token from logging in or API key generation

Verbose mode with -v - this shows you EVERYTHING
* Request headers sent, response headers received, SSL handshake details
* Super useful for debugging - why isn't this working? Use -v to see what's actually happening

Download multiple files with -O multiple times

Custom headers and authentication are critical for real-world scraping - many sites check these

## Manually Processing With Awk


<img width="610" height="224" alt="image" src="https://github.com/user-attachments/assets/7d5a72b4-3cb6-43cc-93f0-02f17065f4bd" />


‘awk’ can help catching some patterns. [More here](https://www.geeksforgeeks.org/awk-command-unixlinux-examples/) 

So we've got this HTML blob, now what?

We could write complex parsing logic, OR we can use tools that are built for text processing

Meet awk, one of the most powerful text processing tools in Unix

Look at this command: we're curling a URL, then piping it to awk

The pattern /href/ tells awk 'only give me lines that contain href', i.e. our links
{print} means print those matching lines

Result: we've filtered thousands of HTML lines down to just the hyperlinks

AWK is OLD (created in 1977) but it's still one of the best tools for this job

The link to GeeksforGeeks has tons of awk examples. I highly recommend bookmarking that.

`Important concept:` AWK thinks in terms of fields and records. A record is usually a line, and fields are words separated by delimiters. It's like a super-powered version of cut and grep combined.

## Awk

<img width="609" height="174" alt="image" src="https://github.com/user-attachments/assets/d8d114b5-bc08-499a-8457-b300342e05de" />

Setting field separator as “><“

Returning the lines that include the keyword “href”

Print 3rd word separated 

Let's break down this awk command piece by piece because it's doing something clever

First: -F'[><]' sets the field separator
* Normally awk splits on whitespace, i.e. spaces or tabs
* But HTML is structured with angle brackets a.k.a. greater than or less than, so we're telling awk 'split on > or <'
* The square brackets with angle brackets inside mean 'any of these characters'

Second: '/href/' is a pattern match
* Only process lines that contain the word 'href'
* This filters out all the non-link HTML

Third: {print $3} means print the third field
* After splitting by < and >, the third chunk is what we want
* In class demo:
* * cat index.html
* * Ask the class: What would be in the first field if we split by ><?
>
> Nothing, because it’s everything up to the first > or <
* * Ask the class: What would be in the second field if we split by ><?
>
> Ans: <a href="index.html" and <a href="page2.html"
* * Ask the class: What would be in the third field if we split by ><?
>
> “Main Page” and “Second Page”

Not perfect, but it's extracting the href part

## Awk Examples
```
# Print all lines containing "error"
awk '/error/ {print}' log.txt

# Print 2nd column from a CSV
awk -F',' '{print $2}' data.csv

# Filter by numeric condition
awk '$3 > 100 {print $1, $3}' report.txt
```

Here are practical awk patterns you'll use constantly

First: Print lines containing 'error' from log.txt
* This is basic log analysis, finds all error messages
* Super useful for debugging

Second: Print 2nd column from CSV
* -F',' sets comma as delimiter
* {print } gives you second column
* This is how you extract specific columns from spreadsheet data

Third: Filter by numeric condition
*  > 100 is a condition; means only process rows where column 3 is over 100
* This combines filtering with extraction
* Example: find all sales over 00, find all scores above 90

## Sed - Stream Editor Basics

```
Sed   -i   's/find/replace/g'   file.txt
```

s: 
* This is the substitute command. It tells sed that you want to perform a substitution operation. It's the first character in the expression and is always followed by a delimiter (commonly a slash /)

g: 
* This is the global flag. When included at the end of the expression, it tells sed to replace all occurrences of the pattern in the line. Without the g flag, only the first occurrence of the pattern in each line would be replaced.

Now let's talk about sed, the stream editor

If awk is for extracting and filtering, sed is for TRANSFORMING

The basic pattern is: sed 's/find/replace/g'

Let's break that down:
* s means 'substitute' - this is a find-and-replace operation
* First part after first / is what you're looking for, or “finding”
* Second part is what you're replacing it with
* g at the end means 'global' - replace ALL occurrences on each line
* Without g, it only replaces the FIRST match on each line

The -i flag means 'in-place' - modify the actual file, don't just print to screen

`BE CAREFUL with -i - it changes your file permanently!`

Always test without -i first, or make a backup

## Sed Examples

```
# In-place replace with backup
sed -i.bak 's/localhost/127.0.0.1/g' config.ini

# Insert a line after match
sed '/\[database\]/a host=127.0.0.1' settings.conf

# Comment out lines starting with #
sed 's/^/#/' file.txt

# Remove trailing whitespace
sed 's/[[:space:]]*$//' data.txt
```

Here are practical sed patterns you'll encounter

In-place replace with backup
* -i.bak enables in-place editing, meaning the original file is modified directly. The .bak suffix instructs sed to create a backup copy of the original file with the extension .bak (e.g., config.ini.bak).
* 's/localhost/127.0.0.1/g'
* * ‘s is the substitute command.
* * /localhost/ is the pattern to search for (the original string).
* * 127.0.0.1 is the replacement string.
* * g is the global flag. Without this flag, sed would only replace the first occurrence of "localhost" on each line. With g, it replaces all occurrences on every line.
* config.ini is the input file that sed will read and modify.
* The command sed -i.bak 's/localhost/127.0.0.1/g' config.ini uses the sed (stream editor) utility to modify a file called config.ini in place, replacing all occurrences of "localhost" with "127.0.0.1", and creating a backup of the original file.

Insert line after match; this is really useful for config files
* '/\[database\]/a host=127.0.0.1'
* * /\[database\]/ is the address or pattern that triggers the action. 
* * The square brackets [ and ] are special characters in regular expressions, so they are "escaped" with a backslash (\) to match them literally. 
* * This pattern looks for the exact text [database].
* a is the append command. This command tells sed to insert the following text on a new line immediately after the line that matches the address/pattern.
* host=127.0.0.1 is the text that will be appended after the match.
* settings.conf is the file being altered.
* The command sed '/\[database\]/a host=127.0.0.1' settings.conf uses the sed utility to read the file settings.conf and append the line host=127.0.0.1 immediately after any line that matches the pattern [database].

Comment out lines - prepend # to every line
* 's/^/#/'
* * s tells sed to substitute
* * In regular expressions, the caret (^) is an anchor that matches the very beginning of a line.
* * We are substituting a # at the beginning of every line, which effective comments out ever existing line in a script.

Remove trailing whitespace - those annoying spaces at end of lines
```
* 's/[[:space:]]*$//'
* * s is the substitute command
* * [[:space:]]*$ is the regex that matches whitespace
* * [[:space:]] is a 	POSIX character class that matches any whitespace character (spaces, tabs, etc.).
* * * is a quantifier meaning "zero or more occurrences" of the preceding character class, i.e. one or more matches of whitespace.
* * In regex the dollar sign ($) is an anchor that matches the very end of a line.
* * // is an empty replacement string. Because we have left it empty, whatever is matched will be deleted).
* * The command sed 's/[[:space:]]*$//' data.txt uses the sed utility to process the file data.txt and remove all trailing whitespace from the end of every line.
```

## What do you think is in new.txt?

Original File

<img width="361" height="73" alt="image" src="https://github.com/user-attachments/assets/a6520bec-bf95-4947-ae96-9fcb88efc2dd" />

Command Run

<img width="606" height="41" alt="image" src="https://github.com/user-attachments/assets/38cf703a-a889-4f59-ae26-270e4ec39c6a" />

Here's a practical security example

Original file shows IP addresses with descriptions; maybe this is internal documentation

The command uses a complex regex pattern - let's break it down
* [0-9]\{1,3\} means 1 to 3 digits
* \. is a literal period (escaped because . usually means 'any character')
* The pattern matches xxx.xxx.xxx.xxx - any IP address format

What does it do?


## Sed Example

<img width="564" height="125" alt="image" src="https://github.com/user-attachments/assets/ca78d464-0b93-4371-a0a3-586ed7243564" />

The result shows all IPs replaced with REDACTED

Notice the rest of the text is unchanged - just the IPs are hidden

This is safer than manually finding and replacing - regex catches all patterns

You could extend this to redact emails, phone numbers, SSNs, credit cards

Pattern for email: 
* sed 's/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/REDACTED/g'
* This is a real compliance requirement in many industries - GDPR, HIPAA, PCI-DSS

## Sed

<img width="539" height="213" alt="image" src="https://github.com/user-attachments/assets/f3e454c8-075a-44c8-8efa-caefce97f766" />

Now let's look at a real web scraping example using multiple sed commands

This is a pipeline where each sed command transforms the output of the previous one

Let's go through each transformation:

First: `sed 's/<\/tr>/\n/g'`
* Replace every closing table row tag with a newline
* Why? We want each table row on its own line for processing
* The backslash before the forward slash is escaping; we need to tell sed 'this / is part of the HTML, not part of the sed command

Second: `sed -e 's/&amp;//g'`
* Delete the HTML entity for ampersand
* &amp; is how HTML represents &
* We're replacing it with nothing because the replacement part is empty
* This cleans up our data

Third: `sed -e 's/<tr>//g'`
* Delete all opening table row tags
* We don't need them anymore, they're just noise now

Fourth: `sed -e 's/<td[^>]*>//g'`
* <td matches the start of a table cell tag
* [^>]* means 'any characters that are NOT >' zero or more times
* This catches <td> AND <td class='something'> AND <td id='whatever' style='color:red'>
* The [^>] means 'not >', so we keep going until we hit the closing bracket
* This is using a regular expression negated character class

Fifth: `sed -e 's/<\/td>/;/g'`
* Replace closing table cell tags with semicolons
* This creates a delimiter we can use later to split fields
* The last two commands are removing specific HTML patterns
* Notice how each sed command does ONE thing. This is good practice.
* You could combine them with -e, but separating makes it easier to debug

Web scraping is often 80% data cleaning and 20% extraction. HTML is messy, inconsistent, and full of special cases.

## What does this do?

```
curl -s https://api.example.com/users |
  awk -F'"' '/email/ {print $4}' |
  sed 's/@.*//'
```

Let's test your understanding - what does this pipeline do?

First: curl -s fetches the API data silently

Second: awk -F'"' '/email/ {print $4}'
* Field separator is double quote character
* Only process lines containing 'email'
* Print the 4th field - this is probably the email address value

Third: sed 's/@.*//'
* Replace @ and everything after it with nothing
* This removes the domain from email addresses

So overall: fetch user data, extract emails, keep only the username part
* Why would you do this? 

Maybe checking for duplicate usernames across different domains

## What does this do?

```
curl -s https://example.com/data.txt |
  awk '$2 > 50 {print $1, $2}' |
  sed 's/,//g'
```

Another challenge - analyze this pipeline

First: curl -s downloads a data file

Second: awk '$2 > 50 {print $1, $2}'
* This is a numeric filter - only rows where column 2 is greater than 50
* Prints columns 1 and 2 from matching rows
* Example data might be: name, score, rank - this finds high scores

Third: sed 's/,//g'
* Remove all commas from output
* Cleans up formatting - maybe numbers have commas like 1,000

What's it doing overall?
* Answer: Download data, filter numeric values above 50, clean formatting
* This could be filtering sales over 0, scores over 50 points, ages over 50, anything numeric
* The sed at the end removes commas - turns '1,000' into '1000'
* Why? Maybe you want to do math on these numbers later, commas break that
* This pattern (fetch, filter by condition, clean) is super common in data processing
* Notice how we're building increasingly complex pipelines

## Tools

You can use web scraping tools written in Python, bash, and other languages.

Tools differ based on your needs and what you are trying to do.
 
Instead of learning a single tool, it is better to learn how to research and use different tools.

In our class activity, we will work with a script that utilizes xmlstarlet, which needs to be installed in your VM.



There are TONS of web scraping tools out there:
* Python has Beautiful Soup, Scrapy, Selenium
* Node.js has Puppeteer, Cheerio
* Bash has curl, lynx, w3m, xmlstarlet

Which one should you learn? ALL OF THEM, sort of

Here's the reality: the tool you need depends on the job
* Simple static HTML page? curl and sed/awk are perfect
* JavaScript-heavy site that loads content dynamically? You need something like Selenium
* XML or properly formatted HTML? xmlstarlet is your friend
* Need to interact with the page, fill forms, click buttons? Puppeteer or Selenium

So instead of learning ONE tool perfectly, learn:
* How to read documentation quickly
* How to search for the right tool for the job
* The fundamental concepts that apply to all scraping
* Basic debugging techniques

This is a critical professional skill. The tools change every few years, but the ability to learn new tools lasts your whole career

For our class activity, we're using xmlstarlet
* It's a command-line toolkit for processing XML and HTML
* Much more structured than awk/sed, it understands the document structure
* You'll need to install it: sudo apt-get install xmlstarlet



## Real-World Use Cases

Monitoring threat intelligence feeds

Extracting IOCs (Indicators of Compromise) from security blogs

Monitor game prices across storefronts, alert on sales, track historical pricing

Monitor Nexus Mods and Steam Workshop for trending content and track downloads/ratings

Track GitHub commits or automated dependency update detection

Build datasets when official APIs don't exist or lack needed data

Let's talk about WHY you'd actually use web scraping in the real world

Security applications:
* Automatically collect IOCs from security blogs
* Extracting indicators of compromise, such as IP addresses, domains, file hashes from reports
* These go into your security tools for blocking or alerting

Game programming applications:
* Monitor game prices - Steam, Epic, GOG - alert when wishlist games go on sale
* Track mod repositories - see what's trending on Nexus Mods or Steam Workshop
* Competitive intelligence - what are other games doing?

General CS/DevOps applications:
* Track GitHub commits - know when dependencies update, security patches release
* Automated dependency monitoring - are you using outdated libraries?
* Build datasets when APIs don't exist - sometimes you just need the data

All of these save HOURS of manual work

Example: manually checking 20 game prices daily takes 30 minutes - or 2 seconds with a script

Example: monitoring 50 GitHub repos for updates - impossible manually, easy with automation

This is automation in action - computers doing repetitive tasks so you don't have to





