## Overview of Lab 03 | Linux

This lab is very simple, so the tech journal might be a little light, but I will still try to include everything I learned. In this lab, I set up and configured Rocky Linux, which will eventually be a DHCP server to the network, and added PTR and A records to my AD.



***
## Useful commands

```bash

Changes the hostname

sudo hostnamectl set-hostname dhcp01-jacob


Creates a user account, gives password, then adds the user to the wheel group
sudo useradd -m username
passwd username
usermod -aG wheel username

```
## Steps In Lab-03 | 


**Commands used to connect dhcp-jacob to the network**
```bash
setting hostname
sudo hostnameclt set-hostname [name]

Configuring IP Address

-list network interfaces
nmcli device status

Assigning a static IP to the interface

sudo nmcli con mod ens18 ipv4.addresses 10.0.5.3/24
sudo nmcli con mod ens18 ipv4.gateway 10.0.5.2
sudo nmcli con mod ens18 ipv4.dns "10.0.5.5"
sudo nmcli con mod ens18 ipv4.dns-search "jacob.local"
sudo nmcli con mod ens18 ipv4.method manual
```
After connecting, ping google.com to test, then create a PTR record and an A record on the AD just like the previous lab


***

## Commands I did not know 

df Command
```bash
df [option] [filesystem]

-h Display sizes in a human-readable format like KB, MB, GB

-T Display the file system type along with other information
```
This command allows users to check disk space usage on a filesystem. When it is used without arguments, df provides a summary of disk space usage

du command
```bash
du [option] [file]

-h Display sizes in a readable format

-s displays only the total size for each argument

```
This command estimates and displays the disk space usage of files and directories. By default, du provides the space used by the specified files and directories in bytes. This command is useful for identifying which files or directories consume the most disk space on a filesystem

!! command
```bash
!!       Run the last command again

!foo     Run the most recent command that starts with 'foo' (e.g. !ls)

!foo:p   Print out the command that !foo would run + adds it to the command

!$       Run the last word of the previous command (same as Alt + .)

!$:p     Print out the word that !$ would substitute

!*       Run the previous command except for the last word

!*:p     Print out the previous command except for the last word

^foo^bar  Run the previous command replacing foo with bar
```
This seems like a very useful command that is very important. It re-executes the last command, and if you know the command number, you can use the !n form, where n is the command number. Command numbers can be determined from the history command. This command is good to save time and not have to retype the same command.

## Other Things I did not know

I think that overall, this lab was pretty straightforward for the most part. Originally, when starting, I did not read anything and created the user account, and then tried to update Linux, but it did not work because I obviously had to connect the system to the network. Through this lab, I was able to find a lot of websites pertaining to bash and Linux commands. It got me thinking that I should start up a page of all commands I used to easily look up and for reminders. I used AI to help problem-solve a few problems I had as well as researching the topics that I was struggling to understand.

What is a Wheel Group
One thing that I did not know about but was curious about was what a wheel group is and its purpose. After some research, it looks like it's a convenient way to give users access to administrator levels simply because they are in the wheel group. It gives access to the su and sudo commands as well.


*** 

## Links Used
[A-Z Index of Linux command line](https://ss64.com/bash/)

[ChatGPT](https://chatgpt.com/share/68c1eb80-19e0-8012-b7d5-ffff805d3026)

[Bash Commands](https://phoenixnap.com/kb/bash-commands)

[Learning Bash](https://learning.oreilly.com/library/view/learning-the-bash/0596009658/)

[How to clear bash history?](https://askubuntu.com/questions/191999/how-to-clear-bash-history-completely)