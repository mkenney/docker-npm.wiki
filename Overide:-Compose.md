A simple `docker-compose` dev build solution that overrides the `run-as-user` script entirely.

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
        entrypoint: npm
        command: ["install"]
        volumes:
            - .:/src
```
