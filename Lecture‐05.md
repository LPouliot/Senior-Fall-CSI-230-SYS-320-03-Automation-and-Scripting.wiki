# PowerShell File Content, Web Scraping, and Regex

*** 

# Part 1 File Content

## Get-Content

Get-Content to access file content

Normal Get-Content → gives you the file line by line.

-Raw → gives you the whole file at once.

-Tail  → lets you grab just part of the file.

<img width="566" height="259" alt="image" src="https://github.com/user-attachments/assets/0d88afe3-c7f8-4639-a3f0-b8f0961c29e5" />


## Select-String

Select-String to return lines with specific content.

Get-Content reads the file line by line. Here we are storing the contents in a variable.

When you add select string, it will only print the line(s) that contain that string.

This is helpful if you are looking for errors in a log file. Example:
* $logs = “log.txt”
* $logs | select-string “error”

If you want to know what line the error occurred on:
* select-string -Path “c:\logs\weblog.txt” -Pattern “404”

<img width="546" height="265" alt="image" src="https://github.com/user-attachments/assets/8138d7c8-fb43-4201-acf7-2f10468f19c4" />

You can feed files and file lists to Select-String. 

It would specify where the string was found

You can also store the contents of multiple files in one variable.

That is what we are doing with Get-ChildItem

This enables you to search an entire directory.

<img width="577" height="171" alt="image" src="https://github.com/user-attachments/assets/cd6a7983-7d13-4ec0-9fdd-b134826026aa" />


## Select-String -NotMatch

-NotMatch will return the lines that does not contain your string

You can use logic to -match or -notmatch specific strings. 

Here you are seeing an example where we are once again searching an entire directory

However, we are now looking for any string that does not have the word “random” in it.
 
So, now the output is telling us which file doesn’t have random, which line doesn’t have random, and what is said on that line.

Be careful, because if a line is 500 lines long and only one line has the word random in it, the code will print out 499 lines. (wow!)

<img width="546" height="166" alt="image" src="https://github.com/user-attachments/assets/0c3ea35b-66e8-41b1-80aa-db06246fc461" />

## String Object Functions

Do not forget that strings and lists are objects and have their built-in functions.

Get-Content "test.txt"
* Reads the contents of test.txt.
* By default, it returns an array of strings, one string per line.

Parentheses ( … )
* Force PowerShell to treat the result of Get-Content as a single object so that you can immediately call methods on it.

.Split(" ")
* .Split() is a method of the System.String object.
* It takes the string and splits it wherever it finds a space " ".
* Returns an array of words.

Other examples of functions on a string object:
* .ToUpper → for upper case
* .ToLower → for lower case
* .replace → for replacement
* .Contains
* .StartsWith 

<img width="420" height="229" alt="image" src="https://github.com/user-attachments/assets/357de444-9045-4caf-ac70-431431d0dd00" />


# Part 2 Invoke-Web Request

## Scraping Links

Link Properties: 

```
innerText
outerHTML                       
outerText                         
tagName 
tabindex
class
Aria-label
href 
```

PowerShell can scrape links from web pages using Invoke-WebRequest or Invoke-RestMethod, which return objects containing parsed HTML.

When you use Invoke-WebRequest, PowerShell automatically parses the HTML and exposes useful properties. For example:

* `$scraped_links = Invoke-WebRequest -TimeoutSec 5 https://classlist.champlain.edu/show/courses/semester/fall/type/dayevening`

* * The invoke-webrequest means that it is scraping the HTML for the provided webpage with a timeout of 5 seconds.
```
> 
> All of the HTML is now stored in that variable.
>
> Setting a timeout helps when a website isn’t responding. It will drop the connection attempts after 5 seconds.
```

* $scraped_links.Links

* * $scraped_links.Links gives you a collection of <a> (anchor) elements from the page.
* * An <a> or anchor tag generally defines a hyperlink in HTML

* In PowerShell, when you use Invoke-WebRequest, the <a> tags on the page are turned into link objects that have several useful properties.

`Property examples:`

HTML: `<a href="#">Click me</a>`
* innerText
* * The text content inside the element, without any HTML tags.
* * Powershell: $link.innerText   `# "Click me"`

* outerText
* * Similar to innerText, but may include formatting/hidden text depending on the browser or context.
* * Often less used than innerText.
* * $link.outerText  `# "Click me"`

* outerHTML
The entire HTML of the element, including the element itself and all its children.
$link.outerHTML  `# '<a href="#">Click me</a>'`

* tagName
* * The type of the HTML tag in uppercase.
* * $link.tagName    `# "A"`

* tabindex
* * Controls the tab order when navigating with the keyboard.
* * Can be:
```
> Positive integer → explicit tab order
>
> 0 → follows default tab order
>
> -1 → element is focusable programmatically, but not via Tab key
>
> <a href="#" tabindex="2">Next</a>
```

