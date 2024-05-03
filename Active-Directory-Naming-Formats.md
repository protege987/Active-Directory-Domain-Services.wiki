## Introduction

Looks (Lets) learn about active directory naming. 

## Computer names
### NetBIOS computer names

NetBIOS computer names can contain alphanumeric characters except for the extended characters that appear in the Disallowed characters list. 
Names can contain a period, but names can't start with a period.
Due to a DNS restriction computers that are members of AD domain can't have names that contain only numbers

### Name length

Has to be between 1 - 15 characters
The 16th character of a NetBIOS computer name is reserved for identifying the functionality that is installed on the registered network device.
There is a list of reserved names located here (https://learn.microsoft.com/en-US/troubleshoot/windows-server/active-directory/naming-conventions-for-computer-domain-site-ou#table-of-reserved-words)

Source : 

* http://support.microsoft.com/kb/909264
* https://blog.schertz.name/2012/08/understanding-active-directory-naming-formats/
* https://learn.microsoft.com/en-US/troubleshoot/windows-server/active-directory/cannot-add-user-object-differ-by-diacritic-mark-character
* https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-nbte/6f06fa0e-1dc4-4c41-accb-355aaf20546d
* https://learn.microsoft.com/en-US/troubleshoot/windows-server/active-directory/naming-conventions-for-computer-domain-site-ou#table-of-reserved-words