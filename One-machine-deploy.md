## Run it on single machine

#### amd64 (normal PC)

```sh
# run on localhost:8080
docker run -d -p 8080:80 lukasplevac/clustfiles
```
#### arm64 (raspberry pi)

```sh
# run on localhost:8080
docker run -d -p 8080:80 lukasplevac/clustfiles:aarch64-latest
```