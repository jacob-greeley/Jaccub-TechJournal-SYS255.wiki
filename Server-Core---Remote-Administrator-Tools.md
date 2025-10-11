# Overview
This lab guides you through building a Windows Server Core file server (FS01) joined to an Active Directory domain, managed remotely with RSAT and Group Policy. You will provision services, secure shares with NTFS and Share permissions, validate access with user accounts (Bob and Alice), and automate drive mappings using Group Policy Preferences.

## Prerequisites
- Hyper-V or equivalent virtualization with three VMs prepared:
  - DC01: Windows Server (GUI), domain controller for ad.example.com
  - AD02: Windows 10/11 management workstation joined to the domain
  - FS01: Windows Server Core, clean install, static IP in same network
- Domain administrative credentials
- DNS configured so AD02 and FS01 can resolve DC01 and the domain
- Network allows WinRM (5985/5986), SMB (445), RPC (various), and RDP as needed
- Time sync across all machines (Kerberos requires <5 min skew)

# Part 1 – FS01 initial setup (Server Core)
1) Log on to FS01 console as local Administrator.
2) Run: sconfig
3) Configure:
   - 2) Computer Name: FS01, restart when prompted
   - 4) Configure Remote Management: Enable
   - 5) Windows Update: Manual (or as directed)
   - 6) Remote Desktop: Enable if desired for emergency access
   - 8) Network Settings: Set static IPv4, DNS to DC01
4) Join FS01 to the domain:
   - In sconfig, choose 1) Domain/Workgroup > D) Domain, enter ad.example.com and domain creds
   - Restart when prompted
5) Optional hardening baseline:
   - Disable IPv6 if your lab does not use it: Disable-NetAdapterBinding -Name "Ethernet" -ComponentID ms_tcpip6
   - Confirm firewall profiles enabled: Get-NetFirewallProfile | Format-Table Name, Enabled

# Part 2 – Install RSAT on AD02 (management workstation)
On AD02 (domain-joined Windows 10/11):
1) Verify domain membership and DNS: whoami /upn and nslookup dc01.ad.example.com
2) Install RSAT tools:
   - Settings > Apps > Optional features > View features > Search "RSAT" and install:
     - RSAT: Active Directory Domain Services and Lightweight Directory Services Tools
     - RSAT: Group Policy Management Tools
     - RSAT: File Services Tools (including Share and Storage Management)
   - Or PowerShell (admin):
     Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online
3) Open tools you’ll use:
   - Active Directory Users and Computers (ADUC)
   - Group Policy Management
   - Computer Management (for remote FS01)
   - Windows PowerShell

# Part 3 – Create OU, users, and groups
In ADUC on AD02:
1) Create OU structure:
   - OU=SYS255, then child OUs: OU=Servers, OU=Workstations, OU=Groups, OU=Users
2) Create users in OU=Users:
   - Alice Anderson (alice), Bob Brown (bob). Set passwords and require change if desired.
3) Create security groups in OU=Groups:
   - GG_Finance_R (read), GG_Finance_RW (read-write), GG_Projects_RW, GG_Public_R
4) Add users to groups per scenario:
   - Alice -> GG_Finance_RW
   - Bob -> GG_Finance_R and GG_Projects_RW

# Part 4 – Configure File Services on FS01
From AD02 PowerShell (run as domain admin), manage FS01 remotely:
1) Test WinRM: Test-WSMan FS01
2) Install File Server role and management tools:
   Invoke-Command -ComputerName FS01 -ScriptBlock {
     Install-WindowsFeature FS-FileServer -IncludeManagementTools
   }
3) Create data volume and folders (adjust disk/volume to your lab):
   - If a second disk exists, initialize/format and assign D:
   Example:
   Invoke-Command FS01 {
     $disk = Get-Disk | Where-Object PartitionStyle -Eq 'RAW' | Select-Object -First 1
     if ($disk) {
       Initialize-Disk -Number $disk.Number -PartitionStyle GPT
       New-Partition -DiskNumber $disk.Number -DriveLetter D -UseMaximumSize | Out-Null
       Format-Volume -DriveLetter D -FileSystem NTFS -NewFileSystemLabel 'Data' -Confirm:$false
     }
     New-Item -Path 'D:\Shares' -ItemType Directory -Force | Out-Null
     New-Item -Path 'D:\Shares\Finance' -ItemType Directory -Force | Out-Null
     New-Item -Path 'D:\Shares\Projects' -ItemType Directory -Force | Out-Null
     New-Item -Path 'D:\Shares\Public' -ItemType Directory -Force | Out-Null
   }

# Part 5 – Create shares and set Share + NTFS permissions
1) Create SMB shares (Share permissions tight, use groups):
   Invoke-Command FS01 {
     New-SmbShare -Name Finance -Path 'D:\Shares\Finance' -CachingMode None -FullAccess 'DOMAIN\Domain Admins' -ChangeAccess 'DOMAIN\GG_Finance_RW' -ReadAccess 'DOMAIN\GG_Finance_R'
     New-SmbShare -Name Projects -Path 'D:\Shares\Projects' -CachingMode None -FullAccess 'DOMAIN\Domain Admins' -ChangeAccess 'DOMAIN\GG_Projects_RW'
     New-SmbShare -Name Public -Path 'D:\Shares\Public' -CachingMode Documents -FullAccess 'DOMAIN\Domain Admins' -ReadAccess 'DOMAIN\Domain Users'
   }
   Replace DOMAIN with your NetBIOS domain name (e.g., AD).
