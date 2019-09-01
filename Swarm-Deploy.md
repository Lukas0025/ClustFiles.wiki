**0. you need own NFS if you dont have it use this (only 2 commands) <= not working now sorry :( GOTO STEP 1**

_Warning: only on network with restricted access it dont have password.
otherwise use https://github.com/ehough/docker-nfs-server or set up nfs on node_
```sh
docker volume create clustfilesstorage

# for arm64 (raspberry pi)
docker run -d -v /lib/modules:/lib/modules:ro \
           -v clustfilesstorage:/nfs \
           --network ClustFilesNFS \
           -p 2049:2049 \
           --restart=always \
           --privileged \
           lukasplevac/simplenfs:aarch64-latest

# for amd64 (normal pc)
docker run -d -v /lib/modules:/lib/modules:ro \
           -v clustfilesstorage:/nfs \
           --network ClustFilesNFS \
           -p 2049:2049 \
           --restart=always \
           --privileged \
           lukasplevac/simplenfs
```
ip of your new NFS is `your node ip` and patchForClustFilesOnServer is `/nfs`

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
