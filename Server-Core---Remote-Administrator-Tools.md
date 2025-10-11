# Overview of Lab

This lab focuses on configuring and managing Windows Server Core using Remote Administrator Tools. Server Core is a minimal installation option for Windows Server that provides a command-line interface, reducing the attack surface and resource requirements. Students learn to remotely manage Server Core installations using various tools including PowerShell, Remote Server Administration Tools (RSAT), and Windows Admin Center.

## Objectives
- Install and configure Windows Server Core
- Enable remote management capabilities
- Use PowerShell for remote administration
- Configure and utilize Windows Admin Center
- Manage server roles and features remotely

# Steps In Lab

## Initial Server Core Configuration
- Launch `sconfig.cmd` to access Server Configuration tool
- Set computer name and workgroup/domain membership
- Configure network settings (IP address, subnet mask, default gateway, DNS)
- Enable Remote Desktop for remote access
- Configure Windows Update settings
- Activate Windows Server license

## Enabling Remote Management
- Enable Windows Remote Management (WinRM)
  - `Enable-PSRemoting -Force`
  - `Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*" -Force`
- Configure Windows Firewall rules for remote management
  - `Enable-NetFirewallRule -DisplayGroup "Windows Remote Management"`
  - `Enable-NetFirewallRule -DisplayGroup "Remote Event Log Management"`
- Verify remote management status
  - `Test-WSMan -ComputerName <servername>`

## PowerShell Remote Administration
- Establish remote PowerShell session
  - `Enter-PSSession -ComputerName <servername> -Credential <username>`
- Execute remote commands
  - `Invoke-Command -ComputerName <servername> -ScriptBlock { <commands> }`
- Manage server roles and features
  - `Get-WindowsFeature`
  - `Install-WindowsFeature <feature-name> -IncludeManagementTools`
  - `Remove-WindowsFeature <feature-name>`

## Installing RSAT Tools
- Install Remote Server Administration Tools on management workstation
  - Windows 10/11: Settings > Apps > Optional Features > Add RSAT tools
  - PowerShell: `Get-WindowsCapability -Name RSAT* -Online | Add-WindowsCapability -Online`
- Launch Server Manager and add Server Core to managed servers
- Use MMC snap-ins for remote management (Computer Management, Services, Event Viewer)

## Windows Admin Center Setup
- Download and install Windows Admin Center on management machine
  - Navigate to https://aka.ms/wac-download
  - Run installer with administrative privileges
- Access Windows Admin Center via web browser (https://localhost:443)
- Add Server Core connection
  - Click "Add" > "Add servers"
  - Enter server name and credentials
- Perform management tasks through web interface
  - Monitor performance and resource usage
  - Manage roles and features
  - Configure network settings
  - View event logs and services

## Common Management Tasks
- Check system information
  - `Get-ComputerInfo`
  - `systeminfo`
- Manage services remotely
  - `Get-Service -ComputerName <servername>`
  - `Restart-Service -Name <servicename>`
- View and manage event logs
  - `Get-EventLog -LogName System -Newest 50`
- Install updates
  - `Install-WindowsUpdate -AcceptAll -AutoReboot`

# Things I did not know

*[To be updated after completing the lab with specific learnings and insights]*

# Links Used

- [Microsoft Docs - Server Core Installation](https://docs.microsoft.com/windows-server/administration/server-core/what-is-server-core)
- [Windows Admin Center Overview](https://docs.microsoft.com/windows-server/manage/windows-admin-center/overview)
- [PowerShell Remoting Documentation](https://docs.microsoft.com/powershell/scripting/learn/remoting/running-remote-commands)
- [RSAT Tools Installation Guide](https://docs.microsoft.com/windows-server/remote/remote-server-administration-tools)
- *[Add additional resources used during lab]*