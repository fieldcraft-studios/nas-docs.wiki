* A static IP address has been allocated via the BT router to the NAS box.
* Ports have been opened manually on the BT router to allow traffic through to the web apps.
* ownCloud is on port 7117 and ResourceSpace on port 2020. 
* An nginx web server has been set up as a reverse proxy, using these instructions:  
[Host multiple websites with HTTPS on a single server](https://medium.com/@francoisromain/host-multiple-websites-with-https-inside-docker-containers-on-a-single-server-18467484ab95).

Please note, both the [ownCloud](https://github.com/fieldcraft-studios/owncloud-docker/blob/master/docker-compose.yml#L25) and [ResourceSpace](https://github.com/fieldcraft-studios/resourcespace-docker/blob/master/docker-compose.yml#L14) `docker-compose` files are edited, so as to operate on the nginx network and pass environment details.