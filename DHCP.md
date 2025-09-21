## Overview of Lab 04 | DHCP

In this Lab I set up the DHCP server on the rocky linux box to properly give DHCP requests out. This is something that I have not done before and it was a very good lab to learn about DHCP. I also did not really know how DHCP worked before this lab I understood the basic premise but this lab gave me a deeper understanding of DHCP as a whole.



***

## Steps In Lab-04 | DHCP

### Step 1 | Installing PuTTY

First Turn off Internet explorer Enhanced Security Configuration
* In AD01 go to Local Server tab then click IE ENchanced Security Configuration
* Then set both options to off (This will allow you to install puTTY) (It is normally on to protect the webserver)

After this is on go to internet explorer

Install PuTTY

### Step 2 | Configuring DHCP

Useful Command

Installing DHCP server package
```bash
sudo yum update -y
sudo yum install dhcp-server -y

```
Configuring DHCP Services
```bash
sudo -i
cd /etc/dhcp/
cp dhcpd.conf dhcpd.conf.bak
vi dhcpd.conf
```

Inside of dhcpd.conf
```bash
# Global settings
option domain-name "jacob.local";
option domain-name-servers 10.0.5.2;
default-lease-time 3600;
max-lease-time 14400;

# Subnet declaration
subnet 10.0.5.0 netmask 255.255.255.0 {
    range 10.0.5.10 10.0.5.50;
    option routers 10.0.5.1;
    option broadcast-address 10.0.5.255;
}
```
One thing to note is that the Global settings can be either outside or inside the Subnet declaration

To leave Vi Editor and save and quit

1. Press Esc

2. Type :wq

3. Press Enter

```bash
i = Insert mode (start typing)
Esc = Command mode
:wq = Write and quit
:q! = Quit without saving
```

### Step 3 | Start and Enable DHCP Services

```bash
sudo systemctl start dhcpd

sudo systemctl status dhcpd (If you run into errors check the syntax of the dhcpd.conf file)

cat /etc/dhcp/dhcpd.conf - To check for errors

sudo enable dhcpd

sudo systemctl is-enabled dhcpd


```

### Part 4 | Configuring Firewall

```bash
firewall-cmd --list-all

firewall-cmd --add-service=dhcp --permanent

firewall-cmd --reload

firewall-cmd --list-all - to verify DHCP service is added

```

Leave root after this

### Part 5 | Configuring Windows 10 CLient

Go into WKS01 as privileged user

Get to the Ethernet adapter

Change the Properties 

Select "Obtain an IP address automatically"

Select "Obtain DNS server address automatically"

Click Okay Twice

**Everything should be set up now! If not Jeastman wont be happy**



***

## Things I did not know 

DHCP Nak (DHCP Negative Acknowledgement)

DHCP servere sends this packet to client refusing request for configuration parameters. THe following screenshot shows the DHCPNAK packet that is coming from the DHCP server after attaching the client to a network that is different. The client was assigned an IP address from 192.168.1.0/24 subnet before joining this new network, it desired to keep its old IP address so it requested its old IP address from 192.168.1.0/24 subnet. Since the server was'nt configured for that subnet, it did not hand over the requested IP address and sent a DHCPNAK packet to the client
<img width="749" height="568" alt="image" src="https://github.com/user-attachments/assets/6e3a8f0f-0acf-405f-ab07-a3ffea4e2291" />


DHCP Decline

The DHCP client sends it to the server indicating configuration parameters are invaild. It is mostly used when there is a conflict, which can be detected by either DHCP servers or clients to determine if an IP address is already being used on the network before leasing or using the address. The DHCP client computers running WIndows that obtain an IP address use a gratuitous ARP request to perform client-based conflict detection before completing configuratuon and use of a server offered IP address. If the client does detect a conflict, it will send a DHCP decline packet (DHCPDECLINE) to the server. The conflict can also be detected by the server pinging the IP address before handing it over to a client. The following screenshot shows that the client found there was a conflict and notified the server with the DHCP decline packet.

<img width="750" height="798" alt="image" src="https://github.com/user-attachments/assets/f67a61e1-3ee9-48d7-b707-c1836562405b" />


DHCP Inform

This message is sent by the DHCP client to obtain other network configuration parameters such as the gateway address and DNS server address after the client has already optained an IP address. It is useful in situations where you assigned the IP address manually but do not know information like domain name, dns suffix, IP address, etc. The following picture shows that the client asked the DHCP server for more information.
<img width="525" height="592" alt="image" src="https://github.com/user-attachments/assets/f85cb56a-d79c-44a5-bb57-b9e839b1019d" />


Rouge DHCP Server

What is it? it is a server that is not authorized to provide IP addresses to devices on your network. It is usually introduced to the network accidentally. WHen a rouge DHCP server exists in the network, some of the client might be unable to browse the web or have access to other network resources. This happens when it is introduced to the network by accident, if it was introduced with malicious intent the attacker can pose a great threat to the network.
<img width="574" height="319" alt="image" src="https://github.com/user-attachments/assets/d4ceb871-7afe-409a-bb5e-41ab304683af" />





*** 

## Links Used

[Claude](https://claude.ai/share/99ab0bd1-a40b-4c1c-b406-a8d8033e341f)



[Rouge DHCP Server](https://www.golinuxcloud.com/detect-rogue-dhcp-server-wireshark/)
