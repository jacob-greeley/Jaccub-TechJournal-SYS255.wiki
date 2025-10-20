


##Comands on FS 01 
```bash
Install-WindowsFeature -Name DHCP -IncludeManagementTools
Add-DhcpServerInDC -DnsName fs01.rubeus.local -IpAddress 10.0.5.8
Add-DhcpServerv4Scope -Name "MainOffice" -StartRange 10.0.5.100 -EndRange 10.0.5.200 -SubnetMask 255.255.255.0
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -Router 10.0.5.1
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -DnsServer 10.0.5.6
Set-DhcpServerv4OptionValue -ScopeId 10.0.5.0 -DnsDomain "jacob.local"
Set-DhcpServerv4Scope -ScopeId 10.0.5.0 -State Active
```bash

**On AD make sure you install DHCP as a feature not a role**

Right click on FS01-Jacob in DHCP tab and click DHCP Manager

Lab is done!

