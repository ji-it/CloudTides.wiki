# Set up a K8S cluster

# Build a docker image

## Install docker on Ubuntu Linux

### Reference: https://yeasy.gitbooks.io/docker_practice/install/ubuntu.html

### Add the html-related packages and certificates
```
$ sudo apt-get update

$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
```

### Add the GPG of the source

```
$ curl -fsSL https://mirrors.ustc.edu.cn/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
```

### Add the Docker source

```
$ sudo add-apt-repository \
    "deb [arch=amd64] https://mirrors.ustc.edu.cn/docker-ce/linux/ubuntu \
    $(lsb_release -cs) \
    stable"
```

> Here, ``stable'' can be changed into ``test'' or ``nightly'' if needed. 

### Install Docker-CE

```
$ sudo apt-get update

$ sudo apt-get install docker-ce
```

### Start Docker-CE

```
$ sudo systemctl enable docker
$ sudo systemctl start docker
```

### Set a new user group

``sudo'' is already added in the group, and we can add ``ve450'' in the group by:

```
$ sudo usermod -aG docker ve450
```

### Test for the installation

We need to exit from our system and return to it to test whether the docker-CE runs well. We need to refer to the following command: 
```
$ docker run hello-world

Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
d1725b59e92d: Pull complete
Digest: sha256:0add3ace90ecb4adbf7777e9aacf18357296e799f81cabc9fde470971e499788
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```