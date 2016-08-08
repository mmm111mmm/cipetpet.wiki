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

A container is server running within a server, completely contained from its host. So

1. Since it's separate from the host, we can install whatever packages we want
2. Since it's separate from the host, it won't interfere with the host
3. Since we own the container, we have the right admin rights
4. If someone hacks the container, they can only hack the container, not its host
5. Containers are created via scripts, so they are reproducible.

### How do we use it?

We create a container that has everything we need, i.e. Scala, Java, Jetty.

Then on every push to github, we will create this container and run our Scala app in it.

### How do we communicate with this container?

We will expose a port on this container--the port that the Scala webapp is listening on.

So then when our server, our host server, receives a HTTP request at port 8912 for example, it will forward it to the container, and relay the response to the requester.