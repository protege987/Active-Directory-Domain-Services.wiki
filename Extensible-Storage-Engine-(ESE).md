## Introduction:

Extensible Storage Engine (ESE) something I came across while reading about naming convention in AD and came across this section:

Special issues for OUs
When the OU at the domain root level has the same name as a future child domain, you might experience database problems. Consider a scenario in which you delete an OU named marketing to create a child domain that has the same name. For example, marketing.contoso.com (leftmost label of the child domain FQDN name has the same name).

You delete the OU. During the tombstone lifetime of the deleted OU, you create a child domain that has the same name. Then, you delete the child domain, and then create it a second time. In this scenario, a duplicate record name in the **ESE database** causes a phantom-phantom name collision when the child domain is re-created. This problem prevents the Active Directory Configuration container from replicating.

## What is Extensible Storage Engine (ESE)?

Extensible Storage Engine (ESE) has a mechanism called the version store. For most people this stock store version configuration will be fine but there is always the small % out there with exceptionally large and/or busy Active Directory deployments, (or for those who make “interesting” administrative choices,) the monitoring and tuning of the version store can become a very important topic. Such as the special issues section.

Sources: 

* https://learn.microsoft.com/en-us/archive/blogs/askds/the-version-store-called-and-theyre-all-out-of-buckets
* https://learn.microsoft.com/en-US/troubleshoot/windows-server/active-directory/naming-conventions-for-computer-domain-site-ou
* https://techcommunity.microsoft.com/t5/ask-the-directory-services-team/deep-dive-active-directory-ese-version-store-changes-in-server/ba-p/400510
* https://learn.microsoft.com/en-us/windows/win32/extensible-storage-engine/about-extensible-storage-engine