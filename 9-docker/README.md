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



## change repository mirror
```sh

sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json > /dev/null <<'EOF'
{
      "registry-mirrors": ["https://hub.cr.parmincloud.ir"]
}
EOF
sudo systemctl restart docker

docker pull alpine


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

## container

```sh
docker version
docker info
docker -v



docker pull ubuntu:24.04
docker run alpine:latest sh
docker ps 
docker ps -a


docker container run -d alpine:latest sleep 1000
docker exec -ti <container_name or conatiner_id> sh


docker stop <container_name>  # kill -15
docker kill <container_name>  # kill -9


docker rm <container_name>
docker rm -f <container_name>
docker container prune


docker container run --name linux1 -d alpine:latest sleep 1000
docker exec -ti linux1 sh
ps
# ctrl + p + q # exit from container 
docker exec -ti linux1 ps
docker exec -ti linux1 /bin/sh

exit
docker exec -ti linux1 ps


docker container inspect linux1

docker inspect -f '{{.NetworkSettings.Networks.bridge.IPAddress}}' linux1


docker container stats linux1


docker exec -tid linux1 sh
docker exec -tid linux1 sh
docker exec -tid linux1 sh
docker exec -tid linux1 sh
docker exec -tid linux1 sh
docker container stats linux1

# memory limit
docker run -d --name linux3 --memory 256M alpine:latest sleep 2000
docker stat


# cpu limit
docker run -d --name cpu-demo alpine sh -c 'yes > /dev/null'
docker stats cpu-demo
docker exec -ti cpu-demo sh
nproc


docker update --cpus=0.5 cpu-demo
docker stats cpu-demo




docker run -d --name cpuset-demo --cpuset-cpus=0 alpine sh -c 'yes > /dev/null'
docker exec -ti cpuset-demo sh
nproc
grep '^Cpus_allowed_list:' /proc/1/status



docker run -d --name cpu-both --cpuset-cpus=2 --cpus=0.5 alpine sh -c 'yes > /dev/null'


docker restart linux1


docker system df


# restart policy
docker run -d --name rp-no --restart=no alpine sh -c 'sleep 12; exit 1'
docker run -d --name rp-fail --restart=on-failure:2 alpine sh -c 'sleep 12; exit 1'
docker run -d --name rp-ok --restart=on-failure:2 alpine sh -c 'sleep 12; exit 0'

docker run -d --name rp-always --restart=always nginx:alpine
docker run -d --name rp-unless --restart=unless-stopped nginx:alpine


useradd -aG docker iman
groups iman

# nginx
docker run -d --name my-web -p 127.0.0.1:8080:80 nginx
docker ps
docker logs my-web

docker stop my-web
docker ps -a
docker start my-web


docker stop my-web
docker rm my-web
docker image ls nginx





```


## docker volume
```sh


```


## docker network
```sh


```


## Dockerfile
### example 1
```sh
###### Example 1 ########################
vim app.py
----
print("Hello docker")
----
python3 app.py


vim Dockerfile
----
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]
----
docker pull hub.hamdocker.ir/python:3.12-slim

docker build -t my-python-app .
docker run --rm my-python-app

```

### Example 2
```sh
############## Example 2 ###########################
vim app.py
------
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello from Docker and Flask!"

@app.route("/health")
def health():
    return {"status": "healthy"}

app.run(host="0.0.0.0", port=5000)
------

vim requirements.txt
------
flask==3.1.0
------

vim Dockerfile
--------
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]

---------


docker build -t flask-app:v1 .

docker run -d \
  --name flask-container \
  -p 5000:5000 \
  flask-app:v1




vim pip.conf
-------
[global]
index-url = https://package-mirror.liara.ir/repository/pypi/simple
timeout = 60
retries = 5
------

# dockerfile
vim Dcokerfile
-------

FROM python:3.12-slim

WORKDIR /app

COPY pip.conf /etc/pip.conf

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
-------
```

### Example 3
```sh
### Example 3 using env var #################################### 
vim app.py
--------
import os
from flask import Flask

app = Flask(__name__)

ENVIRONMENT = os.getenv("APP_ENV", "development")
APP_VERSION = os.getenv("APP_VERSION", "1.0.0")
APP_PORT = int(os.getenv("APP_PORT", "5000"))

