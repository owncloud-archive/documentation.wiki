LDAP is complex; please share your ownCloud-related LDAP tips here.

This is an LDAP configuration problem; see the resolution in the issue.
[LDAP users can still log in after their access has been revoked #26108](https://github.com/owncloud/core/issues/26108)

You can put exceptions in searches:
```
(&(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=512)(!(userAccountControl:1.2.840.113556.1.4.803:=2))) - Disabled users shouldn't be displayed in list
 
(!(SAMAccountName=PRINT-*)) - Printers that have a user for any reason.
(!(SAMAccountName=*–EQP-*) - Equipment that the user name starts with Area-EQP-Number (Mark-EQP-001)

