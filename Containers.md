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