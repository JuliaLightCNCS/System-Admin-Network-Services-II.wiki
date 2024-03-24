**Requirements**
* Mgmt01 VM
* DFS01 VM joined to domain
* DFS02 VM joined to domain

**DFS IP addresses**
* dfs01-julia: 10.0.3.20
* dfs02-julia: 10.0.3.22

**Commands used**
* sconfig - server core 19 settings to edit
* dir \\directoryname
* echo "words here" \\directoryname\path\directoryfile.txt
* cat \\directoryname\path\directoryfile.txt
* hostname
* pwd
* whoami
* ls \\directoryname\path

**Create 2 shared folders**
* Via Computer Management on DFS1, create a new Share named ‘dfs1’ with a folder path of C:\dfs1 which allows Domain Admins full access & others read-only access. Do the same thing for DFS2.

**Adding new roles and features**
* Install DFS Management Tools feature as a Remote Server Admin tool for file services on MGMT01. 
* Add the two server roles DFS Namespace and DFS Replication for file and storage services on MGMT01. 
* Add DFS Replication server role to both DFS1 and DFS2. Open the DFS Management Console under file & storage services on MGMT01.


