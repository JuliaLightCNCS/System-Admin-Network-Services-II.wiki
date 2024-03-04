**Centos 7 setup**
- vi /etc/sysconfig/network-scripts/ifcfg-ens192
- Keep all settings already there the same
- Add IPADDR, NETMASK, and GATEWAY
- Should look something similar to one below

![ansible01](https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/assets/112506832/15f42e82-6a59-44b4-b550-6f593287af6c)

**Rocky setup**
- nmtui go into ens192(might be called something different) and follow IPv4 setup settings

**Command to install ansible**
- sudo apt install ansible sshpass python3-paramiko

**Other commands that can be useful**

**Links to ansible files and playbooks**

**Helpful resources**
- https://github.com/JuliaLightCNCS/System-Admin-Network-Services-II/wiki/Docker-setup - Ubuntu Resource