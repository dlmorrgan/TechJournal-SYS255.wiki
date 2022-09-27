***
_**9/21/22 Entry 3 Tech-Journal**_
***

**Lab 03 - Lab03 - Linux**
<br>
<br>
In this lab I set up dhcp01, I started by configuring the network adapter with nano, I changed default gateway, ip address and set up dns
<br>
<br>
Next I set up an administrator, I started by creating a user with the command "useradd" and then "passwd" to set a password, finally the command to elevate the account to admin, "usermod - aG wheel david" 
<br>
<br>
Next I added dhcp to the dns records THIS IS IMPORTANT TO DO FOR ALL DEVICES. Server manager - tools - DNS - Forward lookup zones - david.local - right click - add new host, put in ip address and hostname :)
<br>
<br>
**How to use SSH:** next I used ssh to connect a shell in wks01 to a shell in dhcp01. I did this by typing the command ssh david@dhcp01-david and then typing yes when prompted. 
<br>
<br>
**_Required portion: 3 Linux Commands_**
<br>
**locate**
<br>
Locate searches for files from the command line, like a search bar in windows. You can use the -i argument to make it case insensitive, and example use is locate -i document.txt
<br>
<br>
**df**
<br>
df gives the user a readout of the available storage left on the system. -m argument if you want it in mb instead of kb (you do)
<br>
<br>
**du**
<br>
du works similarly to df however instead of the whole disk, it lets you select a directory. 
***
**Save for later**
<br>
_centOS commands_
<br>
useradd (user)- creates a new user
<br>
passwd (user)- creates a password for user
<br>
usermod -aG wheel (user) - elevates user to administrator 
<br>
<br>
**DNS RECORD** Server manager - tools - DNS - Forward lookup zones - david.local - right click - add new host, put in ip address and hostname :)
<br>
<br>
**HOW TO USE SSH** ssh david@dhcp01-david
<br>
<br>
command history in linux is stored in .bash_history in the ~ directory

***
---David Morgan---