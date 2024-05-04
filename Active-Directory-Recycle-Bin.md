## History

It was common to have accidental deletion by users in Active Directory Domain Services (AD DS) and Active Directory Lightweight Directory Services (AD LDS).
Prior to Windows Server 2008 R2 you could recover the objects but there were some caveats.

## Caveats

In Server 2008 you could use Windows Server Backup feature and ntdsutil authoritative restore command to mark objects as authoritative to ensure that the restored data was replicated throughout the domain.

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/5b446005-c445-4ee9-85bc-eb5a7aeaa453)

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/4b097243-8d58-4d3e-9071-7b19d8f11188)

There was an issue with this method. The authoritative restore has to be done in Directory Services Restore Mode (DSRM) and during this 
process the DC has to be offline. Therefore, it was not able to service client requests.

In server 2003/2008 AD DS you could recover AD object through tombstone reanimation.
This was an issue as although the objects were recovered reanimated objects' link-valued attributes 
(for example, group memberships of user accounts) that were physically removed and non-link-valued attributes that were cleared are not recovered. 
The restored object is missing any attributes that were not saved in the tombstone.

Below are the attributes saved in tombstone

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/3fff7266-941a-4262-802a-3e8faf1d5773)

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/663e8cde-e19c-4010-868a-f7874f97a680)

After reanimation, the object has the same objectGUID and objectSid attributes it originally had. 
This means that external references to the object, for instance in ACLs, don't have to be reset as they do if you recreate a deleted object.

Sources:

* https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/adac/introduction-to-active-directory-administrative-center-enhancements--level-100-
* https://petri.com/active-directory-recycle-bin/
* https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2012-r2-and-2012/cc732211(v=ws.11)
* https://learn.microsoft.com/en-us/previous-versions/technet-magazine/cc137800(v=msdn.10)