Welcome to the docker-eNMS wiki!

Articles marked with an asterisk `(*)` are part of a selection of "MUST READ" articles for Deployment & Integration.  
Articles marked with `UPDATED` have been recently updated.  
Articles marked with `OBSOLETE` are no longer in use and do not apply anymore to the D&I procedures but are kept here for reference.  
Articles marked with `OUT OF DATE` are in need of an update or subject to removal from this page.  
Articles marked with `WORK IN PROGRESS` are being worked on.  

## Contents
* [Announcements](https://github.com/SaneiSaya/docker-eNMS/wiki/Announcements)
* [Prerequisites](https://github.com/SaneiSaya/docker-eNMS/wiki/Prerequisites)*
* [eNMS Docker Build](https://github.com/SaneiSaya/docker-eNMS/wiki/eNMS-Docker-Build)*
* [eNMS Docker Build for eNMS-Scheduler](https://github.com/SaneiSaya/docker-eNMS/wiki/eNMS%E2%80%90Scheduler)*

## Announcements
This build is a production ready install. You will need to modify some of the files with your server IP address. You can use Traefik as a reverse proxy to add a certificate and safeguard the web front end.

## Prerequisites
These instructions assume you are deploying on a Linux machine and have Docker and Docker-Compose installed.

## eNMS Docker Build
These instructions are for building eNMS and mariadb that are required for your installation.