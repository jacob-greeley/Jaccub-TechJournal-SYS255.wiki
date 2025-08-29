**Important Links For Lab 01**

[Instructions](https://docs.google.com/document/d/1F5cKTr2KvREeJTosFjZFiitgOSefjVZeOyO6XptOhPs/edit?tab=t.0#heading=h.23gysb7e448l)

***

## Overview of Lab 01 | Environment Setup 
For me, this Lab was more of a lovely refresher back into Proxmox, Pfsense, and VMs. I previously used all three in my internship at Leahy Center for the Cyber Range team. I really did need the refresh because it has been about a year since that internship, so I was a little rusty. The main goal of the lab is to configure my network's LAN to separate it from the rest of the class and to configure a Win10 workstation to communicate with the internet via a firewall (Pfsense).

The image below was taken from the Instructions for this lab, which shows the basic structure of what I will attempt to build virtually in this Lab.

<img width="692" height="532" alt="Image" src="https://github.com/user-attachments/assets/7322386a-00eb-4b6d-9133-a929f83bc5dd" />

***

## Steps In Lab-01 | Enviroment Setup

### Step 1: Check the Network Adapters

* To check Network Adapters on both wks01 and fw01 click on either one in ProxMox then Hardware > Network Device

***

* I made sure that (net0) was set to SYS01000 (SYS-255-01-WAN) and have to remember the MAC BC:24:11:BD:51:F3

<img width="605" height="180" alt="Image" src="https://github.com/user-attachments/assets/3d58440d-280d-4718-887a-31233492ee8f" />

***

* I also made sure that (net1) was set to SYS01009 (SYS-255-01-LAN-jacob.greeley) and remember the MAC BC:24:11:81:3B:FA
**It was originally set to SYS01000**
<img width="600" height="173" alt="Image" src="https://github.com/user-attachments/assets/85459e9c-498c-470e-b3d5-db3e47d0b9bc" />

***

* Last but not least, I had to check Wks01 VM and make sure it was set to SYS01009 (SYS-255-01-LAN-jacob.greeley)
<img width="600" height="173" alt="Image" src="https://github.com/user-attachments/assets/3719aa8c-82fd-4036-b704-99a92a93ec4f" />

***

***

### Step 2: Setting Up Pfsense

* Step 1: boot up the fw01 VM 
(It should look something like this)


<img width="721" height="426" alt="Image" src="https://github.com/user-attachments/assets/de8699e7-9bf4-4d77-93f3-f4d580fbcb52" />

* Step 2: I had to Assign Interfaces 
**Do not miss this step, I originally did, and I was confused why nothing would connect to the Internet**

* First, the interfaces should be assigned in the same order as they appeared in the previous step, to double check and match the network interface addresses, look back at the earlier 2 MAC addresses of the fw01's interfaces (BC:24:11:BD:51:F3 and BC:24:11:81:3B:FA for me)

* Enter option 1, then do the following
```
Do not configure VLANs now
**The WAN interface name should be changed** 
**The LAN interface name should be changed** 
If prompted for an optional interface, just select <ENTER>
```

* If you were successful, it should look something like this

<img width="380" height="93" alt="Image" src="https://github.com/user-attachments/assets/7ca83044-ae18-433a-bdfd-21e94e903c06" />

when prompted to procee


### Step 3: Set interface IP address

* Select option 2 to set interface IP Address then do the following

```
Select 1 to pick the WAN interface
Do not use DHCP for the WAN IPv4 address
Enter your Assigned WAN IP (Mine is 10.0.17.107)
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
Do not enable DHCP server on WAN
When asked about HTTP for the GUI, respond no (we want to use secure https)

```
* Then select option 2 again to configure the other Interface's IP address

```
Select 2 to pick the LAN interface
We are not using DHCP
Your LAN IP Address is 10.0.5.2.  
You are using a 24 bit subnet mask
You do not have an upstream LAN gateway Press <ENTER>
No DHCPv6
Press <ENTER> to bypass IPv6 configuration
Do not enable a LAN DHCP Server
Do not revert to HTTP

```

### Step 3: Setting up Windows Client - wks01

* This is a pretty straightforward step but I will still go over it 
* We already configured the  network configuration so we can jump right in the machine
* I had to change the name of my machine to wks01-jacob to do this I took the following steps

```
Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.

```
* I also had to set up a new local admin account, so I did the following steps

```
Right-click on the Windows Icon (Bottom Left)
Click Run
Type 'lusrmgr.msc'
Click the Users Folder
Right-click anywhere in the folder and click New User
Fill out Username/Full name/Description/ Password and Confirm Password
Unclick 'User must change password at next logon and click 'Password never expires'
Click Create

```

* Next thing I had to do was take care of the IP on the workstation to do that I did the following:

```
Right-click on the bottom right Ethernet Icon
Click Open Network & Internet settings
Click 'Change adapter options'
Right-click Ethernet
Click Properties
Click Internet Protocol Version 4 (TCP/IPv4)
Fill out with correct information

```
* It should look something like this after filling out:
<img width="351" height="405" alt="Image" src="https://github.com/user-attachments/assets/b884fdb8-905b-4cf0-89d1-d748405da01a" />

**You might notice at this point your system does not have a connections, that is okay**

### Step 4: Setting Up Pfsense on the Browser

* Go to 10.0.5.2 
Default Username and password are
```
Usr: admin
pswd: pfsense
```
After logging in, make your way to the wizard and do the following

```
System Wizard: General Information
Hostname: fw1-jacob
Domain: jacob.local
Primary DNS: 8.8.8.8
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System / User Manager:  Set Root Password (I personally did not do this step, but it is up to you!)

```

**It should be all setup now you can test it easily by going to a website on Google!**

***

## Things I did not know 

In deliverable 1 on pfsense it wanted me to type “ping -c 1 [champlain.edu](http://champlain.edu/)” I do not know what this command does but I can assume before research it has something to do with the count of how many times it trys to ping [champlain.edu](http://champlain.edu/). After researching it turns out I was correct for the most part the actually defintition pulled from freepsd which is what pfsense is based on states 
```
-c count
	       Stop after sending (and receiving) count	ECHO_RESPONSE packets.
	       If this option is not specified,	ping will operate until	interrupted.
```
This just means that it will stop after sending and receiving the number of packets that you tell it.

I also did not know what exactly an upstream gateway is. After researching, I realized that on a firewall, it will treat this interface like a WAN connection, which means that it will handle things like Network Address Translation (NAT) and other WAN-related functions. So basically, the Upstream gateway tells pfSense where to go (ISP/Router) 

One other thing that I really did not understand was why when setting up Pfsense through the browser the instructions asked for the Primary DNS to be 8.8.8.8 ([google.com](http://google.com/)), after researching it turns out that 8.8.8.8 is the DNS server of Google which means that Google provides the DNS and maintenance of this service, which does make it more reliable than other DNS servers since it is maintained bu one of the biggest IT companies of the world. I do believe that I could use any other DNS provider's IP, but Google’s DNS server is just more convenient to use. I originally thought that 8.8.8.8 was just Google’s actual IP address, not their DNS server.

*** 

## Links Used

[ProxMox](https://prox01.cyber.local)


[Lab01 Instructions](https://docs.google.com/document/d/1F5cKTr2KvREeJTosFjZFiitgOSefjVZeOyO6XptOhPs/edit?tab=t.0)


[FreeBsd](https://man.freebsd.org/cgi/man.cgi?query=ping&apropos=0&sektion=8&manpath=FreeBSD+14.3-RELEASE+and+Ports&arch=default&format=html) **to learn about ping -c on pfSense**




[Chat GPT](https://chatgpt.com/share/68b0f2bd-075c-8012-8c13-4ac5a2e5f60f) **Any Conversations I had with ChatGpt to help problem solve my issues**
