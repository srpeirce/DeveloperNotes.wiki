# Docker

## Basic Docker commands

## Run Docker Image

`docker run <image_name>`

This will look locally for the Docker image, if it cannot find it it will pull it down from Docker Hub.

When it finds the image, it will start a new container.

Docker will automatically assign a random silly name to each image for easy reference.

Arguments:

```
-d : This will make the image run in the background.

``` 

## Append command when starting 

Example:
If Docker isn't running any services then it will exit...e.g. 

`docker run ubuntu`
This is just an OS, no services are running, so it will exit immediately.

Can append command for the container to sleep:
`docker run ubuntu sleep 60`

This will sleep then cause the container to sleep for 60 seconds after loading up.

## Execute command in running container

`docker exec <name/id> <command>`

```
Srpei@DESKTOP-N2B8ALM MINGW64 /
$ docker run -d ubuntu sleep 600
dde12ef15dfd78d847ae004c849ff4a9952c948b1828181e6715fe594cef70d0

Srpei@DESKTOP-N2B8ALM MINGW64 /
$ docker ps
CONTAINER ID        IMAGE               COMMAND             CREATED              STATUS              PORTS               NAMES
dde12ef15dfd        ubuntu              "sleep 600"         20 seconds ago       Up 18 seconds                           elastic_rosalind

Srpei@DESKTOP-N2B8ALM MINGW64 /
$ docker exec elastic_rosalind cat etc/hosts
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
172.17.0.3      dde12ef15dfd


```



### List running containers

`docker ps`
This will list all of the runnning docker containers.

Arguments

```
-a : This will list all of the containers, including those not running.
```

### Stop a container

`docker stop <name/id>`

On success, you will see the name of the container printed out.

### Remove a container

`docker rm <name/id>`

This will remove a `stopped` container permanently. 
On success, you will see the name of the container printed out.

> Note: It will not succeed if container is running. 

### Pull an image

`docker pull <imagename>`

This will download image from Dockerhub.

### Remove an image

`docker rmi <imagename>`

> Note: It will not succeed if any containers are running from the image.

## Old Notes:

### List docker images

`docker image ls -a`

### List docker containers

`docker container ls -a`

### Start docker container

`docker run -d --name <container-name> <image-name>`



### Stop docker container

`docker stop <container-name>`

### Open bash in container

`docker exec -it suspicious_colden /bin/bash`

### Call command line of docker
`docker exec -it <container-name> <args>`