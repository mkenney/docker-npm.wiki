A simple `docker run` solution for specifying the `UID` and `GID` of the process. This may not work as expected in Docker for Mac.

The `/home/dev/.ssh` volume is used in linux environments with a local Docker daemon running as root.

The `/root/.ssh` volume is used in Docker for Mac (and I assume similar) environments.

```
$ docker run --rm -it \
    -v $(pwd):/src:rw \
    -e PUID=1001 \
    -e GUID=1001 \
    mkenney/npm:node-8-alpine npm install
````
