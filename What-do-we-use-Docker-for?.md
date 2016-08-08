We want to deploy our service to a server, somewhere.

### Problems

If we deploy it to a server--my server, your server etc--we have some problems:

1. Do we have to correct installed packages (right version of java etc)?
2. If we need to install new packages, will it affect anything else running on the system?
3. Do we have the correct server admin rights to install packages?
4. If someone hacks our app, isn't the server then hacked?
5. Is the installation reproducible on other servers?

### Solution

The solution to the above problems is to use a system that creates containers. (Docker in our case)

**A container is a server running within a server**, completely contained from its host. So

1. Since it's separate from the host, we can install whatever packages we want
2. Since it's separate from the host, it won't interfere with the host
3. Since we own the container, we have the right admin rights
4. If someone hacks the container, they can only hack the container, not its host
5. Containers are created via scripts, so they are reproducible.

### How do we use it?

We create a container that has everything we need, i.e. Scala, Java, Jetty.

Then on every push to github, we will create this container. And we will run our Scala app in it.

### How do we communicate with this container?

We will tell Docker to forward a certain port coming to the server, 8912, to a port on the container, 8901, the port on which Scala is listening.

### How do we create the container?

I will do it on my server.

A github web hook will tell my server to create a the container and run our webapp on it.

There will soon be a `Dockerfile` in the repo, which details the steps to create the container and run our webapp on it.

### How can I create this container on my own system?

1. Install Docker
2. TBC.