## Introduction

When setting up a new PC you can choose to install windows server and configure it to be the server role.
When creating a new forest, domain or an additional domain controller (DC) in an existing domain you can configure the DC by installing AD DS.
A domain controller stores object for only 1 domain but if a DC is set as **global catalog server** then it copies of all Active Directory objects in the forest. It stores a complete copy of all objects in the directory of your domain and a partial copy of all objects of all other forest domains. 

## What does this mean?

Having Global catalog (GC) allows users and applications to find objects in any domain of the current forest by searching for attributes included in GC. 
Important to note that the GC only has a partial (incomplete) set of attributes for each forest object in each domain (Partial Attribute Set, PAT). 
The GC receives data from all the domain directory partitions in the forest, they are copied using a standard AD replication service.
For each object that is not in the domain for which the global catalog server is authoritative as a domain controller, a limited set of attributes is stored in a partial replica of a corresponding domain. The partial replicas on a global catalog server are not writable — you cannot update an object in a partial replica on a global catalog server, but only on a domain controller that stores a full replica. 

## What is copied?
The set of attributes that are copied to the Global Catalog is defined in the [AD schema](https://theitbros.com/upgrading-active-directory-schema/).

## How to see what schema version? 

In powershell `(Get-ADObject (Get-ADRootDSE).schemaNamingContext -Property objectVersion).objectVersion`

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/8a8727c1-f6af-4c43-a052-bebb5b2533e5)

![image](https://github.com/protege987/Active-Directory-Domain-Services/assets/16273220/c8ad79d9-5d99-4667-97f5-808e921927ea)


source:

* https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc780036(v=ws.10)?redirectedfrom=MSDN
* https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/howto-troubleshoot-upn-changes
* https://www.varonis.com/blog/active-directory-forest
* https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/find-current-schema-version