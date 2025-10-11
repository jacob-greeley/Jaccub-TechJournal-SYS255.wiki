# Server Core - Remote Administrator Tools
## Overview
In this lab, I set up a Windows Server Core file server (FS01), configure remote management from AD02, create user groups and shares, and test access from a client (WSK02).
## Prerequisites
- **Three VMs configured:**
  - **AD02:** Windows Server (GUI) - Domain Controller for `ad.example.com`
  - **FS01:** Windows Server Core - File server (fresh install)
  - **WSK02:** Windows 10/11 - Client workstation
- **Network:** All machines on same subnet with DNS pointing to AD02
- **Credentials:** Domain admin account
---
## Part 1: Setup FS01 (Server Core)
**On FS01 console:**
1. Log in as local Administrator
2. Launch Server Configuration Tool:
   ```
   sconfig
   ```
3. Configure the following:
   - **Option 8:** Configure static IP address and set DNS to AD02's IP
   - **Option 2:** Set computer name to `FS01` (restart when prompted)
   - **Option 1:** Join domain `ad.example.com` with domain admin credentials (restart when prompted)
---
## Part 2: Connect to FS01 from AD02 Using RSAT
**On AD02 (domain controller):**
1. Open **Server Manager**
2. Add FS01 for remote management:
   - Server Manager → Manage → Add Servers
   - Search for `FS01` and add it
3. Verify connectivity:
   - Right-click FS01 in Server Manager
   - Select **Computer Management** to manage FS01 remotely
---
## Part 3: Create Sales-Users Group and Users
**In Active Directory Users and Computers (on AD02):**
1. **Create security group:**
   - Right-click domain → New → Group
   - Group name: `Sales-Users`
   - Group scope: Global
   - Group type: Security
2. **Create test users:**
   - Right-click Users container → New → User
   - Create user: `Alice` (set password, uncheck "User must change password")
   - Create user: `Bob` (set password, uncheck "User must change password")
3. **Add Alice to Sales-Users group:**
   - Right-click Alice → Add to a group
   - Enter `Sales-Users` and click OK
   - (Bob is NOT added to this group)
---
## Part 4: On FS01, Share Folder and Set Permissions
**Using Computer Management from AD02 connected to FS01:**
1. **Create the Sales folder:**
   - Computer Management (FS01) → System Tools → Shared Folders → Shares
   - Right-click Shares → New Share
   - Follow wizard to create folder: `C:\Sales`
   - Share name: `Sales`
2. **Set Share Permissions:**
   - In the share wizard permissions step:
   - **Remove:** Everyone group
   - **Add:** Sales-Users with Full Control
   - **Add:** Domain Admins with Full Control
3. **Set NTFS Permissions:**
   - In Computer Management, navigate to Shared Folders
   - Right-click the Sales share → Properties → Security tab
   - Remove inherited permissions if needed
   - **Remove:** Everyone group
   - **Add:** Sales-Users with Modify permissions
   - **Add:** Domain Admins with Full Control
4. **Verify from AD02:**
   - Open File Explorer
   - Navigate to `\\FS01\Sales`
   - Confirm you can access the share as domain admin
---
## Part 5: Test Access on WSK02
**On WSK02 workstation:**
1. **Join WSK02 to the domain** (if not already done):
   - System → About → Rename this PC (advanced)
   - Change domain to `ad.example.com`
   - Restart
2. **Test as Alice (should have full access):**
   - Log in to WSK02 as Alice
   - Open File Explorer
   - Navigate to `\\FS01\Sales`
   - **Expected:** Alice can access, create files, and modify content
   - Create a test file: `Alice_Test.txt`
3. **Test as Bob (should be denied):**
   - Log out and log in to WSK02 as Bob
   - Open File Explorer
   - Navigate to `\\FS01\Sales`
   - **Expected:** Bob receives "Access Denied" error
