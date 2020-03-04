* A static IP address has been allocated via the BT router to the NAS box.
* Ports have been opened manually on the BT router to allow traffic through to the web apps.
* ownCloud is on port 7117 and ResourceSpace on port 2020. 
* An nginx web server has been set up as a reverse proxy, using these instructions:  
[Host multiple websites with HTTPS on a single server](https://medium.com/@francoisromain/host-multiple-websites-with-https-inside-docker-containers-on-a-single-server-18467484ab95)

Please note, both the [ownCloud](https://github.com/fieldcraft-studios/owncloud-docker/blob/master/docker-compose.yml#L25) and [ResourceSpace](https://github.com/fieldcraft-studios/resourcespace-docker/blob/master/docker-compose.yml#L14) `docker-compose` files are edited, so as to operate on the nginx network and pass environment details.

## Known issue

On setup, the automatically generated config file `nginx-proxy/conf.d/default.conf` has to be edited:

### Owncloud

* line 64 - IP address changed to `172.29.4.4:8080;` (see QNAP Network & Virtual Switch for correct IP address)  
* line 72 - for `proxy_pass` use container name & port rather than url, ie `http://cloudfieldcraftstudioscom_owncloud_1:8080`

### ResourceSpace

* line 87 - changed to server `172.29.4.6:80;` (see QNAP Network & Virtual Switch for correct IP address)  
* line 95 - for `proxy_pass` use container name & port rather than url, ie `http://mediafieldcraftstudioscom_resourcespace_1:80`

**Note:** I’m not convinced of the effectiveness of changing the `proxy_pass` value. Better to try clearing the browser cache once nginx server has been restarted. Jake March 2020