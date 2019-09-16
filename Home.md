# NAS box documentation

Two branded web apps are custom installed with [Docker](https://www.resourcespace.com) on the [QNAP <abbr title="Network Attached Storage">NAS</abbr>](https://www.qnap.com/en-uk/product/tvs-1282t3) box:

* [ownCloud](https://owncloud.org) file hosting app [`cloud.fieldcraftstudios.com`](http://cloud.fieldcraftstudios.com)
* [ResourceSpace](https://www.resourcespace.com) media library [`media.fieldcraftstudios.com`](http://media.fieldcraftstudios.com)

A [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) [nginx](https://www.nginx.com) webserver has also been installed to point the sub-domains to the correct port numbers. The port numbers have been manually opened on the BT router, which has to be accessed on the local network via [TeamViewer](https://www.teamviewer.com).

## Security

Passwords are stored in `[.env](https://en.wikipedia.org/wiki/Environment_variable)` files on the Fieldcraft Studios [QNAP Slack channel](https://app.slack.com/client/T4T4E1160/CJCKF5PA6/details/info):

* `.env ownCloud`
* `.env ResourceSpace` 
* `.env nginx-proxy`. They are **not** stored on GitHub!

Other security info is in the `ownCloud & ResourceSpace details` file.

## Access

![Screenshot of Network & Virtual Switch control panel on QNAP web interface](https://res.cloudinary.com/growdigital/image/upload/w_800,q_70/v1568636126/qnap-190916.jpg)

* [`ssh`](https://en.wikipedia.org/wiki/Secure_Shell) from the terminal onto the NAS box
* Use the QNAP web interface, particularly `Network & Virtual Switch` and `Container Station`

## Location of files

The web apps and volumes are all stored in `/share/CACHEDEV2_DATA/Apps/`, which is regularly backed up.

### Docker configuration

* `cloud.fieldcraftstudios.com/`
* `media.fieldcraftstudios.com/`
* `nginx-proxy`

### Persistent volumes

* `owncloud/`
* `resourcespace/`

## Known issues

* The [LetsEncrypt](https://letsencrypt.org) [SSL](https://en.wikipedia.org/wiki/Transport_Layer_Security) certificate isn’t working yet, 404 error although the certificates are being generated.
* The built-in QNAP Apache webserver needs to be stopped each time the NAS box is restarted, as it listens on port 80: `$ /etc/init.d/Qthttpd.sh stop`. 
* When the web apps are restarted with `docker-compose`, 