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



