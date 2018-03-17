A simple `docker-compose` dev build solution for accessing private repositories via public key authentication that works for most use-cases. The important point is that the `~/.ssh` directory is mounted into both the `dev` and `root` user's home directories.

```docker-compose
version: '2'
services:
    httpd:
        container_name: "http"
        image: nginx
        volumes:
            - .:/var/www/html/
    npm:
        container_name: "http.npm"
        image: mkenney/npm:node-8-alpine
        stdin_open: true
        tty: true
        volumes:
            - .:/src

            # Used in linux environments with a local Docker daemon
            # running as root
            - ~/.ssh:/home/dev/.ssh:ro

            # Used in Docker for Mac (and I assume similar) environments
            - ~/.ssh:/root/.ssh:ro
        command: ["npm", "install"]
```
