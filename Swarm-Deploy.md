**0. you need own NFS if you dont have it use this (only 3 commands)**

```sh
docker network create -d overlay --subnet=172.157.248.0/24 --attachable ClustFilesNFS
docker volume create clustfilesstorage

# for arm64 (raspberry pi)
docker run -d -v /lib/modules:/lib/modules:ro \
           -v clustfilesstorage:/nfs \
           --network ClustFilesNFS \
           --ip 172.157.248.2 \
           --restart=always \
           --privileged \
           lukasplevac/simplenfs:aarch64-latest

# for amd64 (normal pc)
docker run -d -v /lib/modules:/lib/modules:ro \
           -v clustfilesstorage:/nfs \
           --network ClustFilesNFS \
           --ip 172.157.248.2 \
           --restart=always \
           --privileged \
           lukasplevac/simplenfs
```
ip of your new NFS is `172.157.248.2` and patchForClustFilesOnServer is `/nfs`

**1. clone repo**
```sh
git clone https://github.com/Lukas0025/ClustFiles.git
cd ClustFiles/
```

**2. edit compose file `docker-compose.yml` for amd64 or `docker-compose.arm32v7` for arm64**
```
..(on end of file)..

volumes:
  clustfiles:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=%%yourNFSserverIP%%,hard,nolock,rw"
      device: ":%%patchForClustFilesOnServer%%"
```
change `%%patchForClustFilesOnServer%%` and `%%yourNFSserverIP%%` to real values
```
!! this is example
..(on end of file)..

volumes:
  clustfiles:
    driver: local
    driver_opts:
      type: nfs
      o: "addr=192.168.1.2,hard,nolock,rw"
      device: ":/nfs/clustfiles"
```
**3. deploy stack**
```sh
# for amd64 (bormal pc)
docker stack deploy -c docker-compose.yml ClustFiles
# for arm64 (raspberry pi)
docker stack deploy -c docker-compose.arm32v7 --resolve-image never ClustFiles
```

your clustfiles is on `http://yourMasterIp:4000`
