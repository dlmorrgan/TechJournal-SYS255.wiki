Here is where I will put my default formatting for each entry 
<br>
<br>


***
_**11/10/22 Entry 7 Tech-Journal**_
***

**Apache Lab/ Configuring CentOS**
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

Finally I needed to **add the system to my domain**

<br>
Preinstall "yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y"
<br>

<br>

I did this by using the command "**sudo realm join --user=david.morgan-adm david.local**"

<br>
<br>
Next was the forward and reverse lookup zones. This is something the DNS server uses to resolve hostnames and IP addresses. 
<br>
I did this by going to AD01 and manuvering to tools/DNS/ad02-david/forward_lookup_zones/david.local then right click add new host, and input hostname and IP address
<br>

**Remember to then right click, properties, and remove and hit apply on update PTR record. No idea but its important**

<br>
<br>
Test this by pinging web01-david
<br>
<br>

**SSH**

<br>
ssh allows for potential weak points. It is important to disallow root SSH as it is a security flaw because of the root user. It is our job to remove that through a config document found in /etc/ssh/sshd_config 
<br>

**(If the file is not there, try ssh into the box and do something while elevated)**

<br>
Change the flag PermitRootLogin yes to no, and remove the # as it is a comment 
<br>
Writeout the file, then restart ssh with "systemctl restart ssh" but I just typed "reboot" because I was not sure if it was ssh or sshd :p
<br>
<br>



***

Done with basic config for CentOS
<br>
<br>

**Setting up APACHE**
I would love to have continued but my environment got wiped before I could finish
<br>
<br>

***
---David Morgan---