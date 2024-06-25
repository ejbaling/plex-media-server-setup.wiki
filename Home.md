Welcome to the plex-media-server-setup wiki!

## Create VM in Proxmox
OS: ubuntu-24.04

## Install Docker
* https://docs.docker.com/engine/install/ubuntu/ - Install using the convenience script
* `docker compose version` - Check if Docker Compose is installed
### Execute the following scripts if not installed - https://docs.docker.com/compose/install/linux/
* `sudo apt-get update`
* `sudo apt-get install docker-compose-plugin`
### Update Docker Compose
* `sudo apt-get update`
* `sudo apt-get install docker-compose-plugin`
## Create docker-compose.yml file
* In </home/user> directory, create the file `touch docker-compose.yml`
* Change file permission `chmod 777 docker-compose.yml`
* Copy the following to the docker-compose.yml file
```
---
services:
  plex:
    image: plexinc/pms-docker
    container_name: plex
    network_mode: host
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - VERSION=docker
      - PLEX_CLAIM="<your-claim-code>"
    volumes:
      - </home/user/plex/database>:/config
      - </home/user/plex/transcode/temp>:/transcode
      - </home/user/plex/media>:/data
    restart: unless-stopped
```
## Create volume directories
```
mkdir -p </home/user/plex/database>
mkdir -p </home/user/plex/transcode/temp>
mkdir -p </home/user/plex/media>
```
Update docker-compose.yml to match the directories.

## Fire up docker compose
```
cd </home/user>
sudo docker compose up -d
ssh username@ip_of_server -L 32400:ip_of_server:32400 -N
```

In the web browser, enter http://10.0.0.121:32400/

## References:
* https://github.com/plexinc/pms-docker
* https://www.youtube.com/watch?v=vnawU44vWfU&ab_channel=FourthRiverJoint
* https://rsync.samba.org/
* https://www.reddit.com/r/PleX/comments/8tmleu/plex_cant_find_itself_cant_find_servers_docker/
