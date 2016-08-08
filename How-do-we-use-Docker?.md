### How do we use Docker?

We create a container that has everything we need, i.e. Scala, Java, Jetty.

Then on every push to github, we will create this container. And we will run our Scala app in it.

### How do we communicate with this container?

We will tell Docker to forward a certain port coming to the server, 8912, to a port on the container, 8901, the port on which Scala is listening.

### How do we create the container?

I will do it on my server.

A github web hook will tell my server to create a the container, pull the latest cipetpet repo, and run our webapp on it.

There will soon be a `Dockerfile` in the repo, which details the steps to create the container and run our webapp on it.

### How can I create this container on my own system?

1. Install Docker
2. TBC.