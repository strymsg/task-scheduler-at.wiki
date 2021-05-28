## Table of contents

- [1. Project overview](#1-project-overview)
- [2. Application](#2-application)
  - [2.1 stack](#21-stack)
  - [2.2 Class Diagram](#22-class-diagram)
  - [2.3 Endpoints](#23-endpoints)
- [3. Infrastructure](#3-infrastructure)
  - [3.1 Stack](#31-stack)
  - [3.2 Diagram](#32-diagram)
  - [3.3 Jenkins server](#33-jenkins-server)
    - [Run and build the server](#run-and-build-the-server)
  - [3.4 sonatype/nexus3](#34-sonatypenexus3)
    - [How to run the nexus server](#how-to-run-the-nexus-server)
  - [3.5 SonarQube](#35-sonarqube)
  - [3.6 Sonar Scanner](#36-sonar-scanner)
- [4. CI/CD Flow](#4-ci-cd-flow)
  
# 1. Project overview

A web app that can execute tasks sent by a user through HTTP API requests. There are two types of tasks that can be executed:

  - API request tasks: These tasks receive parameters and let the server act as an HTTP client performing and http request given the parameters:
    - URL
    - http_method
    - body
    - authorization token
  - DB tasks: To execute a query on a database either Redis or MongoDB, makes the server perform a query on the database given the parameters:
    - query type to make CRUD operations: insert, get, delete and update 
    - database host
    - database name
    - database port
    - database user and password
    - query details
# 2. Application

## 2.1 stack

  - OS: GNU/Linux ubuntu or debian
  - Docker containers
    - python
      - flask web framework
      - pytest, unittest and coverage
      - package building
    - redis
    - mongo

## 2.2 Class Diagram

![task-manager.jpg](https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/task-manager.jpg)

## 2.3 Endpoints

Running the app endpoints can be reviewed at `http://localhost:5000/swagger-ui/`

# 3. Infrastructure 

## 3.1 Stack

- OS: GNU/Linux ubuntu
- Docker containers
  - Jenkins server
  - sonatype/nexus docker repository
  - sonarqube for code static analysis

## 3.2 Diagram

![https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/Infraestructure-diagram.jpg](https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/Infraestructure-diagram.jpg)

## 3.3 Jenkins server

This will be used to execute pipelines.

- IP: 10.28.108.154
- PORT: 8080
- user: admin
- Volumes: Bind mounts at`~/docker-volumes/jenkins ~/docker-volumes/jenkins_docker_certs`.

### Run and build the server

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

## 3.4 sonatype/nexus3

- IP: 10.28.108.180
- PORT: 8081
- user: admin

### How to run the nexus server

For this example

 - IP: 10.28.108.154
 - PORTS: 8081 (WEB UI)
   - docker-private: http 8083
   - docker-hub: http (proxy)
   - docker-group: http 8082
 - Volumes: Bind mounts at `~/docker-volumes/nexus3:/nexus-data ~/docker-volumes/nexus3:/nexus3`

Create `~/docker-volumes/nexus3` directory

Exposed and accessible through port `http://localhost:8081`

Running exposing 3 ports in order to serve 3 registries to use for the DevOps project.

```
docker run -d -p 8081:8081 -p 8083:8083 -p 8082:8082 --name nexus \
       -v ~/docker-volumes/nexus3:/nexus-data sonatype/nexus3
```

Then configure the nexus admin UI, add repositories and blobs storage for this case:

  - `docker-group`: 
    - port 8082
    - type: group to host docker images
  - `docker-private`: 
    - port 8083
    - type: stored repository for packages

As it is not a https secure connection, we must tell docker to accept those connections. 
Edit/create `/etc/docker/daemon.json` and add:

```json
{ "insecure-registries":["10.28.108.154:8081", "10.28.108.154:8082", "10.28.108.154:8083"] } 
```

Now edit /etc/default/docker and add:

```
DOCKER_OPTS="--config-file=/etc/docker/daemon.json"
```

Then restart the docker daemon `sudo service docker restart`.
After that start, the docker container created for nexus.

## 3.5 SonarQube

A tool that provides us to perform static code analysis to improve the code quality of our Project.
> For optimal performance, the SonarQube server and database (in our case We use Postgresql) should be installed on separate hosts. The server and database hosts should be located in the same network.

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

## 3.6 Sonar Scanner

Used to scan the project and report it to sonarqube server

After created user and generated token in the sonarqube server, the sonar scanner can be run from the same host machine after downloaded the sonar-scanner binary:

```
./sonar-scanner -Dsonar.projectKey=task-scheduler-at \
       -Dsonar.sources=/home/ubuntu/prog102-AT-projects/task-scheduler-at \
       -Dsonar.host.url=http://localhost:9000   -Dsonar.login={token} \
       -Dsonar.python.coverage.reportPaths=coverage.xml
```

# 4. CI/CD Flow

![https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/ci-cd-flow.jpg](https://github.com/strymsg/task-scheduler-at/blob/devops/Dockerize/docs/ci-cd-flow.jpg)