***
_**10/25/22 Entry 5 Tech-Journal**_
***

**Lab 5 - Lab Server Core & Remote Administrator Tools**
<br>
<br>
In this lab I Set up a file server for my Active directory structure. Some of the key concepts that I need to remember for the future are the commands in the FS01 box, specifically the use of sconfig to set the hostnameFS01, domain david.local static IP 10.0.5.8 gateway 10.0.5.6 DNS 10.0.5.
<br>
<br>
Next in AD01 I used RSAT (Remote Server Admin Tools) I needed to install from Add roles and featured wizard in server manager. Next I added FS01 to all servers then learned about OU structures and created 2 new users bob and allice, one being in a new group called sales-users. 
<br>
<br>
"netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes" This command allowed me to allow the file share through the firewall in fs01. Next I connected FS01 in the File server resource manager where I created a new share, this was to create a share for the sales users group. I did this by changing the customized permissions and removed the "everyone has access to share" and only put the sales users group under full modify. 
<br>
<br>
Finally I went through hell, this took me multiple times to figure out. and I still am not too sure how it worked properly, but it sure did. 
<br>
<br>
I first created a new group policy under the Group Policy Management editor. Under Userconfig-preferences-windows settings-drive maps 
You can map a drive and put in the location and the drive letter. 
<br>
<br>
Next under Common in the new drive properties select run in logged on users security… na ditem level targeting. Next select targeting and create a new item of a security group and selected the sales 
<br>
and sometimes it works, I did it twice and it worked on the second time. I think it had to do with WHERE I created the group policy. 

***
---David Morgan---