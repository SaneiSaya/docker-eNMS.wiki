This repository includes Docker configurations for running eNMS-Scheduler in a production environment, utilizing Docker Compose for container orchestration and Traefik for reverse proxy and automatic HTTPS. You can run this on a separate server or the same server where your docker-enms server is running.

## Prerequisites 

These instructions assume you are deploying on a Linux machine and have eNMS already installed.

## Deployment Steps

### Step 1: Clone the Repository to /opt/docker/docker-enms/eNMS-Scheduler

You need to clone the repository with the Dockerfile and docker-compose.yml:

```sh
git clone https://github.com/SaneiSaya/docker-enms /opt/docker/docker-enms/eNMS-Scheduler/eNMS
cd docker-enms/eNMS-Scheduler/eNMS
```

### Step 2: Edit the Dockerfile File for eNMS-Scheduler

In the root of the project, there is a Dockerfile file using the example to store your environment variables:

```
FROM python:3.9

# Install required packages
RUN apt-get update && apt-get install -y git supervisor wget && \
    rm -rf /var/lib/apt/lists/*

# Set the working directory in the container
WORKDIR /eNMS

# Copy the scheduler code and any necessary files into the container
COPY . /eNMS

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r build/requirements/requirements.txt

# Install gunicorn
RUN pip install gunicorn

# Expose the port that the scheduler uses
EXPOSE 8000

# Set the working directory to the scheduler directory
# Ensure this is the correct path where your scheduler application is located
WORKDIR /eNMS/scheduler

# Command to run the scheduler
# Adjust the path to gunicorn.py if necessary
CMD ["gunicorn", "-c", "/eNMS/scheduler/gunicorn.py", "scheduler:scheduler", "--bind", "0.0.0.0:8000"]

```
Populate the Dockerfile file with your environment variables or refer to the examples:

### Step 3: Edit the docker-compose.yml File for eNMS-Scheduler

In the root of the project, there is a docker-compose.yml file using the example to store your environment variables. Replace the file with the following:

```
version: '3.8'

services:
  enms-scheduler:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: enms-scheduler
#    image: saneisaya/enms:latest
    restart: always
    ports:
      - "8000:8000"
    environment:
      - ENMS_ADDR=http://enms:5000
      - ENMS_PASSWORD=admin
      - ENMS_USER=admin
      - VERIFY_CERTIFICATE=0
      - REDIS_ADDR=enms
      - SCHEDULER_ADDR=http://enms-scheduler:8000
      - GUNICORN_ACCESS_LOG=/home/centos/enms/logs/access_scheduler.log
      - GUNICORN_LOG_LEVEL=info
      - DATABASE_URL=mysql://root:PASSWORD@localhost/enms?charset=utf8
    volumes:
      - /data/docker/projects/enms/enms-scheduler:/root/projects
      - /opt/docker/docker-enms/eNMS-Scheduler/eNMS:/eNMS
      - /opt/docker/docker-enms/eNMS-Scheduler/eNMS/scheduler:/scheduler
      - ./logs:/home/centos/enms/logs
#    labels:
#      - "traefik.enable=true"
#      - "traefik.http.routers.enms-scheduler.rule=Host(`your_server`)"
#      - "traefik.http.routers.enms-scheduler.entrypoints=enms-scheduler"
#      - "traefik.http.services.enms-scheduler.loadbalancer.server.port=8000"
    networks:
      - traefik_proxy
    depends_on:
      - mysqld

# eNMS-Scheduler mysqld
  mysqld:
    image: mysql:latest
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=PASSWORD
      - MYSQL_DATABASE=enms
    volumes:
      - /data/docker/mysql_data_schedulers:/var/lib/mysql


networks:
  traefik_proxy:
    external: true
```

### Step 4: Run docker-compose up 

```
docker-compose up -d
``` 

You should now be able to go to the Scheduling tab under Automation on your eNMS server and see the "Not Scheduled" message instead of "Scheduler Unreachable" in the table.
  