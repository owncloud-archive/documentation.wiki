There are many different places to configure for large file uploads. These two options may help if you are seeing "Connection timeout" errors in your desktop client.

Try setting timeout=3600 in the section [General] in your owncloud.cfg

Try increasing memory_limit in /var/www/owncloud/.htaccess from 512M to 900M

See https://forum.owncloud.org/viewtopic.php?f=14&t=28880 and https://github.com/owncloud/core/issues/12097 for more discussion, and the client troubleshooting section https://doc.owncloud.org/desktop/1.8/troubleshooting.html