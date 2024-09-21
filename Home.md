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
      - </home/user/plex/family:/family
    restart: unless-stopped
```
## Create volume directories
```
mkdir -p </home/user/plex/database>
mkdir -p </home/user/plex/transcode/temp>
mkdir -p </home/user/plex/media>
mkdir -p </home/user/plex/family>
```
Update docker-compose.yml to match the directories.

## Fire up docker compose
```
cd </home/user>
sudo docker compose up -d
```
From your machine where you are remote accessing your ubuntu proxmox virtual machine
```
ssh username@ip_of_server -L 32400:ip_of_server:32400 -N
```

In the web browser, enter http://localhost:32400/web

## Mount a SMB Share
Map plex directories to a network drive or NAS.

Add to [global] section of /etc/samba/smb.conf
```
client min protocol = CORE
client max protocol = SMB3
```
```
mkdir /mnt/smb-share
mount -t cifs //<server-ip>/<share-path> /<mount-point> -o vers=1.0,user=<username>
Example: mount -t cifs //10.0.0.5/family /home/emmanuel/plex/family -o vers=1.0,user=emmanuel
```
To check the mount
```
mount -t cifs
```
Add samba user credentials.
```
nano /etc/samba/.smbcreds
```
Set username and password.
```
username=<smb-username>
password=<smb-password>
```
Save file and make it readable by root only.
```
chmod 400 /etc/samba/.smbcred
```
Auto-mount on boot by adding the following to /etc/fstab
```
//10.0.0.5/family /home/emmanuel/plex/family cifs credentials=/etc/samba/.smbcred,vers=1.0 0 0
```
Issue this command to check
```
mount -a
```
Restart the server.

Access plex - http://10.0.0.121:32400

## References:
* https://github.com/plexinc/pms-docker
* https://rsync.samba.org/
