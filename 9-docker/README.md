# Docker 

## docker installation
### ubuntu
```sh
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
  sudo apt remove -y $pkg
done

sudo apt update
sudo apt install -y ca-certificates curl gnupg



sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://docker-ce.parmincloud.ir/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg


echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://docker-ce.parmincloud.ir/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null


sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin


```

### rhel
```sh
sudo dnf install -y dnf-plugins-core
sudo mkdir -p /etc/pki/rpm-gpg
curl -fsSL https://docker-ce.parmincloud.ir/gpg | sudo tee /etc/pki/rpm-gpg/RPM-GPG-KEY-parmin-docker > /dev/null


sudo tee /etc/yum.repos.d/docker-ce.repo > /dev/null <<'EOF'
[docker-ce-stable]
name=Docker CE Stable
baseurl=https://docker-ce.parmincloud.ir/rhel/$releasever/$basearch/stable
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-parmin-docker
EOF


sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker

```

## Explain Docker architecture and its components: 
docker has 2 components: 1-cli, 2-daemon
![imag1](images/1.png)


## what is hypervisor:
![imag2](images/2.png)

## what is virtualalization
![imag3](images/3.png)

## what is containerization
![imag4](images/4.png)


## what is docker image
It is a template that will have all the dependencies along with your application binaries.




## working with docker

```sh




```



## how do you check the total size occupied by docker home
```sh
docker system df
```

## what is difference between docker stop and kill
docker stop will give 10 seconds of time for stop a container(gracefully terminated) but docker kill imadiately sent SIGKILL(kill -9) a container.



## what is Dockerfile
Its a set of instructions that builds a docker image.

## what is .dockerignore
when you try to build a docker image from dockerfile, the content in .dockerignore will ignore to send these file to docker daemon.

## what is difference between ADD and COPY
COPY only use local file system but ADD can download from remote server(ADD can be copy a tar or a zip file and untar o r unzip them when copying.)

## what is difference between CMD and ENTRYPOINT
both CMD and ENTRYPOINT defines the starting of your docker container.

## what is difference between RUN and CMD

RUN run when building image, but CMD run when running a container



## Tip
```sh
ARG TAG
FROM nginx:$TAG

docker build --build-arg TAG=1.4 -t web:ver1 .



```

## Can we have multiple CMD in Dockerfile
yes, but last one will run when we start a container.


## what is docker network
it will enable networking between your containers. whenever you install docker, docker0(bridge) will create.
```sh
docker network create net1
docker network create net2

docker network connect net1 container_name
```



## what is the use of --net-alias or --network-alias ?
```sh
# This is a kind of load balancing.
docker run --name c1 --net-alias c
docker run --name c2 --net-alias c
docker run --name c3 --net-alias c

```

## what is the use of --links?
links two different containers




## is docker compose is a production tools?
no, the production tools is docker swarm or kubernetes.

## Is it possible use json instead of yaml for writing docker compose?
yes, we can use it. but we have to specify the filename with the following command: 
```
docker-compose -f docker-compoes.jso up -d
```


## what is ONBUILD instructions in Dockerfile
```sh




```