---
## Part 6: Map Network Drive with Group Policy
### What is Group Policy?
**Group Policy** is a Windows Server feature that lets administrators centrally configure settings for users and computers across a domain. Instead of manually setting up each user's computer, you create policies that automatically apply settings when users log in.
### What are Group Policy Preferences?
**Group Policy Preferences (GPP)** extends Group Policy to configure settings that users can change (unlike strict policies that lock settings). **Drive Maps** is a GPP feature that automatically connects network shares as drive letters (like S: or Z:) when users log in.
### Why Use GPP for Drive Mapping?
- **Automation:** Drives appear automatically - users don't need to map them manually
- **Consistency:** Everyone gets the same drive letter for the same share
- **Targeting:** You can control exactly who gets which drives (we'll map S: only for members of Sales-Users group)
- **Persistence:** The drive reconnects every time the user logs in
### Step-by-Step Configuration
**On AD02, configure Group Policy:**
#### Step 1: Open Group Policy Management Console
1. Press **Windows Key** and type "Group Policy Management"
2. Click **Group Policy Management** to open the console
3. In the left pane, expand **Forest** → **Domains** → **ad.example.com**
#### Step 2: Create a New Group Policy Object (GPO)
1. Right-click on **ad.example.com** (your domain name)
2. Select **Create a GPO in this domain, and Link it here...**
3. In the dialog box:
   - Name: `Map Sales Drive for Sales-Users`
   - Click **OK**
4. You should now see your new GPO listed under the domain
**Note:** Linking the GPO to the domain means it will apply to all users in the domain, but we'll use targeting to limit it to members of the Sales-Users group.
#### Step 3: Edit the GPO to Add Drive Mapping
1. In Group Policy Management, find your new GPO: **Map Sales Drive for Sales-Users**
2. Right-click it and select **Edit**
3. A new window opens: **Group Policy Management Editor**
4. Navigate through the left pane:
   - Expand **User Configuration** (not Computer Configuration)
   - Expand **Preferences** (not Policies)
   - Expand **Windows Settings**
   - Click on **Drive Maps**
**Why User Configuration?** Drive mappings are user-specific settings, not computer settings. Different users on the same computer should see different drives.
#### Step 4: Create the Mapped Drive
1. In the right pane (should be empty), right-click in the blank space
2. Select **New** → **Mapped Drive**
3. A properties window appears. Configure these settings:
**General tab:**
- **Action:** Select **Create** from dropdown
  - *This creates a new drive mapping*
- **Location:** Type `\\FS01\Sales`
  - *This is the UNC path to the shared folder*
- **Reconnect:** Check this box
  - *This makes the drive reconnect every time the user logs in*
- **Label as:** Type `Sales Drive`
  - *This gives the drive a friendly name in File Explorer*
- **Drive Letter:** Select **S:** from the dropdown
  - *You can pick any available letter*
- **Show this drive / Hide this drive:** Leave as "Show this drive"
#### Step 5: Set Item-Level Targeting (Critical Step)
**This is the most important part** - it ensures only members of Sales-Users group get the drive, not users outside the group.
1. Still in the Mapped Drive Properties window, click the **Common** tab at the top
2. Find the checkbox labeled **Item-level targeting**
3. Check this box - a new button appears: **Targeting...**
4. Click the **Targeting...** button
5. A new window opens: **Targeting Editor**
6. Click the **New Item** button (dropdown arrow)
7. From the dropdown menu, select **Security Group**
8. In the Group field that appears, type: `Sales-Users`
   - *You can also use the browse button to select the group from Active Directory*
   - *The full path would be: `ad\Sales-Users`*
9. Click **OK** to close the Targeting Editor
10. Click **OK** to close the Mapped Drive Properties
11. Close the Group Policy Management Editor window
**What just happened?** You created a rule that says "Only create this drive mapping if the logged-in user is a member of the Sales-Users security group." Since Alice is a member of Sales-Users, she will get the drive. Bob is not a member, so he won't see this drive.
### Step 6: Force Group Policy Update and Test
**On WSK02 - Testing with Alice:**
1. **Log in to WSK02 as Alice** (domain\Alice)
2. Once logged in, open **Command Prompt** or **PowerShell**
3. Type this command and press Enter:
   ```
   gpupdate /force
   ```
4. Wait for the message: "User Policy update has completed successfully"
   - *This forces Windows to immediately apply new Group Policies instead of waiting*
5. **Log out completely** (not just lock screen)
6. **Log back in as Alice**
7. Open **File Explorer**
8. Look in the left navigation pane under **This PC**
9. **Expected Result:** You should see a new drive labeled **"Sales Drive (S:)"**
10. Click on the S: drive - it should open the Sales folder with Alice's test file inside
**Understanding what happened:**
- When Alice logged in, Windows checked for Group Policies
- The GPO "Map Sales Drive for Sales-Users" was processed
- The item-level targeting checked: "Is this user a member of Sales-Users?" → Yes
- The drive mapping was created and connected to `\\FS01\Sales`
**On WSK02 - Testing with Bob:**
1. **Log out as Alice**
2. **Log in to WSK02 as Bob** (domain\Bob)
3. Open **Command Prompt** and run:
   ```
   gpupdate /force
   ```
4. Log out and log back in as Bob
5. Open **File Explorer**
6. Look in the left navigation pane under **This PC**
7. **Expected Result:** There should be **NO S: drive** visible
8. If Bob tries to manually navigate to `\\FS01\Sales`, he should get "Access Denied"
**Understanding what happened:**
- When Bob logged in, Windows checked for Group Policies
- The GPO "Map Sales Drive for Sales-Users" was processed
- The item-level targeting checked: "Is this user a member of Sales-Users?" → No
- The drive mapping was **not** created for Bob
### Verification Steps
To confirm everything is working:
1. **Check GPO applied to Alice:**
   - Log in as Alice on WSK02
   - Open Command Prompt
   - Run: `gpresult /r`
   - Look under "Applied Group Policy Objects" - you should see "Map Sales Drive for Sales-Users"
2. **Check drive exists for Alice:**
   - In Command Prompt as Alice, type: `net use`
   - You should see S: connected to `\\FS01\Sales`
3. **Confirm drive works functionally:**
   - As Alice, create a new file on the S: drive
   - The file should appear in `\\FS01\Sales`
### Troubleshooting Common Issues
**Problem: S: drive doesn't appear for Alice**
- **Solution 1:** Make sure WSK02 is properly joined to the domain
- **Solution 2:** Run `gpupdate /force` and fully log out/log back in (restart if needed)
- **Solution 3:** Check that the Sales-Users group in Item-Level Targeting matches exactly
- **Solution 4:** Run `gpresult /r` to see if the GPO is being applied to Alice
- **Solution 5:** Ensure the GPO is linked to the domain or OU containing WSK02
- **Solution 6:** Verify Alice is a member of the Sales-Users group in Active Directory
**Problem: S: drive appears but shows an error or red X**
- **Solution 1:** Verify Alice is a member of Sales-Users group in Active Directory
- **Solution 2:** Check share permissions on FS01 include Sales-Users
- **Solution 3:** Confirm FS01 is online and reachable (ping FS01 from WSK02)
- **Solution 4:** Verify the path `\\FS01\Sales` is correct and accessible
**Problem: Bob can see the S: drive (he shouldn't)**
- **Solution 1:** Verify Item-Level Targeting is enabled and configured for "Security Group = Sales-Users"
- **Solution 2:** Check that you're editing the correct GPO
- **Solution 3:** Run `gpupdate /force` as Bob and log out/log back in
- **Solution 4:** Confirm Bob is NOT a member of Sales-Users group in Active Directory
**Problem: Changes aren't taking effect**
- **Solution 1:** Group Policy can take up to 90 minutes to apply naturally - use `gpupdate /force`
- **Solution 2:** Always fully log out and log back in after running gpupdate
- **Solution 3:** Restart WSK02 to ensure a clean policy refresh
- **Solution 4:** Check that the GPO status is not set to "Disabled"
**Problem: gpupdate shows errors**
- **Solution 1:** Verify network connectivity between WSK02 and AD02
- **Solution 2:** Ensure DNS is configured correctly on WSK02 (pointing to AD02)
- **Solution 3:** Confirm WSK02 can reach AD02: `ping AD02`
---
## Key Points
- **Server Core** is managed remotely using tools like Server Manager and RSAT
- **sconfig** is the primary tool for initial Server Core configuration
- **Share permissions** control network access; **NTFS permissions** control file-system access
- **Effective permissions** = most restrictive between Share and NTFS
- **Group Policy Preferences** automate drive mappings with targeting for specific users or groups
- Always remove "Everyone" group to maintain proper security
- Test with multiple user accounts to validate permission configurations
##