2) Set NTFS permissions (least privilege):
   Invoke-Command FS01 {
     $acl = Get-Acl 'D:\Shares\Finance'
     $acl.SetAccessRuleProtection($true,$false)
     $null = icacls 'D:\Shares\Finance' /inheritance:r
     $null = icacls 'D:\Shares\Finance' /grant 'AD\Domain Admins:(OI)(CI)F' 'AD\GG_Finance_RW:(OI)(CI)M' 'AD\GG_Finance_R:(OI)(CI)RX'

     $null = icacls 'D:\Shares\Projects' /inheritance:r
     $null = icacls 'D:\Shares\Projects' /grant 'AD\Domain Admins:(OI)(CI)F' 'AD\GG_Projects_RW:(OI)(CI)M'

     $null = icacls 'D:\Shares\Public' /inheritance:r
     $null = icacls 'D:\Shares\Public' /grant 'AD\Domain Admins:(OI)(CI)F' 'AD\Domain Users:(OI)(CI)RX'
   }
   Notes:
   - F = Full, M = Modify, RX = Read/Execute
   - Ensure CREATOR OWNER has Modify on child objects if you enable home folders scenarios

# Part 6 – Validate access (Bob vs. Alice)
On AD02, sign in as each user (or use runas /netonly) and test access:
1) Map shares manually for quick test:
   - \FS01\Finance
   - \FS01\Projects
   - \FS01\Public
2) Expected results:
   - Alice: Read/Write to Finance; Modify in Projects? No (only in Finance). Read Public.
   - Bob: Read-only in Finance; Modify in Projects; Read Public.
3) Create test files/folders to confirm:
   - As Alice: Create DRAFT.txt in Finance; attempt delete/rename
   - As Bob: Attempt to edit Alice’s Finance file (should be denied); create in Projects

# Part 7 – Group Policy: drive mappings
Use Group Policy Preferences to map drives based on security group membership.
1) Open Group Policy Management on AD02.
2) Create a new GPO: GPO-DriveMaps-FileShares and link it to the domain or target OU for users.
3) Edit the GPO: User Configuration > Preferences > Windows Settings > Drive Maps.
4) Create the following mapped drives (Action: Create or Update):
   - Finance (Drive F:): \FS01\Finance, Common tab > Item-level targeting > Security Group = GG_Finance_R OR GG_Finance_RW
   - Projects (Drive P:): \FS01\Projects, target Security Group = GG_Projects_RW
   - Public (Drive U:): \FS01\Public, target Security Group = Domain Users (or apply to all)
5) Force policy and test:
   - On AD02 while logged in as Alice/Bob: gpupdate /force then sign out/in
   - Confirm drives appear and access aligns with permissions

# Troubleshooting
- Name resolution: nslookup FS01 and ping -4 FS01; ensure A record exists on DC01 DNS
- WinRM errors from AD02 to FS01:
  - Ensure Enable-PSRemoting and firewall rules: Enable-NetFirewallRule -DisplayGroup "Windows Remote Management"
  - TrustedHosts if not domain-joined: Set-Item WSMan:\localhost\Client\TrustedHosts -Value FS01 -Force
- SMB/Share access failures:
  - Check both Share and NTFS permissions (effective access is the most restrictive)
  - Reset share: Get-SmbShare | where Name -eq 'Finance' | Revoke-SmbShareAccess -AccountName 'Everyone' -Force
  - Test from client: Test-Path \\FS01\Finance and Get-SmbConnection
- Kerberos vs NTLM:
  - Ensure time sync; check klist purge and reconnect
- Disk/volume issues on FS01:
  - Use Get-Disk, Get-Volume, and Event Viewer (wevtutil qe System /q:"*[System[Provider[@Name='disk']]]" /f:text /c:10)
- Group Policy not applying:
  - gpresult /r /scope:user and check GPO filtering/precedence
  - Verify Item-level targeting group membership has replicated

# Key concepts and rationale
- Server Core reduces attack surface and overhead; manage remotely via RSAT/PowerShell
- Separate Share vs NTFS permissions to follow least privilege and ease of management
- Use security groups (AGDLP) to manage access cleanly and auditably
- Group Policy Preferences enable conditional drive mappings without scripts
- Testing with multiple user roles validates effective permission outcomes

# Things I Did Not Know
- Effective permissions are the intersection of Share and NTFS, and the most restrictive wins
- Item-level targeting can combine multiple groups using OR/AND for granular mappings
- WinRM and time skew issues commonly masquerade as “permissions” problems

# Links and Resources
- Microsoft Docs: File Server role overview – https://learn.microsoft.com/windows-server/storage/file-server/file-server
- SMB Share management (New-SmbShare) – https://learn.microsoft.com/powershell/module/smbshare/new-smbshare
- NTFS permissions with icacls – https://learn.microsoft.com/windows/security/identity-protection/access-control/ntfs-permissions
- RSAT install on Windows – https://learn.microsoft.com/windows-server/remote/remote-server-administration-tools
- Group Policy Preferences Drive Maps – https://learn.microsoft.com/windows/client-management/using-group-policy-preferences
- Windows Remote Management – https://learn.microsoft.com/powershell/scripting/learn/remoting/remote-overview