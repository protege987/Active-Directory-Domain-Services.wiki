## History

It was common to have accidental deletion by users in Active Directory Domain Services (AD DS) and Active Directory Lightweight Directory Services (AD LDS).
Prior to Windows Server 2008 R2 you could recover the objects but there were some caveats.

## Caveats

In Server 2008 you could use Windows Server Backup feature and ntdsutil authoritative restore command to mark objects as authoritative to ensure that the restored data was replicated throughout the domain.

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/5b446005-c445-4ee9-85bc-eb5a7aeaa453)

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/4b097243-8d58-4d3e-9071-7b19d8f11188)

There was an issue with this method. The authoritative restore has to be done in Directory Services Restore Mode (DSRM) and during this 
process the DC has to be offline. Therefore, it was not able to service client requests.

## Tombstone Reanimation

In server 2003/2008 AD DS you could recover AD object through tombstone reanimation.
This was an issue as although the objects were recovered reanimated objects' link-valued attributes 
(for example, group memberships of user accounts) that were physically removed and non-link-valued attributes that were cleared are not recovered. 
The restored object is missing any attributes that were not saved in the tombstone.

Below are the attributes saved in tombstone

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/3fff7266-941a-4262-802a-3e8faf1d5773)

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/663e8cde-e19c-4010-868a-f7874f97a680)

After reanimation, the object has the same objectGUID and objectSid attributes it originally had. 
This means that external references to the object, for instance in ACLs, don't have to be reset as they do if you recreate a deleted object.

For example user's first name (Paper) the attribute is `givenName` would not be recovered as it is not saved by default in tombstone

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/93007f61-2a66-451c-93c4-776e638e5411)

It is possible to add additional attributes to the Tombstone but this requires making changes to the Schema through adsi edit.
Added a source about how to do this but would recommend backing up your AD database and only do this if you know what you're doing

## lifetime

The default tombstone lifetime is 60 days for forests initially built using Windows® 2000 and Windows Server 2003, and 180 days for forests that were initially built with Windows Server 2003 SP1. 
You can change the tombstone lifetime by setting the tombstoneLifetime attribute of the CN=Directory Service,CN=Windows NT, CN=Services,CN=Configuration, DC=<root domain> object.

On Server 2019 it is showing 180 days by default

adsiedit.msc > connect to >  Select a well known Naming Context > Configuration > OK

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/7022396b-357c-4132-a0fa-c284e9a8e037)

CN=Configuration > CN=Services > CN=Windows NT > CN=Directory Service > right click > properties

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/03b7bd1d-a173-49b3-86c9-0fb1626741a6)

`tombstoneLifetime`

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/09ac0d7f-6a2e-430c-b9b9-b81f4659a59f)


## AD Recycle bin

With basic understanding of tombstone reanimation we talk about AD recycle bin as this concept build on tombstone reanimation removing it's
limitations. 
All link-valued and non-link-valued attributes of the deleted Active Directory objects are preserved and the objects are restored in their entirety to the same consistent logical state that they were in immediately before deletion.

**For example** 
restored user accounts automatically regain all group memberships and corresponding access rights that they had immediately before deletion, within and across domains. Active Directory Recycle Bin works for both AD DS and AD LDS environments

Users can now visually locate a list of deleted objects and restore them to their original or desired locations.

## Requirements

* AD DS/AD LDS forest functional level needs 2008 R2 or higher. This also requires all DC in forest or server with AD LDS 
to be at least 2008 R2 or higher. 

* The process of enabling Active Directory Recycle Bin is irreversible. After you enable Active Directory Recycle Bin in your environment, you cannot disable it.

* GUI needs 2012 or later

## Active Directory Recycle Bin step-by-step

**Raise the forest functional level**

**GUI way**

Open server manager > Tools > Active Directory Administrative center

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/171c0f96-f1ca-45d0-b4ef-827ddc5a5273)

In the new window you can click > domain 
You can right in the middle " Raise the forest functional level..." or
on the right side pane click " Raise the forest functional level..."

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/a5b4b508-0393-4cc7-8d75-29b69e7d86b0)

