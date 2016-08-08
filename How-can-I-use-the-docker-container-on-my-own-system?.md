### How can I create this container on my own system?

1. Install Docker

2. `cat Dockerfile-cipetpet | sudo docker build -rm --no-cache -t cipetpet -`

This sends the commands in `Docckerfile-cipetpet` to the docker build command.

The docker build command then create a new docker container called `cipetpet`. The `-rm --no-cache` arguments simply say don't cache any previous builds and don't keep intermediate containers.

This will take ages, since it downloads java8, among other things.

3. `sudo docker run -p 8912:8901 -d cipetpet`

This says run the docker container named cipetpet, forwarding host port 8912 to container port 8901 (where our scala app is listening), running it in the background, `-d`.

4. `curl localhost:8912`

This should talk to the container.

### Potential problems

1. If you're already running the cipetpet container, you won't be able to bind to the 8912 port (it will already be bound).

`docker ps`

This will list all the running docker container. In my case:

```
CONTAINER ID        IMAGE               COMMAND                CREATED              STATUS              PORTS                    NAMES
78c4cb08b0d0        cipetpet:latest     "\"/bin/sh -c '/bin/   About a minute ago   Up About a minute   0.0.0.0:8912->8901/tcp   desperate_archimedes 
```

You can stop one by running `docker stop desperate_archimedes`. Or stop then by `docker ps -q | xargs docker stop`.