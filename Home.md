# Task-scheduler-at wiki

## Project overview

A web app to execute tasks, up to now it is possible to execute the following:

- API Request tasks
- DB tasks (redis)

Thorugh api requests, a user sends parameters for the app to execute them, register its results, and return it back to the user. It uses a mongo DB database and redis.

## Application

stack:

  - OS: GNU/Linux ubuntu or debian
  - Docker containers
    - python
    - redis
    - mongo

## Infrastructure Diagram

![https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/Infraestructure-diagram.jpg](https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/Infraestructure-diagram.jpg)

## Infraestructure services

### Jenkins

This will be used to execute pipelines.

##### Run and build the container

Following: [sudo apt update](https://www.jenkins.io/doc/book/installing/docker/)

Then:

```bash
docker run \
  --name jenkins-docker \
  --rm \
  --detach \
  --privileged \
  --network jenkins \
  --network-alias docker \
  --env DOCKER_TLS_CERTDIR=/certs \
  --volume jenkins-docker-certs:/certs/client \
  --volume jenkins-data:/var/jenkins_home \
  --publish 2376:2376 \
  docker:dind \
  --storage-driver overlay2
```

To build a custom image of jenkins:

```bash
docker build -t myjenkins-blueocean:1.1 .
```

create directories to bound: at `~/docker-volumes/jenkins ~/docker-volumes/jenkins_docker_certs`.

Now running the docker container:

```
  docker run \
  --name jenkins-blueocean >\
  --rm \
  --detach \
  --network jenkins \
  --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client \
  --env DOCKER_TLS_VERIFY=1 \
  --publish 8080:8080 \
  --publish 50000:50000 \
  -v ~/docker-volumes/jenkins:/var/jenkins_home \
  -v ~/docker-volumes/jenkins_docker_certs:/verts/client \
  myjenkins-blueocean:1.1 
```

#### nexus3

Create ~/docker-volumes/nexus3 repository

Exposed and accesible through port 8089

Running exposing 3 ports in order to serve 3 registries to use for the devops project.

```
docker run -d -p 8089:8081 -p 8083:8083 -p 8082:8082 --name nexus -v ~/docker-volumes/nexus3:/nexus-data sonatype/nexus3
```


#### SonarQube

1. Create a network (mode bridge) in docker:
    ```
    docker network create --attachable atnet
    ```
2. Create and run a docker container for Postgres Database with which SonarQube will interact:
    ```
    docker run -d --name sonardb \
    --network atnet --restart always \
    -e POSTGRES_USER=sonar -e POSTGRES_PASSWORD=sonaradmin \
    -v ~/postgresql:/var/lib/postgresql
    -v ~/postgresql_data:/var/lib/postgresql/data \
    postgres:12.1-alpine
    ```
    - The database is going to be named **sonar** 
    - Postgres is listening on port **5432** within the container
    - Credentials:
        - user: sonar
        - password: sonaradmin

3. Create and run a docker container for SonarQube:
    ```
    docker run -d --name sonarqube \
    --network atnet -p 9000:9000 \
    -e SONARQUBE_JDBC_URL=jdbc:postgresql://sonardb:5432/sonar \
    -e SONAR_JDBC_USERNAME=sonar \
    -e SONAR_JDBC_PASSWORD=sonaradmin \
    -v sonarqube_data:/opt/sonarqube/data \
    -v sonarqube_extensions:/opt/sonarqube/extensions \
    -v sonarqube_logs:/opt/sonarqube/logs
    sonarqube:8.9.0-community
    ```      
    - SonarQube is listening on port **9000**
    - Default credentials are:
        - user: admin
        - password: admin
    - IP: [Host IP]:9000



### Application 

Python3, flask microframework.
