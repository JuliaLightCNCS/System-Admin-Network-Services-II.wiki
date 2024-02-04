**Problems**
1. Can't get into Pfsense even when settings are correct
2. DNS not working on mgmt01
3. Can't get wks connected to DNS

**Fixes**
1. Restart after any changes
2. Making sure that DNS and Gateway are the LAN
3. Cabled correctly(On LAN not WAN)
4. Making sure DNS is on the right IP address(for wks making sure it was on AD not MGMT ip for DNS)

**Installation Commands**
1. Installing AD in powershell
2. Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
3. Install-ADDSForest -DomainName julia.local

**Commands**
1. powershell
2. Get-ADComputer -Filter *
3. Get-ADUser -filter 'name -like "julia*"' -Properties MemberOf
4. Get-DnsClientServerAddress
5. Get-DnsServerResourceRecord -ZoneName julia.local -ComputerName ad01-julia -RRtype A
6. Test-NetConnection champlain.edu -TraceRoute -Hops 3

**IP Configurations**

LAN: 10.0.3.1

WAN: 10.0.17.108

WKS: 10.0.3.100

AD: 10.0.3.105

MGMT: 10.0.3.103

NMON: 10.0.3.111

WEB: 10.0.3.200