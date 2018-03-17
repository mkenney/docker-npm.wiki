A simple `docker run` solution for accessing private repositories via public key authentication that works for most use-cases.

```
$ docker run --rm -it \
    -v $(pwd):/src:rw \
    -v $HOME/.ssh:/home/dev/.ssh:ro \
    -v $HOME/.ssh:/root/.ssh:ro \
    mkenney/npm:node-8-alpine npm install
```
