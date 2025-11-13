# Scheduled Emails with Bash

## ssmtp

ssmtp (Simple SMTP) is a lightweight and simple mail transfer agent (MTA) that allows you to send emails from the command line. 

ssmtp is designed to be minimalistic and only handles the task of relaying emails to a configured SMTP server

ssmtp is a lightweight mail transfer agent that allows you to send emails directly from the command line. 

Unlike full-featured mail servers like Postfix or Sendmail, ssmtp takes a minimalistic approach. 

It doesn't try to do everything. Instead, it focuses on one job: taking an email from your local machine and relaying it to a configured SMTP server that handles the actual delivery.

This design philosophy makes ssmtp perfect for situations where you need to send automated emails, like system notifications, cron job reports, or application alerts. Situations where we don't want the complexity of running a full mail server.

Now let's look at the configuration file shown here at /etc/ssmtp/ssmtp.conf. This is all you need to set up:
* Line 3 is where we defined where mail from the root user should be forwarded in this case, to [fpaligu@champlain.edu](mailto:fpaligu@champlain.edu). For the lab today, this should be your champlain email.
* Line 4 is where we specify the SMTP server we're relaying through. We are using Gmail's SMTP server on port 587, which is the standard submission port.
* Line 5 is where we set the username for authenticating with the SMTP server. This will also be your champlain email address.
* Line 6 is where we set the password (should be the same from the powershell activity) which is redacted here for security
* Line 7 is where we are enabling TLS for encryption, since we want the connection to be encrypted for security purposes.

<img width="1426" height="397" alt="image" src="https://github.com/user-attachments/assets/e8bedbb7-7c9c-434f-91e0-eedf6ef51f39" />


## Logs in Ubuntu

Just in case- check Mail.log, if there are problems with auth logs not generating 

Logs in Debian Linux is usually under /var/log/

Pretty much all of our logs for any debian based Linux distro live in the /var/log directory. You can see our system logs, boot logs, etc.

mail.log and mail.err is where the logs would be for our “mail server”
Remember from last week, any log with a number after it (.1, .2, .3, etc) are archived logs. If you haven’t created any logs today, they might be in a previous log file.

This is called log rotation which is automatic using cron jobs in debian linux.
Typically logs rotate daily. 

<img width="1790" height="701" alt="image" src="https://github.com/user-attachments/assets/f8e5ab61-323d-4e07-8978-6f4710cc7b5f" />

## Authentication Logs

Authentication logs: /var/log/auth*

<img width="694" height="266" alt="image" src="https://github.com/user-attachments/assets/ec666891-1384-46fa-9be3-969925e9560d" />

Sessions opening with sudo:

<img width="1270" height="122" alt="image" src="https://github.com/user-attachments/assets/04280b6a-4f64-48c6-9ab2-d84c3f67ef35" />

One of the most important log files for security monitoring are the authentication logs.

Here we're using a simple command - ls | grep "auth" - to filter and show us all files in /var/log/ that contain 'auth' in their name. This gives us the auth.log file and its rotated versions.

Each line in an authentication log follows a specific format. Let me break down what we're seeing here:
* Timestamp: The timestamps are in the first field. These are really important in logs because it helps us tracked when an incident might have occurred.
* Hostname: The system name is next; 'xubuntu' in this case.
* Process identifier: CRON[92852] and CRON[92880] - this tells us which process generated the log entry, including its process ID in brackets.
* Module: pam_unix - this is PAM, the Pluggable Authentication Modules system that handles authentication in Linux.

Essentially what were are seeing here is sessions that have been opened as root (using sudo) and when the session closed.

Here, based on the patter, I believe the logs are showing a cron job executing a scheduled task as the root user every hour. Why?
* Because the process is cron which is a task scheduler
* They are running at the same intervals and the session closes quickly.

Auth logs do typically capture a lot more than scheduled tasks, but since we will be scheduling emails today, that is what we are looking at.

It also logs SSH login attempts, local console logins, password changes, user switching with su, etc. Basically anything to do with authentication.

This is why auth.log is your first stop when investigating potential security incidents. Looking for failed login attempts? Check auth.log. Wondering when someone used sudo? It's all here. Investigating a potential breach? This log will show you authentication patterns and anomalies.

## Authentication Logs

Login logs:

In the first terminal window, we're using a compound command: cat auth.log auth.log.1 | grep "systemd-logind" | grep "New session"
* We're reading both the current and previous day's auth logs with “cat auth.log auth.log.1”
* Piping them through grep to filter for 'systemd-logind', which is the system service that manages user sessions"
* Then filtering again for 'New session' to see only login events
* We see two login sessions here:
>
> November 17 at 16:02:47: A new session - session c9 - was created for user 'champuser'. This represents a user logging into the system.
>
> Notice the session identifiers - c8, c9. These are unique session IDs that systemd-logind assigns to track individual login sessions. Each time a user logs in, they get a new session ID.

