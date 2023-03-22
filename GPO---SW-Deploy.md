Creating an OU via PowerShell:
To create a new Organizational Unit (OU) in Active Directory using PowerShell, follow these steps:

sql

New-ADOrganizationalUnit -Name "NewOU" -Path "OU=ParentOU,DC=contoso,DC=com"
This command will create a new OU called "NewOU" under the parent OU called "ParentOU" in the contoso.com domain. You can customize the OU name and path as per your requirements.

Deleting an OU via PowerShell:
To delete an Organizational Unit (OU) in Active Directory using PowerShell, follow these steps:

sql

Remove-ADOrganizationalUnit -Identity "OU=NewOU,DC=contoso,DC=com" -Recursive
This command will delete the OU called "NewOU" in the contoso.com domain. The -Recursive parameter is used to delete all child objects within the OU as well.

Note: Be cautious while using this command as it will delete all the objects within the specified OU and its child OUs.

Moving Items to a new OU (via PowerShell or GUI):
To move objects from one OU to another OU in Active Directory using PowerShell, follow these steps:

sql

Move-ADObject -Identity "CN=UserName,OU=OldOU,DC=contoso,DC=com" -TargetPath "OU=NewOU,DC=contoso,DC=com"
This command will move the user called "UserName" from the old OU called "OldOU" to the new OU called "NewOU" in the contoso.com domain. You can customize the object name, old OU, and new OU as per your requirements.

Alternatively, you can also use the GUI to move objects from one OU to another by following these steps:

Open Active Directory Users and Computers.
Select the object you want to move.
Right-click on the object and select Move.
Choose the target OU where you want to move the object and click OK.
Searching the Event Log using PowerShell:
To search the Event Log using PowerShell, follow these steps:

sql

Get-EventLog -LogName Application -After (Get-Date).AddDays(-7) -Message "*Error*"
This command will search the Application log for any events with the word "Error" in the message that occurred within the last 7 days. You can customize the log name, time range, and message as per your requirements.

Alternatively, you can also use the Get-WinEvent cmdlet to search the Event Log using PowerShell.