* class
* * Lists CSS classes assigned to the element.
* * Useful for styling or selecting elements.
* * `<a href="#" class="btn primary">Click me</a>`
```
>
> $link.class  # "btn primary"
```

* aria-label
* * Accessibility attribute that provides a text label for screen readers.
* * Often used when the visible text is insufficient.
* * `<a href="#" aria-label="Go to homepage">🏠</a>`
```
>
> $link.getAttribute("aria-label")  # "Go to homepage"
```

* href
* * The URL that a link points to.
* * `<a href="https://example.com/">Visit</a>`
```
>
> $link.href  # "https://example.com"
```

<img width="1070" height="292" alt="image" src="https://github.com/user-attachments/assets/bba9a765-660b-4d57-bcc4-2e0b9021993c" />


The innerText here is Learn More at the end of the anchor tag because it is the visible text.

outerHTML would grab the entire anchor tag that is highlighted.

tagName would be A because we are using the anchor tag

tabindex would be 1

class would be “banner-policy-link”

aria-label would be “learn more”

href would be the url “https://champlain.edu/privacy/cookie-policy”

For example:
* $scraped_links = Invoke-WebRequest -TimeoutSec 5 “https://www.champlain.edu/”
* $links = $scraped_links.Links
* $links

Would produce an output with all of the anchor tags.

<img width="606" height="241" alt="image" src="https://github.com/user-attachments/assets/f200aceb-7ad1-42c4-b61c-8458d412c915" />

We can also run two at the same time, although it doesn’t always work.

See here; we are grabbing the HTML with Invoke-WebRequest
* Then we are grabbing all of our anchor tags with .links
* The we are grabbing all of the outerText from those links.
* The output? It’s all of the visible text on the webpage I scraped.

<img width="595" height="241" alt="image" src="https://github.com/user-attachments/assets/669eea00-4b4b-417f-87f6-675978e183b2" />

$scraped_links = Invoke-WebRequest -TimeoutSec 10 https://classlist.champlain.edu/show/courses
* This line downloads the web page at the URL and stores it in $scraped_links.
* $scraped_links.Links now contains all the <a> tags (all links) on that page.

for($i=0; $i -lt $scraped_links.Links.Count; $i++){}
* This is a for loop that goes through each link on the page.
* $i starts at 0 and goes up to the number of links.

if($scraped_links.Links[$i].href -ilike "*policy*"){ $scraped_links.Links[$i].outerText }
* For the current link $scraped_links.Links[$i], it checks if the href contains the word “policy” (-ilike means case-insensitive match).
* If it does, it prints the visible text of that link (outerText).

<img width="584" height="265" alt="image" src="https://github.com/user-attachments/assets/2ffc74e2-8a44-432a-982c-f243d30409a2" />

If you want to inspect a webpage to find information that you may want to scrape, you can right click on the page and inspect the webpage.

This will allow you to see all of the elements.

Here I see the the link I am looking for starts with /sspa/. I can use that to my advantage while scraping this website to find what I am looking for.

you can also right click on specific links and inspect them, which will bring you to that specific spot in the HTML for that website.

Here I noticed that the website includes links to similar books, and all of those anchor tags have /sspa/.

<img width="592" height="305" alt="image" src="https://github.com/user-attachments/assets/7d6d7200-a4ad-44a9-b0d2-d790bca30658" />

I am using the information I gained from inspecting the page to find information I need.

Loops through all links on the Amazon search page.

Checks if the href contains /sspa/ (these are usually sponsored links).

Prints the visible text of each matching link (outerText).

<img width="615" height="198" alt="image" src="https://github.com/user-attachments/assets/0e78443d-4dd1-46d2-8b34-0129b1ec18b5" />

This is a simpler way to do the same thing, but the output certainly looks nicer.

$scraped_links.Links
* This is a collection of all <a> tags on the page.

Where-Object { $_.href -ilike "*/sspa/*" }
* Filters the collection to only links whose href contains /sspa/.

-ilike makes it case-insensitive and * works as a wildcard.
* Select-Object OuterText
* Outputs only the visible text of each matching link.

<img width="613" height="211" alt="image" src="https://github.com/user-attachments/assets/2dfe2a28-f259-4c69-94a3-2d9840dd8c6d" />

Downloads the Amazon search results page.

Looks at all <span> elements in the <body>.

Filters spans with class a-size-medium a-color-base a-text-normal (this is what Amazon uses for product titles).

Prints the visible text of each matching span — basically the book/product titles.

ParsedHtml
* PowerShell parses the raw HTML into a DOM object (like what a browser uses).
* This allows you to navigate the page element by element instead of just reading it as text.

