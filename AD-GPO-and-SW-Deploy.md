**Creating an OU via powershell**
* Use the cmdlet, New-ADOrganizationalUnit. The format is New-ADOrganizationalUnit -Name "OU NAME" -Path "DC=domain,DC=local"

**Deleting an OU via powershell (and any issues)**
* To remove an OU via powershell you first must remove the accidental removal protection using the command get-ADOrganizationalUnit -Identity "OU= OU Name,DC=domain,DC=local" | set-ADOrganizationalUnit -ProtectedFromAccidentalDeletion $false

* Then use the command Remove-ADOrganiationalUnit -Identity "OU=OU NAME,DC=domain,DC=local" to delete the OU

**Moving Items to a new OU (via powershell or gui)**
*

**Searching the Event Log using Powershell**
*