This is a custom ownCloud installation, which means you need to use the command line on the NAS box to administer the app.

## To stop ownCloud gracefully

1. `ssh` into the NAS box.
2. `cd` into this directory: `/share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/`
3. `docker-compose stop`

## To start ownCloud

1. `ssh` into the NAS box.
2. `cd` into this directory: `/share/CACHEDEV2_DATA/Apps/cloud.fieldcraftstudios.com/`
3. `docker-compose start -d` 

Use `docker-compose --help` to list the commands available. You _shouldn’t_ need to do much administration, only in emergencies!