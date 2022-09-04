***
_**9/4/22 Entry 1 Tech-Journal**_
***

**Lab 01 | Environment Setup**
<br>
<br>
In this lab I set up the virtual machines I would be using for the remainder of this class in vSphere. I had to configure the WAN and LAN ports on our firewall system. 
<br>
<br>
Next I was setting up my Windows 10 system. Here I changed the system name and added a new admin to the system. 
<br>
I created a new admin by using lusrmgr.msc to add a local admin. Start by right clicking and creating a new user, then you can add it to the Administrator group by going to the member of tab. Finally add and put in "(nameofsystem)\Administrators"
<br>
<br>
I checked what I have completed with the whoami command it displayed the correct workstation name and username 
<br>
<br>
Next I set up the network connection 
<br>
I did this by opening network connections and going to the properties of the ethernet adapter. Next I navagated to "Internet Protocol Version 4 (TCP/IPv4)"
<br>
<br>
Here I added a static IP for the system. and chose the preferred DNS server. If I messed something up it would be here. I am not sure what IP addresses I was supposed to use here so I used the same ones from the instructions. this may cause issues later. 
<br>
<br>
Next I navagated to 10.0.5.2 which is the ip address of fw01. I see the pfsense login screen so I know the firewall and the windows system are connected.
<br>
<br>
I navigated through the pfsense setup wizard and changed settings as the lab dictated. 
<br>
<br>
Next I jumped back to fw01, typed 8 to pull up the shell and typed in "ping -c 1 champlain.edu" This ping checked the connection between the firewall and champlain.edu. 0 packets lost means success. 
<br>
<br>
Right before the ping is a message from pfsense. It mentions my successful login from 10.0.5.100 so it logs the logins from the web browser and puts it in the command line. I thought that was pretty cool. 
<br>
<br>
Next I maneuvered back to windows and opened PowerShell. From here I inputted the commands 
<br>
<br>
***whoami***
<br>
(already explaned)
<br>
<br>
***hostname***
<br>
(displays the systems hostname)
<br>
<br>
***ping -n 1 google.com***
<br>
(ping shoots out a packet to a destination being google.com in this example. It is used to ensure networking is set up properly. -n 1 chooses the amount of packets to shoot out)
<br>
<br>
***ipconfig /all***
<br>
(ipconfig dumps the information for your network config, it is commonly used to find a systems ip address, mac address default gateway and etc)
<br>
<br>
<br>
Next up I researched the tracert command by putting in "tracert" in cmd. From here I was able to find the option -h that lets you define the max number of hops 



***
<br>
<br>

**Important Info to save for later**
<br>
<br>
My WAN ip address is 10.0.17.105
<br>
that IP is reserved for me
<br>
<br>
My LAN IP address is 10.0.5.2
<br>
this is shared by everyone 
<br>
<br>
The Default Username is: champuser
<br>
The Default password is: Ch@mpl@1n!22
<br>
<br>
The pfsense username is:admin
<br>
The pfsense passsword is:pfsense
<br>
<br>
Other helpful default loins are found at the "home" page in canvas in "SYS-255 Default passwords"
<br>



***
---David Morgan---