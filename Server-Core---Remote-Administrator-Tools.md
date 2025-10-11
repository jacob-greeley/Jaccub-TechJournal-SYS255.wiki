# Server Core - Remote Administrator Tools

This lab demonstrates setting up a Windows Server Core file server managed remotely using RSAT and Active Directory.

## Prerequisites

- **Three VMs configured:**
  - DC01: Windows Server (GUI) - Domain Controller for `ad.example.com`
  - AD02: Windows 10/11 - Management workstation, domain-joined
  - FS01: Windows Server Core - Fresh install with static IP
- **Network requirements:**
  - All machines on same subnet
  - DNS pointing to DC01
  - WinRM, SMB, and RDP ports open
- **Credentials:** Domain admin account
- **Time sync:** All machines within 5 minutes (Kerberos requirement)

---

## Part 1: Setup FS01 (Server Core)

1. Log into FS01 console as local Administrator
2. Launch Server Configuration Tool:
   ```
   sconfig
   ```
3. Configure the following:
   - **Option 2:** Set computer name to `FS01` (restart when prompted)
   - **Option 4:** Enable Remote Management
   - **Option 6:** Enable Remote Desktop (optional)
   - **Option 8:** Configure static IP and set DNS to DC01
4. Join FS01 to the domain:
   - **Option 1:** Select Domain, enter `ad.example.com`
   - Provide domain admin credentials
   - Restart when prompted
5. **(Optional)** Verify firewall is enabled:
   ```powershell
   Get-NetFirewallProfile | Format-Table Name, Enabled
   ```

---

## Part 2: Install & Confirm RSAT

**On AD02 workstation:**

1. Verify domain membership:
   ```
   whoami /upn
   nslookup dc01.ad.example.com
   ```
2. Install RSAT tools via Settings:
   - Settings → Apps → Optional Features → Add a feature
   - Search "RSAT" and install:
     - Active Directory Domain Services Tools
     - Group Policy Management Tools
     - File Services Tools

   **Or use PowerShell (as Administrator):**
   ```powershell
   Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online
   ```
3. Launch tools to verify installation:
   - Active Directory Users and Computers
   - Group Policy Management
   - Computer Management

---

## Part 3: Create OUs, Users, Groups

**In Active Directory Users and Computers (on AD02):**

1. **Create OU structure:**
   - Right-click domain → New → Organizational Unit
   - Create: `SYS255`
   - Inside SYS255, create child OUs:
     - `Servers`
     - `Workstations`
     - `Users`
     - `Groups`

2. **Create test users** (in OU=Users,OU=SYS255):
   - Alice Anderson (username: `alice`)
   - Bob Brown (username: `bob`)
   - Set passwords and configure as needed

3. **Create security groups** (in OU=Groups,OU=SYS255):
   - `GG_Finance_R` (read-only)
   - `GG_Finance_RW` (read-write)
   - `GG_Projects_RW` (read-write)
   - `GG_Public_R` (read-only)

4. **Add users to groups:**
   - Alice → `GG_Finance_RW`
   - Bob → `GG_Finance_R` and `GG_Projects_RW`

---

## Part 4: Configure File Services

**From AD02, use PowerShell (as domain admin) to manage FS01 remotely:**

1. Test remote connection:
   ```powershell
   Test-WSMan FS01
   ```

2. Install File Server role:
   ```powershell
   Invoke-Command -ComputerName FS01 -ScriptBlock {
       Install-WindowsFeature FS-FileServer -IncludeManagementTools
   }
   ```

3. Create folder structure:
   ```powershell
   Invoke-Command -ComputerName FS01 -ScriptBlock {
       New-Item -Path 'C:\Shares' -ItemType Directory -Force
       New-Item -Path 'C:\Shares\Finance' -ItemType Directory -Force
       New-Item -Path 'C:\Shares\Projects' -ItemType Directory -Force
       New-Item -Path 'C:\Shares\Public' -ItemType Directory -Force
   }
   ```
   *Note: If you have a separate data drive (D:), use that instead of C:*

---

## Part 5: Create Shared Folder and Assign Permissions

**Create SMB shares with appropriate permissions:**

