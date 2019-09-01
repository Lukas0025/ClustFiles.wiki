## Simple deploy

only clone repo
```sh
git clone https://github.com/Lukas0025/ClustFiles.git
cd ClustFiles/
```
and deploy
```sh
# for amd64 (bormal pc)
docker stack deploy -c simple-docker-compose.yml ClustFiles
# for arm64 (raspberry pi)
docker stack deploy -c simple-docker-compose.arm32v7 --resolve-image never ClustFiles
```

## Advanced deploy (own NFS server)

1. clone repo
```sh
git clone https://github.com/Lukas0025/ClustFiles.git
cd ClustFiles/
```

2. edit compose file `docker-compose.yml` for amd64 or `docker-compose.arm32v7` for arm64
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
3. deploy stack
```sh
# for amd64 (bormal pc)
docker stack deploy -c docker-compose.yml ClustFiles
# for arm64 (raspberry pi)
docker stack deploy -c docker-compose.arm32v7 --resolve-image never ClustFiles
```
