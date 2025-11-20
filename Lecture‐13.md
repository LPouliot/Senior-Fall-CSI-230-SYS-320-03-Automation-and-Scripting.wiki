# Web Scraping with Bash

## Curl it?

You can obtain web pages with network communication tools such as curl

Then process the information yourself 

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

For some of you, you may have used wget before. curl is like wget, but more powerful and flexible. You can use it for GET requests, POST requests, authentication, cookies, etc. It's incredibly versatile

<img width="605" height="170" alt="image" src="https://github.com/user-attachments/assets/bc1ac883-9c68-4049-8858-edb526e98478" />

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








