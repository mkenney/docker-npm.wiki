A simple `docker run` solution for accessing private repositories that works for most use-cases.

```
$ docker run --rm -it \
    -v $(pwd):/src:rw \
    -v $HOME/.ssh:/home/dev/.ssh:ro \
    -v $HOME/.ssh:/root/.ssh:ro \
    mkenney/npm npm install
```
