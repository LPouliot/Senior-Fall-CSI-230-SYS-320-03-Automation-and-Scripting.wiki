# Ubuntu GIT Repository Connection

## Gonna use already existing Repo for this class 


Take note of your SSH access text


## Check if you already have SSH keys (ubuntu terminal)

Start Ubuntu Terminal

Troubleshooting:
* `(Would use super user but it was causing problems)`

```
ssh-keygen -t ed25519 -C "lily.pouliot@champlain.edu" 
``` 
* creates SSH keys with ed25519 algorithm for the email above 

When you're prompted "Enter a file in which to save the key", you can press Enter to accept the default file location. In my case, the default location is /home/champuser/.ssh/id_ed25519 
* This will create the "/home/champuser/.ssh" directory and save your keys to the file "id_ed25519"

Enter a passphrase of your choosing and don’t forget. Please note that GitHub will not accept an empty passphrase.


# Deliverable-1: Screenshot for successful key generation

<img width="753" height="416" alt="image" src="https://github.com/user-attachments/assets/c7bf1dd5-707d-4044-bd8e-f97ec2d37162" />


##  Adding your SSH key to the ssh-agent (ubuntu terminal)

Ensure SSH agent is running:
```
eval "$(ssh-agent -s)"  -> checks if SSH agent is running
```

Add your SSH private key to the ssh-agent. If you created your key with a different name, or if you are adding an existing key that has a different name, replace id_ed25519 in the command with the name of your private key file:
```
ssh-add ~/.ssh/id_ed25519
```

## Adding a new SSH key to your GitHub account (ubuntu terminal and browser)

To print your key on the screen:
```
cat /root/.ssh/id_ed25519.pub
```

Copy the output to your clipboard (including the email address)

In your web browser, navigate to GitHub. Go to settings from the right top corner. Go to SSH and GPG keys in

Click on new SSH key. Choose your title. Choose the ”Authentication key” option.

Click add

<img width="351" height="202" alt="image" src="https://github.com/user-attachments/assets/a6495fed-7a2b-4e02-858e-2677bb9e29a8" />

<img width="292" height="38" alt="image" src="https://github.com/user-attachments/assets/8feac4fd-f811-4657-90f4-c1bb400a53d3" />


## Test Your SSH connection (ubuntu terminal)


Test your SSH connection to GitHub:
```
ssh -T git@github.com
```

<img width="472" height="95" alt="image" src="https://github.com/user-attachments/assets/8f2b2c0d-a933-43fe-b695-0c21abd04a90" />

Install Git on your local system:
* (might need apt-get update first)

```
apt-get install git
```

Try to clone your repository:
* Troubleshooting - do https:// instead of git@github.com 
```
git clone https://github.com/[username]/Senior-Fall-CSI-230-SYS-320-03-Automation-and-Scripting.git
```

Your GitHub repository should have a folder now:
* list directory with the command `ls`

<img width="897" height="38" alt="image" src="https://github.com/user-attachments/assets/60675857-9966-4581-b5ae-83e61658329a" />

Create a file to transfer in the Git directory:
* `cd <github.repo>`  -> to change working directory to the new directory
* `echo "Hello, this is a test"` > firstfile.txt  -> to create a file called firstfile.txt with the text "Hello"

First commit (it will ask for you to identify yourself first)
```
git commit -m "Upload test file"  -> to attempt a commit with the note "Upload test file"
```

Identify yourself the way Git tells you to
```
git config --global.email "email"

git config --global.name "name"
```


Add the file you created to the commit
* `git add .`    -> to add every new file and changed file to commit
* `git commit -m "Upload test file"`

<img width="582" height="58" alt="image" src="https://github.com/user-attachments/assets/f736d9f9-094f-4e6c-a49d-5bfebe69a910" />


Push the changes: 
```
git push
```

troublshooting: 
* whenever I did git-push, it would ask for a username and password, however- password always failed. 
* To fix this, I had to create a special Personal Access Token on Git, and then use that as the password. 

<img width="467" height="127" alt="image" src="https://github.com/user-attachments/assets/c38cc9f2-4ac1-434a-945c-ee7de84618bf" />


# Deliverable-2: Screenshot of your file uploaded to GitHub (view through browser)

<img width="572" height="232" alt="image" src="https://github.com/user-attachments/assets/1dc0b3ca-23f4-4c89-803f-9be3bc8631bf" />


# Deliverable-3: Your GitHub URL for this course (It is for me to grade your scripts)


# Take Snapshot!