.body
* Refers to the <body> section of the page — basically all the content you normally see in the browser.

.getElementsByTagName("span")
* Looks inside the <body> and finds all elements with the tag <span>.

<img width="610" height="256" alt="image" src="https://github.com/user-attachments/assets/184abe26-9875-4165-96af-049cad69fcbb" />


Invoke-WebRequest
* Downloads the Amazon search page for “PowerShell books”.
* $scraped_links now contains the page content and a parsed HTML DOM.

.ParsedHtml.body.getElementsByTagName("span")
* Finds all <span> elements inside the <body> of the page.
* Returns a collection of span elements.

Where { $_.getAttributeNode("class").Value -ilike "*a-size-medium a-color-base a-text-normal*" }
* Filters the spans to only those where the class attribute matches Amazon’s product title class (a-size-medium a-color-base a-text-normal).
* Only the book title spans are kept.

Select @{Name="Title"; Expression={ $_.outerText}}
**Creates a custom object with a property Title.**
**outerText is the visible text inside the span (the book title)**.

<img width="1013" height="329" alt="image" src="https://github.com/user-attachments/assets/709c4165-d96e-4efe-a8f0-419b94ab7e34" />


We are do the exact same thing here, except now we are looking at the prices.

Notice the only thing that changed in this script is the variables and the class attribut we are searching for. Now we are searching for “a-price”

<img width="604" height="231" alt="image" src="https://github.com/user-attachments/assets/57cf54b4-6c20-4dc9-a972-b84e8a4c7036" />

# Part 3 ComObject

COM stands for Component Object Model. 

A COM object is a little program that can do certain jobs for you

You don’t need to know how it works inside — you just tell it what to do

COM is fundamental in Windows for things like Office automation, ActiveX controls, and scripting.

You talk to the program through instructions called methods.

The program has a manual (called an interface) that tells you all the things it can do.

Some pages/elements are dynamic/responsive.

They can not be obtained through a Web Request

They take time to load and change with interaction.

<img width="594" height="211" alt="image" src="https://github.com/user-attachments/assets/f1c1f9d8-d467-4e54-a4ab-a2309b81bd52" />

## Com-Object internetexplorer.application

$ie = New-Object -ComObject InternetExplorer.Application
* Here, $ie is like creating a program that can control Internet Explorer.
* This program can open web pages, click buttons, and read text.

$ie.Navigate($url)
* You’re telling the robot: “Go to this URL and load the page.”

while ($ie.ReadyState -ne 4) {  Start-Sleep -Seconds 10}
* ReadyState is like asking the program: “Are you done loading the page?”
* 4 means the page is fully loaded.
* The loop keeps checking every ten seconds until the page is ready, so you don’t try to read the page too early.

$ie.Visible = $true
* By default, your robot runs invisible in the background.
* This line makes the Internet Explorer window appear, so you can see what’s happening.

This code is like saying: “Hey program, open Internet Explorer, go to this course page, wait until it’s fully loaded, and then show me the page.”

<img width="597" height="289" alt="image" src="https://github.com/user-attachments/assets/a74572ec-c210-4a7a-be6e-b35015efdf38" />

<tr> = table rows in HTML; <td> = table data; think of it as a cell within a row.

* trs = $ie.Document.getElementsByTagName("tr")
* * trs now contains all the <tr> elements on the page (table rows).
* * <tr> tags are usually used for rows in HTML tables.

* $trs.Length
* * Tells you how many table rows were found on the page.
* * This is useful to know if your scraping worked or how many items you might loop through.

* $ie.Quit()
* * Closes the Internet Explorer window and stops the robot.
* * Important to avoid leaving background processes running.

<img width="602" height="276" alt="image" src="https://github.com/user-attachments/assets/34355906-3f52-4bf7-ba9f-ceebc62baab4" />

<img width="519" height="205" alt="image" src="https://github.com/user-attachments/assets/3fb8a23b-33fb-4e8a-a2fd-5445644e55d4" />

$trs[$i] → gets the i-th row.

$trs[$i].getElementsByTagName("td") → gets all the cells (<td>) in that row.

$tds[0].innerText → gets the text from the first cell of that row.

So for this table it is getting the course number.

<img width="590" height="259" alt="image" src="https://github.com/user-attachments/assets/a1b64c54-d6fb-436d-b52d-d8acdc6af92e" />

pscustomobject]@{ ... } → creates a structured object with property names:
* "Class Code" → text from first cell
* "Title" → text from second cell

This outputs objects, which is better than just printing text. You can later save it to CSV, filter, or sort.

<img width="566" height="205" alt="image" src="https://github.com/user-attachments/assets/a5c87ad5-609d-406a-b3ed-4c53c7bc102e" />

Now we are storing our formatted table into the array full table, gathering more information, and then calling it.

