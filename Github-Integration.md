This document includes instructions to setup Github Integration for your eNMS Docker, including handling GitHub API token configuration, Git user configuration within the container, and building/tagging images using Docker Compose.

Docker Setup Documentation for eNMS with GitHub Integration
This document outlines the process for setting up a Docker environment for eNMS with GitHub integration. It includes steps for configuring GitHub API tokens, setting up Git user identity within Docker containers, and using Docker Compose for building images.

## Prerequisites
Docker installed on your machine.
Docker Compose installed on your machine.
Access to a GitHub API token for private repository operations (if required).
Basic understanding of Docker and Docker Compose.

### Step 1: Preparing the Docker Environment

Create a docker-entrypoint.sh script to configure Git with environment variables and start the main process.

Using nano, for example, go to /opt/docker/docker-enms/eNMS and nano docker-entrypoint.sh to create the file. Use the following code to create your script.
 
```
#!/bin/bash
git config --global user.name "${GIT_USER_NAME}"
git config --global user.email "${GIT_USER_EMAIL}"
exec "$@"
```
Make your new script executable 

```
chmod +x docker-entrypoint.sh
```

## Set the script to be the entrypoint
Set the entrypoint in your Dockerfile. For example, using nano to edit /opt/docker/docker-enms/eNMS/Dockerfile. Add the following line above the gunicorn statement:

```
ENTRYPOINT ["/eNMS/docker-entrypoint.sh"]
```

### Step 2: Edit docker-compose.yml
Edit your docker-compose.yml at /opt/docker/docker-enms/eNMS/docker-compose.yml to build the Docker image and define service configurations. Add the environment options to your file using the example below:

```
version: '3.8'
services:
  enms:
    build: .
    image: your_image_name:your_tag
    environment:
      - GITHUB_API_TOKEN=${GITHUB_API_TOKEN}
      - GIT_USER_NAME=${GIT_USER_NAME}
      - GIT_USER_EMAIL=${GIT_USER_EMAIL}
```

### Step 3:
Edit the .env file in the same directory as your docker-compose.yml to store sensitive environment variables. It should be in /opt/docker/docker-enms/eNMS/.env if you have followed this build guide.

Add the following lines to your .env file
```
GITHUB_API_TOKEN=your_github_api_token_here
GIT_USER_NAME=Your Name
GIT_USER_EMAIL=you@example.com
```

### Step 4: Modify settings.json to reflect your Github repository 
To modify the eNMS application to use your Github repository, cd /opt/docker/docker-enms/eNMS/setup and edit settings.json. Under the app heading at the top of the file, replace the entry with your repo using the example as a guide.

    "git_repository": "https://token@github.com/you/your repository.git",

### Step 5: Git Initialize your local folder, which is the network_data folder in /opt/docker/docker-enms/eNMS
You need to initialize git and add your remote repo, and you must run these commands in /opt/docker/docker-enms/eNMS/network_data

```
cd /opt/docker/docker-enms/network_data
git init
git remote add origin <repo url>
git branch
git checkout master
git log
```

Create your initial commit:

```
git add .
git commit -m "Initial commit"
```

Create your first push
```
git push -u origin master
```

Step 6: Building and Running the Container
To build and run your Docker image using Docker Compose, run:

```
docker-compose up --build -d
```

Step 7: Verification
Ensure that your container is running correctly and verify the GitHub integration and Git configurations within your Docker container.

