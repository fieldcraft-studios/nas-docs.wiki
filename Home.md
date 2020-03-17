_NAS box documentation_

* OwnCloud file hosting [`cloud.fieldcraftstudios.com`](http://cloud.fieldcraftstudios.com)
* ResourceSpace media library [`media.fieldcraftstudios.com`](http://media.fieldcraftstudios.com)

## On NAS restart

1. Login  
    * `ssh username@ipaddress`
2. Stop the QNAP Apache server 
    * `/etc/init.d/Qthttpd.sh stop`
3. Stop web apps  
    1. `cd /share/CACHEDEV2_DATA/Apps/nginx-proxy && docker-compose stop`
    2. `cd /share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/ && docker-compose stop` 
    3. `cd /share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/ && docker-compose stop`
4. Re-create nginx network
    * `docker network remove nginx-proxy && docker network create nginx-proxy`
5. Start web apps  
    1. `cd /share/CACHEDEV2_DATA/Apps/nginx-proxy && docker-compose start`
    2. `cd /share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/ && docker-compose start`
    3. `cd /share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/ && docker-compose start` 

### Known issues

On start, the internal nginx network IP addresses may be changed. If this happens, then:

1. To see if the addresses have changed, use QNAP app ‘Network & Virtual Switch’
2. Change web app IP addresses in **nginx** config<br>
`nano /share/CACHEDEV2_DATA/Apps/nginx-proxy/conf.d/default.conf` 
    * OwnCloud **line 64** 
    * ResourceSpace **line 86**
3. Change **ResourceSpace** MySQL database on **line 11** of<br>`nano /share/CACHEDEV2_DATA/Apps/resourcespace/volumes/include/config.php` 

Currently, nginx does not appear to be writing `default.conf` automatically when a new web app is created, and it will need configuring by hand.

## Upgrading

Upgrading requires modicum of systems knowledge!

### OwnCloud

1. Put OwnCloud in [maintenance mode](https://doc.owncloud.com/server/admin_manual/maintenance/manual_upgrade.html#enable-maintenance-mode) by  changing `'maintenance' ⇒ false` to `maintenance' ⇒ true` by running:<br>
`nano /share/CACHEDEV2_DATA/Apps/owncloud/volumes/files/config/config.php`
2. Update [version number](https://owncloud.org/download/#owncloud-server) in environment variables file<br>
`nano /share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/.env`
3. Find & copy `owncloud/server` CONTAINER ID with command<br>
`docker ps`
4. Take OwnCloud container down<br>
`cd /share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/ && docker-compose down`
5. Create and start new OwnCloud container<br>
`cd /share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/ && docker-compose up -d`
6. Take OwnCloud out of [maintenance mode](https://doc.owncloud.com/server/admin_manual/maintenance/manual_upgrade.html#enable-maintenance-mode)<br>
`nano /share/CACHEDEV2_DATA/Apps/owncloud/volumes/files/config/config.php`

### ResourceSpace

1. `cd /share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/ && docker-compose down`
2. `nano /share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/docker-compose.yml`
3.  Edit the end of line 4 to get the latest Docker image of ResourceSpace from [/creecros/resourcespace-docker](https://github.com/creecros/resourcespace-docker) eg `image: creecros/resourcespace-docker:v9.2`
4. `cd /share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/ && docker-compose up -d`
5. Check [configuration as above](https://github.com/fieldcraft-studios/nas-docs/wiki#known-issues), restart as necessary.

This is untested at the moment, proceed with caution & optimism.

## History

Two branded web apps are custom installed with [Docker](https://www.resourcespace.com) on the [QNAP <abbr title="Network Attached Storage">NAS</abbr>](https://www.qnap.com/en-uk/product/tvs-1282t3) box:

* [ownCloud](https://owncloud.org) file hosting app [`cloud.fieldcraftstudios.com`](http://cloud.fieldcraftstudios.com)
* [ResourceSpace](https://www.resourcespace.com) media library [`media.fieldcraftstudios.com`](http://media.fieldcraftstudios.com)

A [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) [nginx](https://www.nginx.com) webserver has also been installed to point the sub-domains to the correct port numbers. The port numbers have been manually opened on the BT router, which has to be accessed on the local network via [TeamViewer](https://www.teamviewer.com).

## Security

Passwords are stored in [`.env`](https://en.wikipedia.org/wiki/Environment_variable) files on the Fieldcraft Studios [QNAP Slack channel](https://app.slack.com/client/T4T4E1160/CJCKF5PA6/details/info), they are **not** stored on GitHub!:

* `.env ownCloud`
* `.env ResourceSpace` 
* `.env nginx-proxy`

Other security info is in the `ownCloud & ResourceSpace details` file.

## Access

![Screenshot of Network & Virtual Switch control panel on QNAP web interface](https://github.com/fieldcraft-studios/nas-docs/blob/master/qnap-nas-screenshot.jpg?raw=true)

* [`ssh`](https://en.wikipedia.org/wiki/Secure_Shell) from the terminal onto the NAS box
* Use the QNAP web interface, particularly `Network & Virtual Switch` and `Container Station`

## Location of files

The web apps and volumes are all stored in `/share/CACHEDEV2_DATA/Apps/`, which is regularly backed up.

### Docker configuration

Run docker commands from within these directories:

* `cloud.fieldcraftstudios.com/`
* `media.fieldcraftstudios.com/`
* `nginx-proxy/`

### Persistent volumes

Data uploaded and generated by the web apps is stored in these locations:

* `owncloud/`
* `resourcespace/`

## Known issues

These are three issues that need to be automated — fixing the IP addresses, configuring LetsEncrypt and creating a startup script that stops the QNAP Apache webserver.

It would be nice to create [bash aliases](https://www.digitalocean.com/community/tutorials/an-introduction-to-useful-bash-aliases-and-functions) to simplify the [above commands](https://gist.github.com/growdigital/84409317c8747b842f0829169e69f9aa).

1. On restarting the web apps, the IP addresses on the internal nginx network may change. This means the web app IP addresses on line 64 and line 86 of `nginx-proxy/conf.d/default.conf` and ResourceSpace database on line 11 of `resourcespace/volumes/include/config.php` may need to be changed (see beginning of document).
2. The [LetsEncrypt](https://letsencrypt.org) [SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security) certificate isn’t working yet, 404 error although the certificates are being generated.
3. The built-in QNAP Apache webserver needs to be stopped each time the NAS box is restarted, as it listens on port 80:
```
$ /etc/init.d/Qthttpd.sh stop
```