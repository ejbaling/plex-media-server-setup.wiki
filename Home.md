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
* From you home directory, execute `mkdir compose` and create the file `touch docker-compose.yml`
* Copy the plex docker-compose configuration from https://hub.docker.com/r/linuxserver/plex
```
---
services:
  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    network_mode: host
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Etc/UTC
      - VERSION=docker
      - PLEX_CLAIM= #optional
    volumes:
      - /path/to/library:/config
      - /path/to/tvseries:/tv
      - /path/to/movies:/movies
    restart: unless-stopped
```
## Create volume directories
```
mkdir -p plex/tvseries
mkdir -p plex/movies
mkdir -p plex/library
```
Update docker-compose.yml to match the directories.

## Fire up docker compose
```
cd /home/compose
sudo docker compose up -d
```

In the web browser, enter http://10.0.0.121:32400/

## References:
* https://www.youtube.com/watch?v=vnawU44vWfU&ab_channel=FourthRiverJoint
* https://rsync.samba.org/
* https://www.reddit.com/r/PleX/comments/8tmleu/plex_cant_find_itself_cant_find_servers_docker/