In the second terminal, we're narrowing our focus: cat auth.log auth.log.1 | grep " c8"
* Here we're searching for all entries related to session c8 specifically. 
* Notice the space before c8 in the grep pattern - that helps ensure we're matching the session ID and not part of another word.
* Now we can see the complete lifecycle of session c8:
> November 11 at 08:03:44: Session c8 starts - new session of user champuser
>
> November 17 at 16:02:50: Session c8 logged out. The system notes it's 'Waiting for processes to exit' - meaning the session is terminating gracefully, ensuring all user processes are properly closed.

This kind of log analysis is incredibly valuable:
* You can track how long users were logged in
* You can see login patterns and unusual access times
* You can correlate user sessions with other system events
* For security audits, you can verify who had access and when

Let me give you some real-world scenarios where this matters:
* Investigating unauthorized access. If someone claims their account was compromised, you can see exactly when sessions were opened
* Compliance auditing. Many regulations require tracking user access.
* Troubleshooting. If a user reports issues during a specific time period, you can verify they were actually logged in.
* Detecting anomalies. For example, logins at 3 AM might warrant investigation.

<img width="1639" height="460" alt="image" src="https://github.com/user-attachments/assets/dd7ccf33-bbdf-4c6a-b513-248a8bdd5db8" />


## Authentication Logs

syslog:

Recommend - offlogs for today (11/13)

While auth.log is dedicated to authentication events, we can also find authentication information in syslog, a.k.a. the general system log. 

Let me show you why you might want to look here and what additional context it provides.

First example:
* We're using: cat syslog | grep -i "champuser succeeded"
* The -i flag makes this case-insensitive, so we'll catch variations in capitalization. 
* We're searching for successful authentication events for the user 'champuser'.
* We see a total of three logs from chrome remote desktop on November 17th.

Second example:
* cat syslog | egrep "Nov 17 17:5[01]" | grep -i "Successfully activated" | uniq
>
> First, we're using egrep with a pattern 'Nov 17 17:5' - this matches November 17th at 17:50 and 17:51, giving us a precise two-minute window
>
> Then filtering for 'Successfully activated' messages
>
> Finally, using uniq to remove duplicate entries
>
* So, we are essentially requesting logs only during the time that we think something suspicious happened, to see if the user activated a service.
* This search reveals that multiple entries showing dbus-daemon successfully activating the service 'org.a11y.atspi.Registry'
> This is the AT-SPI (Assistive Technology Service Provider Interface) Registry. It's part of the accessibility infrastructure in Linux
>
> Even with uniq removing exact duplicates, we see this service being activated multiple times within minutes . This is normal as different applications request accessibility services.
>
> Knowing this, I could count this as non-malicious activity


You might be wondering, why look at syslog when we have auth.log? Here's why:
* Syslog shows you what applications or services are triggering authentication, not just that authentication occurred
* Like with Chrome Remote Desktop. auth.log might show the PAM authentication, but syslog tells you it was Remote Desktop specifically
* You can see authentication alongside related system events, like service starts, application launches, errors, all in one timeline
* When debugging authentication issues, syslog might show application errors or service failures that explain why authentication failed

In practice, I recommend checking both logs when investigating authentication issues.
* Start with auth.log for the authentication events themselves
* Then check syslog for the surrounding context and application-level details
* Together, they give you the complete picture

<img width="1687" height="469" alt="image" src="https://github.com/user-attachments/assets/23d94e78-3c4a-474f-ad18-4413dba24669" />

## crontab -e

You can obtain web pages with network communication tools such as curl

Then process the information yourself 

<img width="1620" height="542" alt="image" src="https://github.com/user-attachments/assets/75074d73-ccef-4ebf-b9c9-752698b55d09" />

You can obtain web pages with network communication tools such as curl

Then process the information yourself 

<img width="1650" height="364" alt="image" src="https://github.com/user-attachments/assets/565beda8-8451-4609-bc6d-99754cb7b625" />

## crontab -l

You can obtain web pages with network communication tools such as curl

Then process the information yourself 

You can also view the cronjobs without going into the text editor using crontab -l

The -l flag stands for 'list'. This command displays your current crontab without opening an editor. It's a read-only view of your scheduled tasks.


<img width="1645" height="358" alt="image" src="https://github.com/user-attachments/assets/11dc3f4f-cc3d-4d0b-82e9-257740a563e8" />

## /etc/crontab

Run cat /etc/crontab to get information on how to define tasks.

<img width="1643" height="404" alt="image" src="https://github.com/user-attachments/assets/781fe02c-eaa9-497f-b47f-daac77c7c58c" />










