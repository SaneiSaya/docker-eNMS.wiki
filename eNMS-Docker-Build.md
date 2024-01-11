This repository includes Docker configurations for running eNMS in a production environment, utilizing Docker Compose for container orchestration and Traefik for reverse proxy and automatic HTTPS.

## Prerequisites 

These instructions assume you are deploying on a Linux machine and have Docker, Docker Compose, Hashicorp Vault, and Traefik installed.

## Deployment Steps

### Step 1: Clone the Repository to /opt/docker/docker-enms

You need to clone the repository with the Dockerfile and docker-compose.yml:

```sh
git clone https://github.com/SaneiSaya/docker-enms
cd docker-enms
```

### Step 2: Edit the .env File

In the root of the project, there is a .env file using the example to store your environment variables:

```
nano .env
```
Populate the .env file with your environment variables or refer to the examples:

```
VAULT_ADDRESS=http://server IP running hashicorp:8200>
VAULT_TOKEN=<your-vault-key1>
UNSEAL_VAULT_KEY2=<your-unseal-key2>
UNSEAL_VAULT_KEY3=<your-unseal-key3>
```
Replace <your-hashicorp-ip>, <your-token-key1>, <your-unseal-key2>, <your-unseal-key3> with your actual values.

### Step 3: Validate the Directories for Volumes
Validate the directories that will be used by Docker as volumes, such as /opt/docker/docker-enms/eNMS:

```
cd /opt/docker/docker-enms/eNMS/{files,logs,db}
```
### Step 4: Validate these files exist for settings.json and scheduler.json Files
Validate two files: settings.json and scheduler.json inside the files directory:

```
cat /opt/docker/docker-enms/eNMS/files/settings.json
```
Populate settings.json and scheduler.json with your preferred configuration values per the eNMS docs.

### Step 5: Add your server ip address and start the Docker Containers
```
sudo nano docker-compose.yml
```
*Copy the contents of docker-compose.yml into your file*

**Edit line 20 with the IP of your host**
Run the following command in the directory as your docker-compose.yml file to start your containers:

```
docker-compose up -d
```
restart traefik docker if needed

Browse to https:// server ip:5000
```

The default login is admin/admin

Your custom eNMS application should now be up and running and accessible via your configured domain through Traefik. Please adjust these instructions according to your specific environment and configuration needs.



Again, don't forget to replace `<your-enms-password>`, `<your-unseal-key1>`, `<your-unseal-key2>`, `<your-unseal-key3>` with your actual values.

## Acknowledgments

This project uses the following open-source packages:

- [eNMS](https://github.com/afourmy/eNMS): Enterprise Network Management System

We would like to express our gratitude to the developers and maintainers of these projects.

# eNMS Docker Build

eNMS requires Traefik to be installed first. Please install Traefik following the instructions in the Traefik folder.

```
mkdir /opt/docker/docker-enms/eNMS
mkdir /opt/docker/vault
cd /opt/docker/docker-enms/eNMS
```

```
sudo nano docker-compose.yml
```
*Copy the contents of docker-compose.yml into your file*

**Edit line 20 with the IP of your host**

Create directories


```
docker-compose up -d
```
restart traefik docker

Browse to https:// server ip:5000