There are several different approaches available to running the Windows Network Drive listener as a service.

## 1. As a cron job

1: Create a wnd-listen.sh script, adjusting the path to your ownCloud installation:

```#!/bin/bash 
until php -f /var/www/owncloud/occ wnd:listen $@; do
   echo "occ wnd:listen crashed with exit code $?.  Respawning.." >&2
   sleep 1
done
```

2: Make it executable: chmod +x wnd-listen.sh
   And make sure it is owned by your HTTP user

3: Test it in debug mode with ./wnd-listen.sh host share user -vvv
   It will ask you for the password on every restart

4: For production add the password as a parameter or hardcode it in the script

5: Add a line to crontab to execute this script on boot, eg:

  ```
  @reboot www-data /usr/local/bin/wnd-listen.sh 10.0.0.100 Users sysOwnCloud password
  ```

## 2. Example using Systemd from central.owncloud.org

This is adaptable to any Systemd distro by modifying paths to match your installation.

[WND Listener Configuration] (https://central.owncloud.org/t/wnd-listener-configuration/3114)
