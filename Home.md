# Task-scheduler-at wiki

## Project overview

## Application

stack:

  - OS: GNU/Linux ubuntu or debian
  - Docker containers
    - python
    - redis
    - mongo

## Infrastructure 

### Diagram

### SonarQube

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