<img width="476" height="224" alt="image" src="https://github.com/user-attachments/assets/dfa959c9-dabe-45be-85f6-125b78b13d8d" />

Now we are filtering our formatted table for class code and instructor where Furkan is teaching. 

<img width="602" height="236" alt="image" src="https://github.com/user-attachments/assets/2f43b587-a523-4d0c-89e0-0cbde9cb5c09" />


$expander = $ie.Document.getElementById("addRemoveColumn")
* getElementById("addRemoveColumn") finds the HTML element on the page with the id="addRemoveColumn".
* Usually, this is a <select> dropdown where users can choose options (like which columns to show in a table).
* $expander now represents that dropdown element.

$expander.options.item(2)
* Every <select> element has an options collection, which contains all the <option> items.
* item(2) means get the third option (index starts at 0).
* The result is an option element, which has properties like:
* * .text → the visible text of the option
* * .value → the value attribute

<img width="565" height="272" alt="image" src="https://github.com/user-attachments/assets/097b41a9-708c-47d8-a5c1-36d8679255f9" />


$expander grabs the dropdown element with id="addRemoveColumn".

options.item(13) → selects the 14th option in the dropdown (index starts at 0).

.selected = $true → marks it as selected.

Start-Sleep -s 2 → waits 2 seconds to let the browser process the selection.

fireEvent("onchange") tells the page: “Hey, the dropdown changed!”

Many dynamic tables refresh when a dropdown changes, so this makes new columns appear.

Now we are getting the location.

<img width="586" height="335" alt="image" src="https://github.com/user-attachments/assets/5bfe8f3d-862c-44c0-8e5d-c8ff914d58c4" />

<img width="543" height="177" alt="image" src="https://github.com/user-attachments/assets/04da76e0-d622-4ce8-822d-3ec87dc83481" />

<img width="557" height="244" alt="image" src="https://github.com/user-attachments/assets/c8b6d844-caaa-463d-8814-f960e60284ea" />


# Part 4 Regex

## Regex vs Wildcard Characters

Remember: -match checks if string contains regex

-like checks if string matches + plus wildcard characters

Check chapter 3 slides for more info on wildcard characters 

<img width="606" height="172" alt="image" src="https://github.com/user-attachments/assets/a8fec15f-adcc-4703-b336-c606e93a6995" />

## Regex Match and Not Match

[character group] allows you to match any number of characters one time, while

[^character group] only matches characters NOT in the group.

<img width="607" height="214" alt="image" src="https://github.com/user-attachments/assets/0169df82-e3ad-4464-9eed-156631faed9c" />


[character group] allows you to match any number of characters one time, while

[^character group] only matches characters NOT in the group.

^ will not work with -like

<img width="611" height="158" alt="image" src="https://github.com/user-attachments/assets/3e25097d-ac42-4ada-85e6-51dd23569126" />

## Numbers, Words, White Spaces

\d => match number

\D => don’t match number

\w => match word

\s => match white space

\S => don’t match white space

More info:
* https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_regular_expressions?view=powershell-7.4 

## Quantifiers

*         => Zero or more times

+         => One or more times

?         => Zero or one time

{n,m} => At least n, but no more than m times

<img width="610" height="214" alt="image" src="https://github.com/user-attachments/assets/7327e4a2-c21a-4aa2-93e8-8bdc7acf8967" />

{n}         => Match exactly n number of times

{n,}         => Match at least n number of times

{n,m}      => At least n, but no more than m times


<img width="544" height="63" alt="image" src="https://github.com/user-attachments/assets/b00fd181-fa7c-4796-8431-c6720212e402" />

## Escaping Characters

The backslash (\) is used to escape characters so they aren't parsed by the regular expression engine.

The following characters are reserved: [  ]  (  )  .  \  ^  $  |  ? `*`  +  {  }


<img width="375" height="72" alt="image" src="https://github.com/user-attachments/assets/68e9178e-8a89-4a7d-abfb-e0cb228e8847" />

## Regex Object

<img width="596" height="290" alt="image" src="https://github.com/user-attachments/assets/265212e8-b8df-4697-8ab3-715c75f88331" />

## Regex and Formatted Out

[0-9] => 0,1,2,3,4,5,6,7,8,9 are accepted

{1,3} => it will repeat 1 or 3 times => 1, 12, 999 matches, 1000 does not

“.” is literal “.” , it is escaped because “.” is a special character

<img width="606" height="229" alt="image" src="https://github.com/user-attachments/assets/c0a543d7-0cdd-493d-827c-cb449ab19a9a" />

## Anchors

^  => (The caret) matches the start of a string

$  => Matches the end of a string

<img width="617" height="199" alt="image" src="https://github.com/user-attachments/assets/2095112f-9bad-450c-923d-93ee47076765" />









