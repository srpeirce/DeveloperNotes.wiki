# Docker

## Notes:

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