```powershell
Invoke-Command -ComputerName FS01 -ScriptBlock {
    # Replace 'AD' with your NetBIOS domain name
    
    # Finance share
    New-SmbShare -Name Finance -Path 'C:\Shares\Finance' `
        -FullAccess 'AD\Domain Admins' `
        -ChangeAccess 'AD\GG_Finance_RW' `
        -ReadAccess 'AD\GG_Finance_R'
    
    # Projects share
    New-SmbShare -Name Projects -Path 'C:\Shares\Projects' `
        -FullAccess 'AD\Domain Admins' `
        -ChangeAccess 'AD\GG_Projects_RW'
    
    # Public share
    New-SmbShare -Name Public -Path 'C:\Shares\Public' `
        -FullAccess 'AD\Domain Admins' `
        -ReadAccess 'AD\Domain Users'
}
```

**Set NTFS permissions:**

```powershell
Invoke-Command -ComputerName FS01 -ScriptBlock {
    # Finance folder
    icacls 'C:\Shares\Finance' /inheritance:r
    icacls 'C:\Shares\Finance' /grant 'AD\Domain Admins:(OI)(CI)F'
    icacls 'C:\Shares\Finance' /grant 'AD\GG_Finance_RW:(OI)(CI)M'
    icacls 'C:\Shares\Finance' /grant 'AD\GG_Finance_R:(OI)(CI)RX'
    
    # Projects folder
    icacls 'C:\Shares\Projects' /inheritance:r
    icacls 'C:\Shares\Projects' /grant 'AD\Domain Admins:(OI)(CI)F'
    icacls 'C:\Shares\Projects' /grant 'AD\GG_Projects_RW:(OI)(CI)M'
    
    # Public folder
    icacls 'C:\Shares\Public' /inheritance:r
    icacls 'C:\Shares\Public' /grant 'AD\Domain Admins:(OI)(CI)F'
    icacls 'C:\Shares\Public' /grant 'AD\Domain Users:(OI)(CI)RX'
}
```

**Permission key:**
- F = Full Control
- M = Modify
- RX = Read & Execute
- (OI)(CI) = Object Inherit, Container Inherit

---

## Part 6: Test Permissions

**On AD02, test access as each user:**

1. **As Alice:**
   - Open File Explorer
   - Navigate to `\\FS01\Finance` → Should have read/write access
   - Create a test file (e.g., `alice_test.txt`)
   - Navigate to `\\FS01\Projects` → Should have no access
   - Navigate to `\\FS01\Public` → Should have read-only access

2. **As Bob:**
   - Navigate to `\\FS01\Finance` → Should have read-only access
   - Try to modify Alice's file → Should be denied
   - Navigate to `\\FS01\Projects` → Should have read/write access
   - Create a test file (e.g., `bob_project.txt`)
   - Navigate to `\\FS01\Public` → Should have read-only access

**Expected behavior:**
- Alice: Full access to Finance, no access to Projects
- Bob: Read-only to Finance, full access to Projects
- Both: Read-only to Public

---

## Part 7: Map Drive via Group Policy

**Create Group Policy for automatic drive mapping:**

1. Open **Group Policy Management** on AD02
2. Create a new GPO:
   - Name: `Drive-Mappings`
   - Link to domain or specific OU containing users
3. Edit the GPO:
   - Navigate to: `User Configuration → Preferences → Windows Settings → Drive Maps`
4. Create mapped drives:

   **Finance drive (F:):**
   - Action: Create
   - Location: `\\FS01\Finance`
   - Drive Letter: F:
   - Common tab → Item-level targeting → New Item → Security Group
   - Group: `GG_Finance_R` (or `GG_Finance_RW`)

   **Projects drive (P:):**
   - Action: Create
   - Location: `\\FS01\Projects`
   - Drive Letter: P:
   - Target Security Group: `GG_Projects_RW`

   **Public drive (U:):**
   - Action: Create
   - Location: `\\FS01\Public`
   - Drive Letter: U:
   - Target Security Group: `Domain Users`

5. **Test the policy:**
   ```
   gpupdate /force
   ```
   - Sign out and sign back in as Alice or Bob
   - Verify drives appear automatically

---

## Troubleshooting Tips

- **DNS resolution issues:**
  ```
  nslookup FS01
  ping FS01
  ```
  Verify A record exists in DNS

- **WinRM connection failures:**
  ```powershell
  Test-WSMan FS01
  Enable-PSRemoting -Force
  ```
  Check firewall rules for Windows Remote Management

- **Access denied errors:**
  - Verify both Share AND NTFS permissions (most restrictive wins)
  - Check group membership with: `whoami /groups`
  - Confirm user is in correct security groups

- **Group Policy not applying:**
  ```
  gpresult /r
  gpupdate /force
  ```
  Check Item-level targeting and group membership

- **Kerberos authentication issues:**
  - Verify time sync across all machines (within 5 minutes)
  - Clear Kerberos tickets: `klist purge`

---

## Key Points

- **Server Core** reduces attack surface and resource usage; manage remotely with RSAT and PowerShell
- **RSAT** (Remote Server Administration Tools) allows full AD and server management from workstations
- **Share permissions** control network access; **NTFS permissions** control file-system access
- **Effective permissions** = most restrictive between Share and NTFS
- **Security groups** simplify permission management; use AGDLP principle (Accounts → Global Groups → Domain Local Groups → Permissions)
- **Group Policy Preferences** automate drive mappings based on user/group membership
- **Item-level targeting** enables conditional application of GPO settings
- Always test with multiple user accounts to validate permission configurations