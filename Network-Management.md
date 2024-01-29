* Implies that you are actually and proactively managing resources connected to your network

* Proactive Versus reactive

* Systems can be queried about general health: CPU Utilization, Disk Utilization and Status, Temperature, and Memory

* SNMP - Simple Network Management Protocol

* 3 versions of SNMP. 1+2 are NOT secure 3rd version is but many legacy devices do not support v3

* A community string is basically a password, sent in clear text & defaulted to "public", is used to access read only resources

* 3 main components: Managed device, SNMP Service/Agent, and Network Management System

* Management Information Base contains a hierarchical list of object identifiers

* pfSense supports SNMP

* When enabled, it will listen for requests to port 161/udp