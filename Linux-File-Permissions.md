## Overview

In this lab, I created 4 total users and added them to their proper groups. I also added correct permissions to directories and files.


## Commands and Other Information

### Create users and give them passwords

```bash
# Create users Alice, Bob, and Charlie
sudo useradd -m -s /bin/bash alice
sudo useradd -m -s /bin/bash bob  
sudo useradd -m -s /bin/bash charlie
sudo useradd -m -s /bin/bash fred (This was not explictly said to do but I did it anyways because one of the steps mentioned him)

# Set passwords for the users (you'll be prompted to enter passwords)
sudo passwd alice
sudo passwd bob
sudo passwd charlie
sudo passwd fred
```
-m (creates a home directory for each user)
-s /bin/bash (sets their default shell to bash)
passwd (setsup passwords for each account)



### Add Users to Groups

```bash
# Add Bob, Charlie, and Fred to the Marketing group
sudo usermod -a -G marketing bob
sudo usermod -a -G marketing charlie
sudo usermod -a -G marketing fred


# Add Alice to the Management group  
sudo usermod -a -G management alice
```
-a (appends the user to the group, this allows them to not be removed from other groups)
-G (specifies the group name)
verify using "groups" followed by the persons name that you want to check

### Create Directories

```bash
# Create the directories
sudo mkdir -p /home/marketing
sudo mkdir -p /home/management

# Set appropriate ownership
sudo chown :marketing /home/marketing
sudo chown :management /home/management

# Set directory permissions
sudo chmod 770 /home/marketing
sudo chmod 770 /home/management
```
**Note: I used /home/marketing and /home/management instead of ~/marketing since the directories should be shared instead of a specific user's home folder**

### File Access Control Setup
This section will go over the "Problems" that I was given to solve

Problem 1: Marketing group should have access to newproducts.txt
```bash
# Create the file
sudo touch /home/marketing/newproducts.txt

# Set group ownership to marketing
sudo chown :marketing /home/marketing/newproducts.txt

# Set permissions: read/write for group, no access for others
sudo chmod 660 /home/marketing/newproducts.txt
```

Problem 2: Bob and Charlie can see, but only Fred should be able to modify\n I Did not see Fred mentioned before this so I created a new user called fred added him to the marketing group and then set up the right permissions for the file

```bash
# Set file ownership to Fred, group to marketing
sudo chown fred:marketing /home/marketing/newproducts.txt

# Set permissions: Fred can read/write, group can read, others no access
sudo chmod 640 /home/marketing/newproducts.txt
```

Problem 3: Alice should be able to modify while the management group should be able to access
```bash
# Create the bobreview.txt file
sudo touch /home/management/bobreview.txt

# Set ownership to Alice, group to management
sudo chown alice:management /home/management/bobreview.txt

# Set permissions: Alice read/write, group read-only, others no access
sudo chmod 640 /home/management/bobreview.txt
```

### Commands to verify Everything

```bash
# Check user group memberships
id alice
id bob
id charlie
id fred

# Check directory permissions
ls -ld /home/marketing /home/management

# Check file permissions
ls -l /home/marketing/newproducts.txt
ls -l /home/management/bobreview.txt

# Test access (run as different users)
sudo -u bob cat /home/marketing/newproducts.txt  # Should work
sudo -u alice cat /home/management/bobreview.txt  # Should work
sudo -u bob cat /home/management/bobreview.txt   # Should fail
```

### Other Things

I found the Permission Codes (770, 660, and 640) to be a little confusing so I wanted to learn more and this is what I found


How Each Digit works
```
7  7  0
│  │  └── Others (everyone else)
│  └───── Group 
└──────── Owner (user who owns the file)

```

It also is just math:
Read = 4 = r
Write = 2 = w
Execute = 1

So if you want the owner to be able to Read, Write, and Execute it would be 4+2+1 which would equal 7 while if you want to Read and Write it would be 6


