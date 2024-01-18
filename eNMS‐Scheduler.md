This repository includes Docker configurations for running eNMS-Scheduler in a production environment, utilizing Docker Compose for container orchestration and Traefik for reverse proxy and automatic HTTPS.

## Prerequisites 

These instructions assume you are deploying on a Linux machine and have eNMS already installed.

## Deployment Steps

### Step 1: Clone the Repository to /opt/docker/docker-enms/eNMS-Scheduler

You need to clone the repository with the Dockerfile and docker-compose.yml:

```sh
git clone https://github.com/SaneiSaya/docker-enms /opt/docker/docker-enms/eNMS-Scheduler
cd docker-enms/eNMS-Scheduler
```