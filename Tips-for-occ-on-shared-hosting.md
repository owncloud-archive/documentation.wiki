Using owncloud console (occ) on shared hosting webspaces which provide only a shell in chroot environment.

## Actual behaviour

running: 
```php
user@server:~$ php foo/occ
```
gives an error similar to this:
```php
{"reqId":"PRdORwAloaLoaH5Jw3Gu","remoteAddr":"","app":"PHP","message":"mkdir(): No such file or directory at \foo\/apps\/updater\/lib\/helper.php#116","level":3,"time":"2016-01-05T09:39:10+00:00","method":"--","url":"--"}
{"reqId":"PRdORwAloaLoaH5Jw3Gu","remoteAddr":"","app":"PHP","message":"chmod(): No such file or directory at \foo\/lib\/private\/log\/owncloud.php#92","level":3,"time":"2016-01-05T09:39:10+00:00","method":"--","url":"--"}
An unhandled exception has been thrown:
exception 'Exception' with message 'Unable to create /var/www/clients/client123/web456/foo/data/updater_backup/' in foo/apps/updater/lib/helper.php:117
Stack trace:
#0 foo/apps/updater/appinfo/application.php(52): OCA\Updater\Helper::mkdir('/var/www/client...')
#1 foo/apps/updater/appinfo/app.php(15): OCA\Updater\AppInfo\Application->__construct()
#2 foo/lib/private/app.php(160): require_once('foo/apps/updat...')
#3 foo/lib/private/app.php(141): OC_App::requireAppFile('updater')
#4 foo/lib/private/app.php(118): OC_App::loadApp('updater')
#5 foo/lib/private/console/application.php(57): OC_App::loadApps()
#6 foo/console.php(68): OC\Console\Application->loadCommands(Object(Symfony\Component\Console\Output\ConsoleOutput))
#7 foo/occ(11): require_once('foo/console.ph...')
#8 {main}
```
because the php process is a subproces of your shell (chroot environment) and have other rights and uid, gid than the regular php process, startet by visiting OwnCloud over the webinterface.
The root directory of the chroot environment is for example located in:
```
/var/www/clients/client123/web456/
```
Your shell can see only "/" if you are in the root directory. Consequently occ is looking up in chonfig.php file where your data directory is located. It gets the absolut path, but occ is allready some directorys deeper and cant find the data directory. In contrast to this the php (running as apache or www was started by viewing oc over the webinterface,) can see and use the path from the config.php file, saved in the variable datadirectory
```
'datadirectory' => '/var/www/clients/client123/web456/foo/data',
```
and works as expected. 
## Possible solutions
At the moment, my work around is a little check, wether it is started from a shell or by the webinterface. So each process get the right path of ownclouds data directory.
```
 'datadirectory' => ((php_sapi_name() != 'cli') ? '/var/www/clients/client123/web456' : '') . '/foo/data',
```
You have to add this code and split the path into two parts. The first part of the path have to be the part, wich your shell can not see and explained above, without the ending slash. The second part is the rest, with the beginning slash. Both path parts together reveal a correct path.

Be aware after each update process of your ownclud instance (only core updates not apps) this change is gone and also comments you may have added in the config.php file. The former config.php file is in the same directory with a random name.
Enjoy the benefits of occ.