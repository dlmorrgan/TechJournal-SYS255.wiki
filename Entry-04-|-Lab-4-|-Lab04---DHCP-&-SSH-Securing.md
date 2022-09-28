Here is where I will put my default formatting for each entry 
<br>
<br>


***
_**9/26/22 Entry 4 Tech-Journal**_
***

**Lab 4 - Lab04 - DHCP**
<br>
<br>
In this lab I continued to work on DHCP, I started off by opening another ssh connection into dhcp01 then installed dhcp through the yum command.
I configured this by navigating to /etc/dhcp/dhcp.conf and opening the file in vi.
<br>
<br>
Next up I configured the firewall to allow incoming DHCP requests since it does not by default. Then after finalizing the changes I went to wks01 and disabled the static address and confirmed my progress in cmd where the changes were shown.
<br>
<br>
I then  opened another ssh shell into dhcp and searched /var/log/messages for mentions of wks01-david 
<br>
<br>
Using powershell I used the commands ipconfig /release and ipconfig /renew to snag dhcp packets in wireshark. Then In wireshark I sorted with the argument udp.port==67 to grab the specific ones that I needed. 
<br>
<br>
This next part took forever, but I found online the commands to enter into the dhcpd.conf file, max-lease-time and default-lease-time. These change the default and max length that addresses are leased out. 
<br>

***
(Technically entry 5)
<br>
<br>
In order to disable root login, you must navigate in Linux to /etc/ssh/sshd_config in there you can edit the line "PermitRootLogin yes" to no, (or in my case add it in the first place) then finally use systemctl restart sshd to restart ssh. try to sudo -i then type [cat /var/log/secure | grep "not met"] This will show ... “requirement uid >=1000 by user root" This shows that it worked. 
<br>
<br>
The root user has a uid of 0, the logic here is only allowing users with a higher uid of 1000 
***
---David Morgan---