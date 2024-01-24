**Problems**
1. Can't get into Pfsense even when settings are correct
2. DNS not working on mgmt01

**Fixes**
1. Restart after any changes
2. Making sure that DNS and Gateway are the LAN
3. Cabled correctly(On LAN not WAN)
4. Making sure DNS is on the right IP address

**New Info**
1. Installing AD in powershell

**Commands**
1. powershell
2. Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
3. Install-ADDSForest -DomainName julia.local

**IP Configurations**

LAN: 10.0.3.1

WAN: 10.0.17.108

WKS: 10.0.3.100

AD: 10.0.3.105

MGMT: 10.0.3.103