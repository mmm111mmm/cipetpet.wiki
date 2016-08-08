### How can I create this container on my own system?

0. Install Docker

0. `cat Dockerfile-cipetpet | docker build -rm --no-cache -t cipetpet -`

This sends the commands in `Docckerfile-cipetpet` to the docker build command.

The docker build command then create a new docker container called `cipetpet`. The `-rm --no-cache` arguments simply say don't cache any previous builds and don't keep intermediate containers.

This will take ages, since it downloads java8, among other things.