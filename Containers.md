**Containers** let several processes to share the same kernel and some of the packages and commands without knowing the existence of each other. 

# About `etcd`
With `etcd` we can build a cluster. 

## Download & Decompression
Here, we download the files, decompress them and put them into right directories. Then we start `etcd`. 
```
$ curl -L https://github.com/etcd-io/etcd/releases/download/v3.4.0/etcd-v3.4.0-linux-amd64.tar.gz -o etcd-v3.4.0-linux-amd64.tar.gz
$ tar xzvf etcd-v3.4.0-linux-amd64.tar.gz
$ cd etcd-v3.4.0-linux-amd64
$ sudo cp etcd* /usr/local/bin/
$ etcd
```

# Set up a K8S cluster

## About `Kubernetes`
`Kubernetes` can assign the containers that are submitted by users to one of its nodes. 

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
```

## Get an image from other resources like Docker Hub

```
$ docker pull [option] [Docker Registry address[:port]/]repository[:tag]

The default repository address is Docker Hub. For example, we can test:
$ docker pull ubuntu:18.04
```
### Run the image

```
$ docker run -it --rm \
    ubuntu:18.04 \
    bash
```

The command starts an interactive shell under the image `ubuntu:18.04`. 
Here, we can use the command `cat /etc/os-release` to check the properties of our image which is running. To exit the container, type `exit`. 

### List the existing images

```
$ docker image ls
```

### Delete the existing images

```
$ docker image rm [options] <image1> [<image2> ...]
```

## Use Dockerfile to build an image
