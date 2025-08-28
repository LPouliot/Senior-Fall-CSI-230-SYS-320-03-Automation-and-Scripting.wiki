# Windows GIT Repository Connection

1. Start your Windows VM

2. Download and install GIT from:

[https://git-scm.com/download/winLinks to an external site.](https://git-scm.com/download/win)

3. Make sure you have Git Bash checked during installation:

<img width="269" height="84" alt="image" src="https://github.com/user-attachments/assets/11bceeed-6bc3-408f-8145-171d884681f3" />

Installed Nano:

<img width="681" height="159" alt="image" src="https://github.com/user-attachments/assets/65041f25-29b8-42f2-ba17-fa9abfb152f6" />

Last Change:

<img width="705" height="159" alt="image" src="https://github.com/user-attachments/assets/53d6e88e-082b-4b14-9a83-ff5c4bb9c328" />

Finish the installation 

Launch Git Bash

<img width="338" height="133" alt="image" src="https://github.com/user-attachments/assets/9d4f9757-caa0-464c-87c4-80ad2e2440de" />

Type pwd to see current directory 

<img width="561" height="210" alt="image" src="https://github.com/user-attachments/assets/62297d46-928a-4772-a9c6-e88c180f0900" />

Navigate to your GIT Repository in your web browser:

<img width="1011" height="936" alt="image" src="https://github.com/user-attachments/assets/9a1b972c-c053-4ca2-a370-a5ba4ee9fe93" />

Copy the HTTPS field under "<> Code" and clone it like on Git Bash as shown here:
* You should receive objects as shown

<img width="883" height="211" alt="image" src="https://github.com/user-attachments/assets/7c3ecefc-2aa6-401d-828c-6636642354e8" />


You should now have your directory:

<img width="857" height="169" alt="image" src="https://github.com/user-attachments/assets/3c87bf54-ac25-4621-998b-e53b0e84fafa" />

Create "week1" folder and create "firstfile.ps1" in it. ps1 is the extension for PowerShell scripts.
* Forgot to do `touch`, which creates a new folder (so right now week1 ps1 file is just hanging out)

<img width="897" height="161" alt="image" src="https://github.com/user-attachments/assets/37641340-a561-46f9-8745-b24200ce6839" />

Type the given text and save it.

<img width="517" height="140" alt="image" src="https://github.com/user-attachments/assets/78b9ab44-a608-4f1f-ae14-bcf2c4ac1965" />

Git setup (same as linux from this point)
* git add , git commit, adding identity, git commit, git push

<img width="918" height="668" alt="image" src="https://github.com/user-attachments/assets/145c52e5-5c6b-4a53-a006-4075823faa67" />

Going to the base directory and out of week1 to make a commit and push

<img width="880" height="337" alt="image" src="https://github.com/user-attachments/assets/a1b95701-4753-4602-b3dd-53f61541234b" />

"git push" will prompt you for authentication:

<img width="424" height="426" alt="image" src="https://github.com/user-attachments/assets/eb8947d5-8204-4376-a83e-92dfab563c52" />

Leave this prompt window as it is. In another browser (like the browser you initially accessed in Step 7)

Settings ->Developer Settings -> Tokens (classic) -> Generate a personal access token

## I did not do this, instead I just signed in normally using a code (however, I will leave the token instructions here)

<img width="812" height="325" alt="image" src="https://github.com/user-attachments/assets/9464ce6d-9126-4006-8dd3-dd5c9f2f7cb7" />

<img width="975" height="229" alt="image" src="https://github.com/user-attachments/assets/f18caabc-22c0-4317-91c4-5e27a853a829" />

You can optionally add the note and set the expiration date as you choose.

<img width="563" height="300" alt="image" src="https://github.com/user-attachments/assets/53579822-3e82-4da7-91e5-1b0197d2b0ad" />

Here is my selection of scopes (anything less might give you trouble):

<img width="825" height="868" alt="image" src="https://github.com/user-attachments/assets/d0a913c8-3dc2-496c-9093-0f488929bc8b" />

Generate Token and copy it to the "Connect to GitHub" Sign in window. Then Sign in.

<img width="866" height="580" alt="image" src="https://github.com/user-attachments/assets/43b1a985-7ba2-4e3d-bb15-7a4b6de3ceef" />

Push should work now:

<img width="880" height="267" alt="image" src="https://github.com/user-attachments/assets/1521eed6-1bb8-4ddf-aa51-b7c4b8a63f00" />

***

## Deliverable-1: Screenshot of the file under week1 in GitHub (Browser). Similar to this:

<img width="1027" height="381" alt="image" src="https://github.com/user-attachments/assets/e5bd6c54-6d64-4b7f-a325-0356d3b24f1d" />





























