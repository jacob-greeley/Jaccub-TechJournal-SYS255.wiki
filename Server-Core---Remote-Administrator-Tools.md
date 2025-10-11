# Server Core - Remote Administrator Tools

## Overview
In this lab, you will set up a Windows Server Core file server (FS01), configure remote management from AD02, create user groups and shares, and test access from a client (WSK02). The lab uses three VMs and focuses on basic file sharing, permissions, and group policy drive mapping.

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

**On AD02, configure Group Policy:**

1. Open **Group Policy Management Console**
2. **Create new GPO:**
   - Right-click the domain → Create a GPO in this domain, and Link it here
   - Name: `Map Sales Drive for Alice`

3. **Edit the GPO:**
   - Right-click the new GPO → Edit
   - Navigate to: `User Configuration → Preferences → Windows Settings → Drive Maps`
   - Right-click Drive Maps → New → Mapped Drive

4. **Configure mapped drive:**
   - Action: Create
   - Location: `\\FS01\Sales`
   - Drive Letter: S:
   - Reconnect: Checked
   - Label as: Sales Drive

5. **Set Item-Level Targeting (for Alice only):**
   - Click on the **Common** tab
   - Check "Item-level targeting"
   - Click **Targeting** button
   - New Item → User
   - Enter: `Alice` (or full username)
   - Click OK

6. **Verify on WSK02:**
   - Log in as Alice
   - Run: `gpupdate /force`
   - Log out and log back in
   - **Expected:** S: drive appears automatically for Alice
   - Log in as Bob
   - **Expected:** S: drive does NOT appear for Bob

---

## Key Points

- **Server Core** is managed remotely using tools like Server Manager and RSAT
- **sconfig** is the primary tool for initial Server Core configuration
- **Share permissions** control network access; **NTFS permissions** control file-system access
- **Effective permissions** = most restrictive between Share and NTFS
- **Group Policy Preferences** automate drive mappings with targeting for specific users
- Always remove "Everyone" group to maintain proper security
- Test with multiple user accounts to validate permission configurations