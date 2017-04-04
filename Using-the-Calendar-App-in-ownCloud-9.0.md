The Calendar app is under heavy development in 9.0, so howtos go here.
# Installation

To install <https://github.com/owncloud/calendar> I think you need to visit https://apps.owncloud.com and download the right version into your OwnCloud Apps directory. Then visit your apps page inside of OwnCloud to enable it. 

# Usage
Some ad blocker plugins hide the “Share” button for calendars. If the “Share” button is missing, try disabling your ad blocker plugin or add a whitelist-entry for your OwnCloud instance.

On macSierra to setup a new CalDAV account in the Calendar app:    
>     Add Account ...    
>     Other CalDAV account    
>     in "Add a CalDAV Account":    
>          Account Type: Advanced    
>          User Name: whatever    
>          Password: thepassword    
>          Server Address: yourowncloudservername.local    
>          Server Path: /owncloud/remote.php/dav/principals/users/whatever/    
>          Port: 80    

The key is setting port to 80, otherwise Calendar will attempt the connection through port 8443.  Nothing is there, so Calendar returns "Unable to verify account name or password".
