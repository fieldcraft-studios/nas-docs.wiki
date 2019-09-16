# NAS box documentation

Two branded web apps are installed with [Docker]() on the [QNAP <abbr title="Network Attached Storage">NAS</abbr>](https://www.qnap.com/en-uk/product/tvs-1282t3) box:

* [ownCloud](https://owncloud.org) file hosting app [`cloud.fieldcraftstudios.com`](http://cloud.fieldcraftstudios.com)
* [ResourceSpace]() media library [`media.fieldcraftstudios.com`](http://media.fieldcraftstudios.com)

Stop Apache Qthttpd.sh service:  
`$ /etc/init.d/Qthttpd.sh stop`