**Creating an OU via powershell**
* Use the cmdlet, New-ADOrganizationalUnit. The format is New-ADOrganizationalUnit -Name "OU NAME" -Path "DC=domain,DC=local"

**Deleting an OU via powershell**
* To remove an OU via powershell you first must remove the accidental removal protection using the command get-ADOrganizationalUnit -Identity "OU= OU Name,DC=domain,DC=local" | set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false

* Then use the command Remove-ADOrganiationalUnit -Identity "OU=OU NAME,DC=domain,DC=local" to delete the OU

**Moving Items to a new OU (via powershell or gui)**
* To move a user to a new OU in PowerShell, use the command Get-ADUser -Identity USER | Move-ADObject -TargetPath "OU=Destination OU,DC=domain,DC=local"
* To move a computer to a new OU in Powershell, use the command, Get-ADComputer -Identity COMPUTERNAME | Move-ADObject -TargetPatch "OU=Destination OU,DC=domain,DC=local"

**Searching the Event Log using Powershell**
* Get-EventLog -LogName System -InstanceID 302 to get the putty installation log.

**Making a GPO to Install Software**
* First, create a file share to contain the software, with correct permissions
* Download the PuTTy .msi installer file and put it into the file share folder that you created
* Download Group Policy Management on the Management VM
* In Group Policy Management, create a GPO in the new OU you created earlier to deploy software
* Edit the GPO and navigate to Computer Configuration > Policies > Software Settings > Software Installation, and set the putty .msi installer as a software installation file
* On the Workstation in the software deployment OU, run gpupdate /force to apply the changes. This will likely provoke a restart
* After the system restarts, PuTTy will be installed

**Shares**
* Make sure the server has the right installations on it(file manager)
* make the file path easy