This is a custom ResourceSpace installation, which means you need to use the command line on the NAS box to administer the app.

## To stop ResourceSpace gracefully

1. `ssh` into the NAS box.
2. `cd` into this directory: `/share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/`
3. `docker-compose stop`

## To start ResourceSpace

1. `ssh` into the NAS box.
2. `cd` into this directory: `/share/CACHEDEV2_DATA/Apps/media.fieldcraftstudios.com/`
3. `docker-compose start -d` 

Use `docker-compose --help` to list the commands available. You _shouldn’t_ need to do much administration, only in emergencies!

## ResourceSpace links

* [ResourceSpace.com](https://www.resourcespace.com) [resources](https://www.resourcespace.com/resources)
* [Google Groups](https://groups.google.com/forum/#!categories/resourcespace) (the closest they come to a forum)
* [Google Groups]() (the closest they have to a forum)