A simple `docker-compose` dev build solution for specifying the `UID` and `GID` of the process. This may not work as expected in Docker for Mac.

```docker-compose
version: '3'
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
        command: ["npm", "install"]
        environment:
            - PUID=1001
            - GUID=1001
        volumes:
            - .:/src
```
