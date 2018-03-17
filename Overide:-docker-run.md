A simple `docker run` solution that overrides the `run-as-user` script entirely.

```
$ docker run --rm -it \
    -v $(pwd):/src:rw \
    --entrypoint=npm \
    mkenney/npm:node-8-alpine install
````
