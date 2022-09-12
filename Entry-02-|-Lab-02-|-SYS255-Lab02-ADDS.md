***
_**9/10/22 Entry 2 Tech-Journal**_
***

**Lab 02 | SYS255-Lab02-ADDS**
<br>
<br>
In this lab I set up a windows server box. I started by setting its ip address and dns server and making sure it was discoverable. 
<br>
Next I began by setting up ADDS roles. ADDS is active directory domain services. Once ADDS was set up I needed to add the server as a new domain controller and create a new forest. 
<br>
<br>
DNS just about drove me insane, but from what I understand, I went into dns manager and added zones so that I would be able to associate fw01-david as 10.0.5.2
<br>
<br>
I had some experience separating user accounts and adm accounts this summer at my internship. I made a user and adm account and made sure they were separate. 
<br>
<br>
In the same area I was able to change a systems name, I was able to add wks01 to my domain successfully :)
<br>
<br>





***
<br>
<br>

**Important Info to save for later**
<br>
<br>
This is important: Anytime you have a new system that needs to join the domain, it needs to refer to the domain’s DNS server.  This concept may trip you up in follow on assessments if you neglect this …
<br>
<br>
I believe that this is just telling me to make sure to change the dns settings in the network settings to have the ip address of 10.0.5.5 so that it runs through the domain controller. 
<br>
<br>



***
---David Morgan---