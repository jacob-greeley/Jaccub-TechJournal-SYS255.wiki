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

<img width="757" height="185" alt="Image" src="https://github.com/user-attachments/assets/7ca83044-ae18-433a-bdfd-21e94e903c06" />


