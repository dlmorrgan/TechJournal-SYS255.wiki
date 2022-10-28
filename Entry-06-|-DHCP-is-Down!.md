***
_**10/28/22 Entry 6 Tech-Journal**_
***

**DHCP is Down!**
<br>

<br>
Dhcp got nuked and now I need to learn how to set up a DHCP server in windows server core and let me tell you it has sucked 
<br>

***

<br>

**More details on the beginning are located in the file share lab and entry, notably how to get fs01 into ad02**

<br>

**Start in AD**
<br>
Under roles and features in server manager, get the DHCP role and install it. 
<br>
It my also be necessary to do these next steps, not sure but they work so do them.
<br>
<br>

**Move to FS01**

At the start you need to configure the server with sconfig. This is detailed in the FS01 document, it is self explanatory you got this 
<br>
To start I followed this guide and got a list of commands that I needed to follow. 
<br>
leave bash and open powershell by typing "powershell" in the console 
<br>
<br>
**Next type the commands:**
<br>
Install-WindowsFeature DHCP -IncludeManagementTools
<br>
netsh DHCP add securitygroups
<br>
Restart-Service dhcpserver
<br>
"Add-DhcpServerInDC -DnsName TM-DHCP.Domain.com -IPAddress 10.0.64.7" **(REQUIRES SOME EDITING)**
<br>
"Get-DHcpServerInDc" (This is a test, looking to see ip address and hostname)
<br>
"Add-DhcpServerv4Scope -name "Internal" -StartRange 10.0.64.1 -EndRange 10.0.64.254 -SubnetMask 255.255.255.0 -State Active" **(THIS IS RANGE FOR DHCP)**
<br>
Set-DhcpServerv4OptionValue -DnsDomain teammicro.dom -DnsServer 10.0.64.5 (Idk what this does, replace what makes sense)
<br>
<br>
**Back to AD**
<br>
<br>
Under tools should be DHCP, if not look online or smth idk its gona require some looking up. 
<br>
Once in DHCP, find your server and go to server options. There you can find an option to add a router. Do this and bazinga basically. I am totally missing some steps though so research and take it slow
<br>


***
---David Morgan---