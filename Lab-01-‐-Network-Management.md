**[SNMP LEARNING LINK](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/wiki/SNMP)**

**PROBLEMS**
1. SSH wasn't working
2. Unable to access directories 
3. Can't access snmpwalk for web01
4. Can't ping using hostname from web01
5. Can't SSH into AD 

**SOLUTIONS**
1. Adding NMON to DNS
2. Adding web to DNS
3. Changing web hostname
4. Making sure that everything is on the LAN

**COMMANDS**

sudo yum install net-snmp-utils

nslookup(both 10.0.3.200 and 10.0.3.1)

snmpwalk -Os -c SYS265 -v2c web01-julia system

snmpwalk -Os -c SYS265 -v2c fw01-julia system