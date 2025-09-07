**Important Links For Lab 01**

[Instructions](https://docs.google.com/document/d/1F5cKTr2KvREeJTosFjZFiitgOSefjVZeOyO6XptOhPs/edit?tab=t.0#heading=h.23gysb7e448l)

***

## Overview of Lab 02 | DNS+ADDS Role
This lab felt like another simple refresher on setting up an active domain on a local network. Overall, it was good to get back in the swing of setting up a domain because I have not done it since high school, so it's been a few years. In this lab, I set up and configured an Active Domain and then connected Wks01 to that domain.


***

## Steps In Lab-02 | DNS+ADDS Role

### Step 1 | Setting up the AD

Connect the AD to the network using the following information


_IP Address:  10.0.5.5_

_Netmask: 255.255.255.0_

_Gateway 10.0.5.2_

_DNS 10.0.5.2_


Then make sure you change the name of the computer to ad01-jacob

When you are done doing both of these and after rebooting, it should look something like this:
<img width="1025" height="564" alt="Image" src="https://github.com/user-attachments/assets/62c3e5fc-8699-4adb-a6a3-cbf0ba140582" />


### Step 2 | Installing the ADDS Role

Once In Server Manager, from the Manage menu in the top left, select "Add Roles and Features"

<img width="360" height="91" alt="Image" src="https://github.com/user-attachments/assets/740d47f4-a3bf-4077-a137-b1b93dd82744" />

Select Active Directory Domain Services->Add Features then pick Active Directory Domain Services:

<img width="605" height="346" alt="Image" src="https://github.com/user-attachments/assets/67632680-4990-48df-a0cf-a8cd8a1329a3" />

Choose the restart destination server option, and then select yes on the confirmation dialog




### Step 3 | Promotion

We now need to configure our server to be the primary domain controller for our domain (jacob.local)
**Make sure you have set the hostname before moving forward with promoting the system.**

Go to the top right and click the flag Icon --> Promote this server to a domain controller

Then we are going to create a new forest named jacob.local

**Enter a DSRM password (This is used to recover the directory in case of an error)**

After this, it is completely normal to get an error that says "A delegation for this DNS server cannot be created because the authoritative parent zone cannot be found..."

Then Reboot

### Step 4 | DNS

After rebooting, the DNS server will now point to 127.0.0.1, which is the local loopback adapter for ad01, and any DNS queries not handled locally are forwarded to fw01, which will in turn forward to its DNS Server

Envoke the DNS Manager from Server Manager (Best way I found was to go to the top left Tools---> DNS

Now we are going to add a Forward Lookup Zone and a Reverse Lookup Zone

#### Forward Lookup Zone
 Once in the DNS Manager find and expand the forward lookup zone for the new domain

find ad01.jacob

From DNS Manager select New Host (A or AAAA name)

Add a reference to fw01

Host: fw01-jacob

Ip address: 10.0.5.2

Click "Create associated (PTR) record"

We now need to create a reverse lookup zone so we can resolve a hostname by IP address

#### Reverse Lookup Zone
 Now we are going to add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New ZOne option from the right-click context menu in the Reverse Lookup Zones Folder.

Use the defaults, and add a Network ID for 10.0.5

Then create a new PTR record from the A record of fw01-jacob and ad01-jacob by unchecking then checking the "update PTR record check box", then re-applying the properties

Now the reverse DNS entry for fw01 and ad01 should now be in the 5.0.10 reverse lookup zone (refresh if it's not showing)

### Create Named Domain Users on ad01

On AD01 go to AD DS and click AD01-jacob ---> Active Directory Users and Computers

Under the Domain's user folder, click Add a new User

The first user will be (jacob.greeley-adm) and will be a domain administrator (full name Jacob Greeley (adm) )

After this user is created, add it to the "Domain Admins" Group by right-clicking on the user and clicking "add to a group"

The next user will be created the same way, but without domain administrator privileges (full name Jacob Greeley)

### Setting up Wks01 to join jacob.greeley

**Set Wks01 DNS to 10.0.5**

**This is very important and double-check even after you set it**

Now that DNS is setup you can connect Wks01 to the domain go to Control Panel -> System and Security -> System -> Change settings -> Change...

for the domain put jacob

use the adm credentials that you created earlier

It should be all connected now

**Restart**


***

## Things I did not know 

What is a forest in a AD

After some research, it is Microsoft's way of organizing all the different computers, users, and resources within a company, allowing them to work more effectively together while still allowing different domains to manage their own resources. It keeps things simpler and allows everyone to follow the same rules.





*** 

## Links Used

[[https://claude.ai/share/ed234f65-8cb8-4096-84ac-186e57584e9d]](Claude AI)
[[https://serveracademy.com/blog/what-is-an-active-directory-forest/]](Info about Active Directory)
[[https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit?tab=t.0#heading=h.rpfcmc5xbuy4]](Instructions)
