**Creating an OU via powershell**
* Use the cmdlet, New-ADOrganizationalUnit. The format is New-ADOrganizationalUnit -Name "OU NAME" -Path "DC=domain,DC=local"

**Deleting an OU via powershell**
* To remove an OU via powershell you first must remove the accidental removal protection using the command get-ADOrganizationalUnit -Identity "OU= OU Name,DC=domain,DC=local" | set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false

* Then use the command Remove-ADOrganiationalUnit -Identity "OU=OU NAME,DC=domain,DC=local" to delete the OU

**Moving Items to a new OU (via powershell or gui)**
* To move a user to a new OU in PowerShell, use the command Get-ADUser -Identity USER | Move-ADObject -TargetPath "OU=Destination OU,DC=domain,DC=local"
* To move a computer to a new OU in Powershell, use the command, Get-ADComputer -Identity COMPUTERNAME | Move-ADObject -TargetPatch "OU=Destination OU,DC=domain,DC=local"

**Searching the Event Log using Powershell**
*