I'm currently on forest level Server 2016

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/7b92b42e-c81f-4fb5-bd6e-f7ee5961748d)

**Powershell command**

Does the same as above 

`Set-ADForestMode -Identity "domain" -ForestMode Windows2016Forest`

Can using the following commands for more information

To see the examples, type: "get-help Set-ADForestMode -examples"
For more information, type: "get-help Set-ADForestMode -detailed"
For technical information, type: "get-help Set-ADForestMode -full"

## Enable Recycle Bin

**GUI way**

Open server manager > Tools > Active Directory Administrative center

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/171c0f96-f1ca-45d0-b4ef-827ddc5a5273)

You can right in the middle " Enable Recycle bin..." or
on the right side pane click " Enable Recycle bin..."

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/71b28e5a-1ea9-49f1-ae92-ee5425a2f9a6)

Remember this change cannot be undone!

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/bddcb6f6-4160-4522-b220-901a50499aa7)

Afterwards you can refresh the window

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/d5eeb569-e8fc-4891-9f5c-48106c25e67d)


**Powershell version**

If you encounter an error, you can try moving both the schema master and the domain naming master roles to the same domain controller in the root domain. Then run the cmdlet from that domain controller.

`Enable-ADOptionalFeature -Identity 'CN=Recycle Bin Feature,CN=Optional Features,CN=Directory Service,CN=Windows NT,CN=Services,CN=Configuration,DC=contoso,DC=com' -Scope ForestOrConfigurationSet -Target 'contoso.com'`

## Test

Create users, group and OU using GUI or powershell.

`1..2 | ForEach-Object {New-ADUser -SamAccountName test$_ -Name "test$_" -Path "DC=fabrikam,DC=com" -AccountPassword (ConvertTo-SecureString -AsPlainText "p@ssword1" -Force) -Enabled $true}`
`New-ADGroup -Name "group1" -SamAccountName group1 -GroupCategory Security -GroupScope Global -DisplayName "group1"`
`New-ADOrganizationalUnit -Name OU1 -Path "DC=fabrikam,DC=com"`

Here we have the test ou, user and a group

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/fa9deece-448d-436b-a769-343f03af429d)


**Restoring objects**

In dsac GUI select the domain and on the right you will see the deleted containers which holds what we removed

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/00d18b1f-d25f-453c-9d79-5542ab35beea)

Here we can see information regarding the deleted objects 

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/bd7c2785-742c-4237-8057-9a5efe373b87)

If we right click on an object we have the choice to restore to the previous location with `Restore` option
we also have a `locate parent` to see where it came from

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/d1a29c7d-9aa1-47d2-932f-3523e640f1a5)

Before restore

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/7b81bb0a-1d38-413f-b4dd-89e4d83dcf14)

after restore with a refresh (F5)

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/ab5d12ab-8358-4c68-b28b-78babad039fb)

Let's restore 2 objects to a different location

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/7d3ca4ab-4c1a-47e1-af01-7d26f9ead674)

Restored

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/be5bf35f-b045-41aa-b334-2edca1117f8c)

**Powershell option**

Restore to original location

`Get-ADObject -Filter 'Name -Like "*test*"' -IncludeDeletedObjects | Restore-ADObject`

Restore to new location

`Get-ADObject -Filter 'Name -Like "*test*"' -IncludeDeletedObjects | Restore-ADObject -TargetPath "OU=OU1,DC=contoso,DC=com"`

Sources:

* https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/introduction-to-active-directory-administrative-center-enhancements--level-100-
* https://petri.com/active-directory-recycle-bin/
* https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc732211(v=ws.11)
* https://learn.microsoft.com/en-us/previous-versions/technet-magazine/cc137800(v=msdn.10)
* https://4sysops.com/archives/how-to-save-additional-active-directory-attributes-and-the-password-in-tombstone-objects/
* https://learn.microsoft.com/en-us/powershell/module/activedirectory/set-adforestmode?view=windowsserver2022-ps
* https://www.dell.com/support/kbdoc/en-us/000213101/how-to-modify-the-tombstone-lifetime-of-an-active-directory-forest#:~:text=In%20the%20center%20pane%2C%20right,the%20tombstone%20lifetime%20in%20days.