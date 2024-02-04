SNMP is very interesting because the first two versions aren't particularly secure. The third one is still insecure but it is better. Here are three things that I have learned about SNMP that I think  that are important.

**Traps**

Alternatives are to set a condition on the SNMP enabled device. These alternatives are when a certain threshold is reached. The device will send an SNMP Trap to a management system that listens on UDP/162 for a more proactive response. SNMP traps enable an agent to notify the management station of significant events by way of an unsolicited SNMP message. This is important to help control some systems. 

**Authentication**

SNMP is available in three different versions each version has some security issues. SNMP v1 sends passwords in plaintext over the network. That makes, passwords be able to be read with packet sniffing. SNMP v2 allows password hashing with MD5, but this has to be configured beforehand. Virtually all network management software support SNMP v1, but not necessarily SNMP v2 or v3. Authentication came in version 2 with the idea of data security.

**Bilingual network-management system**

Bilingual SNMPv2 network-management systems support both SNMPv1 and SNMPv2. To support this dual-management environment, a management application examines information stored in a local database to determine whether the agent supports SNMPv1 or SNMPv2. Based on the information in the database, the NMS communicates with the agent using the appropriate version of SNMP.