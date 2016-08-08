### How can I create this container on my own system?

0. Install Docker

0. `cat Dockerfile-cipetpet | sudo docker build -rm --no-cache -t cipetpet -`

This sends the commands in `Docckerfile-cipetpet` to the docker build command.

The docker build command then create a new docker container called `cipetpet`. The `-rm --no-cache` arguments simply say don't cache any previous builds and don't keep intermediate containers.

This will take ages, since it downloads java8, among other things.

0. `sudo docker run -p 8912:8901 -d cipetpet`

This says run the docker container named cipetpet, forwarding host port 8912 to container port 8901 (where our scala app is listening), running it in the background, `-d`.

