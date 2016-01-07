Mount didn't work when I followed the instructions from , but failed with "302 Found". This seems to be a redirect from http to https, that davfs cannot follow.

Solution:

`mount -t davfs https://example.org/remote.php/webdav/ /home/christof/testdav`

(while
`mount -t davfs https://example.org/remote.php/webdav/ /home/christof/testdav`
gave the error "302 Found")

So, I think, instead of writing the following line to fstab:
`example.org/owncloud/remote.php/webdav /home/<username>/owncloud davfs user,rw,auto 0 0`
following line could work:

`https://example.org/owncloud/remote.php/webdav /home/<username>/owncloud davfs user,rw,auto 0 0`
(not yet tested)

