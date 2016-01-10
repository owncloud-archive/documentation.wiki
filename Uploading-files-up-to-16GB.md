_Thank you to @shoeper for writing this._

Files bigger than 4 GB should work in php 5.6 (I'll give it a try). It's just confusing why they talk about more than 2 GiB when 4 GiB minus some bytes files do already work in php 5.4.

***This documents how one can enable big file uploads. When not else mentioned it is for files up to - exactly - 16 GiB.***

### Server configuration
This is my setup, with which I've tested documented stuff.
* **Operating system:** Debian (Wheezy) 3.2.65-1+deb7u1 x86_64
* **Web server:** Nginx 1.2.1
* **Database:** mysql  Ver 14.14 Distrib 5.5.41, for debian-linux-gnu (x86_64) using readline 6.2
* **PHP version:** 5.6.5-1~dotdeb.1 (php-fpm)
* **ownCloud version:** ownCloud 8.0 (stable)
* **Are you using encryption:** no
* **Server location:** Home with GBit connection on local network

### Client configuration
* **Operating system:** Windows 8.1
* **Works with:** Chrome (tested with version 40.0.2214.111 m), Firefox (tested with version 35.0.1)
* **Does NOT work with:** Internet Explorer

### Upgrading PHP to version 5.6
The easiest way (maybe not the best) to install php 5.6 on debian wheezy (I found out) is adding a third party repository from dotdeb.org.

**This can be done by running**
```
echo "deb http://packages.dotdeb.org wheezy-php56 all" >> /etc/apt/sources.list.d/dotdeb.list
echo "deb-src http://packages.dotdeb.org wheezy-php56 all" >> /etc/apt/sources.list.d/dotdeb.list
```

**Next we add the key**
`wget http://www.dotdeb.org/dotdeb.gpg -O- | apt-key add -`

**And finally we update apt sources and upgrade php by running**
```
apt-get update
apt-get full-upgrade (or apt-get dist-upgrade)
```
**Hint:**
* apt-get upgrade won't work in this case - or at least requires additional parameters.

### Configuring nginx
* Change `client_max_body_size 16G;` to `client_max_body_size 16400M;` (16MiB more than 16 GiB - totaly 16 * 1025MiB). We have to do this to allow uploads up to exactly 16 GiB because some headers are also send with the upload request counting on the `client_max_body_size`.
* Add `fastcgi_read_timeout 600;` to nginx' php location block. Default value is `fastcgi_read_timeout 60s;` [1] which may not be enough when ownCloud needs much time to move the file.
* Point `client_body_temp_path` [5] to some place where you have enough space for the uploaded data. I'd recommend using same partition as for php tmp - not sure if this can't get optimized.
Note that there probably will be a redundant copy of the uploaded data from the `client_body_temp_path` to the [`upload_tmp_dir`](https://secure.php.net/manual/en/ini.core.php#ini.upload-tmp-dir); it doubles the required space to process upload request and requires some additional time.
* You may also want to tweak your `client_body_buffer_size` [6]. For example to `1048576k` to keep a body with up to 1G in RAM.

### Configuring PHP
**Relevant information from my php.ini** (hopefully I got everything)
```
; should be bit bigger than upload_max_filesize 16400M = 16G + 16M = 16 * 1025 MB
post_max_size = 16400M

; cannot be bigger than post_max_size
upload_max_filesize = 16G

; on online servers this could require bigger values (my server is at home)
max_input_time = 3600

; from ownCloud documentation - not sure if is required
output_buffering = Off

; not sure if it is required [3] but it seems like ownCloud needs time to move the file to it's 
; final place after upload and that can take quite some time for big files
max_execution_time = 1800

; you may also want to point this to a folder having enough space for big files being uploaded
upload_tmp_dir = /your/cache/folder
```

**Hints:**
* High `memory_limit` is not required because the file will be directly streamed to disk [3].
* Make sure you've disabled (default value [2]) `request_terminate_timeout` in `/etc/php5/fpm/pool.d/www.conf`or set it to an appropriate value.
* Set `always_populate_raw_post_data = -1` (ownCloud will show you that on webpage and won't do anything as long as it is not `-1`. But also don't forget to also set in php.ini for php-cli if you run the ownCloud cron via php-cli. You can find the configuration at `/etc/php5/cli/php.ini`.
* When you want allow your users to upload big files don't forget to calculate values carefully because many people have a very slow upload speed (I for example have max 128 KiB - uploading 1 GB takes more than 2 hours). Also take in account the following quotation:

> It's not advisable to actually use this feature for normal file uploads that are made by users. There is not resume support, and file uploads may stall when the network has problems.
> - Christian Weiske [3]

As also being stated on Christian Weiske's website one could use a library to support chuncked file uploads via webinterface. This would IMHO be a great feature for ownCloud. But I'm not sure if there is a good library available which also has a good licence.

### Problems
* File uploads via webinterface can currently not being resumed
* I could think of easier DOS attacks
* Chrome's upload speed seems to be limited at 15 MiB/s - would be nice if anyone could test this, too
* Firefox's upload speed seems to be limited at 15 MiB/s - would be nice if anyone could test this, too
* Internet Explorer is not supported so far - I'm not sure if it is a 32/64 bit problem or a javascript problem, when trying to upload files bigger than 4 GiB (bit less) IE throws an error in the console. Uploads up to almost 4 GiB are working perfectly here. I get constantly 40MiB and not only 15 as in Chrome & Firefox
    * That's the error, see also my previous response.
      * SCRIPT534: Arithmetisches Ergebnis übersteigt 32 Bits.
      * Datei: jquery.fileupload.js, Zeile: 450, Spalte: 33
* Nginx caches the whole request body on disk. Because of that the file is first saved to disk. Then loaded and send to PHP. PHP saves it into its' temp upload directory and from there it is moved to the correct ownCloud folder. That takes quite some time. Afaik increasing the  max upload value to more than 16GB should be possible but I wouldn't recommend this because it takes too much time to process the file on the server after it has been uploaded.
    * Check [4] to see if there is a fix available for this.

#### History
1. First about 10GiB upload succeded (but ownCloud reported there wouldn't be enough space - that's another issue and not the case - but the upload worked) - will fix that via symlinking some other folder to cache and give 16GiB a try - half of the 16G file uploaded and so far no problems.
2. 8.7 GiB upload was successful though OC reported `Gateway timeout` (file is at the right place having the right size)
3. With 16 GiB file I get `Error while writing to disk` (`Fehler beim Schreiben auf die Festplatte`) - trying to fix this by setting `upload_tmp_dir`.
4. Still `Error while writing to disk` (`Fehler beim Schreiben auf die Festplatte`), seems like php did not honor `upload_tmp_dir`
5. 16 GiB upload took about 40 minutes - now error was not enough space (is wrong - but is caused by usage of symlinks).
6. It seems like nginx first saves things somewhere else on disk. And moves it to php tmp dir afterwards and oc moves it from there to users folder.
7. Just found out when real `client_body_buffer_size` is bigger than nginx `client_body_buffer_size` then nginx caches the body at this path `client_body_temp_path`
8. First 16 GiB file upload success - took ~35 minutes. About 20-25 minutes upload and 10-15 minutes file handling on server side.
9. Downloading big file via Internet Explorer with 40MiB/s (Chrome and FF seem to be limited at 15MiB/s - don't know why so far)
10. Checksum of 16GiB uploaded and downloaded file matches. So everythink works like it should.

### References
* [1] http://nginx.org/en/docs/http/ngx_http_fastcgi_module.html#fastcgi_read_timeout
* [2] http://php.net/manual/de/install.fpm.configuration.php search for `request_terminate_timeout`
* [3] http://cweiske.de/tagebuch/php-large-file-uploads.htm
* [4] 
  * http://trac.nginx.org/nginx/ticket/251
  * http://forum.nginx.org/read.php?2,256378,256379#msg-256379
* [5] http://nginx.org/en/docs/http/ngx_http_core_module.html#client_body_temp_path
* [6] http://nginx.org/en/docs/http/ngx_http_core_module.html#client_body_buffer_size

#### Hope I could help one with this. If you find any mistake or want to add information, please just leave a comment.