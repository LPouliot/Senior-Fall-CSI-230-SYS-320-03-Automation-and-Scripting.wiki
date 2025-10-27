# IP Listing

## Prelab: Before writing any scripts.

Make sure to go to your Git directory. Make a pull. Make sure that all the material from previous weeks have been pulled.

<img width="632" height="125" alt="image" src="https://github.com/user-attachments/assets/2e0bfeec-52b7-47d1-bcfb-7f882f16e828" />


### Had to share SSH public keys in order for this to work
* [Website that helped](https://www.geeksforgeeks.org/git/how-to-fix-git-authentication-failed-error/)

Create a new directory called week10

<img width="636" height="47" alt="image" src="https://github.com/user-attachments/assets/6d47a611-44c9-4b2c-b633-c82199eff50a" />

Start creating your scripts in week10 directory

Do not forget to commit, add, commit, and push (at the completion of your scripts) from the base git directory. Not week10 directory

## IP Listing

The following bash script takes 1 input. Which is the network prefix for a /24 network. It lists all the possible IPs in the given prefix.


## Deliverable-1: Complete the script above. Share screenshots that are similar to the ones above. 

Show the script

<img width="528" height="207" alt="image" src="https://github.com/user-attachments/assets/1c9c680d-0803-49ca-83c2-e73143165dca" />


Show the script running without any input given

<img width="535" height="47" alt="image" src="https://github.com/user-attachments/assets/f0b64cae-f40b-44f0-a1c2-222abd49bec6" />


Show the script running with proper input provided

<img width="578" height="310" alt="image" src="https://github.com/user-attachments/assets/07683d4d-3b49-43ab-8bbd-a2f81497bc74" />
ggit

Lets improve this script. The added lines verify that the input provided is at least 5 characters.

## Deliverable-2: Complete the script above. Share screenshots that are similar to the ones above. 

Show the script

<img width="517" height="252" alt="image" src="https://github.com/user-attachments/assets/9de7dd07-3b84-4945-8176-2f42c2375982" />


Show the script running with an input that is less than 5 characters

<img width="561" height="50" alt="image" src="https://github.com/user-attachments/assets/b5b0011d-95fa-4c10-b2d4-6c9dc034a69b" />

Ping your own IP address from terminal to see how a successful response to pinging looks. Should look like this:

<img width="546" height="82" alt="image" src="https://github.com/user-attachments/assets/03e9affd-3177-4e5e-86cd-0f82818d899f" />

Use this knowledge, and write a script that pings all the IP addresses in the given network prefix to list active IP addresses.

Hint: 
* in order to obtain only IP addresses from the result, check out -o and -E options for grep. Or you can obtain the IP address by word sequence from the result. Do a little research.

What I should be seeing:

<img width="1130" height="200" alt="image" src="https://github.com/user-attachments/assets/8beda173-f35c-4979-ac1f-b8d6cdd8ca9e" />

## Deliverable-3: Complete the script above. Share screenshots that are similar to the ones above. 

Show the script

<img width="866" height="491" alt="image" src="https://github.com/user-attachments/assets/bee6aa71-2d60-421b-89cf-3813446dbf2a" />

Show the script running and listing active IP addresses (and only IP addresses for each line)

<img width="568" height="93" alt="image" src="https://github.com/user-attachments/assets/d2b5df91-fdc5-45a3-8da3-cbef10565dac" />












