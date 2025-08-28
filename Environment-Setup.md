**Important Links For Lab 01**

[Instructions](https://docs.google.com/document/d/1F5cKTr2KvREeJTosFjZFiitgOSefjVZeOyO6XptOhPs/edit?tab=t.0#heading=h.23gysb7e448l)

***

## Overview of Lab 01 | Environment Setup 
For me, this Lab was more of a lovely refresher back into Proxmox, Pfsense, and VMs. I previously used all three in my internship at Leahy Center for the Cyber Range team. I really did need the refresh because it has been about a year since that internship, so I was a little rusty. The main goal of the lab is to configure my network's LAN to separate it from the rest of the class and to configure a Win10 workstation to communicate with the internet via a firewall (Pfsense).

The image below was taken from the Instructions for this lab, which shows the basic structure of what I will attempt to build virtually in this Lab.
<img width="346" height="265" alt="Image" src="https://github.com/user-attachments/assets/556ce8f5-7df8-4261-aea9-cf8e8723eddf" />

***

## Steps In Lab-01 | Enviroment Setup

### Step 1: Check the Network Adapters

*To check Network Adapters on both wks01 and fw01 click on either one in ProxMox then Hardware > Network Device

***

*I made sure that (net0) was set to SYS01000 (SYS-255-01-WAN) and have to remember the MAC BC:24:11:BD:51:F3

<img width="1211" height="359" alt="Image" src="https://github.com/user-attachments/assets/3d58440d-280d-4718-887a-31233492ee8f" />

***