@app.route("/")
def home():
    return {
        "application": "Flask Docker App",
        "environment": ENVIRONMENT,
        "version": APP_VERSION
    }

@app.route("/health")
def health():
    return {"status": "healthy"}

app.run(host="0.0.0.0", port=APP_PORT)
--------


vim pip.conf
----------
[global]
index-url = https://package-mirror.liara.ir/repository/pypi/simple
timeout = 60
retries = 5
-----------


vim Dockerfile
---------
FROM python:3.12-slim

ARG APP_VERSION=1.0.0

ENV APP_ENV=production
ENV APP_VERSION=${APP_VERSION}
ENV APP_PORT=5000

WORKDIR /app

COPY pip.conf /etc/pip.conf
COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
-----------

docker build --build-arg APP_VERSION=2.0.0 -t flask-app:2.0.0 .


docker run -d --name flask-prod -p 5000:5000 -e APP_ENV=production flask-app:2.0.0
docker run -d --name flask-staging -p 5001:5000  -e APP_ENV=staging flask-app:2.0.0


```
### Example 4 - multi-stage build
```sh
vim go.mod
------
module example.com/go-app
go 1.23
------


vim main.go
-------
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "os"
)

func main() {
    port := os.Getenv("APP_PORT")

    if port == "" {
        port = "8080"
    }

    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello from Golang Docker!")
    })

    http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")

        json.NewEncoder(w).Encode(map[string]string{
            "status": "healthy",
        })
    })

    fmt.Println("Server listening on port:", port)

    http.ListenAndServe(":"+port, nil)
}
-------


vim Dockerfile
------
# Stage 1: Builder
FROM hub.hamdocker.ir/golang:1.23-alpine AS builder

WORKDIR /src

# Copy dependency files
COPY go.mod ./

# Download dependencies
RUN go mod download

# Copy source code
COPY main.go .

# Compile application
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w" -o /app/server .


# Stage 2: Runtime
FROM hub.hamdocker.ir/alpine:3.21 AS runtime

WORKDIR /app
# Copy compiled binary
COPY --from=builder /app/server .

# Application configuration
ENV APP_PORT=8080

EXPOSE 8080

CMD ["./server"]
-------


docker build -t go-app:v1 .


docker run -d \
  --name go-container \
  -p 8080:8080 \
  go-app:v1

curl http://localhost:8080/

curl http://localhost:8080/health


```
### Example 5 -- multi stage build
```sh

vim go.mod
------
module example.com/go-app
go 1.23
------


vim main.go
----
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
    "os"
)

func main() {
    port := os.Getenv("APP_PORT")
    if port == "" {
        port = "8080"
    }

    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello from Golang Docker!")
    })

    http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(map[string]string{
            "status": "healthy",
        })
    })

    fmt.Println("Application started on port:", port)

    if err := http.ListenAndServe(":"+port, nil); err != nil {
        fmt.Println("Server error:", err)
        os.Exit(1)
    }
}

-----

vim Dockerfile
-------
# Stage 1: Builder
FROM golang:1.23-alpine AS builder

WORKDIR /src

COPY go.mod ./
RUN go mod download

COPY main.go .

RUN CGO_ENABLED=0 GOOS=linux \
    go build -ldflags="-s -w" -o /app/server .


# Stage 2: Runtime
FROM alpine:3.21

WORKDIR /app

# Create non-root user
RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup

# Copy binary
COPY --from=builder --chown=appuser:appgroup /app/server ./server

# Environment
ENV APP_PORT=8080

# Switch to non-root user
USER appuser

# Expose application port
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s \
    --timeout=5s \
    --start-period=10s \
    --retries=3 \
    CMD wget -q -O /dev/null http://127.0.0.1:8080/health || exit 1

# Application entrypoint
ENTRYPOINT ["./server"]

# Default arguments
CMD []
--------

docker build -t go-app:v2 .

docker run -d \
  --name go-container2 \
  -p 8081:8080 \
  go-app:v2

docker inspect go-container2 \
  --format '{{.State.Health.Status}}'

docker image inspect go-app:v2 \
  --format '{{json .Config.Healthcheck}}'


docker exec -ti go-container2 sh 
whoami
exit


docker image inspect go-app:v2

# you can build multi-artichuture using build-kit
# docker buildx version # 

```


## docker compose
```sh


```




## docker swarm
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