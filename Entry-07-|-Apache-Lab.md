Here is where I will put my default formatting for each entry 
<br>
<br>


***
_**11/10/22 Entry 7 Tech-Journal**_
***

**Apache Lab**
<br>
<br>
In this lab I began to set up an apache web server. 
<br>
I started in a centOS box and I configured the box by doing the following 
<br>
_**"nmcli d"**_

<br>
This shows all devices, so that you can find the name of a network device you need to configure
<br>
Next I opend the configuration file for that ethernet device,
<br>
<br>
cd .. 
nano /etc/sysconfig/network-scripts/ifcfg-ens192
<br>
With nano I changed the file to configure to a static IP address and added the lines
<br>

**_IPADDR=10.0.5.4
<br>
NETMASK=255.255.255.0
<br>
GATEWAY1=10.0.5.2
<br>
DNS1=10.0.5.6_**

<br>

**_I also changed BOOTPROTO="static"_**

<br>
Next up was to restart the network process with 
<br>

**_systemctl restart network_**

<br>
A new hostname with "hostnamectl set-hostname web01-david"
<br>
<br>
A new user with "useradd david"
<br>
change pw with "passwd david"
<br>
give sudo with "usermod -aG wheel david"
<br>
<br>

<br>

***
---David Morgan---